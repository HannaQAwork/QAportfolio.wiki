The relational model of the database

https://drive.google.com/file/d/1nqzgnvVJvC9qWt9q0iLnEI7dkFZ5ozEL/view?usp=sharing

***

### Tasks

1. Display all information about the student Panchenko Yuriy.


SELECT * FROM students

WHERE lastname='Panchenko' AND firstname='Yuriy'


2. Display all emails that contain the letter w and the number 1.


SELECT email FROM students

WHERE email LIKE'%w%1%'



