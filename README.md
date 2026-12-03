# Ex04 Time Table
## Date:02.10.2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<html>
<head>
<title>Slot Timetable</title>
</head>
<body>
<center>
   <img src="logo.png" height="100" width="540">
</center>
<br>
<table align="center" width="540" cellspacing="2" cellpadding="4" border="5" bgcolor="cyan">
<caption><b>SLOT TIME TABLE - SIVA GANESH N (26011005)</b></caption>
<tr align="center">
<th bgcolor="yellow">Day/Time</th>
<th bgcolor="yellow">Monday</th>
<th bgcolor="yellow">Tuesday</th>
<th bgcolor="yellow">Wednesday</th>
<th bgcolor="yellow">Thursday</th>
<th bgcolor="yellow">Friday</th>
</tr>
<tr align="center">
<th bgcolor="yellow">8-10</th>
<td>PYTHON PROGRAMMING</td>
<td>GERMAN LANGUAGE A1 BASIC</td>
<td>ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT</td>
<td>STATISTICS AND NUMERICAL METHODS</td>
<td>PYTHON PROGRAMMING</td>
</tr>
<tr align="center">
<th bgcolor="yellow">10-12</th>
<td>FREE SLOT</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
<td>SOFTWARE ENGINEERING</td>
<td>FREE SLOT</td>
<td>STATISTICS AND NUMERICAL METHODS</td>
</tr>
<tr>
<th bgcolor="yellow">12-1</th>
<td colspan="5" align="center">L U N C H</td>
</tr>
<tr align="center">
<th bgcolor="yellow">1-3</th>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>GERMAN LANGUAGE A1 BASIC</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
<td>SCOFT MENTOR MEET</td>
</tr>
<tr align="center">
<th bgcolor="yellow">3-5</th>
<td>STATISTICS AND NUMERICAL METHODS</td>
<td>FREE SLOT</td>
<td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
<td>ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT</td>
<td>SOFTWARE ENGINEERING</td>
</tr>
</table>
<br>
<table align="center" cellspacing="2" cellpadding="4" border="2">
<tr align="center">
<th>S. No.</th>
<th>Subject Code</th>
<th>Subject Name</th>
</tr>
<tr>
<td align="center">1.</td>
<td align="center">19GE626</td>
<td>German Language A1 Basic (GL)</td>
</tr>
<tr>
<td align="center">2.</td>
<td align="center">19AI414</td>
<td>Fundamentals of Web Application Development (FWAD)</td>
</tr>
<tr>
<td align="center">3.</td>
<td align="center">19AI303</td>
<td>Engineering Mechanics and Product Development (EMPD)</td>
</tr>
<tr>
<td align="center">4.</td>
<td align="center">19AI301</td>
<td>Python Programming (PP)</td>
</tr>
<tr>
<td align="center">5.</td>
<td align="center">19MA211</td>
<td>Statistics and Numerical Methods (SNM)</td>
</tr>
<tr>
<td align="center">6.</td>
<td align="center">19CS408</td>
<td>Software Engineering (SE)</td>
</tr>
<tr>
<td align="center">7.</td>
<td align="center">ECA-SCOFT-M</td>
<td>SCOFT Mentor Meet (SMM)</td>
</tr>
</table>
</body>
</html>
```

## OUTPUT
<img width="1912" height="1022" alt="image" src="https://github.com/user-attachments/assets/b4f3bcba-d420-491e-9b0f-50eedb4cb7e6" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
