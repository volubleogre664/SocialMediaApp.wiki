Social Media App

Nduduzo
- tensorflow, microsoft ML for the For You
- websockets
- MUI
- React and ASP.net API separate

Leon
- AWS S3 free storage

Sam
- boilerplate and repo for project

-  Microsoft Identity (Auth)
- Elastic Search

those nice things
- deployment (azure, aws)
- testing (nunit)
- build pipeline (linting)
- email verification
- redis cache
- external media storage service like AWS

TODOs

- [ ] Breakdown the functionalities in to tasks
	User Registration and Login
	- [ ] add Identity to as dep
	- [ ] Page (mui, post to endpoint)
	- [ ] Add Migration
	User Profile
	- [ ] Model (UserId, username, lastname, firstname, avatarUrl)
	Content Feed
	- [ ] Post
		- [ ] Model (UserId, Text, MediaUrl)
	- [ ] Comment
		- [ ] Model (PostId, Text, UserId)
	- [ ] Likes
		- [ ] Model (PostId, UserId)
	- [ ] Tags Lookup
		- [ ] Model (Text)
	- [ ] Tags
		- [ ] Model (TagsLookupId, PostId)
	Notificaction
	- [ ] Model (PostId, type(like or comment), ActionId, UserId?)
	Chat
	- [ ] Model (SenderId, ReceiverId, Text, DateTime)
	Followers
	- [ ] Model (UserId, FollowerId)

	Telemetry (User Interactions)
	- [ ] Hashtagging
	- [ ] Tracking friends
	
- [X] Create a repo housing both frontend and backend

