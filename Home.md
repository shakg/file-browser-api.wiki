

## Example Usage

To start the server and browse a folder located at `/path/to/your/folder` on port 8080, run the following command:

```bash
./filebrowser /path/to/your/folder 8080
```

You can then access the endpoints:

- `http://localhost:8080/folder-metadata?path=/path/to/your/folder`
- `http://localhost:8080/file-content?fileName=yourfile.txt`

Please replace `/path/to/your/folder` with the actual path to the folder you want to browse and `yourfile.txt` with the name of the file you want to download.

Remember to test the API with your desired folder and file paths to ensure it meets your requirements.

## Known Issues
> TESTS ARE FAILING, NEED TO REFACTOR TESTS% 