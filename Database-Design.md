## Entities and Attributes
1. Users (uid, username, password, regidate, picture, lockout, description)
2. Messages (mid, message_type, message_time, message_content)
3. Posts (pid, post_type, post_time, post_content)


## Relationships Between Entities
1. From: Messages & Users
2. To: Messages & Users
3. Friends: Users & Users
4. Share: Users & Posts
5. Last_visit_post: Users & Posts


## ER Diagram
![](https://github.com/cis557/project-video-and-messaging-web-app-557project-kai-haotian-lihan/blob/main/misc/ER%20diagram.png?raw=true)


## Tables for Relational Schema
### Users (uid, username, password, regidate, picture, lockout, description)
* Primary key: **uid**
* Non-nullable fields: uid, password, regidate, lockout

|   | uid | username | password | regidate | picture | lockout | description |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Domain  | int  | string  | string (encrypted)  | string  | string (image binary) | bool  | string   |
| SQL Type  | INT | VARCHAR(255)  | VARCHAR(255)  | TIMESTAMP  | MEDIUMTEXT  | BOOLEAN  | VARCHAR(255)  |
| Example  | 10 | Alice | E0FC73AFA82F922268149AD0606E4B72  | 2020.11.11 15:31:47  | Binary(i3IHcvd...)  | False  | Hello I'm Alice.  |

### Messages (mid, message_type, message_time, message_content)
* Primary key: **mid**
* Non-nullable fields: mid, message_type, message_time, message_content

|   | mid | message_type | message_time | message_content |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Domain  | int  | string  | string  | string  |
| SQL Type  | INT | VARCHAR(255)  | TIMESTAMP | MEDIUMTEXT  |
| Example  | 35 | text | 2020.11.12 16:37:48  | Come on!  |
| Example  | 36 | image | 2020.11.12 16:38:02  | Binary(i3IHcvd...)  |
| Example  | 37 | audio | 2020.11.12 16:38:21  | Binary(tHGVu5...)  |
| Example  | 38 | video | 2020.11.12 16:38:40  | Binary(vGH7cv...)  |


### Posts (pid, post_type, post_time, post_content)
* Primary key: **pid**
* Non-nullable fields: pid, post_type, post_time, post_content

|   | pid | post_type | post_time | post_content |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Domain  | int  | string  | string  | string  |
| SQL Type  | INT | VARCHAR(255)  | TIMESTAMP | MEDIUMTEXT  |
| Example  | 48 | text | 2020.11.12 16:50:49  | Come on!  |
| Example  | 49 | image | 2020.11.12 16:51:07  | Binary(i3IHcvd...)  |
| Example  | 50 | audio | 2020.11.12 16:51:30  | Binary(tHGVu5...)  |
| Example  | 51 | video | 2020.11.12 16:51:45  | Binary(vGH7cv...)  |

### Notifications (pid, from_host, to_host, message_type, message_time)
* Primary key: **pid**
* Non-nullable fields: from_host, to_host, message_type, message_time

|   | pid | from_host | to_host | message_type | message_time |
| -------------   | ------------- | ------------- | ------------- | ------------- |------------- |
| Domain  | int  | string  | string  | string  |string  |
| SQL Type | INT | VARCHAR(255)  | VARCHAR(255) | VARCHAR(255)| TIMESTAMP  |
| Example  | 22 | Liam| Jeffery  | image  |2020.11.12 16:51:07   |
| Example  | 23 | Bane | Jack  | video call  |2020.11.12 16:51:07   |
| Example  | 31 | Jack | Lili  | message  |2020.11.12 16:51:45 |
| Example  | 32 | William | Jack  | stroy|  2020.11.12 16:51:45  |


### From (mid, uid)
* Primary key: **mid**
* Foreign key: **mid** references **Messages.mid**
* Foreign key: **uid** references **Users.uid**
* Non-nullable fields: mid, uid

|   | mid | uid |
| ------------- | ------------- | ------------- |
| Domain  | int  | int |
| SQL Type  | INT | INT  |
| Example  | 48 | 2|

### To (mid, uid)
* Primary key: **mid**
* Foreign key: **mid** references **Messages.mid**
* Foreign key: **uid** references **Users.uid**
* Non-nullable fields: mid, uid

|   | mid | uid |
| ------------- | ------------- | ------------- |
| Domain  | int  | int |
| SQL Type  | INT | INT  |
| Example  | 48 | 1|


### Friends (uid1, uid2)
* Primary key: **{uid1, uid2}**
* Foreign key: **uid1** references **Users.uid**
* Foreign key: **uid2** references **Users.uid**
* Non-nullable fields: mid, uid

|   | uid1| uid1 |
| ------------- | ------------- | ------------- |
| Domain  | int  | int |
| SQL Type  | INT | INT  |
| Example  | 3 | 2 |


### Share (pid, uid)
* Primary key: **pid**
* Foreign key: **pid** references **Posts.pid**
* Foreign key: **uid** references **Users.uid**
* Non-nullable fields: pid, uid

|   | pid | uid |
| ------------- | ------------- | ------------- |
| Domain  | int  | int |
| SQL Type  | INT | INT  |
| Example  | 27 | 1|

### Last_visit_post (pid, uid)
* Primary key: **pid**
* Foreign key: **pid** references **Posts.pid**
* Foreign key: **uid** references **Users.uid**
* Non-nullable fields: pid, uid

|   | pid | uid |
| ------------- | ------------- | ------------- |
| Domain  | int  | int |
| SQL Type  | INT | INT  |
| Example  | 36 | 4|


