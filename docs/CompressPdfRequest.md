# CompressPdfRequest

The PDF to compress. Compression is lossless: streams are recompressed and objects packed, and images keep their quality. A PDF that can't be made smaller comes back as it was.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | 
**metadata** | **Dict[str, object]** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] 
**expires_in** | **int** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] 

## Example

```python
from docspring.models.compress_pdf_request import CompressPdfRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CompressPdfRequest from a JSON string
compress_pdf_request_instance = CompressPdfRequest.from_json(json)
# print the JSON string representation of the object
print(CompressPdfRequest.to_json())

# convert the object into a dict
compress_pdf_request_dict = compress_pdf_request_instance.to_dict()
# create an instance of CompressPdfRequest from a dict
compress_pdf_request_from_dict = CompressPdfRequest.from_dict(compress_pdf_request_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


