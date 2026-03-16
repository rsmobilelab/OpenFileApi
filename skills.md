# RsFileManager OpenClaw Skills

RsFileManager provides a powerful feature that turns the mobile device into a local file server. This document defines the OpenClaw skills that allow AI agents to securely connect to RsFileManager, empowering them to seamlessly view, manage, upload, and download files on the device.

## Connectivity and Authentication

**Required Inputs**: To use any of these skills, you MUST be provided with the following three parameters:
1. **IP Address** (`ip`)
2. **Port** (`port`)
3. **API Token** (`token`)

- **Base URL**: `http://<ip>:<port>` (Constructed using the provided IP and Port)
- **Authentication**: All requests (except `/health`) require the provided API Token.
- **Token Transmission Options**:
    - Query Parameter: `?token=<your_token>`
    - HTTP Header: `Authorization: Bearer <your_token>`
    - Custom Header: `x-api-token: <your_token>`

---

## Skills Definition

### 1. `list_storages`
Discover available storage mount points on the device (e.g., Internal Storage, SD Card).
- **Endpoint**: `GET /storages`
- **Output**: JSON containing an array of storage objects.
- **When to use**: Always use this skill first if you do not know the correct root directory paths for the device.

### 2. `list_files`
List the contents of a specific directory.
- **Endpoint**: `GET /list`
- **Parameters**:
    - `path` (String, Required): The absolute path of the directory.
- **Output**: JSON containing an array of file details (name, path, size, lastModified, isDirectory, mimeType).

### 3. `search_files`
Search for files or folders by keyword within a specific path.
- **Endpoint**: `GET /search`
- **Parameters**:
    - `path` (String, Required): The absolute path to start the search from.
    - `keyword` (String, Required): The search term to match against file names.
    - `recursive` (Boolean, Optional): Set to `true` to search subdirectories (default is `true`, maximum depth is limited to 2 levels to prevent timeouts).
- **Output**: JSON containing a list of matching files.

### 4. `file_operation`
Perform common file management actions such as move, copy, rename, or delete.
- **Endpoint**: `POST /op`
- **Content-Type**: `application/json`
- **Body Parameters**:
    - `action` (String, Required): Must be one of `move`, `copy`, `rename`, `delete`.
    - `src` (String, Required): The absolute source path of the file or folder.
    - `dest` (String, Required for move/copy/rename): The absolute destination path or the new name.
- **Behavior Notes**:
    - `rename`: If the `dest` parameter is just a file name (not an absolute path), the file is renamed in its current directory.
    - `delete`: Only requires the `src` parameter; `dest` is ignored.

### 5. `download_file`
Download file content directly from the device.
- **Endpoint**: `GET /download`
- **Parameters**:
    - `path` (String, Required): The absolute path of the file to download.
- **Behavior**: Returns the raw file content with the appropriate MIME type headers.

### 6. `upload_file`
Upload a new file to a specific location on the device.
- **Endpoint**: `POST /upload`
- **Parameters (Query String)**:
    - `dest` (String, Required): The destination directory path where the file will be saved.
    - `filename` (String, Optional): The name to save the file as (if omitted, a timestamp-based name is generated).
- **Behavior**: Use `Content-Type: application/octet-stream` and provide the file's binary data in the HTTP request body. The `Content-Length` header is strictly required.

---

## Usage Examples

### Listing Internal Storage
1. Invoke the `list_storages` skill.
2. Identify the primary storage entry, typically `path: "/storage/emulated/0"`.
3. Invoke `list_files(path="/storage/emulated/0")` to view the root directory contents.

### Renaming a Document
1. Invoke the `file_operation` skill with the following JSON body:
   ```json
   {
     "action": "rename",
     "src": "/storage/emulated/0/Documents/old_name.pdf",
     "dest": "new_name.pdf"
   }
   ```

### Uploading a File
1. Send a POST request to `/upload?dest=/storage/emulated/0/Download/&filename=report.txt&token=YOUR_TOKEN`
2. Set the request body to the raw text or binary data of the report.

---

## Security & Safety Constraints
- **Path Isolation**: The server enforces strict path validation. Access is only permitted to external storage paths (typically starting with `/storage/` or `/sdcard/`). Attempts to access internal app storage or system partitions will be denied.
- **Permissions**: RsFileManager must be granted file management permissions by the user on the device for operations to succeed.
