# JobFile

A file a job made.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**download_url** | **str** | A temporary link to download the file. Get the job again for a new one. | 
**filename** | **str** | The file's name, such as `contract-1.pdf` or `contract-page-3.png`. | 
**content_type** | **str** | The file's media type, such as `application/pdf` or `image/png`. | 
**size** | **int** | The file's size in bytes. | 
**sha256** | **str** | The SHA-256 hash of the file. | 
**pages** | **List[int]** | The input's pages in this file, such as `[3]` for page 3's image or `[1, 2, 3]` for the first part of a split. Null when the file isn't made from particular pages. | 

## Example

```python
from docspring.models.job_file import JobFile

# TODO update the JSON string below
json = "{}"
# create an instance of JobFile from a JSON string
job_file_instance = JobFile.from_json(json)
# print the JSON string representation of the object
print(JobFile.to_json())

# convert the object into a dict
job_file_dict = job_file_instance.to_dict()
# create an instance of JobFile from a dict
job_file_from_dict = JobFile.from_dict(job_file_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


