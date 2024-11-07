
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="A website about geopolitical and environmental issues around the world.">
    <title>Geopolitical & Environmental Issues</title>

    <!-- Embedded CSS -->
    <style>
        /* Reset some default styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            background-color: #f4f4f4;
            color: #333;
        }

        header {
            background-color: #333;
            color: #fff;
            padding: 10px 0;
            text-align: center;
        }

        nav ul {
            list-style: none;
            margin-top: 15px;
        }

        nav ul li {
            display: inline-block;
            margin: 0 20px;
        }

        nav ul li a {
            color: #fff;
            text-decoration: none;
            font-weight: bold;
        }

        #hero {
            background-color: #56CCF2;
            color: white;
            padding: 50px 0;
            text-align: center;
        }

        #hero h2 {
            font-size: 36px;
        }

        #hero p {
            font-size: 18px;
            margin: 20px 0;
        }

        .cta-btn {
            background-color: #FF6F61;
            color: white;
            padding: 10px 20px;
            border-radius: 5px;
            text-decoration: none;
        }

        .cta-btn:hover {
            background-color: #FF4C39;
        }

        .section {
            padding: 50px 0;
            background-color: white;
        }

        .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .text-content {
            flex: 1;
            padding-right: 20px;
        }

        .image-content {
            flex: 1;
        }

        .image-content img {
            max-width: 100%;
            border-radius: 8px;
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 20px;
        }

        #contact form {
            margin-top: 20px;
            display: grid;
            gap: 10px;
        }

        #contact label {
            font-weight: bold;
        }

        #contact input,
        #contact textarea {
            padding: 10px;
            font-size: 16px;
            width: 100%;
            border: 1px solid #ddd;
            border-radius: 5px;
        }

        #contact button {
            background-color: #FF6F61;
            color: white;
            padding: 15px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        #contact button:hover {
            background-color: #FF4C39;
        }
    </style>
</head>
<body>

    <!-- Navbar -->
    <header>
        <nav>
            <div class="logo">
                <h1>Geo & Enviro Issues</h1>
            </div>
            <ul class="nav-links">
                <li><a href="#geopolitics">Geopolitics</a></li>
                <li><a href="#climate">Climate Change</a></li>
                <li><a href="#biodiversity">Biodiversity</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="hero">
        <h2>Understanding Global Issues</h2>
        <p>Explore the pressing issues affecting geopolitics and the environment in the 21st century.</p>
        <a href="#geopolitics" class="cta-btn">Explore Now</a>
    </section>

    <!-- Geopolitics Section -->
    <section id="geopolitics" class="section">
        <div class="container">
            <div class="text-content">
                <h2>Geopolitical Issues</h2>
                <p>Geopolitical tensions around the world are increasing, affecting international relations, economies, and security. This section explores some of the major conflicts and emerging geopolitical trends.</p>
                <a href="https://www.google.com/search?q=Geopolitical+Issues" class="cta-btn" target="_blank">Learn More on Google</a>
            </div>
            <div class="image-content">
                <img src="https://assets.onecompiler.app/42xegu3gw/42xee6snd/en.webp" alt="Geopolitical Issues">
            </div>
        </div>
    </section>

    <!-- Climate Change Section -->
    <section id="climate" class="section">
        <div class="container">
            <div class="text-content">
                <h2>Climate Change</h2>
                <p>Climate change is one of the most pressing challenges facing humanity today. Rising temperatures, extreme weather events, and environmental degradation are just some of its effects.</p>
                <a href="https://www.google.com/search?q=Climate+Change" class="cta-btn" target="_blank">Learn More on Google</a>
            </div>
            <div class="image-content">
                <img src="https://assets.onecompiler.app/42xegu3gw/42xegvj4n/en1.jpeg" alt="Climate Change">
            </div>
        </div>
    </section>

    <!-- Biodiversity Section -->
    <section id="biodiversity" class="section">
        <div class="container">
            <div class="text-content">
                <h2>Biodiversity Crisis</h2>
                <p>As human activity encroaches on natural ecosystems, biodiversity is under threat. This section looks into the ongoing crisis and how species extinction is accelerating globally.</p>
                <a href="https://www.google.com/search?q=Biodiversity+Crisis" class="cta-btn" target="_blank">Learn More on Google</a>
            </div>
            <div class="image-content">
                <img src="https://assets.onecompiler.app/42xegu3gw/42xegvj4n/EN4.webp" alt="Biodiversity Crisis">
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="section">
        <div class="container">
            <h2>Get Involved</h2>
            <p>Learn how you can make a difference and be part of the solution. Whether it’s raising awareness or participating in sustainability initiatives, every action counts.</p>
            <form action="#" method="POST" id="contact-form">
                <label for="name">Name:</label>
                <input type="text" id="name" name="name" placeholder="Your Name" required>

                <label for="email">Email:</label>
                <input type="email" id="email" name="email" placeholder="Your Email" required>

                <label for="message">Message:</label>
                <textarea id="message" name="message" placeholder="Your Message" rows="4" required></textarea>

                <button type="submit" class="cta-btn">Send Message</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy;  Geopolitical & Environmental Issues.</p>
    </footer>

    <!-- Embedded JavaScript -->
    <script>
        // Example of smooth scrolling effect for internal links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth',
                    block: 'start'
                });
            });
        });
    </script>

</body>
</html>
