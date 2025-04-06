## Welcome to the Adyskill- wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ToolKit Pro - Online Image & PDF Tools</title>
    <meta name="description" content="Free online tools for images and PDFs. Compress, convert, edit and optimize your files with our powerful web tools.">
    
    <!-- Fonts -->
 <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Montserrat:wght@700;800&display=swap" rel="stylesheet">

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        :root {
            --primary: #6c5ce7;
            --primary-light: #a29bfe;
            --secondary: #fd79a8;
            --accent: #00cec9;
            --dark: #2d3436;
            --gray: #636e72;
            --light-gray: #dfe6e9;
            --white: #ffffff;
            --success: #00b894;
            --warning: #fdcb6e;
            --error: #d63031;
            
            --shadow-sm: 0 1px 3px rgba(0,0,0,0.12);
            --shadow-md: 0 4px 6px rgba(0,0,0,0.1);
            --shadow-lg: 0 10px 25px rgba(0,0,0,0.1);
            --shadow-xl: 0 20px 40px rgba(0,0,0,0.15);
            
            --radius-sm: 8px;
            --radius-md: 12px;
            --radius-lg: 16px;
            --radius-full: 9999px;
            
            --transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            color: var(--dark);
            background-color: #f8f9fa;
            line-height: 1.6;
        }
        
        /* Typography */
        h1, h2, h3, h4 {
            font-family: 'Montserrat', sans-serif;
            font-weight: 700;
            line-height: 1.2;
        }
        
        h1 { font-size: 2.8rem; }
        h2 { font-size: 2.2rem; }
        h3 { font-size: 1.6rem; }
        h4 { font-size: 1.3rem; }
        
        @media (max-width: 768px) {
            h1 { font-size: 2.2rem; }
            h2 { font-size: 1.8rem; }
            h3 { font-size: 1.4rem; }
        }
        
        /* Layout */
        .container {
            width: 100%;
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header */
        header {
            background-color: var(--white);
            box-shadow: var(--shadow-sm);
            position: sticky;
            top: 0;
            z-index: 100;
            padding: 15px 0;
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            text-decoration: none;
            color: var(--dark);
            font-weight: 800;
            font-size: 1.6rem;
            font-family: 'Montserrat', sans-serif;
        }
        
        .logo-icon {
            color: var(--primary);
            font-size: 2rem;
        }
        
        nav {
            display: flex;
            align-items: center;
            gap: 30px;
        }
        
        .nav-links {
            display: flex;
            gap: 25px;
            list-style: none;
        }
        
        .nav-link {
            text-decoration: none;
            color: var(--gray);
            font-weight: 500;
            transition: var(--transition);
            position: relative;
        }
        
        .nav-link:hover {
            color: var(--primary);
        }
        
        .nav-link::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 3px;
            background-color: var(--primary);
            transition: var(--transition);
        }
        
        .nav-link:hover::after {
            width: 100%;
        }
        
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            font-size: 1.5rem;
            color: var(--gray);
            cursor: pointer;
        }
        
        /* Hero Section */
        .hero {
            padding: 100px 0 60px;
            background: linear-gradient(135deg, rgba(108, 92, 231, 0.1) 0%, rgba(253, 121, 168, 0.1) 100%);
            position: relative;
            overflow: hidden;
        }
        
        .hero::before {
            content: '';
            position: absolute;
            top: -50px;
            right: -50px;
            width: 300px;
            height: 300px;
            background-color: var(--primary-light);
            opacity: 0.2;
            border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%;
            z-index: 0;
        }
        
        .hero::after {
            content: '';
            position: absolute;
            bottom: -100px;
            left: -100px;
            width: 400px;
            height: 400px;
            background-color: var(--accent);
            opacity: 0.2;
            border-radius: 60% 40% 30% 70% / 60% 30% 70% 40%;
            z-index: 0;
        }
        
        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            align-items: center;
            gap: 50px;
        }
        
        .hero-text {
            flex: 1;
        }
        
        .hero-title {
            margin-bottom: 20px;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            display: inline-block;
        }
        
        .hero-subtitle {
            color: var(--gray);
            margin-bottom: 30px;
            font-size: 1.2rem;
            max-width: 600px;
        }
        
        .hero-image {
            flex: 1;
            display: flex;
            justify-content: center;
        }
        
        .hero-img {
            max-width: 100%;
            height: auto;
            border-radius: var(--radius-md);
            box-shadow: var(--shadow-xl);
        }
        
        /* Tool Categories */
        .section {
            padding: 80px 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 50px;
        }
        
        .section-title h2 {
            margin-bottom: 15px;
        }
        
        .section-title p {
            color: var(--gray);
            max-width: 700px;
            margin: 0 auto;
        }
        
        /* Tool Cards */
        .tools-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .tool-card {
            background-color: var(--white);
            border-radius: var(--radius-md);
            overflow: hidden;
            box-shadow: var(--shadow-md);
            transition: var(--transition);
            position: relative;
            z-index: 1;
        }
        
        .tool-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-lg);
        }
        
        .tool-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: linear-gradient(90deg, var(--primary), var(--accent));
        }
        
        .tool-card-image {
            height: 180px;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: #f5f5f5;
        }
        
        .tool-card-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }
        
        .tool-card:hover .tool-card-img {
            transform: scale(1.05);
        }
        
        .tool-card-content {
            padding: 25px;
        }
        
        .tool-card-title {
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .tool-card-icon {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            border-radius: var(--radius-sm);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--white);
            font-size: 1.2rem;
        }
        
        .tool-card-description {
            color: var(--gray);
            margin-bottom: 20px;
        }
        
        .tool-card-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .tool-card-badge {
            background-color: var(--light-gray);
            color: var(--dark);
            padding: 5px 10px;
            border-radius: var(--radius-sm);
            font-size: 0.8rem;
            font-weight: 500;
        }
        
        /* Features Section */
        .features {
            background-color: var(--white);
        }
        
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
        }
        
        .feature-card {
            text-align: center;
            padding: 30px;
            border-radius: var(--radius-md);
            transition: var(--transition);
        }
        
        .feature-card:hover {
            background-color: var(--white);
            box-shadow: var(--shadow-md);
            transform: translateY(-5px);
        }
        
        .feature-icon {
            width: 80px;
            height: 80px;
            margin: 0 auto 25px;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            border-radius: var(--radius-full);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--white);
            font-size: 2rem;
        }
        
        .feature-title {
            margin-bottom: 15px;
        }
        
        .feature-text {
            color: var(--gray);
        }
        
        /* CTA Section */
        .cta {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: var(--white);
            text-align: center;
            padding: 80px 0;
            border-radius: var(--radius-md);
            position: relative;
            overflow: hidden;
        }
        
        .cta::before {
            content: '';
            position: absolute;
            top: -100px;
            right: -100px;
            width: 300px;
            height: 300px;
            background-color: rgba(255,255,255,0.1);
            border-radius: 50%;
        }
        
        .cta::after {
            content: '';
            position: absolute;
            bottom: -150px;
            left: -150px;
            width: 400px;
            height: 400px;
            background-color: rgba(255,255,255,0.1);
            border-radius: 50%;
        }
        
        .cta-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
            margin: 0 auto;
        }
        
        .cta-title {
            margin-bottom: 20px;
        }
        
        .cta-text {
            margin-bottom: 30px;
            opacity: 0.9;
        }
        
        /* Buttons */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 15px 30px;
            border-radius: var(--radius-md);
            font-family: inherit;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: var(--transition);
            text-decoration: none;
            border: none;
        }
        
        .btn-primary {
            background-color: var(--primary);
            color: var(--white);
            box-shadow: 0 4px 15px rgba(108, 92, 231, 0.3);
        }
        
        .btn-primary:hover {
            background-color: #5a4bc2;
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(108, 92, 231, 0.4);
        }
        
        .btn-white {
            background-color: var(--white);
            color: var(--primary);
            box-shadow: 0 4px 15px rgba(255, 255, 255, 0.2);
        }
        
        .btn-white:hover {
            background-color: #f5f5f5;
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(255, 255, 255, 0.3);
        }
        
        .btn-lg {
            padding: 18px 36px;
            font-size: 1.1rem;
        }
        
        /* Footer */
        footer {
            background-color: var(--dark);
            color: var(--white);
            padding: 80px 0 30px;
        }
        
        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 50px;
            margin-bottom: 50px;
        }
        
        .footer-logo {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 20px;
            font-family: 'Montserrat', sans-serif;
            font-weight: 800;
            font-size: 1.6rem;
            color: var(--white);
            text-decoration: none;
        }
        
        .footer-logo-icon {
            color: var(--primary);
            font-size: 2rem;
        }
        
        .footer-text {
            color: var(--light-gray);
            margin-bottom: 20px;
            opacity: 0.8;
        }
        
        .social-links {
            display: flex;
            gap: 15px;
        }
        
        .social-link {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: rgba(255,255,255,0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--white);
            font-size: 1.2rem;
            transition: var(--transition);
        }
        
        .social-link:hover {
            background-color: var(--primary);
            transform: translateY(-3px);
        }
        
        .footer-title {
            color: var(--white);
            margin-bottom: 25px;
            font-size: 1.2rem;
            font-weight: 600;
            position: relative;
            padding-bottom: 10px;
        }
        
        .footer-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 50px;
            height: 3px;
            background-color: var(--primary);
        }
        
        .footer-links {
            list-style: none;
        }
        
        .footer-link {
            margin-bottom: 12px;
        }
        
        .footer-link a {
            color: var(--light-gray);
            text-decoration: none;
            transition: var(--transition);
            opacity: 0.8;
        }
        
        .footer-link a:hover {
            color: var(--primary);
            padding-left: 5px;
            opacity: 1;
        }
        
        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: var(--light-gray);
            font-size: 0.9rem;
            opacity: 0.7;
        }
        
        /* Mobile Styles */
        @media (max-width: 992px) {
            .hero-content {
                flex-direction: column;
                text-align: center;
                gap: 30px;
            }
            
            .hero-text {
                display: flex;
                flex-direction: column;
                align-items: center;
            }
            
            .hero::before, .hero::after {
                display: none;
            }
        }
        
        @media (max-width: 768px) {
            nav {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background-color: var(--white);
                padding: 20px;
                box-shadow: var(--shadow-md);
            }
            
            nav.active {
                display: block;
            }
            
            .nav-links {
                flex-direction: column;
                gap: 15px;
            }
            
            .mobile-menu-btn {
                display: block;
            }
            
            .section {
                padding: 60px 0;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container header-container">
            <a href="#" class="logo">
                <i class="fas fa-tools logo-icon"></i>
                <span>ToolKit Pro</span>
            </a>
            
            <nav id="mainNav">
                <ul class="nav-links">
                    <li><a href="#" class="nav-link">Home</a></li>
                    <li><a href="#" class="nav-link">Image Tools</a></li>
                    <li><a href="#" class="nav-link">PDF Tools</a></li>
                    <li><a href="#" class="nav-link">All Tools</a></li>
                    <li><a href="#" class="nav-link">About</a></li>
                </ul>
            </nav>
            
            <button class="mobile-menu-btn" id="mobileMenuBtn">
                <i class="fas fa-bars"></i>
            </button>
        </div>
    </header>
    
    <main>
        <!-- Hero Section -->
        <section class="hero">
            <div class="container hero-content">
                <div class="hero-text">
                    <h1 class="hero-title">Your Complete Online Toolkit</h1>
                    <p class="hero-subtitle">Free, powerful tools for images and PDFs. Compress, convert, edit and optimize your files without installing any software.</p>
                    <div class="hero-actions">
                        <a href="#image-tools" class="btn btn-primary btn-lg">
                            <i class="fas fa-image"></i> Image Tools
                        </a>
                        <a href="#pdf-tools" class="btn btn-white btn-lg">
                            <i class="fas fa-file-pdf"></i> PDF Tools
                        </a>
                    </div>
                </div>
                <div class="hero-image">
                    <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Online Tools" class="hero-img">
                </div>
            </div>
        </section>
        
        <!-- Image Tools Section -->
        <section class="section" id="image-tools">
            <div class="container">
                <div class="section-title">
                    <h2>Image Tools</h2>
                    <p>Optimize, convert and enhance your images with our free online tools</p>
                </div>
                
                <div class="tools-grid">
                    <!-- Tool Card 1 -->
                    <a href="#" class="tool-card">
                        <div class="tool-card-image">
                            <img src="https://images.unsplash.com/photo-1579547945413-497e1b99dac0?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Image Compressor" class="tool-card-img">
                        </div>
                        <div class="tool-card-content">
                            <div class="tool-card-title">
                                <div class="tool-card-icon">
                                    <i class="fas fa-compress-alt"></i>
                                </div>
                                <h3>Image Compressor</h3>
                            </div>
                            <p class="tool-card-description">Reduce image file size without losing quality. Perfect for websites and social media.</p>
                            <div class="tool-card-footer">
                                <span class="tool-card-badge">JPG, PNG, WebP</span>
                                <i class="fas fa-arrow-right"></i>
                            </div>
                        </div>
                    </a>
                    
                    <!-- Tool Card 2 -->
                    <a href="#" class="tool-card">
                        <div class="tool-card-image">
                            <img src="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1528&q=80" alt="Image Converter" class="tool-card-img">
                        </div>
                        <div class="tool-card-content">
                            <div class="tool-card-title">
                                <div class="tool-card-icon">
                                    <i class="fas fa-exchange-alt"></i>
                                </div>
                                <h3>Image Converter</h3>
                            </div>
                            <p class="tool-card-description">Convert between JPG, PNG, WebP, GIF and other popular image formats.</p>
                            <div class="tool-card-footer">
                                <span class="tool-card-badge">10+ Formats</span>
                                <i class="fas fa-arrow-right"></i>
                            </div>
                        </div>
                    </a>
                    
                    <!-- Tool Card 3 -->
                    <a href="#" class="tool-card">
                        <div class="tool-card-image">
                            <img src="https://images.unsplash.com/photo-1541701494587-cb58502866ab?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Image Resizer" class="tool-card-img">
                        </div>
                        <div class="tool-card-content">
                            <div class="tool-card-title">
                                <div class="tool-card-icon">
                                    <i class="fas fa-expand"></i>
                                </div>
                                <h3>Image Resizer</h3>
                            </div>
                            <p class="tool-card-description">Resize images to any dimension while maintaining aspect ratio and quality.</p>
                            <div class="tool-card-footer">
                                <span class="tool-card-badge">Bulk Resize</span>
                                <i class="fas fa-arrow-right"></i>
                            </div>
                        </div>
                    </a>
                    
                    <!-- Tool Card 4 -->
                    <a href="#" class="tool-card">
                        <div class="tool-card-image">
                            <img src="https://images.unsplash.com/photo-1516035069371-29a1b244cc32?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1528&q=80" alt="Background Remover" class="tool-card-img">
                        </div>
                        <div class="tool-card-content">
                            <div class="tool-card-title">
                                <div class="tool-card-icon">
                                    <i class="fas fa-cut"></i>
                                </div>
                                <h3>Background Remover</h3>
                            </div>
                            <p class="tool-card-description">Remove backgrounds from images automatically with AI-powered technology.</p>
                            <div class="tool-card-footer">
                                <span class="tool-card-badge">AI Powered</span>
                                <i class="fas fa-arrow-right"></i>
                            </div>
                        </div>
                    </a>
                    
                    <!-- Tool Card 5 -->
                    <a href="#" class="tool-card">
                        <div class="tool-card-image">
                            <img src="https://images.unsplash.com/photo-1519681393784-d120267933ba?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Photo Editor" class="tool-card-img">
                        </div>
                        <div class="tool-card-content">
                            <div class="tool-card-title">
                                <div class="tool-card-icon">
                                    <i class="fas fa-sliders-h"></i>
                                </div>
                                <h3>Photo Editor</h3>
                            </div>
                            <p class="tool-card-description">Basic photo editing tools including brightness, contrast, filters and more.</p>
                            <div class="tool-card-footer">
                                <span class="tool-card-badge">10+ Filters</span>
                                <i class="fas fa-arrow-right"></i>
                            </div>
                        </div>
                    </a>
                    
                    <!-- Tool Card 6 -->
                    <a href="#" class="tool-card">
                        <div class="tool-card-image">
                            <img src="https://images.unsplash.com/photo-1451187580459-43490279c0fa?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1472&q=80" alt="Image to PDF" class="tool-card-img">
                        </div>
                        <div class="tool-card-content">
                            <div class="tool-card-title">
                                <div class="tool-card-icon">
                                    <i class="fas fa-file-pdf"></i>
                                </div>
                                <h3>Image to PDF</h3>
                            </div>
                            <p class="tool-card-description">Convert multiple images to a single PDF document with customizable settings.</p>
                            <div class="tool-card-footer">
                                <span class="tool-card-badge">Bulk Convert</span>
                                <i class="fas fa-arrow-right"></i>
                            </div>
                        </div>
                    </a>
                </div>
                
                <div class="text-center" style="margin-top: 50px;">
                    <a href="#" class="btn btn-primary btn-lg"># ## 
                        <i class="fas fa-images"></i> View All Image Tools
                    </a>
                </div>
            </div>
        </section>
        
        <!-- PDF Tools Section -->
        <section class="section" id="pdf-tools" style="background-color: #f5f7fa;">
            <div class="container">
                <div class="section-title">
                    <h2>PDF Tools</h2>
                    <p>Edit, convert and optimize PDF documents with our free online tools</p>
                </div>
                
                <div class="tools-grid">
                    <!-- Tool Card 1 -->
                    <a href="#" class="tool-card">
                        <div class="tool-card-image">
                            <img src="https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="PDF Compressor" class="tool-card-img">
                        </div>
                        <div class="tool-card-content">
                            <div class="tool-card-title">
                                <div class="tool-card-icon">
                                    <i class="fas fa-file-archive"></i>
                                </div>
                                <h3>PDF Compressor</h3>
                            </div>
                            <p class="tool-card-description">Reduce PDF file size without losing quality. Perfect for email attachments.</p>
                            <div class="tool-card-footer">
                                <span class="tool-card-badge">Lossless</span>
                                <i class="fas fa-arrow-right"></i>
                            </div>
                        </div>
                    </a>
                    
                    <!-- Tool Card 2 -->
                    <a href="#" class="tool-card">
                        <div class="tool-card-image">
                            <img src="https://images.unsplash.com/photo-1544717305-2782549b5136?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1374&q=80" alt="PDF to Word" class="tool-card-img">
                        </div>
                        <div class="tool-card-content">
                            <div class="tool-card-title">
                                <div class="tool-card-icon">
                                    <i class="fas fa-file-word"></i>
                                </div>
                                <h3>PDF to Word</h3>
                            </div>
                            <p class="tool-card-description">Convert PDF documents to editable Word files while preserving formatting.</p>
                            <div class="tool-card-footer">
                                <span class="tool-card-badge">DOCX</span>
                                <i class="fas fa-arrow-right"></i>
                            </div>
                        </div>
                    </a>
                    
                    <!-- Tool Card 3 -->
                    <a href="#" class="tool-card">
                        <div class="tool-card-image">
                            <img src="https://images.unsplash.com/photo-1517842645767-c639042777db?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="PDF to JPG" class="tool-card-img">
                        </div>
                        <div class="tool-card-content">
                            <div class="tool-card-title">
                                <div class="tool-card-icon">
                                    <i class="fas fa-file-image"></i>
                                </div>
                                <h3>PDF to JPG</h3>
                            </div>
                            <p class="tool-card-description">Convert PDF pages to high-quality JPG images. Extract all pages or selected ones.</p>
                            <div class="tool-card-footer">
                                <span class="tool-card-badge">Bulk Convert</span>
                                <i class="fas fa-arrow-right"></i>
                            </div>
                        </div>
                    </a>
                    
                    <!-- Tool Card 4 -->
                    <a href="#" class="tool-card">
                        <div class="tool-card-image">
                            <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="PDF Merger" class="tool-card-img">
                        </div>
                        <div class="tool-card-content">
                            <div class="tool-card-title">
                                <div class="tool-card-icon">
                                    <i class="fas fa-object-group"></i>
                                </div>
                                <h3>PDF Merger</h3>
                            </div>
                            <p class="tool-card-description">Combine multiple PDF files into a single document. Reorder pages as needed.</p>
                            <div class="tool-card-footer">
                                <span class="tool-card-badge">Unlimited Files</span>
                                <i class="fas fa-arrow-right"></i>
                            </div>
                        </div>
                    </a>
                    
                    <!-- Tool Card 5 -->
                    <a href="#" class="tool-card">
                        <div class="tool-card-image">
                            <img src="https://images.unsplash.com/photo-1586281380117-5a60ae2050cc?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="PDF Splitter" class="tool-card-img">
                        </div>
                        <div class="tool-card-content">
                            <div class="tool-card-title">
                                <div class="tool-card-icon">
                                    <i class="fas fa-cut"></i>
                                </div>
                                <h3>PDF Splitter</h3>
                            </div>
                            <p class="tool-card-description">Split PDF documents into multiple files. Extract specific pages or ranges.</p>
                            <div class="tool-card-footer">
                                <span class="tool-card-badge">Precise</span>
                                <i class="fas fa-arrow-right"></i>
                            </div>
                        </div>
                    </a>
                    
                    <!-- Tool Card 6 -->
                    <a href="#" class="tool-card">
                        <div class="tool-card-image">
                            <img src="https://images.unsplash.com/photo-1554224155-6726b3ff858f?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1511&q=80" alt="PDF Unlocker" class="tool-card-img">
                        </div>
                        <div class="tool-card-content">
                            <div class="tool-card-title">
                                <div class="tool-card-icon">
                                    <i class="fas fa-unlock"></i>
                                </div>
                                <h3>PDF Unlocker</h3>
                            </div>
                            <p class="tool-card-description">Remove password protection from PDF files when you have the password.</p>
                            <div class="tool-card-footer">
                                <span class="tool-card-badge">Secure</span>
                                <i class="fas fa-arrow-right"></i>
                            </div>
                        </div>
                    </a>
                </div>
                
                <div class="text-center" style="margin-top: 50px;">
                    <a href="#" class="btn btn-primary btn-lg">
                        <i class="fas fa-file-pdf"></i> View All PDF Tools
                    </a>
                </div>
            </div>
        </section>
        
        <!-- Features Section -->
        <section class="section features">
            <div class="container">
                <div class="section-title">
                    <h2>Why Choose Our Tools?</h2>
                    <p>We provide the best online tools experience with these key features</p>
                </div>
                
                <div class="features-grid">
                    <div class="feature-card">
                        <div class="feature-icon">
                            <i class="fas fa-bolt"></i>
                        </div>
                        <h3 class="feature-title">Lightning Fast</h3>
                        <p class="feature-text">Our tools process files in seconds using optimized algorithms and browser-based processing.</p>
                    </div>
                    
                    <div class="feature-card">
                        <div class="feature-icon">
                            <i class="fas fa-lock"></i>
                        </div>
                        <h3 class="feature-title">Privacy Focused</h3>
                        <p class="feature-text">All processing happens in your browser. Your files never leave your computer.</p>
                    </div>
                    
                    <div class="feature-card">
                        <div class="feature-icon">
                            <i class="fas fa-infinity"></i>
                        </div>
                        <h3 class="feature-title">No Limits</h3>
                        <p class="feature-text">Process as many files as you need with no restrictions or watermarks.</p>
                    </div>
                    
                    <div class="feature-card">
                        <div class="feature-icon">
                            <i class="fas fa-mobile-alt"></i>
                        </div>
                        <h3 class="feature-title">Mobile Friendly</h3>
                        <p class="feature-text">Works perfectly on all devices - desktop, tablet and mobile phones.</p>
                    </div>
                    
                    <div class="feature-card">
                        <div class="feature-icon">
                            <i class="fas fa-cloud"></i>
                        </div>
                        <h3 class="feature-title">No Installation</h3>
                        <p class="feature-text">All tools work directly in your browser with no software to download.</p>
                    </div>
                    
                    <div class="feature-card">
                        <div class="feature-icon">
                            <i class="fas fa-heart"></i>
                        </div>
                        <h3 class="feature-title">Free Forever</h3>
                        <p class="feature-text">Our basic tools will always be free with no hidden costs.</p>
                    </div>
                </div>
            </div>
        </section>
        
        <!-- CTA Section -->
        <section class="section">
            <div class="container">
                <div class="cta">
                    <div class="cta-content">
                        <h2 class="cta-title">Ready to Optimize Your Files?</h2>
                        <p class="cta-text">Join thousands of users who trust our tools for their image and PDF needs every day.</p>
                        <a href="#" class="btn btn-white btn-lg">
                            <i class="fas fa-rocket"></i> Get Started Now
                        </a>
                    </div>
                </div>
            </div>
        </section>
    </main>
    
    <footer>
        <div class="container">
            <div class="footer-grid">
                <div class="footer-col">
                    <a href="#" class="footer-logo">
                        <i class="fas fa-tools footer-logo-icon"></i>
                        <span>ToolKit Pro</span>
                    </a>
                    <p class="footer-text">Free online tools for images and PDFs. Compress, convert, edit and optimize your files with our powerful web tools.</p>
                    <div class="social-links">
                        <a href="#" class="social-link"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" class="social-link"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="social-link"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="social-link"><i class="fab fa-github"></i></a>
                    </div>
                </div>
                
                <div class="footer-col">
                    <h3 class="footer-title">Image Tools</h3>
                    <ul class="footer-links">
                        <li class="footer-link"><a href="#">Image Compressor</a></li>
                        <li class="footer-link"><a href="#">Image Converter</a></li>
                        <li class="footer-link"><a href="#">Image Resizer</a></li>
                        <li class="footer-link"><a href="#">Background Remover</a></li>
                        <li class="footer-link"><a href="#">Photo Editor</a></li>
                    </ul>
                </div>
                
                <div class="footer-col">
                    <h3 class="footer-title">PDF Tools</h3>
                    <ul class="footer-links">
                        <li class="footer-link"><a href="#">PDF Compressor</a></li>
                        <li class="footer-link"><a href="#">PDF to Word</a></li>
                        <li class="footer-link"><a href="#">PDF to JPG</a></li>
                        <li class="footer-link"><a href="#">PDF Merger</a></li>
                        <li class="footer-link"><a href="#">PDF Splitter</a></li>
                    </ul>
                </div>
                
                <div class="footer-col">
                    <h3 class="footer-title">Company</h3>
                    <ul class="footer-links">
                        <li class="footer-link"><a href="#">About Us</a></li>
                        <li class="footer-link"><a href="#">Contact</a></li>
                        <li class="footer-link"><a href="#">Privacy Policy</a></li>
                        <li class="footer-link"><a href="#">Terms of Service</a></li>
                        <li class="footer-link"><a href="#">Blog</a></li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2023 ToolKit Pro. All rights reserved.</p>
            </div>
        </div>
    </footer>
    
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Mobile menu toggle
            const mobileMenuBtn = document.getElementById('mobileMenuBtn');
            const mainNav = document.getElementById('mainNav');
            
            mobileMenuBtn.addEventListener('click', function() {
                mainNav.classList.toggle('active');
                this.innerHTML = mainNav.classList.contains('active') 
                    ? '<i class="fas fa-times"></i>' 
                    : '<i class="fas fa-bars"></i>';
            });
            
            // Smooth scrolling for anchor links
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    const targetId = this.getAttribute('href');
                    if (targetId === '#') return;
                    
                    const targetElement = document.querySelector(targetId);
                    if (targetElement) {
                        targetElement.scrollIntoView({
                            behavior: 'smooth'
                        });
                        
                        // Close mobile menu if open
                        if (mainNav.classList.contains('active')) {
                            mainNav.classList.remove('active');
                            mobileMenuBtn.innerHTML = '<i class="fas fa-bars"></i>';
                        }
                    }
                });
            });
        });
    </script>
</body>
</html>