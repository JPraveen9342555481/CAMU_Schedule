# Ex08 CAMU Schedule using Bootstrap
## Date:10.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
'''
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

  <nav class="navbar navbar-dark bg-dark">
    <div class="container">
      <span class="navbar-brand mb-0 h1">CAMU Schedule</span>
    </div>
  </nav>

  <div class="container mt-4">
    <h2 class="text-center mb-4">Class Timetable</h2>

    <div class="table-responsive">
      <table class="table table-bordered table-striped table-hover text-center">
        <thead class="table-dark">
          <tr>
            <th>Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>9:00 - 10:00</td><td>Maths</td><td>Physics</td><td>Chemistry</td><td>English</td><td>Programming</td></tr>
          <tr><td>10:00 - 11:00</td><td>Physics</td><td>Maths</td><td>Programming</td><td>Chemistry</td><td>English</td></tr>
          <tr><td>11:15 - 12:15</td><td>Chemistry</td><td>English</td><td>Maths</td><td>Programming</td><td>Physics</td></tr>
          <tr><td>1:00 - 4:00</td><td>Lab</td><td>Lab</td><td>Project</td><td>Lab</td><td>Seminar</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <footer class="bg-dark text-white text-center py-3 mt-4">
    Created by Praveen
  </footer>

</body>
</html>
'''



## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
