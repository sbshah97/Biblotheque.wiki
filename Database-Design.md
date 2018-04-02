# Database Design for Library Management System

## Introduction

This particular Library Management System is intended to automate a lot of user activities. It also helps the librarian maintain a comprehensive list of items that are to be put up on the Library Website.

As of now we are currently using MySQL, the world's largest open-source Database Management System. We plan to use PostgreSQL, preferably at a later stage.

## Tables

* users
* book_details
* borrower_details
* category_details
* binding_details
* shelf_details

## 1. User Details
| Attribute             | Datatype   |
|-----------------------|------------|
| **id**                |INT         |
| email                 |VARCHAR(255)|
| encrypted_password    |VARCHAR(255)| 
| reset_password_token  |VARCHAR(255)|  
| reset_password_sent_at|DATETIME    | 
| remember_created_at   |DATETIME    | 
| sign_in_count         |INT         | 
| current_sign_in_at    |DATETIME    | 
| last_sign_in_at       |DATETIME    | 
| current_sign_in_ip    |VARCHAR(255)| 
| last_sign_in_ip       |VARCHAR(255)| 
| created_at            |DATETIME    | 
| updated_at            |DATETIME    | 


## 2. Book Details

| Attribute            | Datatype |
|----------------------|----------|
| **book_id**          |INT       |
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
| **borrower_id**      |INT       |
| book_id              |INT       | 
| borrowed_from        |DATETIME  | 
| borrowed_to          |DATETIME  | 
| actual_return_date   |DATETIME  | 
| issued_by            |INT       | -> User ID of Issuer (Library Staff) 

## 4. Category Details 
| Attribute            | Datatype   |
|----------------------|------------|
| **id**		       |INT         |
| name        		   |VARCHAR(255)| 

## 5. Binding Details

| Attribute            | Datatype   |
|----------------------|------------|
| **id**       		   |INT         |
| name         		   |VARCHAR(255)| 

## 6. Shelf Details

| Attribute            | Datatype |
|----------------------|----------|
| **id**         	   |INT       |
| address              |TEXT      | 