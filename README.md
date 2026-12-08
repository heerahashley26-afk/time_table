# Ex04 Time Table
# Date:01-12-2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<html>
<head>
    <title>College Schedule</title>
</head>
<body>

<center>
<img src="C:\Users\acer\Downloads\sec-logo.png" height="200" width="400" >

<h1> TIME TABLE -Heeravardhini K(26018933) </h1>

<table border="5" cellpadding="12" cellspacing="2">

<tr bgcolor="dark green">
    <th>SCHEDULE</th>
    <th>Monday</th>
    <th>Tuesday</th>
    <th>Wednesday</th>
    <th>Thursday</th>
    <th>Friday</th>
    <th>Saturday</th>
</tr>

<tr bgcolor="Yellow">
    <th bgcolor="blue">8:00-9:30</th>
    <td>EDM</td>
    <td>FREE SLOT</td>
    <td>EDM</td>
    <td>PYTHON</td>
    <td>STAT</td>
    <td>FREE SLOT</td>
</tr>

<tr bgcolor="Yellow">
    <th bgcolor="blue">9:45-11:15</th>
    <td>PYTHON</td>
    <td>FWAD</td>
    <td>FREE SLOT</td>
    <td>PYTHON</td>
    <td>FWAD</td>
    <td>CE</td>
</tr>

<tr bgcolor="Yellow">
    <th bgcolor="blue">11:16-1:14</th>
    <td colspan="6"  align="center">LUNCH</td>
</tr>

<tr bgcolor="Yellow">
    <th bgcolor="blue">1:15-2:44</th>
    <td>FWAD</td>
    <td>BEEE</td>
    <td>FREE SLOT</td>
    <td>CE</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
</tr>    

<tr bgcolor="Yellow">
    <th bgcolor="blue">3:00-4:30</th>
    <td>CA</td>
    <td>PYTHON</td>
    <td>CA</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
</tr>

</table>

<br><br>

<table border="4" cellpadding="15" cellspacing="6">

<tr bgcolor="Brown">
    <th>S.No.</th>
    <th>Subject Code</th>
    <th>Subject Name</th>
</tr>

<tr bgcolor="Yellow">
    <td>1</td>
    <td>19AI302</td>
    <td>Engineering Design And Modelling</td>
</tr>

<tr bgcolor="Yellow">
    <td>2</td>
    <td>19AI301</td>
    <td>Python Programming</td>
</tr>

<tr bgcolor="Yellow">
    <td>3</td>
    <td>19AI414</td>
    <td>Fundamentals of Web Application Development</td>
</tr>

<tr bgcolor="Yellow">
    <td>4</td>
    <td>19MA211</td>
    <td>Statistics And Numerical Methods</td>
</tr>

<tr bgcolor="Yellow">
    <td>5</td>
    <td>19EN101</td>
    <td>Communicative English</td>
</tr>

<tr bgcolor="Yellow">
    <td>6</td>
    <td>19EE305</td>
    <td>Basic Electrical,Electronics and Measurement Engineering</td>
</tr>

<tr bgcolor="Yellow">
    <td>7</td>
    <td>19CS305</td>
    <td>Computer Architecture</td>
</tr>
</table>

</center>

</body>
</html>
```
# OUTPUT
<img width="775" height="490" alt="Screenshot 2026-12-08 081108" src="https://github.com/user-attachments/assets/c0cf9b60-ee3f-47d9-888a-36a89359bd54" />
<img width="946" height="727" alt="Screenshot 2026-12-08 081052" src="https://github.com/user-attachments/assets/5c4d9420-d2a1-4963-ad73-beb1ba47668f" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
