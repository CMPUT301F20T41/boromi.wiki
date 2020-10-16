# Table of Contents
#### 1. [Welcome Interface](#welcome-interface)
#### 2. [Create Account Interface](#create-account-interface)
#### 3. [Login Interface](#login-interface)
#### 4. [Forgot Password Interface](#forgot-password-interface)
#### 5. [User Books Interfaces](#user-books-interfaces)
#### 6. [Other Books Interfaces](#other-books-interfaces)
#### 7. [Search Interface](#search-interface)
#### 8. [Map Interface](#map-interface)
#### 9. [User Settings Interface](#user-settings-interface)
#### 10. [Edit Contact Information Interface](#edit-contact-information-interface)
#### 10. [Barcode Scanning Interface](#barcode-scanning-interface)
#### 11. [Add Book Interface](#add-book-interface)
#### 12. [Edit Book Interface](#edit-book-interface)
#### 13. [Pick a Location Interface](#pick-a-location-interface)
#### 13. [Book Photo Interfaces](#book-photo-interfaces)

# Welcome Interface

The Welcome Interface is the first thing Boromi users will see when they install the app. Here they are greeted with a friendly call to action, which prompts them to either create an account or login with an existing account. 
* Clicking the "Create An Account" button will bring them to the "Create Account" interface.
* Clicking the "Login" button will bring them to the "Login" interface.

