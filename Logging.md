### How to upload files to Google Drive
This API upload your **specified local path** to **your google drive**.   
First, you must have Google account with Google Drive enabled.  
Second, enable Google Cloud project.      

If you want to know how to set it up, Follow this LINK.  
[How to set up environment - Korean](https://developers.google.com/drive/api/quickstart/python?hl=ko)  
[How to set up environment - English](https://developers.google.com/drive/api/quickstart/python)  

```python
import gdrive
from gerror import Error
err = gdrive.upload_to_drive(req_path)
if err != Error.NONE:
    False Logic 
```