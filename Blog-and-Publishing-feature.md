# Feature Documentation

## Blog and Publishing requirements

_As the owner, I want a maintainable blog where I can manage a complete publishing workflow so that my posts remain relevant and consistent._

_As the visitor, I want to be able to view and read the posts published on the portfolio website._

### Visitor workflow

* Visitor navigates to Blog view `(/blog)` through the navigation bar or the designated Blog Post button on the home page
* Visitor can see a list of Blog posts, managed and published by 'admin' account, displayed using a `fetch()` function targeting the RESTful collection API `(GET /api/blog/posts)`
* Visitor can open any blog post using 'Read entire article' button, opening a new view `(/blogpost?id=[ID])`. The view sends an individual record fetch request `(GET /api/blog/post-detail?id=[ID])` to render the article body along with summary blocks and details.
* Visitor can then return back to the Blog overview or homepage using the designated buttons on the navigation bar or the main section

### Admin workflow

Authentication is handled by checking if the current session has an admin flag `($_SESSION['role'] === 'admin')`. Admin is then notified of this through the "Administrative Rights" sidebar on the right side of the view. **(Nielsen Heuristic 1 - Visibility of System Status)**

* Admin navigates to Blog view `(/blog)` through the navigation bar or the designated Blog Post button on the home page
* Admin can see a list of Blog posts, view entire articles or create new ones. User is also notified about accessing the view on an administrator account
* Admin can open any blog post using the designated button, opening a new view `(/blogpost?id=[ID])` and seeing the entire publication, as well as having the ability to edit or delete the post

### CRUD Specification (Admin privileges required)

**C (Create)** - From the /blog view, user presses "Add new publication" button, opening a "New Blog Article" section and adding `?new=1` to the URL string query. From there, user can input the title, summary and description of the article. By using the "Publish article" button, user triggers an `HTTP POST /api/blog/save` request. After data validation, blog dataset is updated and user is redirected back to the updated `/blog` view.

**R (Read)** - User with admin privileges views the articles the same as a non-admin user, with the added function to Update or Delete the publishing.

**U (Update)** - From an article view `(/blogpost?id=[ID])`, the admin selects "Modify Article". This updates the URL String with `?edit=1`. The view switches to an edit mode, where the user is able to modify the title, summary and description of said article. After finalizing the modification and clicking "Save Changes", an `HTTP POST /api/blog/save` request with the hidden parameter ID is issued. The article with the ID then gets updated on the database. On success, they are redirected back to the live read view.

**D (Delete)** - From the article view, user selects the "Delete article" button, which then triggers a Javascript `()confirm` warning prompt **(Nielsen Heuristic 5 - Error Prevention)**. If approved, an `HTTP POST /api/blog/delete` request gets sent, removing the article record from the dataset.

### Blog wireflow diagram

<img width="1106" height="600" alt="blog_wireflow" src="https://github.com/user-attachments/assets/25635edf-3436-4f61-8c0d-32f5355a1e33" />

### Client-Side API Contracts

**Fetch an index view blog records summary**

Endpoint: `GET /api/blog/posts`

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

Endpoint: `GET /api/blog/post-detail?id=[ID]`

Content-Type: application/json

Authorization: `($_SESSION['role'] === 'admin')`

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

Endpoint: `POST /api/blog/save`

Data Transport Method: FormData Object Payload

Authorization: `($_SESSION['role'] === 'admin')`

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

Endpoint: `POST /api/blog/delete`

Data Transport Method: FormData Object Payload

Authorization: `($_SESSION['role'] === 'admin')`

Expected Parameters:

    id (Integer, Required)

Server Response Payload:

```json
{
  "success": true
}
```



