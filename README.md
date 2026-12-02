# Ex.07 Restaurant Website
## Date:02-12-2026
## ref no: 26019087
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
    <title>Foodie Restaurant</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background: #fff8f0;
        }

        header {
            background: #e64a19;
            color: white;
            text-align: center;
            padding: 20px;
        }

        nav {
            background: #333;
            padding: 12px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
        }

        .banner {
            text-align: center;
            padding: 35px;
            background: #ffe0b2;
        }

        .menu {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            padding: 25px;
        }

        .food {
            background: white;
            width: 220px;
            text-align: center;
            padding: 15px;
            border-radius: 12px;
            box-shadow: 0 2px 8px #ccc;
        }

        .food img {
            width: 100%;
            height: 140px;
            object-fit: cover;
            border-radius: 10px;
        }

        button {
            background: #e64a19;
            color: white;
            border: none;
            padding: 10px 18px;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background: #bf360c;
        }

        #cart {
            background: white;
            margin: 20px;
            padding: 20px;
            border-radius: 10px;
        }

        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 15px;
        }
    </style>
</head>

<body>

<header>
    <h1>🍴 Foodie Restaurant</h1>
    <p>Delicious Food, Happy Life!</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#cart">Cart</a>
</nav>

<section class="banner" id="home">
    <h2>Welcome to Foodie Restaurant</h2>
    <p>Enjoy delicious and fresh food with us!</p>
</section>

<h2 style="text-align:center;" id="menu">
    Our Food Menu
</h2>

<div class="menu">

    <div class="food">
        <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=400">
        <h3>Burger</h3>
        <p>₹120</p>
        <button onclick="addToCart('Burger',120)">
            Add to Cart
        </button>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=400">
        <h3>Pizza</h3>
        <p>₹250</p>
        <button onclick="addToCart('Pizza',250)">
            Add to Cart
        </button>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1604908176997-125f25cc6f3d?w=400">
        <h3>Biryani</h3>
        <p>₹180</p>
        <button onclick="addToCart('Biryani',180)">
            Add to Cart
        </button>
    </div>

    <div class="food">
        <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=400">
        <h3>Noodles</h3>
        <p>₹150</p>
        <button onclick="addToCart('Noodles',150)">
            Add to Cart
        </button>
    </div>

</div>

<div id="cart">
    <h2>🛒 Your Cart</h2>
    <ul id="cartItems"></ul>
    <h3>Total: ₹<span id="total">0</span></h3>
    <button onclick="placeOrder()">Place Order</button>
</div>

<footer>
    <p>© 2026 Foodie Restaurant | All Rights Reserved</p>
</footer>

<script>
    let total = 0;

    function addToCart(name, price) {
        let item = document.createElement("li");
        item.textContent = name + " - ₹" + price;

        document.getElementById("cartItems")
            .appendChild(item);

        total += price;

        document.getElementById("total")
            .textContent = total;
    }

    function placeOrder() {
        if (total === 0) {
            alert("Please add food to your cart!");
        } else {
            alert("Your order placed successfully!");
            document.getElementById("cartItems").innerHTML = "";
            total = 0;
            document.getElementById("total").textContent = total;
        }
    }
</script>

</body>
</html>
```
## OUTPUT:
<img width="1010" height="592" alt="Screenshot 2026-12-02 182126" src="https://github.com/user-attachments/assets/c5495ef9-d7a2-4ca8-8597-abd7011292d4" />



## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
