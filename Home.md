Welcome to the koh-i-noor wiki!
index.html<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Koh-i-Noor | Koh-i-Noor Furniture</title>
    <style>
        /* --- CSS STYLES --- */
        :root {
            --primary-color: #2c3e50;
            --accent-color: #c0392b;
            --bg-light: #f4f4f4;
            --white: #ffffff;
            --text-dark: #333;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.6;
        }

        /* Header */
        header {
            background-color: var(--white);
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--primary-color);
            text-decoration: none;
        }

        .nav-links {
            list-style: none;
            display: flex;
            gap: 20px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 500;
            transition: 0.3s;
        }

        .nav-links a:hover {
            color: var(--accent-color);
        }

        .cart-icon {
            cursor: pointer;
            position: relative;
        }

        .cart-count {
            background: var(--accent-color);
            color: white;
            border-radius: 50%;
            padding: 2px 6px;
            font-size: 0.7rem;
            position: absolute;
            top: -8px;
            right: -8px;
        }

        /* Hero Section */
        .hero {
            height: 80vh;
            background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), url('https://images.unsplash.com/photo-1586023492125-27b2c045efd7?ixlib=rb-4.0.3&auto=format&fit=crop&w=1600&q=80');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: var(--white);
            margin-top: 60px;
        }

        .hero-content h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .btn {
            display: inline-block;
            padding: 10px 30px;
            background-color: var(--accent-color);
            color: var(--white);
            text-decoration: none;
            border-radius: 5px;
            transition: 0.3s;
            border: none;
            cursor: pointer;
            font-size: 1rem;
        }

        .btn:hover {
            background-color: #a93226;
        }

        /* Products Section */
        .products {
            padding: 4rem 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            color: var(--primary-color);
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .product-card {
            background: var(--white);
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .product-card:hover {
            transform: translateY(-5px);
        }

        .product-image {
            width: 100%;
            height: 250px;
            object-fit: cover;
        }

        .product-info {
            padding: 1.5rem;
            text-align: center;
        }

        .product-title {
            font-size: 1.1rem;
            margin-bottom: 0.5rem;
            color: var(--primary-color);
        }

        .product-price {
            color: var(--accent-color);
            font-weight: bold;
            font-size: 1.2rem;
            margin-bottom: 1rem;
        }

        /* Features Section */
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            padding: 4rem 5%;
            background-color: var(--white);
            text-align: center;
        }

        .feature-item h3 {
            margin-bottom: 10px;
            color: var(--primary-color);
        }

        /* Footer */
        footer {
            background-color: var(--primary-color);
            color: var(--white);
            padding: 2rem 5%;
            text-align: center;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero-content h1 { font-size: 2rem; }
            .nav-links { display: none; } /* Simple hide for mobile demo */
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <nav class="navbar">
            <a href="#" class="logo">Koh-i-Noor</a>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#shop">Shop</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <div class="cart-icon" onclick="alert('Cart clicked!')">
                🛒 <span class="cart-count" id="cart-count">0</span>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h1>Koh-i-Noor Furniture </h1>
            <p>Discover comfort and style for your home.</p>
            <br>
            <a href="#shop" class="btn">Shop Now</a>
        </div>
    </section>

    <!-- Features -->
    <section class="features">
        <div class="feature-item">
            <h3>Free Shipping</h3>
            <p>On all orders over $500</p>
        </div>
        <div class="feature-item">
            <h3>Secure Payment</h3>
            <p>100% secure payment</p>
        </div>
        <div class="feature-item">
            <h3>30-Day Returns</h3>
            <p>Money back guarantee</p>
        </div>
    </section>

    <!-- Products -->
    <section class="products" id="shop">
        <h2 class="section-title">Featured Collection</h2>
        <div class="product-grid">
            <!-- Product 1 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1555041469-a586c61ea9bc?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Sofa" class="product-image">
                <div class="product-info">
                    <h3 class="product-title">Green Velvet Sofa</h3>
                    <p class="product-price">$899.00</p>
                    <button class="btn" onclick="addToCart()">Add to Cart</button>
                </div>
            </div>
            <!-- Product 2 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1530018607912-eff2daa1bac4?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Chair" class="product-image">
                <div class="product-info">
                    <h3 class="product-title">Modern Armchair</h3>
                    <p class="product-price">$349.00</p>
                    <button class="btn" onclick="addToCart()">Add to Cart</button>
                </div>
            </div>
            <!-- Product 3 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1533090481720-856c6e3c1fdc?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Table" class="product-image">
                <div class="product-info">
                    <h3 class="product-title">Oak Coffee Table</h3>
                    <p class="product-price">$249.00</p>
                    <button class="btn" onclick="addToCart()">Add to Cart</button>
                </div>
            </div>
            <!-- Product 4 -->
            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1592078615290-033ee584e267?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Lamp" class="product-image">
                <div class="product-info">
                    <h3 class="product-title">Nordic Floor Lamp</h3>
                    <p class="product-price">$120.00</p>
                    <button class="btn" onclick="addToCart()">Add to Cart</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <p>&copy; 2023 Koh-i-Noor  Furniture. All rights reserved.</p>
        <p>College road Ameer Chowk, Lahore, Pakistan</p>
    </footer>

    <!-- JavaScript -->
    <script>
        let count = 0;
        const cartCountElement = document.getElementById('cart-count');

        function addToCart() {
            count++;
            cartCountElement.innerText = count;
            alert("Item added to cart!");
        }
    </script>
</body>
</html>