# Access Control
Free access to the content component is controlled. Any users can access the registration page and login page. However, in order to load into message view, status view, and profile view, locally the user should have his encrypted token saved in cookies. Otherwise, he will be redirected back to the login page to ask to authenticate his identity. After the user enters his correct username and password, an encrypted token will be saved on his local browser until he chooses to logout or chooses to clear his browser cookie. We only allow one user per browser at a time. 
Functions such as getLogin, getHome, gerProfile, getStory are used in the router switch to determine if the user has a token for his session to prevent unauthorized access.
|   Route Path | Component |
| ------------- | ------------- | 
|Route path="/login" |component={this.getLogin} |
|Route path="/register"| component={Register} |
|Route path="/homepage"| component={this.getHome} |
|Route path="/profile" |component={this.getProfile} |
|Route path="/story"| component={this.getStory} |
|Route path="/ProfileOther" |component={ProfileOther} |

Example:
After a cookie and username pair is saved locally in the cookie, the loginStatus will be true,
Other wise return Login component. On the other hand, if the cookie is saved locally, user will grant free access to home component. 
Same methodology applied to getProfile, getStory
```
getHome() {
    if (this.props.loginStatus) {
      return (
        <Home
          username={localStorage.getItem("currentUser")}
          password={localStorage.getItem("password")}
        />
      );
    } else {
      return <Redirect to="/login" />;
    }
  }

getLogin() {
    console.log(this.props.loginStatus);
    if (this.props.loginStatus) {
      return <Redirect to="/homepage" />;
    } else {
      return (
        <Login
          handleLogin={this.props.handleLogin}
          handleDate={this.props.handleDate}
        />
      );
    }
  }
.
.
.
```

# Input Validation

***
### Password input validation and Authentication
When registering, the user is required to set a password that has: (1) more than 5 characters; (2) at least one digit; (3) at least one English letter. Any operation with unsatisfied input conditions with result in failing to continue the process and receiving a message to ask the user to put the correct input. When a user forgets the password and wants to rest it, or when he wants to reset the password in the profile component, the same input validation methodology is applied. This is to make the password more secure and resilient to credential stuffing. Combined with the lockout policy, it would take a huge amount of time for attackers to get the account password.
***
### File input size validation
Also, in the file, the user can input image file, video file, and audio, due to the space availability of the relational database, a size validation for all file input is implemented. The maximum size for the file we set is 3.8 MB. For example, for the video, we will check if the input is empty or not then check the size of the file input, finally, we will decide whether to further process the input or return an alert message to the user.
```
const handleSendVideo = (e) => {
    if (e.target.files.length !== 0) {
      if (e.target.files[0].size > 3800000) {
        // eslint-disable-next-line no-alert
        alert("File is too big!");
        e.target.value = "";
      } else {
```
### File input type validation
The file type is filtered and checked before the user can upload it to the database. 
Example, the profile input only accept file in image/png, image/jpeg format.
```
<input
            type="file"
            name="attachments[0][uploaded_data]"
            onChange={this.hanfleImgUpload}
            accept="image/png, image/jpeg"
          />
          <button type="button" onClick={this.finishAvatorButton}>
            Finish
          </button>
```
***
### Post status input validation
For posting any status, at least one message content or one photo is required for the input. Otherwise, users can't post a status. 
The length of the message content and image file input will need to pass the validation before sent a status.
```
 if (document.getElementById("text") !== null) {
      text = document.getElementById("text").value;
    }
    // console.log(text);
    console.log(username);
    if (text.length !== 0 || imgeFile !== "") {
      postStory(username, text, imgeFile);
```

