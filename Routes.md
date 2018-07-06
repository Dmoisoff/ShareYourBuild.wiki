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
* POST /api/projects - Create new project
* DELETE /api/project/:id - Delete project
* GET /api/project/:id - Search for post
* PATCH api/project/:id - Update project

## Comments
* DELETE /api/comments/:id - Remove comment
* POST /api/projects/:id/comments - Add comment

## Instructions
* PATCH /api/instruction/:id - Update instruction for a project
* DELETE /api/instruction/:id - Delete instruction for a project
* POST /api/projects/:id/Instruction - Create an instruction for a project

# Frontend Routes