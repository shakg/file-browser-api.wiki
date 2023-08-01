### 1. `/folder-metadata`

**Method:** GET

**Description:** This endpoint retrieves metadata for the specified folder.

**Query Parameters:**
- `path` (string): The path to the folder for which you want to retrieve metadata.

**Response:**
The response will be a JSON array containing metadata for the files and subfolders in the specified folder. Each item in the array will have the following properties:
- `name` (string): The name of the file or folder.
- `size` (int64): The size of the file in bytes. For directories, this will be 0.
- `isDirectory` (bool): A boolean value indicating whether the item is a directory (true) or a file (false).
- `lastModified` (string): The last modification time of the file or folder in ISO 8601 format.

### 2. `/file-content`

**Method:** GET

**Description:** This endpoint allows you to download the content of a specific file.

**Query Parameters:**
- `fileName` (string): The name of the file you want to download.

**Response:**
The response will be the content of the file with the appropriate `Content-Disposition` header set, allowing the browser to prompt for download with the file's original name.
