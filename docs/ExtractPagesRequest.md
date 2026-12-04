# ExtractPagesRequest

The PDF, and the pages to put in the new one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | 
**metadata** | **Dict[str, object]** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] 
**expires_in** | **int** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] 
**pages** | **str** | The pages, in the order they go in the new PDF, such as `1-3,5` or `z-1` (every page backwards, `z` is the last page). A page can be listed twice. Pages left out are removed. | 

## Example

```python
from docspring.models.extract_pages_request import ExtractPagesRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ExtractPagesRequest from a JSON string
extract_pages_request_instance = ExtractPagesRequest.from_json(json)
# print the JSON string representation of the object
print(ExtractPagesRequest.to_json())

# convert the object into a dict
extract_pages_request_dict = extract_pages_request_instance.to_dict()
# create an instance of ExtractPagesRequest from a dict
extract_pages_request_from_dict = ExtractPagesRequest.from_dict(extract_pages_request_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


