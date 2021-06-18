These are the user facing routes

# FRONTEND
## /LOGIN PAGE
* Displays login form 
    * GET /login
    * POST /login
## /SIGNUP PAGE
* This page displays a signup form.
    * GET /signup
    * POST /signup
## /
* This page will be used to display dashboard of user information.
    * GET /
    * GET /bookings/
    * POST /bookings/:id/edit
    * DELETE /bookings/:id
    * GET /spots/
## /SPOTS
* This page displays all spots with associated reviews, as well as a navigation bar with login/signup or logout buttons. If the logged in user is a host of the spot, this page also displays an update and delete button. Logged in users can review on this page, and can post photos with their reviews. The logged in owners of those reviews can update or delete them.    
    * GET /spots/
    * POST /bookings/new
    * DELETE /bookings/:id
    * EDIT /bookings/:id
    * GET /spots/:id/reviews
    * POST /spots/:id/reviews/new
    * DELETE /spots/:id/reviews/:id/