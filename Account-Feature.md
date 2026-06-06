# Account Documentation

## Account requirements

_As a visitor, I want to register a personal user account with validation checks so that my access credentials are securely stored in the system registry._

_As the owner (Admin) or user, I want to securely authenticate using my credentials so that I can establish an active session state and unlock admin-gated application privileges._

_As an authenticated user, I want to log out of the application so that my active tokens are entirely destroyed, preventing unauthorized access on shared devices._

### Visitor workflow

* Visitor can view and browse the website, same as a non-admin authenticated user.

### Registration workflow

* A user clicks on the "Register" button in the navigation bar (/register).
* A user then input their name, email, password and commit password. If the input fields don't match the specified format, user is updated in real-time about the input requirements. **(Heuristic 5: Error Prevention)**
* A user then clicks "Register Account"button and the input information gets sent to the server (HTTP POST /register).
* The system executes server-side validation filters. If any condition fails, a structured error state is saved to the session ($_SESSION['error']), and the user is redirected back with explicit contextual notifications.

     * Username Condition: Must be >= 5 characters in length.
     * Email Condition: Enforces RFC compliance via FILTER_VALIDATE_EMAIL.
     * Password Condition: Must be >= 8 characters and exactly match the confirmation field.

* The application triggers a lookup to prevent record duplication. If the username or email already exists in the users table, an error is returned.
* After successful registration, the user is then redirected to the login page and notified about the successful creation of their account and can login. **(Heuristic 1: Visibility of System Status)**

### Login workflow

* A user clicks on the "Login" button in the navigation bar (/login).
* A user is then redirected to the Login view, where they can input their account name and password.
* A user can then click "Authenticate session" button, which logs them in and sends them to the Home view (HTTP POST /login)
* If the credentials are incorrect, input fields are reset and a user gets an error message "❌ Invalid account credentials."**(Heuristic 9: Help Users Recognize, Diagnose, and Recover from Errors)**

### Logout workflow

* An authenticated user clicks on the "Logout" button in the navigation bar (/logout).
* The server then executes '$_SESSION = []', which completely wipes any session information of said user from its memory
* Server then invalidates client side browser cookies using 'setcookie(session_name(), '', time() - 42000', which sets the cookie expiration date back in the past, forcing the browser to delete them.
* Server also executes 'session_destroy()', which deletes any server files related to said user's session ID.
* User is then redirected to the Home view (/)

### Login/Register wireflow diagram

<img width="1100" height="650" alt="login_register_wireflow" src="https://github.com/user-attachments/assets/5302d9c4-5004-484e-8975-2774a37ae74d" />

### Client-Side API Contracts (Asynchronous Fetch Scripting)

**Account registration**

Endpoint: POST /register

Data Transport Method: application/x-www-form-urlencoded

Expected Parameters:

    username (String, Required)

    email (String, Required)

    password (String, Required)

    passwordConfirm (String, Required)

On Success:

    HTTP Status: 302 Found

    Header Redirect: Location: /login

    Session Mutation: $_SESSION['registration_success'] = "Registration successful! You can now authenticate your session below."

On Input Validation Failure (username too short, email invalid, or mismatched passwords):

    HTTP Status: 302 Found

    Header Redirect: Location: /register

    Session Mutation: $_SESSION['error'] = "Registration failed: Structural input criteria not satisfied."

On Duplicate Entity Match (Username or email already exists):

    HTTP Status: 302 Found

    Header Redirect: Location: /register

    Session Mutation: $_SESSION['error'] = "Username or email is already registered."

**User login**

Endpoint: POST /login

Data Transport Method: application/x-www-form-urlencoded

Expected Parameters:

    username (String, Required)

    password (String, Required)

On Success:

    HTTP Status Code: 302 Found

    Header Redirection: Location: /

    Session Memory Mutations:

        Invokes session_regenerate_id(true) to completely erase the old tracking token.

        $_SESSION['user_id'] = [Database Integer ID]

        $_SESSION['username'] = "[User String]"

        $_SESSION['role'] = "[user|admin]"

On empty field:

    HTTP Status Code: 302 Found

    Header Redirection: Location: /login

    Session Memory Mutation: $_SESSION['login_error'] = "Please provide valid identity authorization parameters."

Invalid credentials:

    HTTP Status Code: 302 Found

    Header Redirection: Location: /login

    Session Memory Mutation: $_SESSION['login_error'] = "Invalid verification matrix tokens. Please double check credentials."

