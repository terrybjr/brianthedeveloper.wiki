In Spring Restful services work very similarly to Java EE Restful services. 

In our application we create a resource package, inside of that package we will create "Resources"

![image](https://user-images.githubusercontent.com/44714406/177015244-3771a384-c224-468f-b91d-28ce5ff9f101.png)

A resource in Spring is annotated with @RestContoller 

![image](https://user-images.githubusercontent.com/44714406/177015321-cc2328a4-056e-466d-b91c-7fdd01d5b2fa.png)


Spring 4.0 introduced the @RestController annotation in order to simplify the creation of RESTful web services. It's a convenient annotation that combines @Controller and @ResponseBody, which eliminates the need to annotate every request handling method of the controller class with the @ResponseBody annotation.





