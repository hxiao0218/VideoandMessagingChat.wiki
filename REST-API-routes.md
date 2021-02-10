## Interactive APIs for the app can be found at: https://app.swaggerhub.com/apis/teamxlx/VideoMessagingApp/1.0.0

### Routes for User Registration, Login, and Reset Password
| URL | METHOD | DESCRIPTION | PARAMS | RESPONSE |
| --- | --- | --- | --- | --- |
| `/register` | POST | Submits form data from registration page to register user, and then redirects to login page. | {username, email, password, confirmedPassword } | Redirect |
| `/login` | POST | Submits form data from login page, authenticates user, and redirects to main view. | {username, password } | Redirect |
| `/reset` | PUT | Submits email data from reset page, and send a link to user's email to set new password. | { email } | N/A |
| `/new-password` | POST | Reset user's password if authenticated by the token. | {newPassword, newConfirmedPassword, sentToken} | N/A |
| `/tokenIsValid` | POST | Check if user's sent a valid token. | {} | N/A |


### Routes for User's Contacts
| URL | METHOD | DESCRIPTION | PARAMS | RESPONSE |
| --- | --- | --- | --- | --- |
| `/contacts` | GET | Retrieves the contact list of the logged in user. | {username} | {username, id, sid, cid} |
| `/addfriend` | GET | Add a contact to user's contact list. | {username, contactname} | {savedContact} |
| `/unfriend` | DELETE | Remove a contact from user's contact list. | {username, contactname} | {unfriend} |
| `/getAllUsers` | GET | Retrieves all the registered users. | {username} | {user} |
| `/friendlist` | GET | Retrieves the friend list of a user. | {username} | {newList} |


### Routes for User's Messages
| URL | METHOD | DESCRIPTION | PARAMS | RESPONSE |
| --- | --- | --- | --- | --- |
| `/message` | POST | Add a message sent by From to To to the database. | {to, from, message, id} | {sender, receiver, type, content, delivered, read} |
| `/messages` | GET | Get the messages sent between user and a certain contact. | {username, contactname} | {messages} |
| `/messages` | DELETE | Delete the messages between user and a certain contact. | {username, contactname} | {messages} |
| `/onemessage` | DELETE | Delete one message between user and a certain contact specified by the messagecontent. | {username, contactname, messagecontent} | {messages} |
| `/conversation` | DELETE | Delete the conversation between user and a contact from the database. | {username, contactname} | {messages} |


### Routes for Creating and Displaying Posts
| URL | METHOD | DESCRIPTION | PARAMS | RESPONSE |
| --- | --- | --- | --- | --- |
| `/createPost` | POST | Create a post containing pure text, or with an image, a gif, or a video. | {title, body, media, mediaType, postedBy} | Redirect |
| `/allPosts` | GET | Retrieves all posts posted by the logged in user's contacts. | {user} | {post} |


### Routes for Twilio Tokens
| URL | METHOD | DESCRIPTION | PARAMS | RESPONSE |
| --- | --- | --- | --- | --- |
| `/token` | GET | Generate a token for the specified identity and room. | {identity, room} | {token} |
| `/token` | POST | Posts a token. | {id} | {token} |


### Routes for Twilio Enabled Functions
| URL | METHOD | DESCRIPTION | PARAMS | RESPONSE |
| --- | --- | --- | --- | --- |
| `/token` | GET | get a video room token. | {identity, room} | {token} |
| `/token` | POST | Generate a token. | {id} | {token} |
| `/messenger_auth` | POST | Create a facebook-messenger binding based on the authentication webhook from Facebook | {id} | N/A |
| `/messenger_auth` | GET | Verification endpoint for Facebook needed to register a webhook. | {} | N/A |
| `/conversation` | GET | Retrieves a conversation with the ID. | {conversationId} | {conversation} |
| `/conversation` | POST | Adds a conversation between user and contact to database. | {contact, contactCID} | {conversation} |
| `/message` | POST | Adds a media message sent by sender to database. | {senderID, mediaSID, conversationId} | {message} |
| `/message` | GET | Retrieves a media message sent by sender from database. | {conversationId, userId, readUpdate} | {message} |
| `/message` | DELETE | Delete a message specified by the id. | {conversationID, messageSID} | {message} |
| `/onemessage` | GET | Remove a message from the backend. | {conversationId, messageIdD} | {message} |
| `/deleteconversation` | GET | Remove a media conversation from the backend. | {conversationId} | {conversation} |
