# SlackNotificationCustomization

A template's changes to an account Slack notification.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | Whether the account Slack notification posts for this template. It also needs to be on itself (`enabled`). | 
**customized** | [**List[SlackNotificationSetting]**](SlackNotificationSetting.md) | The settings this template changes. The others follow the account Slack notification. | 
**created_at** | **datetime** | When the template first changed the Slack notification. | 
**updated_at** | **datetime** | When the template's changes last changed. | 

## Example

```python
from docspring.models.slack_notification_customization import SlackNotificationCustomization

# TODO update the JSON string below
json = "{}"
# create an instance of SlackNotificationCustomization from a JSON string
slack_notification_customization_instance = SlackNotificationCustomization.from_json(json)
# print the JSON string representation of the object
print(SlackNotificationCustomization.to_json())

# convert the object into a dict
slack_notification_customization_dict = slack_notification_customization_instance.to_dict()
# create an instance of SlackNotificationCustomization from a dict
slack_notification_customization_from_dict = SlackNotificationCustomization.from_dict(slack_notification_customization_dict)
```
[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


