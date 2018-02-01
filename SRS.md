# Software Requirements Specification for Library Management System

~~~~~
Version 1.0 approved,
Prepared by Salman Shah,
IT Department, NITK Surathkal,
31/12/2017.

Submitted in partial fulfillment of the requirements of IT350
~~~~~

## Table of Contents
Table of Contents    ii
Revision History    ii
1.    Introduction………………………………………………………………………………………….2-3
1.1  Purpose………………………………………………...……………………………………………………. 2
1.2    Document Conventions ………………………………......……………………………………………… 2
1.3    Intended Audience and Reading Suggestions..………………………………………………….. 2
1.4    Product Scope..……………………………………………………………………………………………….. 3
1.5    References …………………………………………………....……………………………………………. 3
2.    Overall Description ……………………………………………………………………………….. 4-6
2.1    Product Perspective ..…………………………………………………………………………………... 4
2.2    Product Functions ..……………………………………………………………………………………… 4
2.3    User Classes and Characteristics ……………………………………………………………………. 4
2.4    Operating Environment ………………………………………………………………………………... 5
2.5    Design and Implementation Constraints …………………………………………………………. 5
2.6    User Documentation     ……………………………………………………………………………………. 5
2.7    Assumptions and Dependencies ……………………………………………………………………. 6
3.    External Interface Requirements ...………………………………………………………………….. 7-8
3.1    User Interfaces...………………………………………………………………………………………………... 7
3.2    Hardware Interfaces    ...……………………………………………………………………………………….. 7
3.3    Software Interfaces …………………….....………………………………………………………………….. 7
3.4    Communications Interfaces ...…………………………………………………………………………….. 8
4.    Other Nonfunctional Requirements …………………………………………………….. 9-11
4.1    Performance Requirements    ...……………………………………………………………………………. 9
4.2    Safety Requirements    ...………………………………………………………………………………………. 9
4.3    Software Quality Attributes    ...………………………………………………………………………….10-11

| Name             | Date         | Reason For Changes | Version |
|------------------|--------------|--------------------|---------|
| Version 1.0      | Jan 11, 2017 |Initial Document    | 1.0     |

## Introduction

### Purpose 
The purpose of this document is to provide a detailed documentation with respect to a Library Management System. This document will explain the purpose and features of the system, the interfaces of the system, what all the system can do and how the entire system will react to give an output for varying input. This document is intended for both owners as well as the developer of the software and will be proposed to CCC for approval. 

### Document Conventions

| Term                                  | Definition                                                |
|---------------------------------------|-------------------------------------------------------    |
| Database                              | Collection of all information monitored by the system     |
| Field                                 | A cell within a form                                      |
| User                                  | A student or faculty member belonging to NITK Surathkal   |
| Software Requirements Specification   | A document that completely describes all of the functions of a proposed system and the constraints under which it must operate. For example, this document. |
| Stakeholder                           | Any person with interest in this project who is not a developer
| IRIS                                  | Integrated Resource and Information Sharing - NITK Surathkal
| CSD                                   | Centre of System Design under which IRIS is currently incubated|

### Intended Audience and Reading Suggestions
The next chapter, the Overall Description section, of this document gives a brief overview of the functionality of the product. It describes the informal requirements and is used to establish a context for the technical requirements specification for the next chapter. 
The third chapter Requirements Specification section, of the document is written primarily for the developers and describes the technical terms in detail, wrt to the functionality of the product.
Both sections of the document describe the same software product in its entirety, but are intended for different audiences and thus use different languages.

### Product Scope
This software system will be a Library Management System for NITK Surathkal. This system has been designed to reduce the efforts taken by users and provide tools so as to automate the workflow in the process of borrowing a book, which would in any other case have been done manually and inefficiently. At the same time, the system remains easy to use and easier to understand.
More specifically, this system is designed to allow the library admin to manage and communicate with users when they prefer to borrow a book. This particular software will facilitate communication between the admin and the users via E-Mail. Pre-formatted replies which are customisable are available at each stage of the articles’ progress. The system also contains a relational database of Users, Roles and Books.

### References
IEEE. IEEE Std 830-1998 IEEE Recommended Practice for Software Requirements Specifications. IEEE Computer Society, 1998.

## Overall Description

### Product Perspective
The Online Library System is a package to be used by Libraries to improve the efficiency of Librarians, Library employees and Users. The Online Library System to be developed benefits greatly the members and the Librarian of institute. The system provides books catalog and information to members and helps them decide on the books to borrow from the library. The Librarian can keep the books catalog updated all the time so that the members (students and the professors) get the updated information all the time.

### Product Features
The Online Library System provides online real time information about the books available in the Library and the user information. The Product functions are more or less the same as described in the product perspective. The functions of the system include the system providing different type of services based on the type of users [Member/Librarian].
The member should be provided with the updated information about the books catalog.
Provisions for the members to borrow the books they want, if all the other required rules hold good.
The member is given a provision to check his account information and change the account information any time in the given valid period.
The members are provided with the books available roster and allowed to choose the books, which they want to use in the coming up days.
The librarian can get the information about the members who have borrowed or returned the books.
The librarian is provided with interfaces to add/delete the books available inthe book catalog.
The members when complete the book borrowing or returning process, thedue to be paid by the member must be calculated and the information about the member and the due amount is sent to the university billing system.

