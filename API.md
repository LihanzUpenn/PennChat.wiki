Routes for Sending Message, Images, audio, and video

| URI           | HTTP Method   |Request body (FormData)                    | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- |  ------------- |
| '/message'     | POST          | body {to ,from , message }                 | Send Message        |N/A|
| '/image'        | POST          | FormData {to, from, file(Object)}          | Send Images      |N/A|
| '/audio'        | POST          | FormData {to,from, file(Object) }  | Send audio     |N/A|
| '/video'       | POST          | FormData {to,from, file(Object)}   | Send video     |N/A|

Routes for getting Message, Images, audio, and video

| URI           | HTTP Method   |Request body (FormData)                    | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- |  ------------- |
| '/messagetest/:data'   | GET           | "{from: XXX, to: XXX}"               | Get all Messages|     [{from_host: "Bane" message_content: "ok" message_time: "2020-12-17T08:07:33.000Z" message_type: "text" mid: 2273 status: "read" time_raw: "2020-12-17 03:07:33" to_host: "Lili" }]  |


Check if the username exists  in the database
| URI           | HTTP Method   |Request Parameters                   | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- |------------- |
| '/exist/:username'   | GET   | "{username}"               | Fetch user info if exist and used the  last_visit_post_time for check status feature        | [{  last_visit_post_time: "Fri Dec 18 2020 00:44:25 GMT-0500 (Eastern Standard Time); username: "Bane"}]|



Routes for Delete a Specific Message, a Conversion 
| URI           | HTTP Method   |Request Parameters                   | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- | ------------- | 
| '/deletecurrentmessage'   | POST   | body {from, to, rawTime}              | Delete one Current Message from dataBase        |N/A|
| '/deletemessage'   | POST   | body {from ,to , mid }              | Delete one Message from dataBase     |N/A|
| '/deleteconversation'   | POST   | body {form ,to }              | Delete one conversation from dataBase    |N/A|



Routes for Post And Retrieve Friends' Posts 

| URI           | HTTP Method   |Request Parameters                   | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- | -------------|
| '/getstory/:hostname'   | GET   | "hostName"               | Get all Friends' Post        |[{friend: "Bane" from_host: "Bane" img_content: "{"fieldname":"file","originalname":"download.jpg","message_content: "night" message_time: "2020-12-17T01:53:50.000Z" message_type: "post" pid: 399}]|
| '/poststory'   | POST   | FormData {from,text, file(Object)}               | Post a Story        |N/A|


Routes for Post, Retrieve, Delete Friends' and New Friend Candidates' Relationship 

| URI           | HTTP Method   |Request Parameters                   | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- | ------------- |
| "/getfriends/:hostname"   | GET | "hostname"               | Get one hostuser's all friends        |[{fid: 466 friend: "Bane" friend_time: "2020-12-17T08:20:01.000Z" host: "Lili" last_chat: "2020-12-18T10:54:05.000Z"}]|
| "/getstrangers/:username"   | GET | "username"               | Get all possible new friend candidates for current user |[{fid: 466 friend: "Bane" friend_time: "2020-12-17T08:20:01.000Z" host: "Lili" last_chat: "2020-12-18T10:54:05.000Z"}]|
| "/deletefriend"   | DELETE | body{username, friend}               | Delete one friend relationship in friends table |N/A|
| "/addfriend/:username&:friend"   | GET | "username", "friend"     | Add one friend relationship in friends table |N/A|
| "/deleteuser"   | POST | body{username}     | Delete one user in Users table |N/A|


Routes for add and remove conversation pair in the WebSocket server

| URI           | HTTP Method   |Request Parameters                   | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- | ------------- | 
| "/disconnect"   | POST | body {from }            | if someone left the conversation, it would call this to remove his current pair from a pair array in WebSocket      |N/A|
| "/user pair"   | POST | body { from, to }         | if someone entered a conversation, it would call this to add him and the one his partner to a pair array in WebSocket|N/A|



Routes for updating respective  message read status from null to read

| URI           | HTTP Method   |Request Parameters                   | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- | ------------- | 
| "/updateallmessagetoread"   | POST | body { from, to }            | if someone enter a messaging chat Update all respective message status to read |N/A|

Routes for updating the lastest time that a user checks others' status.  So that we can use this saved time to tell whether a story has been viewed or not.
| URI           | HTTP Method   |Request Parameters                   | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- | ------------- | 
| "/updatelastvisitposttime"   | POST | body { username, lastTime }            | update the lastest time a user check others' status | N/A|

Routes for adding a profile photo and retrieving a profile photo
| URI           | HTTP Method   |Request Parameters                   | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- | ------------- | 
| "/profilepicture"   | POST | FormData {username, file(photoContent)}            | save a photo file to database | N/A|
| "/getprofilepicture/:$username"   | GET |  username           | retrieve a photo file from database| [Picture: "{"fieldname":"file","originalname":"images2.jp..]|

Route for updating the lastest conversation time between two users
| URI           | HTTP Method   |Request Parameters                   | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- | ------------- | 
| "/updatelastvisitposttime"   | POST | body { host, friend }            | update the lastest conversation time between two users | N/A|

Route for posting, getting and, deleting Notification of a user
| URI           | HTTP Method   |Request Parameters                   | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- | ------------- | 
| "/checknotifaciton"   | GET | body { host, friend }            | get all notifications|[{from_host: "Bane" message_time: "2020-12-18T11:05:49.000Z" message_type: "message" mid: 214 to_host: "Lili"}]|
| "/deletenotifaction"   | POST | body {mid}| Delete notifications|N/A|
| "/postStorynotifaciton"   | POST | body { from, to, messageType, sqlDate}| add a notification to the database|N/A|
| "/deleteAllNotification"   | POST | body { host}| delete all  notification to the host in database when user logout or close the window|N/A|

Route for resetting the password if it is forgotten
| URI           | HTTP Method   |Request Parameters                   | Description   | Response|
| ------------- | ------------- | ------------------------------------------| ------------- | ------------- | 
| "/forgotandreset"   | POST | body { username, password, securityCode}| use the username and security Code to check if the information is correct and update the password |N/A|
