# TemplateBlankPage

A blank page added to a PDF template.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**width** | **float** | The page's width in PDF points. | 
**height** | **float** | The page's height in PDF points. | 

## Example

```python
from docspring.models.template_blank_page import TemplateBlankPage

# TODO update the JSON string below
json = "{}"
# create an instance of TemplateBlankPage from a JSON string
template_blank_page_instance = TemplateBlankPage.from_json(json)
# print the JSON string representation of the object
print(TemplateBlankPage.to_json())

# convert the object into a dict
template_blank_page_dict = template_blank_page_instance.to_dict()
# create an instance of TemplateBlankPage from a dict
template_blank_page_from_dict = TemplateBlankPage.from_dict(template_blank_page_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


