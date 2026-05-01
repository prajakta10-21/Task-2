# Task-2
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Prajakta Thete | Professional Landing Page</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Plus+Jakarta+Sans:wght@800&display=swap" rel="stylesheet">
    <style>
        /* 1. CSS RESET & VARIABLES */
        :root {
            --primary-blue: #00d2ff;
            --dark-bg: #0f172a;
            --section-alt: #1e293b;
            --white: #ffffff;
            --text-muted: #94a3b8;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--dark-bg);
            color: var(--white);
            line-height: 1.6;
        }

        /* 2. NAVIGATION BAR */
        nav {
            position: fixed;
            top: 0; width: 100%;
            display: flex; justify-content: space-between; align-items: center;
            padding: 20px 10%;
            background: rgba(15, 23, 42, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .logo { font-family: 'Plus Jakarta Sans'; font-size: 1.5rem; color: var(--primary-blue); font-weight: 800; }

        nav ul { display: flex; list-style: none; gap: 20px; }
        nav ul li a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 0.8rem;
            font-weight: 600;
            text-transform: uppercase;
            transition: 0.3s;
        }
        nav ul li a:hover { color: var(--primary-blue); }

        /* 3. HERO SECTION (Only area with the Background Image) */
        header.hero {
            height: 90vh;
            width: 100%;
            background: linear-gradient(rgba(15, 23, 42, 0.7), rgba(15, 23, 42, 0.7)), 
                        url('https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=1920&auto=format&fit=crop');
            background-size: cover;
            background-position: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 20px;
        }

        .hero h1 {
            font-family: 'Plus Jakarta Sans';
            font-size: clamp(2.5rem, 8vw, 5rem);
            margin-bottom: 10px;
        }

        .hero p {
            color: var(--primary-blue);
            text-transform: uppercase;
            letter-spacing: 5px;
            font-weight: 700;
        }

        /* 4. LAYOUT SECTIONS (Columns & Boxes) */
        section {
            padding: 100px 10%;
        }

        .section-title {
            font-size: 2.5rem;
            margin-bottom: 50px;
            text-align: center;
        }

        /* Grid Layout for "Services" or "Skills" */
        .grid-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .box {
            background: var(--section-alt);
            padding: 40px;
            border-radius: 15px;
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: transform 0.3s ease;
        }

        .box:hover {
            transform: translateY(-10px);
            border-color: var(--primary-blue);
        }

        /* 5. FOOTER */
        footer {
            background: #020617;
            padding: 60px 10%;
            text-align: center;
            color: var(--text-muted);
        }

        /* 6. BUTTONS */
        .cta-button {
            margin-top: 30px;
            background: var(--primary-blue);
            color: white;
            padding: 15px 35px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 700;
            display: inline-block;
        }

        /* 7. RESPONSIVENESS */
        @media (max-width: 768px) {
            nav ul { display: none; }
            .hero h1 { font-size: 3rem; }
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo">LANDING PAGE</div>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <header class="hero" id="home">
        <p> welcome to my website 
            Student of Mcs 1</p>
        <h1>Prajakta Thete</h1>
        <a href="tel:7775878209" class="cta-button">Call Me Now</a>
    </header>

    <section id="about">
        <h2 class="section-title">About My Work</h2>
        <div class="box">
            <p>I am a first-year Master of Computer Science student focused on building clean, user-friendly landing pages. By applying strong HTML and CSS foundations, I ensure that my designs are not only visually appealing but also technically sound, avoiding overlapping elements and ensuring perfect alignment.</p>
        </div>
    </section>

    <section id="services" style="background-color: #0a0f1e;">
        <h2 class="section-title">My Services</h2>
        <div class="grid-container">
            <div class="box">
                <h3>Web Design</h3>
                <p>Creating attractive, responsive layouts using modern CSS Flexbox and Grid systems.</p>
            </div>
            <div class="box">
                <h3>Technical Branding</h3>
                <p>Providing digital branding solutions, similar to my work with Suman Hitech Nursery.</p>
            </div>
            <div class="box">
                <h3>IT Consulting</h3>
                <p>Insights gained from professional industrial visits like ESDS Software Solutions.</p>
            </div>
        </div>
    </section>

    <footer>
        <p>&copy; 2026 Prajakta Thete | Built with Creativity and CSS</p>
    </footer>

</body>
</html>
