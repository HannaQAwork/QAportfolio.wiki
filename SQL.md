The relational model of the database

https://drive.google.com/file/d/1nqzgnvVJvC9qWt9q0iLnEI7dkFZ5ozEL/view?usp=sharing

***

## Tasks

### **1. Display all information about the student Panchenko Yuriy.**


SELECT * FROM students

WHERE lastname='Panchenko' AND firstname='Yuriy'


### **2. Display all emails that contain the letter w and the number 1.**


SELECT email FROM students

WHERE email LIKE'%w%1%'


### **3. Display the name of a teacher who has no students.**

SELECT name FROM employee_name

RIGHT JOIN teachers ON employee_name.id=teachers.emp_id

LEFT JOIN students ON teachers.id=students.teacher_id

WHERE teacher_id IS NULL


### **4. It is necessary to display the firstname, lastname and age of the students with whom Alina (teacher's assistant) works.**

SELECT lastname, firstname, age FROM students

JOIN teacher_assistants ON students.assistant_id=teacher_assistants.id

JOIN employee_name ON teacher_assistants.emp_id=employee_name.id

WHERE name='Alina'


### **5. Display the name of an employee whose hourly rate is UAH 350 or less.**

SELECT name FROM employee_name

JOIN timesheet ON employee_name.id=timesheet.emp_id

JOIN salary ON timesheet.salary_id=salary.id

WHERE salary_hours<=350


### **6. Display the name and professional level of teachers.**

SELECT name, prof_lvl FROM teachers

JOIN employee_name ON teachers.emp_id=employee_name.id

JOIN prof ON teachers.prof_id=prof.id


### **7. Display the name and professional level of the teacher of the student aged 45. Also display the age and lastname of the student.**

SELECT name, prof_lvl, age, lastname FROM teachers

JOIN employee_name ON teachers.emp_id=employee_name.id

JOIN prof ON teachers.prof_id=prof.id

JOIN students ON teachers.id=students.teacher_id

WHERE age=45


### **8. How many hours did emp_id IN (7,8) work in total?**

SELECT SUM(work_hours) AS hours FROM timesheet

WHERE emp_id IN(7,8)


### **9. Change the hourly rate for prof_lvl="Middle" to 300.**

UPDATE salary, prof SET salary_hours=300

WHERE prof_id=(SELECT id FROM prof WHERE prof_lvl="Middle");


### **10. Add a new student.**

INSERT INTO students(id, lastname, firstname, email, age, assistant_id, teacher_id)

VALUES(9, 'Priymachenko', 'Irina', 'irina@gmail.com', 22, 1, 2);