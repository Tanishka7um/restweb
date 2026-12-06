# Ex.06 Complex Problem: Restaurant Website
## Date:

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
HTML FILES
home.html

<html>

<head>
    <title>STRAIGHT FROM HEAVEN-home</title>
    <link rel="stylesheet" href="home.css">
</head>

<body>

    <header>

        <h1>STRAIGHT FROM HEAVEN</h1>

        <div class="navigation">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

    </header>

    <main>

        <div class="box">

            <h2>Welcome to STRAIGHT FROM HEAVEN</h2>

            <h3>Come hungry,leave happy!</h3>

            <img src="restuarent1 new.jpg" alt="STRAIGHT FROM HEAVEN">

            <p>
               Fresh from our kitchen to your table today.<br>
               Slow-simmered,hand-crafted,and worth every bite.
               Your next favorite plate is waiting.
            </p>
            <p>
                "A symphony of flavours that takes your taste buds bon a journey."
            </p>

        </div>

    </main>

    <footer>

        <p>&copy; 2026 Straight From Heaven|Tanishka 26018790</p>

    </footer>

</body>

</html>

menu.html
<html>

<head>
    <title>STRAIGHT FROM HEAVE-Menu</title>
    <link rel="stylesheet" href="menu.css">
</head>

<body>

    <header>

        <h1> STRAIGHT FROM HEAVEN</h1>

        <div class="navigation">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

    </header>

    <main>

        <h1>Our Menu</h1>

        <p class="tagline">Served with love and care</p>

        <div class="menu-container">

            <div class="food">
                <img src="CHICKE BIRIYANI.JPG.jpg" alt="chicken biriyani">
                <h3>Chicken Biriyani</h3>
                <p>₹280</p>
            </div>

            <div class="food">
                <img src="dosa.jpg" alt="Dosa">
                <h3>Dosa</h3>
                <p>₹60</p>
            </div>

            <div class="food">
                <img src="veg thali.jpg" alt="Veg thali">
                <h3>Veg thali</h3>
                <p>₹150</p>
            </div>

            <div class="food">
                <img src="pasta.jpg" alt="pasta">
                <h3>pasta</h3>
                <p>₹120</p>
            </div>

            <div class="food">
                <img src="pizza.jpg" alt="Pizza">
                <h3>Pizza</h3>
                <p>₹180</p>
            </div>

        </div>

    </main>

    <footer>

        <p>© 2026  |   Tanishka (26018790)</p>

    </footer>

</body>

</html>

admin.html
<html>

<head>
    <title>STRAIGHT FROM HEAVEN - Our Team</title>
    <link rel="stylesheet" href="admin.css">
</head>

<body>

    <header>

        <h1>STRAIGHT FROM HEAVEN</h1>

        <div class="navigation">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

    </header>

    <main>

        <h2>MEET OUR TEAM</h2>

        <p class="tagline">The People Behind us</p>

        <div class="members">

            <div class="member">
                <img src="ME.jpeg">
                <h3>Tanishka</h3>
                <p>Founder</p>
            </div>

            <div class="member">
                <img src="vijay devarkonda.jpg" alt="Co-Founder">
                <h3>Vijay devarkonda</h3>
                <p>Co-Founder</p>
            </div>

            <div class="member">
                <img src="samantha.jpg" alt="CEO">
                <h3>Samantha</h3>
                <p>CEO</p>
            </div>

        </div>

        <div class="members">

            <div class="member">
                <img src="virat.jpg" alt="Food Supervisor">
                <h3>Virat</h3>
                <p>Food Supervisor</p>
            </div>

            <div class="member">
                <img src="pathirana.jpg" alt="Assistant Manager">
                <h3>Pathirana</h3>
                <p>Assistant Manager</p>
            </div>

            <div class="member">
                <img src="siva.png" alt="Manager">
                <h3>Sivakarthikeyan</h3>
                <p>Manager</p>
            </div>

        </div>

    </main>

    <footer>

        <p>© 2026  |   Tanishka (26018790)</p>

    </footer>

</body>

</html>

contact.html
<html>

<head>
    <title>STRAIGHT FROM HEAVEN- Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>

<body>

    <header>

        <h1>STRAIGHT FROM HEAVEN</h1>

        <div class="navigation">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

    </header>


    <div class="contact">

        <h2>Contact Us</h2>

        <p> LET'S TALK</p>

        <img src="new.jpg" width="500" alt="STRAIGHT FROM HEAVEN Restaurant">

        <h2>VISIT OUR RESTAURANT</h2>

        <p>Address:Perembur Chennai, Tamil Nadu</p>

        <p>Phone: +91 6385220567</p>

        <p>Email: straightfromheaven@gmail.com</p>

        <p>Opening Hours: 10:00 AM - 12:00 PM</p>

    </div>


    <footer>

        <p>© 2026  |  Tanishka (26018790)</p>

    </footer>

</body>

</html>

CSS FILES

home.css
body {
    margin: 0;
    padding-top: 100px;
    padding-bottom: 100px;
    background-color: rgb(245, 240, 255);
    color: rgba(19, 139, 131, 0.199);
    font-family: Arial, Helvetica, sans-serif;
    text-align: center;
}


