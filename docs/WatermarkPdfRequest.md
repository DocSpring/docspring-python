# WatermarkPdfRequest

The PDF, and the text to put across its pages.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | 
**metadata** | **Dict[str, object]** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] 
**expires_in** | **int** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] 
**text** | **str** | The watermark's text, such as `CONFIDENTIAL`. Latin letters, numbers and punctuation (the Windows-1252 characters). | 
**font_size** | **float** | The text's size in points. Default the largest size up to 96 that fits across the page. | [optional] 
**color** | **str** | The text color, such as `#cc0000`. Default `#888888`. | [optional] 
**opacity** | **float** | From 0.05 (faint) to 1 (solid). Default 0.25. | [optional] 
**angle** | **float** | Degrees to turn the text anticlockwise. Default 45. | [optional] 
**layer** | [**WatermarkLayer**](WatermarkLayer.md) | `over` the page content (the default), or `under` it, where opaque content hides it. | [optional] 
**pages** | **str** | The pages to use, such as `1-3,5,8-z` (`z` is the last page). Default every page. | [optional] 

## Example

```python
from docspring.models.watermark_pdf_request import WatermarkPdfRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WatermarkPdfRequest from a JSON string
watermark_pdf_request_instance = WatermarkPdfRequest.from_json(json)
# print the JSON string representation of the object
print(WatermarkPdfRequest.to_json())

# convert the object into a dict
watermark_pdf_request_dict = watermark_pdf_request_instance.to_dict()
# create an instance of WatermarkPdfRequest from a dict
watermark_pdf_request_from_dict = WatermarkPdfRequest.from_dict(watermark_pdf_request_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


