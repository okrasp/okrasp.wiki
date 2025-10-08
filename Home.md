# How to develop your own security module
## Take a simple springboot project as an example
Hook the logged-in API and print out the API parameters username and password
<img width="1242" height="480" alt="1" src="https://github.com/user-attachments/assets/eb4845bf-dfb1-4284-ba2f-bc00f4a959df" />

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
}```

## Use the[[text](url)](https://github.com/okrasp/okrasp/tree/main/my-rasp-modules)template I provided

