# Base64JobSource

The file itself, in base64.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Must be `base64`. | [default to 'base64']
**data** | **str** | For a `base64` input, the file's bytes in base64. Up to 7 MB once decoded: upload bigger files (GET /uploads/presign). A job never returns it. | 
**filename** | **str** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional] 

## Example

```python
from docspring.models.base64_job_source import Base64JobSource

# TODO update the JSON string below
json = "{}"
# create an instance of Base64JobSource from a JSON string
base64_job_source_instance = Base64JobSource.from_json(json)
# print the JSON string representation of the object
print(Base64JobSource.to_json())

# convert the object into a dict
base64_job_source_dict = base64_job_source_instance.to_dict()
# create an instance of Base64JobSource from a dict
base64_job_source_from_dict = Base64JobSource.from_dict(base64_job_source_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


