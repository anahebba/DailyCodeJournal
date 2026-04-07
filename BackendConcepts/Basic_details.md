Spring Initializr:
Spring Initializr is an open-source web-based project generator for the Spring Framework ecosystem. It provides developers a quick way to bootstrap new Spring Boot projects with a preconfigured build, dependencies, and project structure. Widely used in Java development, it accelerates setup and promotes best practices for Spring applications.

Created a spring project using spring initiliser and then open tht project in Intellij.


Routing:Deciding which code runs for a url
@RequestMapping("/api/users") --Routing

Controller:class tht handles the incoming requests
its entry point
@RestController
public class UserController -thisi s controller

Endpoint:Specific URL+HTTP method
GET /api/users
ex @GetMapping this means Get request at /api/users

Service:class that contains business logic
getAllUsers()


COde example:
package com.example.demo.controller;//tells where file belongs

import org.springframework.web.bind.annotation.*;//gives access to annotations like @RestController,@GetMapping

@RestController //tells spirng this class handles HTTP requests
@RequestMapping("/api/users") //Routing base url /api/users

public class UserController{ //this is controller

    @GetMapping //endpoint means GET /api/users
    public String getUsers(){ //method which runs when request comes
        return "List of users"; //repsoce back to browser
    }
}



when we hit url:http://localhost:8080/api/users

step1:Browser send request->Get /api/users
step2:spring checks which controller handles this  and finds @RequestMapping("/api/users")
step3:Spring sees @GetMapping and calls getUsecrs()
step 4:method runs 
step5:Spring sends responce back
final result in browser:List of usersbrowser 

When I open /api/users:
The browser sends a GET request to the server
Spring Boot receives the request
Spring looks for a controller that matches /api/users
It finds @RequestMapping("/api/users") in UserController
Then it checks for the HTTP method → @GetMapping
It calls the method getUsers()
The method runs and returns "List of users"
Spring sends that response back to the browser