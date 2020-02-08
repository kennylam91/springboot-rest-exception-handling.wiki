Welcome to the springboot-rest-exception-handling wiki!
This is an project working with exception handling in springboot rest controller.
## 1. Use library zalando/problem-spring-web(branch: problem-spring-web)
### References
* https://github.com/zalando/problem
* https://github.com/zalando/problem-spring-web
* https://www.baeldung.com/problem-spring-web
### Dependencies
* problem-spring-web
* spring-boot-starter-web
* spring-boot-starter-security
### Expected Result
{<br/>
    "type": "validation-fail", <br/>
    "title": "Validation Error",<br/>
    "status": 400, <br/>
    "detail": "Password must have more than 3 characters"<br/>
}