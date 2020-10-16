# Entities / Collections
## Users
A **UUID** will uniquely identify users. When a user creates an account, firebase assigns that user an immutable UUID.

#### Why not identify users by their email address or username?
Both username and email addresses are guaranteed to be unique for all users. However, both of those things are mutable (per **US 02.02.01**). This means that any document that references the user would have to be changed every time they update their email address or username. This is a pretty rare event, but it would force us to implement more logic than is necessary.

### Fields
* **email:** The email field will serve as the user's primary credential when logging in. It will also be available for other users to view.
* **username:** The username field will not be used for authentication but rather as 'nickname.' This is how other users will identify a user.
* **name:** The name field is simply going to be the user's full name.
* **books:** The books field is going to be an array of book ids. Each referring to a document in the root-level book collection.

## Books
A **UUID** will uniquely identify books. When a user creates a book, we will have to generate a UUID for the book before being saved to firestore.

### Fields
* **title:** The title of the book.
* **author:** The author of the book.
* **isbn:** The 13-Digit International Standard Book Number of the Book.
* **owner:** The UUID of the book owner.
* **status:** One of the following strings
  * **available:** This book has no requests on it. This book has not been accepted for borrowing. This book is not being borrowed
  * **requested:** This book has at least 1 request, none of which have been accepted.
  * **accepted:** The owner of this book has accepted a request for the book, but the owner has not scanned the ISBN to initiate the trade
  * **accepted-awaiting-borrower-scan:** The owner of this book has accepted a request for the book, and they have scanned the ISBN to initiate the trade. However, the borrower has not scanned the ISBN to finish the trade
  * **borrowing:** The book owner has accepted a request for the book, and both parties have scanned the ISBN. The book requester has not opted to return the book.
  * **returning:** The book borrower has signalled that they would like to return the book, but they have not taken a picture to initiate the return process.
  * **returning-awaiting-owner-scan:** The book borrower has signalled that they would like to return the book, and they have not taken a picture to initiate the return process. However, the owner has not scanned the ISBN to finish the return.
* **borrower:** The UUID of the book borrower or NULL if there is none.
  * This field will be NULL if the book is in the available or requested state.
* **trade-coordinates:** The latitude and longitude of where a book exchange will happen or NULL.
  * This field will be NULL if the book is in the available, requested or borrowing state.
* **requests:** An array of UUIDs corresponding to all users which have placed a request on the book or NULL
  * This field will be NULL if the book is not in the requested state.

# Relationships
Having both the user and book collections as root-level collections is likely the optimal solution for our application and its use cases.

## Use Cases using Root-Level Collections
### Adding a book
To add a book, we need to insert it into the root-level books collection and add it to the user's book field.
**Note:** Nesting the books data under each user is a more optimal solution to this use case since we only have to update in one place

### Editing a book
To edit a book, we need to update the document with the corresponding book id.

### Loading all of a user's owned books
To load all of a user's books, we will need to access the books field in the user's document and then fetch information for each book.

**Note:** Nesting the book's data under each user is a more optimal solution to this use case since it can be done with 1 query. With root-level collections, we have to make 1 query for each book owned by the user.

### Loading all of a borrower's requested, borrowed, and accepted to borrow books
To load all the books which the user has requested, borrowed or been accepted to borrow, we have to query documents in the root level books collection.
* If a user appears in the books **requested** field, add the book to the user's requested books.
* If a user appears in the books **borrower** field, and the book's status is **accepted**, or * **accepted-awaiting-borrower-scan** then add the book to the user's accepted books.
* If a user appears in the books **borrower** field, and the book's status is **borrowing**, **returning**, or **returning-awaiting-owner-scan** then add the book to the user's borrowed books.

**Note:** Root Level Collections is the best solution to this use case since we don't have to perform nested queries, and we only get the information that we need.

### Searching for books which are requested or available
To search for requested or available books, we have to query across the root-level books collection.

**Note:** Root Level Collections is the best solution to this use case since we don't have to perform nested queries.

### Fetching another user's contact information
To get another user's contact information, we need to query the user's collection by their username, then fetch the resulting document.

**Note:** Root Level Collections is the best solution to this use case since we won't load more data than we need.