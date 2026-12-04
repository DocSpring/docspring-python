# Job

A PDF tool that DocSpring ran on your files: split a PDF, render its pages as images, encrypt it, add a watermark, convert HTML or Markdown to PDF, and so on. Create one with the tool's endpoint (POST /jobs/split_pdf, ...). Its files are kept until it expires: `expires_in` seconds after it finishes, or else by the account's expiry setting for the PDF tools.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The job's ID. | 
**operation** | [**JobOperation**](JobOperation.md) | The tool the job runs, from the endpoint that created it (`split_pdf` for POST /jobs/split_pdf). | 
**state** | [**JobState**](JobState.md) | `pending` until the job has run, then `processed`, or `error` when it couldn't run (`error_message` says why). | 
**inputs** | [**List[JobSource]**](JobSource.md) | The files the job reads, in order. Empty for an html_to_pdf or markdown_to_pdf job whose request sent the document itself. | 
**options** | [**JobOptions**](JobOptions.md) | The tool's options, as they were sent. Passwords are never shown, and options left out aren't either. | 
**files** | [**List[JobFile]**](JobFile.md) | The files the job made, in order. Empty until it has run, and once it has expired. | 
**credits** | **int** | The credits the job used: one unit of the tool's price for up to 10 pages, more for longer or larger files. Null until it has run. | 
**metadata** | **Dict[str, object]** | Your own data about the job, such as an ID from your app. Up to 50 keys. | 
**error_message** | **str** | Why the job couldn't run, when `state` is `error`. | 
**expired** | **bool** | An expired job's files, metadata and input URLs have been deleted. | 
**expires_at** | **datetime** | When the job's files are deleted. Null until it finishes. | 
**processed_at** | **datetime** | When the job ran. Null until then. | 
**created_at** | **datetime** | When the job was created. | 
**updated_at** | **datetime** | When the job was last updated. | 

## Example

```python
from docspring.models.job import Job

# TODO update the JSON string below
json = "{}"
# create an instance of Job from a JSON string
job_instance = Job.from_json(json)
# print the JSON string representation of the object
print(Job.to_json())

# convert the object into a dict
job_dict = job_instance.to_dict()
# create an instance of Job from a dict
job_from_dict = Job.from_dict(job_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


