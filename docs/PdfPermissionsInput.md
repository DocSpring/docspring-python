# PdfPermissionsInput

What someone who opens a PDF without its owner password can do. Everything is allowed by default.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_print** | **bool** | Print the PDF. | [optional] 
**copy** | **bool** | Copy its text and images. | [optional] 
**modify** | **bool** | Change it, fill its forms and assemble its pages. | [optional] 
**annotate** | **bool** | Add comments and annotations. | [optional] 

## Example

```python
from docspring.models.pdf_permissions_input import PdfPermissionsInput

# TODO update the JSON string below
json = "{}"
# create an instance of PdfPermissionsInput from a JSON string
pdf_permissions_input_instance = PdfPermissionsInput.from_json(json)
# print the JSON string representation of the object
print(PdfPermissionsInput.to_json())

# convert the object into a dict
pdf_permissions_input_dict = pdf_permissions_input_instance.to_dict()
# create an instance of PdfPermissionsInput from a dict
pdf_permissions_input_from_dict = PdfPermissionsInput.from_dict(pdf_permissions_input_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


