# PORTFOLIO
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Piyush Bopche | Electronics, IoT & AI Engineer</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Inter, Space Grotesk & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;700&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
    
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Space Grotesk', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        studio: {
                            bg: '#F8FAFC',
                            surface: '#FFFFFF',
                            border: '#E2E8F0',
                            ink: '#0F172A',
                            muted: '#475569',
                            emerald: '#059669',
                            violet: '#7C3AED',
                            amber: '#D97706'
                        }
                    },
                    animation: {
                        'float': 'float 6s ease-in-out infinite',
                        'blob': 'blob 10s infinite',
                        'shimmer': 'shimmer 2.5s linear infinite',
                        'spin-slow': 'spin 18s linear infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0px)' },
                            '50%': { transform: 'translateY(-12px)' },
                        },
                        blob: {
                            '0%': { transform: 'translate(0px, 0px) scale(1)' },
                            '33%': { transform: 'translate(25px, -35px) scale(1.06)' },
                            '66%': { transform: 'translate(-20px, 20px) scale(0.95)' },
                            '100%': { transform: 'translate(0px, 0px) scale(1)' },
                        },
                        shimmer: {
                            '0%': { backgroundPosition: '-200% 0' },
                            '100%': { backgroundPosition: '200% 0' },
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Clean Light Mode Canvas & Subtle Blueprint Grid */
        body {
            background-color: #F8FAFC;
            color: #0F172A;
            overflow-x: hidden;
        }

        .bg-blueprint-light {
            background-size: 36px 36px;
            background-image: 
                linear-gradient(to right, rgba(15, 23, 42, 0.035) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(15, 23, 42, 0.035) 1px, transparent 1px);
        }

        .text-gradient-light {
            background: linear-gradient(135deg, #059669 0%, #0D9488 45%, #7C3AED 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* Distinct Light-Mode Section Backgrounds */
        .bg-sec-domains {
            background-color: #FFFFFF;
            background-image:
                radial-gradient(circle at 12% 18%, rgba(16, 185, 129, 0.08) 0%, transparent 42%),
                radial-gradient(circle at 88% 82%, rgba(139, 92, 246, 0.08) 0%, transparent 45%),
                radial-gradient(rgba(15, 23, 42, 0.06) 1px, transparent 1px);
            background-size: 100% 100%, 100% 100%, 24px 24px;
        }

        .bg-sec-projects {
            background-color: #F4F7FB;
            background-image:
                linear-gradient(135deg, rgba(16, 185, 129, 0.06) 0%, rgba(124, 58, 237, 0.05) 55%, rgba(245, 158, 11, 0.06) 100%),
                repeating-linear-gradient(45deg, rgba(15, 23, 42, 0.025) 0px, rgba(15, 23, 42, 0.025) 1px, transparent 1px, transparent 22px);
        }

        .bg-sec-mcu {
            background-color: #FAFCFB;
            background-image:
                radial-gradient(circle at 90% 12%, rgba(14, 165, 233, 0.08) 0%, transparent 40%),
                radial-gradient(circle at 8% 88%, rgba(16, 185, 129, 0.08) 0%, transparent 42%),
                linear-gradient(to right, rgba(5, 150, 105, 0.045) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(5, 150, 105, 0.045) 1px, transparent 1px);
            background-size: 100% 100%, 100% 100%, 32px 32px, 32px 32px;
        }

        .bg-sec-mpu {
            background-color: #F6F4FF;
            background-image:
                radial-gradient(circle at 18% 20%, rgba(124, 58, 237, 0.09) 0%, transparent 45%),
                radial-gradient(circle at 85% 78%, rgba(217, 119, 6, 0.07) 0%, transparent 42%),
                radial-gradient(rgba(124, 58, 237, 0.08) 1.25px, transparent 1.25px);
            background-size: 100% 100%, 100% 100%, 20px 20px;
        }

        .bg-sec-certs {
            background-color: #FFFFFF;
            background-image:
                linear-gradient(to bottom, rgba(240, 253, 250, 0.65), rgba(255, 255, 255, 0.92)),
                radial-gradient(circle at 80% 15%, rgba(16, 185, 129, 0.09) 0%, transparent 38%),
                radial-gradient(circle at 15% 85%, rgba(124, 58, 237, 0.07) 0%, transparent 40%);
        }

        .bg-sec-contact {
            background-color: #FFFDF7;
            background-image:
                radial-gradient(circle at 50% 0%, rgba(245, 158, 11, 0.10) 0%, transparent 48%),
                radial-gradient(circle at 10% 90%, rgba(16, 185, 129, 0.07) 0%, transparent 40%),
                radial-gradient(circle at 90% 90%, rgba(124, 58, 237, 0.07) 0%, transparent 40%),
                linear-gradient(to right, rgba(217, 119, 6, 0.03) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(217, 119, 6, 0.03) 1px, transparent 1px);
            background-size: 100% 100%, 100% 100%, 100% 100%, 40px 40px, 40px 40px;
        }

        /* Smooth Interactive Card Lift */
        .card-lift {
            transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.35s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.35s ease;
        }
        .card-lift:hover {
            transform: translateY(-6px);
            border-color: rgba(5, 150, 105, 0.45);
            box-shadow: 0 20px 35px -12px rgba(15, 23, 42, 0.09), 0 8px 16px -8px rgba(5, 150, 105, 0.12);
        }

        /* Scroll Reveal Animation Classes */
        .reveal {
            opacity: 0;
            transform: translateY(24px);
            transition: opacity 0.7s cubic-bezier(0.22, 1, 0.36, 1), transform 0.7s cubic-bezier(0.22, 1, 0.36, 1);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* 3D Tilt Perspective on Hero Portrait */
        .portrait-wrapper {
            perspective: 1000px;
        }
        .portrait-card {
            transition: transform 0.25s ease-out, box-shadow 0.35s ease;
            transform-style: preserve-3d;
        }

        /* Custom Light Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #F1F5F9;
        }
        ::-webkit-scrollbar-thumb {
            background: #CBD5E1;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #059669;
        }
    </style>
</head>
<body class="bg-blueprint-light antialiased selection:bg-emerald-500/20 selection:text-emerald-900">

    <!-- Toast Notification Container (Replaces alert()) -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Navigation Header -->
    <header class="fixed top-0 left-0 right-0 z-40 bg-white/85 backdrop-blur-lg border-b border-slate-200/80 transition-all">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <!-- Brand Logo -->
                <a href="#" class="flex items-center gap-2.5 group">
                    <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-emerald-500 to-violet-600 flex items-center justify-center text-white font-display font-bold text-lg shadow-md shadow-emerald-500/20 group-hover:scale-105 group-hover:rotate-3 transition-all">
                        PB
                    </div>
                    <div>
                        <span class="font-display font-bold text-slate-900 tracking-tight text-lg">Piyush<span class="text-emerald-600">.eng</span></span>
                        <span class="hidden sm:inline-block ml-2 text-[11px] font-mono px-2.5 py-0.5 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200 font-medium">0103EA231038</span>
                    </div>
                </a>

                <!-- Desktop Nav -->
                <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
                    <a href="#about" class="hover:text-emerald-600 transition-colors">Overview</a>
                    <a href="#domains" class="hover:text-emerald-600 transition-colors">Core Domains</a>
                    <a href="#projects" class="hover:text-emerald-600 transition-colors">Engineering Lab</a>
                    <a href="#microcontrollers" class="hover:text-emerald-600 transition-colors">MCUs</a>
                    <a href="#credentials" class="hover:text-emerald-600 transition-colors flex items-center gap-1.5">
                        Credentials
                        <span class="px-2 py-0.5 text-xs font-mono bg-violet-100 text-violet-700 rounded-md font-semibold">21</span>
                    </a>
                </nav>

                <!-- Reusable Gmail Logo SVG Helper -->
                <svg class="hidden" aria-hidden="true">
                    <defs>
                        <g id="gmail-m-logo" viewBox="0 0 24 24">
                            <path fill="#4285F4" d="M2 6.5v11c0 1.1.9 2 2 2h2V9.8l6 4.5 6-4.5V19.5h2c1.1 0 2-.9 2-2v-11c0-1.6-1.8-2.5-3.1-1.5L12 10.5 5.1 5C3.8 4 2 4.9 2 6.5z"/>
                            <path fill="#34A853" d="M18 19.5h2c1.1 0 2-.9 2-2v-11l-4 3v10z"/>
                            <path fill="#FBBC05" d="M6 19.5H4c-1.1 0-2-.9-2-2v-11l4 3v10z"/>
                            <path fill="#EA4335" d="M22 6.5c0-1.6-1.8-2.5-3.1-1.5L12 10.5 5.1 5C3.8 4 2 4.9 2 6.5l10 7.5 10-7.5z"/>
                        </g>
                    </defs>
                </svg>

                <!-- CTA & Mobile Toggle -->
                <div class="flex items-center gap-2.5">
                    <a href="mailto:piyushbopche8@gmail.com" class="hidden lg:inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-white hover:bg-red-50/60 text-slate-800 border border-slate-200 hover:border-red-300 font-semibold text-sm transition-all shadow-sm">
                        <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" aria-hidden="true">
                            <path fill="#EA4335" d="M22 6.5c0-1.6-1.8-2.5-3.1-1.5L12 10.5 5.1 5C3.8 4 2 4.9 2 6.5l10 7.5 10-7.5z"/>
                            <path fill="#4285F4" d="M2 6.5v11c0 1.1.9 2 2 2h2V9.8l6 4.5 6-4.5V19.5h2c1.1 0 2-.9 2-2v-11l-4 3v9.7l-6-4.5-6 4.5V9.8l-4-3z"/>
                            <path fill="#34A853" d="M18 9.5v10h2c1.1 0 2-.9 2-2v-11l-4 3z"/>
                            <path fill="#FBBC05" d="M6 9.5v10H4c-1.1 0-2-.9-2-2v-11l4 3z"/>
                        </svg>
                        Gmail
                    </a>
                    <a href="https://github.com/Piyush9301" target="_blank" rel="noopener noreferrer" class="hidden sm:inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition-all shadow-sm hover:shadow-md">
                        <i class="fa-brands fa-github text-base"></i> GitHub
                    </a>
                    <a href="https://www.linkedin.com/in/piyush-bopche-105489295/" target="_blank" rel="noopener noreferrer" class="hidden sm:inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-[#0A66C2] hover:bg-[#004182] text-white font-semibold text-sm transition-all shadow-sm hover:shadow-md hover:shadow-blue-500/20">
                        <i class="fa-brands fa-linkedin text-base"></i> LinkedIn
                    </a>
                    <a href="https://www.instagram.com/piyushbopche_108?fqnt=cWw0NGs2aGVnOTF4" target="_blank" rel="noopener noreferrer" class="hidden xl:inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-gradient-to-tr from-amber-500 via-pink-600 to-purple-600 hover:opacity-95 text-white font-semibold text-sm transition-all shadow-sm hover:shadow-md">
                        <i class="fa-brands fa-instagram text-base"></i> Instagram
                    </a>
                    <button id="mobile-menu-btn" aria-label="Toggle Menu" class="md:hidden p-2.5 rounded-xl bg-slate-100 border border-slate-200 text-slate-700 hover:text-slate-900">
                        <i class="fa-solid fa-bars text-lg"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Menu Dropdown -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-5 space-y-2 shadow-lg">
            <a href="#about" class="block px-3 py-2.5 rounded-xl text-slate-700 hover:bg-slate-50 hover:text-emerald-600 font-medium">Overview</a>
            <a href="#domains" class="block px-3 py-2.5 rounded-xl text-slate-700 hover:bg-slate-50 hover:text-emerald-600 font-medium">Core Domains</a>
            <a href="#projects" class="block px-3 py-2.5 rounded-xl text-slate-700 hover:bg-slate-50 hover:text-emerald-600 font-medium">Engineering Lab</a>
            <a href="#microcontrollers" class="block px-3 py-2.5 rounded-xl text-slate-700 hover:bg-slate-50 hover:text-emerald-600 font-medium">Microcontrollers Matrix</a>
            <a href="#credentials" class="block px-3 py-2.5 rounded-xl text-slate-700 hover:bg-slate-50 hover:text-emerald-600 font-medium">Verified Credentials (21)</a>
            <a href="mailto:piyushbopche8@gmail.com" class="flex items-center gap-2 px-3 py-2.5 rounded-xl bg-white text-slate-800 border border-slate-200 font-medium text-sm shadow-sm">
                <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" aria-hidden="true">
                    <path fill="#EA4335" d="M22 6.5c0-1.6-1.8-2.5-3.1-1.5L12 10.5 5.1 5C3.8 4 2 4.9 2 6.5l10 7.5 10-7.5z"/>
                    <path fill="#4285F4" d="M6 9.8v9.7l6-4.5 6 4.5V9.8l-6 4.5-6-4.5z"/>
                    <path fill="#34A853" d="M18 9.5v10h2c1.1 0 2-.9 2-2v-11l-4 3z"/>
                    <path fill="#FBBC05" d="M6 9.5v10H4c-1.1 0-2-.9-2-2v-11l4 3z"/>
                </svg>
                <span>piyushbopche8@gmail.com</span>
            </a>
            <div class="grid grid-cols-3 gap-2 pt-2">
                <a href="https://github.com/Piyush9301" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 px-2.5 py-2.5 rounded-xl bg-slate-900 text-white font-semibold text-xs">
                    <i class="fa-brands fa-github"></i> GitHub
                </a>
                <a href="https://www.linkedin.com/in/piyush-bopche-105489295/" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 px-2.5 py-2.5 rounded-xl bg-[#0A66C2] text-white font-semibold text-xs">
                    <i class="fa-brands fa-linkedin"></i> LinkedIn
                </a>
                <a href="https://www.instagram.com/piyushbopche_108?fqnt=cWw0NGs2aGVnOTF4" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 px-2.5 py-2.5 rounded-xl bg-gradient-to-tr from-amber-500 via-pink-600 to-purple-600 text-white font-semibold text-xs">
                    <i class="fa-brands fa-instagram"></i> Insta
                </a>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="about" class="relative pt-28 pb-20 lg:pt-36 lg:pb-28 overflow-hidden">
        <!-- Front-Page Background Banner Layer -->
        <div class="absolute inset-0 z-0 pointer-events-none overflow-hidden">
            <img
                id="hero-bg-banner"
                src="Electrical & Electronics Engineer Banner.png"
                alt="Electrical & Electronics Engineer Banner Background"
                class="w-full h-full object-cover object-center opacity-30 sm:opacity-35 scale-105 transition-transform duration-1000"
                onerror="handleHeroBannerFallback(this)"
            >
            <div class="absolute inset-0 bg-gradient-to-b from-[#F8FAFC]/80 via-[#F8FAFC]/65 to-[#F8FAFC]/95"></div>
        </div>

        <!-- Soft Animated Pastel Background Blobs -->
        <div class="absolute top-16 left-10 w-80 h-80 bg-emerald-200/45 rounded-full blur-3xl animate-blob pointer-events-none z-0"></div>
        <div class="absolute top-32 right-10 w-96 h-96 bg-violet-200/45 rounded-full blur-3xl animate-blob [animation-delay:2s] pointer-events-none z-0"></div>
        <div class="absolute -bottom-10 left-1/3 w-80 h-80 bg-amber-100/60 rounded-full blur-3xl animate-blob [animation-delay:4s] pointer-events-none z-0"></div>

        <!-- Optional Banner File Swap Control -->
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 mb-3 flex justify-end">
            <label for="hero-banner-upload" title="Load or swap front-page background banner" class="cursor-pointer px-3 py-1.5 rounded-xl bg-white/85 hover:bg-white text-slate-700 text-[11px] font-mono font-semibold shadow-sm backdrop-blur-md border border-slate-200/90 flex items-center gap-1.5 transition-all">
                <i class="fa-solid fa-image text-violet-600"></i> BG Banner
                <input type="file" id="hero-banner-upload" accept="image/*" class="hidden" onchange="previewUploadedBanner(event)">
            </label>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                
                <!-- Left Column: Bio & Animated Metrics -->
                <div class="lg:col-span-7 space-y-6 text-center lg:text-left reveal active">
                    <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white border border-emerald-200 shadow-sm text-xs font-mono text-emerald-700 font-medium">
                        <span class="relative flex h-2 w-2">
                            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                            <span class="relative inline-flex rounded-full h-2 w-2 bg-emerald-500"></span>
                        </span>
                        <span>LNCT GROUP OF COLLEGES // B.TECH ENGINEERING</span>
                    </div>

                    <h1 class="font-display text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 leading-[1.12]">
                        Piyush Bopche
                        <span class="block text-2xl sm:text-3xl lg:text-4xl mt-2 text-gradient-light">
                            Embedded Systems, Industrial IoT & AI Architect
                        </span>
                    </h1>

                    <p class="text-slate-600 text-base sm:text-lg max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                        Bridging silicon-level hardware design with intelligent cloud ecosystems. Specialized in <strong class="text-slate-900 font-semibold">VLSI & PCB architecture</strong>, <strong class="text-slate-900 font-semibold">5G/6G Industrial IoT</strong>, <strong class="text-slate-900 font-semibold">CCNA Enterprise Networking</strong>, and <strong class="text-slate-900 font-semibold">Applied AI & Data Science</strong>.
                    </p>

                    <!-- Action Buttons -->
                    <div class="flex flex-wrap items-center justify-center lg:justify-start gap-3.5 pt-2">
                        <a href="https://github.com/Piyush9301" target="_blank" rel="noopener noreferrer" class="group px-5 py-3.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition-all shadow-lg shadow-slate-900/15 hover:-translate-y-0.5 flex items-center gap-2">
                            <i class="fa-brands fa-github text-base group-hover:scale-110 transition-transform"></i> GitHub
                        </a>
                        <a href="https://www.linkedin.com/in/piyush-bopche-105489295/" target="_blank" rel="noopener noreferrer" class="group px-5 py-3.5 rounded-xl bg-[#0A66C2] hover:bg-[#004182] text-white font-semibold text-sm transition-all shadow-lg shadow-blue-600/20 hover:shadow-blue-600/30 hover:-translate-y-0.5 flex items-center gap-2">
                            <i class="fa-brands fa-linkedin text-base group-hover:scale-110 transition-transform"></i> LinkedIn
                        </a>
                        <a href="#credentials" class="group px-5 py-3.5 rounded-xl bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-500 hover:to-teal-500 text-white font-semibold text-sm transition-all shadow-lg shadow-emerald-600/20 hover:shadow-emerald-600/30 hover:-translate-y-0.5 flex items-center gap-2">
                            <i class="fa-solid fa-certificate group-hover:rotate-12 transition-transform"></i> 21 Credentials
                        </a>
                        <a href="#projects" class="px-5 py-3.5 rounded-xl bg-white hover:bg-slate-50 text-slate-800 border border-slate-200 hover:border-violet-300 font-semibold text-sm transition-all shadow-sm hover:-translate-y-0.5 flex items-center gap-2">
                            <i class="fa-solid fa-microchip text-violet-600"></i> Engineering Lab
                        </a>
                    </div>

                    <!-- Verified Animated Counters Bar -->
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 pt-6 border-t border-slate-200/80">
                        <div class="bg-white/90 backdrop-blur-sm p-4 rounded-2xl border border-slate-200/80 shadow-sm card-lift">
                            <div class="font-display text-2xl font-bold text-slate-900"><span class="counter" data-target="21">21</span>+</div>
                            <div class="text-xs font-mono text-slate-500 mt-0.5">Verified Certs</div>
                        </div>
                        <div class="bg-white/90 backdrop-blur-sm p-4 rounded-2xl border border-slate-200/80 shadow-sm card-lift">
                            <div class="font-display text-2xl font-bold text-emerald-600"><span class="counter" data-target="240">240</span>+</div>
                            <div class="text-xs font-mono text-slate-500 mt-0.5">IoT / 5G Hours</div>
                        </div>
                        <div class="bg-white/90 backdrop-blur-sm p-4 rounded-2xl border border-slate-200/80 shadow-sm card-lift">
                            <div class="font-display text-2xl font-bold text-violet-600">NSQF 5</div>
                            <div class="text-xs font-mono text-slate-500 mt-0.5">MeitY Certified</div>
                        </div>
                        <div class="bg-white/90 backdrop-blur-sm p-4 rounded-2xl border border-slate-200/80 shadow-sm card-lift">
                            <div class="font-display text-2xl font-bold text-amber-600">RISC-V</div>
                            <div class="text-xs font-mono text-slate-500 mt-0.5">VLSI Trained</div>
                        </div>
                    </div>
                </div>

                <!-- Right Column: Interactive 3D-Tilt Hero Portrait Card -->
                <div class="lg:col-span-5 flex justify-center portrait-wrapper reveal active">
                    <div id="tilt-card" class="portrait-card relative w-full max-w-sm sm:max-w-md animate-float">
                        <!-- Subtle Decorative Rotating Ring Behind Card -->
                        <div class="absolute -inset-3 bg-gradient-to-tr from-emerald-400/30 via-violet-400/30 to-amber-300/30 rounded-[2rem] blur-xl"></div>
                        
                        <div class="relative rounded-3xl bg-white border border-slate-200/90 overflow-hidden shadow-2xl shadow-slate-900/10">
                            <!-- Top Status Bar inside Frame -->
                            <div class="flex items-center justify-between px-4 py-3 bg-slate-50/90 backdrop-blur-md border-b border-slate-200/80 text-xs font-mono">
                                <span class="text-emerald-700 font-semibold flex items-center gap-1.5">
                                    <i class="fa-solid fa-shield-halved text-emerald-600"></i> SANTORYU_ARCH // V2.6
                                </span>
                                <span class="text-slate-500">0103EA231038</span>
                            </div>

                            <!-- User Portrait Image Container -->
                            <div class="relative aspect-[3/4] w-full bg-slate-900 overflow-hidden group">
                                <img 
                                    id="hero-profile-img"
                                    src="Gemini_Generated_Image_n8oztcn8oztcn8oz.png" 
                                    alt="Piyush Bopche Engineering Portrait" 
                                    class="w-full h-full object-cover object-top transition-transform duration-700 group-hover:scale-105"
                                    onerror="handleImageFallback(this)"
                                >

                                <!-- Photo Swap Button (Allows instant local photo selection if sandbox isolates relative path) -->
                                <label for="photo-upload" title="Swap or load local portrait photo" class="absolute top-3 right-3 z-20 cursor-pointer px-3 py-1.5 rounded-xl bg-white/90 hover:bg-white text-slate-800 text-[11px] font-mono font-semibold shadow-md backdrop-blur-md border border-slate-200 flex items-center gap-1.5 opacity-85 hover:opacity-100 transition-all">
                                    <i class="fa-solid fa-camera text-emerald-600"></i> Photo
                                    <input type="file" id="photo-upload" accept="image/*" class="hidden" onchange="previewUploadedPhoto(event)">
                                </label>

                                <!-- Floating Domain Badges on Image -->
                                <div class="absolute top-3 left-3 z-20 flex flex-col gap-1.5">
                                    <span class="px-2.5 py-1 rounded-lg bg-white/90 backdrop-blur-md text-slate-900 font-mono text-[10px] font-bold shadow-sm border border-white">
                                        ⚡ VLSI & EMBEDDED
                                    </span>
                                    <span class="px-2.5 py-1 rounded-lg bg-white/90 backdrop-blur-md text-emerald-700 font-mono text-[10px] font-bold shadow-sm border border-white">
                                        🌐 5G / CCNA / IoT
                                    </span>
                                </div>

                                <!-- Bottom Clean Glass Card Overlay -->
                                <div class="absolute inset-x-3 bottom-3 p-4 rounded-2xl bg-white/92 backdrop-blur-md border border-white/80 shadow-lg flex items-center justify-between">
                                    <div>
                                        <p class="text-[11px] font-mono font-semibold text-emerald-600 uppercase tracking-wider">Core Stack</p>
                                        <p class="text-sm font-display font-bold text-slate-900">Silicon to Cloud Systems</p>
                                    </div>
                                    <div class="flex -space-x-2">
                                        <span class="w-8 h-8 rounded-full bg-emerald-100 border-2 border-white flex items-center justify-center text-emerald-700 text-xs shadow-sm" title="Embedded & VLSI"><i class="fa-solid fa-microchip"></i></span>
                                        <span class="w-8 h-8 rounded-full bg-violet-100 border-2 border-white flex items-center justify-center text-violet-700 text-xs shadow-sm" title="Networking & 5G"><i class="fa-solid fa-network-wired"></i></span>
                                        <span class="w-8 h-8 rounded-full bg-amber-100 border-2 border-white flex items-center justify-center text-amber-700 text-xs shadow-sm" title="Python & AI"><i class="fa-solid fa-brain"></i></span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- Tri-Domain Engineering Architecture -->
    <section id="domains" class="relative py-20 border-t border-slate-200/80 bg-sec-domains overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="text-center max-w-3xl mx-auto mb-14 reveal">
                <span class="inline-block px-3 py-1 rounded-full bg-emerald-50 border border-emerald-200 text-xs font-mono uppercase tracking-widest text-emerald-700 font-semibold">Tri-Domain Mastery</span>
                <h2 class="font-display text-3xl sm:text-4xl font-bold text-slate-900 mt-3">Engineering Architecture</h2>
                <p class="text-slate-600 text-sm sm:text-base mt-3">
                    A unified engineering skillset spanning physical semiconductor & PCB design, resilient enterprise/5G infrastructure, and applied machine intelligence.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Pillar 1: Silicon & Embedded -->
                <div class="reveal bg-slate-50/70 rounded-3xl p-7 border border-slate-200/90 card-lift relative overflow-hidden group">
                    <div class="w-12 h-12 rounded-2xl bg-emerald-100 border border-emerald-200 flex items-center justify-center text-emerald-700 text-xl mb-6 group-hover:scale-110 group-hover:rotate-6 transition-transform">
                        <i class="fa-solid fa-microchip"></i>
                    </div>
                    <h3 class="font-display text-xl font-bold text-slate-900 mb-2">VLSI, PCB & Embedded</h3>
                    <p class="text-slate-600 text-sm leading-relaxed mb-5">
                        Trained at Maven Silicon & Indeyes on RISC-V architectures, digital logic, schematic/PCB layout, and bare-metal microcontroller firmware.
                    </p>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-2.5 py-1 rounded-lg bg-white text-xs font-mono text-emerald-700 border border-emerald-200/80 font-medium">VLSI & RISC-V</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white text-xs font-mono text-emerald-700 border border-emerald-200/80 font-medium">PCB Design</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white text-xs font-mono text-emerald-700 border border-emerald-200/80 font-medium">Embedded C</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white text-xs font-mono text-emerald-700 border border-emerald-200/80 font-medium">Semiconductors</span>
                    </div>
                </div>

                <!-- Pillar 2: Industrial IoT & 5G Networking -->
                <div class="reveal [transition-delay:120ms] bg-slate-50/70 rounded-3xl p-7 border border-slate-200/90 card-lift relative overflow-hidden group">
                    <div class="w-12 h-12 rounded-2xl bg-violet-100 border border-violet-200 flex items-center justify-center text-violet-700 text-xl mb-6 group-hover:scale-110 group-hover:rotate-6 transition-transform">
                        <i class="fa-solid fa-tower-broadcast"></i>
                    </div>
                    <h3 class="font-display text-xl font-bold text-slate-900 mb-2">IIoT, 5G/6G & CCNA</h3>
                    <p class="text-slate-600 text-sm leading-relaxed mb-5">
                        Certified in Cisco CCNA (Switching, Routing & Wireless) and Reliance Skill India Industry 4.0 systems with 240+ hours of IoT domain specialization.
                    </p>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-2.5 py-1 rounded-lg bg-white text-xs font-mono text-violet-700 border border-violet-200/80 font-medium">CCNA Routing</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white text-xs font-mono text-violet-700 border border-violet-200/80 font-medium">Industry 4.0</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white text-xs font-mono text-violet-700 border border-violet-200/80 font-medium">5G/6G Systems</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white text-xs font-mono text-violet-700 border border-violet-200/80 font-medium">PLC / Control</span>
                    </div>
                </div>

                <!-- Pillar 3: Applied AI & Data Analytics -->
                <div class="reveal [transition-delay:240ms] bg-slate-50/70 rounded-3xl p-7 border border-slate-200/90 card-lift relative overflow-hidden group">
                    <div class="w-12 h-12 rounded-2xl bg-amber-100 border border-amber-200 flex items-center justify-center text-amber-700 text-xl mb-6 group-hover:scale-110 group-hover:rotate-6 transition-transform">
                        <i class="fa-solid fa-code-branch"></i>
                    </div>
                    <h3 class="font-display text-xl font-bold text-slate-900 mb-2">Python, AI & Data Science</h3>
                    <p class="text-slate-600 text-sm leading-relaxed mb-5">
                        Python Essentials 1 & 2 certified alongside Cisco Modern AI, NLP Sentiment Analysis, Data Analytics, and MeitY-NASSCOM NSQF Level 5 IT solution design.
                    </p>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-2.5 py-1 rounded-lg bg-white text-xs font-mono text-amber-700 border border-amber-200/80 font-medium">Python</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white text-xs font-mono text-amber-700 border border-amber-200/80 font-medium">Modern AI / NLP</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white text-xs font-mono text-amber-700 border border-amber-200/80 font-medium">Data Analytics</span>
                        <span class="px-2.5 py-1 rounded-lg bg-white text-xs font-mono text-amber-700 border border-amber-200/80 font-medium">MeitY NSQF-5</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Featured Engineering Projects / Capstone Showcase -->
    <section id="projects" class="relative py-20 border-t border-slate-200/80 bg-sec-projects overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4 reveal">
                <div>
                    <span class="inline-block px-3 py-1 rounded-full bg-violet-50 border border-violet-200 text-xs font-mono uppercase tracking-widest text-violet-700 font-semibold">Applied Systems</span>
                    <h2 class="font-display text-3xl sm:text-4xl font-bold text-slate-900 mt-3">Engineering Lab & Case Studies</h2>
                </div>
                <p class="text-slate-600 text-sm max-w-md">
                    Practical implementations synthesizing hardware design, network telemetry, and intelligent software pipelines.
                </p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- Project 1 -->
                <div class="reveal bg-white rounded-3xl border border-slate-200/90 overflow-hidden card-lift flex flex-col justify-between shadow-sm">
                    <div>
                        <div class="h-44 bg-gradient-to-br from-emerald-50 via-teal-50 to-white p-6 flex flex-col justify-between border-b border-slate-200/70 relative">
                            <div class="flex justify-between items-center">
                                <span class="px-2.5 py-1 rounded-lg bg-emerald-100 text-emerald-800 text-xs font-mono font-semibold border border-emerald-200">IIoT + 5G</span>
                                <i class="fa-solid fa-industry text-emerald-600/40 text-2xl"></i>
                            </div>
                            <h3 class="font-display text-xl font-bold text-slate-900">Smart Factory Telemetry & PLC Node</h3>
                        </div>
                        <div class="p-6 space-y-4">
                            <p class="text-slate-600 text-sm leading-relaxed">
                                Designed an Industrial IoT edge node bridging manufacturing control systems with low-latency wireless telemetry for predictive fault detection.
                            </p>
                            <div class="flex flex-wrap gap-1.5">
                                <span class="text-[11px] font-mono px-2.5 py-0.5 rounded-md bg-slate-100 text-slate-700 font-medium">Embedded C</span>
                                <span class="text-[11px] font-mono px-2.5 py-0.5 rounded-md bg-slate-100 text-slate-700 font-medium">MQTT</span>
                                <span class="text-[11px] font-mono px-2.5 py-0.5 rounded-md bg-slate-100 text-slate-700 font-medium">Custom PCB</span>
                            </div>
                        </div>
                    </div>
                    <div class="px-6 py-4 bg-slate-50/80 border-t border-slate-200/70 flex items-center justify-between text-xs font-mono">
                        <span class="text-emerald-700 font-semibold">STATUS: VALIDATED</span>
                        <button onclick="showToast('Architecture schematic loaded in interactive summary.')" class="text-slate-700 hover:text-emerald-600 font-semibold flex items-center gap-1 transition-colors">
                            Specs <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                        </button>
                    </div>
                </div>

                <!-- Project 2 -->
                <div class="reveal [transition-delay:120ms] bg-white rounded-3xl border border-slate-200/90 overflow-hidden card-lift flex flex-col justify-between shadow-sm">
                    <div>
                        <div class="h-44 bg-gradient-to-br from-violet-50 via-purple-50 to-white p-6 flex flex-col justify-between border-b border-slate-200/70 relative">
                            <div class="flex justify-between items-center">
                                <span class="px-2.5 py-1 rounded-lg bg-violet-100 text-violet-800 text-xs font-mono font-semibold border border-violet-200">CCNA + SECURITY</span>
                                <i class="fa-solid fa-network-wired text-violet-600/40 text-2xl"></i>
                            </div>
                            <h3 class="font-display text-xl font-bold text-slate-900">Enterprise VLAN & Intent-Based Topology</h3>
                        </div>
                        <div class="p-6 space-y-4">
                            <p class="text-slate-600 text-sm leading-relaxed">
                                Multi-subnet enterprise network architecture featuring OSPF dynamic routing, VLAN segmentation, ACL hardening, and wireless controller redundancy.
                            </p>
                            <div class="flex flex-wrap gap-1.5">
                                <span class="text-[11px] font-mono px-2.5 py-0.5 rounded-md bg-slate-100 text-slate-700 font-medium">Cisco IOS</span>
                                <span class="text-[11px] font-mono px-2.5 py-0.5 rounded-md bg-slate-100 text-slate-700 font-medium">OSPF / VLAN</span>
                                <span class="text-[11px] font-mono px-2.5 py-0.5 rounded-md bg-slate-100 text-slate-700 font-medium">Zero-Trust</span>
                            </div>
                        </div>
                    </div>
                    <div class="px-6 py-4 bg-slate-50/80 border-t border-slate-200/70 flex items-center justify-between text-xs font-mono">
                        <span class="text-violet-700 font-semibold">CCNA VERIFIED</span>
                        <button onclick="showToast('Packet Tracer topology metrics copied to clipboard.')" class="text-slate-700 hover:text-violet-600 font-semibold flex items-center gap-1 transition-colors">
                            Topology <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                        </button>
                    </div>
                </div>

                <!-- Project 3 -->
                <div class="reveal [transition-delay:240ms] bg-white rounded-3xl border border-slate-200/90 overflow-hidden card-lift flex flex-col justify-between shadow-sm">
                    <div>
                        <div class="h-44 bg-gradient-to-br from-amber-50 via-orange-50 to-white p-6 flex flex-col justify-between border-b border-slate-200/70 relative">
                            <div class="flex justify-between items-center">
                                <span class="px-2.5 py-1 rounded-lg bg-amber-100 text-amber-800 text-xs font-mono font-semibold border border-amber-200">APPLIED AI + PYTHON</span>
                                <i class="fa-solid fa-brain text-amber-600/40 text-2xl"></i>
                            </div>
                            <h3 class="font-display text-xl font-bold text-slate-900">AI Review Sentiment & Analytics Engine</h3>
                        </div>
                        <div class="p-6 space-y-4">
                            <p class="text-slate-600 text-sm leading-relaxed">
                                Automated Python NLP pipeline for ingesting unstructured customer reviews, extracting sentiment polarity, and visualizing actionable product KPIs.
                            </p>
                            <div class="flex flex-wrap gap-1.5">
                                <span class="text-[11px] font-mono px-2.5 py-0.5 rounded-md bg-slate-100 text-slate-700 font-medium">Python 3</span>
                                <span class="text-[11px] font-mono px-2.5 py-0.5 rounded-md bg-slate-100 text-slate-700 font-medium">NLP Classification</span>
                                <span class="text-[11px] font-mono px-2.5 py-0.5 rounded-md bg-slate-100 text-slate-700 font-medium">Pandas</span>
                            </div>
                        </div>
                    </div>
                    <div class="px-6 py-4 bg-slate-50/80 border-t border-slate-200/70 flex items-center justify-between text-xs font-mono">
                        <span class="text-amber-700 font-semibold">NSQF LEVEL 5</span>
                        <button onclick="showToast('AI pipeline benchmark summary ready.')" class="text-slate-700 hover:text-amber-600 font-semibold flex items-center gap-1 transition-colors">
                            Pipeline <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Microcontrollers Reference Matrix -->
    <section id="microcontrollers" class="relative py-20 border-t border-slate-200/80 bg-sec-mcu overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-10 reveal">
                <div>
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-50 border border-emerald-200 text-xs font-mono text-emerald-700 font-semibold mb-3">
                        <i class="fa-solid fa-cpu"></i> EMBEDDED & SILICON HARDWARE INDEX
                    </div>
                    <h2 class="font-display text-3xl sm:text-4xl font-bold text-slate-900">List of Microcontrollers</h2>
                    <p class="text-slate-600 text-sm sm:text-base mt-2 max-w-3xl">
                        A microcontroller (MCU) is a compact computer integrated into a single chip. It generally contains a processor, memory, and input/output peripherals for real-time embedded control, wireless IoT, and edge compute.
                    </p>
                </div>

                <!-- MCU Search Input -->
                <div class="relative w-full lg:w-80">
                    <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                    <input
                        type="text"
                        id="mcu-search"
                        placeholder="Filter MCU, core, RISC-V, Wi-Fi..."
                        class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm text-slate-900 placeholder-slate-400 focus:outline-none focus:bg-white focus:border-emerald-500 focus:ring-2 focus:ring-emerald-500/20 transition-all"
                    >
                </div>
            </div>

            <!-- MCU Family Tabs -->
            <div class="flex flex-wrap gap-2 mb-8 reveal" id="mcu-filter-buttons">
                <button data-mcu-filter="all" class="mcu-filter-btn px-4 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-900 text-white shadow-sm transition-all">
                    ALL SECTIONS (5)
                </button>
                <button data-mcu-filter="arduino" class="mcu-filter-btn px-4 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-100 text-slate-700 border border-slate-200 hover:border-emerald-400 transition-all">
                    ARDUINO
                </button>
                <button data-mcu-filter="esp" class="mcu-filter-btn px-4 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-100 text-slate-700 border border-slate-200 hover:border-emerald-400 transition-all">
                    ESP
                </button>
                <button data-mcu-filter="stm" class="mcu-filter-btn px-4 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-100 text-slate-700 border border-slate-200 hover:border-emerald-400 transition-all">
                    STM
                </button>
                <button data-mcu-filter="pic" class="mcu-filter-btn px-4 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-100 text-slate-700 border border-slate-200 hover:border-emerald-400 transition-all">
                    PIC
                </button>
                <button data-mcu-filter="specials" class="mcu-filter-btn px-4 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-100 text-slate-700 border border-slate-200 hover:border-emerald-400 transition-all">
                    SPECIALS
                </button>
            </div>

            <!-- Dynamic MCU Groups Container -->
            <div id="mcu-sections" class="space-y-10"></div>

            <!-- Empty MCU Search State -->
            <div id="mcu-empty-state" class="hidden text-center py-14 bg-slate-50 rounded-3xl border border-slate-200 mt-6">
                <i class="fa-solid fa-microchip text-3xl text-slate-400 mb-3"></i>
                <p class="text-slate-800 font-semibold">No matching microcontrollers found</p>
                <p class="text-slate-500 text-sm mt-1">Try searching another part number, architecture, or vendor.</p>
            </div>
        </div>
    </section>

    <!-- Microprocessors & Single-Board Computers (SBCs) Section -->
    <section id="microprocessors" class="relative py-20 border-t border-slate-200/80 bg-sec-mpu overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-10 reveal">
                <div>
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-violet-50 border border-violet-200 text-xs font-mono text-violet-700 font-semibold mb-3">
                        <i class="fa-solid fa-server"></i> MICROPROCESSORS & SINGLE-BOARD COMPUTERS
                    </div>
                    <h2 class="font-display text-3xl sm:text-4xl font-bold text-slate-900">Microprocessors & SBC Platforms</h2>
                    <p class="text-slate-600 text-sm sm:text-base mt-2 max-w-3xl">
                        High-compute application processors and Linux/edge SBC platforms for embedded vision, industrial gateways, AI inference, and edge computing.
                    </p>
                </div>

                <!-- Microprocessor Search Input -->
                <div class="relative w-full lg:w-80">
                    <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                    <input
                        type="text"
                        id="mpu-search"
                        placeholder="Filter SBC, Pi, Rockchip, ARM..."
                        class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-white border border-slate-200 text-sm text-slate-900 placeholder-slate-400 focus:outline-none focus:border-violet-500 focus:ring-2 focus:ring-violet-500/20 transition-all shadow-sm"
                    >
                </div>
            </div>

            <!-- Dynamic Microprocessor Cards Grid -->
            <div id="mpu-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>

            <!-- Empty Microprocessor State -->
            <div id="mpu-empty-state" class="hidden text-center py-14 bg-white rounded-3xl border border-slate-200 mt-6">
                <i class="fa-solid fa-server text-3xl text-slate-400 mb-3"></i>
                <p class="text-slate-800 font-semibold">No matching microprocessors or SBCs found</p>
                <p class="text-slate-500 text-sm mt-1">Try searching another board name or architecture.</p>
            </div>
        </div>
    </section>

    <!-- Verified Certifications Vault (All 21 Credentials) -->
    <section id="credentials" class="relative py-20 border-t border-slate-200/80 bg-sec-certs overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-10 reveal">
                <div>
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-50 border border-emerald-200 text-xs font-mono text-emerald-700 font-semibold mb-3">
                        <i class="fa-solid fa-check-double"></i> AUTHENTICATED CREDENTIAL VAULT
                    </div>
                    <h2 class="font-display text-3xl sm:text-4xl font-bold text-slate-900">Verified Certifications & Training</h2>
                    <p class="text-slate-600 text-sm sm:text-base mt-2 max-w-2xl">
                        Complete portfolio of verified credentials across Cisco Networking Academy, Maven Silicon, Reliance Foundation (Skill India), MeitY-NASSCOM, Indeyes, and Simplilearn.
                    </p>
                </div>

                <!-- Search Control -->
                <div class="flex flex-col sm:flex-row gap-3 w-full lg:w-auto">
                    <div class="relative flex-1 sm:w-72">
                        <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                        <input 
                            type="text" 
                            id="cert-search" 
                            placeholder="Search title, ID, issuer..." 
                            class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm text-slate-900 placeholder-slate-400 focus:outline-none focus:bg-white focus:border-emerald-500 focus:ring-2 focus:ring-emerald-500/20 transition-all"
                        >
                    </div>
                </div>
            </div>

            <!-- Category Filter Pills -->
            <div class="flex flex-wrap gap-2 mb-8 reveal" id="filter-buttons">
                <button data-filter="all" class="filter-btn active px-4 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-900 text-white shadow-sm transition-all">
                    ALL (21)
                </button>
                <button data-filter="iot" class="filter-btn px-4 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-100 text-slate-700 border border-slate-200 hover:border-emerald-400 transition-all">
                    IoT & INDUSTRY 4.0 (6)
                </button>
                <button data-filter="hardware" class="filter-btn px-4 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-100 text-slate-700 border border-slate-200 hover:border-emerald-400 transition-all">
                    VLSI, PCB & EMBEDDED (4)
                </button>
                <button data-filter="ai" class="filter-btn px-4 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-100 text-slate-700 border border-slate-200 hover:border-emerald-400 transition-all">
                    AI, DATA & PYTHON (9)
                </button>
                <button data-filter="network" class="filter-btn px-4 py-2 rounded-xl text-xs font-mono font-semibold bg-slate-100 text-slate-700 border border-slate-200 hover:border-emerald-400 transition-all">
                    CCNA NETWORKING (2)
                </button>
            </div>

            <!-- Dynamic Certificate Grid -->
            <div id="cert-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
                <!-- Populated by JavaScript -->
            </div>

            <!-- Empty Search State -->
            <div id="empty-state" class="hidden text-center py-16 bg-slate-50 rounded-3xl border border-slate-200">
                <i class="fa-solid fa-folder-open text-4xl text-slate-400 mb-3"></i>
                <p class="text-slate-800 font-semibold">No matching certifications found</p>
                <p class="text-slate-500 text-sm mt-1">Try clearing your search query or switching categories.</p>
            </div>
        </div>
    </section>

    <!-- Contact & Footer -->
    <footer id="contact" class="relative border-t border-slate-200/80 bg-sec-contact pt-16 pb-12 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <!-- Upper-Bottom Dedication & Spiritual Tribute Image -->
            <div class="mb-10 reveal active">
                <div class="max-w-4xl mx-auto rounded-3xl bg-white border border-slate-200/90 p-3 sm:p-4 shadow-md shadow-slate-900/5">
                    <div class="flex items-center justify-between px-2 pb-3 text-[11px] font-mono text-slate-500">
                        <span class="font-semibold text-amber-700 flex items-center gap-1.5">
                            <i class="fa-solid fa-om text-amber-600"></i> || श्री सीताराम ||
                        </span>
                        <label for="bottom-tribute-upload" title="Load or swap image locally" class="cursor-pointer px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold transition-colors flex items-center gap-1">
                            <i class="fa-solid fa-camera text-emerald-600"></i> Change Image
                            <input type="file" id="bottom-tribute-upload" accept="image/*" class="hidden" onchange="previewBottomTributePhoto(event)">
                        </label>
                    </div>
                    <div class="overflow-hidden rounded-2xl bg-slate-950 border border-slate-200/70">
                        <img
                            id="bottom-tribute-img"
                            src="श्री सीताराम .jpg"
                            alt="|| श्री सीताराम || गायत्री गुरु एवं दीक्षागुरु"
                            class="w-full h-auto max-h-[520px] object-contain mx-auto block transition-transform duration-500 hover:scale-[1.01]"
                            onerror="handleBottomImageFallback(this)"
                        >
                    </div>
                </div>
            </div>

            <div class="reveal bg-gradient-to-br from-white via-emerald-50/40 to-violet-50/40 rounded-3xl p-8 sm:p-12 border border-slate-200 shadow-lg shadow-slate-900/5 flex flex-col lg:flex-row items-center justify-between gap-8">
                <div class="space-y-3 text-center lg:text-left max-w-xl">
                    <span class="text-xs font-mono text-emerald-700 font-semibold uppercase tracking-wider">Open to Engineering Roles & Research</span>
                    <h2 class="font-display text-2xl sm:text-3xl font-bold text-slate-900">Ready to build resilient hardware & intelligent systems?</h2>
                    <p class="text-sm text-slate-600 flex items-center justify-center lg:justify-start gap-2">
                        <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" aria-hidden="true">
                            <path fill="#EA4335" d="M22 6.5c0-1.6-1.8-2.5-3.1-1.5L12 10.5 5.1 5C3.8 4 2 4.9 2 6.5l10 7.5 10-7.5z"/>
                            <path fill="#4285F4" d="M6 9.8v9.7l6-4.5 6 4.5V9.8l-6 4.5-6-4.5z"/>
                            <path fill="#34A853" d="M18 9.5v10h2c1.1 0 2-.9 2-2v-11l-4 3z"/>
                            <path fill="#FBBC05" d="M6 9.5v10H4c-1.1 0-2-.9-2-2v-11l4 3z"/>
                        </svg>
                        <span>Direct Gmail: <a href="mailto:piyushbopche8@gmail.com" class="font-mono font-semibold text-emerald-700 hover:underline">piyushbopche8@gmail.com</a></span>
                    </p>
                </div>
                <div class="flex flex-col sm:flex-row flex-wrap items-center justify-center gap-3 w-full lg:w-auto">
                    <a href="mailto:piyushbopche8@gmail.com" class="w-full sm:w-auto px-5 py-3.5 rounded-xl bg-white hover:bg-red-50/50 text-slate-900 border border-slate-300 hover:border-red-300 font-semibold text-sm transition-all flex items-center justify-center gap-2 shadow-sm hover:-translate-y-0.5">
                        <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" aria-hidden="true">
                            <path fill="#EA4335" d="M22 6.5c0-1.6-1.8-2.5-3.1-1.5L12 10.5 5.1 5C3.8 4 2 4.9 2 6.5l10 7.5 10-7.5z"/>
                            <path fill="#4285F4" d="M6 9.8v9.7l6-4.5 6 4.5V9.8l-6 4.5-6-4.5z"/>
                            <path fill="#34A853" d="M18 9.5v10h2c1.1 0 2-.9 2-2v-11l-4 3z"/>
                            <path fill="#FBBC05" d="M6 9.5v10H4c-1.1 0-2-.9-2-2v-11l4 3z"/>
                        </svg>
                        Open Gmail
                    </a>
                    <a href="https://github.com/Piyush9301" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto px-5 py-3.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition-all flex items-center justify-center gap-2 shadow-lg shadow-slate-900/15 hover:-translate-y-0.5">
                        <i class="fa-brands fa-github text-base"></i> GitHub Repos
                    </a>
                    <a href="https://www.linkedin.com/in/piyush-bopche-105489295/" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto px-5 py-3.5 rounded-xl bg-[#0A66C2] hover:bg-[#004182] text-white font-semibold text-sm transition-all flex items-center justify-center gap-2 shadow-lg shadow-blue-600/20 hover:-translate-y-0.5">
                        <i class="fa-brands fa-linkedin text-base"></i> LinkedIn
                    </a>
                    <a href="https://www.instagram.com/piyushbopche_108?fqnt=cWw0NGs2aGVnOTF4" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto px-5 py-3.5 rounded-xl bg-gradient-to-tr from-amber-500 via-pink-600 to-purple-600 hover:opacity-95 text-white font-semibold text-sm transition-all flex items-center justify-center gap-2 shadow-lg shadow-pink-600/20 hover:-translate-y-0.5">
                        <i class="fa-brands fa-instagram text-base"></i> Instagram
                    </a>
                    <button onclick="copyProfileSummary()" class="w-full sm:w-auto px-5 py-3.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-sm transition-all flex items-center justify-center gap-2 shadow-lg shadow-emerald-600/20 hover:-translate-y-0.5">
                        <i class="fa-regular fa-copy"></i> Copy Summary
                    </button>
                </div>
            </div>

            <div class="mt-12 pt-8 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500 font-mono">
                <div>© 2026 PIYUSH BOPCHE // ENROLLMENT: 0103EA231038</div>
                <div class="flex flex-wrap items-center justify-center gap-5">
                    <a href="mailto:piyushbopche8@gmail.com" class="text-slate-800 hover:underline font-semibold flex items-center gap-1.5">
                        <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" aria-hidden="true">
                            <path fill="#EA4335" d="M22 6.5c0-1.6-1.8-2.5-3.1-1.5L12 10.5 5.1 5C3.8 4 2 4.9 2 6.5l10 7.5 10-7.5z"/>
                            <path fill="#4285F4" d="M6 9.8v9.7l6-4.5 6 4.5V9.8l-6 4.5-6-4.5z"/>
                            <path fill="#34A853" d="M18 9.5v10h2c1.1 0 2-.9 2-2v-11l-4 3z"/>
                            <path fill="#FBBC05" d="M6 9.5v10H4c-1.1 0-2-.9-2-2v-11l4 3z"/>
                        </svg>
                        piyushbopche8@gmail.com
                    </a>
                    <a href="https://github.com/Piyush9301" target="_blank" rel="noopener noreferrer" class="text-slate-800 hover:underline font-semibold flex items-center gap-1.5">
                        <i class="fa-brands fa-github"></i> github.com/Piyush9301
                    </a>
                    <a href="https://www.linkedin.com/in/piyush-bopche-105489295/" target="_blank" rel="noopener noreferrer" class="text-[#0A66C2] hover:underline font-semibold flex items-center gap-1.5">
                        <i class="fa-brands fa-linkedin"></i> /in/piyush-bopche-105489295
                    </a>
                    <a href="https://www.instagram.com/piyushbopche_108?fqnt=cWw0NGs2aGVnOTF4" target="_blank" rel="noopener noreferrer" class="text-pink-600 hover:underline font-semibold flex items-center gap-1.5">
                        <i class="fa-brands fa-instagram"></i> @piyushbopche_108
                    </a>
                    <span>LNCT GROUP OF COLLEGES</span>
                </div>
            </div>
        </div>
    </footer>

    <!-- Interactive Certificate Inspection Modal -->
    <div id="cert-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/50 backdrop-blur-sm">
        <div class="bg-white border border-slate-200 rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl relative">
            <button id="close-modal" aria-label="Close Modal" class="absolute top-5 right-5 w-9 h-9 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-600 hover:text-slate-900 flex items-center justify-center transition-colors">
                <i class="fa-solid fa-xmark"></i>
            </button>

            <div id="modal-badge" class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-mono font-semibold mb-4"></div>
            <h3 id="modal-title" class="font-display text-2xl font-bold text-slate-900 leading-snug"></h3>
            <p id="modal-issuer" class="text-emerald-700 font-semibold text-sm mt-1"></p>

            <div class="mt-6 space-y-3 bg-slate-50 p-4 rounded-2xl border border-slate-200/80 text-sm">
                <div class="flex justify-between py-1 border-b border-slate-200/70">
                    <span class="text-slate-500">Recipient</span>
                    <span class="text-slate-900 font-semibold">Piyush Bopche</span>
                </div>
                <div class="flex justify-between py-1 border-b border-slate-200/70">
                    <span class="text-slate-500">Completion / Issue Date</span>
                    <span id="modal-date" class="text-slate-900 font-mono font-medium"></span>
                </div>
                <div class="flex justify-between items-center py-1">
                    <span class="text-slate-500">Verification ID</span>
                    <div class="flex items-center gap-2">
                        <code id="modal-id" class="text-xs font-mono bg-emerald-50 text-emerald-700 px-2.5 py-1 rounded-md border border-emerald-200 font-semibold"></code>
                        <button id="copy-cert-id-btn" class="p-1.5 rounded-lg bg-white hover:bg-slate-100 border border-slate-200 text-slate-600 hover:text-slate-900" title="Copy ID">
                            <i class="fa-regular fa-copy text-xs"></i>
                        </button>
                    </div>
                </div>
            </div>

            <p id="modal-details" class="text-slate-600 text-xs leading-relaxed mt-4"></p>

            <div class="mt-6 flex justify-end">
                <button id="modal-done-btn" class="px-5 py-2.5 rounded-xl bg-slate-900 hover:bg-emerald-600 text-white font-semibold text-sm transition-colors">
                    Close Verification
                </button>
            </div>
        </div>
    </div>

    <!-- JavaScript Application Logic -->
    <script>
        // Complete dataset of Piyush Bopche's 21 verified credentials
        const certifications = [
            {
                title: "Industry 4.0 Application with 5G and 6G Systems",
                issuer: "Reliance Foundation Skilling Academy / Skill India (NSDC)",
                category: "iot",
                date: "01 Jul 2026",
                certId: "SKILL-INDIA-90HRS-010726",
                details: "90-Hour intensive skilling certification authorized by Skill India Digital Hub covering next-gen 5G/6G industrial connectivity and smart manufacturing."
            },
            {
                title: "IoT Domain Specialist Foundation Course",
                issuer: "Reliance Foundation Skilling Academy / Skill India (NSDC)",
                category: "iot",
                date: "10 Jun 2026",
                certId: "SKILL-INDIA-150HRS-100626",
                details: "150-Hour comprehensive foundation program covering end-to-end IoT sensor architectures, edge protocols, and industrial deployment."
            },
            {
                title: "Semiconductors - VLSI & Embedded Systems Overview",
                issuer: "Maven Silicon (RISC-V Training Partner)",
                category: "hardware",
                date: "09 Jan 2026",
                certId: "MSUID: 9921046736",
                details: "Certified by CEO Sivakumar PR; covers semiconductor design flow, RISC-V processor fundamentals, and VLSI/Embedded integration."
            },
            {
                title: "6 Weeks Training on Embedded Systems",
                issuer: "INDEYES",
                category: "hardware",
                date: "15 Jul 2025",
                certId: "INT10212",
                details: "Hands-on 6-week industrial training (1 June – 15 July 2025) focused on microcontroller programming, hardware interfacing, and real-time systems."
            },
            {
                title: "CCNA: Switching, Routing, and Wireless Essentials",
                issuer: "Cisco Networking Academy (LNCT Group of College)",
                category: "network",
                date: "07 Jun 2026",
                certId: "d9b4a462-4f19-4596-9770-8bef071374f2",
                details: "Instructor: Vivek Kumar. Covers VLANs, inter-VLAN routing, STP, EtherChannel, DHCPv4/v6, and enterprise WLAN configuration."
            },
            {
                title: "CCNA: Introduction to Networks",
                issuer: "Cisco Networking Academy (LNCT Group of College)",
                category: "network",
                date: "03 Jun 2026",
                certId: "69f596f7-3689-4136-9851-2d2622f19486",
                details: "Instructor: Vivek Kumar. Covers OSI/TCP-IP models, IPv4/IPv6 subnetting, Ethernet switching, and foundational router security."
            },
            {
                title: "Experiential Learning: Essentials of Solution Development in IT",
                issuer: "MeitY-NASSCOM FutureSkills Prime (Govt. of India)",
                category: "ai",
                date: "17 Mar 2025",
                certId: "FSP/2026/1703/24896",
                details: "Aligned to NOS (SSC/N8149) NSQF Level 5. Scored 30/30 in Grand Assessment & 9/10 in Brainstorming & Ideation (Total: 74/100)."
            },
            {
                title: "Industrial IoT and Control Systems in Manufacturing",
                issuer: "Cisco Networking Academy",
                category: "iot",
                date: "29 May 2026",
                certId: "cd190ad9-a7c6-47af-86ae-4bb5d0aa5c8f",
                details: "Signed by Director Lynn Bloomer. Covers SCADA, PLC control loops, industrial networking protocols, and operational technology security."
            },
            {
                title: "Data Analytics Essentials",
                issuer: "Cisco Networking Academy (LNCT Group of College)",
                category: "ai",
                date: "08 Jun 2026",
                certId: "80af76fd-9ed4-4067-90b8-93b5416c5de1",
                details: "Instructor: Rakeshwari Agrawal. Covers data cleaning, statistical transformation, SQL querying, and executive dashboard storytelling."
            },
            {
                title: "Python Essentials 2",
                issuer: "Cisco Networking Academy & Python Institute",
                category: "ai",
                date: "07 Jun 2026",
                certId: "af168aa5-6eb9-4eb2-a460-29e8b7b71dfe",
                details: "Instructor: Rakeshwari Agrawal. Covers object-oriented programming (OOP), modules, packages, exception handling, and file I/O in Python."
            },
            {
                title: "Python Essentials 1",
                issuer: "Cisco Networking Academy & Python Institute",
                category: "ai",
                date: "06 Jun 2026",
                certId: "11356022-9659-4e21-85b2-a3cf6f4bdbf3",
                details: "Instructor: Shashank Shandliya. Covers core Python syntax, data structures, algorithmic thinking, and control flow."
            },
            {
                title: "Apply AI: Analyze Customer Reviews (Track A)",
                issuer: "Cisco Networking Academy (LNCT Group of College)",
                category: "ai",
                date: "20 May 2026",
                certId: "4a3f9664-70cd-438f-9ea0-148de050ef6a",
                details: "Instructor: Rakeshwari Agrawal. Practical natural language processing and sentiment analysis workflow on customer review datasets."
            },
            {
                title: "Apply AI: Analyze Customer Reviews (Track B)",
                issuer: "Cisco Networking Academy (LNCT Group of College)",
                category: "ai",
                date: "07 Jun 2026",
                certId: "8cc52701-50d7-472a-ba73-64174fe01391",
                details: "Instructor: Shashank Shandliya. Applied AI text classification, prompt engineering, and automated insight extraction."
            },
            {
                title: "Introduction to Modern AI (Track A)",
                issuer: "Cisco Networking Academy (LNCT Group of College)",
                category: "ai",
                date: "19 May 2026",
                certId: "75eebd6b-c4b5-41e0-b692-a4145bc0f59d",
                details: "Instructor: Rakeshwari Agrawal. Covers neural networks, computer vision, generative AI architectures, and ethical AI deployment."
            },
            {
                title: "Introduction to Modern AI (Track B)",
                issuer: "Cisco Networking Academy (LNCT Group of College)",
                category: "ai",
                date: "07 Jun 2026",
                certId: "b56783a8-8e6b-4dc1-a3cb-1899b7165064",
                details: "Instructor: Shashank Shandliya. Foundations of machine learning, large language models, and AI-assisted workflows."
            },
            {
                title: "Introduction to Data Science",
                issuer: "Cisco Networking Academy (LNCT Group of College)",
                category: "ai",
                date: "20 May 2026",
                certId: "66c8ac19-0315-4dde-98e4-21206cc070fd",
                details: "Instructor: Shashank Shandliya. Covers data collection, exploratory data analysis, predictive modeling, and big data ecosystems."
            },
            {
                title: "PCB Design Course",
                issuer: "Simplilearn SkillUp",
                category: "hardware",
                date: "19 Jul 2025",
                certId: "8653313",
                details: "Covers multi-layer printed circuit board schematic capture, component footprint design, trace routing, and Gerber fabrication output."
            },
            {
                title: "VLSI Course",
                issuer: "Simplilearn SkillUp",
                category: "hardware",
                date: "17 Jul 2025",
                certId: "8640497",
                details: "Covers CMOS logic design, RTL synthesis, digital IC verification methodologies, and semiconductor manufacturing basics."
            },
            {
                title: "Introduction to IoT and Digital Transformation",
                issuer: "Cisco Networking Academy (Global)",
                category: "iot",
                date: "29 May 2026",
                certId: "03e725d0-f353-491f-a2ea-c9dac8712f37",
                details: "Signed by Director Lynn Bloomer. Covers intent-based networking, automated sensor networks, and enterprise digital transformation."
            },
            {
                title: "Introduction to IoT & Digital Transformation (EdCreate)",
                issuer: "Cisco Networking Academy / EdCreate Foundation",
                category: "iot",
                date: "06 Jan 2026",
                certId: "CISCO-EDCREATE-060126",
                details: "Instructor: Naveen Kumar. Verified badge credential covering IoT business impact, AI automation, and digitized network security."
            },
            {
                title: "Introduction to IoT",
                issuer: "Simplilearn SkillUp",
                category: "iot",
                date: "19 Jul 2025",
                certId: "8653568",
                details: "Foundational training on embedded IoT microcontrollers, cloud telemetry platforms, and smart connected devices."
            }
        ];

        const categoryMeta = {
            iot: { label: "IoT & Industry 4.0", color: "emerald", icon: "fa-satellite-dish" },
            hardware: { label: "VLSI, PCB & Embedded", color: "amber", icon: "fa-microchip" },
            ai: { label: "AI, Data & Python", color: "violet", icon: "fa-brain" },
            network: { label: "CCNA Networking", color: "sky", icon: "fa-network-wired" }
        };

        const certGrid = document.getElementById('cert-grid');
        const emptyState = document.getElementById('empty-state');
        const searchInput = document.getElementById('cert-search');
        const filterBtns = document.querySelectorAll('.filter-btn');

        let currentFilter = 'all';
        let currentQuery = '';

        // Graceful SVG illustration fallback + local upload handler for hero portrait
        function handleImageFallback(imgEl) {
            const svgGraphic = `
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 800" width="600" height="800">
                    <defs>
                        <linearGradient id="bgGrad" x1="0" y1="0" x2="1" y2="1">
                            <stop offset="0%" stop-color="#064E3B"/>
                            <stop offset="50%" stop-color="#0F172A"/>
                            <stop offset="100%" stop-color="#3B0764"/>
                        </linearGradient>
                        <linearGradient id="bladeEmerald" x1="0" y1="0" x2="1" y2="1">
                            <stop offset="0%" stop-color="#34D399"/>
                            <stop offset="100%" stop-color="#059669"/>
                        </linearGradient>
                        <linearGradient id="bladeViolet" x1="1" y1="0" x2="0" y2="1">
                            <stop offset="0%" stop-color="#A78BFA"/>
                            <stop offset="100%" stop-color="#7C3AED"/>
                        </linearGradient>
                    </defs>
                    <rect width="600" height="800" fill="url(#bgGrad)"/>
                    <circle cx="300" cy="310" r="190" fill="none" stroke="#10B981" stroke-opacity="0.25" stroke-width="2" stroke-dasharray="10 8"/>
                    <circle cx="300" cy="310" r="150" fill="none" stroke="#8B5CF6" stroke-opacity="0.35" stroke-width="2"/>
                    <!-- Crossed Energy Blades -->
                    <line x1="70" y1="120" x2="530" y2="540" stroke="url(#bladeEmerald)" stroke-width="8" stroke-linecap="round"/>
                    <line x1="530" y1="120" x2="70" y2="540" stroke="url(#bladeViolet)" stroke-width="8" stroke-linecap="round"/>
                    <!-- Stylized Engineer Silhouette -->
                    <circle cx="300" cy="275" r="56" fill="#1E293B" stroke="#34D399" stroke-width="3"/>
                    <rect x="266" y="258" width="68" height="20" rx="6" fill="#0F172A" stroke="#10B981" stroke-width="2"/>
                    <path d="M190 540 C190 410, 410 410, 410 540 Z" fill="#1E293B" stroke="#A78BFA" stroke-width="3"/>
                    <text x="300" y="610" text-anchor="middle" fill="#FFFFFF" font-family="sans-serif" font-weight="bold" font-size="28">PIYUSH BOPCHE</text>
                    <text x="300" y="642" text-anchor="middle" fill="#6EE7B7" font-family="monospace" font-size="14">CLICK "PHOTO" ABOVE TO LOAD PORTRAIT</text>
                </svg>
            `;
            imgEl.onerror = null;
            imgEl.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svgGraphic);
        }

        function previewUploadedPhoto(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                document.getElementById('hero-profile-img').src = e.target.result;
                showToast('Portrait photo updated successfully!');
            };
            reader.readAsDataURL(file);
        }

        function handleHeroBannerFallback(bannerEl) {
            const svgBanner = `
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 700" width="1600" height="700">
                    <defs>
                        <linearGradient id="bannerBg" x1="0" y1="0" x2="1" y2="1">
                            <stop offset="0%" stop-color="#FAF7F2"/>
                            <stop offset="60%" stop-color="#F1F5F9"/>
                            <stop offset="100%" stop-color="#E0E7FF"/>
                        </linearGradient>
                    </defs>
                    <rect width="1600" height="700" fill="url(#bannerBg)"/>
                    <path d="M0 540 Q 400 470, 820 535 T 1600 500 L 1600 700 L 0 700 Z" fill="#CBD5E1" fill-opacity="0.45"/>
                    <path d="M0 580 Q 460 520, 920 575 T 1600 550 L 1600 700 L 0 700 Z" fill="#94A3B8" fill-opacity="0.28"/>
                    <rect x="1320" y="210" width="76" height="76" rx="10" fill="#64748B" fill-opacity="0.22" stroke="#475569" stroke-opacity="0.35" stroke-width="3"/>
                    <polyline points="1358,210 1358,90 1520,90" fill="none" stroke="#475569" stroke-opacity="0.25" stroke-width="3"/>
                    <polyline points="1396,248 1470,248 1530,308 1530,430" fill="none" stroke="#475569" stroke-opacity="0.25" stroke-width="3"/>
                </svg>
            `;
            bannerEl.onerror = null;
            bannerEl.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svgBanner);
        }

        function previewUploadedBanner(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                const bannerImg = document.getElementById('hero-bg-banner');
                if (bannerImg) {
                    bannerImg.src = e.target.result;
                    showToast('Front-page background banner updated!');
                }
            };
            reader.readAsDataURL(file);
        }

        function handleBottomImageFallback(imgEl) {
            const fallbackSvg = `
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 500" width="1200" height="500">
                    <defs>
                        <linearGradient id="tributeBg" x1="0" y1="0" x2="1" y2="1">
                            <stop offset="0%" stop-color="#FFFBEB"/>
                            <stop offset="50%" stop-color="#FEF3C7"/>
                            <stop offset="100%" stop-color="#FFEDD5"/>
                        </linearGradient>
                    </defs>
                    <rect width="1200" height="500" fill="url(#tributeBg)"/>
                    <rect x="24" y="24" width="1152" height="452" rx="24" fill="none" stroke="#D97706" stroke-width="3" stroke-dasharray="10 8"/>
                    <text x="600" y="190" text-anchor="middle" fill="#B45309" font-family="sans-serif" font-weight="bold" font-size="44">|| श्री सीताराम ||</text>
                    <text x="600" y="255" text-anchor="middle" fill="#78350F" font-family="sans-serif" font-weight="bold" font-size="28">|| गायत्री गुरु || &nbsp;&nbsp;&nbsp;&nbsp; || दीक्षागुरु ||</text>
                    <text x="600" y="315" text-anchor="middle" fill="#475569" font-family="monospace" font-size="16">Click "Change Image" above to load श्री सीताराम .jpg locally</text>
                </svg>
            `;
            imgEl.onerror = null;
            imgEl.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(fallbackSvg);
        }

        function previewBottomTributePhoto(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                document.getElementById('bottom-tribute-img').src = e.target.result;
                showToast('Bottom image updated successfully!');
            };
            reader.readAsDataURL(file);
        }

        // Render certificates with staggered entry animation
        function renderCertificates() {
            const filtered = certifications.filter(cert => {
                const matchesCategory = currentFilter === 'all' || cert.category === currentFilter;
                const q = currentQuery.toLowerCase();
                const matchesQuery = 
                    cert.title.toLowerCase().includes(q) ||
                    cert.issuer.toLowerCase().includes(q) ||
                    cert.certId.toLowerCase().includes(q);
                return matchesCategory && matchesQuery;
            });

            certGrid.innerHTML = '';

            if (filtered.length === 0) {
                emptyState.classList.remove('hidden');
                return;
            } else {
                emptyState.classList.add('hidden');
            }

            filtered.forEach((cert, index) => {
                const meta = categoryMeta[cert.category];
                const badgeColors = {
                    emerald: "bg-emerald-50 text-emerald-700 border-emerald-200",
                    amber: "bg-amber-50 text-amber-700 border-amber-200",
                    violet: "bg-violet-50 text-violet-700 border-violet-200",
                    sky: "bg-sky-50 text-sky-700 border-sky-200"
                };

                const card = document.createElement('div');
                card.style.animationDelay = `${Math.min(index * 45, 400)}ms`;
                card.className = "bg-white rounded-2xl p-5 border border-slate-200/90 card-lift flex flex-col justify-between cursor-pointer group shadow-sm animate-[fadeInUp_0.45s_ease-out_both]";
                card.innerHTML = `
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-mono font-semibold border ${badgeColors[meta.color]}">
                                <i class="fa-solid ${meta.icon}"></i> ${meta.label}
                            </span>
                            <span class="text-[11px] font-mono text-slate-400">${cert.date}</span>
                        </div>
                        <h3 class="font-display font-bold text-slate-900 text-base group-hover:text-emerald-600 transition-colors leading-snug">
                            ${cert.title}
                        </h3>
                        <p class="text-xs text-slate-500 mt-1.5 line-clamp-1">${cert.issuer}</p>
                    </div>
                    <div class="mt-5 pt-3 border-t border-slate-100 flex items-center justify-between text-xs font-mono">
                        <span class="text-slate-400 truncate max-w-[180px]" title="${cert.certId}">ID: ${cert.certId}</span>
                        <span class="text-emerald-600 font-semibold group-hover:translate-x-1 transition-transform flex items-center gap-1">
                            Verify <i class="fa-solid fa-chevron-right text-[10px]"></i>
                        </span>
                    </div>
                `;

                card.addEventListener('click', () => openCertModal(cert));
                certGrid.appendChild(card);
            });
        }

        // Filter Button Handling
        filterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                filterBtns.forEach(b => {
                    b.classList.remove('bg-slate-900', 'text-white', 'shadow-sm');
                    b.classList.add('bg-slate-100', 'text-slate-700', 'border', 'border-slate-200');
                });
                btn.classList.remove('bg-slate-100', 'text-slate-700', 'border', 'border-slate-200');
                btn.classList.add('bg-slate-900', 'text-white', 'shadow-sm');
                
                currentFilter = btn.dataset.filter;
                renderCertificates();
            });
        });

        // Search Input Handling
        searchInput.addEventListener('input', (e) => {
            currentQuery = e.target.value;
            renderCertificates();
        });

        // Modal Logic
        const modal = document.getElementById('cert-modal');
        const closeModalBtn = document.getElementById('close-modal');
        const modalDoneBtn = document.getElementById('modal-done-btn');
        const copyCertIdBtn = document.getElementById('copy-cert-id-btn');
        let activeCertId = '';

        function openCertModal(cert) {
            const meta = categoryMeta[cert.category];
            const modalBadge = document.getElementById('modal-badge');
            modalBadge.className = "inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-mono font-semibold mb-4 bg-emerald-50 text-emerald-700 border border-emerald-200";
            modalBadge.innerHTML = `<i class="fa-solid ${meta.icon}"></i> ${meta.label}`;

            document.getElementById('modal-title').textContent = cert.title;
            document.getElementById('modal-issuer').textContent = cert.issuer;
            document.getElementById('modal-date').textContent = cert.date;
            document.getElementById('modal-id').textContent = cert.certId;
            document.getElementById('modal-details').textContent = cert.details;
            activeCertId = cert.certId;

            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeCertModal() {
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        closeModalBtn.addEventListener('click', closeCertModal);
        modalDoneBtn.addEventListener('click', closeCertModal);
        modal.addEventListener('click', (e) => {
            if (e.target === modal) closeCertModal();
        });

        copyCertIdBtn.addEventListener('click', () => {
            copyTextToClipboard(activeCertId, `Copied Credential ID: ${activeCertId}`);
        });

        // Safe Clipboard Helper
        function copyTextToClipboard(text, message) {
            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand('copy');
                showToast(message);
            } catch (err) {
                showToast('Unable to copy text.');
            }
            document.body.removeChild(textarea);
        }

        function copyProfileSummary() {
            const summary = `Piyush Bopche (Enrollment: 0103EA231038) — LNCT Group of Colleges | Email: piyushbopche8@gmail.com | GitHub: https://github.com/Piyush9301 | LinkedIn: https://www.linkedin.com/in/piyush-bopche-105489295/ | Instagram: https://www.instagram.com/piyushbopche_108?fqnt=cWw0NGs2aGVnOTF4 | Verified in VLSI & RISC-V (Maven Silicon), CCNA Networking, Industry 4.0 & 5G/6G IoT (240+ hrs, Reliance Skill India), MeitY-NASSCOM NSQF Level 5, Python & Modern AI (Cisco).`;
            copyTextToClipboard(summary, 'Engineering profile, Gmail, GitHub, LinkedIn & Instagram copied!');
        }

        // Microcontrollers Reference Data & Renderer (Arduino, ESP, STM, PIC, Specials)
        const mcuGroups = [
            {
                key: "arduino",
                badge: "ARDUINO",
                subtitle: "AVR, ARM & High-Speed Arduino Hardware Platforms",
                accent: "emerald",
                items: [
                    { name: "Arduino Uno", core: "ATmega328P", spec: "8-bit AVR • Classic Prototyping MCU" },
                    { name: "Arduino Mega 2560", core: "ATmega2560", spec: "8-bit AVR • High I/O & Multi-Serial MCU" },
                    { name: "Arduino Nano", core: "ATmega328P", spec: "8-bit AVR • Compact Breadboard MCU" },
                    { name: "Arduino Leonardo", core: "ATmega32U4", spec: "8-bit AVR • Native USB HID Controller" },
                    { name: "Arduino Micro", core: "ATmega32U4", spec: "8-bit AVR • Mini Native USB MCU" },
                    { name: "Arduino Nano 33 BLE", core: "nRF52840", spec: "32-bit ARM • Bluetooth Low Energy MCU" },
                    { name: "Arduino GIGA R1", core: "STM32H747XI", spec: "32-bit ARM • Dual-Core High-Performance MCU" }
                ]
            },
            {
                key: "esp",
                badge: "ESP",
                subtitle: "Tensilica, Xtensa & RISC-V Wireless SoC Family",
                accent: "violet",
                items: [
                    { name: "ESP8266", core: "Tensilica L106", spec: "Wi-Fi • Compact IoT Telemetry MCU" },
                    { name: "ESP32", core: "Xtensa LX6", spec: "Wi-Fi + Bluetooth • Dual-Core Wireless SoC" },
                    { name: "ESP32-S2", core: "Xtensa LX7", spec: "Wi-Fi • USB OTG & Secure IoT MCU" },
                    { name: "ESP32-S3", core: "Xtensa LX7", spec: "Wi-Fi + BLE • AI Acceleration & Vector Math" },
                    { name: "ESP32-C3", core: "RISC-V", spec: "Wi-Fi + BLE • Open RISC-V IoT MCU" },
                    { name: "ESP32-C6", core: "RISC-V", spec: "Wi-Fi 6 + BLE + Zigbee/Thread • Multi-Protocol" },
                    { name: "ESP32-P4", core: "RISC-V", spec: "High-performance applications • Media & HMI MCU" }
                ]
            },
            {
                key: "stm",
                badge: "STM",
                subtitle: "STMicroelectronics ARM Cortex-M Real-Time Microcontrollers",
                accent: "sky",
                items: [
                    { name: "STM32F103C8T6", core: "ARM Cortex-M3", spec: "32-bit ARM Cortex-M3 • Blue Pill Mainstream MCU" },
                    { name: "STM32F407VG", core: "ARM Cortex-M4", spec: "32-bit ARM Cortex-M4 • DSP & FPU Industrial MCU" },
                    { name: "STM32F103", core: "ARM Cortex-M3", spec: "32-bit ARM Cortex-M3 • General-Purpose Embedded" },
                    { name: "STM32F411CEU6", core: "ARM Cortex-M4", spec: "32-bit ARM Cortex-M4 • High-Speed Black Pill MCU" },
                    { name: "STM32H743ZI", core: "ARM Cortex-M7", spec: "32-bit ARM Cortex-M7 • High-Frequency Compute MCU" },
                    { name: "STM32G431", core: "ARM Cortex-M4", spec: "32-bit ARM Cortex-M4 • Analog & Motor Control" },
                    { name: "STM32L476", core: "ARM Cortex-M4", spec: "32-bit ARM Cortex-M4 • Ultra-Low-Power MCU" }
                ]
            },
            {
                key: "pic",
                badge: "PIC",
                subtitle: "Microchip PIC & PIC32 Embedded Controllers",
                accent: "amber",
                items: [
                    { name: "PIC16F877A", core: "Microchip", spec: "8-bit PIC Mid-Range • Classic Industrial MCU" },
                    { name: "PIC18F4550", core: "Microchip", spec: "8-bit PIC • Full-Speed USB Embedded MCU" },
                    { name: "PIC32MX", core: "Microchip", spec: "32-bit MIPS M4K • High-Throughput PIC MCU" }
                ]
            },
            {
                key: "specials",
                badge: "SPECIALS",
                subtitle: "Specialized AVR, ARM, RISC-V, BLE & Ultra-Low-Power MCUs",
                accent: "emerald",
                items: [
                    { name: "ATmega328P", core: "Microchip", spec: "8-bit AVR • Classic Embedded Core" },
                    { name: "ATmega2560", core: "Microchip", spec: "8-bit AVR • High-Pin-Count Controller" },
                    { name: "MSP430", core: "Texas Instruments", spec: "16-bit • Ultra-Low-Power Sensing MCU" },
                    { name: "RP2040", core: "Raspberry Pi", spec: "Dual-core ARM Cortex-M0+ • Programmable I/O (PIO)" },
                    { name: "RP2350", core: "Raspberry Pi", spec: "Dual-core ARM Cortex-M33 / RISC-V • Secure Edge MCU" },
                    { name: "nRF52840", core: "Nordic Semiconductor", spec: "32-bit ARM Cortex-M4F • BLE 5 / Thread / Zigbee" },
                    { name: "LPC1768", core: "NXP", spec: "32-bit ARM Cortex-M3 • Ethernet, CAN & USB MCU" },
                    { name: "SAMD21", core: "Microchip", spec: "32-bit ARM Cortex-M0+ • Low-Power Embedded MCU" }
                ]
            }
        ];

        const mcuSectionsEl = document.getElementById('mcu-sections');
        const mcuEmptyEl = document.getElementById('mcu-empty-state');
        const mcuSearchInput = document.getElementById('mcu-search');
        const mcuFilterBtns = document.querySelectorAll('.mcu-filter-btn');

        let activeMcuFilter = 'all';
        let activeMcuQuery = '';

        function renderMicrocontrollers() {
            const q = activeMcuQuery.trim().toLowerCase();
            mcuSectionsEl.innerHTML = '';
            let totalVisibleCards = 0;

            const accentPillMap = {
                emerald: "bg-emerald-50 text-emerald-700 border-emerald-200",
                violet: "bg-violet-50 text-violet-700 border-violet-200",
                sky: "bg-sky-50 text-sky-700 border-sky-200",
                amber: "bg-amber-50 text-amber-700 border-amber-200"
            };

            const accentCoreTextMap = {
                emerald: "text-emerald-700",
                violet: "text-violet-700",
                sky: "text-sky-700",
                amber: "text-amber-700"
            };

            mcuGroups.forEach(group => {
                if (activeMcuFilter !== 'all' && activeMcuFilter !== group.key) return;

                const matchedItems = group.items.filter(item => {
                    if (!q) return true;
                    return (
                        item.name.toLowerCase().includes(q) ||
                        item.core.toLowerCase().includes(q) ||
                        item.spec.toLowerCase().includes(q) ||
                        group.badge.toLowerCase().includes(q)
                    );
                });

                if (matchedItems.length === 0) return;
                totalVisibleCards += matchedItems.length;

                const sectionBlock = document.createElement('div');
                sectionBlock.className = "rounded-3xl bg-slate-50/75 border border-slate-200/90 p-5 sm:p-6 shadow-sm";

                const cardsHtml = matchedItems.map((item, idx) => `
                    <div style="animation-delay: ${Math.min(idx * 35, 280)}ms" class="bg-white rounded-2xl p-5 border border-slate-200/90 card-lift shadow-sm flex flex-col justify-between animate-[fadeInUp_0.45s_ease-out_both]">
                        <div>
                            <div class="flex items-center justify-between gap-2 mb-3">
                                <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-mono font-semibold border ${accentPillMap[group.accent]}">
                                    <i class="fa-solid fa-microchip"></i> ${group.badge}
                                </span>
                                <span class="text-[11px] font-mono text-slate-400">MCU</span>
                            </div>
                            <h4 class="font-display font-bold text-slate-900 text-lg">${item.name}</h4>
                            <p class="text-xs font-mono font-semibold ${accentCoreTextMap[group.accent]} mt-1.5">${item.core}</p>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2.5 leading-relaxed">${item.spec}</p>
                        </div>
                        <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between text-[11px] font-mono text-slate-500">
                            <span>EMBEDDED HARDWARE</span>
                            <span class="font-semibold ${accentCoreTextMap[group.accent]}">READY</span>
                        </div>
                    </div>
                `).join('');

                sectionBlock.innerHTML = `
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-5 mb-5 border-b border-slate-200/80">
                        <div>
                            <div class="flex items-center gap-2.5">
                                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-mono font-bold border ${accentPillMap[group.accent]}">
                                    <i class="fa-solid fa-microchip"></i> ${group.badge} SECTION
                                </span>
                                <span class="text-xs font-mono text-slate-500">${matchedItems.length} controller${matchedItems.length === 1 ? '' : 's'}</span>
                            </div>
                            <p class="text-xs sm:text-sm text-slate-600 mt-2">${group.subtitle}</p>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
                        ${cardsHtml}
                    </div>
                `;

                mcuSectionsEl.appendChild(sectionBlock);
            });

            if (totalVisibleCards === 0) {
                mcuEmptyEl.classList.remove('hidden');
            } else {
                mcuEmptyEl.classList.add('hidden');
            }
        }

        mcuFilterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                mcuFilterBtns.forEach(b => {
                    b.classList.remove('bg-slate-900', 'text-white', 'shadow-sm');
                    b.classList.add('bg-slate-100', 'text-slate-700', 'border', 'border-slate-200');
                });
                btn.classList.remove('bg-slate-100', 'text-slate-700', 'border', 'border-slate-200');
                btn.classList.add('bg-slate-900', 'text-white', 'shadow-sm');

                activeMcuFilter = btn.dataset.mcuFilter;
                renderMicrocontrollers();
            });
        });

        mcuSearchInput.addEventListener('input', (e) => {
            activeMcuQuery = e.target.value;
            renderMicrocontrollers();
        });

        // Microprocessors & SBCs Dataset & Renderer
        const microprocessors = [
            { name: "Raspberry Pi Zero 2 W", soc: "Broadcom BCM2710A1 (Quad-core Cortex-A53)", role: "Compact Linux & Wireless Edge Node", badge: "Raspberry Pi" },
            { name: "Raspberry Pi 3B+", soc: "Broadcom BCM2837B0 (Quad-core Cortex-A53)", role: "Embedded Linux, Dual-Band Wi-Fi & PoE Ready", badge: "Raspberry Pi" },
            { name: "Raspberry Pi 4", soc: "Broadcom BCM2711 (Quad-core Cortex-A72)", role: "High-Throughput Edge Compute & Dual 4K", badge: "Raspberry Pi" },
            { name: "Raspberry Pi 5", soc: "Broadcom BCM2712 (Quad-core Cortex-A76)", role: "Next-Gen Edge AI, PCIe & Real-Time I/O", badge: "Raspberry Pi" },
            { name: "BeagleBone Black", soc: "TI AM3358 Sitara (ARM Cortex-A8 + PRUs)", role: "Industrial Control & Real-Time PRU I/O", badge: "Texas Instruments" },
            { name: "Orange Pi", soc: "Allwinner / Rockchip ARM SoCs", role: "Cost-Effective SBC for Linux & Edge Apps", badge: "SBC Platform" },
            { name: "Banana Pi", soc: "Allwinner / MediaTek / Amlogic ARM SoCs", role: "Networking, NAS & Smart Gateway SBC", badge: "SBC Platform" },
            { name: "Radxa ROCK", soc: "Rockchip ARM Cortex-A55 / A76 SoCs", role: "Edge AI, NPU Acceleration & Workstation SBC", badge: "Rockchip" },
            { name: "Khadas VIM", soc: "Amlogic ARM SoCs with Neural NPU", role: "Embedded AI Inference & Media SBC", badge: "Amlogic" },
            { name: "ODROID", soc: "Samsung Exynos / Amlogic ARM SoCs", role: "High-Performance Compute & Robotics SBC", badge: "Hardkernel" }
        ];

        const mpuGridEl = document.getElementById('mpu-grid');
        const mpuEmptyEl = document.getElementById('mpu-empty-state');
        const mpuSearchInput = document.getElementById('mpu-search');
        let activeMpuQuery = '';

        function renderMicroprocessors() {
            const q = activeMpuQuery.trim().toLowerCase();
            const filtered = microprocessors.filter(item => {
                if (!q) return true;
                return (
                    item.name.toLowerCase().includes(q) ||
                    item.soc.toLowerCase().includes(q) ||
                    item.role.toLowerCase().includes(q) ||
                    item.badge.toLowerCase().includes(q)
                );
            });

            mpuGridEl.innerHTML = '';

            if (filtered.length === 0) {
                mpuEmptyEl.classList.remove('hidden');
                return;
            }
            mpuEmptyEl.classList.add('hidden');

            filtered.forEach((mpu, idx) => {
                const card = document.createElement('div');
                card.style.animationDelay = `${Math.min(idx * 40, 320)}ms`;
                card.className = "bg-white rounded-2xl p-5 border border-slate-200/90 card-lift shadow-sm flex flex-col justify-between animate-[fadeInUp_0.45s_ease-out_both]";
                card.innerHTML = `
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-[11px] font-mono font-semibold bg-violet-50 text-violet-700 border border-violet-200">
                                <i class="fa-solid fa-server"></i> ${mpu.badge}
                            </span>
                            <span class="text-[11px] font-mono text-slate-400">MPU / SBC</span>
                        </div>
                        <h3 class="font-display font-bold text-slate-900 text-lg">${mpu.name}</h3>
                        <p class="text-xs font-mono text-emerald-700 mt-1.5">${mpu.soc}</p>
                        <p class="text-xs sm:text-sm text-slate-600 mt-2.5 leading-relaxed">${mpu.role}</p>
                    </div>
                    <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between text-[11px] font-mono text-slate-500">
                        <span>LINUX / EDGE READY</span>
                        <span class="text-violet-600 font-semibold">VERIFIED</span>
                    </div>
                `;
                mpuGridEl.appendChild(card);
            });
        }

        mpuSearchInput.addEventListener('input', (e) => {
            activeMpuQuery = e.target.value;
            renderMicroprocessors();
        });

        // Toast Notification Helper (Replaces native alert())
        function showToast(message) {
            const container = document.getElementById('toast-container');
            if (!container) return;

            const toast = document.createElement('div');
            toast.className = "pointer-events-auto flex items-center gap-2.5 px-4 py-3 rounded-xl bg-slate-900 text-white text-xs sm:text-sm font-medium shadow-xl border border-slate-700/80 transition-all duration-300 opacity-0 translate-y-2";
            toast.innerHTML = `
                <i class="fa-solid fa-circle-check text-emerald-400 text-base shrink-0"></i>
                <span>${message}</span>
            `;

            container.appendChild(toast);

            requestAnimationFrame(() => {
                toast.classList.remove('opacity-0', 'translate-y-2');
            });

            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => {
                    if (toast.parentNode) toast.parentNode.removeChild(toast);
                }, 300);
            }, 3000);
        }

        // Mobile Menu Toggle
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        if (mobileMenuBtn && mobileMenu) {
            mobileMenuBtn.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });
            mobileMenu.querySelectorAll('a').forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                });
            });
        }

        // Scroll Reveal Observer
        const revealObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                    revealObserver.unobserve(entry.target);
                }
            });
        }, { threshold: 0.12 });

        document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));

        // 3D Tilt Effect on Hero Portrait Card
        const tiltCard = document.getElementById('tilt-card');
        if (tiltCard) {
            tiltCard.addEventListener('mousemove', (e) => {
                const rect = tiltCard.getBoundingClientRect();
                const x = (e.clientX - rect.left) / rect.width - 0.5;
                const y = (e.clientY - rect.top) / rect.height - 0.5;
                const rotateX = (-y * 10).toFixed(2);
                const rotateY = (x * 10).toFixed(2);
                tiltCard.style.transform = `rotateX(${rotateX}deg) rotateY(${rotateY}deg)`;
            });

            tiltCard.addEventListener('mouseleave', () => {
                tiltCard.style.transform = 'rotateX(0deg) rotateY(0deg)';
            });
        }

        // Initial Render
        renderMicrocontrollers();
        renderMicroprocessors();
        renderCertificates();
    </script>
</body>
</html>
