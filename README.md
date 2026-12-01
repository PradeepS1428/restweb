# Ex.05 Complex Problem: Restaurant Website
## Date:01.12.2026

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
```
home.html

<html>
<head>
  <title>Restaurant</title>
  <link rel="stylesheet" href="home.css">
</head>
<body>
    <header>
    <div class="nav">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
    </header>

    <h1>PM RESTAURANT</h1>
    <h2>Welcome to PM RESTAURANT</h2>
    <p class="quote"><b>Eat Well, Until your stomach says no!</b></p>
    <p>No caste no religion no nationality exists in the realm of food.</p>

    <div class="pics">
        <img src="red.jpg">
        <img src="images.jpeg">
    </div>

    <div class="footer">&copy; PRADEEP S 26015813</div>
</body>
</html>

home.css

body 
{
    margin: 0;
    background-image: url("restaurant.png");
    background-size: cover; 
    background-attachment: fixed;  
    color: rgb(255, 0, 0); 
}
.nav
{
    background-color: rgb(192, 226, 255);
    border: 5px;
    width: 100%;
    padding: 10px;
    display: flex;
    justify-content: flex-end;
    align-items: center;
}
.nav a 
{ 
    color: rgb(139, 0, 32); 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: rgb(191, 80, 255); 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}
h1 
{ 
    color: rgb(245, 245, 245); 
    font-size: 80px; 
    margin: 80px  20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin:25px; 
}
p 
{ 
    text-align: center; 
    font-size: 18px; 
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}

menu.html

<html>
<head>
  <title>Menu</title>
  <link rel="stylesheet" href="menu.css">
</head>
<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>
  <h1><i>MENU</i></h1>

  <div class="menu-items">
    <div class="card">
        <img src="fried.jpg">
        <h2>Fried Rice</h2>
        <p>Rs.120</p>
    </div>
    <div class="card">
        <img src="dosa.jpeg">
        <h2>Dosa</h2>
        <p>Rs.60</p>
    </div>
    <div class="card">
        <img src="image2.jpeg">
        <h2>Donnet</h2>
        <p>Rs.70</p>
    </div>
    <div class="card">
        <img src="image3.jpeg">
        <h2>Tandoori</h2>
        <p>Rs. 20</p>
    </div>
    <div class="card">
        <img src="images4.jpeg">
        <h2>Style chicken</h2>
        <p>Rs.170</p>
    </div>
  </div>

  <div class="footer">&copy; PRADEEP S 26015813</div>
</body>
</html>

menu.css
body 
{
    margin: 0;
    background-image: url("restaurant.png");
    background-size: cover;  
    color: rgb(0, 123, 255);
} 
.nav 
{  
    background-color: rgb(192, 226, 255);
    border: 5px;
    width: 100%;
    padding: 10px;
    display: flex;
    justify-content: flex-end;
    align-items: center;
}
.nav a 
{ 
    color: rgb(139, 0, 109); 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: coral; 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}
h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80px 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin:25px;
}
p 
{ 
    text-align: center; 
    font-size: 18px;
}
.menu-items
{
    display: flex;;
    justify-content: space-around;
    gap: 30px;
    margin-top: 200px;
}
.card img
{
    width: 200px; 
    height: 100px; 
    margin: 20px;   
}
.card
{
    background-color: blueviolet;
    width: 200px;
    padding: 50px;
    text-align: center;
}

admin.html

<html>
<head>
  <title>Admin</title>
  <link rel="stylesheet" href="admin.css">
</head>
<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>
<h1><i>Administration Team</i></h1>
  <div class="cards">
    <div class="card" align="center"><img src="Pradeep.jpeg" ><h3>Pradeep S</h3><p>FOUNDER</p></div>
    <div class="card" align="center"><img src="images (6).jpeg" ><h3>SHERU BHAI</h3><p>Manager</p></div>
    <div class="card" align="center"><img src="str.avif" ><h3>STR</h3><p>CEO</p></div>
    <div class="card" align="center"><img src="images (5).jpeg" ><h3>Brock Lesnar </h3><p>Executive Chef</p></div>
    <div class="card" align="center"><img src="dhoni.jpg" ><h3>MSD</h3><p>Superintendent</p></div>
  </div>
<div class="footer">&copy; PRADEEP S 26015813</div>
</body>
</html>

admin.css

body 
{
    margin: 0;
    background-image: url("restaurant.png");
    background-size: 300px; 
    background-attachment: fixed;  
    color: gold; 
}
.nav 
{ 
    background-color: rgb(192, 255, 194); 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    display: flex;
    justify-content: flex-end; 
    top: 0;
}
.nav a 
{ 
    color: darkblue; 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: rgb(80, 133, 255); 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}
h1 
{ 
    color: whitesmoke; 
    font-size: 80px; 
    margin: 80 0 0 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin: 0 0 0 25px; 
}
p 
{ 
    text-align: center; 
    font-size: 18px; 
}
.cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 30px;
    padding-bottom: 60px;
}
.card {
    background: blueviolet;
    text-align: center;
    font-size: 18px;
    border-radius: 10px;
    padding: 20px;
    width: 150px;
    border: 3px rebeccapurple;
}
.card img {
    width: 150px;
    height: 300px;
    object-fit: cover;
    border-radius: 10px;
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}

contact.html


<html>
<head>
  <title>Contact</title>
  <link rel="stylesheet" href="contact.css">
</head>
<body>
  <div class="nav">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>
  <h1>CONTACT</h1>
  <div class="info">
    <h2>Visit us at:</h2>
    <p>PM Restaurant<br>Honorouble PM office opposite,<br>Delhi</p>

    <h2>Phone:</h2>
    <p>+91 9923913490</p>

    <h2>Email ID:</h2>
    <p>pmrestaurant@gmail.com</p>
  </div>

  <div class="footer">&copy; PRADEEP S 26015813</div>
</body>
</html>

contact.css


body 
{
    margin: 0;
    background-image: url("cont.jpg");
    background-size: cover; 
    background-attachment: fixed;  
    color: rgb(0, 26, 255); 
}
.nav 
{ 
    background-color: rgb(255, 192, 192); 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    display: flex; 
    justify-content: flex-end;
    top: 0;
}
.nav a 
{ 
    color: darkblue; 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: rgb(255, 80, 80); 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}


h1 
{ 
    color: rgb(96, 63, 63); 
    font-size: 80px; 
    margin: 80 0 0 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 45px; 
    margin: 25px; 
}
p 
{ 
    text-align: center; 
    font-size: 30px; 
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}
```

## OUTPUT:
![alt text](<pradeep/masapp/static/Screenshot 2026-11-30 191203.png>)
![alt text](<pradeep/masapp/static/Screenshot 2026-11-30 193008.png>)
![alt text](<pradeep/masapp/static/Screenshot 2026-11-30 191217.png>)
![alt text](<pradeep/masapp/static/Screenshot 2026-11-30 190550.png>)
![alt text](<pradeep/masapp/static/Screenshot 2026-12-01 171249.png>)

## RESULT:
The program for designing Restaurant website using HTML and CSS is completed successfully.
