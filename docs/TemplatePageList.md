# TemplatePageList

The pages of a PDF template's generated PDFs, in order.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_pages** | **int** | The number of pages in the template's PDF (`document.page_count`). A list made for a PDF with another page count is refused. | 
**pages** | **List[int]** | The pages generated PDFs have, in order, each listed at most once: `1` to `source_pages` are the PDF's pages, and the numbers after them are the `blank_pages`, in that list's order. A page left out is deleted. | 
**blank_pages** | [**List[TemplateBlankPage]**](TemplateBlankPage.md) | The blank pages added to the template, each numbered in `pages` after the PDF's pages. Blank pages left out of `pages` are deleted, and keep their fields. | 

## Example

```python
from docspring.models.template_page_list import TemplatePageList

# TODO update the JSON string below
json = "{}"
# create an instance of TemplatePageList from a JSON string
template_page_list_instance = TemplatePageList.from_json(json)
# print the JSON string representation of the object
print(TemplatePageList.to_json())

# convert the object into a dict
template_page_list_dict = template_page_list_instance.to_dict()
# create an instance of TemplatePageList from a dict
template_page_list_from_dict = TemplatePageList.from_dict(template_page_list_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


