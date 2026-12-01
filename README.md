# Ex02 Time Table
## Date:24.11.26

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM

```
<html>
    <head>
        <title></title>
    </head>
    <body bgcolor="azure">
        <center>
        <img src="c:\Users\acer\Downloads\logo.png.jpeg" height="100" width="660" title="SEC logo">
        </center>
        <h1 align="center"><b>FIRST SEMESTER TIMETABLE</b></h1>
        <h3 align="center"><b>Ranjithkumar K (REF NO: 26017811)</b></h3>
        <table border="2" cellspacing="1" cellpadding="3" align="center">
            <tr bgcolor="red" align="center">
                <th bgcolor="grey">Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
                <th>Sunday</th>
            </tr>
            <tr align="center">
                <td bgcolor="green">8:00-9:30</td>
                <td bgcolor="lavender">Free</td>
                <td bgcolor="peachpuff">Engneering Design and Modeling</td>
                <td bgcolor="mistyrose">Fundamentals of Web Application</td>
                <td bgcolor="lavender">Free</td>
                <td bgcolor="powderblue">Statistics and Numerical Methods</td>
                <td bgcolor="khaki">Computer Architecture</td>  
                <td rowspan="6" bgcolor="cyan"><b>HOLIDAY</b></td>      
            <tr align="center">
                <td bgcolor="green">9:45-11:15</td>
                <td bgcolor="mistyrose">Fundamentals of Web Application</td>
                <td bgcolor="peachpuff">Engneering Design and Modeling</td>
                <td bgcolor="lavender">Free</td>
                <td bgcolor="khaki">Computer Architecture</td>
                <td bgcolor="lavender">Free</td>
                <td bgcolor="powderblue">Statistics and Numerical Methods</td>
            </tr>
            <tr align="center">
                <td bgcolor="green">11:30-12:15</td>
                <td colspan="6" bgcolor="burlywood">Lunch</td>
            
            </tr>
            <tr align="center">
                <td bgcolor="green">12:15-1:00</td>
                <td colspan="5" bgcolor="cornsilk">Mentor Meet</td>
                <td bgcolor="lavender">Free</td>
                
            </tr>
            <tr align="center">
                <td bgcolor="green">1:15-2:45</td>
                <td bgcolor="lavender">Free</td>
                <td bgcolor="mistyrose">Fundamentals of Web Application</td>
                <td bgcolor="lavender">Free</td>
                <td bgcolor="thistle">Japanese language N5 basic</td>
                <td bgcolor="lavender">Free</td>
                <td bgcolor="thistle">Japanese language N5 basic</td>
            </tr>
            <tr align="center">
                <td bgcolor="green">3:00-4:30</td>
                <td colspan="2" bgcolor="lavender">Free</td>
                <td bgcolor="palegreen">Engineering Mechanics and Product Development</td>
                <td bgcolor="palegreen">Engineering Mechanics and Product Development</td>
                <td colspan="2" bgcolor="lavender">Free</td>
            </tr>
           </table>       
           <br><br><table border="2" cellspacing="1" cellpadding="2" align="center">
            <tr bgcolor="purpleyellow" align="center">
                <th>S.No</th>
                <th>subject code</th>
                <th>subject name</th>              
            </tr>
            <tr align="center" bgcolor="skyblue">
                <td>1.</td>
                <td>19MA211</td>
                <td>Statistics and Numerical Methods</td>
            </tr>
            <tr align="center" bgcolor="salmon">
                <td>2.</td>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development</td>
            </tr>
         
       
            
             <tr align="center" bgcolor="moccasin">
                <td>3.</td>
                <td>19CS305</td>
                <td>Computer Architecture</td>
            </tr>
            <tr align="center" bgcolor="aquamarine">
                <td>4.</td>
                <td>19AI303</td>
                <td>Engineering Mechanics and Product Development</td>
            </tr>
            <tr align="center" bgcolor="wheat">
                <td>5.</td>
                <td>19AI302</td>
                <td>Engineering Design and Modelling</td>
            </tr>
            <tr align="center" bgcolor="orchid">
                <td>6.</td>
                <td>19GE624</td>
                <td>Japanese language N5 basic</td>
            </tr>
           </table>         
    </body>
</html>
```

## OUTPUT
![alt text](image-1.png)
## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
