The backend for this application is going to be utilizing Spring. More specifically Springboot to get us up and running and have a live server more quickly.

Following are the initial dependencies I am going to be loading. Towards the bottom of this page, I'll add a section where I am importing more dependencies. 

![image](https://user-images.githubusercontent.com/44714406/177013778-c03104a8-3ad6-47c2-a7eb-2693bcae7cbf.png)

Clicking on generate, the initializer gives me a zip file

![image](https://user-images.githubusercontent.com/44714406/177014545-663a78bd-4a2d-4602-8793-e751a41af011.png)

I then extracted the contents of this file to my workspace and then committed to the Repo.

![image](https://user-images.githubusercontent.com/44714406/177014562-6e442402-9721-4721-97c1-8c47d2000a42.png)

![image](https://user-images.githubusercontent.com/44714406/177014584-5846b18c-cb64-4ba9-956b-635ea4631e0d.png)

Dependencies and why I'm using them

Lombok: is a neat little library that allows us to reduce the amount of boilerplate that I have to write. It essentially dynamically creates getters and setters, toStrings, and equals.

Spring Web:  gives us access to the RESTful API, and embeds a Tomcat server into our jar.

H2 Database: gives us access to a fast, in-memory database. This will likely be replaced with a real database... or I might serve 2 applications. 

Spring Boot DevTolls: Gives us access to some cool features like fast reloading for development.

Spring Data JPA: gives us access to JPA. 

Springdoc-openapi-ui: swagger documentation provides us with a convenient way to to test our REST endpoints and provides the front-end consumer with documentation.

