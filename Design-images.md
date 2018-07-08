
* Root
  * App
    * NavBar
    * MainPage
    * Footer
Note: NavBar and Footer appear on every page, while all routed components render in MainPage

Here is a template of the Homepage
![](https://i.imgur.com/qLUocSK.png)

NavBar: Search
* state: projects
* components:
  * SearchContainer & Search
    * SearchIndex (props: keywords, projects)
      * SearchIndexItem (props: keywords or project[:title]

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

Here is a template for the project show page
![](https://i.imgur.com/ih93G0V.png)

Here is a template for creating projects
![](https://i.imgur.com/2oO1dlG.png)

Here is a template for user home page
![](https://i.imgur.com/VyyzoXX.png)

Here is a template to edit user settings
![](https://i.imgur.com/5kW7qRb.png)