# Ex03 Time Table
## Date:06/12/2026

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
<head><title>Weekly Timetable - S.pugazhendhi</title></head>
<body bgcolor="#f4f6f9">
<h2 align="center">Weekly Timetable - S.pugazhendhi</h2>
<p align="center"><b>Saveetha Engineering College (Autonomous) | ODD-JUNIOR | 2026-2027</b></p>
<table border="1" cellspacing="0" cellpadding="6" align="center" width="95%">
  <tr bgcolor="#162c52" style="color:white;">
    <th>Time</th><th>Mon<br>07 Sep</th><th>Tue<br>08 Sep</th><th>Wed<br>09 Sep</th><th>Thu<br>10 Sep</th><th>Fri<br>11 Sep</th><th>Sat<br>12 Sep</th>
  </tr>
  <tr align="center">
    <td bgcolor="#eef2ff"><b>8:00-9:30</b></td>
    <td bgcolor="#dbeafe"><b>Fundamental of cryptocurrency</b><br>(19AI414)<br>sasikala mam</td>
    <td bgcolor="#dcfce7"><b>Python Programming</b><br>(19AI301)<br>Kaviyarasu K sir</td>
    <td>-</td>
    <td bgcolor="#dbeafe"><b>Web App Dev</b><br>(19AI414)<br>Kisothkumar sir</td>
    <td bgcolor="#dcfce7"><b>Python Programming</b><br>(19AI301)<br>Kaviyarasu K sir</td>
    <td bgcolor="#ffedd5"><b>maths</b><br>(19CS418)<br>Jemmia peter mam</td>
  </tr>
  <tr align="center">
    <td bgcolor="#eef2ff"><b>9:00-10:00</b></td>
    <td bgcolor="#dbeafe"><b>Web App Dev</b><br>(19AI414)<br>kisothkumar sir</td>
    <td bgcolor="#dcfce7"><b>Python Programming</b><br>(19AI301)<br>Kaviyarasu K sir</td>
    <td>-</td>
    <td bgcolor="#dbeafe"><b>Web App Dev</b><br>(19AI414)<br>kisothkumar sir</td>
    <td bgcolor="#dcfce7"><b>Python Programming</b><br>(19AI301)<br>Kaviyarasu K</td>
    <td bgcolor="#ffedd5"><b>maths</b><br>(19CS418)<br>Jemmia peter mam</td>
  </tr>
  <tr align="center">
    <td bgcolor="#eef2ff"><b>10:00-11:00</b></td>
    <td bgcolor="#ede9fe"><b>Computer Architecture</b><br>(19CS305)<br>Elangovan D</td>
    <td bgcolor="#fce7f3"><b>Calculus &amp; Matrix Algebra</b><br>(19MA201)<br>Eunice Jemima Peter</td>
    <td>-</td><td>-</td><td>-</td><td>-</td>
  </tr>
  <tr align="center">
    <td bgcolor="#eef2ff"><b>11:00-12:00</b></td>
    <td bgcolor="#ede9fe"><b>Computer Architecture</b><br>(19CS305)<br>Elangovan D</td>
    <td bgcolor="#fce7f3"><b>Calculus &amp; Matrix Algebra</b><br>(19MA201)<br>Eunice Jemima Peter</td>
    <td>-</td><td>-</td><td>-</td><td>-</td>
  </tr>
  <tr align="center" bgcolor="#fef3c7">
    <td bgcolor="#eef2ff"><b>12:00-1:00<br>Lunch</b></td><td colspan="6"><b>Lunch Break</b></td>
  </tr>
  <tr align="center">
    <td bgcolor="#eef2ff"><b>1:00-2:00</b></td>
    <td bgcolor="#dcfce7"><b>Python Programming</b><br>(19AI301)<br>Kaviyarasu K</td>
    <td bgcolor="#fce7f3"><b>Calculus &amp; Matrix Algebra</b><br>(19MA201)<br>Eunice Jemima Peter</td>
    <td>-</td>
    <td bgcolor="#ffedd5"><b>Cyber Law &amp; Compliance</b><br>(19CS418)<br>Ramesh K</td>
    <td>-</td>
    <td bgcolor="#cffafe"><b>Career Development Skills</b><br>(19EY708)<br>Sridevi B</td>
  </tr>
  <tr align="center">
    <td bgcolor="#eef2ff"><b>2:00-3:00</b></td>
    <td bgcolor="#dcfce7"><b>Python Programming</b><br>(19AI301)<br>Kaviyarasu K</td>
    <td bgcolor="#fce7f3"><b>Calculus &amp; Matrix Algebra</b><br>(19MA201)<br>Eunice Jemima Peter</td>
    <td>-</td>
    <td bgcolor="#ffedd5"><b>Cyber Law &amp; Compliance</b><br>(19CS418)<br>Ramesh K</td>
    <td>-</td>
    <td bgcolor="#cffafe"><b>Career Development Skills</b><br>(19EY708)<br>Sridevi B</td>
  </tr>
  <tr align="center">
    <td bgcolor="#eef2ff"><b>3:00-4:00</b></td>
    <td bgcolor="#fee2e2"><b>Digital Electronics</b><br>(19EE404)<br>Satya Gopal Dinda</td>
    <td bgcolor="#dbeafe"><b>Web App Dev</b><br>(19AI414)<br>Xavier Retin</td>
    <td bgcolor="#ede9fe"><b>Computer Architecture</b><br>(19CS305)<br>Elangovan D</td>
    <td bgcolor="#fee2e2"><b>Digital Electronics</b><br>(19EE404)<br>Satya Gopal Dinda</td>
    <td>-</td><td>-</td>
  </tr>
  <tr align="center">
    <td bgcolor="#eef2ff"><b>4:00-5:00</b></td>
    <td bgcolor="#fee2e2"><b>Digital Electronics</b><br>(19EE404)<br>Satya Gopal Dinda</td>
    <td bgcolor="#dbeafe"><b>Web App Dev</b><br>(19AI414)<br>Xavier Retin</td>
    <td bgcolor="#ede9fe"><b>Computer Architecture</b><br>(19CS305)<br>Elangovan D</td>
    <td bgcolor="#fee2e2"><b>Digital Electronics</b><br>(19EE404)<br>Satya Gopal Dinda</td>
    <td>-</td><td>-</td>
  </tr>
</table>
</body>
</html>
```


## OUTPUT
<img width="1917" height="910" alt="image" src="https://github.com/user-attachments/assets/bc87336c-97fc-46ca-9d34-01797f82754f" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
