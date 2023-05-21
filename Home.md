This project is a server-side web application for a Book E-Commerce website, built using Java, Spring Boot, Gradle, and RESTful web services.

## Idea
The idea of the project is to create a comprehensive online platform for the trading of second-hand books. This platform will connect book buyers and sellers, providing them with a user-friendly and convenient marketplace to engage in book transactions.

The key features of the website will include:

User Registration and Profiles: Users will be able to create accounts and customize their profiles.

Book Listing and Search: Sellers can list their used books with details such as title, author, condition, and price. Buyers can search for books based on various criteria such as category.

Communication and Messaging: The platform will feature a messaging system that enables direct communication between buyers and sellers. This allows for negotiation, clarification of book details, and coordination of shipping or meet-up arrangements.

## Motivation

1.Convenience: A second-hand book trading website offers readers a convenient platform to buy and sell books online. This means they can search, browse, and purchase used books anytime, anywhere, without the need to visit physical bookstores or markets.

2.Cost savings: Buying used books is more affordable than purchasing brand new ones, especially for students, bookworms, or individuals on a tight budget. A second-hand book trading website can help readers find books at more reasonable prices, saving them money on their book purchases.

3.Sustainable development: By promoting the reuse of second-hand books, a second-hand book trading website can contribute to sustainable development. It encourages readers to pass on books they no longer need to others, reducing waste and resource consumption.

4.Expanded reading choices: A second-hand book trading website provides readers with a wider range of book options. Readers can find out-of-print books, rare books, or specific academic materials that may be difficult to locate in traditional bookstores or markets.

5.Community engagement: A second-hand book trading website can serve as a community platform where readers can connect, share their experiences, provide book reviews, and offer recommendations. This community engagement fosters interaction and collaboration among readers.

6.Stimulating cultural consumption: Building a second-hand book trading website can stimulate cultural consumption and encourage reading habits. It helps cultivate more readers and provides a sustainable market for the cultural industry.

## Architecture

This project follows a client-server architecture, where the server is responsible for handling user requests and providing appropriate responses. The server is built using Java and Spring Boot, which provides a robust framework for building web applications. Gradle is used to manage dependencies and build the project. RESTful web services are used to communicate between the client and server.It follows a three-tier architecture and consists of the following modules:

1.Controller Layer: Responsible for handling HTTP requests and responses. It routes user requests to the corresponding service layer for processing and returns the appropriate response. The controller layer interacts with DTOs to receive request payloads and send response payloads, ensuring proper data transfer between the frontend and backend.

2.Service Layer: Implements the business logic and handles specific business requirements such as user management, book management, cart management, and order management. The service layer interacts with DTOs to receive data from the controller layer, performs necessary operations or validations, and returns data back to the controller layer.

3.Data Access Layer: Handles interactions with the database. It provides operations for creating, reading, updating, and deleting data. The data access layer communicates with the service layer using entities or DTOs, retrieving or persisting data as required.

## Endpoints

<img width="621" alt="restful1" src="https://github.com/FS23-ASE/ASE-server/assets/116545176/43a30f03-c668-4395-a288-02220b9a1dd8">
<img width="622" alt="restful2" src="https://github.com/FS23-ASE/ASE-server/assets/116545176/91804101-b5e3-4641-84c1-87ec46504781">



## Docker
The setup relies on the Docker.Please make sure you have downloaded it.Also,you can download docker compose using homebrew
by running: brew install docker-compose

## How to run it
To quickly build and test the docker images, a docker-compose.yml file is in the root directory. 
In the root directory, start the deployment with:
```bash
docker compose up
```
To stop them, run:
```bash
docker compose down
```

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