header {
    background-color: rgb(107, 94, 47);
    color: rgb(254, 255, 240);
    padding: 10px 20px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 70px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

header h1 {
    font-size: 30px;
    margin: 0;
}

.navigation {
    display: flex;
    gap: 25px;
}

.navigation a {
    color: rgb(74, 35, 230);
    font-size: 14px;
    font-weight: bold;
    letter-spacing: 2px;
    padding: 8px 4px;
}

.navigation a:hover {
    color: rgb(218, 32, 32);
    border-bottom: 2px solid;
}




main {
    padding: 40px 20px;
}

.box {
    width: 600px;
    margin: auto;
    background-color: rgb(255, 240, 240);
    padding: 25px;
    border: 2px solid rgb(218, 32, 147);
    border-radius: 10px;
}

.box h2 {
    color: rgb(107, 47, 47);
    font-size: 30px;
    margin: 10px;
}

.box h3 {
    color: rgb(218, 32, 125);
    font-size: 17px;
    font-weight: normal;
    margin: 10px;
}

.box img {
    width: 400px;
    height: 220px;
    object-fit: cover;
    border: 2px solid rgb(218, 32, 125);
    border-radius: 8px;
    margin: 15px;
}

.box p {
    font-size: 16px;
    line-height: 1.5;
    margin: 10px;
}




footer {
    background-color: rgb(107, 47, 47);
    color: rgb(255, 244, 240);
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
}

footer p {
    font-size: 15px;
}

menu.css
body {
    margin: 0;
    padding-top: 100px;
    padding-bottom: 100px;
    background-color: rgb(240, 255, 255);
    color: rgb(95, 19, 139);
    font-family: Arial, Helvetica, sans-serif;
    text-align: center;
}


header {
    background-color: rgb(47, 75, 107);
    color: ivory;
    padding: 10px 25px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

header h1 {
    font-size: 30px;
    margin: 0;
}

.navigation {
    display: flex;
    gap: 26px;
}

.navigation a {
    color: rgb(240, 249, 255);
    font-size: 15px;
    font-weight: bold;
    padding: 7px;
}

.navigation a:hover {
    color: gold;
}




main {
    padding: 30px 20px;
}

main h1 {
    color: rgb(52, 47, 107);
    font-size: 38px;
    margin-bottom: 5px;
}

.tagline {
    color: rgb(60, 32, 218);
    font-style: italic;
    margin-bottom: 30px;
}




.menu-container {
    width: 900px;
    max-width: 85%;
    margin: auto;
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}




.food {
    background-color: white;
    border: 2px solid rgb(218, 32, 32);
    border-radius: 10px;
    padding: 15px;
    width: 250px;
}




.food img {
    width: 100%;
    height: 140px;
    object-fit: cover;
    border-radius: 8px;
    border: 2px solid rgb(113, 32, 218);
}




.food h3 {
    color: rgb(58, 47, 107);
    margin:  5px;
    font-size: 18px;
}




.food p {
    color: rgb(32, 35, 218);
    font-size: 17px;
    font-weight: bold;
    margin: 5px;
}


footer {
    background-color: rgb(56, 47, 107);
    color: rgb(240, 255, 254);
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 100px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
}

footer p {
    font-size: 20px;
}

admin.css
body {
    margin: 0;
    padding-top: 100px;
    padding-bottom: 100px;
    background-color: ivory;
    color: rgb(55, 19, 139);
    font-family: Arial, Helvetica, sans-serif;
    text-align: center;
}


header {
    background-color: rgb(60, 47, 107);
    color: ivory;
    padding: 10px 25px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

header h1 {
    font-size: 35px;
    margin: 0;
}

.navigation a {
    color: rgb(240, 255, 254);
    margin: 12px;
    font-size: 15px;
}


main h2 {
    font-size: 30px;
    margin-bottom: 5px;
}

.tagline {
    color: rgb(184, 89, 11);
    font-style: italic;
    margin: 25px;
}


.members {
    display: flex;
    justify-content: center;
    gap: 20px;
    margin: 15px auto;
}

.member {
    width: 180px;
    padding: 12px;
    border: 2px solid rgb(134, 32, 218);
    border-radius: 18px;
    background-color: ivory;
}

.member img {
    width: 120;
    height: 120px;
    border-radius: 12px;
    margin: 15px;
}

.member h3 {
    font-size: 17px;
    margin: 10px 0 5px;
}

.member p {
    font-size: 14px;
    margin: 5px;
    color: rgb(184, 115, 11);
}


footer {
    background-color: rgb(107, 54, 47);
    color: ivory;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 90px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
}

footer p {
    font-size: 15px;
}

contact.css
body {
    margin: 0;
    padding-top: 100px;
    padding-bottom: 100px;
    background-color: ivory;
    color: rgb(127, 19, 139);
    font-family: Arial, Helvetica, sans-serif;
    text-align: center;
}



header {
    background-color: rgb(53, 47, 107);
    color: ivory;
    padding: 10px 25px;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 90px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

header h1 {
    font-size: 32px;
    margin: 0;
}

.navigation a {
    color: ivory;
    margin: 12px;
    font-size: 15px;
}


.contact {
    width: 55%;
    margin: 340px;
    padding: 8px;
    border: 3px solid rgb(57, 32, 218);
    border-radius: 20px;
    box-sizing: border-box;
}

.contact h2 {
    font-size: 25px;
    margin: 15px;
}

.contact p {
    font-size: 15px;
    line-height: 2;
    margin: 10px;
}

.contact img {
    width: 60%;
    height: 200px;
    border-radius: 15px;
    margin: 15px;
}


footer {
    background-color: rgb(107, 47, 89);
    color: ivory;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 80px;
    box-sizing: border-box;
    display: flex;
    align-items: center;
    justify-content: center;
}

footer p {
    font-size: 15px;
}






## OUTPUT:
home page:
![alt text](<Screenshot (32).png>)

menu page:
![alt text](<Screenshot (33).png>)

admin page:
![alt text](<Screenshot (34).png>)

contact page:
![alt text](<Screenshot (35).png>)

server page:
![alt text](<Screenshot (31).png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
