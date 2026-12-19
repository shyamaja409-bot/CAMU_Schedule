# Ex08 CAMU Schedule using Bootstrap
## Date: 18-12-2026
## Reg no: 26004326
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
~~~

<!DOCTYPE html>
<html>
<head>
    <title>CAMU Schedule</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

    <nav class="navbar navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand" href="#">CAMU Schedule</a>
        </div>
    </nav>

    <div class="container mt-4">
        <h2 class="text-center mb-4">Class Timetable</h2>

        <div class="table-responsive">
            <table class="table table-bordered table-striped table-hover">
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
                    <tr>
                        <td>9 - 10</td>
                        <td>Mathematics</td>
                        <td>Physics</td>
                        <td>English</td>
                        <td>Java</td>
                        <td>Web Design</td>
                    </tr>
                    <tr>
                        <td>10 - 11</td>
                        <td>Physics</td>
                        <td>Java</td>
                        <td>Mathematics</td>
                        <td>English</td>
                        <td>Java</td>
                    </tr>
                    <tr>
                        <td>11 - 12</td>
                        <td>English</td>
                        <td>Mathematics</td>
                        <td>Physics</td>
                        <td>Web Design</td>
                        <td>English</td>
                    </tr>
                    <tr>
                        <td>12 - 1</td>
                        <td colspan="5" class="text-center table-warning">Lunch Break</td>
                    </tr>
                    <tr>
                        <td>1 - 2</td>
                        <td>Java</td>
                        <td>Web Design</td>
                        <td>Java</td>
                        <td>Physics</td>
                        <td>Mathematics</td>
                    </tr>
                    <tr>
                        <td>2 - 3</td>
                        <td>Web Design</td>
                        <td>English</td>
                        <td>Web Design</td>
                        <td>Mathematics</td>
                        <td>Physics</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>

    <footer class="bg-dark text-white text-center p-3 mt-4">
        <p class="mb-0">Prepared J Shyam Sundar</p>
    </footer>

</body>
</html>



~~~

## OUTPUT:
<img width="1460" height="650" alt="image" src="https://github.com/user-attachments/assets/e7f49fd3-1ae5-41f9-abc8-901b3eb716ff" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
