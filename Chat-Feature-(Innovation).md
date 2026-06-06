# Feature Documentation

## Chat requirements

_As the owner, I want to view a list of active chat threads so that I can seamlessly select and navigate individual conversation contexts._

_As a user, I want to be able to send and receive messages with the owner._

### User workflow

* A user navigates to the chat view (/chat) using the navigation bar.
* The system creates the core visual shell by using index() function from chatController
* On document compilation (DOMContentLoaded), a client-side layout daemon initiates a background request targeting the thread index route (HTTP GET /api/chat-threads).
* Request gets rejected, because user doesn't have admin priviliges (!$_SESSION['role'] === 'admin')
* A client-side layout daemon initiates a background request targeting the user's chat and displays it (HTTP GET /api/chat-messages?thread_id=[ID]).
* A user is able to send a text message to the owner (HTTP POST /api/chat-send).
* A user is able to receive messages from the owner and get notified about them **(Nielsen Heuristic 1 - Visibility of System Status)**.

### Admin workflow

Authentication is handled by checking if the current session has an admin flag ($_SESSION['role'] === 'admin'). Admin is then notified of this through the "Administrative Rights" message on the sidebar on the right side of the view. **(Nielsen Heuristic 1 - Visibility of System Status)**

* Admin navigates to the chat view (/chat) using the navigation bar.
* The system creates the core visual shell by using index() function from chatController
* On document compilation (DOMContentLoaded), a client-side layout daemon initiates a background request targeting the thread index route (HTTP GET /api/chat-threads).
* Admin can only see chats from users who sent them a message first.
* Admin can select which user's chat he wants to open from a list of chats.
* The interface triggers an asynchronous background fetch request targeting the selected user's chat route (HTTP GET /api/chat-messages?thread_id=[ID]).
* Admin can send messages to users through the chat window (HTTP POST /api/chat-send).
* Admin gets notified about any new messages on the Chat navigation bar icon **(Nielsen Heuristic 1 - Visibility of System Status)**.

### Chat wireflow diagram



### Client-Side API Contracts (Asynchronous Fetch Scripting)

**Discover Active Conversation threads**

Endpoint: GET /api/chat-threads

Content-Type Header: application/json

Authentication: ($_SESSION['role'] === 'admin')

Sample Response Payload Structure (Success):
```json
[
  {
    "id": 1,
    "user_id": "2",
    "sender_id": "2",
    "sender_username": 0
  },
  {
    "thread_id": 104,
    "title": "Architecture Code Revision Feedback",
    "last_activity": "2026-06-06 21:05:00",
    "unread_count": 3
  }
]
```
Sample Response Payload Structure (Failure):
```json
{
  "error": "Database progress tracking matrix unavailable."
}
```
**Fetch Recent User Registrations Feed**

Endpoint: GET /api/recent-registrations

Content-Type: application/json

Sample Response Payload Structure:
```json
[
  {
    "username": "admin",
    "role": "admin",
    "created_at": "2026-06-05 14:22:18"
  },
]
```
**Save/Update a course list record**

Endpoint: POST /api/dashboard/save

Data Transport Method: FormData Native Object Payload

Authentication Gating: ($_SESSION['role'] === 'admin')

Expected Payload Parameters:

    id (Integer, Optional — Mandatory for Row Update Mutations Only)

    course_name (String, Required)

    ec_points (Integer, Required)

    grade (String, Required — Default value passing hyphen "-" if unfinished)

    status (String, Required — Enforced structural limits: "In Progress", "Passed", or "Failed")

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
  "error": "Invalid structural content parameters."
}
```

**Deletion of a single course list record**

Endpoint: POST /api/dashboard/delete

Data Transport Method: FormData Native Object Payload

Authentication Gating: ($_SESSION['role'] === 'admin')

Expected Payload Parameters:

    id (Integer, Required — Target primary relational record row key)

Server Response Payload (Success):
```json
{
  "success": true
}
```



