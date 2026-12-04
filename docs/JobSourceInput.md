# JobSourceInput

A file a job reads.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Must be `base64`. | [default to 'base64']
**id** | **str** | The ID of the custom file, submission, combined PDF or job. | 
**filename** | **str** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional] 
**file** | **int** | For a `job` input, which of its files to read (1 is the first). Default 1. | [optional] 
**cache_id** | **str** | For an `upload` input, the `fields.key` from GET /uploads/presign, once you've uploaded the file to its URL. Up to 100 MB. | 
**url** | **str** | For a `url` input, the URL to download the file from. Removed once the job expires. | 
**data** | **str** | For a `base64` input, the file's bytes in base64. Up to 7 MB once decoded: upload bigger files (GET /uploads/presign). A job never returns it. | 

## Example

```python
from docspring.models.job_source_input import JobSourceInput

# TODO update the JSON string below
json = "{}"
# create an instance of JobSourceInput from a JSON string
job_source_input_instance = JobSourceInput.from_json(json)
# print the JSON string representation of the object
print(JobSourceInput.to_json())

# convert the object into a dict
job_source_input_dict = job_source_input_instance.to_dict()
# create an instance of JobSourceInput from a dict
job_source_input_from_dict = JobSourceInput.from_dict(job_source_input_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


