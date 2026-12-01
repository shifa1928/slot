# Ex03 Time Table
## Date: 1-12-2026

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
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>
</head>
<body>
<center>
<img src="/static/logo.png" height="100"
width="540">
</center>

<h2 align="center">COLLEGE TIME TABLE</h2>

<table border="1" cellpadding="10" cellspacing="0" align="center">

    <tr>
        <th>Day / Slot</th>
        <th>Slot 1<br>9:00-10:00</th>
        <th>Slot 2<br>10:00-11:00</th>
        <th>Slot 3<br>11:00-12:00</th>
        <th>Slot 4<br>12:00-1:00</th>
        <th>Slot 5<br>2:00-3:00</th>
    </tr>

    <tr>
        <th>Monday</th>
        <td>Python</td>
        <td>Maths</td>
        <td>HTML</td>
        <td rowspan="5">Lunch Break</td>
        <td>Physics</td>
    </tr>

    <tr>
        <th>Tuesday</th>
        <td>Maths</td>
        <td>Python</td>
        <td>English</td>
        <td>HTML</td>
    </tr>

    <tr>
        <th>Wednesday</th>
        <td>HTML</td>
        <td>Physics</td>
        <td>Python</td>
        <td>Maths</td>
    </tr>

    <tr>
        <th>Thursday</th>
        <td>English</td>
        <td>HTML</td>
        <td>Maths</td>
        <td>Python</td>
    </tr>

    <tr>
        <th>Friday</th>
        <td>Python</td>
        <td>English</td>
        <td>Physics</td>
        <td>Maths</td>
    </tr>

</table>

</body>
</html>
```

## OUTPUT

![alt text](<Screenshot 2026-12-01 124352.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
