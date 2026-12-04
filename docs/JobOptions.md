# JobOptions

A job's options. Each tool has its own; a job has only its tool's.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pages** | **str** | The pages the tool used, such as `1-3,5,8-z`. | [optional] 
**pages_per_file** | **int** | split_pdf's pages per file. | [optional] 
**ranges** | **List[str]** | split_pdf's ranges, one per file. | [optional] 
**angle** | **float** | rotate_pages' turn in degrees clockwise, or watermark_pdf's angle in degrees anticlockwise. | [optional] 
**permissions** | [**PdfPermissions**](PdfPermissions.md) | encrypt_pdf's permissions. | [optional] 
**text** | **str** | watermark_pdf's text, or add_page_numbers' label. | [optional] 
**font_size** | **float** | The text's size in points. | [optional] 
**color** | **str** | watermark_pdf's text color. | [optional] 
**opacity** | **float** | watermark_pdf's opacity. | [optional] 
**layer** | **str** | Whether watermark_pdf put its text `over` or `under` the page content. | [optional] 
**position** | **str** | Where add_page_numbers put the numbers, such as `bottom_center`. | [optional] 
**start_at** | **int** | add_page_numbers' first number. | [optional] 
**format** | **str** | pdf_to_images' image format, `png` or `jpg`. | [optional] 
**dpi** | **int** | pdf_to_images' resolution in dots per inch. | [optional] 
**quality** | **int** | pdf_to_images' JPEG quality. | [optional] 
**page_size** | **str** | images_to_pdf's page size, or html_to_pdf's and markdown_to_pdf's paper size. | [optional] 
**width** | **str** | html_to_pdf's and markdown_to_pdf's custom page width. | [optional] 
**height** | **str** | html_to_pdf's and markdown_to_pdf's custom page height. | [optional] 
**landscape** | **bool** | Whether html_to_pdf or markdown_to_pdf turned the page on its side. | [optional] 
**margin** | **Dict[str, object]** | html_to_pdf's and markdown_to_pdf's page margins (`top`, `right`, `bottom`, `left`). | [optional] 
**print_background** | **bool** | Whether html_to_pdf or markdown_to_pdf printed the page's own background. | [optional] 
**engine** | **str** | The engine an html_to_pdf job asked for, `standard` or `chromium`. | [optional] 
**scale** | **float** | html_to_pdf's scale on Chromium. | [optional] 

## Example

```python
from docspring.models.job_options import JobOptions

# TODO update the JSON string below
json = "{}"
# create an instance of JobOptions from a JSON string
job_options_instance = JobOptions.from_json(json)
# print the JSON string representation of the object
print(JobOptions.to_json())

# convert the object into a dict
job_options_dict = job_options_instance.to_dict()
# create an instance of JobOptions from a dict
job_options_from_dict = JobOptions.from_dict(job_options_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


