# CustomFileJobSource

A custom file you uploaded (POST /custom_files).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Must be `custom_file`. | [default to 'custom_file']
**id** | **str** | The ID of the custom file, submission, combined PDF or job. | 
**filename** | **str** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional] 

## Example

```python
from docspring.models.custom_file_job_source import CustomFileJobSource

# TODO update the JSON string below
json = "{}"
# create an instance of CustomFileJobSource from a JSON string
custom_file_job_source_instance = CustomFileJobSource.from_json(json)
# print the JSON string representation of the object
print(CustomFileJobSource.to_json())

# convert the object into a dict
custom_file_job_source_dict = custom_file_job_source_instance.to_dict()
# create an instance of CustomFileJobSource from a dict
custom_file_job_source_from_dict = CustomFileJobSource.from_dict(custom_file_job_source_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


