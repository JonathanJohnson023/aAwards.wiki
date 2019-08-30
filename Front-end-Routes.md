# _**`Front-end Routes`**_

Our components are organized as follows:


* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Home
    * WebsiteIndex // with highest scores
* /login
  * SessionForm
* /signup
  * UserForm
* /Winners
  * WebsiteIndex
    * WebsiteIndexItem // WebsiteShow
* /users/:userId
  * ProfilePage
  * CollectionsIndex
    * WebsiteIndexItem // WebsiteShow
* /Jobs/new
  * JobForm
* /Jobs/:JobId
  * JobShow
* /Jobs/:JobId/edit
  * JobForm