# Users
### Sign Up
  * As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the /signup page:
      * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
        * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
### Log in
  * As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the log-in form.
        * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
  * As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
  * As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying the splash page.

# Business
### Business View
 * As a logged in user, I want to be able to view business and categories by food categories. 
    * While on a business page:
       * I can view details of the selected business. 
### Business Creation
 * As a logged in user, I want to be able to create a new business.  
    * While on the /business/new page:
       * I can see a button that will display a business creation modal. 
    * When I enter invalid data on the new business page:
       * I would like the website to inform me of the validations I failed to pass.
### Business Update
  * As a logged in user, I want to be able to update an existing business that I own.
    * While I am on the /businesses/:id page:
       * I would like to edit the existing business name, my email address, my phone number, my website, business food categories, address, etc.
    * When I enter invalid data on the existing business page:
       * I would like the website to inform me of the validations I failed to pass.
### Business Deletion
  * As a logged in user, I want to be able to delete an existing business that I own, along with all reviews inside that business. 
    * When I’m on a project page or on my profile page:
      * I can click a delete button, and it will delete the business entirely.

# Review
### Review View
  * As a logged in user, I want to be able to view reviews and stars of a business.
     * When I am on a business page:
         * I can view reviews and stars that are associated with a business and all reviews that I wrote.
### Review Creation
  * As a logged in user, I want to be able to create a new review and give stars for a business.
    * When I’m on a business page:
      * I want to see a button that will display a review creation modal.
### Review Update
  *  As a logged in user, I want to be able to change the review of a business I wrote.
### Review Deletion
  * As a logged in user, I want to be able to delete any one of my reviews that I wrote by clicking the delete button when the task is no longer needed. 