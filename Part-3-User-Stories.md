## Part 3 User Stories For Boromi 📚
Link to list of User stories each individual worked on https://docs.google.com/spreadsheets/d/1-Yuvzy0Gh32zbBF1eVICsaJf2fAbDY9mmacypXt6m5s/edit?usp=sharing
<table class="table table-striped table-bordered">
   <thead>
      <tr>
         <th>Task ID</th>
         <th>Rationale</th>
      <tr>
         <td>US 01.01.01<\td>
         <td>As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).<\td>
      </tr>
      <tr>
         <td>US 01.03.01<\td>
         <td>As an owner or borrower, I want a book to have a status to be one of: available, requested, accepted, or borrowed.<\td>
      </tr>
      <tr>
         <td>US 01.04.01<\td>
         <td>As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.<\td>
      </tr>
      <tr>
         <td>US 01.05.01<\td>
         <td>As an owner, I want to view a list of all my books, filtered by status.<\td>
      </tr>
      <tr>
         <td>US 01.06.01<\td>
         <td>As an owner, I want to view and edit a book description in my books.<\td>
      </tr>
      <tr>
         <td>US 01.07.01<\td>
         <td>As an owner, I want to delete a book in my books.<\td>
      </tr>
      <tr>
         <td>US 03.01.01<\td>
         <td>As a borrower, I want to specify a keyword, and search for all books that are not currently accepted or borrowed whose description contains the keyword.<\td>
      </tr>
      <tr>
         <td>US 03.02.01<\td>
         <td>As a borrower, I want search results to show each book with its description, owner username, and status.<\td>
      </tr>
      <tr>
         <td>US 04.01.01<\td>
         <td>As a borrower, I want to request a book that is not currently accepted or borrowed.<\td>
      </tr>
      <tr>
         <td>US 04.02.01<\td>
         <td>As a borrower, I want to view a list of books I have requested, each book with its description, owner username, and status.<\td>
      </tr>
      <tr>
         <td>US 04.04.01<\td>
         <td>As an owner, I want to view all the requests on one of my books.<\td>
      </tr>
      <tr>
         <td>US 05.01.01</td>
         <td>As an owner, I want to accept a request on one of my books. (Any other requests on the book are declined.)</td>
      </tr>
      <tr>
         <td>US 05.02.01</td>
         <td>As an owner, I want to decline a request on one of my books.</td>
      </tr>
      <tr>
         <td>US 05.04.01</td>
         <td>As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username.</td>
      </tr>
      <tr>
         <td>US 06.03.01</td>
         <td>As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username.</td>
      </tr>
      <tr>
         <td>US 08.01.01</td>
         <td>As an owner, I want to optionally attach a photograph to a book of mine.</td>
      </tr>
      <tr>
         <td>US 08.02.01</td>
         <td>As an owner, I want to delete any attached photograph for a book of mine.</td>
      </tr>
      <tr>
         <td>US 08.03.01</td>
         <td>As an owner or borrower, I want to view any attached photograph for a book.</td>
      </tr>
   </tbody>
</table>

## Additional Features
* Dependency Injection - Dagger
* Executor Service for Concurrent & Async tasks
* Used Mockito Testing Framework for Unit Test
* Beautiful UI/UX
* Users have the ability to reset their password.

## Incomplete User Stories, To Be Done In Part 4
<table class="table table-striped table-bordered">
   <thead>
      <tr>
         <th>Task ID</th>
         <th>Rationale</th>
      <tr>
         <td>US 01.02.01<\td>
         <td>As an owner, I want the book description by scanning it off the book (at least the ISBN).<\td>
      </tr>
      <tr>
         <td>US 02.01.01<\td>
         <td>As an owner or borrower, I want a profile with a unique username and my contact information.<\td>
      </tr>
      <tr>
         <td>US 02.02.01<\td>
         <td>As an owner or borrower, I want to edit the contact information in my profile.<\td>
      </tr>
      <tr>
         <td>US 02.03.01<\td>
         <td>As an owner or borrower, I want to retrieve and show the profile of a presented username.<\td>
      </tr>
      <tr>
         <td>US 04.03.01<\td>
         <td>As an owner, I want to be notified of a request.<\td>
      </tr>
      <tr>
         <td>US 05.03.01</td>
         <td>As a borrower, I want to be notified of an accepted request.</td>
      </tr>
      <tr>
         <td>US 05.05.01</td>
         <td>As a requester, I want to be notified if the request on a book is declined</td>
      </tr>
      <tr>
         <td>US 06.01.01</td>
         <td>As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.</td>
      </tr>
      <tr>
         <td>US 06.02.01</td>
         <td>As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.</td>
      </tr>
      <tr>
         <td>US 07.01.01</td>
         <td>As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.</td>
      </tr>
      <tr>
         <td>US 07.02.01</td>
         <td>As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.</td>
      </tr>
      <tr>
         <td>US 09.01.01</td>
         <td>As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book.</td>
      </tr>
      <tr>
         <td>US 09.02.01</td>
         <td>As a borrower, I want to view the geo location of where to receive a book I will be borrowing.</td>
      </tr>
</table>