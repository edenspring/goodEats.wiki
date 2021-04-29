# API-Routes
This webapp uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features

## Recipes
* A logged in user may delete one of their own recipes, removing it from the list of visible recipes without causing a refresh/redirect
    * `DELETE /api/recipes/:id`
* A logged in user may create a recipe, adding it to the list of recipes available on the site
    * `POST /api/recipes/`
* A logged in user may get recipes from the database, rending x(to be decided later) at a time, then retrieving and rendering more as the user scrolls down
    * `GET /api/recipes`
* A logged in user may edit one of their own recipes, changing it inside the database
    * `PUT /api/recipes/:id`


## Reviews
* A logged in user may delete one of their own reviews, removing it from the list of visible reviews on a specific recipe without causing a refresh/redirect
    * `DELETE /api/reviews/:id`
* A logged in user may write a review, adding it to the list of reviews for the given recipe
    * `POST /api/reviews/`
* A logged in user will see reviews from the database for a particular recipe while they are viewing it
    * `GET /api/reviews/:recipeid`
* A logged in user may edit one of their own reviews, changing it inside the database
    * `PUT /api/reviews/:id`


## Users
* A new user will be able to create their own user account, allowing them to log in and access more features
    * `POST /api/users`
* A registered user will be able to log in to their account, gaining access to restricted features
    * `(GET?) /api/user:id?`