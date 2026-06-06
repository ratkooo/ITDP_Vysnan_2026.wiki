# Feature Documentation

## Study Dashboard requirements

_As the owner, I want a dashboard where I can track my study programme progress._

_As the visitor, I want to be able to monitor the academic progress of the owner._

### Visitor workflow

* Visitor can see the "Academic Progress Dashboard" on the Home page (HTTP GET /api/student-courses).

### Admin workflow

Authentication is handled by checking if the current session has an admin flag ($_SESSION['role'] === 'admin'). Admin is then notified of this through the "Administrative Rights" message on the sidebar on the right side of the view. **(Nielsen Heuristic 1 - Visibility of System Status)**

* Admin navigates to "Study dashboard" view (/dashboard) through the navigation bar or the designated "View Admin Dashboard" button on the home page
* Admin can see a Study Course List and Active Accounts List (HTTP GET /api/recent-registrations) **(Nielsen Heuristic 1 - Visibility of System Status)**. User can also see the amount of ECs they have out of 30 (Maximum for SAM) 
* Admin can add, edit or delete courses to the list (CRUD)

### CRUD Specification

**C (Create)** - From the /dashboard view, user presses "Add new module" button, opening an input section at the top of the Study dashboard. From there, user can input the course name, ECs, grade and status. By using the "Create" button, user triggers an 'HTTP POST /api/dashboard/save' request. After data validation, course dataset is updated and the course list is dynamically updated (no refresh required).

**R (Read)** - User with admin privileges views the dashboard from the '/dashboard' view. The courses are dynamically fetched using 'HTTP GET /api/student-courses' request.

**U (Update)** - By clicking the "Edit" button on any of the courses, the text fields change into input fields. User can then edit all of the properties. By clicking the "Save" button, an 'HTTP POST /api/dashboard/save' request gets sent. After data validation, course dataset is updated and the course list is dynamically updated (no refresh required).

**D (Delete)** - By clicking the "Delete" button next to the course the user wants to delete, A JavaScript '()confirm' function gets triggered **(Nielsen Heuristic 5 - Error Prevention)**. If approved, an 'HTTP POST /api/dashboard/delete' request gets sent, removing the course record from the dataset.

### Dashboard wireflow diagram

<img width="1106" height="700" alt="dashboard_wireflow" src="https://github.com/user-attachments/assets/db1bef51-dfd8-4ef5-9740-6f29d7f10a6d" />

### Client-Side API Contracts (Asynchronous Fetch Scripting)

**Fetch all courses**

Endpoint: GET /api/student-courses

Content-Type: application/json

Authentication Gating: ($_SESSION['role'] === 'admin')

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
{
  "error": "Database progress tracking matrix unavailable."
}
```
**Fetch Recent User Registrations Feed**

Endpoint: GET /api/recent-registrations

Content-Type: application/json

Authentication: ($_SESSION['role'] === 'admin')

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



