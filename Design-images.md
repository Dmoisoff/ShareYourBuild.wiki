
* Root
  * App
    * NavBar
    * MainPage
    * Footer
Note: NavBar and Footer appear on every page, while all routed components render in MainPage

Here is a template of the App root directory

![](https://i.imgur.com/qLUocSK.png)

NavBar: Search
* state: projects
* components:
  * SearchContainer & Search
    * SearchIndex (props: keywords, projects)
      * SearchIndexItem (props: keywords or project[:title]

Footer:
* state: projects
* components:
  * contains links to project show pages by keyword

Here is a template of the Login and Sign up Pages

![](https://i.imgur.com/Ip0vcEj.png)

![](https://i.imgur.com/9jo95L0.png)

Here is a template of the index page for each keyword

![](https://i.imgur.com/041LfHY.png)


* State: errors.login
* components:
  * SignupUserContainer & SignupUser or LoginUserContainer & LoginUser
     * SessionForm, reused for signup & login
        * props: generalized action dispatch thunk to either signup or login user
        * Local component state: username, password & image_url

Here is the User profile page

![](https://i.imgur.com/ExjfZLp.png)

*components:
  * UserProfile & Project
    * UserContainer & SignOutContainer & SignOut
      * props: action to fetch user information & an action that fetches projects by keywords
      * local component state: user information, project links

Here is a template for the project show page

![](https://i.imgur.com/ExjfZLp.png)

*components:
  * UserProfile & Project
    * ProjectContainer & SignOutContainer & SignOut & NewProjectContainer or EditProjectContainer
      * props: action to fetch user information & an action that fetches projects by keywords
      * local component state: user information, project links

Here is a template for creating projects

![](https://i.imgur.com/tdDPb5u.png)

*components:
  * Instruction
    * InstructionContainer & SignOutContainer & SignOut & NewComponentContainer or EditComponentContainer
     * props: an action that fetches components by projects by id
     * local component state: project information, instruction information


