# JobPageMargin

A page's margins.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**top** | **str** | A length with a unit (`in`, `cm`, `mm` or `px`), such as `0.5in` or `20mm`. | [optional] 
**right** | **str** | A length with a unit (`in`, `cm`, `mm` or `px`), such as `0.5in` or `20mm`. | [optional] 
**bottom** | **str** | A length with a unit (`in`, `cm`, `mm` or `px`), such as `0.5in` or `20mm`. | [optional] 
**left** | **str** | A length with a unit (`in`, `cm`, `mm` or `px`), such as `0.5in` or `20mm`. | [optional] 

## Example

```python
from docspring.models.job_page_margin import JobPageMargin

# TODO update the JSON string below
json = "{}"
# create an instance of JobPageMargin from a JSON string
job_page_margin_instance = JobPageMargin.from_json(json)
# print the JSON string representation of the object
print(JobPageMargin.to_json())

# convert the object into a dict
job_page_margin_dict = job_page_margin_instance.to_dict()
# create an instance of JobPageMargin from a dict
job_page_margin_from_dict = JobPageMargin.from_dict(job_page_margin_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


