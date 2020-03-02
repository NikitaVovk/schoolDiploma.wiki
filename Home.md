# Online high school management system
***
### Key words: high school management system, Java, Spring, MVC, relational database, Hibernate, MySQL, TomCat, JSP, HTML, CSS, Intellij Idea.
***
## Description:
The purpose of this engineering work was to develop a website for managing high school. The website has been implemented with the use of many libraries and tools that support the process of creating an application based on the model-view-controller (MVC) architecture. Programming took place in the Intellij Idea programming environment, using the object-oriented Java language. One of the most important libraries used in this project is the Spring library. To store and save data, a MySQL relational database has been created that contains information about all system users and the relationships that occur between them. The database was created using the Hibernate library, which allows it to be modified by Java code. All assumed tasks have been done and tested on the local server.
***
## Documentation of the capabilities of the implemented website
This chapter will be divided into three parts, which will present the functionality of the administrator, teacher and student.
* ### View of the website from the administrator's side
The figure shows the login page to which every user has access. By providing a username and password, the user can log in to the site.

![](https://github.com/NikitaVovk/schoolDiploma/blob/master/Screenshots/login.png)

After logging in to the administrator account, the user can see all students who are in school by clicking the "Students" tab, which is in the menu. It is also possible to search for a student by giving his surname or first name or class in which he is located.

![](https://github.com/NikitaVovk/schoolDiploma/blob/master/Screenshots/admin_pupils.png)

As you can see in this example, in the upper right corner of this site is the "Add student" button, which allows you to add a new student to the site. It is also possible to edit student data. This can be done by selecting one student from the table. The edit page is identical to the add students page, only it has filled fields
with the relevant data that can be changed.

![](https://github.com/NikitaVovk/schoolDiploma/blob/master/Screenshots/admin_editPupil.png)

As you can see, there is a "Delete Student" button on this page, which allows you to remove a student from the database.

The page from the "Teachers" menu item is identical to the "Students" page, except that
the table contains data about all school teachers, therefore this page is not presented.

The "Classes" page contains data about all school grades, and is presented in Figure.

![](https://github.com/NikitaVovk/schoolDiploma/blob/master/Screenshots/admin_classes.png)

As you can see, on this page you can immediately create a new class and add it to the database, it is also possible to delete the class.

On the "Subjects" page you can see all subjects that are taught at school. This page also has the option of adding and deleting data.

![](https://github.com/NikitaVovk/schoolDiploma/blob/master/Screenshots/admin_subjects.png)

In the 'Lessons' tab, you can add Lessons for the selected class. This works in such a way that the subject is selected and the teacher who will lead it for the selected class.

![](https://github.com/NikitaVovk/schoolDiploma/blob/master/Screenshots/admin_lessons.png)


As you can see, in the upper right corner you can choose the class for which they are displayed. You can add classes by selecting the subjects and teachers that are in the BD.

If the class has lessons, it is possible to create a timetable in the "Timetables" tab . Timetable settings are done by selecting one of the added classes to the appropriate place in the table (as exemplified in the figure below).

![Timetable Img](https://github.com/NikitaVovk/schoolDiploma/blob/master/Screenshots/admin_schedule.png)

