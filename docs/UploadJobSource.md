# UploadJobSource

A file you uploaded to the URL from GET /uploads/presign.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Must be `upload`. | [default to 'upload']
**cache_id** | **str** | For an `upload` input, the `fields.key` from GET /uploads/presign, once you've uploaded the file to its URL. Up to 100 MB. | 
**filename** | **str** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional] 

## Example

```python
from docspring.models.upload_job_source import UploadJobSource

# TODO update the JSON string below
json = "{}"
# create an instance of UploadJobSource from a JSON string
upload_job_source_instance = UploadJobSource.from_json(json)
# print the JSON string representation of the object
print(UploadJobSource.to_json())

# convert the object into a dict
upload_job_source_dict = upload_job_source_instance.to_dict()
# create an instance of UploadJobSource from a dict
upload_job_source_from_dict = UploadJobSource.from_dict(upload_job_source_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


