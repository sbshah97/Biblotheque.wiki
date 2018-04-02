# Test Cases Documentation

# ADMIN LOGIN

## Test Focus:
Admin Login

## Test Description:
Checking for Admin Login Functionality

## Pre and Post Conditions:

### Pre Condition
Start the Rails server by running rails s in the command line.

### Test Steps:
* Open a browser and go to http://localhost:3000/ 
* Enter username as sbs.191197@gmail.com and password as salman@123

## Test Table:

| Test Data | Expected Result | Actual Result |Test Result |
| Enter correct username and correct password | Admin Logged In | Admin Logged In |Test Passed |
| Enter correct username and incorrect password | Admin Not Logged In | Admin Not Logged In | Test Passed | 
| Enter incorrect username and correct password | Admin Not Logged In | Admin Not Logged In | Test Passed | 
| Enter incorrect username and incorrect password | Admin Not Logged In | Admin Not Logged In | Test Passed |

# USER LOGIN

## Test Focus:
User Login

## Test Description:
Checking for User Login Functionality

## Pre and Post Conditions:

### Pre Condition
Start the Rails server by running `rails s` in the command line.

### Test Steps:
* Open a browser and go to http://localhost:3000/ 
* Enter username as student@gmail.com and password as student@123

## Test Table:
 
| Test Data | Expected Result | Actual Result  | Test Result | 
| Enter correct username and correct password | User Logged In | User Logged In | Test Passed | 
| Enter correct username and incorrect password | User Not Logged In | User Not Logged In | Test Passed | 
| Enter incorrect username and correct password | User Not Logged In | User Not Logged In | Test Passed | 
| Enter incorrect username and incorrect password | User Not Logged In | User Not Logged In | Test Passed |

# ADD BOOK
## Test Focus:
Add Book

## Test Description:
To check for Add Book Functionality

## Pre and Post Conditions:
### Pre Condition: ​ 
Should be logged in as an Admin

### Post Condition: ​
New book should be added to database.

## Test Steps:
* Open a browser and go to http://localhost:3000/ 
* Enter username as sbs.191197@gmail.com and password as salman@123
* Click on Add Book button which will redirect to Add Book page.
* Enter the information in the textboxes as indicated by the labels.

## Test Table:

| Test Data | Expected Result | Actual Result  | Test Result | 
| NA | Add Book to database | Add book to database | Test Passed | 


# ISSUE BOOK

## Test Focus:
Issue Book

## Test Description:
To check for Issue Book Functionality

## Pre and Post Conditions:
### Pre Condition: ​ 
Should be logged in as Librarian

### Post: ​ 
1. Number of Books Issued updated in Member database
2. Book Status gets updated ( quantity and issued updated)

## Test Steps:
* Open a browser and go to http://localhost:3000/ 
* Enter username as sbs.191197@gmail.com and password as salman@123
* Browse to the correct book

## Test Table:
 
| Test Data | Expected Result | Actual Result  | Test Result | 
| Click the correct book that is not issued | Book Issued | Book Issued | Test Passed | 
| Click the correct book that is  issued | Book not Issued/Error Message | Book not Issued/Error Message | Test Passed |


# RETURN BOOK

## Test Focus:
Return Book

## Test Description:
Checking for Return Book Functionality. This basically allows a user to return a book back to the library.

## Pre and Post Conditions:
### Pre Condition
* Start the Rails server by running rails s in the command line.
* Make sure you are logged in as an Admin.

## Test Steps:
* Open a browser and go to http://localhost:3000/ 
* Enter username as sbs.191197@gmail.com and password as salman@123
* Click on Return Book.
* Enter book number and user number.

## Test Table:

| Test Data | Expected Result | Actual Result  | Test Result | 
| Click the correct book that is to be returned | Book Returned | Book Returned | Test Passed | 
| Click the incorrect book that is not to be returned | Book not Returned / Error Message | Book not Returned  / Error Message | Test Passed |

# USER SIGN UP

## Test Focus:
Sign-Up

## Test Description:
To check for Sign-Up Functionality

## Pre and Post Conditions:

### Pre: ​ 
None

### Post: 
​1. Student information is updated in the database.

## Test Steps:
* Open a browser and go to http://localhost:3000/ 
* Enter username as sbs.191197@gmail.com and password as salman@123
* Click Sign-Up option on the Navbar
* Enter valid student details
* Click Sign-up button

## Test Table:
 
| Test Data | Expected Result | Actual Result  | Test Result | 
| Valid data is entered | New user is created | New user is created | Test Passed | 
| Invalid/Partial data is entered | New user is not created/Error message | New user is not created/Error message | Test Passed |

# SEARCH BOOK (STUDENT)

## Test Focus:
Search Book

## Test Description:
To check for Search Functionality

## Pre and Post Conditions:

### Pre: ​ 
Should be logged in as a Student

### Post: 
NA

## Test Steps:
* Open a browser and go to http://localhost:3000/ 
* Enter username as sbs.191197@gmail.com and password as salman@123
* Click Search option on the Navbar
* Enter the book name in search tab
* Click search button

## Test Table:

| Test Data | Expected Result | Actual Result  | Test Result | 
| No name is entered | Shows all the books | Shows all the books | Test Passed | 
| Name is entered | Shows all the books with the entered name as a substring | Shows all the books with the entered name as a substring | Test Passed | 
| Invalid/Partial data is entered | Shows no books/Error message | Shows no books | Test Passed

# VIEW BOOKS (ADMIN)

## Test Focus:
View Books (Admin)

## Test Description:
To check for View Books Functionality

## Pre and Post Conditions:

### Pre: ​ 
User should logged in as an Admin

### Post: ​ 
NA

## Test Steps:
* Open a browser and go to http://localhost:3000/ 
* Click on View Books Button 
* Page will be redirected to Books Page

## Test Table:

| Test Data | Expected Result | Actual Result  | Test Result | 
| NA | Display Book Table | Display Book Table | Test Passed |