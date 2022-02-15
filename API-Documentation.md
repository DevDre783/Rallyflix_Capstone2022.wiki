# API Documentation
## API-Routes
### This web app uses the following API routes to dynamically update the page.

## 1. Authentication
### Users can login, signup or log in as a demo user.
### GET /signup
### POST /signup
### GET /login
### POST /login

## 2. Favorites
### An authenticated user may create, edit and delete their lists and view all created lists.
### GET /api/favorites
### GET /api/favorites/:listId
### POST /api/favorites
### PUT /api/favorites/:listId
### DELETE /api/favorites/:listId

## 3. Reviews
### An authenticated user may create, edit and delete their reviews and view all other users' reviews.
### GET /api/reviews
### GET /api/reviews/:reviewId
### POST /api/reviews
### PUT /api/reviews/:reviewId
### DELETE /api/reviews/:reviewId