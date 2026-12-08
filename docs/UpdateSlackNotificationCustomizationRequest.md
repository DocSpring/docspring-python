# UpdateSlackNotificationCustomizationRequest

The template's changes to the account Slack notification, replacing any it had. Each setting you send is changed for this template, and the ones you leave out follow the account Slack notification. `enabled: false` stops it posting for this template; left out, it posts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | Whether it posts messages. DocSpring turns a Slack notification off after 3 days of failed messages, or straight away when Slack says its webhook no longer works, such as when the channel was archived or the webhook removed. | [optional] 
**events** | [**List[SlackNotificationEvent]**](SlackNotificationEvent.md) | The events it posts a message for. Each one is posted when a webhook for the same event would be sent. A new Slack notification posts for `submission.processed` only. | [optional] 
**messages** | **Dict[str, str]** | Your own message for any of the events, by event name, such as `{"submission.failed": "{{ template.name }} failed: {{ submission.error }}"}`. An event without one posts its default message. Each message is a Liquid template with the variables `account.name`, `template.name`, `template.id`, `template.url`, `submission.id`, `submission.url`, `submission.document` ("PDF" or "Word document"), `submission.error` (why a submission failed), `event.name`, the submission's values as `data.&lt;field name&gt;` (`data["field name"]` for a name with spaces) and its metadata as `metadata.&lt;key&gt;`. A signature request's events also have `signer.name`, `signer.email` and `signer.description`, such as "Ada Lovelace (ada@example.com)". The text is Slack's mrkdwn, so it can use `*bold*` and `&lt;url|text&gt;` links. Every value a variable prints is escaped, so it shows as text and never as a mention or a link. Sending `messages` replaces all of them. | [optional] 
**include_links** | **bool** | Whether each message has links under it to the submission in the dashboard, and to its files once they're generated. True for a new Slack notification. | [optional] 
**submission_type** | [**SlackNotificationSubmissionType**](SlackNotificationSubmissionType.md) | Which submissions post messages: `live`, `test` or `all`. A new Slack notification posts for `live` submissions. | [optional] 

## Example

```python
from docspring.models.update_slack_notification_customization_request import UpdateSlackNotificationCustomizationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateSlackNotificationCustomizationRequest from a JSON string
update_slack_notification_customization_request_instance = UpdateSlackNotificationCustomizationRequest.from_json(json)
# print the JSON string representation of the object
print(UpdateSlackNotificationCustomizationRequest.to_json())

# convert the object into a dict
update_slack_notification_customization_request_dict = update_slack_notification_customization_request_instance.to_dict()
# create an instance of UpdateSlackNotificationCustomizationRequest from a dict
update_slack_notification_customization_request_from_dict = UpdateSlackNotificationCustomizationRequest.from_dict(update_slack_notification_customization_request_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


