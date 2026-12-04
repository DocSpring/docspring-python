# EncryptPdfRequest

The PDF, and the passwords and permissions to encrypt it with (AES-256).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | 
**metadata** | **Dict[str, object]** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] 
**expires_in** | **int** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] 
**user_password** | **str** | The password the PDF needs to open. Without it, the PDF opens without one and the permissions still apply. | [optional] 
**owner_password** | **str** | The password that lifts the permissions. Without it, a random one that nobody knows. | [optional] 
**permissions** | [**PdfPermissionsInput**](PdfPermissionsInput.md) | What someone who opens the PDF can do. Everything is allowed by default. | [optional] 

## Example

```python
from docspring.models.encrypt_pdf_request import EncryptPdfRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EncryptPdfRequest from a JSON string
encrypt_pdf_request_instance = EncryptPdfRequest.from_json(json)
# print the JSON string representation of the object
print(EncryptPdfRequest.to_json())

# convert the object into a dict
encrypt_pdf_request_dict = encrypt_pdf_request_instance.to_dict()
# create an instance of EncryptPdfRequest from a dict
encrypt_pdf_request_from_dict = EncryptPdfRequest.from_dict(encrypt_pdf_request_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


