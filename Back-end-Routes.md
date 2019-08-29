## `HTML`
* GET / StaticPagesController#root

**API Endpoints**

## `users`
* GET /api/users - returns the user information {name, descripton, etc}
* POST /api/users - sign up
  
## `session`
* POST /api/session - log in
* DELETE /api/session - log out
  
## `Collections`
* GET  /api/users/:user_id/collections - gets all the collections for a user
* GET  /api/users/:user_id/collections/:id - gets an exact collection
* POST /api/users/:user_id/collections - create a collection
* PATCH /api/users/:user_id/collections - updates collection info
* DELETE /api/users/:user_id/collections - remove a collection
  
## `Websites`
* GET /api/websites - returns relevant websites (filtered by data/params)
* GET /api/websites/:id - returns website
* POST /api/websites - creates a website
* PATCH /api/websites/:id - edit a website
* DELETE /api/websites/:id - remove a website
  
## `Votes`
* GET  /api/website/:website_id/votes - gets all the votes for a website
* POST /api/website/:website_id/votes - vote on a website
* PATCH /api/website/:website_id/votes - updates vote
* DELETE /api/website/:website_id/votes - remove a vote
  
## `Comments`
* GET  /api/website/:website_id/comments - gets all the comments for a website
* POST /api/website/:website_id/comments - comment on a website
* PATCH /api/website/:website_id/comments - updates comment
* DELETE /api/website/:website_id/comments - remove a comment
  
## `Talent`
* POST /api/user/:user_id - it will display the users name and info under the talent section if they choose to 
* DELETE /api/user/:user_id - will remove the user from job listings 
  
## `Jobs`
* GET /api/jobs - gets all the job offers 
* GET /api/jobs/:id - displays an exact job listing 
* POST /api/jobs - adds a job listing 
* PATCH /api/jobs/:id - update a job listing 
* DELETE /api/jobs/:id - remove a job listing 