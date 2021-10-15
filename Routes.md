# Ingestibles Routes

### `/login`
#### Log in page
This page displays a log in form
* `GET /login`, `POST /login`


### `/signup`
#### Sign up page
This page displays a sign in form
* `GET /signup`, `POST /signup`


### `/`
#### Landing page
This page displays random categories of recipes with lists.
* `GET /`


### `/recipe/:id`
#### Recipe page
This page displays a specific recipe with all of its details. (Media, ingredients, instructions, description, author, comments, likes)
* `GET /recipe/:id`, `POST /recipe/:id`, `DELETE /recipe/:id`


### `/recipes`
#### All recipes
This page displays all of the recipes on the site, ordered by newest first, limited to 100.
* `GET /recipes`


### `/profile`
#### Be able to edit profile
This page allows the user to view and edit their profile
* `GET /profile`, `PATCH /profile`


### `/searchResults`
#### Be able to search
This page shows the results for the search bar submission
* `GET /search` results {query="whatever you searched"} ex.(search?q=anything), `POST /search`


### `/comments`
#### Be able post/edit/delete Comments
This page is only for post/edit/delete comments
* `POST /comments`, `PATCH /comments/:id`, `DELETE /comments/:id`

### `/likes`
#### Be able to like/unlike
This page is used for post/delete of likes
* `POST /likes`, `DELETE /likes/:id`

### `/recipe/:id`
#### Be able to edit recipe and recipe items
This page will allow a user to edit a recipe by allowing edits of the recipe class, the ingredients class, the instructions class, and the media class by having edit buttons next to each item on this page.
* `PATCH /recipes/:id`, `PATCH /instructions/:id`, `PATCH /ingredients/:id`, `PATCH /media/:id`, `DELETE /recipes/:id`, `DELETE/instructions/:id`, `DELETE /ingredients/:id`, `DELETE /media/:id`,

-----------------------
edit/extra by mqu, which would need to be merged with above:

# API Routes

### `api/recipes`

* `POST api/recipes` - create new recipe and its associate tags, ingredients, instructions, media.
* `GET api/recipes/edit/:recipeId` - get an edit form, with pre-filled information of recipe and its associate tags, ingredients, instructions, media.
* `POST api/recipes/edit/:recipeId` - edit recipe and its associate tags, ingredients, instructions, media.
* `POST api/recipes/delete/:recipeId` - delete recipe and its associate tags, ingredients, instructions, media.

### `api/likes`

* `POST api/likes/:recipeId` - create likes to the recipe if there is no like by the current user, otherwise unlike it.


# Front-End Routes

* `/recipes/new_recipe` - form to create new recipe and its associate tags, ingredients, instructions, media.
* `/recipes/edit/:recipeId` - form to edit recipe and its associate tags, ingredients, instructions, media.
