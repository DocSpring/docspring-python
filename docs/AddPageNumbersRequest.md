# AddPageNumbersRequest

The PDF, and where to put the page numbers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | 
**metadata** | **Dict[str, object]** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] 
**expires_in** | **int** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] 
**text** | **str** | The label, where `{page}` is the page's number and `{total}` the last number. Default `Page {page} of {total}`. Latin letters, numbers and punctuation (the Windows-1252 characters). | [optional] 
**position** | [**PageNumberPosition**](PageNumberPosition.md) | Where the number goes. Default `bottom_center`. | [optional] 
**font_size** | **float** | The text's size in points. Default 10. | [optional] 
**start_at** | **int** | The first numbered page's number. Default 1. | [optional] 
**pages** | **str** | The pages to number, such as `2-z` to skip a cover page. Default every page. | [optional] 

## Example

```python
from docspring.models.add_page_numbers_request import AddPageNumbersRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AddPageNumbersRequest from a JSON string
add_page_numbers_request_instance = AddPageNumbersRequest.from_json(json)
# print the JSON string representation of the object
print(AddPageNumbersRequest.to_json())

# convert the object into a dict
add_page_numbers_request_dict = add_page_numbers_request_instance.to_dict()
# create an instance of AddPageNumbersRequest from a dict
add_page_numbers_request_from_dict = AddPageNumbersRequest.from_dict(add_page_numbers_request_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


