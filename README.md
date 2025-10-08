<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NEXORA - قنوات NEXORA</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        :root {
            --primary: #6a11cb;
            --primary-dark: #2575fc;
            --secondary: #ff4b2b;
            --accent: #00c6ff;
            --dark: #1a1a2e;
            --darker: #0f0f1a;
            --light: #f8f9fa;
            --gray: #8a8a9c;
            --success: #00d26a;
            --card-bg: #252540;
        }
        
        body {
            background: linear-gradient(135deg, var(--darker), #16213e);
            color: var(--light);
            line-height: 1.6;
            min-height: 100vh;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header Styles */
        header {
            background: rgba(26, 26, 46, 0.9);
            backdrop-filter: blur(10px);
            padding: 15px 0;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .logo-icon {
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            box-shadow: 0 4px 12px rgba(106, 17, 203, 0.4);
        }
        
        .logo-text h1 {
            font-size: 28px;
            font-weight: 800;
            background: linear-gradient(135deg, var(--accent), var(--primary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .logo-text p {
            font-size: 14px;
            color: var(--gray);
        }
        
        .search-bar {
            display: flex;
            background: rgba(255, 255, 255, 0.08);
            border-radius: 30px;
            padding: 10px 20px;
            width: 400px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s;
        }
        
        .search-bar:focus-within {
            background: rgba(255, 255, 255, 0.12);
            border-color: var(--primary);
            box-shadow: 0 0 0 2px rgba(106, 17, 203, 0.2);
        }
        
        .search-bar input {
            background: transparent;
            border: none;
            color: white;
            width: 100%;
            outline: none;
            font-size: 16px;
        }
        
        .search-bar input::placeholder {
            color: rgba(255, 255, 255, 0.5);
        }
        
        .nav-links {
            display: flex;
            gap: 10px;
        }
        
        .nav-btn {
            color: white;
            text-decoration: none;
            font-weight: 500;
            padding: 10px 20px;
            border-radius: 30px;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .nav-btn:hover, .nav-btn.active {
            background: rgba(106, 17, 203, 0.2);
            color: var(--accent);
        }
        
        /* Main Content */
        .main-content {
            display: flex;
            margin-top: 30px;
            gap: 25px;
        }
        
        /* Sidebar */
        .sidebar {
            flex: 0 0 280px;
            background: rgba(37, 37, 64, 0.7);
            border-radius: 20px;
            padding: 25px;
            height: fit-content;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .sidebar h2 {
            font-size: 20px;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .categories {
            list-style: none;
        }
        
        .categories li {
            margin-bottom: 10px;
        }
        
        .categories a {
            color: var(--light);
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 12px 15px;
            border-radius: 12px;
            transition: all 0.3s;
        }
        
        .categories a:hover, .categories a.active {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            transform: translateX(-5px);
            box-shadow: 0 5px 15px rgba(106, 17, 203, 0.3);
        }
        
        .category-icon {
            width: 24px;
            text-align: center;
        }
        
        /* Channels Section */
        .channels-section {
            flex: 1;
        }
        
        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
        }
        
        .section-title {
            font-size: 24px;
            font-weight: 700;
            position: relative;
            padding-right: 15px;
        }
        
        .section-title::after {
            content: '';
            position: absolute;
            right: 0;
            top: 0;
            height: 100%;
            width: 5px;
            background: linear-gradient(to bottom, var(--primary), var(--accent));
            border-radius: 5px;
        }
        
        .view-all {
            color: var(--accent);
            text-decoration: none;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 5px;
            transition: all 0.3s;
        }
        
        .view-all:hover {
            gap: 10px;
        }
        
        .channels-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 25px;
        }
        
        .channel-card {
            background: var(--card-bg);
            border-radius: 16px;
            overflow: hidden;
            transition: all 0.3s;
            cursor: pointer;
            border: 1px solid rgba(255, 255, 255, 0.05);
            position: relative;
        }
        
        .channel-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.4);
            border-color: rgba(106, 17, 203, 0.3);
        }
        
        .channel-logo {
            height: 140px;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 48px;
            position: relative;
            overflow: hidden;
        }
        
        .channel-logo::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(to bottom, transparent, rgba(0, 0, 0, 0.3));
        }
        
        .channel-info {
            padding: 20px;
            position: relative;
        }
        
        .channel-name {
            font-weight: 700;
            margin-bottom: 8px;
            font-size: 18px;
        }
        
        .channel-category {
            color: var(--gray);
            font-size: 14px;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        
        .live-badge {
            background: linear-gradient(135deg, var(--secondary), #ff416c);
            color: white;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 5px;
            margin-top: 12px;
        }
        
        .quality-badge {
            position: absolute;
            top: -15px;
            left: 15px;
            background: var(--accent);
            color: var(--darker);
            padding: 3px 10px;
            border-radius: 10px;
            font-size: 11px;
            font-weight: 700;
        }
        
        /* Video Player */
        .video-player-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.95);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }
        
        .video-player {
            width: 85%;
            max-width: 1000px;
            background: var(--dark);
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
        }
        
        .player-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px;
            background: rgba(37, 37, 64, 0.9);
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .player-title {
            font-weight: 700;
            font-size: 20px;
        }
        
        .close-player {
            background: rgba(255, 255, 255, 0.1);
            border: none;
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            font-size: 20px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }
        
        .close-player:hover {
            background: var(--secondary);
            transform: rotate(90deg);
        }
        
        .video-element {
            width: 100%;
            height: 500px;
            background: black;
        }
        
        .player-controls {
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(37, 37, 64, 0.9);
        }
        
        .control-btn {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 30px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: 600;
            transition: all 0.3s;
        }
        
        .control-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 7px 15px rgba(106, 17, 203, 0.4);
        }
        
        /* Favorites */
        .favorite-btn {
            position: absolute;
            top: 15px;
            left: 15px;
            background: rgba(0, 0, 0, 0.5);
            border: none;
            color: white;
            width: 36px;
            height: 36px;
            border-radius: 50%;
            font-size: 18px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
            backdrop-filter: blur(5px);
        }
        
        .favorite-btn.active {
            color: var(--secondary);
            background: rgba(255, 75, 43, 0.2);
        }
        
        /* Developer Section */
        .developer-section {
            margin-top: 50px;
            background: rgba(37, 37, 64, 0.7);
            border-radius: 20px;
            padding: 30px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .developer-card {
            display: flex;
            align-items: center;
            gap: 25px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 16px;
            padding: 25px;
            transition: all 0.3s;
        }
        
        .developer-card:hover {
            background: rgba(255, 255, 255, 0.08);
            transform: translateY(-5px);
        }
        
        .developer-avatar {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 40px;
            box-shadow: 0 8px 20px rgba(106, 17, 203, 0.4);
        }
        
        .developer-info {
            flex: 1;
        }
        
        .developer-name {
            font-size: 24px;
            font-weight: 700;
            margin-bottom: 5px;
        }
        
        .developer-role {
            color: var(--accent);
            font-size: 16px;
            margin-bottom: 15px;
        }
        
        .developer-bio {
            color: var(--gray);
            line-height: 1.6;
            margin-bottom: 20px;
        }
        
        .social-links {
            display: flex;
            gap: 15px;
        }
        
        .social-link {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 10px 20px;
            background: rgba(255, 255, 255, 0.08);
            border-radius: 30px;
            color: white;
            text-decoration: none;
            transition: all 0.3s;
        }
        
        .social-link:hover {
            transform: translateY(-3px);
            box-shadow: 0 7px 15px rgba(0, 0, 0, 0.2);
        }
        
        .social-link.instagram {
            background: linear-gradient(45deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888);
        }
        
        .social-link.facebook {
            background: linear-gradient(45deg, #1877f2, #0a5bc4);
        }
        
        .social-link.twitter {
            background: linear-gradient(45deg, #1da1f2, #0d8bd9);
        }
        
        /* Footer */
        footer {
            margin-top: 50px;
            padding: 30px 0;
            text-align: center;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: var(--gray);
        }
        
        /* Loading */
        .loading {
            text-align: center;
            padding: 40px;
            color: var(--gray);
        }
        
        /* Responsive */
        @media (max-width: 1100px) {
            .main-content {
                flex-direction: column;
            }
            
            .sidebar {
                flex: 1;
                width: 100%;
            }
            
            .channels-grid {
                grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
            }
            
            .developer-card {
                flex-direction: column;
                text-align: center;
            }
        }
        
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 15px;
            }
            
            .search-bar {
                width: 100%;
            }
            
            .nav-links {
                width: 100%;
                justify-content: center;
            }
            
            .channels-grid {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            }
            
            .video-element {
                height: 300px;
            }
            
            .player-controls {
                flex-direction: column;
                gap: 15px;
            }
            
            .control-btn {
                width: 100%;
                justify-content: center;
            }
            
            .social-links {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <div class="logo-icon">
                        <i class="fas fa-satellite-dish"></i>
                    </div>
                    <div class="logo-text">
                        <h1>NEXORA</h1>
                        <p>شاهد أفضل القنوات العربية والعالمية</p>
                    </div>
                </div>
                
                <div class="search-bar">
                    <i class="fas fa-search"></i>
                    <input type="text" placeholder="ابحث عن قناة..." id="searchInput">
                </div>
                
                <div class="nav-links">
                    <a href="#" class="nav-btn active"><i class="fas fa-home"></i> الرئيسية</a>
                    <a href="#" class="nav-btn" id="favoritesBtn"><i class="fas fa-heart"></i> المفضلة</a>
                    <a href="#" class="nav-btn"><i class="fas fa-cog"></i> الإعدادات</a>
                </div>
            </div>
        </div>
    </header>
    
    <!-- Main Content -->
    <div class="container">
        <div class="main-content">
            <!-- Sidebar -->
            <div class="sidebar">
                <h2><i class="fas fa-list"></i> التصنيفات</h2>
                <ul class="categories" id="categoriesList">
                    <!-- Categories will be loaded by JavaScript -->
                </ul>
                
                <!-- Developer Contact in Sidebar -->
                <div style="margin-top: 30px; padding-top: 20px; border-top: 1px solid rgba(255,255,255,0.1);">
                    <h2><i class="fas fa-headset"></i> الدعم الفني</h2>
                    <p style="color: var(--gray); margin: 15px 0; font-size: 14px;">لأي استفسار أو دعم فني، تواصل مع المطور:</p>
                    <div style="display: flex; gap: 10px; flex-direction: column;">
                        <a href="https://instagram.com/nexora_dev" class="social-link instagram" style="padding: 8px 15px; font-size: 14px; text-align: center;">
                            <i class="fab fa-instagram"></i> انستجرام
                        </a>
                        <a href="https://facebook.com/nexora.dev" class="social-link facebook" style="padding: 8px 15px; font-size: 14px; text-align: center;">
                            <i class="fab fa-facebook"></i> فيسبوك
                        </a>
                    </div>
                </div>
            </div>
            
            <!-- Channels Section -->
            <div class="channels-section">
                <div class="loading" id="loadingMessage">
                    <i class="fas fa-spinner fa-spin"></i> جاري تحميل القنوات...
                </div>
                
                <div id="channelsContent" style="display: none;">
                    <!-- Content will be loaded by JavaScript -->
                </div>
                
                <!-- Developer Section -->
                <div class="developer-section">
                    <div class="section-header">
                        <h2 class="section-title">مطور التطبيق</h2>
                    </div>
                    
                    <div class="developer-card">
                        <div class="developer-avatar">
                            <i class="fas fa-code"></i>
                        </div>
                        <div class="developer-info">
                            <div class="developer-name">فريق NEXORA</div>
                            <div class="developer-role">مطورو تطبيقات ويب</div>
                            <div class="developer-bio">
                                نحن فريق مكون من مطورين ومصممين نعمل على تقديم أفضل التطبيقات والخدمات. 
                                تطبيق NEXORA هو أحد مشاريعنا التي نهدف من خلالها إلى توفير منصة شاملة لمشاهدة القنوات التلفزيونية.
                            </div>
                            <div class="social-links">
                                <a href="https://instagram.com/nexora_dev" class="social-link instagram" target="_blank">
                                    <i class="fab fa-instagram"></i> تابعنا على انستجرام
                                </a>
                                <a href="https://facebook.com/nexora.dev" class="social-link facebook" target="_blank">
                                    <i class="fab fa-facebook"></i> تابعنا على فيسبوك
                                </a>
                                <a href="https://twitter.com/nexora_dev" class="social-link twitter" target="_blank">
                                    <i class="fab fa-twitter"></i> تابعنا على تويتر
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Video Player -->
    <div class="video-player-container" id="videoPlayer">
        <div class="video-player">
            <div class="player-header">
                <div class="player-title" id="playerTitle">قناة بي إن سبورت</div>
                <button class="close-player" id="closePlayer">
                    <i class="fas fa-times"></i>
                </button>
            </div>
            <video class="video-element" id="videoElement" controls poster="https://via.placeholder.com/800x450/1a1a2e/ffffff?text=NEXORA+TV">
                متصفحك لا يدعم تشغيل الفيديو.
            </video>
            <div class="player-controls">
                <button class="control-btn" id="favoriteBtn">
                    <i class="far fa-heart"></i> إضافة إلى المفضلة
                </button>
                <button class="control-btn" id="shareBtn">
                    <i class="fas fa-share-alt"></i> مشاركة
                </button>
                <button class="control-btn" id="fullscreenBtn">
                    <i class="fas fa-expand"></i> ملء الشاشة
                </button>
            </div>
        </div>
    </div>
    
    <!-- Footer -->
    <footer>
        <div class="container">
            <p>جميع الحقوق محفوظة &copy; 2023 NEXORA</p>
            <p>تابعنا على: 
                <a href="https://instagram.com/nexora_dev" style="color: var(--accent); margin: 0 10px;" target="_blank">
                    <i class="fab fa-instagram"></i> انستجرام
                </a>
                <a href="https://facebook.com/nexora.dev" style="color: var(--accent); margin: 0 10px;" target="_blank">
                    <i class="fab fa-facebook"></i> فيسبوك
                </a>
            </p>
        </div>
    </footer>

    <script>
        // بيانات القنوات من الـ M3U الذي قدمته
        const allChannels = {
            "الأردن": [
                { id: 1, name: "الأردنية", category: "عامة", logo: "🇯🇴", isLive: true, quality: "HD", videoUrl: "https://jrtv-live.ercdn.net/jordanhd/jordanhd.m3u8" },
                { id: 2, name: "الأردنية الرياضية", category: "رياضية", logo: "⚽", isLive: true, quality: "HD", videoUrl: "https://jrtv-live.ercdn.net/jordansporthd/jordansporthd.m3u8" },
                { id: 3, name: "رؤيا", category: "عامة", logo: "📺", isLive: true, quality: "HD", videoUrl: "https://royatv-live.daioncdn.net/royatv/royatv.m3u8" },
                { id: 4, name: "رؤيا أطفال", category: "أطفال", logo: "👶", isLive: true, quality: "HD", videoUrl: "https://playlist.fasttvcdn.com/pl/ptllxjd03j6g9oxxjdfapg/roya-kids/playlist.m3u8" },
                { id: 5, name: "رؤيا الإخبارية", category: "إخبارية", logo: "📰", isLive: true, quality: "HD", videoUrl: "https://raw.githubusercontent.com/ipstreet312/freeiptv/refs/heads/master/ressources/extr/py/royanews.m3u8" },
                { id: 6, name: "المملكة", category: "عامة", logo: "👑", isLive: true, quality: "HD", videoUrl: "https://bcovlive-a.akamaihd.net/4109c7ba30fd4a44ad9afe917c67a8c8/eu-central-1/6415809151001/playlist.m3u8" },
                { id: 7, name: "عمان", category: "عامة", logo: "🏙️", isLive: true, quality: "HD", videoUrl: "https://ammantv-live.ercdn.net/ammantvhd/ammantvhd.m3u8" },
                { id: 8, name: "الحقيقة الدولية", category: "إخبارية", logo: "🔍", isLive: true, quality: "HD", videoUrl: "https://ghaasiflu.online/alhqeqa/tracks-v1a1/mono.m3u8" }
            ],
            "الإمارات": [
                { id: 9, name: "أبوظبي", category: "عامة", logo: "🇦🇪", isLive: true, quality: "HD", videoUrl: "https://vo-live-media.cdb.cdn.orange.com/Content/Channel/AbuDhabiChannel/HLS/index.m3u8" },
                { id: 10, name: "الإمارات", category: "عامة", logo: "🏙️", isLive: true, quality: "HD", videoUrl: "https://vo-live-media.cdb.cdn.orange.com/Content/Channel/EmiratesChannel/HLS/index.m3u8" },
                { id: 11, name: "أبو ظبي الرياضية 1", category: "رياضية", logo: "⚽", isLive: true, quality: "HD", videoUrl: "https://vo-live-media.cdb.cdn.orange.com/Content/Channel/AbuDhabiSportsChannel1/HLS/index.m3u8" },
                { id: 12, name: "أبو ظبي الرياضية 2", category: "رياضية", logo: "⚽", isLive: true, quality: "HD", videoUrl: "https://vo-live-media.cdb.cdn.orange.com/Content/Channel/AbuDhabiSportsChannel2/HLS/index.m3u8" },
                { id: 13, name: "دبي", category: "عامة", logo: "🌆", isLive: true, quality: "HD", videoUrl: "https://dmieigthvllta.cdn.mgmlcdn.com/dubaitvht/smil:dubaitv.stream.smil/chunklist.m3u8" },
                { id: 14, name: "دبي الرياضية 1", category: "رياضية", logo: "⚽", isLive: true, quality: "HD", videoUrl: "https://dmidspta.cdn.mgmlcdn.com/dubaisports/smil:dubaisports.stream.smil/chunklist.m3u8" }
            ],
            "السعودية": [
                { id: 15, name: "MBC 1", category: "عامة", logo: "📺", isLive: true, quality: "FHD", videoUrl: "https://mbc1-enc.edgenextcdn.net/out/v1/0965e4d7deae49179172426cbfb3bc5e/index.m3u8" },
                { id: 16, name: "MBC 2", category: "أفلام", logo: "🎥", isLive: true, quality: "FHD", videoUrl: "https://example.com/mbc2.m3u8" },
                { id: 17, name: "MBC 3", category: "أطفال", logo: "👶", isLive: true, quality: "HD", videoUrl: "https://shd-gcp-live.edgenextcdn.net/live/bitmovin-mbc-3-usa/5d58265a862a476dc7f97694addb5ded/index.m3u8" },
                { id: 18, name: "MBC 4", category: "ترفيه", logo: "🌟", isLive: true, quality: "HD", videoUrl: "https://shd-gcp-live.edgenextcdn.net/live/bitmovin-mbc-4/24f134f1cd63db9346439e96b86ca6ed/index.m3u8" },
                { id: 19, name: "روتانا خليجية", category: "ترفيه", logo: "🎤", isLive: true, quality: "HD", videoUrl: "https://example.com/rotana.m3u8" },
                { id: 20, name: "روتانا سينما", category: "أفلام", logo: "🎬", isLive: true, quality: "HD", videoUrl: "https://bcovlive-a.akamaihd.net/9527a892aeaf43019fd9eeb77ad1516e/eu-central-1/6057955906001/playlist.m3u8" }
            ],
            "مصر": [
                { id: 21, name: "MBC مصر", category: "عامة", logo: "🇪🇬", isLive: true, quality: "HD", videoUrl: "https://mbc1-enc.edgenextcdn.net/out/v1/d5036cabf11e45bf9d0db410ca135c18/index.m3u8" },
                { id: 22, name: "MBC مصر 2", category: "عامة", logo: "📺", isLive: true, quality: "HD", videoUrl: "https://shd-gcp-live.edgenextcdn.net/live/bitmovin-mbc-masr-2/754931856515075b0aabf0e583495c68/index.m3u8" },
                { id: 23, name: "CBC", category: "عامة", logo: "📡", isLive: true, quality: "HD", videoUrl: "https://bcovlive-a.akamaihd.net/0c223ac0a9d34b30b100cb92ee83b70a/us-west-2/6057955906001/playlist.m3u8" },
                { id: 24, name: "ON E", category: "ترفيه", logo: "🔴", isLive: true, quality: "HD", videoUrl: "https://bcovlive-a.akamaihd.net/3dc60bab470f4c9fbf00408ecb7c3d7a/eu-west-1/6057955906001/playlist_dvr.m3u8" },
                { id: 25, name: "DMC", category: "عامة", logo: "📺", isLive: true, quality: "HD", videoUrl: "https://bcovlive-a.akamaihd.net/ba3169004d40484b9ff29e194964c9e8/eu-west-1/6057955906001/playlist.m3u8" }
            ],
            "الجزائر": [
                { id: 26, name: "EPTV 1", category: "عامة", logo: "🇩🇿", isLive: true, quality: "HD", videoUrl: "http://149.62.177.98:8000/play/a00i" },
                { id: 27, name: "Canal Algérie", category: "عامة", logo: "📡", isLive: true, quality: "HD", videoUrl: "http://149.100.19.147:8000/play/a04i" },
                { id: 28, name: "A3 News", category: "إخبارية", logo: "📰", isLive: true, quality: "HD", videoUrl: "http://149.100.19.147:8000/play/a04p" },
                { id: 29, name: "الشروق", category: "إخبارية", logo: "🌅", isLive: true, quality: "HD", videoUrl: "http://149.100.19.147:8000/play/a02g" }
            ],
            "المغرب": [
                { id: 30, name: "Al Oula", category: "عامة", logo: "🇲🇦", isLive: true, quality: "HD", videoUrl: "https://cdn.live.easybroadcast.io/ts_corp/73_aloula_w1dqfwm/playlist_dvr.m3u8" },
                { id: 31, name: "2M", category: "عامة", logo: "📺", isLive: true, quality: "HD", videoUrl: "https://cdn-globecast.akamaized.net/live/eds/2m_monde/hls_video_ts_tuhawxpiemz257adfc/2m_monde.m3u8" },
                { id: 32, name: "Arriadia", category: "رياضية", logo: "⚽", isLive: true, quality: "HD", videoUrl: "https://cdn.live.easybroadcast.io/ts_corp/73_arryadia_k2tgcj0/playlist_dvr.m3u8" },
                { id: 33, name: "Medi 1", category: "عامة", logo: "📻", isLive: true, quality: "HD", videoUrl: "https://streaming1.medi1tv.com/live/smil:medi1ar.smil/playlist.m3u8" }
            ],
            "الكويت": [
                { id: 34, name: "الكويت 1", category: "عامة", logo: "🇰🇼", isLive: true, quality: "HD", videoUrl: "https://kwtktv1ta.cdn.mangomolo.com/ktv1/smil:ktv1.stream.smil/chunklist.m3u8" },
                { id: 35, name: "الكويت الرياضية", category: "رياضية", logo: "⚽", isLive: true, quality: "HD", videoUrl: "https://kwtspta.cdn.mangomolo.com/sp/smil:sp.stream.smil/chunklist.m3u8" }
            ],
            "قطر": [
                { id: 36, name: "الجزيرة", category: "إخبارية", logo: "📰", isLive: true, quality: "FHD", videoUrl: "https://live-hls-web-aja.getaj.net/AJA/index.m3u8" },
                { id: 37, name: "الجزيرة مباشر", category: "إخبارية", logo: "🔴", isLive: true, quality: "FHD", videoUrl: "https://live-hls-web-ajm.getaj.net/AJM/index.m3u8" },
                { id: 38, name: "الجزيرة الوثائقية", category: "وثائقية", logo: "🎞️", isLive: true, quality: "HD", videoUrl: "https://live-hls-web-ajd.getaj.net/AJD/index.m3u8" }
            ],
            "لبنان": [
                { id: 39, name: "LBC", category: "عامة", logo: "📺", isLive: true, quality: "HD", videoUrl: "https://example.com/lbc.m3u8" },
                { id: 40, name: "MTV Lebanon", category: "عامة", logo: "🎵", isLive: true, quality: "HD", videoUrl: "https://hms.pfs.gdn/v1/broadcast/mtv/playlist.m3u8" },
                { id: 41, name: "الميادين", category: "إخبارية", logo: "📡", isLive: true, quality: "HD", videoUrl: "https://mdnlv.cdn.octivid.com/almdn/smil:mpegts.stream.smil/chunklist.m3u8" }
            ],
            "العراق": [
                { id: 42, name: "العراقية", category: "عامة", logo: "🇮🇶", isLive: true, quality: "HD", videoUrl: "https://cdn.catiacast.video/abr/8d2ffb0aba244e8d9101a9488a7daa05/playlist.m3u8" },
                { id: 43, name: "الشرقية", category: "عامة", logo: "🌅", isLive: true, quality: "HD", videoUrl: "https://5d94523502c2d.streamlock.net/home/mystream/chunklist.m3u8" },
                { id: 44, name: "السومرية", category: "عامة", logo: "🏛️", isLive: true, quality: "HD", videoUrl: "https://example.com/alsumaria.m3u8" }
            ],
            "إخبارية": [
                { id: 45, name: "العربية", category: "إخبارية", logo: "📰", isLive: true, quality: "FHD", videoUrl: "https://live.alarabiya.net/alarabiapublish/alarabiya.smil/playlist.m3u8" },
                { id: 46, name: "العربية الحدث", category: "إخبارية", logo: "🔴", isLive: true, quality: "HD", videoUrl: "https://av.alarabiya.net/alarabiapublish/alhadath.smil/playlist.m3u8" },
                { id: 47, name: "سكاي نيوز عربية", category: "إخبارية", logo: "📡", isLive: true, quality: "HD", videoUrl: "https://stream.skynewsarabia.com/hls/sna.m3u8" },
                { id: 48, name: "بي بي سي عربي", category: "إخبارية", logo: "🇬🇧", isLive: true, quality: "HD", videoUrl: "https://vs-cmaf-pushb-ww-live.akamaized.net/x=4/i=urn:bbc:pips:service:bbc_arabic_tv/pc_hd_abr_v2.mpd" },
                { id: 49, name: "فرنسا 24", category: "إخبارية", logo: "🇫🇷", isLive: true, quality: "HD", videoUrl: "https://live.france24.com/hls/live/2037222/F24_AR_HI_HLS/master_5000.m3u8" }
            ],
            "رياضية": [
                { id: 50, name: "بي إن سبورت MAX 1", category: "رياضية", logo: "⚽", isLive: true, quality: "HD", videoUrl: "https://example.com/bein1.m3u8" },
                { id: 51, name: "بي إن سبورت MAX 2", category: "رياضية", logo: "⚽", isLive: true, quality: "HD", videoUrl: "https://example.com/bein2.m3u8" },
                { id: 52, name: "قناة الكأس", category: "رياضية", logo: "🏆", isLive: true, quality: "FHD", videoUrl: "https://example.com/alkass.m3u8" }
            ]
        };

        // العناصر الرئيسية في DOM
        const channelsContent = document.getElementById('channelsContent');
        const loadingMessage = document.getElementById('loadingMessage');
        const categoriesList = document.getElementById('categoriesList');
        const searchInput = document.getElementById('searchInput');
        const videoPlayer = document.getElementById('videoPlayer');
        const videoElement = document.getElementById('videoElement');
        const closePlayer = document.getElementById('closePlayer');
        const playerTitle = document.getElementById('playerTitle');
        const favoriteBtn = document.getElementById('favoriteBtn');
        const fullscreenBtn = document.getElementById('fullscreenBtn');
        const favoritesBtn = document.getElementById('favoritesBtn');

        let currentCategory = 'all';
        let favorites = JSON.parse(localStorage.getItem('favorites')) || [];

        // تحميل التصنيفات
        function loadCategories() {
            const categories = [
                { id: 'all', name: '🏠 جميع القنوات', icon: 'fa-home' },
                { id: 'الأردن', name: '🇯🇴 الأردن', icon: 'fa-flag' },
                { id: 'الإمارات', name: '🇦🇪 الإمارات', icon: 'fa-flag' },
                { id: 'السعودية', name: '🇸🇦 السعودية', icon: 'fa-flag' },
                { id: 'مصر', name: '🇪🇬 مصر', icon: 'fa-flag' },
                { id: 'الجزائر', name: '🇩🇿 الجزائر', icon: 'fa-flag' },
                { id: 'المغرب', name: '🇲🇦 المغرب', icon: 'fa-flag' },
                { id: 'الكويت', name: '🇰🇼 الكويت', icon: 'fa-flag' },
                { id: 'قطر', name: '🇶🇦 قطر', icon: 'fa-flag' },
                { id: 'لبنان', name: '🇱🇧 لبنان', icon: 'fa-flag' },
                { id: 'العراق', name: '🇮🇶 العراق', icon: 'fa-flag' },
                { id: 'إخبارية', name: '📰 إخبارية', icon: 'fa-newspaper' },
                { id: 'رياضية', name: '⚽ رياضية', icon: 'fa-futbol' },
                { id: 'favorites', name: '❤️ المفضلة', icon: 'fa-heart' }
            ];

            categoriesList.innerHTML = categories.map(cat => `
                <li>
                    <a href="#" class="${cat.id === 'all' ? 'active' : ''}" data-category="${cat.id}">
                        <span class="category-icon"><i class="fas ${cat.icon}"></i></span> ${cat.name}
                    </a>
                </li>
            `).join('');

            // إضافة event listeners للتصنيفات
            categoriesList.querySelectorAll('a').forEach(link => {
                link.addEventListener('click', (e) => {
                    e.preventDefault();
                    const category = e.currentTarget.getAttribute('data-category');
                    switchCategory(category);
                    
                    // تحديث النشاط
                    categoriesList.querySelectorAll('a').forEach(a => a.classList.remove('active'));
                    e.currentTarget.classList.add('active');
                });
            });
        }

        // تبديل التصنيف
        function switchCategory(category) {
            currentCategory = category;
            loadChannels();
        }

        // تحميل القنوات
        function loadChannels() {
            let channelsToShow = [];

            if (currentCategory === 'all') {
                // عرض جميع القنوات
                Object.values(allChannels).forEach(countryChannels => {
                    channelsToShow = channelsToShow.concat(countryChannels);
                });
            } else if (currentCategory === 'favorites') {
                // عرض المفضلة فقط
                channelsToShow = favorites;
            } else {
                // عرض قنوات حسب التصنيف
                channelsToShow = allChannels[currentCategory] || [];
            }

            displayChannels(channelsToShow);
        }

        // عرض القنوات
        function displayChannels(channels) {
            if (channels.length === 0) {
                channelsContent.innerHTML = `
                    <div class="loading">
                        <i class="fas fa-tv"></i>
                        <p>لا توجد قنوات متاحة في هذا التصنيف</p>
                    </div>
                `;
                return;
            }

            // تجميع القنوات حسب الدولة
            const channelsByCountry = {};
            channels.forEach(channel => {
                const country = getChannelCountry(channel.id);
                if (!channelsByCountry[country]) {
                    channelsByCountry[country] = [];
                }
                channelsByCountry[country].push(channel);
            });

            let html = '';

            Object.keys(channelsByCountry).forEach(country => {
                const countryChannels = channelsByCountry[country];
                
                html += `
                    <div class="section-header" style="margin-top: ${html ? '40px' : '0'}">
                        <h2 class="section-title">${country}</h2>
                        <a href="#" class="view-all">عرض الكل <i class="fas fa-arrow-left"></i></a>
                    </div>
                    <div class="channels-grid">
                        ${countryChannels.map(channel => createChannelCard(channel)).join('')}
                    </div>
                `;
            });

            channelsContent.innerHTML = html;
            
            // إضافة event listeners للقنوات
            document.querySelectorAll('.channel-card').forEach((card, index) => {
                const channel = channels[index];
                card.addEventListener('click', (e) => {
                    if (!e.target.classList.contains('favorite-btn')) {
                        openPlayer(channel);
                    }
                });

                const favoriteBtn = card.querySelector('.favorite-btn');
                favoriteBtn.addEventListener('click', () => toggleFavorite(channel, favoriteBtn));
            });

            // إخفاء رسالة التحميل وإظهار المحتوى
            loadingMessage.style.display = 'none';
            channelsContent.style.display = 'block';
        }

        // الحصول على دولة القناة
        function getChannelCountry(channelId) {
            for (const [country, channels] of Object.entries(allChannels)) {
                if (channels.some(ch => ch.id === channelId)) {
                    return country;
                }
            }
            return 'عام';
        }

        // إنشاء كارت القناة
        function createChannelCard(channel) {
            const isFavorite = favorites.some(fav => fav.id === channel.id);
            
            return `
                <div class="channel-card">
                    <div class="channel-logo">${channel.logo}</div>
                    <button class="favorite-btn ${isFavorite ? 'active' : ''}">
                        <i class="${isFavorite ? 'fas' : 'far'} fa-heart"></i>
                    </button>
                    ${channel.quality ? `<div class="quality-badge">${channel.quality}</div>` : ''}
                    <div class="channel-info">
                        <div class="channel-name">${channel.name}</div>
                        <div class="channel-category">
                            <i class="fas fa-tag"></i> ${channel.category}
                        </div>
                        ${channel.isLive ? '<span class="live-badge"><i class="fas fa-circle"></i> مباشر</span>' : ''}
                    </div>
                </div>
            `;
        }

        // فتح مشغل الفيديو
        function openPlayer(channel) {
            playerTitle.textContent = channel.name;
            
            // استخدام فيديو تجريبي (يمكن استبداله بالرابط الحقيقي)
            videoElement.src = "https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4";
            
            videoPlayer.style.display = 'flex';
            videoElement.play().catch(e => {
                console.log("التشغيل التلقائي غير مسموح: ", e);
            });
            
            // تحديث زر المفضلة
            const isFavorite = favorites.some(fav => fav.id === channel.id);
            updateFavoriteButton(isFavorite);
            
            // إضافة/إزالة من المفضلة
            favoriteBtn.onclick = () => {
                toggleFavorite(channel);
                const newIsFavorite = favorites.some(fav => fav.id === channel.id);
                updateFavoriteButton(newIsFavorite);
            };
        }

        // تحديث زر المفضلة
        function updateFavoriteButton(isFavorite) {
            if (isFavorite) {
                favoriteBtn.innerHTML = '<i class="fas fa-heart"></i> إزالة من المفضلة';
            } else {
                favoriteBtn.innerHTML = '<i class="far fa-heart"></i> إضافة إلى المفضلة';
            }
        }

        // إغلاق مشغل الفيديو
        closePlayer.addEventListener('click', () => {
            videoPlayer.style.display = 'none';
            videoElement.pause();
        });

        // إضافة/إزالة من المفضلة
        function toggleFavorite(channel, buttonElement = null) {
            const index = favorites.findIndex(fav => fav.id === channel.id);
            
            if (index === -1) {
                favorites.push(channel);
                if (buttonElement) {
                    buttonElement.classList.add('active');
                    buttonElement.innerHTML = '<i class="fas fa-heart"></i>';
                }
            } else {
                favorites.splice(index, 1);
                if (buttonElement) {
                    buttonElement.classList.remove('active');
                    buttonElement.innerHTML = '<i class="far fa-heart"></i>';
                }
            }
            
            localStorage.setItem('favorites', JSON.stringify(favorites));
            
            // إذا كنا في شاشة المفضلة، قم بتحديث العرض
            if (currentCategory === 'favorites') {
                loadChannels();
            }
        }

        // البحث عن القنوات
        searchInput.addEventListener('input', (e) => {
            const searchTerm = e.target.value.toLowerCase();
            
            if (searchTerm.length < 2) {
                loadChannels();
                return;
            }
            
            let allChannelsList = [];
            Object.values(allChannels).forEach(countryChannels => {
                allChannelsList = allChannelsList.concat(countryChannels);
            });
            
            const filteredChannels = allChannelsList.filter(channel => 
                channel.name.toLowerCase().includes(searchTerm) ||
                channel.category.toLowerCase().includes(searchTerm)
            );
            
            displayChannels(filteredChannels);
        });

        // زر ملء الشاشة
        fullscreenBtn.addEventListener('click', () => {
            if (videoElement.requestFullscreen) {
                videoElement.requestFullscreen();
            } else if (videoElement.webkitRequestFullscreen) {
                videoElement.webkitRequestFullscreen();
            } else if (videoElement.msRequestFullscreen) {
                videoElement.msRequestFullscreen();
            }
        });

        // تهيئة التطبيق
        document.addEventListener('DOMContentLoaded', () => {
            loadCategories();
            loadChannels();
        });
    </script>
</body>
</html>
تطبيق مشاهده قنوات تلفزيونيه 
