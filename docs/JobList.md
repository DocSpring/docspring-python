# JobList

A page of jobs, newest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Job]**](Job.md) | The items on this page. | 
**next_cursor** | **str** | Pass it as `cursor` to get the next page. Null on the last page. | 

## Example

```python
from docspring.models.job_list import JobList

# TODO update the JSON string below
json = "{}"
# create an instance of JobList from a JSON string
job_list_instance = JobList.from_json(json)
# print the JSON string representation of the object
print(JobList.to_json())

# convert the object into a dict
job_list_dict = job_list_instance.to_dict()
# create an instance of JobList from a dict
job_list_from_dict = JobList.from_dict(job_list_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


