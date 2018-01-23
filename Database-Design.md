# Database Design for Library Management System

The Database Library System is intended to Automate the library activities such as creating a new borrower, giving books to the borrowers, maintaining the details of all the item that were available in the books . This also helps the librarians by providing information such as total copies available each book, list of books that belong to a particular category (Short, Long Loan, Reference items, etc).

# List of Tables
* book_details
* borrower_details
* category_details
* binding_details
* student_details
* staff_details
* shelf_details

## 1. User Details


## 2. Book Details

| Attribute            | Datatype |
|----------------------|----------|
| book_id              |INT       | -> (Primary Key)
| book_title           |VARCHAR   |
| publication_year     |INT       | 
| language             |VARCHAR   | 
| category_type        |INT       | 
| binding_id           |INT       | 
| no_of_copies_stored  |INT       | 
| no_of_copies_present |INT       | 

## 3. Borrower Details

| Attribute            | Datatype |
|----------------------|----------|
| borrower_id          |INT       | -> (Primary Key)
| book_id              |INT       | 
| borrowed_from        |INT       | 
| borrowed_to          |INT       | 
| actual_return_date   |INT       | 
| issued_by            |INT       | 