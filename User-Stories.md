# Users
### Register
* As a new and incoming user, I want to be able to register for the website using a form.
  * When I'm on the `'/register'` page:
    * I would like to be able to enter my firstName, lastName, email, password, and confirm password in a clear and easy-to-follow form.
    * Upon creating my new profile I would like to be logged in && like to able to see the `/main-page` with my name up top as a confirmation.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).


### Logging in
* As a recurring user, I want to be able to login for the website using a login form.
  * When I'm on the `/main-page` page:
    * I would like to be able to enter my email && password in a clear and easy to follow form (with a login button) on the top right.
    * Upon logging in I would like to be able to see the `/main-page` with my name up top as a confirmation.
  * When I enter invalid data on the login form:
    * I would like to see 'INCORRECT PASSWORD' if password doesn't match the email.
    * I would like to see 'INCORRECT EMAIL' if email doesn't exist.


### Logging out
* As a recurring user, I want to be able to log out from the website using logout button.
  * When logout button is clicked:
    * I would like to be able to be redirected to `/main-page`.


### Guest User
* As a GUEST user, I want to be able to view the website but NOT edit anything.
  * I will know that I am a Guest User because it will say WELCOME GUEST USER && the login as well as the signup options will be visible.
## View SITE
* As a recurring user OR a guest I want to be navigate through the site and see all the spots, its individual page and the main page.
  * As a recurring user OR a guest I want to be see all reviews for all spots that have been written in DATE order.
     * I want to be able to navigate through the reviews.

# SPOTS(FUNCTIONALITY OF PAGE)
###

### Spots
* As a logged in user I want to be able to view various spots.
* As a logged in user I want to be able to click on a spot to book it
    * When booking I want to be able to enter my start date and end date for the booking.
       * I can click on a CONFIRM BOOKING button that takes me to `/profile/bookings` page where I can edit or delete my booking.
       * If I click GO BACK button it takes me back to the previous screen


## SPOT SEARCH

* As a logged in user I want to be able to search for spot availability by date and place and have a link that will include search parameters for seamless sharing.
 * When I'm on `/spots/search/:query` page:
    * I can enter a start date, an end date, and a location to search.
       * Upon form submission I will see a list of available spots from my search query.

# Reviews
### Create Review
* As a logged in user I want to be able to write a review for a spot.
  * When I'm on `/spots/:id` page
    * I can click on a REVIEW-SPOT button it that takes me to `/review` page where I can fill out my review, with spot auto-populated.
       * If I click SUBMIT REVIEW button it takes me to the `/spots/:id`;
       * If I click CANCEL button it takes me to `/spots/:id`
### Delete Review
* As a logged in user I want to be able to delete a review for a spot that I have written.
  * When I'm `/spots/:id` or my `/user/:id` and see my own review:
    * I can click on a EDIT/DELETE button that takes me to a `/review/:id` page where I can delete it.
       * If I click SUBMIT REVIEW button it takes me back to previous screen.
       * If I click CANCEL button it takes me to back to previous screen.
### Edit Review
* As a recurring user I want to be able to edit a review for a spot that I have written.
  * When I'm `/spots/:id` or my `/user/:id` and see my own review:
    * I can click on a EDIT/DELETE button that takes me to `/review/:id` page where I can Edit it.
       * If I click SUBMIT REVIEW button it takes me back to the previous screen
       * If I click CANCEL button it takes me back to the previous screen


# Bookings
### Create Booking
* As a recurring user I want to be able to book a spot.
  * When I'm find a spot I want to book
    * I can click on a Book-Spot button that will allow me to create a booking of that spot with a start and end date.
### Delete Booking
* As a recurring user I want to be able to delete a booking that I have created.
  * When I'm on `/${spot}` page, or /${profile} page
    * I can click on a DELETE button it that takes me to `/spots/booking` page where I can DELETE my previous booking.
       * If I submit my deletion, I will be taken to '/${profile}' to view changes.
       * If I click CANCEL button it takes me to previous page without saving changes.
### Edit Booking
* As a recurring user I want to be able to edit a booking that I have created.
  * When I'm on `/${spot}` page, or /${profile} page
    * I can click on a EDIT button it that takes me to `/spots/booking` page where I can EDIT my previous booking.
       * If I submit my update, I will be taken to '/${profile}' to view changes.
       * If I click CANCEL button it takes me to previous page without saving changes.
