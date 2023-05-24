## UserProfile

* Username
* Lastname
* Firstname
* AvatarUrl

## Post

* fkUserId
* Text
* MediaUrl

## Comment

* fkUserId
* fkPostId
* Text

## Like

* fkUserId
* fkPostId

## TagLookup

* Text

## Tag

* fkTagLookupId
* fkPostId

## Chat

* fkUserId
* fkRecievingUserId
* Text
* DateTime

## NotificationTypeLookup

* Text

## Notification

* fkPostId
* fkNotificationTypeLookupId
* fkActionId
* fkUserId
* Text

## Followers

* fkUserId
* fkFollowingUserId
