# Feature Documentation

## Study Dashboard requirements

_As the owner, I want a dashboard where I can track my study programme progress._

_As the visitor, I want to be able to monitor the academic progress of the owner._

### Visitor workflow

* Visitor can see the "Academic Progress Dashboard" on the Home page.

### Admin workflow

Authentication is handled by checking if the current session has an admin flag ($_SESSION['role'] === 'admin'). Admin is then notified of this through the "Administrative Rights" message on the sidebar on the right side of the view. **(Nielsen Heuristic 1 - Visibility of System Status)**

* Admin navigates to "Study dashboard" view (/dashboard) through the navigation bar or the designated "View Admin Dashboard" button on the home page
* Admin can see a Study Course List and Active Accounts List. User can also see the amount of ECs they have out of 30 (Maximum for SAM) 
* Admin can add, edit or delete courses to the list (CRUD)

### CRUD Specification

**C (Create)** - From the /dashboard view, user presses "Add new module" button, opening an input section at the top of the Study dashboard. From there, user can input the course name, ECs, grade and status. By using the "Create" button, user triggers an 'HTTP POST /api/dashboard/save' request. After data validation, course dataset is updated and the course list is dynamically updated (no refresh required).

**R (Read)** - User with admin privileges views the dashboard from the '/dashboard' view. The courses are dynamically fetched using 'HTTP GET /api/student-courses' request.

**U (Update)** - By clicking the "Edit" button on any of the courses, the text fields change into input fields. User can then edit all of the properties. By clicking the "Save" button, an 'HTTP POST /api/dashboard/save' request gets sent. After data validation, course dataset is updated and the course list is dynamically updated (no refresh required).

**D (Delete)** - By clicking the "Delete" button next to the course the user wants to delete, A JavaScript '()confirm' function gets triggered **(Nielsen Heuristic 5 - Error Prevention)**. If approved, an 'HTTP POST /api/dashboard/delete' request gets sent, removing the course record from the dataset.

### Blog wireflow diagram

<img width="1106" height="600" alt="blog_wireflow" src="https://github.com/user-attachments/assets/25635edf-3436-4f61-8c0d-32f5355a1e33" />

### Client-Side API Contracts (Asynchronous Fetch Scripting)

**Fetch all courses**

Endpoint: GET /api/student-courses

Content-Type: application/json

Authentication Gating: Requires an authenticated session containing an administrator validation role ($_SESSION['role'] === 'admin').

Sample Response Payload Structure (Success):
```json
[
  {
    "id": 1,
    "course_name": "German Intense Course A1.1",
    "ec_points": 5,
    "grade": "8.5",
    "status": "Passed"
  }
]
```
Sample Response Payload Structure (Failure):
```json
**Fetch a single blog record**

Endpoint: GET /api/blog/post-detail?id=[ID]

Content-Type: application/json

Sample Payload Structure:
```json
{
  "id": 1,
  "title": "Passing my ITDP this year",
  "summary": "I really need to pass my ITDP this year.",
  "content": "This is the core body text describing the technical methods and personal strategies I plan to use to ensure my ITDP features clear documentation structures and passes validation criteria.",
  "author": "Radovan",
  "created_at": "2026-06-04 22:15:00"
}
```
**Save/Update a record**

Endpoint: POST /api/blog/save

Data Transport Method: FormData Object Payload

Expected Parameters:

    id (Integer, Optional - Required for Update Operations Only)

    title (String, Required)

    summary (String, Required)

    content (String, Required)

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
  "error": "All data management form input metrics are mandatory."
}
```

**Deletion of a single record**

Endpoint: POST /api/blog/delete

Data Transport Method: FormData Object Payload

Expected Parameters:

    id (Integer, Required)

Server Response Payload:

```json
{
  "success": true
}
```



