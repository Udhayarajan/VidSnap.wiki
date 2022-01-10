Apart from crashlytics there are a few things used in this project using firebase.

## Remote Config:
1. new_code & new_version -> version code & version of latest build. Used in check for update system
2. share_message -> Text message that gets displayed while using app share option. eg: "Hey, check out new open source, social media video downloader from" 
3. insta_cookies -> Instagram server automatically blocks the IP of a client if lots of API request is made from a particular client. After blocking it requires login to even download public video. This limitation reduces the user's experience. Here insta_cookies is a temporary Instagram account's cookies.
4. share_link & update_link -> link need to be redirected upon sharing or user trying to update the app.
5. change_log -> Things that are changed in the updated application.

## Realtime Database:
Used to get feedback and bug reports.