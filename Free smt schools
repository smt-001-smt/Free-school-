<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SMITADEX SCHOOL</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #f4f6fa;
            color: #222;
        }

        header {
            background: #102b52;
            color: white;
            padding: 20px;
            text-align: center;
        }

        nav {
            background: #174d86;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 10px;
            font-weight: bold;
        }

        .hero {
            background: linear-gradient(120deg, #102b52, #2878c8);
            color: white;
            text-align: center;
            padding: 65px 20px;
        }

        .hero h2 {
            font-size: 32px;
            margin-bottom: 15px;
        }

        .hero button {
            background: white;
            color: #102b52;
            border: none;
            padding: 13px 25px;
            margin-top: 20px;
            border-radius: 6px;
            cursor: pointer;
            font-weight: bold;
        }

        .container {
            padding: 30px 20px;
            max-width: 1000px;
            margin: auto;
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-top: 25px;
        }

        .card {
            background: white;
            padding: 25px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 3px 12px #0001;
        }

        .card h3 {
            color: #174d86;
            margin-bottom: 10px;
        }

        .login {
            background: white;
            padding: 25px;
            max-width: 400px;
            margin: 30px auto;
            border-radius: 10px;
            box-shadow: 0 3px 12px #0001;
        }

        input {
            width: 100%;
            padding: 13px;
            margin: 10px 0;
            border: 1px solid #ccc;
            border-radius: 5px;
        }

        button {
            cursor: pointer;
        }

        .login button {
            background: #174d86;
            color: white;
            padding: 13px;
            width: 100%;
            border: none;
            border-radius: 5px;
        }

        footer {
            background: #102b52;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }

        #dashboard {
            display: none;
        }
    </style>
</head>

<body>

<header>
    <h1>SMITADEX SCHOOL</h1>
    <p>Knowledge • Excellence • Success</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#portal">Student Portal</a>
</nav>

<section class="hero" id="home">
    <h2>Welcome to SMITADEX SCHOOL</h2>
    <p>Building Future Leaders Through Quality Education.</p>
    <button onclick="document.getElementById('portal').scrollIntoView()">
        Student Portal
    </button>
</section>

<section class="container" id="about">
    <h2>About Our School</h2>
    <p>
        Welcome to SMITADEX SCHOOL. We are committed to providing
        quality education, discipline and academic excellence.
    </p>
</section>

<section class="container" id="services">
    <h2>Our Services</h2>

    <div class="cards">

        <div class="card">
            <h3>📚 Academics</h3>
            <p>Quality teaching and learning.</p>
        </div>

        <div class="card">
            <h3>📝 Examination</h3>
            <p>Access academic information.</p>
        </div>

        <div class="card">
            <h3>💳 School Fees</h3>
            <p>School fee payment services.</p>
        </div>

<div class="card">
            <h3>📊 Results</h3>
            <p>Check academic performance.</p>
        </div>

    </div>
</section>

<section id="portal" class="container">
    <div class="login" id="loginBox">
        <h2>Student Login</h2>

        <input type="text" id="username"
        placeholder="Student Username">

        <input type="password" id="password"
        placeholder="Password">

        <button onclick="login()">Login</button>

        <p id="message"></p>
    </div>

    <div class="login" id="dashboard">
        <h2>Student Dashboard</h2>
        <p>Welcome to your student portal!</p>
        <br>
        <p>📚 Academic Records</p>
        <p>📝 Examination Results</p>
        <p>💳 School Fees</p>
        <p>📅 Timetable</p>

        <br>
        <button onclick="logout()">Logout</button>
    </div>
</section>

<footer>
    <p>© 2026 SMITADEX SCHOOL</p>
    <p>All Rights Reserved.</p>
</footer>

<script>
    function login() {
        let username =
            document.getElementById("username").value;

        let password =
            document.getElementById("password").value;

        if (username === "student" && password === "1234") {

            document.getElementById("loginBox").style.display = "none";

            document.getElementById("dashboard").style.display = "block";

        } else {
            document.getElementById("message").innerText =
                "Invalid username or password!";
        }
    }

    function logout() {
        document.getElementById("dashboard").style.display = "none";
        document.getElementById("loginBox").style.display = "block";
    }
</script>

</body>
</html>
