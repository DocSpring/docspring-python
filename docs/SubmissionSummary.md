# SubmissionSummary

A submission in a list: its template, state, test or live, metadata and timestamps, with its data and files when you ask for them. Get a submission by its ID for its signature requests, uploads and page images.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The submission's ID. | 
**template_id** | **str** | Null once the template has been permanently deleted. | 
**template_type** | [**TemplateType**](TemplateType.md) | The template's type: `pdf`, `html` or `docx`. | 
**template_version** | **str** | The published version of the template the submission used. Null for the draft. | 
**batch_id** | **str** | The ID of the batch the submission was created in. | 
**source** | [**SubmissionSource**](SubmissionSource.md) | `api`: created with the API. `web`: a web form. `reprocess`: a copy of another submission, made to generate its PDF again. | 
**state** | [**SubmissionState**](SubmissionState.md) | `pending` until the files have been generated, then `processed`. `waiting_for_signature_requests` until every signature request is completed. `insufficient_credits`: waiting for credits; `error_message` says whether the files are generated once you add them. `account_suspended`: waiting for the account to be reactivated, for up to 30 days. Waiting ends in `error` if it's discarded or takes over 30 days. Every other state is final, with no files: `invalid_data` (the data doesn't match the template's fields: see `data_errors`), `declined` (a signature request was declined), `cancelled` (you cancelled its signature requests), and the states where generating the files failed, which have an `error_message`: `syntax_error` (a mistake in an HTML template's Liquid or SCSS, or in a Word template's tags), `image_download_failed` or `image_processing_failed` (an image in the data or the template couldn't be downloaded or read) and `error` (anything else). Older submissions can also be `license_revoked` or `accidental`. | 
**test** | **bool** | Test PDFs have a watermark and are free. Live PDFs use credits. Submissions made with a test API token are always test submissions, and the demo API token's are always live. | 
**editable** | **bool** | `true` keeps the PDF's text and check fields fillable and leaves an empty signature field where a signature or initials field has no signature, and `false` flattens every field. Left out, the template decides: its `editable_submissions` setting, or each field's own Editable option. A response shows the template's setting when the request left this out. Can't be `true` with `signature_requests`. | 
**data** | **Dict[str, object]** | The submission's data, with the values entered in completed signature requests. Null unless you pass `include_data=true`. Empty once the submission has expired. | 
**data_errors** | [**List[ErrorDetail]**](ErrorDetail.md) | Why the data doesn't match the template's fields, when `state` is `invalid_data`: the same details as the 422 response that recorded it, with pointers into the request that created the submission (`/data/name`). Cleared once the submission has expired. | 
**error_message** | **str** | Why the PDF couldn't be generated, when `state` is `error`. | 
**metadata** | **Dict[str, object]** | Your own data about the submission, such as an ID from your app. It isn't printed on the PDF. Two keys also change the PDF: `pdf_filename` names its file (`files.pdf.filename`, and its download), and `pdf_title` is its title in the PDF's document properties (and an HTML template's `&lt;title&gt;`, unless its HTML has one). Without `pdf_title`, the title is the template's name. In `pdf_filename`, a `.pdf` ending is removed, each run of characters other than letters, digits, `-`, `_` and `.` becomes one `_`, and the first 128 characters are kept, then `.pdf` is added. Without it, the file is named after the submission's ID (`sub_1234567890abcdef01.pdf`). | 
**files** | [**SubmissionFiles**](SubmissionFiles.md) | Empty unless you pass `include_files=true`: then the generated files, as when you get the submission, without the `png` pages' links (`files.png.pages` is null). Get the submission for its page images. | 
**expired** | **bool** | An expired submission's data, metadata, password and files have been deleted, along with its signature requests and audit trail. | 
**expires_at** | **datetime** | When the submission expires. Null if it's kept until you delete it. | 
**processed_at** | **datetime** | When the PDF was generated. Null until then. | 
**created_at** | **datetime** | When the submission was created. | 
**updated_at** | **datetime** | When the submission was last updated. | 

## Example

```python
from docspring.models.submission_summary import SubmissionSummary

# TODO update the JSON string below
json = "{}"
# create an instance of SubmissionSummary from a JSON string
submission_summary_instance = SubmissionSummary.from_json(json)
# print the JSON string representation of the object
print(SubmissionSummary.to_json())

# convert the object into a dict
submission_summary_dict = submission_summary_instance.to_dict()
# create an instance of SubmissionSummary from a dict
submission_summary_from_dict = SubmissionSummary.from_dict(submission_summary_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


