# TemplateDocument

A PDF template's PDF, or a Word template's Word document.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filename** | **str** | The file's name. Null until a `document_url` has been downloaded or an OpenDocument file converted. | 
**state** | [**TemplateDocumentState**](TemplateDocumentState.md) | `pending` while DocSpring processes the PDF, then `processed` (`ready` says when its pages are done too). `password_required`, `malformed_pdf` and `unknown_error` mean the PDF couldn't be processed, and `error_message` says why: upload it again or upload another one. `downloading` while DocSpring downloads a `document_url`, then as for an upload. `download_failed` means it couldn't be downloaded, and `error_message` says why. `converting` while DocSpring converts an OpenDocument file (.odt) uploaded to a Word template to a Word document, and `conversion_failed` when it couldn't, with `error_message` saying why. An XFA Form's PDF is `not_xfa_form` when it has no XFA form, and `unreadable_xfa_form` when its XFA form is incomplete or damaged. A template keeps its document while a new one is downloaded or converted, and when it couldn't be. A Word document is `processed` once it's uploaded, downloaded or converted. | 
**error_message** | **str** | Why the PDF couldn't be processed, or the document downloaded or converted, and how to fix it. Null unless `state` is an error. | 
**page_count** | **int** | 0 until the PDF has been processed. 0 for a Word document, whose pages depend on the data. | 
**md5** | **str** | The MD5 hash of the PDF. Null for a Word document. | 
**field_reimport_state** | [**FieldReimportState**](FieldReimportState.md) | Whether the fields are being re-imported from this PDF (`reimport_fields` when the PDF was replaced): `requested` while DocSpring processes the PDF, then `imported`, or `no_fields` when the PDF had no fillable fields and the template kept its fields. `none` when no re-import was asked for, or when it couldn't run (the PDF couldn't be processed, or the template was locked or published while it was). | 
**page_dimensions** | **List[List[float]]** | The width and height in PDF points of each page of the PDF, in the PDF's own order: with a `page_list`, page 1 of the generated PDFs is the page `page_list.pages[0]` names. Null until the PDF has been processed. | 
**has_fillable_fields** | **bool** | Whether the PDF has fillable form fields. Null until DocSpring has read the PDF, and for a Word document. | 
**page_processing_statuses** | [**List[TemplatePageProcessingStatus]**](TemplatePageProcessingStatus.md) | How processing is going on each page, in page order: its image, and its fields when DocSpring sets them up (`detect_fields` when the template was created). `state` becomes `processed` once every page is done. Empty until DocSpring has read the PDF, for PDFs uploaded before DocSpring recorded page statuses, and for a Word document. | 
**field_logic_status** | [**TemplateFieldLogicStatus**](TemplateFieldLogicStatus.md) | AI field setup's last step, which reads the whole form once every page is done and can still rename fields and add conditional logic and required fields: `pending` or `processing` until it finishes, then `processed`, `failed` or `skipped`. Null until every page is done, and when there's no logic step to run (`field_logic` is `none`, or the PDF has no fields). Null for a Word document. | 
**download_url** | **str** | A temporary link to download the PDF. Null for a Word document (use `permanent_url`). | 
**permanent_url** | **str** | A link to download the file that doesn't expire. Null until a PDF has been processed. A Word document's is built from the template's current document when it's downloaded. | 

## Example

```python
from docspring.models.template_document import TemplateDocument

# TODO update the JSON string below
json = "{}"
# create an instance of TemplateDocument from a JSON string
template_document_instance = TemplateDocument.from_json(json)
# print the JSON string representation of the object
print(TemplateDocument.to_json())

# convert the object into a dict
template_document_dict = template_document_instance.to_dict()
# create an instance of TemplateDocument from a dict
template_document_from_dict = TemplateDocument.from_dict(template_document_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


