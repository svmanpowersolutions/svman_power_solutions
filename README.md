# svman_power_solutions
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sri Venkateswara Manpower Services</title>
    <style>
        /* Global Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #f8f9fa;
            color: #333;
            line-height: 1.6;
        }
        a {
            text-decoration: none;
            color: inherit;
        }

        /* Header & Navigation */
        header {
            background-color: #0f2027;
            color: #fff;
            padding: 20px 10%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        .logo {
            font-size: 22px;
            font-weight: bold;
            letter-spacing: 1px;
            color: #f39c12;
        }
        nav ul {
            display: flex;
            list-style: none;
        }
        nav ul li {
            margin-left: 20px;
        }
        nav ul li a:hover {
            color: #f39c12;
            transition: 0.3s;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(15, 32, 39, 0.8), rgba(32, 58, 67, 0.8)), url('https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format&fit=crop&w=1500&q=80') no-repeat center center/cover;
            height: 70vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: #fff;
            padding: 0 20px;
        }
        .hero h1 {
            font-size: 48px;
            margin-bottom: 15px;
            text-transform: uppercase;
        }
        .hero p {
            font-size: 20px;
            margin-bottom: 30px;
            max-width: 600px;
        }
        .btn {
            background-color: #f39c12;
            color: #fff;
            padding: 12px 30px;
            font-size: 18px;
            border-radius: 5px;
            font-weight: bold;
            transition: 0.3s;
        }
        .btn:hover {
            background-color: #e67e22;
        }

        /* Container & Grid Sections */
        .section {
            padding: 60px 10%;
            text-align: center;
        }
        .section h2 {
            font-size: 32px;
            margin-bottom: 15px;
            color: #0f2027;
            position: relative;
        }
        .section h2::after {
            content: '';
            width: 60px;
            height: 4px;
            background-color: #f39c12;
            display: block;
            margin: 10px auto 0 auto;
        }
        .section p.subtitle {
            margin-bottom: 40px;
            color: #777;
        }

        /* Services Grid */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }
        .card {
            background: #fff;
            padding: 30px 20px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            transition: 0.3s;
        }
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(0,0,0,0.1);
        }
        .card h3 {
            margin-bottom: 15px;
            color: #203a43;
        }

        /* Contact Details */
        .contact-info {
            background-color: #fff;
            max-width: 600px;
            margin: 0 auto;
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }
        .contact-info p {
            margin-bottom: 15px;
            font-size: 18px;
        }
        .contact-info strong {
            color: #0f2027;
        }

        /* Footer */
        footer {
            background-color: #0f2027;
            color: #aaa;
            text-align: center;
            padding: 20px;
            font-size: 14px;
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <div class="logo">SV Manpower</div>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <h1>Sri Venkateswara Manpower Services</h1>
        <p>Your Trusted Partner for Comprehensive Staffing, Recruitment, and Outsourcing Solutions.</p>
        <a href="#contact" class="btn">Get In Touch</a>
    </section>

    <!-- About Section -->
    <section class="section" id="about">
        <h2>About Us</h2>
        <p class="subtitle">Connecting Top Talent with Leading Enterprises</p>
        <p style="max-width: 800px; margin: 0 auto; color: #555;">
            Sri Venkateswara Manpower Services is a premier workforce solution agency dedicated to fulfilling the staffing constraints of various industries. From skilled corporate professionals and hospitality specialists to industrial contract labor, we provide end-to-end recruitment pipelines tailored to support your operational scale. 
        </p>
    </section>

    <!-- Services Section -->
    <section class="section" id="services" style="background-color: #f1f2f6;">
        <h2>Our Services</h2>
        <p class="subtitle">Customized Workforce Management Solutions</p>
        <div class="services-grid">
            <div class="card">
                <h3>Industrial Contract Labor</h3>
                <p>Reliable unskilled, semi-skilled, and highly skilled workforce solutions for factories, construction, and warehouses.</p>
            </div>
            <div class="card">
                <h3>Corporate Recruitment</h3>
                <p>Sourcing and placing executive, administrative, and technical talent to streamline your company infrastructure.</p>
            </div>
            <div class="card">
                <h3>Hospitality Staffing</h3>
                <p>Providing trained Stewards, Waiters, Housekeepers, and event support staff for star hotels and commercial centers.</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="section" id="contact">
        <h2>Contact Us</h2>
        <p class="subtitle">Let us help build your perfect team</p>
        <div class="contact-info">
            <p><strong>Registered Corporate Office:</strong></p>
            <p>1-63, BC Colony, Govindavaram Village,<br>Yerpedu Mandal, Tirupati District,<br>Andhra Pradesh — 517526</p>
            <hr style="margin: 20px 0; border: 0; border-top: 1px solid #eee;">
            <p><strong>Business Inquiry:</strong> support@svmanpower.io</p>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Sri Venkateswara Manpower Services Private Limited. All Rights Reserved.</p>
    </footer>

</body>
</html>
