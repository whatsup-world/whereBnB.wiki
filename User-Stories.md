## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

Acceptance Criteria:
* There should be a sign-up form that pops up when the user clicks on the "Sign Up" button.
* If the form is submitted with invalid data, the form should re-render with error messages.
* There should be a "Cancel" button on the form, that when clicked, redirects the user back to the home page without signing up.
* The website should log the user in after successfully submitting a sign up form, and redirect them to the songs page.

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the `/login` page:
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the log-in form.
    * When I enter invalid data in the log-in form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

Acceptance Criteria:
* There should be a log in form that pops up when the user clicks on the "Log In" button.
* If the form is submitted with invalid data, the form should re-render with error messages.
* There should be a "Cancel" button on the form, that when clicked, redirects the user back to the home page without logging in.
* The website should log the user in after successful submission, and redirect them to the songs page.

### Demo Login
* As an unregistered and unauthorized user, I would like an easy to find button on homepage to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on the homepage:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.

Acceptance Criteria:
* There should be a "Demo Log In" button on the homepage.
* The website should log the user in as a test user, and redirect the user to the songs page.
* There should be a "Demo Log Out" button, that when clicked, redirects the user back to the home page without logging in.

### Log Out
* As a logged-in user, I want to log out via an easy to find `/logout` button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to the home page displaying music.
            * So that I can easily log out to keep my information secure.

Acceptance Criteria:
* There should be a "Log Out" button on the home page or profile page.
* When users click the "Log Out" button, log the user out and redirect them to the home page.


## Houses
### Creating a House
* As a logged in user, I can create a new house...
    * So that I can share my house with customers.
    * So that I can share pictures and easy-to-access information to potential customers.

Acceptance Criteria:
* There should be a 'create a new house' button in the navbar that directs to ```/houses/new``` form to create a new house.
* The user can add in details about the house including: name, address, city, state, zip, price and description.
* If the form is submitted with invalid data the form should re-render with error messages.
* if the form is submitted correctly, the user should be redirected to the ```/houses/:houseId``` page.
* The form should have a 'Cancel' button that redirects the user back to the previous page.

### Viewing Houses
* As a logged out user, I want to be able to browse the website and view all the available houses...
    * So that I can explore and find a house to live.
    * So that I can see the price and descriptions of houses and decide whether I want to book.
* As a logged in user, I want to be able to browse the website and view all the available houses...
    * So that I can bookmark a house.

Acceptance Criteria:
* There should be a list of recently reviewed house on the home page.
* There should be a ```houses``` page that shows all the housees that match the search and filter options selected by the user.
* The user should be able to select a house of interest and see house photos and details.
* The logged in user should be able to bookmark a specific house.


### Editing Houses
* As a logged in user, I want to be able to edit my own houses by clicking an 'Edit' button associated with my house.
  * When I'm on the ```/houses/:houseId``` page:
    * I can click "Edit" to make permanent changes to my house.
      * So that I can update my house's price.
      * So that I can update my house's address, city, state, zip.
      * So that I can update my house's descriptions.

Acceptance Criteria:
 * There should be a button that opens the edit form and says 'Edit house'.
 * Edit button should not be accessible by user that is not logged in nor by a user that is not the owner of the house.
 * Edit form should allow user to: remove a house, update the price of the house, update address, city, state, zip of the house , update description of the house.
 * There should be a "Cancel" button on the form that closes the edit form.
 * There should be a "Save Changes" button on the form that permanently updates the house.


### Deleting Houses
* As a logged in user, I want to be able to delete my houses by clicking a 'Delete' button associated with the specific house.
  * When I'm on the ```/houses/:houseId``` page:
    * I can click "Delete" to permanently delete houses I have posted.
      * So that if I shut down my house, I can remove it from the website

Acceptance Criteria:
 * There should be a confirmation form that pops up when user clicks the "delete" button with a message warning the user that the deletion will be permanent.
 * When user confirms the deletion, the house should be permanently removed from the application and the database.
 * Delete button of a house should only be accessible by the logged-in owner of the house.





## Bookings
### Creating a Booking
* As a logged in user, I can create a new booking for a house
    * So that I can confirm the house to live.

Acceptance Criteria:
* There should be a 'book this house' button on the house that directs to ```/bookings``` form to create a new booking.
* The user can add the specific startdate and enddate about the booking.
* If the form is submitted with invalid data the form should re-render with error messages.
* if the form is submitted correctly, the user should be redirected to the ```/bookings/:bookingId``` page.
* The form should have a 'Cancel' button that redirects the user back to the previous page.

### Reading Bookings
* As a logged in user, I can review my bookings
    * So that I can confirm the house details and locations.

Acceptance Criteria:
* There should be a 'view my bookings' button on the navbar directs to ```/bookings/:bookingId``` page.
* The form should have a 'Edit booking' button that redirects the user back to the previous page.

### Updating a Booking
* As a logged in user, I can edit my bookings
    * When I'm on the ```/bookings/:bookingId``` page:
        * I can click "Edit" to make permanent changes to my booking.
        * So that I can update my booking's startdate and enddate.

Acceptance Criteria:
 * There should be a button that opens the edit form and says 'Edit booking'.
 * Edit button should not be accessible by user that is not logged in nor by a user that is not the owner of the booking.
 * Edit form should allow user to: remove a booking, update the startdate and enddate of the booking.
 * There should be a "Cancel" button on the form that closes the edit form.
 * There should be a "Save Changes" button on the form that permanently updates the booking.

 ### Deleting a Booking
 * As a logged in user, I can delete my bookings
     * When I'm on the ```/bookings/:bookingId``` page:
        * I can click "Delete" to delete my booking.

Acceptance Criteria:
 * There should be a button 'Delete booking'.
 * Delete button should not be accessible by user that is not logged in nor by a user that is not the owner of the booking.
 * There should be a "Cancel" button on the page that cancel the delete.
 * There should be a "Confirm" button on the page that permanently delete the booking.
