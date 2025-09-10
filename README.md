Code for uploading the captured images to google drive:

import os
from datetime import datetime
import csv
from google.auth.transport.requests import Request
from google.oauth2.credentials import Credentials
from google_auth_oauthlib.flow import InstalledAppFlow
from googleapiclient.discovery import build
from googleapiclient.http import MediaFileUpload
import pathlib

SCOPES = ['https://www.googleapis.com/auth/drive'] 
CREDENTIALS_FILE = 'credentials.json'   
TOKEN_FILE = 'token.json'               
TEST_FOLDER = r"C:\Users\Ardhra Vinod\Desktop\test_folder"  
FOLDER_ID = "1SjfRNgjP7CST-XojPHzDv3bmaUW8zEjY" 
LOG_FILE = "upload_log.csv"

def create_service():
    creds = None
    if os.path.exists(TOKEN_FILE):
        creds = Credentials.from_authorized_user_file(TOKEN_FILE, SCOPES)
    if not creds or not creds.valid:
        if creds and creds.expired and creds.refresh_token:
            creds.refresh(Request())
        else:
            flow = InstalledAppFlow.from_client_secrets_file(CREDENTIALS_FILE, SCOPES)
            creds = flow.run_local_server(port=0)
        with open(TOKEN_FILE, 'w') as token:
            token.write(creds.to_json())
    service = build('drive', 'v3', credentials=creds)
    return service

def set_public_read_permission(service, file_id):
    try:
        permission = {'type': 'anyone', 'role': 'reader'}
        service.permissions().create(fileId=file_id, body=permission).execute()
    except Exception as e:
        print("Warning: Could not set permission:", e)

def upload_file(service, local_path, remote_name, folder_id=None):
    file_metadata = {'name': remote_name}
    if folder_id:
        file_metadata['parents'] = [folder_id]
    media = MediaFileUpload(local_path, mimetype='image/jpeg', resumable=True)
    file = service.files().create(body=file_metadata, media_body=media, fields='id').execute()
    return file.get('id')

def make_shareable_link(file_id):
    return f"https://drive.google.com/file/d/{file_id}/view"

def ensure_log_exists():
    if not os.path.exists(LOG_FILE):
        with open(LOG_FILE, 'w', newline='') as f:
            writer = csv.writer(f)
            writer.writerow(['timestamp', 'filename', 'drive_link'])

def main():
    if not os.path.exists(CREDENTIALS_FILE):
        print(f"[ERROR] credentials.json not found in this folder.")
        return
    if not os.path.isdir(TEST_FOLDER):
        print(f"[ERROR] TEST_FOLDER path does not exist: {TEST_FOLDER}")
        return

    ensure_log_exists()
    service = create_service()
    print("[INFO] Google Drive service created.")

    for fname in sorted(os.listdir(TEST_FOLDER)):
        if not fname.lower().endswith(('.jpg', '.jpeg', '.png')):
            continue
        local_path = os.path.join(TEST_FOLDER, fname)
        timestamp = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
        remote_name = f"photo_{timestamp}{pathlib.Path(fname).suffix.lower()}"
        print(f"[INFO] Uploading: {local_path} as {remote_name} ...")

        try:
            file_id = upload_file(service, local_path, remote_name, folder_id=FOLDER_ID)
            set_public_read_permission(service, file_id)
            link = make_shareable_link(file_id)

            with open(LOG_FILE, 'a', newline='') as f:
                writer = csv.writer(f)
                writer.writerow([timestamp, remote_name, link])

            print("[SUCCESS] Uploaded. Link:", link)

        except Exception as e:
            print("[ERROR] Failed to upload", local_path, e)

    print("\n✅ All done. Log:", LOG_FILE)
    print("Parents can view the folder here (if you made the folder public):")
    print(f"https://drive.google.com/drive/folders/{FOLDER_ID}")

if __name__ == '__main__':
    main()


Google drive link which can only be accessed by the people to whom we have given permission:
https://drive.google.com/drive/folders/1SjfRNgjP7CST-XojPHzDv3bmaUW8zEjY
