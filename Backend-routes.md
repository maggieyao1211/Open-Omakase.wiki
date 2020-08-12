# HTML
* GET / StaticPagesController#root

# users
* GET /api/users - returns the user information and its reviews for each resturant
* POST /api/users - sign up

# session
* POST /api/session - log in
* DELETE /api/session - log out

# resturants
* GET /api/resturants - returns relevant resturants (filtered by data/params)
* GET /api/resturants/:id - returns resturant
* POST /api/resturants - creates a resturant

# reviews
* GET /api/resturants/:resturant_id/reviews - returns reviews for this resturant
* POST /api/resturants/:resturant_id/reviews - creates a review for a resturant