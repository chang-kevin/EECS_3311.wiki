This iteration came with many changes
* Implemented Upload feature
* Significantly improved the UI
* Integration testing

***
### Upload
<p> In this iteration we implemented the upload functionality. When the user wants to upload a link to the database; they will have to first pick the course that they want to upload the link to, the topic that the resource is related to, then write a brief title on what the resource is about. A user can click on a course from the course drop-down menu. The courses that are in the drop-down menu are the ones that are in the database. Once a user clicks on the course that they want to upload a resource to, a list of dynamically generated topics under that course is displayed in the drop-down list right next to the topic label. <p>

<p> The upload feature looks like this: </p>
<img width="510" alt="Screenshot 2023-04-08 at 12 38 11 AM" src="https://user-images.githubusercontent.com/77212956/230703389-0b7b47e4-4b0a-4a86-b321-a144a71e1f6f.png">
<br>

***
### UI
<p> The UI was significantly improved from the second iteration to the third iteration. In the second iteration we decided to use a java form to design the dashboard. We implemented a layout manager in this iteration to provide a better UI for the user. </p>

<p>The new UI looks like this:</p>
<img width="949" alt="Screenshot 2023-04-08 at 12 35 55 AM" src="https://user-images.githubusercontent.com/77212956/230703316-74df7530-dbf7-4a8d-8e8e-97aa40b32019.png">

***
### Integration Testing
<p>In this iteration we did integration testing on several classes including: login, AccountManagement, ForgotPassword, and Signup page. 

In the login test class we did integration testing with the database and login class. We tested the login test class against invalid login attempts, empty fields, and with a valid login.

In the AccountManagement test class we did integration testing with the database, account management class, and the user class. In the AccountManagement class, the user has the option to change their username. So we did an integration test to make sure that changing the username would work. 

In the forgot password test class we did integration test with the database, forgot password class, and the user class. We had setup security questions so that in case the user does forget their password they can retrieve it with the security questions. We tested this class with invalid username and with the changed password. 

In the sign up page class we did integration testing with the database, sign up and the user class. We testing the sign up class against empty fields, against duplicate entries in the database, and with a successful sign up attempt.