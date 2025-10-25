<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Login</title>
</head>
<body>

    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Student Learning Dashboard</title>
        <style>
            body {
                font-family: Arial, sans-serif;
                margin: 0;
                padding: 0;
                background-color: #f4f7f6;
            }
           header {
                background-color: #2a3d66;
                color: white;
                padding: 20px;
                text-align: center;
            } 
            .container {
                display: flex;
                flex-wrap: wrap;
                justify-content: space-around;
                padding: 20px;
            }
            .card {
                background-color: white;
                border-radius: 8px;
                box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
                margin: 10px;
                padding: 20px;
                width: 300px;
                text-align: center;
            }
            .card h3 {
                margin-top: 0;
                font-size: 24px;
            }
            .card p {
                font-size: 18px;
                color: #555;
            }
            .card .progress-bar {
                height: 10px;
                background-color: #f3f3f3;
                border-radius: 5px;
                margin-top: 10px;
                width: 100%;
            }
            .card .progress-bar span {
                display: block;
                height: 100%;
                background-color: #4caf50;
                width: 70%; /* You can dynamically adjust this value */
                border-radius: 5px;
            }
            footer {
                background-color: #2a3d66;
                color: white;
                padding: 10px;
                text-align: center;
                position: fixed;
                width: 100%;
                bottom: 0;
            }
            .dashboard-nav {
                background-color: #4a6a94;
                padding: 16px;
                display: flex;
                justify-content: space-around;
            }
            .dashboard-nav a {
                color: white;
                text-decoration: none;
                padding: 10px;
                border-radius: 5px;
                background-color: #6f7a91;
            }
            .dashboard-nav a:hover {
                background-color: #5b6d85;
            }
        </style>
    </head>
    <body><style>
        body {
          font-family: "Lato", sans-serif;
        }
        
        .sidenav {
          height: 50%;
          width: 0;
          position:fixed;
          z-index: 1;
          top: 0;
          left: 0;
          background-color: #f9f7f7;
          overflow-x: hidden;
          transition: 0.5s;
          padding-top: 60px;
        }
        
        .sidenav a {
          padding: 8px 8px 8px 32px;
          text-decoration: none;
          font-size: 25px;
          color: #0a0101;
          display: block;
          transition: 0.3s;
        }
        
        .sidenav a:hover {
          color: #f1f1f1;
        }
        
        .sidenav .closebtn {
          position: absolut;
          top: 0;
          right: 25px;
          font-size: 36px;
          margin-left: 50px;
        }
        
        @media screen and (max-height: 450px) {
          .sidenav {padding-top: 15px;}
          .sidenav a {font-size: 18px;}
        }
        </style>
        </head>
        <body>
        
        <div id="mySidenav" class="sidenav">
          <a href="javascript:void(0)" class="closebtn" onclick="closeNav()">&times;</a>
          <a href="#">Profile</a>
          <a href="#">Chat Box</a>
          <a href="#">Contact</a>
          <a href="#">Setting</a>
          <a href="http://127.0.0.1:3000/login com/login_page.html">Log out</a>
    
        </div>
       
        <span style="font-size:30px;cursor:pointer" onclick="openNav()">&#9776;</span>
        
        <script>
        function openNav() {
          document.getElementById("mySidenav").style.width = "250px";
        }
        
        function closeNav() {
          document.getElementById("mySidenav").style.width = "0";
        }
        </script>
    
    <!--website body-->
    
    <head>
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
        <style>
        * {box-sizing: border-box ;}
        
        body {
          margin: 0;
          font-family: Arial, Helvetica, sans-serif;
        }
        
        .topnav {
          overflow: hidden;
          background-color: #faf6f6;
        }
        
        .topnav a {
          float: right;
          display: block;
          color: black;
          text-align: center;
          padding:1px 16px;
          text-decoration: none;
          font-size: 17px;
        }
        
        .topnav a:hover {
          background-color: #fffdfd;
          color: black;
        }
        
        .topnav a.active {
          background-color: #0a335c;
          color: white;
        }
        .topnav input[type=text] {
          padding: 6px;
          margin-top: 8px;
          font-size: 17px;
          border: none;
        }
        
        .topnav .search-container button {
          float: right;
          padding: 6px 10px;
          margin-top: 8px;
          margin-right: 16px;
          background: #ddd;
          font-size: 17px;
          border: solid;
          cursor: pointer;
        }
        
        .topnav .search-container button:hover {
          background: #ccc;
        }
        
        @media screen and (max-width: 100px) {
          .topnav .search-container {
            float: right;
        
    
          }
          .topnav a, .topnav input[type=text], .topnav .search-container button {
            float: right;
            display: block;
            text-align: left;
            width: 80%;
            margin: 0;
            padding: 10px;
          }
          .topnav input[type=text] {
            border: 1px solid #ccc;  
          }
        }
        </style>
        </head>
        <body>
        
        <div class="topnav">
          <a class="active" 
          
          class="search-container">
            <form action="/action_page.php">
              <input type="text" placeholder="Search.." name="search">
              <button type="submit"><i class="fa fa-search"></i></button>
            </form>
          </div>
        </div>
        
        
        </body>
        </html>
    
    
    
    
    
    
    
    
           
        
    
    <header>
        <h1>Student Learning Dashboard</h1>
        <p>Welcome, Student Name!</p>
    </header>
    
    <div class="dashboard-nav">
        
      <a href="#">personalized learning</a>
      <a href="#">Interactive content</a>
        <a href="#">Feedback</a>
        <a href="#">collaborative learning</a>
        
    </div>
    
    <div class="container">
        <div class="card">
            <h3>Course Progress</h3>
            <p>Mathematics - Grade: A</p>
            <div class="progress-bar">
                <span style="width: 80%"></span>
            </div>
        </div>
    
        <div class="card">
            <h3>Recent Assignments</h3>
            <p>Assignment 1: Algebra Quiz</p>
            <p>Status: Completed</p>
        </div>
    
        <div class="card">
            <h3>Upcoming Exams</h3>
            <p>Physics Exam - 25th November</p>
        </div>
    
        <div class="card">
            <h3>Recent Activities</h3>
            <p>Completed: 3 Assignments this week</p>
        </div>
    </div>
    
    <footer>
        <p>© 2024 Student Learning Dashboard | All Rights Reserved</p>
    </footer>
    
    </body>
    </html>
    
    
</body>
</html>
