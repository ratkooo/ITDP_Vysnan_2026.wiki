# Feature Documentation

## Biography requirements

_As the owner, I want to manage the professional biographical information so that visitors
can easily find more information about me._

_As a visitor, I want to be able to see owner's biographical information._

### Visitor workflow

* Visitor can see the "About Me" and "My Skills" sections on the Home page (HTTP GET /api/biography-data).

### Admin workflow

Authentication is handled by checking if the current session has an admin flag ($_SESSION['role'] === 'admin'). Admin is then notified of this through the "Administrative Rights" message on the sidebar on the right side of the view. **(Nielsen Heuristic 1 - Visibility of System Status)**

* Admin can see "About Me" and "My Skills" sections (HTTP GET /api/biography-data). 
* Admin can edit the content of "About Me" section directly in the Home view (/?edit_bio=1 + HTTP POST /api/admin/update-bio).
* Admin can add, edit or delete the "My Skills" pills (CRUD).

### Bio edit specification

By clicking the "Edit Bio" button, an input section appears and URL string query gets updated with '/?edit_bio=1'. User can then edit the current bio or write a new one altogether. By clicking "Save Changes" button, an 'HTTP POST /api/admin/update-bio' gets sent to the database, where after data validation, the bio table gets updated and the user is redirected back to the default Home view with the updated bio.

### CRUD Specification (Skills)

**C (Create)** - From the Home view, user presses "+ Add New Skill" button. URL string query gets updated with '/?add_skill=1' and an input field then appears, where user can input the name of the skill. After clicking "Add" button, an 'HTTP POST /api/admin/skills/create' request gets sent to the database. After data validation, user is returned back to the default Home view with the updated Skills List.

**R (Read)** - By landing on the home page, an 'HTTP GET /api/biography-data' request gets sent, populating the sections with data.

**U (Update)** - By clicking the "✏️" button on any of the skills, URL string query gets updated (?edit_skill=1&skill_id=[ID]&current_name=[NAME]) and an input field appears at the top of the section. User can then edit the skill pill. By clicking the "Update" button, an 'HTTP POST /api/admin/skills/update' request gets sent. After data validation, bio dataset is updated and the skills list is updated and user is redirected back to the default Home View.

**D (Delete)** - By clicking the "❌" button on any of the skill pills, A JavaScript '()confirm' function gets triggered **(Nielsen Heuristic 5 - Error Prevention)**. If approved, an 'HTTP POST /api/admin/skills/deletee' request gets sent, removing the skill record from the dataset and returning back to default Home View.

### Biography wireflow diagram



### Client-Side API Contracts (Asynchronous Fetch Scripting)

**Fetch all biography and skills data**

Endpoint: GET /api/biography-data

Content-Type: application/json

Sample Response Payload Structure (Success):
```json
{
  "bio": {
    "bio": "I am an ICT student, specializing in data science, back-end development and DevOps. I am currently a 3rd year bachelor student at HZ University of Applied Sciences. At the moment,dfdf I am doing my Study Abroad Minor at the Frankfurt University of Applied Sciences in Germany."
  },
  "skills": [
    {
      "id": 12,
      "skill_name": "PHP & PDO Data Access Layers",
      "category": "Backend"
    },
    {
      "id": 15,
      "skill_name": "Docker & Multi-Container Orch",
      "category": "DevOps"
    }
  ]
}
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



