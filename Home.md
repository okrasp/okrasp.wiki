# How to develop your own security module
## Take a simple springboot project as a java service that needs to be protected
Hook the logged-in API and print out the API parameters username and password
<img width="1242" height="480" alt="1" src="https://github.com/user-attachments/assets/eb4845bf-dfb1-4284-ba2f-bc00f4a959df" />

Project Code:
`package com.example.springdemoexample;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
@RestController
public class Controller {
 @RequestMapping("/login")
 public String login(@RequestParam("username") String username,
 @RequestParam("password") String password) {
 if ("admin".equals(username) && "123456".equals(password)) {
 return "success";
 }
 return "failed";
 }
}`

## Use the module development project template I provided
https://github.com/okrasp/okrasp/tree/main/my-rasp-modules
<img width="1680" height="570" alt="2" src="https://github.com/user-attachments/assets/020c870b-a36a-4b84-88d8-61196092fb80" />

## Create a module for login record parameters
<img width="1856" height="890" alt="3" src="https://github.com/user-attachments/assets/21a2ae9c-6b18-4c1c-8872-0d05bfffd209" />

## Compile the project in the my-rasp-modules directory
`mvn clean package`
<img width="1116" height="754" alt="4" src="https://github.com/user-attachments/assets/fb60fe59-4684-4514-96c7-2b00952088f3" />

## Run
Copy it to the modules directory under the ok-rasp installation directory
(feel free to see ok-rasp install guide here firstly -> https://blog.okrasp.com/guides/setup/) 
<img width="538" height="754" alt="5" src="https://github.com/user-attachments/assets/a63b11bc-947f-48ac-ac0f-ce21fa281a37" />

Start okrasp:
<img width="1670" height="578" alt="6" src="https://github.com/user-attachments/assets/103d0cad-7f74-4cc0-8dae-db2ad4ca7998" />

Start the Java service that needs to be protected (this is the Spring project above):
`java -jar spring-demo-example-0.0.1-SNAPSHOT.jar`
<img width="1634" height="636" alt="7" src="https://github.com/user-attachments/assets/114ad0bc-c5f4-4074-95a3-cd4a5fb65875" />



