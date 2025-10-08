# How to develop your own security module
## Take a simple springboot project as a java service that needs to be protected
Hook the logged-in API and print out the API parameters username and password
<img width="700" height="280" alt="1" src="https://github.com/user-attachments/assets/eb4845bf-dfb1-4284-ba2f-bc00f4a959df" />

Project Code:
```java
package com.example.springdemoexample;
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
} 
```


## Use the module development project template I provided
[module development project template](https://github.com/okrasp/okrasp/tree/main/my-rasp-modules)

<img width="600" height="270" alt="2" src="https://github.com/user-attachments/assets/020c870b-a36a-4b84-88d8-61196092fb80" />

## Create a module for login record parameters
<img width="700" height="290" alt="3" src="https://github.com/user-attachments/assets/21a2ae9c-6b18-4c1c-8872-0d05bfffd209" />

## Compile the project in the my-rasp-modules directory
```shell
mvn clean package
```

<img width="506" height="254" alt="4" src="https://github.com/user-attachments/assets/fb60fe59-4684-4514-96c7-2b00952088f3" />

## Deploy and run module
Copy it to the modules directory under the ok-rasp installation directory
(feel free to see ok-rasp [install guide](https://blog.okrasp.com/guides/setup/) firstly) 

<img width="138" height="254" alt="5" src="https://github.com/user-attachments/assets/a63b11bc-947f-48ac-ac0f-ce21fa281a37" />


> Start okrasp:

<img width="600" height="278" alt="6" src="https://github.com/user-attachments/assets/103d0cad-7f74-4cc0-8dae-db2ad4ca7998" />



> Start the Java service that needs to be protected (this is the Spring project above):
```shell
java -jar spring-demo-example-0.0.1-SNAPSHOT.jar
```

<img width="634" height="236" alt="7" src="https://github.com/user-attachments/assets/114ad0bc-c5f4-4074-95a3-cd4a5fb65875" />

> Then after 1~2 mins , ok-rasp will inject the java service and modify the bytecode:

<img width="800" height="216" alt="8" src="https://github.com/user-attachments/assets/9295b391-8a9b-468a-ae6d-513ddc936989" />

<img width="800" height="136" alt="9" src="https://github.com/user-attachments/assets/ecac1052-9ed2-4551-b848-14c5b150ec23" />

> The last step is to trigger the hook logic , will get the username and password.
```shell
curl --location --request GET 'http://localhost:8080/login?username=admin&password=123456'
```

<img width="800" height="254" alt="10" src="https://github.com/user-attachments/assets/9eefc10e-40f9-4655-b344-c4e41d9a0a1e" />


