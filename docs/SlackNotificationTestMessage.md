# SlackNotificationTestMessage

A test message that was posted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** | The Slack channel and workspace the test message was posted to, such as "#errors in Acme". Null for a Slack notification that was given a webhook URL. | 

## Example

```python
from docspring.models.slack_notification_test_message import SlackNotificationTestMessage

# TODO update the JSON string below
json = "{}"
# create an instance of SlackNotificationTestMessage from a JSON string
slack_notification_test_message_instance = SlackNotificationTestMessage.from_json(json)
# print the JSON string representation of the object
print(SlackNotificationTestMessage.to_json())

# convert the object into a dict
slack_notification_test_message_dict = slack_notification_test_message_instance.to_dict()
# create an instance of SlackNotificationTestMessage from a dict
slack_notification_test_message_from_dict = SlackNotificationTestMessage.from_dict(slack_notification_test_message_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


