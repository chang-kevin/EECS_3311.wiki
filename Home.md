# StudyLink Project description

The **StudyLink system** will be used to empower students to take control of their education by providing them with a comprehensive and user-friendly platform for discovering and accessing high-quality study materials.

The system will enhance the way students find and organise their course materials by streamlining the process and eliminating the need to search through multiple sources, allowing them to focus on studying. With a vast library of materials, including lecture notes, study guides, practice problems, video playlists, the platform will cater to the diverse needs of students in the computer science discipline.

The platform will aim to be intuitive to use and easy to navigate to allow students to find relevant external course materials. It will also allow EECS students with the ability to upload their own unique documents and share them with their classmates. They will also be able to report course materials if there are any duplicates or stale materials.

In the pre-release version of the system, users will be able to sign up, login and logout to securely access and leave the platform. The username will need to be an email address so that if the user forgets his/her password, a reset link can be sent to their email. A course rating system will also be included, allowing EECS students to rate and review the materials they have used, helping other students make more informed decisions when selecting materials for their own studies.

By providing students with the right tools and resources, we aim to enhance student learning and aid in their academic success. With StudyLink, we aim to provide the playing field for all students and give them the support they need to excel in their courses and reach their full potential. The goal of this platform is to be the one-stop shop resource for EECS students’ study materials needs, and we will continue to innovate and improve the platform by extending it to other majors in the future, as well as taking user feedback for potential features.

<h1>Design of the UI</h1>
Our group had its first meeting on <b>Thursday February 3, 2023</b> where we discussed:
<ul>
<li>the general framework of the application</li>
<li>the functionalities that we would be able to add in the current time frame</li>
<li>who will add what functionality</li>
</ul>

<p>Our initial idea of developing the default landing page when the user opened the application was to include a page with the option to press a button to either sign up or log in. When the user clicks on either button it will go to another page where the user can either sign up or login depending on the button that they clicked. Below is a picture of our initial idea. </p>
<p>Initial landing page idea</p>
<img src="https://user-images.githubusercontent.com/77212956/217989024-8533b201-bad2-4331-81d5-8067e2647e3b.png" height="500"><img/>
<br>
<br>
<p>In the initial meeting we also discussed the framework of the dashboard page that would appear after the user would log in. The framework of the dashboard remained the same throughout the development process. We also decided that the profile and course list button would be a drop down menu when the user hovers over it with their mouse. We decided that the profile drop down menu would consist of user settings and logout.</p>
<img width="389" alt="Screenshot 2023-02-09 at 10 28 28 PM" src="https://user-images.githubusercontent.com/77212956/217993364-93495398-d216-4581-ba5c-f5f301bff974.png">

<p>As we were writing the code we realized that by creating a landing page like the one shown in the image above, the user would have to click multiple times which might reduce the overall user experience of the application. After looking at various different login forms we decided to use Google as a reference. We saw that when a user wants to login into their Google account they would get a signup form looking like this.</p>
<img width="423" alt="Screenshot 2023-02-09 at 10 10 20 PM" src="https://user-images.githubusercontent.com/77212956/217990990-49c8ea29-eb8e-4b39-b6d9-fa748888a103.png">
<br>
<br>
<p>We believed that this type of layout would provide a much better experience for the user so we decided to implement it. Our next sketch of the landing page looked like this</p>
<img width="383" alt="Screenshot 2023-02-09 at 10 24 42 PM" src="https://user-images.githubusercontent.com/77212956/217992863-767c4528-a5ee-44f0-8cc2-e1a84491252c.png">
<br>
<br>

<p>We wanted a page where all features are available to the user. We decided to create a home page containing a taskbar containing the upload function where the user can add to share their study materials, a course list feature where they can find the EECS courses categorized by year level, a search function to easily navigate to their course of interest and a profile menu for account, settings, and logging out purposes.</p> 
<img width="340" alt="dashboard" src="https://user-images.githubusercontent.com/77253494/218010562-c24ec61b-16b5-40e6-9e6e-abe9edc0708d.jpg">
<br>
<br>

<p>A pop-up window will appear after click the upload button. The user can upload their file under a specific course and indicate the course instructor for that course.</p>
<img width="340" alt="upload window" src="https://user-images.githubusercontent.com/77253494/218010939-2a0959cf-f76f-447d-a33a-5f6a59e3d9b2.jpg">
<br>
<br>

<p>For the course list, we wanted the empty space to display the course year level and the courses under it upon clicking on the course list drop down menu. We also decided to have individual buttons for each courses which redirects the user to the designated page for that specific course.</p>
<img width="340" alt="coursepage" src="https://user-images.githubusercontent.com/77253494/218016147-5eabd133-83db-4e45-962c-2e79d4ef39c1.jpg">
<br>
<br>

<p>For ease of navigating the materials, the user will find the uploaded materials organized by topics.</p>
<img width="340" alt="eecs 3311" src="https://user-images.githubusercontent.com/77253494/218016182-0c396872-cc4a-4174-8576-8802418433fc.jpg">
<br>
<br>

