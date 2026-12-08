# SlackNotificationList

A page of Slack notifications, newest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[SlackNotification]**](SlackNotification.md) | The items on this page. | 
**next_cursor** | **str** | Pass it as `cursor` to get the next page. Null on the last page. | 

## Example

```python
from docspring.models.slack_notification_list import SlackNotificationList

# TODO update the JSON string below
json = "{}"
# create an instance of SlackNotificationList from a JSON string
slack_notification_list_instance = SlackNotificationList.from_json(json)
# print the JSON string representation of the object
print(SlackNotificationList.to_json())

# convert the object into a dict
slack_notification_list_dict = slack_notification_list_instance.to_dict()
# create an instance of SlackNotificationList from a dict
slack_notification_list_from_dict = SlackNotificationList.from_dict(slack_notification_list_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