![Welcome Page](https://user-images.githubusercontent.com/39068407/96182583-eada9480-0ef2-11eb-89b0-2512683131c8.png)

### Requirements Covered
This interface doesn't explicitly cover any requirements but is essential to the flow of the application.

# Create Account Interface

The Create Account Interface is where users will enter their Full Name, Email Address, Desired Username, and Password. Once users enter that information, they will click the "Create Account" button.
* If successful, the app will bring them to the "My Available Books" interface
* If failed, the app will display an error to show the user what went wrong

![Create Account](https://user-images.githubusercontent.com/39068407/96183266-e1056100-0ef3-11eb-8517-4e1d1ab6859d.png)

### Requirements Covered
* **US 02.01.01:** As an owner or borrower, I want a profile with a unique username and my contact information.

# Login Interface
The Login Interface is where users will attempt to login with their Username and Password. Once a user enters their credentials, they will click the "Login" button.
* If successful, the app will bring them to the "My Available Books" interface
* If failed, the app will display an error to show the user what went wrong

Users may not always remember the password to their account, so we added a "Forgot Password" button, which will redirect users to the "Forgot Password" interface.

![Login](https://user-images.githubusercontent.com/39068407/96183836-c41d5d80-0ef4-11eb-9f7e-ef2a6848a87c.png)

### Requirements Covered
* **US 02.01.01:** As an owner or borrower, I want a profile with a unique username and my contact information.

# Forgot Password Interface
The Forgot Password Interface is where users will go if they have forgotten their password. The user will input their username to the provided text field and click the "Send" button.
* If successful, a link to reset the user's password will be sent to the email address corresponding to the entered username
* If failed, the app will display an error to show the user what went wrong

![Forgot Password](https://user-images.githubusercontent.com/39068407/96184462-bd431a80-0ef5-11eb-835c-a6bc851f72dd.png)

### Requirements Covered
* **US 02.01.01:** As an owner or borrower, I want a profile with a unique username and my contact information.

# User Books Interfaces
The User Books Interfaces is a set of interfaces where users can see their available books, requested books, accepted books, and lent books. Each of the 4 categories has its own tab
* **Available Books:** The User Available Books Interface shows the user all their books which nobody has requested to borrow and are not being lent out to anybody
* **Requested Books:** The User Requested Books Interface shows the user all their books, which are being requested by other users. Users can either accept or deny requests. When the user accepts a request, all other requests for the same book are automatically denied. Users can also delete requested books, in which case all requests for that book will be denied.
* **Accepted Books:** The User Accepted Books Interface shows the user all their books, which they have accepted to give away but have not finalized the giveaway process. Users can delete an accepted book, in which case the accepted request will be reverted
* **Lent Books:** The User Lent Books Interface shows all their books currently being lent out to other users. Users can delete a book that is currently being lent out to another user, in which case any record of the book being borrowed will also be deleted.

![My Books - Available](https://user-images.githubusercontent.com/39068407/96186306-7c003a00-0ef8-11eb-941f-b305f9e2beaf.png)
![My Books - Requests](https://user-images.githubusercontent.com/39068407/96186304-7a367680-0ef8-11eb-9165-75aaae3b5e3f.png)
![My Books - Accepted](https://user-images.githubusercontent.com/39068407/96186297-76a2ef80-0ef8-11eb-8850-6c524fab7a26.png)
![My Books - Lent](https://user-images.githubusercontent.com/39068407/96188989-f206a000-0efc-11eb-9578-ad9b77d243f7.png)

### Requirements Covered
* **US 01.03.01:** As an owner or borrower, I want a book to have a status to be one of: available, requested, accepted, or borrowed.
* **US 01.04.01:** As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.
* **US 01.05.01:** As an owner, I want to view a list of all my books, filtered by status.
* **US 04.03.01:** As an owner, I want to be notified of a request. (User Requests Interface)
* **US 04.04.01:** As an owner, I want to view all the requests on one of my books. (User Requests Interface)
* **US 05.01.01:** As an owner, I want to accept a request on one of my books. (Any other requests on the book are declined.) (User Requests Interface)
* **US 05.02.01:** As an owner, I want to decline a request on one of my books. (User Requests Interface)


# Other Books Interfaces
The Other Books Interfaces is a set of interfaces where users can see books they've requested to borrow, books they've been accepted to borrow and books they're currently borrowing. Each of the 3 categories has its own tab.
* **Requested Books:** The Other Requested Books Interface shows the user all the books they requested to borrow.
* **Accepted Books:** The Other Accepted Books Interface shows the user all the books they have been accepted to borrow. For each book in this interface, the can click a "See Location" button, which will take the user to the "Book Exchange Map" interface where they can see the location where the exchange will take place
* **Borrowed Books:** The Other Borrowed BooksInterface shows the user all the books they are currently borrowing. For each book in this interface, the user can click a "Return" button, which will take them to the "Place Pin For Exchange" interface.

![Their Books - Requested](https://user-images.githubusercontent.com/39068407/96189777-5e35d380-0efe-11eb-9501-addad1d4c919.png)
![Their Books - Borrowed](https://user-images.githubusercontent.com/39068407/96187595-87ecfb80-0efa-11eb-8fa2-c59ddbd861c5.png)
![Their Books - Accepted](https://user-images.githubusercontent.com/39068407/96187596-87ecfb80-0efa-11eb-99dc-e2af42139899.png)

### Requirements Covered
* **US 04.02.01:** As a borrower, I want to view a list of books I have requested, each book with its description, owner username, and status. (Requested Books Interface)
* **US 05.03.01:** As a borrower, I want to be notified of an accepted request. (Accepted Books Interface)
* **US 05.04.01:** As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username. (Accepted Books Interface)
* **US 06.03.01:** As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username. (Borrowing Books Interface)

# Search Interface
The Search Interface is used for searching for books to borrow by a keyword in the name of the book. The search results will show a list of books that are either available or requested by other users. Each search result will show the Title, Author, ISBN, Owning User, Image, and Status for the book. Each search result will also present a "Place Request" button, which will allow the user to place a request on that book.

![Search](https://user-images.githubusercontent.com/39068407/96187864-f467fa80-0efa-11eb-8be1-8adc714e30c9.png)

### Requirements Covered
* **US 03.01.01:** As a borrower, I want to specify a keyword, and search for all books that are not currently accepted or borrowed whose description contains the keyword.
* **US 03.02.01:** As a borrower, I want search results to show each book with its description, owner username, and status.
* **US 04.01.01:** As a borrower, I want to request a book that is not currently accepted or borrowed.

# Map Interface
The Map Interface allows the user to view the locations of all their returns and pickups. The pins can be tapped to reveal which book is to be exchanged at the location.

![Map book](https://user-images.githubusercontent.com/42561238/96194198-19fb0100-0f07-11eb-9b8a-d745d671695a.png)
![Map for Meetups](https://user-images.githubusercontent.com/42561238/96194208-1ebfb500-0f07-11eb-8844-8164d3ffb4ad.png)

### Requirements Covered
* **US 09.02.01:** As a borrower, I want to view the geolocation of where to receive a book I will be borrowing.


# User Settings Interface
The User Settings Interface allows the user to log out and view and edit their user profile. The user can edit their profile by clicking the pencil icon next to their information.

![Settings](https://user-images.githubusercontent.com/42561238/96193695-f8e5e080-0f05-11eb-9894-3e551fb996e8.png)
### Requirements Covered
* **US 02.01.01:** As an owner or borrower, I want a profile with a unique username and my contact information.

# Edit Contact Information Interface
The Edit Contact Information Interface allows users to change either their Email Address or their First Name. The Interface provides two text fields where users can enter their updated information and a button to confirm their changes.

![Edit-Contact-Info](https://user-images.githubusercontent.com/39068407/96272593-8881a280-0f8b-11eb-817d-b9dd7edf1f82.PNG)
### Requirements Covered
* **US 02.02.01:** As an owner or borrower, I want to edit the contact information in my profile.

# Barcode Scanning Interface
The Barcode Scanning Interface allows users to scan the ISBN on the back of a book and perform an action. The Barcode Scanning Interface can be accessed by clicking the "Scan" icon on the App Bar. The Barcode Scanning Interface will be the default android camera interface. 

![Scanner](https://user-images.githubusercontent.com/39068407/96191968-60019600-0f02-11eb-8da1-6bafd2988d78.png)

If the book is one which an owner has accepted to give away, then a "Start Giveaway Process" action will popup.

![Owner Initializing](https://user-images.githubusercontent.com/39068407/96191967-5f68ff80-0f02-11eb-9aea-16c527bb0965.png)

If the book is one which a borrower has been accepted to borrow, then a "Finalize Giveaway Process" action will popup.

![Borrower Confirming](https://user-images.githubusercontent.com/39068407/96191962-5ed06900-0f02-11eb-8e1b-31de5e922eeb.png)

If the book is one which a borrower is borrowing and has chosen to return, a "Initialize Return Process" action will popup.

![Borrower Initializing](https://user-images.githubusercontent.com/39068407/96191971-609a2c80-0f02-11eb-8d9e-a9cb5b50d47a.png)

If the book is one in which an owner is getting back from an owner, a "Finalize Return Process" action will popup.

![Owner Confirming](https://user-images.githubusercontent.com/39068407/96191970-609a2c80-0f02-11eb-8b67-d78b7ff50f4b.png)

### Requirements Covered
* **US 01.02.01:** As an owner, I want the book description by scanning it off the book (at least the ISBN).
* **US 06.01.01:** As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.
* **US 06.02.01:** As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.
* **US 07.01.01:** As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.
* **US 07.02.01:** As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.

# Add Book Interface
The Add Book Interface allows users to add a book to their collection. The Add Book Interface can be accessed by clicking the "Add" button in the app bar. To add a book, users must enter the title, author and ISBN of the book (Adding an image is optional)

![Add-Book](https://user-images.githubusercontent.com/39068407/96194177-0c457b80-0f07-11eb-91a0-8f16ed565e88.PNG)

### Requirements Covered
* US 01.01.01: As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).

# Edit Book Interface
The Edit Book Interface allows users to edit information for a book in their collection. The Edit Book Interface can be accessed by clicking the "3 dot/more" button in the "My Available Books" Interface.

![Edit-Book](https://user-images.githubusercontent.com/39068407/96194174-0bace500-0f07-11eb-89a0-a349070f5de9.PNG)

### Requirements Covered
* **US 01.06.01:** As an owner, I want to view and edit a book description in my books.

# Pick a Location Interface
The Pick a Location Interface allows the current holder of a book to place a pin at the location they want to meet to exchange the book. Once the pin is placed, the user must confirm the position.

![Map to Place Pin (2)](https://user-images.githubusercontent.com/42561238/96194506-bb825280-0f07-11eb-8766-b3bf08081470.png)

### Requirements Covered
* **US 09.01.01:** As an owner, I want to specify geolocation on a map of where to receive a book when I accept a request on the book.

# Book Photo Interfaces
The Book Photo Interfaces is a collection of Interface that allows users to add, update, or delete a photo on one of their books. Users can add/edit a photo by taking a picture or accessing a picture from their camera roll. Users can access the "Book Photo Menu" Interface (First picture below) by clicking the existing photo/avatar on one of their own books.

![Camera-Menu](https://user-images.githubusercontent.com/39068407/96272592-8881a280-0f8b-11eb-8414-3fdc74148d79.PNG)
![image 2](https://user-images.githubusercontent.com/39068407/96272591-87e90c00-0f8b-11eb-88ae-fc0dbea33324.png)
![image 5](https://user-images.githubusercontent.com/39068407/96272589-87e90c00-0f8b-11eb-8c78-8616db36958f.png)

### Requirements Covered
* US 08.01.01: As an owner, I want to optionally attach a photograph to a book of mine.
* US 08.02.01: As an owner, I want to delete any attached photograph for a book of mine.
* US 08.03.01: As an owner or borrower, I want to view any attached photograph for a book.

# Edit or Delete Menu Interface
The Edit or Delete Menu Interface allows users to edit or delete one of their books. This menu can be accessed by clicking the "More/3 dots" button in the [Users Available Books Interface](#user-books-interfaces)

**Note: Users should only be able to edit their books that don't have any requests, have not been accepted to borrow, are not being borrowed.**

![Edit-Delete-Menu](https://user-images.githubusercontent.com/39068407/96272587-87507580-0f8b-11eb-95cb-d64290762b26.PNG)

### Requirements Covered
* **US 01.06.01:** As an owner, I want to view and edit a book description in my books.
* **US 01.07.01:** As an owner, I want to delete a book in my books.

# Delete Book Menu Interface
The Delete Book Interface allows users to delete books owned by others. This menu can be accessed by clicking the "More/3 dots" button in the [User Books Interfaces] (#user-books-interfaces)

![Delete-Menu](https://user-images.githubusercontent.com/39068407/96272585-86b7df00-0f8b-11eb-9c71-535c7f451971.PNG)

### Requirements Covered
* **US 01.07.01:** As an owner, I want to delete a book in my books.

# View Other User Profile Interface
The View Other User Profile Interface allows users to view the Name, and Email Address of another user. This interface can be accessed by tapping the username of the user on any of the interfaces where it is made available.

![Other-User-Profile](https://user-images.githubusercontent.com/39068407/96272588-87e90c00-0f8b-11eb-9780-71416dc94c67.PNG)

### Requirements Covered
* **US 02.03.01**: As an owner or borrower, I want to retrieve and show the profile of a presented username.