# HTML
* GET/ StaticPagesController#root

# API Endpoints
## Users
* POST /api/users - Sign up

## Session
* POST /api/session - Log in
* DELETE /api/session - Log out

## Projects
* GET /api/projects - Display all projects
* GET /api/projects/:keyword - Display projects based on keyword
* POST /api/projects - Create new project
* DELETE /api/project/:id - Delete project
* GET /api/project/:id - Search for post
* PATCH api/project/:id - Update project
* GET /api/users/:id/projects - gets all the projects for a user

## Comments
* DELETE /api/comments/:id - Remove comment
* POST /api/projects/:id/comments - Add comment

## Instructions
* PATCH /api/instruction/:id - Update instruction for a project
* DELETE /api/instruction/:id - Delete instruction for a project
* POST /api/projects/:id/Instruction - Create an instruction for a project
* GET /api/projects/:id/Instruction - Get all the instructions for a single project

# Frontend Routes
* #/ - Root page
* #/login
* #/signup
* #/:username - homepage for user
* #/:username/projects - The user's projects
* #/project/:keyword - Show all the projects for keyword (keyword is my wildcard for the catagories)
* #/project/:id - shows one project
* #/project/:id/Instructions - Shows the create/edit page for projects
