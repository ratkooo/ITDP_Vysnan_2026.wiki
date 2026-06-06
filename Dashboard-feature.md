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

**C (Create)** - From the /dashboard view, user presses "Add new publication" button, opening a "New Blog Article" section and adding '?new=1' to the URL string query. From there, user can input the title, summary and description of the article. By using the "Publish article" button, user triggers an 'HTTP POST /api/blog/save' request. After data validation, blog dataset is updated and user is redirected back to the updated /blog view.

**R (Read)** - User with admin privileges views the articles the same as a non-admin user, with the added function to Update or Delete the publishing.

**U (Update)** - From an article view (/blogpost?id=[ID]), the admin selects "Modify Article". This updates the URL String with '?edit=1'. The view switches to an edit mode, where the user is able to modify the title, summary and description of said article. After finalizing the modification and clicking "Save Changes", an 'HTTP POST /api/blog/save' request with the hidden parameter ID is issued. The article with the ID then gets updated on the database. On success, they are redirected back to the live read view.

**D (Delete)** - From the article view, user selects the "Delete article" button, which then triggers a Javascript '()confirm' warning prompt **(Nielsen Heuristic 5 - Error Prevention)**. If approved, an 'HTTP POST /api/blog/delete' request gets sent, removing the article record from the dataset.

### Blog wireflow diagram

<img width="1106" height="600" alt="blog_wireflow" src="https://github.com/user-attachments/assets/25635edf-3436-4f61-8c0d-32f5355a1e33" />

### Client-Side API Contracts (Asynchronous Fetch Scripting)

**Fetch an index view blog records summary**

Endpoint: GET /api/blog/posts

Content-Type: application/json

Sample Payload Structure:
```json
[
  {
    "id": 1,
    "title": "Passing my ITDP this year",
    "summary": "I really need to pass my ITDP this year.",
    "author": "Radovan",
    "created_at": "2026-06-04 22:15:00"
  }
]
```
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



