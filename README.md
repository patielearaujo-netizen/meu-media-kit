<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Luli Sams - Media Kit Oficial</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        :root {
            --bg-main: #fafafa;
            --bg-card: #ffffff;
            --text-main: #18181b;
            --text-muted: #71717a;
            --border-color: #e4e4e7;
            --primary: #f43f5e;
            --primary-hover: #e11d48;
        }

        .dark-mode {
            --bg-main: #09090b;
            --bg-card: #141416;
            --text-main: #f4f4f5;
            --text-muted: #a1a1aa;
            --border-color: #27272a;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Plus Jakarta Sans', sans-serif;
            transition: background-color 0.3s, border-color 0.3s;
        }

        body {
            background-color: var(--bg-main);
            color: var(--text-main);
            overflow-x: hidden;
        }

        /* Header / Navbar */
        header {
            position: sticky;
            top: 0;
            z-index: 50;
            background-color: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(8px);
            border-b: 1px solid var(--border-color);
        }
        .dark-mode header {
            background-color: rgba(9, 9, 11, 0.8);
        }
        .nav-container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo-area {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.25rem;
            font-weight: 900;
            color: var(--primary);
            letter-spacing: 0.05em;
        }
        .badge {
            font-size: 0.75rem;
            padding: 0.2rem 0.6rem;
            background: #ffe4e6;
            color: #b91c1c;
            border-radius: 9999px;
            font-weight: 600;
        }
        .dark-mode .badge {
            background: rgba(159, 18, 57, 0.3);
            color: #fda4af;
        }
        nav {
            display: flex;
            gap: 1.5rem;
        }
        nav button {
            background: none;
            border: none;
            color: var(--text-main);
            font-size: 0.875rem;
            font-weight: 500;
            cursor: pointer;
        }
        nav button.active {
            color: var(--primary);
            font-weight: 700;
        }
        .theme-toggle {
            background: none;
            border: none;
            cursor: pointer;
            color: var(--text-main);
            padding: 0.5rem;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Hero Section */
        .hero {
            max-width: 1100px;
            margin: 3rem auto 2rem;
            padding: 0 1rem;
            text-align: center;
            position: relative;
        }
        .blur-bg {
            position: absolute;
            top: -20px;
            left: 50%;
            transform: translateX(-50%);
            width: 250px;
            height: 250px;
            background: rgba(244, 63, 94, 0.15);
            filter: blur(60px);
            border-radius: 50%;
            z-index: -1;
        }
        .avatar-container {
            position: relative;
            width: 120px;
            height: 120px;
            margin: 0 auto 1.5rem;
        }
        .avatar-ring {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            padding: 4px;
            background: linear-gradient(to top right, #f43f5e, #ec4899, #f59e0b);
        }
        .avatar-img-box {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            overflow: hidden;
            background: #e4e4e7;
            border: 2px solid white;
        }
        .dark-mode .avatar-img-box {
            border-color: #09090b;
        }
        .avatar-img-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .avatar-badge {
            position: absolute;
            bottom: 4px;
            right: 4px;
            background: var(--primary);
            color: white;
            padding: 0.4rem;
            border-radius: 50%;
            border: 2px solid white;
            display: flex;
        }
        .dark-mode .avatar-badge {
            border-color: #09090b;
        }
        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            font-weight: 900;
            margin-bottom: 0.5rem;
        }
        .hero p {
            color: var(--text-muted);
            max-width: 500px;
            margin: 0 auto 1.5rem;
            font-size: 0.95rem;
            line-height: 1.5;
        }
        .tags {
            display: flex;
            justify-content: center;
            gap: 0.5rem;
            flex-wrap: wrap;
            margin-bottom: 2rem;
        }
        .tag {
            font-size: 0.75rem;
            font-weight: 600;
            padding: 0.4rem 0.8rem;
            background: rgba(0,0,0,0.05);
            border-radius: 9999px;
        }
        .dark-mode .tag {
            background: rgba(255,255,255,0.08);
        }

        /* Stats Grid */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(3, 110px);
            gap: 1rem;
            justify-content: center;
            max-width: 500px;
            margin: 0 auto 2rem;
            background: var(--bg-card);
            padding: 1rem;
            border-radius: 1rem;
            border: 1px solid var(--border-color);
        }
        .stat-item h3 {
            font-family: 'Playfair Display', serif;
            color: var(--primary);
            font-size: 1.25rem;
            font-weight: 900;
        }
        .stat-item span {
            font-size: 0.65rem;
            font-weight: 700;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 0.05em;
        }

        /* Main Container */
        main {
            max-width: 1100px;
            margin: 0 auto;
            padding: 0 1rem 5rem;
        }
        .tab-content {
            display: none;
        }
        .tab-content.active {
            display: block;
        }

        /* Portfolio Grid Layout */
        .portfolio-split {
            display: grid;
            grid-template-columns: 1fr;
            gap: 2.5rem;
            align-items: center;
        }
        @media (min-width: 768px) {
            .portfolio-split {
                grid-template-columns: 1fr 1fr;
            }
        }
        .about-text h2 {
            font-family: 'Playfair Display', serif;
            font-size: 1.75rem;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        .about-text p {
            color: var(--text-muted);
            font-size: 0.95rem;
            line-height: 1.6;
            margin-bottom: 1rem;
        }
        .highlight-box {
            background: rgba(244, 63, 94, 0.05);
            border: 1px solid rgba(244, 63, 94, 0.15);
            padding: 1rem;
            border-radius: 0.75rem;
            margin-top: 1.5rem;
        }
        .highlight-box h4 {
            color: var(--primary);
            font-size: 0.85rem;
            font-weight: 700;
            margin-bottom: 0.25rem;
            display: flex;
            align-items: center;
            gap: 0.25rem;
        }
        .highlight-box p {
            font-size: 0.8rem;
            margin: 0;
        }

        /* iPad Mockup */
        .mockup-container {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .ipad-frame {
            width: 100%;
            max-width: 320px;
            background: #18181b;
            border-radius: 2rem;
            padding: 1rem;
            box-shadow: 0 20px 25px -5px rgba(0,0,0,0.1);
            border: 4px solid #27272a;
            position: relative;
        }
        .ipad-camera {
            position: absolute;
            top: 6px;
            left: 50%;
            transform: translateX(-50%);
            width: 40px;
            height: 6px;
            background: #27272a;
            border-radius: 9999px;
        }
        .ipad-screen {
            background: #000;
            border-radius: 1.25rem;
            overflow: hidden;
            aspect-ratio: 9/16;
            display: flex;
            flex-direction: column;
            position: relative;
        }
        .ipad-header {
            background: #18181b;
            color: white;
            padding: 0.5rem 1rem;
            font-size: 0.65rem;
            font-weight: 700;
            display: flex;
            justify-content: space-between;
        }
        .ipad-content {
            flex: 1;
            position: relative;
            overflow: hidden;
        }
        .ipad-content img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .ipad-overlay {
            position: absolute;
            bottom: 0.75rem;
            left: 0.75rem;
            right: 0.75rem;
            background: rgba(0,0,0,0.8);
            backdrop-filter: blur(4px);
            padding: 0.75rem;
            border-radius: 0.75rem;
            color: white;
        }
        .ipad-overlay h5 {
            font-size: 0.75rem;
            font-weight: 700;
            margin-bottom: 0.25rem;
        }
        .ipad-overlay p {
            font-size: 0.65rem;
            color: #d4d4d8;
        }

        /* Simulador Layout */
        .section-header {
            text-align: center;
            margin-bottom: 2rem;
        }
        .section-header h2 {
            font-family: 'Playfair Display', serif;
            font-size: 2rem;
        }
        .section-header p {
            color: var(--text-muted);
            font-size: 0.9rem;
        }
        .simulador-split {
            display: grid;
            grid-template-columns: 1fr;
            gap: 2rem;
        }
        @media (min-width: 768px) {
            .simulador-split {
                grid-template-columns: 2fr 1fr;
            }
        }
        .services-list {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }
        .service-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            padding: 1.25rem;
            border-radius: 1rem;
            cursor: pointer;
            display: flex;
            gap: 1rem;
            align-items: start;
        }
        .service-card.selected {
            border-color: var(--primary);
            background: rgba(244, 63, 94, 0.02);
        }
        .service-icon {
            padding: 0.5rem;
            background: var(--bg-main);
            border-radius: 0.5rem;
            color: var(--text-muted);
        }
        .service-card.selected .service-icon {
            background: var(--primary);
            color: white;
        }
        .service-info {
            flex: 1;
        }
        .service-title-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 0.25rem;
        }
        .service-info h3 {
            font-size: 0.95rem;
            font-weight: 700;
        }
        .checkbox-mock {
            width: 18px;
            height: 18px;
            border: 2px solid var(--border-color);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .service-card.selected .checkbox-mock {
            background: var(--primary);
            border-color: var(--primary);
        }
        .service-card.selected .checkbox-mock::after {
            content: '✓';
            color: white;
            font-size: 0.65rem;
            font-weight: bold;
        }
        .service-desc {
            font-size: 0.
