# UrlJobSource

A file to download from a URL (up to 100 MB).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Must be `url`. | [default to 'url']
**url** | **str** | For a `url` input, the URL to download the file from. Removed once the job expires. | 
**filename** | **str** | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional] 

## Example

```python
from docspring.models.url_job_source import UrlJobSource

# TODO update the JSON string below
json = "{}"
# create an instance of UrlJobSource from a JSON string
url_job_source_instance = UrlJobSource.from_json(json)
# print the JSON string representation of the object
print(UrlJobSource.to_json())

# convert the object into a dict
url_job_source_dict = url_job_source_instance.to_dict()
# create an instance of UrlJobSource from a dict
url_job_source_from_dict = UrlJobSource.from_dict(url_job_source_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


