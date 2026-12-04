# PDFToImagesRequest

The PDF, and how to render its pages. Each page becomes one image file, up to 100 pages a job. A submission's page images are free with POST /submissions/{submission_id}/generate_files.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | 
**metadata** | **Dict[str, object]** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] 
**expires_in** | **int** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] 
**format** | [**ImageFormat**](ImageFormat.md) | `png` (the default) or `jpg`. | [optional] 
**dpi** | **int** | The images' resolution in dots per inch. Default 150 (1275 by 1650 pixels for a Letter page). | [optional] 
**quality** | **int** | For `jpg` only (a 422 with `png`), from 1 (smallest) to 100 (best). Default 90. | [optional] 
**pages** | **str** | The pages to use, such as `1-3,5,8-z` (`z` is the last page). Default every page. | [optional] 

## Example

```python
from docspring.models.pdfto_images_request import PDFToImagesRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PDFToImagesRequest from a JSON string
pdfto_images_request_instance = PDFToImagesRequest.from_json(json)
# print the JSON string representation of the object
print(PDFToImagesRequest.to_json())

# convert the object into a dict
pdfto_images_request_dict = pdfto_images_request_instance.to_dict()
# create an instance of PDFToImagesRequest from a dict
pdfto_images_request_from_dict = PDFToImagesRequest.from_dict(pdfto_images_request_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


