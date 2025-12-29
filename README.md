<think>
First, the brand is ZENVEX PERFUMES. Theme: Black and gold luxury, matte black background with gold accents, high-end, modern, minimalist UI. Smooth animations, hover effects, soft shadows. Fully mobile responsive, Android-first.


## Reviewing brand details  
- The brand is ZENVEX PERFUMES, focusing on a black and gold luxury aesthetic.
</think>```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ZENVEX PERFUMES - Luxury Fragrances for Men, Women & Unisex</title>
    <meta name="description" content="Discover ZENVEX PERFUMES, a premium luxury perfume brand offering long-lasting, high-end fragrances inspired by international designer scents. Shop our collection of men's, women's, and unisex perfumes with affordable pricing in Pakistan. Order via WhatsApp for COD.">
    <meta name="keywords" content="luxury perfumes, ZENVEX PERFUMES, men's fragrances, women's perfumes, unisex scents, premium oils, Pakistan perfumes, WhatsApp orders">
    <style>
        /* Reset and Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Arial', sans-serif;
            background-color: #000;
            color: #fff;
            line-height: 1.6;
            overflow-x: hidden;
        }
        a {
            text-decoration: none;
            color: inherit;
        }
        img {
            max-width: 100%;
            height: auto;
        }
        /* Luxury Theme: Black and Gold */
        .gold {
            color: #D4AF37;
        }
        .matte-black {
            background-color: #000;
        }
        .gold-accent {
            border: 1px solid #D4AF37;
        }
        .shadow {
            box-shadow: 0 4px 8px rgba(212, 175, 55, 0.3);
        }
        /* Animations */
        .fade-in {
            animation: fadeIn 1s ease-in;
        }
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        .hover-lift {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        .hover-lift:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 16px rgba(212, 175, 55, 0.5);
        }
        /* Hero Section */
        #hero {
            height: 100vh;
            background: linear-gradient(135deg, #000 0%, #111 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
        }
        #hero .bottle {
            width: 200px;
            height: auto;
            margin-bottom: 20px;
        }
        #hero h1 {
            font-size: 3rem;
            margin-bottom: 10px;
        }
        #hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
        }
        #hero button {
            background-color: #D4AF37;
            color: #000;
            padding: 15px 30px;
            border: none;
            font-size: 1.1rem;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        #hero button:hover {
            background-color: #B8860B;
        }
        /* Sections */
        section {
            padding: 60px 20px;
            max-width: 1200px;
            margin: 0 auto;
        }
        h2 {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 40px;
            color: #D4AF37;
        }
        /* Fragrance Collection */
        #collection {
            background-color: #111;
        }
        .filters {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            margin-bottom: 40px;
        }
        .filter-btn {
            background-color: #000;
            color: #D4AF37;
            border: 1px solid #D4AF37;
            padding: 10px 20px;
            margin: 5px;
            cursor: pointer;
            transition: all 0.3s;
        }
        .filter-btn.active, .filter-btn:hover {
            background-color: #D4AF37;
            color: #000;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
        }
        .card {
            background-color: #000;
            border: 1px solid #D4AF37;
            padding: 20px;
            text-align: center;
            transition: all 0.3s;
        }
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 16px rgba(212, 175, 55, 0.5);
        }
        .card img {
            width: 150px;
            height: auto;
            margin-bottom: 15px;
        }
        .card h3 {
            font-size: 1.2rem;
            margin-bottom: 10px;
        }
        .card .type {
            font-size: 0.9rem;
            color: #D4AF37;
            margin-bottom: 10px;
        }
        .card .notes {
            font-size: 0.8rem;
            margin-bottom: 10px;
        }
        .card .longevity {
            background-color: #D4AF37;
            color: #000;
            padding: 5px 10px;
            font-size: 0.8rem;
            margin-bottom: 10px;
        }
        .card .price {
            font-size: 1.1rem;
            margin-bottom: 15px;
        }
        .card button {
            background-color: #D4AF37;
            color: #000;
            padding: 10px 20px;
            border: none;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        .card button:hover {
            background-color: #B8860B;
        }
        /* Best Sellers */
        #bestsellers .grid {
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        }
        /* Why Choose */
        #why-choose {
            background-color: #000;
        }
        .why-list {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
        }
        .why-item {
            width: 200px;
            margin: 20px;
            text-align: center;
        }
        .why-item h4 {
            color: #D4AF37;
            margin-bottom: 10px;
        }
        /* About */
        #about {
            background-color: #111;
            text-align: center;
        }
        #about p {
            max-width: 800px;
            margin: 0 auto;
        }
        /* Reviews */
        #reviews {
            background-color: #000;
        }
        .review-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }
        .review-card {
            background-color: #111;
            padding: 20px;
            border: 1px solid #D4AF37;
        }
        .stars {
            color: #D4AF37;
            margin-bottom: 10px;
        }
        /* Floating WhatsApp */
        #whatsapp-float {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: #25D366;
            color: #fff;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            cursor: pointer;
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
            z-index: 1000;
        }
        /* Footer */
        footer {
            background-color: #111;
            text-align: center;
            padding: 20px;
        }
        footer a {
            margin: 0 10px;
        }
        /* Mobile Responsive */
        @media (max-width: 768px) {
            #hero h1 {
                font-size: 2rem;
            }
            #hero p {
                font-size: 1rem;
            }
            .grid {
                grid-template-columns: 1fr;
            }
            .filters {
                flex-direction: column;
                align-items: center;
            }
            .why-list {
                flex-direction: column;
                align-items: center;
            }
        }
    </style>
</head>
<body>
    <!-- Hero Section -->
    <section id="hero" class="fade-in">
        <div>
            <img src="https://via.placeholder.com/200x400/000/D4AF37?text=ZENVEX+Bottle" alt="ZENVEX Perfumes Luxury Bottle" class="bottle">
            <h1>ZENVEX PERFUMES – Define Your Signature Scent</h1>
            <p>Long-lasting luxury fragrances for men, women & unisex</p>
            <button onclick="document.getElementById('collection').scrollIntoView({behavior: 'smooth'})">Explore Fragrances</button>
        </div>
    </section>

    <!-- Fragrance Collection Section -->
    <section id="collection">
        <h2>Our Fragrance Collection</h2>
        <div class="filters">
            <button class="filter-btn active" data-filter="all">All</button>
            <button class="filter-btn" data-filter="men">Men</button>
            <button class="filter-btn" data-filter="women">Women</button>
            <button class="filter-btn" data-filter="unisex">Unisex</button>
            <button class="filter-btn" data-filter="oud">Oud</button>
            <button class="filter-btn" data-filter="fresh">Fresh</button>
            <button class="filter-btn" data-filter="sweet">Sweet</button>
        </div>
        <div class="grid" id="fragrance-grid">
            <!-- Example Fragrances (Add more by copying this structure) -->
            <div class="card" data-category="men" data-type="oud">
                <img src="https://via.placeholder.com/150x300/000/D4AF37?text=Aventus+Bottle" alt="Zenvex Aventus Creed Bottle">
                <h3>Zenvex Aventus Creed – Eau De Parfum (50ml)</h3>
                <div class="type">Men</div>
                <div class="notes">Top: Pineapple, Bergamot; Middle: Birch, Jasmine; Base: Musk, Oakmoss</div>
                <div class="longevity">8–10 Hours</div>
                <div class="price">₨ 1,999</div>
                <button onclick="window.open('https://wa.me/923001234567?text=Hi%20Zenvex%20Perfumes,%20I%20want%20to%20order%20Zenvex%20Aventus%20Creed', '_blank')">Buy on WhatsApp</button>
            </div>
            <div class="card" data-category="women" data-type="fresh">
                <img src="https://via.placeholder.com/150x300/000/D4AF37?text=Chanel+Bottle" alt="Zenvex Chanel No.5 Bottle">
                <h3>Zenvex Chanel No.5 – Eau De Parfum (50ml)</h3>
                <div class="type">Women</div>
                <div class="notes">Top: Aldehydes, Lemon; Middle: Rose, Jasmine; Base: Vanilla, Patchouli</div>
                <div class="longevity">8–10 Hours</div>
                <div class="price">₨ 2,199</div>
                <button onclick="window.open('https://wa.me/923001234567?text=Hi%20Zenvex%20Perfumes,%20I%20want%20to%20order%20Zenvex%20Chanel%20No.5', '_blank')">Buy on WhatsApp</button>
            </div>
            <div class="card" data-category="unisex" data-type="sweet">
                <img src="https://via.placeholder.com/150x300/000/D4AF37?text=Angel+Bottle" alt="Zenvex Angel Thierry Mugler Bottle">
                <h3>Zenvex Angel Thierry Mugler – Eau De Parfum (50ml)</h3>
                <div class="type">Unisex</div>
                <div class="notes">Top: Bergamot, Pineapple; Middle: Honey, Cocoa; Base: Vanilla, Patchouli</div>
                <div class="longevity">8–10 Hours</div>
                <div class="price">₨ 2,499</div>
                <button onclick="window.open('https://wa.me/923001234567?text=Hi%20Zenvex%20Perfumes,%20I%20want%20to%20order%20Zenvex%20Angel%20Thierry%20Mugler', '_blank')">Buy on WhatsApp</button>
            </div>
            <div class="card" data-category="men" data-type="fresh">
                <img src="https://via.placeholder.com/150x300/000/D4AF37?text=Acqua+Bottle" alt="Zenvex Acqua Di Parma Bottle">
                <h3>Zenvex Acqua Di Parma – Eau De Toilette (50ml)</h3>
                <div class="type">Men</div>
                <div class="notes">Top: Bergamot, Lemon; Middle: Lavender, Rosemary; Base: Oakmoss, Patchouli</div>
                <div class="longevity">6–8 Hours</div>
                <div class="price">₨ 1,799</div>
                <button onclick="window.open('https://wa.me/923001234567?text=Hi%20Zenvex%20Perfumes,%20I%20want%20to%20order%20Zenvex%20Acqua%20Di%20Parma', '_blank')">Buy on WhatsApp</button>
            </div>
            <div class="card" data-category="women" data-type="sweet">
                <img src="https://via.placeholder.com/150x300/000/D4AF37?text=Dior+Bottle" alt="Zenvex Dior Poison Bottle">
                <h3>Zenvex Dior Poison – Eau De Parfum (50ml)</h3>
                <div class="type">Women</div>
                <div class="notes">Top: Plum, Cinnamon; Middle: Rose, Jasmine; Base: Vanilla, Amber</div>
                <div class="longevity">8–10 Hours</div>
                <div class="price">₨ 2,299</div>
                <button onclick="window.open('https://wa.me/923001234567?text=Hi%20Zenvex%20Perfumes,%20I%20want%20to%20order%20Zenvex%20Dior%20Poison', '_blank')">Buy on WhatsApp</button>
            </div>
            <div class="card" data-category="unisex" data-type="oud">
                <img src="https://via.placeholder.com/150x300/000/D4AF37?text=Oud+Bottle" alt="Zenvex Oud Wood Bottle">
                <h3>Zenvex Oud Wood – Eau De Parfum (50ml)</h3>
                <div class="type">Unisex</div>
                <div class="notes">Top: Rose, Saffron; Middle: Oud, Sandalwood; Base: Amber, Musk</div>
                <div class="longevity">10–12 Hours</div>
                <div class="price">₨ 2,999</div>
                <button onclick="window.open('https://wa.me/923001234567?text=Hi%20Zenvex%20Perfumes,%20I%20want%20to%20order%20Zenvex%20Oud%20Wood', '_blank')">Buy on WhatsApp</button>
            </div>
            <!-- Add more cards here as needed -->
        </div>
    </section>

    <!-- Best Sellers Section -->
    <section id="bestsellers">
        <h2>Best Sellers</h2>
        <div class="grid">
            <div class="card">
                <img src="https://via.placeholder.com/150x300/000/D4AF37?text=Aventus+Bottle" alt="Zenvex Aventus Creed Bottle">
                <h3>Zenvex Aventus Creed – Eau De Parfum (50ml)</h3>
                <div class="type">Men</div>
                <div class="price">₨ 1,999</div>
                <button onclick="window.open('https://wa.me/923001234567?text=Hi%20Zenvex%20Perfumes,%20I%20want%20to%20order%20Zenvex%20Aventus%20Creed', '_blank')">Buy on WhatsApp</button>
            </div>
            <div class="card">
                <img src="https://via.placeholder.com/150x300/000/D4AF37?text=Chanel+Bottle" alt="Zenvex Chanel No.5 Bottle">
                <h3>Zenvex Chanel No.5 – Eau De Parfum (50ml)</h3>
                <div class="type">Women</div>
                <div class="price">₨ 2,199</div>
                <button onclick="window.open('https://wa.me/923001234567?text=Hi%20Zenvex%20Perfumes,%20I%20want%20to%20order%20Zenvex%20Chanel%20No.5', '_blank')">Buy on WhatsApp</button>
            </div>
            <div class="card">
                <img src="https://via.placeholder.com/150x300/000/D4AF37?text=Angel+Bottle" alt="Zenvex Angel Thierry Mugler Bottle">
                <h3>Zenvex Angel Thierry Mugler – Eau De Parfum (50ml)</h3>
                <div class="type">Unisex</div>
                <div class="price">₨ 2,499</div>
                <button onclick="window.open('https://wa.me/923001234567?text=Hi%20Zenvex%20Perfumes,%20I%20want%20to%20order%20Zenvex
