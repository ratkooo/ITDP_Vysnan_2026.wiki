# Feature Documentation

## Chat requirements

_As the owner, I want to view a list of active chat threads so that I can seamlessly select and navigate individual conversation contexts._

_As a user, I want to be able to send and receive messages with the owner._

### User workflow

* A user navigates to the chat view `(/chat)` using the navigation bar.
* The system creates the core visual shell by using `index()` function from chatController
* On document compilation `(DOMContentLoaded)`, a client-side layout daemon initiates a background request targeting the thread index route `(HTTP GET /api/chat-threads)`.
* Request gets rejected, because user doesn't have admin priviliges `(!$_SESSION['role'] === 'admin')`.
* A client-side layout daemon initiates a background request targeting the user's chat and displays it `(HTTP GET /api/chat-messages?thread_id=[ID])`.
* A user is able to send a text message to the owner `(HTTP POST /api/chat-send)`.
* A user is able to receive messages from the owner and get notified about them **(Nielsen Heuristic 1 - Visibility of System Status)**.

### Admin workflow

Authentication is handled by checking if the current session has an admin flag `($_SESSION['role'] === 'admin')`. Admin is then notified of this through the "Administrative Rights" message on the sidebar on the right side of the view. **(Nielsen Heuristic 1 - Visibility of System Status)**

* Admin navigates to the chat view `(/chat)` using the navigation bar.
* The system creates the core visual shell by using `index()` function from chatController
* On document compilation `(DOMContentLoaded)`, a client-side layout daemon initiates a background request targeting the thread index route `(HTTP GET /api/chat-threads)`.
* Admin can only see chats from users who sent them a message first.
* Admin can select which user's chat he wants to open from a list of chats.
* The interface triggers an asynchronous background fetch request targeting the selected user's chat route `(HTTP GET /api/chat-messages?thread_id=[ID])`.
* Admin can send messages to users through the chat window `(HTTP POST /api/chat-send)`.
* Admin gets notified about any new messages on the Chat navigation bar icon **(Nielsen Heuristic 1 - Visibility of System Status)**.

### Chat wireflow diagram

<img width="1100" height="800" alt="chat_wireflow" src="https://github.com/user-attachments/assets/98c53fd4-2105-4a5c-bc92-1b993a538c3b" />

### Client-Side API Contracts 

**Discover Active Conversation threads**

Endpoint: `GET /api/chat-threads`

Content-Type Header: application/json

Authentication: `($_SESSION['role'] === 'admin')`

Sample Response Payload Structure (Success):
```json
[
  {
    "user_id": 14,
    "username": "john_doe",
    "thread_owner": "john_doe",
    "message_count": 8,
    "last_sender": "john_doe"
  },
  {
    "user_id": 19,
    "username": "developer_beta",
    "thread_owner": "developer_beta",
    "message_count": 24,
    "last_sender": "admin"
  }
]
```
Sample Response Payload Structure (Failure):
```json
{
  "error": "Unauthorized access resource configuration."
}
```
**Fetch thread message history**

Endpoint: `GET /api/chat-messages`

Content-Type Header: application/json

Authentication: Logged in `($_SESSION['user_id'])`

Query Parameters:

    user_id (Integer, Required)

Sample Response Payload Structure:
```json
[
  {
    "id": 152,
    "user_id": 14,
    "sender_id": 14,
    "sender_username": "john_doe",
    "message_text": "Is the database cluster deployment fully complete?",
    "created_at": "2026-06-06 21:01:10"
  },
  {
    "id": 153,
    "user_id": 14,
    "sender_id": 1,
    "sender_username": "Admin",
    "message_text": "Yes, standard emulation configurations have been enforced.",
    "created_at": "2026-06-06 21:05:00"
  }
]
```
**Send a message**

Endpoint: `POST /api/chat-send`

Data Transport Method: application/x-www-form-urlencoded or a browser-compiled FormData Object

Authentication: `Logged in ($_SESSION['user_id'])`

Query Parameters:

    user_id (Integer, Required)

    message (String, Required)

Server Response Payload (Success):
```json
{
  "success": true
}
```
Server Response Payload (Failure):

```json
{
  "success": false,
  "error": "Message body requirements constraint check failed. Cannot inject empty content."
}
```