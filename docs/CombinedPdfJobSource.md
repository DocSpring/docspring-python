# CombinedPdfJobSource

A combined PDF's PDF.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Must be `combined_pdf`. | [default to 'combined_pdf']
**id** | **str** | The ID of the custom file, submission, combined PDF or job. | 
**filename** | **str** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional] 

## Example

```python
from docspring.models.combined_pdf_job_source import CombinedPdfJobSource

# TODO update the JSON string below
json = "{}"
# create an instance of CombinedPdfJobSource from a JSON string
combined_pdf_job_source_instance = CombinedPdfJobSource.from_json(json)
# print the JSON string representation of the object
print(CombinedPdfJobSource.to_json())

# convert the object into a dict
combined_pdf_job_source_dict = combined_pdf_job_source_instance.to_dict()
# create an instance of CombinedPdfJobSource from a dict
combined_pdf_job_source_from_dict = CombinedPdfJobSource.from_dict(combined_pdf_job_source_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


