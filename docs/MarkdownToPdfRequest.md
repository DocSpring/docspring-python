# MarkdownToPdfRequest

Markdown to convert to PDF, as `markdown` or as a file in `input` (one of them), with the page's settings. GitHub Flavored Markdown: tables, task lists, strikethrough and raw HTML. DocSpring's stylesheet for Markdown styles it, and your `css` is added after it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | [optional] 
**metadata** | **Dict[str, object]** | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional] 
**expires_in** | **int** | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional] 
**header_html** | **str** | HTML printed in each page's top margin. An element with the class `pageNumber`, `totalPages` or `date` gets the page's number, the number of pages or today's date. Give its text a `font-size`. | [optional] 
**footer_html** | **str** | HTML printed in each page's bottom margin, with the same classes as `header_html`. | [optional] 
**page_size** | [**JobPageSize**](JobPageSize.md) | The paper size. Default `Letter`. Don't send it with `width` and `height`. | [optional] 
**width** | **str** | A custom page's width, such as `8.5in` or `210mm`. Send it with `height`. | [optional] 
**height** | **str** | A custom page's height, such as `11in` or `297mm`. Send it with `width`. | [optional] 
**landscape** | **bool** | Turn the page on its side. Default false. | [optional] 
**margin** | [**JobPageMargin**](JobPageMargin.md) | The page's margins. Each side's default is `1in`. | [optional] 
**print_background** | **bool** | Print the page's own background (what `html` or `body` sets). Default false. | [optional] 
**markdown** | **str** | The Markdown. Up to 10 MB. The request body as a whole is limited to 10 MB too, so send a large document as a file in `input` (also up to 10 MB). | [optional] 
**css** | **str** | CSS added after DocSpring's stylesheet for Markdown, so its rules win: `h1 { font-family: Georgia, serif; }` changes the headings' font. | [optional] 

## Example

```python
from docspring.models.markdown_to_pdf_request import MarkdownToPdfRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MarkdownToPdfRequest from a JSON string
markdown_to_pdf_request_instance = MarkdownToPdfRequest.from_json(json)
# print the JSON string representation of the object
print(MarkdownToPdfRequest.to_json())

# convert the object into a dict
markdown_to_pdf_request_dict = markdown_to_pdf_request_instance.to_dict()
# create an instance of MarkdownToPdfRequest from a dict
markdown_to_pdf_request_from_dict = MarkdownToPdfRequest.from_dict(markdown_to_pdf_request_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


