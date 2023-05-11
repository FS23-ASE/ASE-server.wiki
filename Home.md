This project is a server-side web application for a Book E-Commerce website, built using Java, Spring Boot, Gradle, and RESTful web services.

## Motivation

The motivation behind this project is to create a Book E-Commerce website that allows users to create their profiles and sellers to add book images and information for sale.

## Architecture

This project follows a client-server architecture, where the server is responsible for handling user requests and providing appropriate responses. The server is built using Java and Spring Boot, which provides a robust framework for building web applications. Gradle is used to manage dependencies and build the project. RESTful web services are used to communicate between the client and server.It follows a three-tier architecture and consists of the following modules:

1.Controller Layer: Responsible for handling HTTP requests and responses. It routes user requests to the corresponding service layer for processing and returns the appropriate response. The controller layer interacts with DTOs to receive request payloads and send response payloads, ensuring proper data transfer between the frontend and backend.

2.Service Layer: Implements the business logic and handles specific business requirements such as user management, book management, cart management, and order management. The service layer interacts with DTOs to receive data from the controller layer, performs necessary operations or validations, and returns data back to the controller layer.

3.Data Access Layer: Handles interactions with the database. It provides operations for creating, reading, updating, and deleting data. The data access layer communicates with the service layer using entities or DTOs, retrieving or persisting data as required.

## Endpoints

<img width="621" alt="restful1" src="https://github.com/FS23-ASE/ASE-server/assets/116545176/43a30f03-c668-4395-a288-02220b9a1dd8">
<img width="622" alt="restful2" src="https://github.com/FS23-ASE/ASE-server/assets/116545176/91804101-b5e3-4641-84c1-87ec46504781">



## Technologies Used

This project is built using the following technologies:

- Java
- Spring Boot: a framework that provides a streamlined way to build and deploy web applications
- Gradle: a build automation tool that simplifies the process of building, testing, and deploying applications
- RESTful web services: a standard for building web services that communicate over HTTP

## Database management

ORM Framework: An ORM (Object-Relational Mapping) framework,Spring Data JPA, is used to simplify database operations and handle the mapping and persistence of objects to the database.

Relational Database: User, book, cart, order and contact form data are stored in a relational database.

1.User:
id[long], username[string], email[string], password[string], address[string]

2.Book:
id[long], name[string], author[string], description[string], publisher[string], status[bool], image[BLOB], seller_id[long], buyer_id[long]

3.Cart:
id[long],books[List<Book>],quantity[int],prices[double],userId[long]

4.Order:
id[long], buyerId[long],sellerId[long], books[List{Book}], amount[double], date[Date], status[String (CANCELLED, SHIPPED, RECEIVED, PAID)]

5.Contact Form:
id[long], sender[long], accepter[long], orderId[long], msg[String]


## Logging and Error Handling
Logging: A logging framework, Logback, is used to record critical operations and error logs for troubleshooting and system performance monitoring.

Error Handling: A unified error handling mechanism is implemented to capture, log, and return appropriate error responses for exceptional cases, providing user-friendly interface feedback.

## Common Question

Question: How can I list a book for sale on the platform?

Answer:
Users need to register and log in to the platform first.
On the user profile page, they can click on the "Upload Book" button.
Users need to provide relevant information about the book, such as the title, author, price, etc.
Users can also choose to upload a photo of the book and provide a description.
Once the user submits the listing, the system will save the book's information and display it on the platform.