### User Classes and Characteristics
The users of the system are members, librarian of the institute and the administrators who maintain the system. The members and the librarian are assumed to have basic knowledge of the computers and Internet browsing. The administrators of the system to have more knowledge of the internals of the system and is able to rectify the small problems that may arise due to disk crashes, power failures and other catastrophes to maintain the system. The proper user interface, users manual, online help and the guide to install and maintain the system must be sufficient to educate the users on how to use the system without any problems.

### Operating Environment

#### Software Requirement
* Operating System -: 
Window XP, Mac, Linux

* Database -: 
MySQL

* Language -:
Rails 5 

* Web Server -: 
Nginx 

#### Hardware Requirement
512 MB RAM, Pentium P3/P4, 20/40 GB Hard disk

### Design and Implementation Constraints
The information of all the users must be stored in a database that is accessible by the Online Library System. The university information security system must be compatible with the Internet applications. The Online Library System is connected to the institute computer and is running all 24 hours a day. The users access the Online Library System from any computer that has Internet browsing capabilities and an Internet connection. The billing system is connected to the Online Library System and the database used by the billing system must be compatible with the interface of the Online Library System. The users must have their correct usernames and passwords to enter into the Online Library System

### User Documentation
Online help is provided for each of the feature available with the Online Library System. All the applications provide an on-line help system to assist the user. The nature of these systems is unique to application development as they combine aspects of  programming (hyperlinks, etc) with aspects of technical writing (organization, presentation).Online help is provided for each and every feature provided by the system. The User Manual describes the use of the system to Librarian and Employees. It describes the use of  the system on mobile systems. The user manual should be available as a hard copy and also as online help. An installation document will be provided that includes the installation instructions and configuration guidelines, which is important to a full solution offering.Also, a Readme file is typically included as a standard component. The Read Me includes a “What’s New With This Release” section, and a discussion of compatibility issues with earlier releases. Most users also appreciate documentation defining any known bugs and workarounds in the Readme file. Since the installation of Online Library System is a complex process, our experts will do it. So an installation Guide will not be provided to the user.

### Assumptions and Dependencies
The users have sufficient knowledge of computers. The institute computer should have Internet connection and Internet server capabilities. The users know the English language, as the user interface will be provided in English. The product can access institute student database.

## External Interface Requirements

### User Interfaces
User Interfaces in Rails are generated via a Scaffold Mechanism. A first-time user of the mobile application should see the log-in page when he/she opens the application. If the user has not registered, he/she should be able to do that on the Login page. 

If the user is not a first-time user, he/she should be able to see the search page directly when the application is opened.. Here the user chooses the type of search he/she wants to conduct.

Every user should have a profile page where they can edit their email address, phone number and password.

The Library Admins interact with a web portal which contains the normal search option along with further options to obtain user information for fine collection or issuing books.

### Hardware Interfaces
There is only one hardware interface that is being used which is a Barcode scanner which identifies a unique Barcode for each book. The Department Admin directly interacts with this in his interface and thus the details of the book are hereby loaded into the web portal.

### Software Interfaces
Software Interfaces consist of a Web Portal which users can use to either obtain information regarding different books. The communication between the database and the web portal consists of operation concerning both reading and modifying the data, while the communication between the database and the mobile application consists of only reading operations.

### Communications Interfaces
The only link to an external system is the link to the IRIS Database to verify the authenticity of a student or a faculty. This is done via the OAuth mechanism provided by IRIS. The database field of interest to the library management system are name, user ID, email address, student, faculty. 
The communication between the different parts of the system is important since they depend on each other. However, in what way the communication is achieved is not important for the system and is therefore handled by the underlying operating systems for the web portal.

## Other Nonfunctional Requirements

### Performance Requirements
This software is not breakdown suddenly in any disaster like power failure.
The development of the software will be based on the object oriented model.
The timeline of this software must be in our mind.
The performance of the functions and every module must be well.
At every step the output of the one phase is the input of the other phase and it will be reliable and accurate.
The risk factor must be taken at initial step for better performance of the software.
For individual function the performance will be well.
For login to the software password and username will be matched to the password and name saved in the database and thus only authenticated users are allowed to the login.
There will be various ways of retrieving data and it takes less time.
There will be ambiguity in the data and the record.
This software will be well supported to the other embedded software such as digital diary, notepad etc.
The overall performance of the software will reliable and enable the users to work efficiently.

### Safety Requirements
There will be proper security regarding to the accessing of data.
The external security can be provided by given the login authentication.
The data that are stored in the database must be private.
There is also required a user authentication.
There is also the facility that the admin can lock his private data that will not be accessed by anyone.
The whole software is secure from the outside accessing.

### Software Quality Attributes
Our software has many quality attribute that are given below-

* Adaptability
This software is adaptable by any organization.

* Availability-
The availability of the software is easy and for everyone.

* Correctness-
The results of the function are pure and accurate.

* Flexibility-
The operation may be flexible and reports can be presented in many ways.

* Maintainability-
After the deployment of the project if any error occurs then it can be easily maintain by the software developer.

* Portability-
The software can be deployed at any machine.

* Reliability-
The performance of the software is better which will increase the reliability of the software.

* Reusability-
The data and record that are saved in the database can be reused if needed

* Robustness-
If there is any error in any window or module then it does not affect the remaining part of the software.

* Testability-
The software will be tested at every.Alpha Testing Beta Testing Acceptance Testing

* Usability-
To performs any operations and to understand the functioning of software is very easy.

* Productivity-
This software will produce every desired result with accurately.

* Timelines-
The time limit is very important. It will save much time and provide fast accessing.

* Cost effective-
This software is less in cost and bearable by any organization.
