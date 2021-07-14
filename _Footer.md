- Home

     - As an unauthorized user when I land on the homepage. I want to be able to a view a title and a small summary of what the site offers.
     -  As an authorized user on the homepage, I want to have a button to redirect me to the sign-up page as well as a button to redirect me to the login page. 

- Users

  - Sign Up

  - As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

    - When I'm on the /signup page:
    - I would like to be able to enter a username, email, and password on a clearly laid out page.
    - I would like the website to log me in upon successful completion of the sign-up form.
    - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - I would like the website to provide me information about validation errors.
    - So that I can try again with new inputs.

  - Log in

  - As a registered and unauthorized user, I want to be able to log in to the website via a log-in form

    - /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
    - with invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill the forms I entered valid data into.

  - Demo User

  - As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

    - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
    - So that I can test the site's features and functionality without needing to stop and enter credentials.

  - Log out
  - As a logged-in user, I want to log out via an easy-to-find logout button on the navigation bar.
    - While on any page of the site:
    - I can log out of my account and be redirected to a page displaying recent tasks and lists.
      - So that I can easily log out to keep my information secure.

---

- Dashboard + Portfolio

  - Displaying Portfolio

  - As a logged-in user, I want to be able to view a selection of the most recent notes (description of notes).

    - When I'm on the /notes page:
    - I can view the notes container in the owner book.
      - So that I can create and read notes.

  - Updating notes

  - As a logged in user, I want to be able to edit my notes by clicking an Edit button associated with description appear.

    - When I'm on the /notes, /notes/:id, or /users/:id/notes pages:
    - I can click "Edit" to make permanent changes to notes I have created.
      - So that I can fix any errors I make in my notes.

  - Deleting Tasks

  - As a logged in user, I want to be able to delete my notes by clicking a Delete button associated with the notes anywhere that notes appear.
    - When I'm on the /notes, /notes/:id, or /users/:id/notes pages:
    - I can click "Delete" to permanently delete notes I have created.

- FauxBooks

  - Create Books

  - As a logged in user, I want to be able to post new books.

    - When I'm on the /new-books page:
    - I can write and submit a new book.
      - So that I can organize my books.

  - Displaying Books

  - As a logged in or logged out user, I want to be able to view a selection of the most recent books.

    - When I'm on the /bookspage:
    - I can view the ten most recently posted books.
      - So that I can create and new books.

  - Updating Lists

  - As a logged in user, I want to be able to edit my books by clicking an Edit button associated with the book.

    - When I'm on the /books, /books/:id, or /users/:id/bookspages:
    - I can click "Edit" to make permanent changes to books I have created.
      - So that I can fix any errors I make in my books.

  - Deleting List

  - As a logged in user, I want to be able to delete my lists by clicking a Delete button associated with the notes anywhere that note appear.
    - When I'm on the /books, /books/:id, or /users/:id/books pages:
    - I can click "Delete" to permanently delete books I have created.
  - As a logged in user, if I delete an incomplete book, I want to be informed.

  - List Summary

  - As a logged in user, I want to be able to view a detailed summary of the number of books on a list.

  - Demo Button

    - As a demo user, I want to have full access to the functionalities to demo test.
      - When I'm on the appropriate route:
        - I want to be able to:
          - create notes
          - create books
          - delete notes and books
          - search through my books
          - filter the search results
          - see a summary of my books
