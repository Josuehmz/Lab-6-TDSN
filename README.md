# Web Framework for REST Services and Static Files
## By: Josué Hernandez
A lightweight Java web framework that extends a simple HTTP server with **GET REST routes** (using lambda handlers), **query parameter extraction**, and **static file serving** from a configurable folder.

## Features

- **GET routes**: Register REST endpoints with `get(path, (req, res) -> body)`.
- **Query parameters**: Access query values in handlers via `req.getValues("name")`.
- **Static files**: Serve HTML, CSS, JS, images from a folder with `staticfiles("webroot")`.

## Project Structure

```
Lab-6-TDSN/
├── pom.xml
├── README.md
├── img/                    
└── src/
    ├── main/
    │   ├── java/com/lab6/
    │   │   ├── Application.java     
    │   │   ├── WebFramework.java   
    │   │   └── http/
    │   │       ├── Request.java    
    │   │       ├── Response.java     
    │   │       └── RouteHandler.java 
    │   └── resources/
    │       └── webroot/             
    │           ├── index.html
    │           └── style.css
    └── test/
        └── java/com/lab6/
            └── RequestTest.java     
```

## Requirements

- Java 11+
- Maven 3.x

## Build and Run

```bash

mvn clean compile

mvn exec:java
```

### Manual tests (screenshots)

1. **Static file – index.html**  
   URL: `http://localhost:8080/index.html`  
   The page loads with the demo title and links to the REST endpoints.

   ![Static file - index.html](img/index.png)

2. **REST GET with query – hello (name=Pedro)**  
   URL: `http://localhost:8080/App/hello?name=Pedro`  
   Response: `Hello Pedro`.

   ![Hello Pedro](img/hellopedro.png)

3. **REST GET with query – hello (name=Josue)**  
   URL: `http://localhost:8080/App/hello?name=Josue`  
   Response: `Hello Josue`.

   ![Hello Josue](img/hellojosue.png)

4. **REST GET – /App/pi**  
   URL: `http://localhost:8080/App/pi`  
   Response: value of π (e.g. `3.141592653589793`).

   ![Pi endpoint](img/pi.png)

Additional manual check: `http://localhost:8080/unknown` returns 404 Not Found.
   ![404](img/image.png)
