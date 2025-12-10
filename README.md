<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Interactive Mini Website</title>

    <style>
        /* ======== GENERAL STYLING ======== */
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            margin: 0;
            background-color: #f4f4f4;
            transition: background 0.3s, color 0.3s;
        }

        header {
            text-align: center;
            margin-bottom: 20px;
        }

        h1 {
            color: #333;
        }

        /* ======== FORM STYLING ======== */
        #contactForm {
            background: white;
            padding: 20px;
            border-radius: 10px;
            max-width: 350px;
            margin: auto;
        }

        input {
            width: 95%;
            padding: 10px;
            margin: 10px 0;
            border-radius: 5px;
            border: 1px solid #aaa;
        }

        button {
            padding: 10px 15px;
            border: none;
            background: #0077ff;
            color: white;
            border-radius: 8px;
            cursor: pointer;
            transition: 0.3s;
        }

        button:hover {
            background: #005fcc;
        }

        /* ======== DARK MODE ======== */
        .dark-mode {
            background-color: #222;
            color: white;
        }

        /* ======== IMAGE ======== */
        #changeImg {
            width: 200px;
            display: block;
            margin: 25px auto;
            cursor: pointer;
            border-radius: 10px;
        }
    </style>
</head>

<body>

<header>
    <h1>My Interactive JavaScript Website</h1>
    <button id="themeBtn">Switch to Dark Mode</button>
</header>

<main>

    <!-- ==== FORM WITH VALIDATION ==== -->
    <h2>Contact Form</h2>
    <form id="contactForm">
        <input type="text" id="name" placeholder="Enter your name">
        <input type="email" id="email" placeholder="Enter your email">
        <button type="button" onclick="validateForm()">Submit</button>
    </form>

    <p id="formMessage" style="color:red; font-weight:bold;"></p>

    <!-- ==== BUTTON THAT CHANGES TEXT ==== -->
    <h2>Change Text Button</h2>
    <p id="changeText">Click the button to change this text.</p>
    <button onclick="changeMyText()">Change Text</button>

    <!-- ==== CLICK IMAGE TO CHANGE ==== -->
    <h2>Image Change on Click</h2>
    <img src="https://via.placeholder.com/200x120.png?text=Image+1"
         id="changeImg"
         onclick="swapImage()">

</main>

<script>
    /* ======== FORM VALIDATION ======== */
    function validateForm() {
        let name = document.getElementById("name").value.trim();
        let email = document.getElementById("email").value.trim();
        let msg = document.getElementById("formMessage");

        if (name === "" || email === "") {
            msg.textContent = "Please fill in all fields.";
        } else if (!email.includes("@")) {
            msg.textContent = "Email must contain '@'.";
        } else {
            msg.style.color = "green";
            msg.textContent = "Form submitted successfully!";
        }
    }

    /* ======== CHANGE TEXT BUTTON ======== */
    function changeMyText() {
        document.getElementById("changeText").textContent =
            "Great! You changed the text.";
    }

    /* ======== THEME SWITCHER (LIGHT/DARK MODE) ======== */
    let dark = false;
    document.getElementById("themeBtn").addEventListener("click", () => {
        dark = !dark;
        document.body.classList.toggle("dark-mode");

        document.getElementById("themeBtn").textContent =
            dark ? "Switch to Light Mode" : "Switch to Dark Mode";
    });

    /* ======== IMAGE SWAPPER ======== */
    let imgToggle = true;
    function swapImage() {
        let img = document.getElementById("changeImg");

        if (imgToggle) {
            img.src = "https://via.placeholder.com/200x120.png?text=Image+2";
        } else {
            img.src = "https://via.placeholder.com/200x120.png?text=Image+1";
        }
        imgToggle = !imgToggle;
    }
</script>

</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Interactive Mini Website</title>

    <style>
        /* ======== GENERAL STYLING ======== */
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            margin: 0;
            background-color: #f4f4f4;
            transition: background 0.3s, color 0.3s;
        }

        header {
            text-align: center;
            margin-bottom: 20px;
        }

        h1 {
            color: #333;
        }

        /* ======== FORM STYLING ======== */
        #contactForm {
            background: white;
            padding: 20px;
            border-radius: 10px;
            max-width: 350px;
            margin: auto;
        }

        input {
            width: 95%;
            padding: 10px;
            margin: 10px 0;
            border-radius: 5px;
            border: 1px solid #aaa;
        }

        button {
            padding: 10px 15px;
            border: none;
            background: #0077ff;
            color: white;
            border-radius: 8px;
            cursor: pointer;
            transition: 0.3s;
        }

        button:hover {
            background: #005fcc;
        }

        /* ======== DARK MODE ======== */
        .dark-mode {
            background-color: #222;
            color: white;
        }

        /* ======== IMAGE ======== */
        #changeImg {
            width: 200px;
            display: block;
            margin: 25px auto;
            cursor: pointer;
            border-radius: 10px;
        }
    </style>
</head>

<body>

<header>
    <h1>My Interactive JavaScript Website</h1>
    <button id="themeBtn">Switch to Dark Mode</button>
</header>

<main>

    <!-- ==== FORM WITH VALIDATION ==== -->
    <h2>Contact Form</h2>
    <form id="contactForm">
        <input type="text" id="name" placeholder="Enter your name">
        <input type="email" id="email" placeholder="Enter your email">
        <button type="button" onclick="validateForm()">Submit</button>
    </form>

    <p id="formMessage" style="color:red; font-weight:bold;"></p>

    <!-- ==== BUTTON THAT CHANGES TEXT ==== -->
    <h2>Change Text Button</h2>
    <p id="changeText">Click the button to change this text.</p>
    <button onclick="changeMyText()">Change Text</button>

    <!-- ==== CLICK IMAGE TO CHANGE ==== -->
    <h2>Image Change on Click</h2>
    <img src="https://via.placeholder.com/200x120.png?text=Image+1"
         id="changeImg"
         onclick="swapImage()">

</main>

<script>

    function validateForm() {
        let name = document.getElementById("name").value.trim();
        let email = document.getElementById("email").value.trim();
        let msg = document.getElementById("formMessage");

        if (name === "" || email === "") {
            msg.textContent = "Please fill in all fields.";
        } else if (!email.includes("@")) {
            msg.textContent = "Email must contain '@'.";
        } else {
            msg.style.color = "green";
            msg.textContent = "Form submitted successfully!";
        }
    }
    function changeMyText() {
        document.getElementById("changeText").textContent =
            "Great! You changed the text.";
    }

    let  'dark'. = false;
    document.getElementById("themeBtn").addEventListener("click", () => {
        dark = !dark;
        document.body.classList.toggle("dark-mode");

        document.getElementById("themeBtn").textContent =
            dark ? "Switch to Light Mode" : "Switch to Dark Mode";
    });

    let img  = true;
    function swapImage() {
        let img = document.getElementById("changeImg");

        if (imgToggle) {
            img.src = "https://via.placeholder.com/200x120.png?text=Image+2";
        } else {
            img.src = "https://via.placeholder.com/200x120.png?text=Image+1";
        }
        imgToggle = !imgToggle;
    }
</script>

</body>
</html>
