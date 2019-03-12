# Notifications
- [API documentation](#api-documentation)
- [Definitions](#definitions)
- [Manage notifications](#manage-notifications)
- [Display notifications](#display-notifications)

## API documentation
* https://developers.google.com/admin-sdk/directory/v1/reference/notifications

## Definitions
```
<NotificationID> ::= <String>
```
## Manage notifications
```
gam update notification|notifications [(id all)|(id <NotificationID>)*] unread|read|unreadonly
gam delete notification|notifications [(id all)|(id <NotificationID>)*] [unreadonly|unread|read]
```
## Display notifications
```
gam info notification|notifications [unread|read|unreadonly]
```
