# My-first-repo
How to Set Up a GitHub Repository and Make Your First
Commit
Exercise A: User Manual Procedure
Prerequisites
Before starting, make sure you have:
● A GitHub account (create one free at github.com if you don't have one)
● Git installed on your computer (check by running git installed, download it from git-scm.com)
--version in your terminal — if it's not
● A terminal or command-line application (Terminal on Mac/Linux, Command Prompt or Git Bash on
Windows)
● A code editor such as VS Code (optional, but recommended)
Steps
1. Create a new repository on GitHub.
Go to github.com, log in, click the “+” icon in the top-right corner, and select “New repository.”
Expected result: A form appears asking for a repository name and settings.
2. Name your repository and create it.
Type a name (e.g., my-first-repo), leave the default settings, and click “Create repository.”
Expected result: GitHub displays a new, empty repository page with setup instructions and a repository
URL.
3. Open your terminal and navigate to where you want your project folder.
Run: cd path/to/your/folder
Expected result: The terminal prompt updates to show your new folder location.
4. Create a new folder for your project and move into it.
Run: mkdir my-first-repo
cd my-first-repo
Expected result: No error appears, and your terminal prompt now shows you're inside the new folder.
5. Initialize the folder as a Git repository.
Run: git init
Expected result: The terminal displays a message like “Initialized empty Git repository in
.../my-first-repo/.git/”
6. Create a file to commit.
Run: echo "# My First Repo" > README.md
Expected result: No error appears, and a new file named README.md now exists in your folder.
7. Stage the file for commit.
Run: git add README.md
Expected result: No output appears (this is normal — no news is good news for this command).
8. Commit the staged file with a message.
Run: git commit -m "Initial commit"
Expected result: The terminal displays a summary showing 1 file changed and confirms the commit was
created.
9. Connect your local repository to GitHub.
Run: git remote add origin https://github.com/your-username/my-first-repo.git
Expected result: No output appears, meaning the remote connection was added successfully.
10. Push your commit to GitHub.
Run: git push -u origin main
Expected result: The terminal shows upload progress, and refreshing your repository page on GitHub
now displays your README.md file.
Screenshot Description
I would include a screenshot of the GitHub repository page after Step 10, showing the repository name,
the README.md file listed in the file browser, and the commit message “Initial commit” visible next to it
— this confirms the push was successful and the file is live on GitHub.
Troubleshooting Note
The most common error a beginner encounters is being prompted for a username and password when
running git push, and the push failing even with correct credentials. This happens because GitHub no
longer accepts account passwords for this purpose — you need to generate a Personal Access Token
(under GitHub Settings → Developer Settings → Personal Access Tokens) and use that token in place ofyour password when prompted

Exercise B: API Reference Entry
Endpoint
POST /api/v1/tasks
Description
This endpoint allows an authenticated user to create a new task within a project management
application. A task must include a title, an assignee, and a due date. A description and priority level
may also be specified. If no priority is provided, the task defaults to medium.
Authentication
This endpoint requires a valid bearer token in the request header.
Header Required Description
Authorization Yes Bearer token in the format Bearer <token>, obtained via
the login endpoint
Content-Type Yes Must be set to application/json
Request Parameters (Body)
Field Type Required Description
title string Yes The name of the task. Maximum 200
characters.
description string No Additional details about the task. Maximum
2000 characters.
assignee_id integer Yes The user ID of the person the task is
assigned to.
due_date string (ISO 8601
date)
Yes The date the task must be completed by,
formatted as YYYY-MM-DD.
priority string No One of low, medium, or high. Defaults to
medium if omitted.
Response Codes
Code Meaning
201 Created The task was successfully created.
400 Bad Request A required field is missing, or a field contains an invalid value (e.g., an
invalid priority value or malformed date).
401 Unauthorized The request is missing a valid authentication token, or the token has
expired.
404 Not Found The specified assignee_id does not correspond to an existing user.
500 Internal Server Error An unexpected error occurred on the server.
Example Request
POST /api/v1/tasks
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
{
"title": "Finalize Q3 budget report",
"description": "Compile figures from all departments and prepare summary slides.",
"assignee_id": 4821,
"due_date": "2026-09-15",
"priority": "high"
}
Example Successful Response
HTTP/1.1 201 Created
Content-Type: application/json
{
"id": 90312,
"title": "Finalize Q3 budget report",
"description": "Compile figures from all departments and prepare summary slides.",
"assignee_id": 4821,
"due_date": "2026-09-15",
"priority": "high",
"status": "open",
"created_at": "2026-08-28T14:06:22Z"
}
Design Notes
The status and created_at fields are included in the response but not the request, since they are
system-generated rather than user-supplied — this is a common and professionally consistent pattern for
REST APIs. The priority default and optional description are called out explicitly so a developer doesnot have to guess the endpoint's behavior
