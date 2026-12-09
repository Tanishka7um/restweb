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
{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color: #121212;
    color: white;
    font-family: Georgia, serif;
    text-align: center;
    padding-top: 100px;
    padding-bottom: 80px;
}

header {
    background-color: #000;
    color: gold;
    padding: 20px 35px;
    position: fixed;
    top: 0;
    width: 100%;
    height: 85px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 2px solid gold;
}

header h1 {
    font-size: 30px;
    letter-spacing: 2px;
}

.navigation {
    display: flex;
    gap: 25px;
}

.navigation a {
    color: white;
    text-decoration: none;
    font-size: 15px;
}

.navigation a:hover {
    color: gold;
}

main {
    padding: 45px 20px;
}

.box {
    width: 650px;
    max-width: 90%;
    margin: auto;
    padding: 30px;
    background-color: #202020;
    border: 1px solid gold;
    border-radius: 5px;
}

.box h2 {
    color: gold;
    font-size: 35px;
    margin: 15px;
}

.box h3 {
    color: #e5c76b;
    margin: 15px;
}

.box img {
    width: 90%;
    height: 260px;
    object-fit: cover;
    border-radius: 5px;
    margin: 15px;
}

.box p {
    color: #ddd;
    font-size: 16px;
    line-height: 1.8;
    margin: 12px;
}

footer {
    background-color: black;
    color: gold;
    position: fixed;
    bottom: 0;
    width: 100%;
    height: 65px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-top: 1px solid gold;
}



menu.css
{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color: #151515;
    color: white;
    font-family: Georgia, serif;
    text-align: center;
    padding-top: 100px;
    padding-bottom: 75px;
}

header {
    background-color: black;
    color: gold;
    padding: 20px 35px;
    position: fixed;
    top: 0;
    width: 100%;
    height: 85px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 2px solid gold;
}

header h1 {
    font-size: 30px;
}

.navigation {
    display: flex;
    gap: 25px;
}

.navigation a {
    color: white;
    text-decoration: none;
    font-size: 15px;
}

.navigation a:hover {
    color: gold;
}

main {
    padding: 35px 20px;
}

main h1 {
    color: gold;
    font-size: 38px;
    margin-bottom: 12px;
}

.tagline {
    color: #ddd;
    font-style: italic;
    margin-bottom: 30px;
}

.menu-container {
    max-width: 1000px;
    margin: auto;
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
}

.food {
    width: 270px;
    background-color: #252525;
    padding: 18px;
    border: 1px solid #b99b40;
    border-radius: 8px;
}

.food img {
    width: 100%;
    height: 170px;
    object-fit: cover;
    border-radius: 5px;
}

.food h3 {
    color: gold;
    font-size: 20px;
    margin: 12px;
}

.food p {
    color: white;
    font-size: 18px;
    margin: 8px;
}

.food:hover {
    border: 2px solid gold;
    transform: scale(1.04);
}

footer {
    background-color: black;
    color: gold;
    position: fixed;
    bottom: 0;
    width: 100%;
    height: 65px;
    display: flex;
    align-items: center;
    justify-content: center;
}


admin.css
{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color: #101010;
    color: white;
    font-family: Georgia, serif;
    text-align: center;
    padding-top: 100px;
    padding-bottom: 75px;
}

header {
    background-color: black;
    color: gold;
    padding: 20px 35px;
    position: fixed;
    top: 0;
    width: 100%;
    height: 85px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 2px solid gold;
}

header h1 {
    font-size: 30px;
}

.navigation a {
    color: white;
    text-decoration: none;
    margin: 15px;
}

.navigation a:hover {
    color: gold;
}

main {
    padding: 35px 20px;
}

main h2 {
    color: gold;
    font-size: 32px;
    margin: 15px;
}

.tagline {
    color: #ccc;
    font-style: italic;
    margin: 20px;
}

.members {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
    margin: 30px auto;
}

.member {
    width: 220px;
    padding: 20px;
    background-color: #252525;
    border: 1px solid gold;
    border-radius: 10px;
}

.member img {
    width: 140px;
    height: 140px;
    object-fit: cover;
    border-radius: 50%;
    border: 2px solid gold;
    margin: 10px;
}

.member h3 {
    color: gold;
    font-size: 19px;
    margin: 10px;
}

.member p {
    color: #ddd;
    font-size: 15px;
    margin: 8px;
}

footer {
    background-color: black;
    color: gold;
    position: fixed;
    bottom: 0;
    width: 100%;
    height: 65px;
    display: flex;
    align-items: center;
    justify-content: center;
}

contact.css
{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color: #151515;
    color: white;
    font-family: Georgia, serif;
    text-align: center;
    padding-top: 100px;
    padding-bottom: 75px;
}

header {
    background-color: black;
    color: gold;
    padding: 20px 35px;
    position: fixed;
    top: 0;
    width: 100%;
    height: 85px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 2px solid gold;
}

header h1 {
    font-size: 30px;
}

.navigation a {
    color: white;
    text-decoration: none;
    margin: 15px;
}

.navigation a:hover {
    color: gold;
}

.contact {
    width: 550px;
    max-width: 90%;
    margin: 50px auto;
    padding: 30px;
    background-color: #252525;
    border: 1px solid gold;
    border-radius: 10px;
}

.contact h2 {
    color: gold;
    font-size: 30px;
    margin: 15px;
}

.contact p {
    color: #ddd;
    font-size: 16px;
    line-height: 2;
    margin: 10px;
}

.contact img {
    width: 90%;
    height: 220px;
    object-fit: cover;
    border-radius: 8px;
    margin: 15px;
    border: 1px solid gold;
}

footer {
    background-color: black;
    color: gold;
    position: fixed;
    bottom: 0;
    width: 100%;
    height: 65px;
    display: flex;
    align-items: center;
    justify-content: center;
}

```






## OUTPUT:
home page:
c:\Users\acer\Pictures\Screenshots\Screenshot (48).png

menu page:
c:\Users\acer\Pictures\Screenshots\Screenshot (49).png

admin page:
c:\Users\acer\Pictures\Screenshots\Screenshot (50).png

contact page:
c:\Users\acer\Pictures\Screenshots\Screenshot (51).png

server page:
![alt text](<Screenshot (31).png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
