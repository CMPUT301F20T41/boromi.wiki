### Table Of Contents
- [Welcome Interface](#welcome-interface)
- [Create Account Interface](#create-account-interface)
- [Login Interface](#login-interface)
- [Forgot Password Interface](#forgot-password-interface)
- [User Books Interfaces](#user-books-interfaces)
- [Add Book Interface](#add-book-interface)
- [Edit Book Interface](#edit-book-interface)
- [Edit or Delete Book Menu Interface](#edit-or-delete-book-menu-interface)
- [Book Photo Interfaces](#book-photo-interfaces)
- [Other Books Interfaces](#other-books-interfaces)
- [Search Interface](#search-interface)
- [Map Interface](#map-interface)
- [Pick a Location Interface](#pick-a-location-interface)
- [User Settings Interface](#user-settings-interface)
- [View Other User Profile Interface](#view-other-user-profile-interface)
- [Edit Contact Information Interface](#edit-contact-information-interface)
- [Barcode Scanning Interface](#barcode-scanning-interface)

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

![Create Account](https://user-images.githubusercontent.com/39068407/96300095-3bfd8d80-0fb2-11eb-9bd9-b110fec2c09d.png)

### Requirements Covered
* **US 02.01.01:** As an owner or borrower, I want a profile with a unique username and contact information.

# Login Interface
The Login Interface is where users will attempt to login with their Email Address and Password. Once a user enters their credentials, they will click the "Login" button.
* If successful, the app will bring them to the "My Available Books" interface
* If failed, the app will display an error to show the user what went wrong

Users may not always remember the password to their account, so we added a "Forgot Password" button, which will redirect users to the [Forgot Password Interface](#forgot-password-interface).

![Login](https://user-images.githubusercontent.com/39068407/96300090-3acc6080-0fb2-11eb-9af7-e4d59e15df19.png)

### Requirements Covered
* **US 02.01.01:** As an owner or borrower, I want a profile with a unique username and contact information.

# Forgot Password Interface
The Forgot Password Interface is where users will go if they have forgotten their password. The user will input their Email Address to the provided text field and click the "Send" button.
* If successful, a link to reset the user's password will be sent to the entered email address.
* If failed, the app will display an error to show the user what went wrong.

![Forgot Password](https://user-images.githubusercontent.com/39068407/96300089-3acc6080-0fb2-11eb-84ea-b3165ff651fc.png)

### Requirements Covered
* **US 02.01.01:** As an owner or borrower, I want a profile with a unique username and contact information.

# User Books Interfaces
The User Books Interfaces is a set of interfaces where users can see their available books, requested books, accepted books, and lent books. Each of the 4 categories has its own tab
* **Available Books:** The User Available Books Interface shows the user all their books which nobody has requested to borrow and are not being lent out to anybody
* **Requested Books:** The User Requested Books Interface shows the user all their books, which are being requested by other users. Users can either accept or deny requests. When the user accepts a request, all other requests for the same book are automatically denied. Users can also delete requested books, in which case all requests for that book will be denied.
* **Accepted Books:** The User Accepted Books Interface shows the user all their books, which they have accepted to give away but have not finalized the giveaway process. Users can delete an accepted book, in which case the accepted request will be reverted
* **Lent Books:** The User Lent Books Interface shows all their books currently being lent out to other users. Users can delete a book that is currently being lent out to another user, in which case any record of the book being borrowed will also be deleted.

![My Books - Available](https://user-images.githubusercontent.com/39068407/96300489-d52ca400-0fb2-11eb-8714-b6edd9a3c3f7.png)
![My Books - Requests](https://user-images.githubusercontent.com/39068407/96300487-d4940d80-0fb2-11eb-8596-c834a7502635.png)
![My Books - Accepted](https://user-images.githubusercontent.com/39068407/96300486-d4940d80-0fb2-11eb-870a-dc20696a4fc6.png)
![My Books - Lent](https://user-images.githubusercontent.com/39068407/96300485-d3fb7700-0fb2-11eb-9fa7-b98540e4ccdb.png)

### Requirements Covered
* **US 01.03.01:** As an owner or borrower, I want a book to have a status to be one of available, requested, accepted, or borrowed.
* **US 01.04.01:** As an owner, I want to view a list of all my books and their descriptions, statuses, and current borrowers.
* **US 01.05.01:** As an owner, I want to view a list of all my books, filtered by status.
* **US 04.03.01:** As an owner, I want to be notified of a request. (User Requests Interface)
* **US 04.04.01:** As an owner, I want to view all the requests on one of my books. (User Requests Interface)
* **US 05.01.01:** As an owner, I want to accept a request for one of my books. (Any other requests on the book are declined.) (User Requests Interface)
* **US 05.02.01:** As an owner, I want to decline a request for one of my books. (User Requests Interface)

# Add Book Interface
The Add Book Interface allows users to add a book to their collection. The Add Book Interface can be accessed by clicking the "Add" button in the app bar. To add a book, users must enter the title, author and ISBN of the book (Adding an image is optional)

![Add Book](https://user-images.githubusercontent.com/39068407/96301490-8122bf00-0fb4-11eb-96b7-b4cf266b87df.png)

### Requirements Covered
* US 01.01.01: As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).

# Edit Book Interface
The Edit Book Interface allows users to edit information for a book in their collection. The Edit Book Interface can be accessed by clicking the "3 dot/more" button in the "My Available Books" Interface.

![Edit Book](https://user-images.githubusercontent.com/39068407/96301624-b0d1c700-0fb4-11eb-8d1e-537ad3f8bfe4.png)

### Requirements Covered
* **US 01.06.01:** As an owner, I want to view and edit a book description in my books.

# Edit or Delete Book Menu Interface
The Edit or Delete Menu Interface allows users to edit or delete one of their books. This menu can be accessed by clicking the "More/3 dots" button in the [Users Available Books Interface](#user-books-interfaces)

**Note: Users should only be able to edit their books that don't have any requests, have not been accepted to borrow, are not being borrowed.**

![Edit Delete Menu](https://user-images.githubusercontent.com/39068407/96301810-f8585300-0fb4-11eb-8a30-fe49b3fe3ce8.png)

### Requirements Covered
* **US 01.06.01:** As an owner, I want to view and edit a book description in my books.
* **US 01.07.01:** As an owner, I want to delete a book in my books.

# Book Photo Interfaces
The Book Photo Interfaces is a collection of Interface that allows users to add, update, or delete a photo on one of their books. Users can add/edit a photo by taking a picture or accessing a picture from their camera roll. Users can access the "Book Photo Menu" Interface (First picture below) by clicking the existing photo/avatar on one of their own books.

![image 12](https://user-images.githubusercontent.com/39068407/96302020-45d4c000-0fb5-11eb-81a0-72bfc7e02ec7.png)
![image 2](https://user-images.githubusercontent.com/39068407/96302013-43726600-0fb5-11eb-8e38-3dddd8e20b3f.png)
![image 5](https://user-images.githubusercontent.com/39068407/96302016-44a39300-0fb5-11eb-918e-02db0907711d.png)

### Requirements Covered
* US 08.01.01: As an owner, I want to attach a photograph to a book of mine optionally.
* US 08.02.01: As an owner, I want to delete any attached photograph for a book of mine.
* US 08.03.01: As an owner or borrower, I want to view any attached photograph for a book.

# Other Books Interfaces
The Other Books Interfaces is a set of interfaces where users can see books they've requested to borrow, books they've been accepted to borrow and books they're currently borrowing. Each of the 3 categories has its own tab.
* **Requested Books:** The Other Requested Books Interface shows the user all the books they requested to borrow.
* **Accepted Books:** The Other Accepted Books Interface shows the user all the books they have been accepted to borrow. For each book in this interface, the can click a "See Location" button, which will take the user to the "Book Exchange Map" interface where they can see the location where the exchange will take place
* **Borrowed Books:** The Other Borrowed BooksInterface shows the user all the books they are currently borrowing. For each book in this interface, the user can click a "Return" button, which will take them to the "Place Pin For Exchange" interface.

![Their Books - Borrowed](https://user-images.githubusercontent.com/39068407/96300675-32c0f080-0fb3-11eb-93d4-a5be34723170.png)
![Their Books - Requested](https://user-images.githubusercontent.com/39068407/96300680-35234a80-0fb3-11eb-9f19-4f1a535b8fbe.png)
![Their Books - Accepted](https://user-images.githubusercontent.com/39068407/96300696-3a809500-0fb3-11eb-91b2-69e6d1fdaded.png)

### Requirements Covered
* **US 04.02.01:** As a borrower, I want to view a list of books I have requested, each book with its description, owner username, and status. (Requested Books Interface)
* **US 05.03.01:** As a borrower, I want to be notified of an accepted request. (Accepted Books Interface)
* **US 05.04.01:** As a borrower, I want to view a list of books I have requested that are accepted, each book with its description and owner username. (Accepted Books Interface)
* **US 06.03.01:** As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username. (Borrowing Books Interface)

# Search Interface
The Search Interface is used for searching for books to borrow by a keyword in the name of the book. The search results will show a list of books that are either available or requested by other users. Each search result will show the Title, Author, ISBN, Owning User, Image, and Status for the book. Each search result will also present a "Place Request" button, which will allow the user to place a request on that book.

![Search](https://user-images.githubusercontent.com/39068407/96300788-656ae900-0fb3-11eb-8e41-5e5e4ece8cc7.png)

### Requirements Covered
* **US 03.01.01:** As a borrower, I want to specify a keyword and search for all books that are not currently accepted or borrowed whose description contains the keyword.
* **US 03.02.01:** As a borrower, I want search results to show each book with its description, owner username, and status.
* **US 04.01.01:** As a borrower, I want to request a book that is not currently accepted or borrowed.

# Map Interface
The Map Interface allows the user to view the locations of all their returns and pickups. The pins can be tapped to reveal which book is to be exchanged at the location.

![Map for Meetups](https://user-images.githubusercontent.com/39068407/96300798-6b60ca00-0fb3-11eb-8606-fc32f73c3294.png)

### Requirements Covered
* **US 09.02.01:** As a borrower, I want to view the geolocation of where to receive a book I will be borrowing.

# Pick a Location Interface
The Pick a Location Interface allows the current holder of a book to place a pin at the location they want to meet to exchange the book. Once the pin is placed, the user must confirm the position.

![Map to Place Pin](https://user-images.githubusercontent.com/39068407/96300795-69970680-0fb3-11eb-986d-187307e28e53.png)

### Requirements Covered
* **US 09.01.01:** As an owner, I want to specify geolocation on a map of where to receive a book when I accept a request on the book.

# User Settings Interface
The User Settings Interface allows the user to log out and view and edit their user profile. The user can edit their profile by clicking the pencil icon next to their information.

![Settings](https://user-images.githubusercontent.com/39068407/96300808-70257e00-0fb3-11eb-8a88-29ac1adb3338.png)

### Requirements Covered
* **US 02.01.01:** As an owner or borrower, I want a profile with a unique username and contact information.

# View Other User Profile Interface
The View Other User Profile Interface allows users to view the Name and Email Address of another user. This interface can be accessed by tapping the user's username on any of the interfaces where it is made available.

![Other User Profile](https://user-images.githubusercontent.com/39068407/96302216-9fd58580-0fb5-11eb-9d9b-c3942ef2dba0.png)

### Requirements Covered
* **US 02.03.01**: As an owner or borrower, I want to retrieve and show a presented username profile.

# Edit Contact Information Interface
The Edit Contact Information Interface allows users to change either their Email Address or their First Name. The Interface provides two text fields where users can enter their updated information and a button to confirm their changes.

![Edit Contact Information](https://user-images.githubusercontent.com/39068407/96302281-c4c9f880-0fb5-11eb-81da-43ad2c5a7868.png)

### Requirements Covered
* **US 02.02.01:** As an owner or borrower, I want to edit my profile's contact information.

# Barcode Scanning Interface
The Barcode Scanning Interface allows users to scan the ISBN on the back of a book and perform an action. The Barcode Scanning Interface can be accessed by clicking the "Scan" icon on the App Bar. The Barcode Scanning Interface will be the default android camera interface. 

![Scanner](https://user-images.githubusercontent.com/39068407/96300800-6dc32400-0fb3-11eb-811a-5d4141170b34.png)

If the book is one which an owner has accepted to give away, then a "Start Giveaway Process" action will popup.

![Owner Initializing](https://user-images.githubusercontent.com/39068407/96301262-28532680-0fb4-11eb-8854-a2dd3f62c657.png)

If the book is one which a borrower has been accepted to borrow, then a "Finalize Giveaway Process" action will popup.

![Borrower Confirming](https://user-images.githubusercontent.com/39068407/96301261-28532680-0fb4-11eb-8162-b7edbcbb0d2b.png)

If the book is one which a borrower is borrowing and has chosen to return, a "Initialize Return Process" action will popup.

![Borrower Initializing](https://user-images.githubusercontent.com/39068407/96301260-28532680-0fb4-11eb-92ab-e5a22dd519a8.png)

If the book is one in which an owner is getting back from an owner, a "Finalize Return Process" action will popup.

![Owner Confirming](https://user-images.githubusercontent.com/39068407/96301257-27ba9000-0fb4-11eb-981d-0763e3521e77.png)

### Requirements Covered
* **US 01.02.01:** As an owner, I want the book description by scanning it off the book (at least the ISBN).
* **US 06.01.01:** As an owner, I want to hand over a book by scanning the book ISBN code and denoting it as borrowed.
* **US 06.02.01:** As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.
* **US 07.01.01:** As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.
* **US 07.02.01:** As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.