# FlattenPdfRequest

The PDF whose form fields and annotations become part of its pages, so they can't be changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | 
**metadata** | **Dict[str, object]** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] 
**expires_in** | **int** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] 

## Example

```python
from docspring.models.flatten_pdf_request import FlattenPdfRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FlattenPdfRequest from a JSON string
flatten_pdf_request_instance = FlattenPdfRequest.from_json(json)
# print the JSON string representation of the object
print(FlattenPdfRequest.to_json())

# convert the object into a dict
flatten_pdf_request_dict = flatten_pdf_request_instance.to_dict()
# create an instance of FlattenPdfRequest from a dict
flatten_pdf_request_from_dict = FlattenPdfRequest.from_dict(flatten_pdf_request_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


