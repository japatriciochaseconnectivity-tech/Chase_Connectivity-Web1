<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chase Connectivity | Enterprise Telecom Solutions</title>
    <style>
        /* Modern Reset & Corporate Color Palette based on image */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --navy-dark: #000c24;
            --blue-main: #0a1e33;
            --gold-bright: #ffbd14;
            --gold-dark: #f0a500;
            --text-light: #ffffff;
            --text-dark: #000c24;
        }

        body {
            color: var(--text-dark);
            background-color: #f8fafc;
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Navigation */
        header {
            background: rgba(0, 12, 36, 0.95);
            backdrop-filter: blur(10px);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            border-bottom: 2px solid var(--gold-bright);
        }

        .navbar {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 20px;
        }

        .logo-container img {
            height: 50px;
            object-fit: contain;
        }

        .nav-right-container {
            display: flex;
            align-items: center;
            gap: 30px;
        }

        .nav-links {
            list-style: none;
            display: flex;
            gap: 25px;
            align-items: center;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-light);
            font-weight: 600;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--gold-bright);
        }

        /* Social Icons & PDF Styling */
        .social-icons-group {
            display: flex;
            align-items: center;
            gap: 15px;
            border-left: 1px solid rgba(255,255,255,0.2);
            padding-left: 20px;
        }

        .icon-link {
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.2s ease, fill 0.3s ease;
        }

        .icon-link svg {
            width: 22px;
            height: 22px;
            fill: var(--text-light);
        }

        .icon-link:hover {
            transform: translateY(-2px);
        }
        
        .icon-link.fb:hover svg { fill: #1877F2; }
        .icon-link.yt:hover svg { fill: #FF0000; }
        .icon-link.pdf:hover svg { fill: var(--gold-bright); }

        /* Hero Section with Custom Wave Background Integration */
        .hero {
            position: relative;
            background: linear-gradient(180deg, var(--navy-dark) 0%, var(--blue-main) 70%);
            color: var(--text-light);
            padding: 180px 20px 180px;
            text-align: center;
            overflow: hidden;
        }

        /* Abstract dynamic vector lines simulation using CSS lines */
        .hero-waves {
            position: absolute;
            top: 20%;
            left: -10%;
            width: 120%;
            height: 60%;
            background: opacity 0.1;
            background-image: radial-gradient(rgba(255,255,255,0.15) 1px, transparent 0);
            background-size: 24px 24px;
            transform: skewY(-4deg);
            pointer-events: none;
        }

        .hero-content {
            max-width: 850px;
            margin: 0 auto;
            position: relative;
            z-index: 10;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 25px;
            line-height: 1.2;
            font-weight: 800;
        }

        .hero h1 span {
            color: var(--gold-bright);
            text-shadow: 0 2px 10px rgba(240, 165, 0, 0.3);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 40px;
            opacity: 0.9;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }

        /* Button Styling matching the Gold Accent */
        .btn {
            display: inline-block;
            background: linear-gradient(135deg, var(--gold-bright) 0%, var(--gold-dark) 100%);
            color: var(--navy-dark);
            padding: 15px 35px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 700;
            box-shadow: 0 5px 15px rgba(255, 189, 20, 0.4);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(255, 189, 20, 0.6);
        }

        /* The Gold/Yellow Wave Curve Transition from your image */
        .wave-container {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            overflow: hidden;
            line-height: 0;
            transform: rotate(180deg);
        }

        .wave-container svg {
            position: relative;
            display: block;
            width: calc(140% + 1.3px);
            height: 110px;
        }

        .wave-container .shape-fill {
            fill: var(--gold-bright);
        }

        /* Services Section */
        .services {
            background: linear-gradient(180deg, var(--gold-bright) 0%, #fffde6 120px, #ffffff 100%);
            padding: 120px 20px 80px;
            position: relative;
        }

        .section-title {
            text-align: center;
            font-size: 2.8rem;
            margin-bottom: 60px;
            color: var(--navy-dark);
            font-weight: 700;
        }

        .services-grid {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 40px;
        }

        .service-card {
            background: #ffffff;
            padding: 40px 35px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 12, 36, 0.05);
            border-bottom: 5px solid var(--blue-main);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 35px rgba(0, 31, 190, 0.15);
        }

        .service-card h3 {
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: var(--blue-main);
        }

        /* Document Library Section */
        .resources-section {
            background: #ffffff;
            padding: 80px 20px;
            border-top: 1px solid #e2e8f0;
            border-bottom: 1px solid #e2e8f0;
        }

        .resources-container {
            max-width: 1200px;
            margin: 0 auto;
            text-align: center;
        }

        .pdf-grid {
            display: flex;
            justify-content: center;
            gap: 30px;
            flex-wrap: wrap;
            margin-top: 40px;
        }

        .pdf-card {
            background: #f8fafc;
            border: 2px dashed #cbd5e1;
            padding: 30px;
            border-radius: 12px;
            width: 280px;
            text-align: center;
            text-decoration: none;
            color: var(--text-dark);
            transition: all 0.3s ease;
        }

        .pdf-card:hover {
            border-color: #ef4444;
            background: #fff5f5;
            transform: translateY(-5px);
        }

        .pdf-card svg {
            width: 50px;
            height: 50px;
            fill: #ef4444;
            margin-bottom: 15px;
        }

        .pdf-card h4 {
            font-size: 1.1rem;
            margin-bottom: 8px;
            color: var(--navy-dark);
        }

        .pdf-card p {
            font-size: 0.85rem;
            color: #64748b;
        }

        /* Infrastructure Capacity Section */
        .infrastructure {
            background: var(--navy-dark);
            color: var(--text-light);
            padding: 100px 20px;
            position: relative;
        }

        .infra-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 60px;
        }

        .infra-text {
            flex: 1;
            min-width: 300px;
        }

        .infra-text h2 {
            font-size: 2.5rem;
            margin-bottom: 25px;
            color: var(--gold-bright);
        }

        .infra-stats {
            flex: 1;
            min-width: 300px;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
        }

        .stat-box {
            background: rgba(255, 255, 255, 0.05);
            padding: 35px;
            border-radius: 12px;
            text-align: center;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .stat-box h4 {
            font-size: 3rem;
            color: var(--gold-bright);
            margin-bottom: 10px;
        }

        /* Contact Section */
        .contact {
            padding: 100px 20px;
            max-width: 650px;
            margin: 0 auto;
            text-align: center;
        }

        .contact h2 {
            font-size: 2.5rem;
            color: var(--navy-dark);
            margin-bottom: 15px;
        }

        .contact form {
            margin-top: 40px;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .contact input, .contact textarea {
            padding: 18px;
            border: 2px solid #e2e8f0;
            border-radius: 8px;
            font-size: 1rem;
            outline: none;
            transition: border-color 0.3s ease;
        }

        .contact input:focus, .contact textarea:focus {
            border-color: var(--blue-main);
        }

        /* Footer */
        footer {
            background: #000614;
            color: rgba(255, 255, 255, 0.6);
            padding: 40px 20px;
            text-align: center;
            font-size: 0.95rem;
            border-top: 1px solid rgba(255,255,255,0.1);
        }

        .footer-socials {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 15px;
        }

        .footer-socials svg {
            fill: rgba(255,255,255,0.4);
            width: 20px;
            height: 20px;
            transition: fill 0.3s ease;
        }

        .footer-socials a:hover svg {
            fill: var(--gold-bright);
        }

        /* Responsive Breakpoints */
        @media (max-width: 768px) {
            .nav-right-container { display: none; }
            .hero h1 { font-size: 2.4rem; }
            .hero p { font-size: 1.1rem; }
            .infra-stats { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <header>
        <div class="navbar">
            <div class="logo-container">
                <img src="https://lh3.googleusercontent.com/d/1C8iXPdVlY9IJhqnUV4D-hUWU_UEj4gSL" alt="Chase Connectivity Logo" onerror="this.onerror=null; this.src='https://via.placeholder.com/220x50/000c24/ffffff?text=Chase+Connectivity';">
            </div>
            <div class="nav-right-container">
                <ul class="nav-links">
                    <li><a href="#services">Services</a></li>
                    <li><a href="#downloads">Resources</a></li>
                    <li><a href="#infrastructure">Infrastructure</a></li>
                    <li><a href="#contact">Contact Support</a></li>
                </ul>
                <div class="social-icons-group">
                    <a href="https://facebook.com" target="_blank" class="icon-link fb" title="Facebook">
                        <svg viewBox="0 0 24 24"><path d="M9 8H7v3h2v9h3v-9h2.72l.42-3H12V6.5a1 1 0 011-1h2.5V2H13A4.5 4.5 0 008.5 6.5V8H9z"/></svg>
                    </a>
                    <a href="https://youtube.com" target="_blank" class="icon-link yt" title="YouTube">
                        <svg viewBox="0 0 24 24"><path d="M23.498 6.163a3.003 3.003 0 00-2.11-2.11C19.517 3.545 12 3.545 12 3.545s-7.517 0-9.388.508a3.003 3.003 0 00-2.11 2.11C0 8.033 0 12 0 12s0 3.967.502 5.837a3.003 3.003 0 002.11 2.11c1.871.508 9.388.508 9.388.508s7.517 0 9.388-.508a3.003 3.003 0 002.11-2.11C24 15.967 24 12 24 12s0-3.967-.502-5.837zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>
                    </a>
                    <a href="#downloads" class="icon-link pdf" title="Documents Library">
                        <svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8l-6-6zm2 16H8v-2h8v2zm0-4H8v-2h8v2zm-3-5V3.5L18.5 9H13z"/></svg>
                    </a>
                </div>
            </div>
        </div>
    </header>

    <section class="hero">
        <div class="hero-waves"></div>
        <div class="hero-content">
            <h1>High-Speed Infrastructure <span>Engineered for Reliability</span></h1>
            <p>Providing robust point-to-point connections, premium dark fiber deployment, and carrier-grade IP Transit tailored for modern enterprises.</p>
            <a href="#contact" class="btn">Connect With Us</a>
        </div>

        <div class="wave-container">
            <svg data-name="Layer 1" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 120" preserveAspectRatio="none">
                <path d="M985.66,92.83C906.67,72,823.78,31,743.84,14.19c-82.26-17.34-168.06-16.33-250.45.39-57.84,11.73-114,31.07-172,41.86A600.21,600.21,0,0,1,0,27.35V120H1200V95.8C1132.19,118.92,1055.71,111.31,985.66,92.83Z" class="shape-fill"></path>
            </svg>
        </div>
    </section>

    <section id="services" class="services">
        <h2 class="section-title">Our Enterprise Solutions</h2>
        <div class="services-grid">
            <div class="service-card">
                <h3>Fiber Optic Deployment</h3>
                <p>End-to-end civil works, customized municipal path clearing, and precise multi-core optical fiber layouts designed for future expansions.</p>
            </div>
            <div class="service-card">
                <h3>High-Capacity Backhaul</h3>
                <p>Dedicated high-speed loop systems and point-to-point transport networks that link major regional hubs safely with minimal hops.</p>
            </div>
            <div class="service-card">
                <h3>Resilient Peering & IP</h3>
                <p>Strategic BGP route handling and multi-homed upstream paths ensuring that service disruptions are prevented automatically.</p>
            </div>
        </div>
    </section>

    <section id="downloads" class="resources-section">
        <div class="resources-container">
            <h2 class="section-title" style="margin-bottom: 15px;">Document & Resources Hub</h2>
            <p style="color: #64748b; max-width: 600px; margin: 0 auto;">Download our official documentation, service matrix, and structural guidelines below.</p>
            
            <div class="pdf-grid">
                <a href="https://drive.google.com/file/d/1RX2LEZyU-t8GSCdD9bpiJ_XoWj3xq8Ol/view?usp=drive_link" target="_blank" class="pdf-card">
                    <svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8l-6-6zm2 16H8v-2h8v2zm0-4H8v-2h8v2zm-3-5V3.5L18.5 9H13z"/></svg>
                    <h4>Company Profile.pdf</h4>
                    <p>Click to view capacity map and corporate introduction.</p>
                </a>

                <a href="#" onclick="alert('Dito mo pwedeng ilagay ang link ng susunod mong PDF file sa Google Drive.'); return false;" class="pdf-card">
                    <svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8l-6-6zm2 16H8v-2h8v2zm0-4H8v-2h8v2zm-3-5V3.5L18.5 9H13z"/></svg>
                    <h4>Technical SLA Guide.pdf</h4>
                    <p>Placeholder: Structural requirements & standard criteria.</p>
                </a>
            </div>
        </div>
    </section>

    <section id="infrastructure" class="infrastructure">
        <div class="infra-container">
            <div class="infra-text">
                <h2>Built For Uninterrupted Performance</h2>
                <p>From underground path deployments to highly dense technical nodes, Chase Connectivity delivers state-of-the-art telecommunication pathways optimized for uptime across critical business hubs.</p>
            </div>
            <div class="infra-stats">
                <div class="stat-box">
                    <h4>99.99%</h4>
                    <p>SLA Guarded Uptime</p>
                </div>
                <div class="stat-box">
                    <h4>&lt; 5ms</h4>
                    <p>Core Node Latency</p>
                </div>
            </div>
        </div>
    </section>

    <section id="contact" class="contact">
        <h2>Initiate Site Feasibility Check</h2>
        <p>Send over your geographical targets or bandwidth requisites, and our technical field crew will get back to you promptly.</p>
        
        <form action="https://formspree.io/f/xoqorjle" method="POST">
            <input type="text" name="company_name" placeholder="Corporate / Business Name" required>
            <input type="email" name="_replyto" placeholder="Corporate Email Address" required>
            <input type="text" name="site_target" placeholder="Target Site Area (Coordinates or City)" required>
            <textarea name="requirements" rows="5" placeholder="Tell us about your infrastructure load demands..." required></textarea>
            
            <input type="hidden" name="_subject" value="New Chase Connectivity Technical Inquiry Found!">
            
            <button type="submit" class="btn" style="border:none; cursor:pointer; width: 100%;">Submit Technical Inquiry</button>
        </form>
    </section>

    <footer>
        <div class="footer-socials">
            <a href="https://facebook.com" target="_blank"><svg viewBox="0 0 24 24"><path d="M9 8H7v3h2v9h3v-9h2.72l.42-3H12V6.5a1 1 0 011-1h2.5V2H13A4.5 4.5 0 008.5 6.5V8H9z"/></svg></a>
            <a href="https://youtube.com" target="_blank"><svg viewBox="0 0 24 24"><path d="M23.498 6.163a3.003 3.003 0 00-2.11-2.11C19.517 3.545 12 3.545 12 3.545s-7.517 0-9.388.508a3.003 3.003 0 00-2.11 2.11C0 8.033 0 12 0 12s0 3.967.502 5.837a3.003 3.003 0 002.11 2.11c1.871.508 9.388.508 9.388.508s7.517 0 9.388-.508a3.003 3.003 0 002.11-2.11C24 15.967 24 12 24 12s0-3.967-.502-5.837zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg></a>
        </div>
        <p>© 2026 Chase Connectivity. Secure, Scalable, Seamless Infrastructure Solutions.</p>
    </footer>

</body>
</html>
