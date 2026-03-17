<!DOCTYPE html>
<html>
<head>
    <title>PAN Card Services</title>
    <style>
        body {
            font-family: Arial;
            margin: 0;
            background-color: #f2f2f2;
        }
        header {
            background-color: #f28c28;
            padding: 15px;
            color: black;
        }
        nav {
            background-color: #ddd;
            padding: 8px;
        }
        nav a {
            margin: 10px;
            text-decoration: none;
            color: black;
        }
        .container {
            width: 500px;
            margin: 20px auto;
            background: white;
            padding: 15px;
            border: 1px solid #999;
        }
        fieldset {
            margin-bottom: 10px;
            padding: 10px;
        }
        button {
            padding: 8px;
            margin-top: 10px;
        }
    </style>
</head>
<body>

<header>
    <h2>Tax Information Network</h2>
    <p>Online PAN Application</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Reprint PAN</a>
    <a href="#">Download e-PAN</a>
    <a href="#">Check Status</a>
</nav>

<div class="container">

    <h3>New PAN Application</h3>

    <fieldset>
        <legend>Application Type</legend>
        <select>
            <option>--Select--</option>
            <option>New PAN</option>
            <option>Correction</option>
        </select>
    </fieldset>

    <fieldset>
        <legend>Category</legend>
        <select>
            <option>--Select--</option>
            <option>Individual</option>
            <option>Company</option>
        </select>
    </fieldset>

    <fieldset>
        <legend>Applicant Information</legend>
        Name: <input type="text"><br><br>
        DOB: <input type="date"><br><br>
    </fieldset>

    <fieldset>
        <legend>Gender</legend>
        <input type="radio" name="g"> Male
        <input type="radio" name="g"> Female
    </fieldset>

    <fieldset>
        <legend>Documents</legend>
        <input type="checkbox"> Aadhaar
        <input type="checkbox"> Voter ID
    </fieldset>

    <fieldset>
        <legend>State</legend>
        <select>
            <option>Maharashtra</option>
            <option>Delhi</option>
            <option>Gujarat</option>
        </select>
    </fieldset>

    <button>Submit</button>

</div>

</body>
</html>
