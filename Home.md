# Feature Documentation

## Blog and Publishing workflow

_As the owner, I want a maintainable blog where I can manage a complete publishing workflow so that my posts remain relevant and consistent._

### Visitor workflow

* Visitor navigates to Blog view (/blog) through the navigation bar or the designated Blog Post button on the home page
* Visitor can see a list of Blog posts, managed and published by 'admin' account, displayed using a fetch() function to source the data from the blog post database table
* Visitor can open any blog post using 'Read entire article' button, opening a new view (/blogpost?id=[ID]) and seeing the entire publication in a single separate view
* Visitor can then return back to the Blog overview or homepage using the designated buttons on the navigation bar or the main section

### Admin workflow

Authentication is handled by checking if the current session has an admin flag ($_SESSION['role'] === 'admin').
 
* Admin navigates to Blog view (/blog) through the navigation bar or the designated Blog Post button on the home page
* Admin can see a list of Blog posts, view entire articles or create new ones. User is also notified about accessing the view on an administrator account
* Admin can open any blog post using the designated button, opening a new view (/blogpost?id=[ID]) and seeing the entire publication, as well as having the ability to edit or delete the post

### CRUD Specification (Admin privileges required)

**C (Create)** - From the /blog view, user presses "Add new publication" button, opening a "New Blog Article" section by adding '?new=1' to the URL query string. From there, user can input the title, summary and description of the article. By using the "Publish article" button, user triggers an HTTP POST query. After data validation, blog dataset is updated and user is redirected back to the updated /blog view.

**R (Read)** - User with admin privileges views the articles the same as a non-admin user, with the added function to Update or Delete the publishing.

**U (Update)** - From an article view (/blogpost?id=[ID]), the admin selects "Modify Post Content". This updates the state flag via a GET query parameter (?edit=1). The view switches to an edit mode, where the user is able to modify the title, summary and description of said article. After finalizing the modification and clicking "Commit Changes", an HTTP POST request targeting 'action=update' is issued. On success, they are redirected back to the live read view.

**D (Delete)** - From the article view, user selects the "Delete article" button, which then triggers a Javascript '()confirm' warning prompt **(Nielson Heuristic 5 - Error Prevention)**. If approved, an HTTP Post query with the 'action=delete' flag gets triggered, removing the article instance from the dataset.

## 5. Client-Side API Contract (Asynchronous Fetch Scripting)
To handle decoupled asynchronous listing renders, the client-side `fetch()` operation relies on a clean, predictable JSON response format structure from the backend endpoint:

### `GET /api/posts` Response Structure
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