# Account Lockout Policy
If the user inputs the wrong password three times in a row, the lockout mechanism will activate, forbidding this user to login for 30 seconds (for now we choose 30 seconds so that it's convenient to test; we could make it 30 minutes or 3 hours), even if the fourth time the user inputs the correct password during the lockout period. When the lockout period passed, the user could try to login again. A part of the code is shown below:
```
 if (loginAttemptTemp >= 3) {
                const timeTemp = Date.now();
                localStorage.setItem(
                  this.state.username,
                  `${loginAttemptTemp} ${timeTemp}`
                );

                document.getElementById("loginButton").innerHTML =
                  "Lockout 30sec";
```
The goal of this mechanism is to deal with brute force attacks on the authentication process., which has the feature of rapidly failed login attempts. By using a lockout policy, we could prevent the server overburden under brute force attack. 

# HTTP status codes used and reasoning
|  Code | Meaning |Description|Example | 
| ------------- | ------------- |  ------------- |  ------------- | 
|    200   |  OK |  The request has succeeded.  GET: The resource has been fetched and is transmitted in the message body. POST: The resource describing the result of the action is transmitted in the message body.  | login Successfully if return status is 200OK<br/> if (res.status === 200) {const loginMessage = document.createElement("p"); loginMessage.innerHTML = "Welcome back buddy!";|
|    400   | BAD REQUEST |  the server cannot or will not process the request due to something that is perceived to be a client error   | For the registration server end, it there is no username in the body as parameter, it will return a 400 back to the client. <br/>if (!req.body.username) { res.sendStatus(400); res.json({ error: "missing username" }); }|
|    404  | NOT FOUND |  the server can't find the requested resource. Used as Default response for any other request that is not assign in the routes| express return 404 whenever receive an unknown request. webapp.use((_req, res) => {res.status(404);});|
|    409  | CONFLICT |  request conflict with current state of the target resource.  | When user want to reset his password but enter an unmatching conflict secure code in the database  <br/> No matching found in the database, there is an conflict between the secure code user entered and he original saved in the database: if (result.length === 0) { console.log(`Failed to find  the  username and securityCode `); res.sendStatus(409);|
|503|SERVICE UNAVAILABLE|server error response code indicates that the server is not ready to handle the request.|Chatserver or wsserver is not started|

# Description of how exceptions are handled
 .catch()  and try-catch are used for exceptions in our implementation to prevent any exception that might cause the malfunction of the application. For all the fetch functions, Axios we implemented either .catch or try-catch.  Different appropriate responses and consolelog to handle the different exceptions.
``` 
export const sendImage = async (sender, receiver, content) => {
  try {
    const formData = new FormData();
    formData.append("from", sender);
    formData.append("to", receiver);
    formData.append("file", content);

    const res = await axios.post("http://localhost:8080/image", formData);
    return res.data.message;
  } catch (err) {
    console.log(err);
    ...
  }
};

        getStrangers(localStorage.getItem("currentUser"))
          .then((response2) => {
            for (let i = 0; i < response2.length; i += 1) {
              if (!arrayOfContacts.includes(response2[i].username)) {
                arrayOfStranges.push(response2[i].username);
              }
            }
            this.setState({ strangers: arrayOfStranges });
          })
          .catch((err) => {...});
      })
      .catch((err) => {...});
  }
```
# User tokens/cookies
Username, password, and last login date are saved in the local storage. Cookies such as passwords are encrypted with MD5 for security reasons. These cookies will be kept in the browser unless the user chooses to logout or clear the cookie manually. Cookies are used for the convenience of logging in. The user is not required to enter a username and password again if he is using the same device and same browser. Tokens are used in web socket server and video server. For the web socket server, the token is valid for an hour. And the token will be saved in sessionStorage. WebSocket uses the token to identify users in the session.
```
/chatserver.js
const serverToken = jwt.sign(
  {
    name: "webserver",
  },
  "this_is_a_secret",
  { expiresIn: "1h" }
);

/notification.js
const socket = new WebSocket(
    "ws://localhost:8085",
    sessionStorage.getItem("token")
  );
```
For video, a socket id is created for each unique who is using the video chat. Users with the socket id created can talk to each other in the session.
```
/video/server.js 
io.on("connection", (socket) => {
  if (!users[socket.id]) {
    users[socket.id] = socket.handshake.query.loggeduser;
  }
```

# Password Encryption
When the frontend sends authentication information to the backend, the password will be MD5 encrypted. And the backend database will only store an encrypted password, not the original one. (For example, if the password is "abc123", what we store and compare is the MD5 hash of it, which in this case is "e99a18c428cb38d5f260853678922e03") We only see if the encrypted password is the same. Since the MD5 algorithm makes its result difficult to reverse, this encryption policy could make the password hard for the attack to decipher.

# SQL Injection Prevention
In this application, we use the parameterized SQL queries. This method is to prevent SQL injection, even if the attacker enters a SQL query in the input fields, the injected query won't be constructed into the query and run. Any input will be considered as a string as a whole, not going to change the SQL execution. <br />
User name and security code might cause SQL injection, we write them in the format below, example: 
```
  const sql = `Select *  From Users WHERE username = ? and securityCode = ? ;`;
  const values = [username, securityCode];
  connectiondb.query(sql, values, function (err1, result, fields) {...
```











