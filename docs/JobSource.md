# JobSource

A file a job reads.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**JobSourceType**](JobSourceType.md) | Where the file comes from: a custom file (POST /custom_files), a submission's or combined PDF's PDF, a file another job made, a file you uploaded (GET /uploads/presign), a URL to download, or the file itself in `data`. | 
**id** | **str** | The ID of the custom file, submission, combined PDF or job. | [optional] 
**file** | **int** | For a `job` input, which of its files to read (1 is the first). Default 1. | [optional] 
**cache_id** | **str** | For an `upload` input, the `fields.key` from GET /uploads/presign, once you've uploaded the file to its URL. Up to 100 MB. | [optional] 
**url** | **str** | For a `url` input, the URL to download the file from. Removed once the job expires. | [optional] 
**data** | **str** | For a `base64` input, the file's bytes in base64. Up to 7 MB once decoded: upload bigger files (GET /uploads/presign). A job never returns it. | [optional] 
**filename** | **str** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional] 

## Example

```python
from docspring.models.job_source import JobSource

# TODO update the JSON string below
json = "{}"
# create an instance of JobSource from a JSON string
job_source_instance = JobSource.from_json(json)
# print the JSON string representation of the object
print(JobSource.to_json())

# convert the object into a dict
job_source_dict = job_source_instance.to_dict()
# create an instance of JobSource from a dict
job_source_from_dict = JobSource.from_dict(job_source_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


