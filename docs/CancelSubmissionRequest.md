# CancelSubmissionRequest

Why the signature requests are cancelled. The body can be left out.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | A sentence or two for the signers, shown as plain text in the email that tells them the request was cancelled. Links in it are broken up, as in an email message. | [optional] 

## Example

```python
from docspring.models.cancel_submission_request import CancelSubmissionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CancelSubmissionRequest from a JSON string
cancel_submission_request_instance = CancelSubmissionRequest.from_json(json)
# print the JSON string representation of the object
print(CancelSubmissionRequest.to_json())

# convert the object into a dict
cancel_submission_request_dict = cancel_submission_request_instance.to_dict()
# create an instance of CancelSubmissionRequest from a dict
cancel_submission_request_from_dict = CancelSubmissionRequest.from_dict(cancel_submission_request_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


