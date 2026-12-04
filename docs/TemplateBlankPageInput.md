# TemplateBlankPageInput

A blank page added to a PDF template.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**width** | **float** | The page's width in PDF points. | 
**height** | **float** | The page's height in PDF points. | 

## Example

```python
from docspring.models.template_blank_page_input import TemplateBlankPageInput

# TODO update the JSON string below
json = "{}"
# create an instance of TemplateBlankPageInput from a JSON string
template_blank_page_input_instance = TemplateBlankPageInput.from_json(json)
# print the JSON string representation of the object
print(TemplateBlankPageInput.to_json())

# convert the object into a dict
template_blank_page_input_dict = template_blank_page_input_instance.to_dict()
# create an instance of TemplateBlankPageInput from a dict
template_blank_page_input_from_dict = TemplateBlankPageInput.from_dict(template_blank_page_input_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


