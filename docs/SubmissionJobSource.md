# SubmissionJobSource

A submission's PDF.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Must be `submission`. | [default to 'submission']
**id** | **str** | The ID of the custom file, submission, combined PDF or job. | 
**filename** | **str** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional] 

## Example

```python
from docspring.models.submission_job_source import SubmissionJobSource

# TODO update the JSON string below
json = "{}"
# create an instance of SubmissionJobSource from a JSON string
submission_job_source_instance = SubmissionJobSource.from_json(json)
# print the JSON string representation of the object
print(SubmissionJobSource.to_json())

# convert the object into a dict
submission_job_source_dict = submission_job_source_instance.to_dict()
# create an instance of SubmissionJobSource from a dict
submission_job_source_from_dict = SubmissionJobSource.from_dict(submission_job_source_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


