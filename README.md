# Real-Time Chat Application

A real-time chat application built with Spring Boot, WebSocket, STOMP, SockJS, Thymeleaf, and Bootstrap. The application enables multiple users to exchange messages instantly through persistent WebSocket connections.

## Features

* Real-time messaging
* WebSocket-based communication
* STOMP messaging protocol
* SockJS fallback support
* Responsive user interface using Bootstrap
* Spring Boot backend
* Thymeleaf frontend integration

## Tech Stack

### Backend

* Java 21
* Spring Boot 4
* Spring Web MVC
* Spring WebSocket
* Lombok

### Frontend

* HTML5
* Bootstrap 5
* JavaScript
* SockJS
* STOMP.js

### Build Tool

* Maven

## Architecture

User Input → JavaScript → WebSocket (STOMP) → Spring Boot → Message Broker → Connected Clients

The application uses a publish-subscribe messaging model where connected clients subscribe to a topic and receive messages instantly when new messages are broadcast.

## Screenshot

*Add a screenshot after deployment.*

## Local Setup

Clone the repository:

```bash
git clone https://github.com/your-username/realtime-chat-app.git
cd realtime-chat-app
```

Run the application:

```bash
mvn spring-boot:run
```

Access the application:

```text
http://localhost:8080
```

## Key Learning Outcomes

* Building real-time applications with WebSockets
* Implementing publish-subscribe messaging using STOMP
* Integrating Spring Boot with frontend JavaScript clients
* Managing bidirectional client-server communication

## Future Enhancements

* User authentication and authorization
* Private messaging
* Chat rooms
* Message persistence with a database
* Online/offline user tracking
* Message timestamps

## Author

**Uwera Janviere**

Software Engineer | Java Developer | Python Developer | Aspiring AI Engineer
