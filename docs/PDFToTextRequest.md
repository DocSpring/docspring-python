# PDFToTextRequest

The PDF whose text to extract into a .txt file. Scanned pages have no text (there's no OCR yet).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | 
**metadata** | **Dict[str, object]** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] 
**expires_in** | **int** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] 
**pages** | **str** | The pages to use, such as `1-3,5,8-z` (`z` is the last page). Default every page. | [optional] 

## Example

```python
from docspring.models.pdfto_text_request import PDFToTextRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PDFToTextRequest from a JSON string
pdfto_text_request_instance = PDFToTextRequest.from_json(json)
# print the JSON string representation of the object
print(PDFToTextRequest.to_json())

# convert the object into a dict
pdfto_text_request_dict = pdfto_text_request_instance.to_dict()
# create an instance of PDFToTextRequest from a dict
pdfto_text_request_from_dict = PDFToTextRequest.from_dict(pdfto_text_request_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


