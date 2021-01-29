# Tree Structure
<br/>

![](https://github.com/cis557/project-video-and-messaging-web-app-557project-kai-haotian-lihan/blob/main/misc/React%20Component%20Tree.png?raw=true)


React component description
react-router-dom Router is used in Main Component to re-route to a component with corresponding URL. 
<br />
Functions such as getLogin, getHome, gerProfile, getStory are used to determine if the user has token for his session to prevent unauthorized access.
|   Route Path | Component |
| ------------- | ------------- | 
|Route path="/login" |component={this.getLogin} |
|Route path="/register"| component={Register} |
|Route path="/homepage"| component={this.getHome} |
|Route path="/profile" |component={this.getProfile} |
|Route path="/story"| component={this.getStory} |
|Route path="/ProfileOther" |component={ProfileOther} |

# Description

|   Component | Description |
| ------------- | ------------- | 
|Main | Main component is the parent class of Login, Register, Profile, PorfileOther, Story, Home. The router is used to switch and render the corresponding child component with the current url|
|Login|  Responsible for user login. Also responsible for resetting the password in case it's forgotten |
|Register| Responsible for account registration |
|Profile| Responsible for show username, registration date, and avator|
|ProfileOther| Used for  'messages with mentions' feature. This component will be rendered to the tree when the user clicks '@XXX'. username, registration date, and avatar will be shown in this component |
|Story| Parent Component to Post used to hold functions such as retrieve and list each post component |
|Home| Responsible to hold a message view (Chat component), a video chat view (videoCall component), a list of contacts (Contacts), a list of Stranger (Stranger), and a navigation bar |
|Signal| Responsible for the live Notification. It is a child component in Home, Story, Profile. Thus, the user will receive notification wherever he is on the web|
|NavigationBar| Responsible for Navigations to Home, Post, Story, and logout|
|Post| Responsible for each user status, with user profile, username, and image or text content|
|TopBanner|Responsible for displaying the brand name and an avatar which user can click to go to his profile|
|Chat|Responsible for chatting. Sending, previewing, receiving, delete text, audio, video message. It is also an entrance for videoCall|
|VideoCall|Responsible for Video Calls. It covers the contact and stranger components when a call is on. It is hidden when the call ended  |
|Timer| Responsible for recording and displaying the time of a video call conversation |
|Contacts| Responsible for each contact, with an avatar, a name, a button to delete a contact, and a button to message a contact to render on the chat component |
|Strangers| Responsible for each Stranger, with an avatar, a name, a button to add a user as friend|