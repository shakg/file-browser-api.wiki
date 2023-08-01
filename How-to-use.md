
## How to Use

To use this Go File Browser API, you need to provide two command-line arguments when starting the server:

```bash
./filebrowser <folderPath> <PORT>
```

- `<folderPath>`: The absolute or relative path to the folder you want to browse. This folder's metadata will be served through the `/folder-metadata` endpoint.

- `<PORT>`: The port number on which the server will run.
