<h1>Iteration 2 changes </h1>
In this iteration we made significant changes:
<ul>
<li>Changed the UI to offer an improved navigation.</li>
<li>We integrated the database to the application.</li>
<li>We added a portion of the upload functionality.</li>
</ul>

<p>In this iteration instead of hardcoding all of the values of each page we decided to create a form. For example, instead of hardcoding the UI of the sign-up page we decided to create a signUp form and the signup java class. The dashboard has also improved significantly since it provides all of the functionalities that a user would need right on the home page: upload, search, and bookmark courses.</p> 

<p>In this iteration we decided to add a search bar where the user could either search using the course code or the name of the course.</p>

<p>In this iteration we also decided to refactor the code to include various design patterns. For example, in the user class we used the builder design pattern to build each user. </p>

<p>In this iteration, it was expected that we would have the upload functionality working but the scope was bigger than expected. The expected workflow of the upload function would be: the user chooses a file from their directory --> they upload it --> click submit --> file gets stored in the database. We spent countless hours researching how to store the files in the database from user input, and when we tried to implement it, it was much more difficult than we anticipated. Initially the idea was trying to make a Files object that stored all of the relevant information needed for the database (check user_files table) through a builder pattern but, that did not seem to work. Then we tried creating a File object using the default File library provided by Java to store all of the relevant information needed for the database (check user_files table). </p>