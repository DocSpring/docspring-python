# JobFileJobSource

A file another job made, to run several tools one after another.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Must be `job`. | [default to 'job']
**id** | **str** | The ID of the custom file, submission, combined PDF or job. | 
**file** | **int** | For a `job` input, which of its files to read (1 is the first). Default 1. | [optional] 
**filename** | **str** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional] 

## Example

```python
from docspring.models.job_file_job_source import JobFileJobSource

# TODO update the JSON string below
json = "{}"
# create an instance of JobFileJobSource from a JSON string
job_file_job_source_instance = JobFileJobSource.from_json(json)
# print the JSON string representation of the object
print(JobFileJobSource.to_json())

# convert the object into a dict
job_file_job_source_dict = job_file_job_source_instance.to_dict()
# create an instance of JobFileJobSource from a dict
job_file_job_source_from_dict = JobFileJobSource.from_dict(job_file_job_source_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


