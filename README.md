# website-Restaurant
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Foodie Heaven – Premium Restaurant in Dhaka</title>

    <meta name="description" content="Foodie Heaven - Premium restaurant in Dhaka offering burgers, drinks & main course. Book your table today.">
    <meta name="keywords" content="restaurant in dhaka, best food, burger restaurant, foodie heaven">
    <meta name="author" content="Foodie Heaven">

    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">

    <style>
        :root {
            --primary-color: #e76f51;
            --secondary-color: #264653;
            --accent-color: #2a9d8f;
            --light-bg: #f8f9fa;
        }

        html { scroll-behavior: smooth; }
        body { margin: 0; font-family: 'Poppins', sans-serif; background: var(--light-bg); color: #333; overflow-x: hidden; }

        nav { background: var(--secondary-color); padding: 15px 20px; display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; z-index: 1000; }
        nav .logo { color: white; font-weight: 700; font-size: 22px; }
        .nav-links { list-style: none; display: flex; margin: 0; }
        .nav-links a { color: white; margin: 0 15px; text-decoration: none; font-weight: 500; transition: 0.3s; }
        .nav-links a:hover { color: var(--primary-color); }
        .hamburger { display: none; cursor: pointer; color: white; font-size: 24px; }

        header { background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?auto=format&fit=crop&w=1350&q=80'); background-size: cover; background-position: center; color: white; text-align: center; padding: 150px 20px; }
        header h1 { font-size: 56px; margin-bottom: 10px; }
        header button { padding: 12px 35px; font-size: 18px; border: none; background: var(--primary-color); color: white; cursor: pointer; border-radius: 50px; transition: 0.3s; }
        header button:hover { background: #d65d40; transform: scale(1.05); }

        section { padding: 80px 20px; max-width: 1200px; margin: auto; }
        .filter-buttons { text-align: center; margin-bottom: 40px; }
        .filter-btn { padding: 10px 25px; margin: 5px; border: 2px solid var(--primary-color); background: transparent; cursor: pointer; border-radius: 20px; font-weight: 500; transition: 0.3s; }
        .filter-btn.active { background: var(--primary-color); color: white; }
        
        .menu-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 25px; }
        .card { background: white; border-radius: 15px; overflow: hidden; box-shadow: 0 10px 30px rgba(0,0,0,0.08); transition: 0.3s; }
        .card:hover { transform: translateY(-10px); }
        .card img { width: 100%; height: 200px; object-fit: cover; }
        .card-info { padding: 20px; }
        .price { color: var(--primary-color); font-weight: 700; font-size: 18px; border-bottom: 1px dashed transparent; display: inline-block; }
        .price:focus { outline: none; border-bottom: 1px dashed var(--primary-color); }

        .contact-container { display: grid; grid-template-columns: 1fr 1fr; gap: 40px; }
        input, textarea { width: 100%; padding: 12px; margin-bottom: 15px; border: 1px solid #ddd; border-radius: 5px; box-sizing: border-box; font-family: inherit; }
        button.submit { background: var(--accent-color); color: white; border: none; padding: 15px 30px; cursor: pointer; border-radius: 5px; width: 100%; font-size: 16px; transition: 0.3s; }
        button.submit:hover { opacity: 0.9; }

        footer { background: var(--secondary-color); color: white; text-align: center; padding: 30px; margin-top: 50px; }

        @media (max-width: 768px) {
            .hamburger { display: block; }
            .nav-links { display: none; position: absolute; top: 60px; left: 0; width: 100%; background: var(--secondary-color); flex-direction: column; text-align: center; padding: 20px 0; }
            .nav-links.active { display: flex; }
            .nav-links a { margin: 10px 0; display: block; }
            .contact-container { grid-template-columns: 1fr; }
            header h1 { font-size: 36px; }
        }

        .whatsapp-float { position: fixed; bottom: 20px; right: 20px; background: #25d366; color: #fff; width: 55px; height: 55px; border-radius: 50%; text-align: center; font-size: 30px; line-height: 55px; z-index: 1000; box-shadow: 0 5px 15px rgba(0,0,0,0.3); transition: 0.3s; }
        .whatsapp-float:hover { transform: scale(1.1); background: #1ebe5d; }
    </style>
</head>
<body>

<nav>
    <div class="logo">FOODIE HEAVEN</div>
    <div class="hamburger" onclick="toggleMenu()"><i class="fas fa-bars"></i></div>
    <div class="nav-links" id="navLinks">
        <a href="#home" onclick="toggleMenu()">Home</a>
        <a href="#menu" onclick="toggleMenu()">Menu</a>
        <a href="#about" onclick="toggleMenu()">About</a>
        <a href="#contact" onclick="toggleMenu()">Contact</a>
    </div>
</nav>

<header id="home">
    <div data-aos="fade-up">
        <h1>Foodie Heaven – Premium Restaurant in Dhaka</h1>
        <p>Experience world-class cuisine in a cozy atmosphere.</p>
        <button onclick="location.href='#contact'">Book A Table</button>
    </div>
</header>

<section id="menu">
    <h2 style="text-align: center;" data-aos="fade-down">Explore Our Menu</h2>
    <div class="filter-buttons" data-aos="fade-up">
        <button class="filter-btn active" onclick="filterMenu('all', event)">All</button>
        <button class="filter-btn" onclick="filterMenu('main', event)">Main Course</button>
        <button class="filter-btn" onclick="filterMenu('burger', event)">Burgers</button>
        <button class="filter-btn" onclick="filterMenu('drinks', event)">Drinks</button>
    </div>

    <div class="menu-grid">
        <div class="card" data-category="main" data-aos="zoom-in">
            <img src="https://images.unsplash.com/photo-1525755662778-989d0524087e" alt="Pasta Primavera">
            <div class="card-info">
                <h3>Pasta Primavera</h3>
                <p>Fresh veggies and creamy sauce.</p>
                <p class="price" contenteditable="true" id="p1">$15.00</p>
            </div>
        </div>
        <div class="card" data-category="burger" data-aos="zoom-in">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd" alt="Classic Beef Burger">
            <div class="card-info">
                <h3>Classic Beef Burger</h3>
                <p>Juicy patty with secret sauce.</p>
                <p class="price" contenteditable="true" id="p2">$12.00</p>
            </div>
        </div>
        <div class="card" data-category="main" data-aos="zoom-in">
            <img src="https://images.unsplash.com/photo-1553621042-f6e147245754" alt="Grilled Chicken">
            <div class="card-info">
                <h3>Grilled Chicken</h3>
                <p>Herb-marinated tender chicken.</p>
                <p class="price" contenteditable="true" id="p3">$18.00</p>
            </div>
        </div>
        <div class="card" data-category="drinks" data-aos="zoom-in">
            <img src="https://images.unsplash.com/photo-1544145945-f904253d0c7b" alt="Iced Caramel Latte">
            <div class="card-info">
                <h3>Iced Caramel Latte</h3>
                <p>Perfectly brewed with love.</p>
                <p class="price" contenteditable="true" id="p4">$5.50</p>
            </div>
        </div>
        <div class="card" data-category="burger" data-aos="zoom-in">
            <img src="https://images.unsplash.com/photo-1550547660-d9450f859349" alt="Zinger Deluxe">
            <div class="card-info">
                <h3>Zinger Deluxe</h3>
                <p>Crispy chicken with spicy mayo.</p>
                <p class="price" contenteditable="true" id="p5">$14.00</p>
            </div>
        </div>
        <div class="card" data-category="drinks" data-aos="zoom-in">
            <img src="https://images.unsplash.com/photo-1513558161293-cdaf765ed2fd" alt="Tropical Mojito">
            <div class="card-info">
                <h3>Tropical Mojito</h3>
                <p>Refreshing mint and lime burst.</p>
                <p class="price" contenteditable="true" id="p6">$7.00</p>
            </div>
        </div>
    </div>
</section>

<section id="about" style="background: white;">
    <div class="contact-container">
        <div data-aos="fade-right">
            <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4" style="width: 100%; border-radius: 15px;" alt="Restaurant Interior">
        </div>
        <div data-aos="fade-left">
            <h2>Our Story</h2>
            <p>Founded in 2020, we bring the finest ingredients from local farms to your table. Our mission is to provide an unforgettable dining experience.</p>
            <h3>Visit Us</h3>
            <p><i class="fas fa-map-marker-alt"></i> Banani, Road 11, Dhaka, Bangladesh</p>
            <p><i class="fas fa-phone"></i> +880 1234 567 890</p>
            <p><i class="fas fa-envelope"></i> info@foodieheaven.com</p>

            <div style="width: 100%; margin-top: 15px;">
                <iframe width="100%" height="250" frameborder="0" scrolling="no" marginheight="0" marginwidth="0" style="border-radius: 12px;" src="https://maps.google.com/maps?width=100%25&amp;height=250&amp;hl=en&amp;q=Banani%20Road%2011,%20Dhaka+(Foodie%20Heaven)&amp;t=&amp;z=14&amp;ie=UTF8&amp;iwloc=B&amp;output=embed"></iframe>
            </div>
        </div>
    </div>
</section>

<section id="contact">
    <h2 style="text-align: center;" data-aos="fade-up">Get In Touch</h2>
    <div class="contact-container" data-aos="fade-up">
        <div style="background: var(--secondary-color); color: white; padding: 30px; border-radius: 15px;">
            <h3>Reservation Policy</h3>
            <p>Please book at least 2 hours in advance to ensure your table is ready.</p>
            <p>For parties larger than 10, call us directly.</p>
        </div>
        <form action="https://formspree.io/f/your-id-here" method="POST">
            <input type="text" name="name" placeholder="Your Name" required>
            <input type="email" name="_replyto" placeholder="Your Email" required>
            <textarea name="message" rows="5" placeholder="Your Message"></textarea>
            <button type="submit" class="submit">Send Message</button>
        </form>
    </div>
</section>

<a href="https://wa.me/8801234567890" target="_blank" class="whatsapp-float">
    <i class="fab fa-whatsapp"></i>
</a>

<footer>
    <p>© <span id="year"></span> Foodie Heaven | All Rights Reserved</p>
</footer>

<script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
<script>
    AOS.init({ duration: 1000, once: true });

    document.getElementById('year').innerText = new Date().getFullYear();

    function toggleMenu() {
        if(window.innerWidth <= 768) {
            document.getElementById('navLinks').classList.toggle('active');
        }
    }

    function filterMenu(category, event) {
        const cards = document.querySelectorAll('.card');
        const buttons = document.querySelectorAll('.filter-btn');
        
        buttons.forEach(btn => btn.classList.remove('active'));
        event.target.classList.add('active');

        cards.forEach(card => {
            if (category === 'all' || card.getAttribute('data-category') === category) {
                card.style.display = 'block';
            } else {
                card.style.display = 'none';
            }
        });
    }

    document.querySelectorAll('.price').forEach((priceElement) => {
        const id = priceElement.id;
        const savedPrice = localStorage.getItem('price_' + id);
        
        if (savedPrice) priceElement.innerText = savedPrice;

        priceElement.addEventListener('blur', () => {
            localStorage.setItem('price_' + id, priceElement.innerText);
        });
    });
</script>

</body>
</html>
