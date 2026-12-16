# Ex.05 Restaurant Website
## Date:27/11/2026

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
Publish the website in the given URL.

## PROGRAM:
```

<!DOCTYPE html>
<html>
<head>
    <title>Foodie's Restaurant</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #fff8f0;
        }

        header {
            background-color: #8b0000;
            color: white;
            text-align: center;
            padding: 20px;
        }

        nav {
            background-color: #333;
            text-align: center;
            padding: 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
        }

        .home {
            text-align: center;
            padding: 40px;
        }

        h2 {
            color: #8b0000;
        }

        .menu {
            display: flex;
            justify-content: center;
            gap: 20px;
            padding: 20px;
            flex-wrap: wrap;
        }

        .item {
            background: white;
            padding: 20px;
            width: 200px;
            text-align: center;
            border-radius: 10px;
            box-shadow: 0 0 10px #ccc;
        }

        .item img {
            width: 180px;
            height: 130px;
            border-radius: 10px;
        }

        footer {
            background-color: #8b0000;
            color: white;
            text-align: center;
            padding: 15px;
        }
    </style>
</head>

<body>

<header>
    <h1>Foodie's Restaurant</h1>
    <p>Delicious Food, Happy Moments!</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
</nav>

<section class="home" id="home">
    <h2>Welcome to Foodie's Restaurant</h2>
    <p>Enjoy delicious and fresh food with your family and friends.</p>
</section>

<section id="menu">
    <h2 style="text-align:center;">Our Food Menu</h2>

    <div class="menu">

        <div class="item">
            <img src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002?w=400" alt="Pizza">
            <h3>Pizza</h3>
            <p>Price: ₹199</p>
        </div>

        <div class="item">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=400" alt="Burger">
            <h3>Burger</h3>
            <p>Price: ₹149</p>
        </div>

        <div class="item">
            <img src="https://images.unsplash.com/photo-1555126634-323283e090fa?w=400" alt="Noodles">
            <h3>Noodles</h3>
            <p>Price: ₹129</p>
        </div>

    </div>
</section>

<section class="home" id="services">
    <h2>Our Services</h2>
    <p>Dine-In | Takeaway | Home Delivery</p>
</section>

<footer id="contact">
    <h3>Contact Us</h3>
    <p>Email: foodies@gmail.com</p>
    <p>Phone: 9876543210</p>
    <p>© 2026 Foodie's Restaurant</p>
</footer>

</body>
</html>
```


## OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f443e5c1-2003-491d-b453-dd5d1cc98958" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
