# Packages and major source code files
The source (src) folder consists of 3 packages:-
1) **components**\
The components package consists of all the major UI code files of the project:\
a) **LoginPage.java** : the Login page which is the very first page that opens upon running the program\
b) **SignUp.java** : the page that users will be taken to upon clicking the **Sign Up** button)\
c) **ForgotPasswordPage.java** : the page that users will taken to upon clicking the **Forgot Password** button\
d) **addFile.java** : the upload page where users can upload notes and study materials for courses.\
\
The components package contains a sub-package "**Dashboard_components**" which contains the UI code files for the Dashboard page\
The major code files included in the Dashboard package are:\
a) **Dashboard.java** : the dashboard page, the page used to navigate through courses, upload notes, search courses\
b) **DashboardGUI.java**: the interface for the dashboard page
c) **ThirdYearCourses.java** : the third year courses/3000-level EECS courses page, which currently includes only one course **EECS 3311**\
d) **CourseResource.java** : the Courses Resource page which includes study materials on different topics for a given course.

2) **domainobjects**\
The components package consists of domain-specific objects code files of the project:\
These are the objects that communicate with other layers for example course is being stored in course list which in turn is being called by components that way domain objects helps in acting as interface between layers.
a) **Course.java**\
b) **CourseList.java**\
c) **DOB.java**\
d) **User.java**\
e) **UsersList.java**

**Main.java** : the class which contains the **main()** method used to execute the program.It acts as application layer to initialize the system. 