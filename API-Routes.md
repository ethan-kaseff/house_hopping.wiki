This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## AUTH
* REGISTER - POST `/api/user/create`
* LOG IN - POST `/api/user/login`
* LOG OUT - POST `/api/user/logout`
* DELETE - POST `/api/user/:id/delete`

## SPOTS
* CREATE - POST `/api/spots/create`
* READ - GET `/api/spots/:id`
* UPDATE - POST `/api/spots/:id`
* DELETE - POST `/api/spots/:id/delete`

## SPOTS SEARCH 
* READ - GET `/api/spots/:start/:end/:location`

## USERS
* CREATE - POST `/api/user/create`
* READ - GET `/api/user/:id`
* UPDATE - POST `/api/user/:id`
* DELETE - POST `/api/user/:id/delete`

## REVIEWS
* CREATE - POST `/api/spot/:id/review/create`
* READ SINGULAR - GET `/api/spot/:id/review/:review_id`
* READ ALL - GET `/api/spot/:id/review/`
* UPDATE - POST `/api/spot/:id/review/:review_id`
* DELETE - POST `/api/spot/:id/review/:review_id/delete`

## BOOKINGS 
* CREATE - POST `/api/user/:id/booking/create`
* READ SINGULAR - GET `/api/user/:id/booking/:booking_id/`
* READ ALL - GET  `/api/user/:id/booking/`
* UPDATE - POST  `/api/user/:id/booking/:booking_id/`
* DELETE - POST  `/api/user/:id/booking/:booking_id/delete`

## BONUS Messaging




