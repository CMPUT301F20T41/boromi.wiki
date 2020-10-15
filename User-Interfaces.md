# Welcome Interface
The Welcome Interface is the first thing Boromi users will see when they install the app. Here they are greeted with a friendly call to action which prompts them to either create an account or login with an existing account. 
* Clicking the "Create An Account" button will bring them to the "Create Account" interface.
* Clicking the "Login" button will bring them to the "Login" interface.

![Welcome Page](https://user-images.githubusercontent.com/39068407/96182583-eada9480-0ef2-11eb-89b0-2512683131c8.png)

### Requirements Covered
This interface doesn't explicitly cover any requirements but is essential to the flow of the application

# Create Account Interface
The Create Account Interface is where users will enter their Full Name, Email Address, Desired Username, and Password. Once users enter that information, they will click the "Create Account" button.
* If successful, the app will bring them to the "My Available Books" interface
* If failed, the app will display an error to show the user what went wrong

![Create Account](https://user-images.githubusercontent.com/39068407/96183266-e1056100-0ef3-11eb-8517-4e1d1ab6859d.png)

### Requirements Covered
* Contributes to US 02.01.01

# Login Interface
The Login Interface is where users will attempt to login with their Username and Password. Once a user enters their credentials, they will click the "Login" button.
* If successful, the app will bring them to the "My Available Books" interface
* If failed, the app will display an error to show the user what went wrong

User's may not always remember the password to their account so we added a "Forgot Password" button which will redirect users to the "Forgot Password" interface.

![Login](https://user-images.githubusercontent.com/39068407/96183836-c41d5d80-0ef4-11eb-9f7e-ef2a6848a87c.png)

### Requirements Covered
* Contributes to US 02.01.01

# Forgot Password Interface
The Forgot Password Interface is where users will go if they have forgotten their password. The user will input their username to the provided text field and click the "Send" button.
* If successful, a link to reset the user's password will be sent to the email address corresponding to the entered username
* If failed, the app will display an error to show the user what went wrong

![Forgot Password](https://user-images.githubusercontent.com/39068407/96184462-bd431a80-0ef5-11eb-835c-a6bc851f72dd.png)

### Requirements Covered
* Contributes to US 02.01.01

# User Books Interfaces
The User Books Interfaces is a set of interfaces where users can see their available books, requested books, accepted books, and lent books. Each of the 4 categories has its own tab
* **Available Books:** The User Available Books Interface shows the user all their books which nobody has requested to borrow and are not being lent out to anybody
* **Requested Books:** The User Requested Books Interface shows the user all their books which are being requested by other users. Users can either accept or deny requests. When the user accepts a request, all other requests for the same book are automatically denied. Users can also delete requested books, in which case all requests for that book will be denied.
* **Accepted Books:** The User Accepted Books Interface shows the user all their books which they have accepted to give away but have not finalized the giveaway process. Users can delete an accepted book, in which case the accepted request will be reverted
* **Lent Books:** The User Lent Books Interface shows the user all their books which are currently being lent out to other users. Users can delete a book that is currently being lent out to another user, in which case any record of the book being borrowed will also be deleted.

![My Books - Available](https://user-images.githubusercontent.com/39068407/96186306-7c003a00-0ef8-11eb-941f-b305f9e2beaf.png)
![My Books - Requests](https://user-images.githubusercontent.com/39068407/96186304-7a367680-0ef8-11eb-9165-75aaae3b5e3f.png)
![My Books - Accepted](https://user-images.githubusercontent.com/39068407/96186297-76a2ef80-0ef8-11eb-8850-6c524fab7a26.png)
![My Books - Lent](https://user-images.githubusercontent.com/39068407/96188989-f206a000-0efc-11eb-9578-ad9b77d243f7.png)

### Requirements Covered
* US 01.03.01
* US 04.03.01 (User Requests Interface)
* US 04.04.01 (User Requests Interface)
* US 05.01.01 (User Requests Interface)


# Other Books Interfaces
The Other Books Interfaces is a set of interfaces where users can see books they've requested to borrow, books they've been accepted to borrow and books they're currently borrowing. Each of the 3 categories has its own tab.
* **Requested Books:** The Other Requested Books Interface shows the user all the books which they have requested to borrow.
* **Accepted Books:** The Other Accepted Books Interface shows the user all the books which they have been accepted to borrow. For each book in this interface, the can click a "See Location" button which will take the user to the "Book Exchange Map" interface where they can see the location where the exchange will take place
* **Borrowed Books:** The Other Borrowed BooksInterface shows the user all the books which they are currently borrowing. For each book in this interface, the user can click a "Return" button which will take them to the "Place Pin For Exchange" interface.

![Their Books - Requested](https://user-images.githubusercontent.com/39068407/96189777-5e35d380-0efe-11eb-9501-addad1d4c919.png)
![Their Books - Borrowed](https://user-images.githubusercontent.com/39068407/96187595-87ecfb80-0efa-11eb-8fa2-c59ddbd861c5.png)
![Their Books - Accepted](https://user-images.githubusercontent.com/39068407/96187596-87ecfb80-0efa-11eb-99dc-e2af42139899.png)

### Requirements Covered
* US 04.02.01 (Requested Books Interface)
* US 05.03.01 (Accepted Books Interface)
* US 05.04.01 (Accepted Books Interface)
* US 06.03.01 (Borrowing Books Interface)

# Search Interface
The Search Interface is used for searching for books to borrow by a keyword in the name of the book. The search results will show a list of books that are either available or requested by other users. Each search result will show the Title, Author, ISBN, Owning User, Image, and Status for the book. Each search result will also present a "Place Request" button which will allow the user to place a request on that book.

![Search](https://user-images.githubusercontent.com/39068407/96187864-f467fa80-0efa-11eb-8be1-8adc714e30c9.png)

### Requirements Covered
* US 03.01.01
* US 03.02.01
* US 04.01.01