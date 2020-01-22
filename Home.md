# Welcome to the UserGarten!  

UserGarten is a demo project for demonstration creating Web-service using Microsoft .NET Core.

# Specification  

Use [randomuser.me](https://randomuser.me/) as an example, write a REST API so that it can be consumed to serve the same purpose as [randomuser.me](https://randomuser.me/). For the simplicity of this challenge the scopes are limited as follow:  
* Get a list of users
   * API consumer can specify a limit, e.g. only return top 20 users
   * API consumer can search by users’ first name OR last name
* Get a single user  
* Update a user details  
* Delete a user  

Each user should at least have the following information:  

* Email
* Name include title, first and last name
* Date of birth
* Phone number
* Profile images (thumbnail for the list of users and large for getting a single user)

# Technical Details  


The following are a few technical suggestions:  
* Use JSON as the request and response data format
* Use some kind of data storage for the users’ store, such as MySql, LocalDb, Document-based storage (NoSql) or even simple JSON files.