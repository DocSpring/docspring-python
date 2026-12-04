# RotatePagesRequest

The PDF, and the pages to rotate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | 
**metadata** | **Dict[str, object]** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] 
**expires_in** | **int** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] 
**angle** | **int** | Degrees to rotate each page clockwise (-90 is anticlockwise), added to its current rotation. | 
**pages** | **str** | The pages to use, such as `1-3,5,8-z` (`z` is the last page). Default every page. | [optional] 

## Example

```python
from docspring.models.rotate_pages_request import RotatePagesRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RotatePagesRequest from a JSON string
rotate_pages_request_instance = RotatePagesRequest.from_json(json)
# print the JSON string representation of the object
print(RotatePagesRequest.to_json())

# convert the object into a dict
rotate_pages_request_dict = rotate_pages_request_instance.to_dict()
# create an instance of RotatePagesRequest from a dict
rotate_pages_request_from_dict = RotatePagesRequest.from_dict(rotate_pages_request_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


