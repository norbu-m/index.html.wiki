<!DOCTYPE html>
<html lang="bo" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ནོར་བུ་གློག་ཀླད་ཤེས་བྱ་ཀུན་འདུས། - Norbu Computer Learning Hub</title>
    
    <!-- Google Fonts for Clean Tibetan Script Rendering -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Jomolhari&family=Noto+Sans+Tibetan:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        sapphire: {
                            50: '#eff6ff',
                            100: '#dbeafe',
                            700: '#1d4ed8',
                            800: '#1e40af',
                            900: '#1e3a8a',
                            950: '#172554',
                        },
                        gold: {
                            50: '#fffbeb',
                            100: '#fef3c7',
                            500: '#f59e0b',
                            600: '#d97706',
                            700: '#b45309',
                        }
                    },
                    fontFamily: {
                        sans: ['"Noto Sans Tibetan"', 'sans-serif'],
                        serif: ['"Jomolhari"', 'serif'],
                    }
                }
            }
        }
    </script>

    <!-- Custom Styles for Tibetan Typography & Subtle Traditional Motifs -->
    <style>
        body {
            font-family: 'Noto Sans Tibetan', sans-serif;
            background-color: #F8FAFC;
            color: #1E293B;
            line-height: 1.95;
            letter-spacing: 0.01em;
        }
        h1, h2, h3, .tibetan-heading {
            font-family: 'Jomolhari', 'Noto Sans Tibetan', serif;
            line-height: 1.7;
        }
        /* Subtle Tibetan Endless Knot / Geometric Border Accent */
        .tibetan-border-top {
            background-image: repeating-linear-gradient(
                90deg,
                #D97706 0px,
                #D97706 16px,
                #1E3A8A 16px,
                #1E3A8A 32px,
                #B91C1C 32px,
                #B91C1C 48px
            );
            height: 5px;
        }
        .tibetan-card-pattern {
            background-image: radial-gradient(#1e3a8a12 1px, transparent 1px);
            background-size: 16px 16px;
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #F1F5F9;
        }
        ::-webkit-scrollbar-thumb {
            background: #94A3B8;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #64748B;
        }
    </style>
</head>
<body class="antialiased selection:bg-gold-500 selection:text-white">

    <!-- Top Decorative Tibetan Motif Strip -->
    <div class="tibetan-border-top w-full"></div>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between py-3 gap-3">
                
                <!-- Logo & Site Title -->
                <div class="flex items-center justify-between">
                    <a href="#home" class="flex items-center gap-3 group">
                        <!-- Custom Norbu (Jewel & Lotus) SVG Icon -->
                        <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-sapphire-900 to-sapphire-700 flex items-center justify-center shadow-md group-hover:scale-105 transition-transform border border-gold-500/40">
                            <svg class="w-7 h-7 text-gold-500" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <!-- Center Jewel -->
                                <path d="M32 8L42 22L32 36L22 22L32 8Z" fill="#F59E0B" stroke="#FEF3C7" stroke-width="2"/>
                                <!-- Left & Right Jewels -->
                                <path d="M18 24L25 34L18 44L11 34L18 24Z" fill="#D97706" stroke="#FEF3C7" stroke-width="1.5"/>
                                <path d="M46 24L53 34L46 44L39 34L46 24Z" fill="#D97706" stroke="#FEF3C7" stroke-width="1.5"/>
                                <!-- Lotus Base -->
                                <path d="M12 48C20 43 44 43 52 48C46 55 18 55 12 48Z" fill="#3B82F6" stroke="#DBEAFE" stroke-width="1.5"/>
                                <path d="M22 46C27 42 37 42 42 46" stroke="#FBBF24" stroke-width="2" stroke-linecap="round"/>
                            </svg>
                        </div>
                        <div>
                            <h1 class="text-xl sm:text-2xl font-bold text-sapphire-900 tracking-wide">ནོར་བུ་གློག་ཀླད་ཤེས་བྱ་ཀུན་འདུས།</h1>
                            <p class="text-xs text-slate-500 hidden sm:block">བོད་ཡིག་གློག་ཀླད་སློབ་སྦྱོང་དང་ལག་རྩལ་ལམ་སྟོན་དྲ་ཚིགས།</p>
                        </div>
                    </a>

                    <!-- Mobile Menu Button -->
                    <button id="mobile-menu-btn" aria-label="དཀར་ཆག་ཁ་ཕྱེ་བ།" class="lg:hidden p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-none border border-slate-200">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                        </svg>
                    </button>
                </div>

                <!-- Navigation Links & Live Search -->
                <div id="nav-container" class="hidden lg:flex flex-col lg:flex-row lg:items-center gap-3 lg:gap-5 pt-2 lg:pt-0 border-t lg:border-t-0 border-slate-100">
                    <nav class="flex flex-wrap items-center gap-1 sm:gap-2 text-sm sm:text-base font-medium">
                        <a href="#home" class="px-3 py-2 rounded-lg text-sapphire-900 hover:bg-sapphire-50 transition-colors">མདུན་ངོས།</a>
                        <a href="#basics" class="px-3 py-2 rounded-lg text-slate-700 hover:text-sapphire-900 hover:bg-sapphire-50 transition-colors">གློག་ཀླད་བེད་སྤྱོད་གཏོང་སྟངས།</a>
                        <a href="#software" class="px-3 py-2 rounded-lg text-slate-700 hover:text-sapphire-900 hover:bg-sapphire-50 transition-colors">མཉེན་ཆས་ལམ་སྟོན།</a>
                        <a href="#troubleshooting" class="px-3 py-2 rounded-lg text-slate-700 hover:text-sapphire-900 hover:bg-sapphire-50 transition-colors">དཀའ་ངལ་སེལ་ཐབས།</a>
                        <a href="#shortcuts" class="px-3 py-2 rounded-lg text-slate-700 hover:text-sapphire-900 hover:bg-sapphire-50 transition-colors">མགྱོགས་མཐེབ་རེའུ་མིག</a>
                        <a href="#ai-tutor-section" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-gold-50 text-gold-700 border border-gold-200 hover:bg-gold-100 font-semibold transition-colors">
                            <span>✦</span> སློབ་སྟོན་རོགས་རམ་པ།
                        </a>
                    </nav>

                    <!-- Live Search Bar -->
                    <div class="relative w-full lg:w-64">
                        <input 
                            type="text" 
                            id="live-search" 
                            placeholder="འཚོལ་ཞིབ། (དཔེར་ན། བོད་ཡིག Word, Wi-Fi...)" 
                            class="w-full pl-10 pr-8 py-2 text-sm bg-slate-100 border border-slate-300 rounded-xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-gold-500 focus:border-transparent transition-all"
                        >
                        <svg class="w-4 h-4 text-slate-500 absolute left-3.5 top-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
                        </svg>
                        <button id="clear-search" class="hidden absolute right-2.5 top-2.5 text-slate-400 hover:text-slate-600" title="གཙང་སེལ།">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- Search Results Banner (Visible only when searching) -->
    <div id="search-banner" class="hidden bg-gold-50 border-b border-gold-200 py-3 px-4">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2 text-sm text-gold-900">
            <span id="search-status-text" class="font-medium"></span>
            <button onclick="resetSearch()" class="px-3 py-1 bg-gold-600 text-white rounded-lg hover:bg-gold-700 text-xs font-medium shadow-sm">འཚོལ་ཞིབ་ཕྱིར་འཐེན།</button>
        </div>
    </div>

    <!-- Hero Section -->
    <section id="home" class="relative overflow-hidden bg-gradient-to-br from-sapphire-950 via-sapphire-900 to-sapphire-800 text-white py-14 sm:py-20">
        <!-- Decorative Background Elements -->
        <div class="absolute inset-0 opacity-10 tibetan-card-pattern"></div>
        <div class="absolute -top-24 -right-24 w-96 h-96 bg-gold-500/20 rounded-full blur-3xl"></div>
        <div class="absolute -bottom-24 -left-24 w-80 h-80 bg-blue-400/20 rounded-full blur-3xl"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-4xl mx-auto">
                <span class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/10 border border-gold-500/40 text-gold-300 text-sm font-medium mb-6">
                    <span>✦</span> རིན་མེད་བོད་ཡིག་གློག་ཀླད་ཤེས་བྱའི་བང་མཛོད། <span>✦</span>
                </span>
                <h2 class="text-3xl sm:text-4xl lg:text-5xl font-bold mb-6 text-white leading-snug">
                    དེང་རབས་གློག་ཀླད་ལག་རྩལ་རང་སྐད་ཐོག་ནས་སློབ་སྦྱོང་བྱེད་ས།
                </h2>
                <p class="text-base sm:text-lg text-blue-100 mb-10 leading-relaxed max-w-3xl mx-auto">
                    «ནོར་བུ་གློག་ཀླད་ཤེས་བྱ་ཀུན་འདུས།» ནི་བོད་རིགས་སློབ་ཕྲུག་དང་། ལས་བྱེད། གློག་ཀླད་ལ་དོ་སྣང་ཅན་ཀུན་གྱིས་གློག་ཀླད་བེད་སྤྱོད་གཏོང་སྟངས་དང་། མཉེན་ཆས་འདྲ་མིན་གྱི་ལག་ལེན། དེ་བཞིན་དཀའ་ངལ་སེལ་ཐབས་བཅས་ལས་སླ་པོར་སྦྱོང་ཐུབ་པའི་དྲ་ཚིགས་ཤིག་ཡིན།
                </p>

                <!-- Quick-Start Category Cards -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-5 text-left mt-8">
                    <a href="#basics" class="group bg-white/10 hover:bg-white/15 backdrop-blur-md border border-white/20 hover:border-gold-400 rounded-2xl p-6 transition-all duration-300 shadow-lg">
                        <div class="w-12 h-12 rounded-xl bg-gold-500/20 text-gold-400 flex items-center justify-center mb-4 group-hover:scale-110 transition-transform">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>
                        </div>
                        <h3 class="text-xl font-bold text-white mb-2 group-hover:text-gold-300 transition-colors">༡. གློག་ཀླད་བེད་སྤྱོད་གཏོང་སྟངས།</h3>
                        <p class="text-sm text-blue-100/90">གློག་ཀླད་ཀྱི་རྨང་གཞི་དང་། བོད་ཡིག་གཏགས་ཐབས། ཡིག་ཁུག་དོ་དམ། དྲ་རྒྱའི་བདེ་འཇགས་སྐོར།</p>
                    </a>

                    <a href="#software" class="group bg-white/10 hover:bg-white/15 backdrop-blur-md border border-white/20 hover:border-gold-400 rounded-2xl p-6 transition-all duration-300 shadow-lg">
                        <div class="w-12 h-12 rounded-xl bg-gold-500/20 text-gold-400 flex items-center justify-center mb-4 group-hover:scale-110 transition-transform">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path></svg>
                        </div>
                        <h3 class="text-xl font-bold text-white mb-2 group-hover:text-gold-300 transition-colors">༢. མཉེན་ཆས་འདྲ་མིན་གྱི་ལམ་སྟོན།</h3>
                        <p class="text-sm text-blue-100/90">Word དང་ Excel, པར་རིས་བཟོ་བཅོས། Zoom དྲ་ཐོག་ཚོགས་འདུ། PDF བཟོ་སྟངས་སོགས།</p>
                    </a>

                    <a href="#troubleshooting" class="group bg-white/10 hover:bg-white/15 backdrop-blur-md border border-white/20 hover:border-gold-400 rounded-2xl p-6 transition-all duration-300 shadow-lg">
                        <div class="w-12 h-12 rounded-xl bg-gold-500/20 text-gold-400 flex items-center justify-center mb-4 group-hover:scale-110 transition-transform">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                        </div>
                        <h3 class="text-xl font-bold text-white mb-2 group-hover:text-gold-300 transition-colors">༣. དཀའ་ངལ་སེལ་ཐབས།</h3>
                        <p class="text-sm text-blue-100/90">གློག་ཀླད་འགོར་པོ་ཆགས་པ་དང་། Wi-Fi མི་མཐུད་པ། བོད་ཡིག་ཆག་པ་སོགས་སེལ་ཐབས།</p>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Main Content Container -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 space-y-20">

        <!-- SECTION 1: Computer Basics & Usage -->
        <section id="basics" class="scroll-mt-24">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between border-b-2 border-sapphire-900/10 pb-4 mb-8">
                <div>
                    <span class="text-gold-600 font-semibold text-sm tracking-wider">སྡེ་ཚན་དང་པོ།</span>
                    <h2 class="text-2xl sm:text-3xl font-bold text-sapphire-900 mt-1">གློག་ཀླད་བེད་སྤྱོད་གཏོང་སྟངས།</h2>
                </div>
                <p class="text-slate-600 text-sm mt-2 sm:mt-0">ལས་དང་པོ་བ་རྣམས་ཀྱིས་ངེས་པར་ཤེས་དགོས་པའི་རྨང་གཞིའི་སློབ་ཚན་ཁག</p>
            </div>

            <div id="basics-grid" class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- Cards will be dynamically rendered here -->
            </div>
        </section>

        <!-- SECTION 2: Software Guides -->
        <section id="software" class="scroll-mt-24">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between border-b-2 border-sapphire-900/10 pb-4 mb-6">
                <div>
                    <span class="text-gold-600 font-semibold text-sm tracking-wider">སྡེ་ཚན་གཉིས་པ།</span>
                    <h2 class="text-2xl sm:text-3xl font-bold text-sapphire-900 mt-1">མཉེན་ཆས་འདྲ་མིན་གྱི་ལམ་སྟོན།</h2>
                </div>
                <p class="text-slate-600 text-sm mt-2 sm:mt-0">ཉིན་རེའི་ལས་དོན་དང་སློབ་སྦྱོང་ལ་མཁོ་བའི་མཉེན་ཆས་བེད་སྤྱོད་གཏོང་སྟངས།</p>
            </div>

            <!-- Software Category Filter Tabs -->
            <div class="flex flex-wrap items-center gap-2 mb-8">
                <button data-category="all" class="sw-tab active px-4 py-2 rounded-xl text-sm font-medium bg-sapphire-900 text-white shadow-sm transition-all">ཚང་མ། (All)</button>
                <button data-category="office" class="sw-tab px-4 py-2 rounded-xl text-sm font-medium bg-white text-slate-700 hover:bg-slate-100 border border-slate-200 transition-all">ཡིག་ཆ་བཟོ་ཆས། (Office)</button>
                <button data-category="media" class="sw-tab px-4 py-2 rounded-xl text-sm font-medium bg-white text-slate-700 hover:bg-slate-100 border border-slate-200 transition-all">པར་རིས་དང་བརྙན་འཕྲིན།</button>
                <button data-category="web" class="sw-tab px-4 py-2 rounded-xl text-sm font-medium bg-white text-slate-700 hover:bg-slate-100 border border-slate-200 transition-all">དྲ་རྒྱའི་མཉེན་ཆས།</button>
            </div>

            <div id="software-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Software cards rendered via JS -->
            </div>
        </section>

        <!-- SECTION 3: Troubleshooting & Interactive Diagnostic -->
        <section id="troubleshooting" class="scroll-mt-24">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between border-b-2 border-sapphire-900/10 pb-4 mb-8">
                <div>
                    <span class="text-gold-600 font-semibold text-sm tracking-wider">སྡེ་ཚན་གསུམ་པ།</span>
                    <h2 class="text-2xl sm:text-3xl font-bold text-sapphire-900 mt-1">གློག་ཀླད་དཀའ་ངལ་སེལ་ཐབས།</h2>
                </div>
                <p class="text-slate-600 text-sm mt-2 sm:mt-0">རྒྱུན་དུ་འཕྲད་པའི་དཀའ་ངལ་རྣམས་རང་ཉིད་ཀྱིས་སེལ་ཐབས།</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                <!-- Interactive Quick Troubleshooter Box -->
                <div class="lg:col-span-5 bg-gradient-to-br from-sapphire-900 to-sapphire-950 text-white rounded-3xl p-6 sm:p-7 shadow-xl border border-gold-500/30">
                    <div class="flex items-center gap-3 mb-4">
                        <span class="w-10 h-10 rounded-xl bg-gold-500 text-sapphire-950 flex items-center justify-center font-bold text-xl">?</span>
                        <div>
                            <h3 class="text-xl font-bold text-white">མགྱོགས་མྱུར་དཀའ་ངལ་བརྟག་དཔྱད།</h3>
                            <p class="text-xs text-blue-200">ཁྱེད་ལ་འཕྲད་པའི་དཀའ་ངལ་གཤམ་ནས་འདེམས་རོགས།</p>
                        </div>
                    </div>

                    <label for="symptom-select" class="block text-sm font-medium text-gold-300 mb-2">དཀའ་ངལ་གྱི་རྣམ་པ་འདེམས་པ།</label>
                    <select id="symptom-select" class="w-full p-3.5 rounded-xl bg-white text-slate-900 font-medium text-sm focus:outline-none focus:ring-2 focus:ring-gold-500 mb-5 shadow-inner">
                        <option value="">-- དཀའ་ངལ་ཞིག་འདེམས་རོགས། --</option>
                        <option value="slow">གློག་ཀླད་ཧ་ཅང་འགོར་པོ་ཆགས་འདུག</option>
                        <option value="wifi">དྲ་རྒྱ་ (Wi-Fi) མཐུད་མི་ཐུབ་པ།</option>
                        <option value="font">བོད་ཡིག་ཡིག་གཟུགས་ཆག་པའམ་གྲུ་བཞི་ (□□) འཆར་བ།</option>
                        <option value="frozen">གློག་ཀླད་འཁྱགས་པའམ་མཉེན་ཆས་འགུལ་མི་ཐུབ་པ།</option>
                        <option value="audio">སྒྲ་མི་གྲགས་པའི་དཀའ་ངལ།</option>
                    </select>

                    <!-- Diagnostic Output Box -->
                    <div id="diagnostic-result" class="bg-white/10 backdrop-blur-sm border border-white/15 rounded-2xl p-4 min-h-[140px] flex flex-col justify-center">
                        <p class="text-sm text-blue-200 text-center">གོང་གི་རེའུ་མིག་ནས་དཀའ་ངལ་ཞིག་བདམས་ཚེ། འདིར་གོམ་པ་རིམ་བགྲོད་ཀྱི་སེལ་ཐབས་འཆར་ཡོང་།</p>
                    </div>
                </div>

                <!-- Accordion FAQ List -->
                <div class="lg:col-span-7 space-y-3" id="faq-container">
                    <!-- FAQ Accordions rendered via JS -->
                </div>
            </div>
        </section>

        <!-- SECTION 4: Essential Keyboard Shortcuts Cheat Sheet -->
        <section id="shortcuts" class="scroll-mt-24">
            <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-b border-slate-200 pb-5 mb-6">
                    <div>
                        <span class="text-gold-600 font-semibold text-sm">སྡེ་ཚན་བཞི་པ། • ལག་ལེན་མགྱོགས་མཐེབ།</span>
                        <h2 class="text-2xl sm:text-3xl font-bold text-sapphire-900 mt-1">མགྱོགས་མཐེབ་རེའུ་མིག (Keyboard Shortcuts)</h2>
                    </div>

                    <!-- OS Switcher -->
                    <div class="inline-flex rounded-xl bg-slate-100 p-1 border border-slate-200 self-start">
                        <button id="os-win-btn" onclick="switchOS('windows')" class="px-4 py-2 rounded-lg text-sm font-semibold bg-sapphire-900 text-white shadow transition-all">Windows</button>
                        <button id="os-mac-btn" onclick="switchOS('mac')" class="px-4 py-2 rounded-lg text-sm font-semibold text-slate-700 hover:text-sapphire-900 transition-all">macOS (Apple)</button>
                    </div>
                </div>

                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-sapphire-50 text-sapphire-900 border-b border-sapphire-100 text-sm">
                                <th class="py-3.5 px-4 rounded-tl-xl font-bold">བྱེད་ལས། (Function)</th>
                                <th class="py-3.5 px-4 font-bold">མགྱོགས་མཐེབ། (Shortcut)</th>
                                <th class="py-3.5 px-4 rounded-tr-xl font-bold">འགྲེལ་བཤད།</th>
                            </tr>
                        </thead>
                        <tbody id="shortcuts-tbody" class="divide-y divide-slate-100 text-sm sm:text-base">
                            <!-- Shortcuts rendered via JS -->
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- SECTION 5: Dedicated Tutor Assistant Section (སློབ་སྟོན་རོགས་རམ་པ།) -->
        <section id="ai-tutor-section" class="scroll-mt-24">
            <div class="bg-gradient-to-br from-sapphire-950 via-sapphire-900 to-sapphire-800 rounded-3xl p-6 sm:p-10 text-white shadow-xl border border-gold-500/30 relative overflow-hidden">
                <div class="absolute inset-0 opacity-10 tibetan-card-pattern pointer-events-none"></div>
                <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <div class="lg:col-span-6 space-y-4">
                        <span class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-gold-500/20 border border-gold-400/40 text-gold-300 text-xs font-semibold">
                            <span>✦</span> གློག་ཀླད་ལག་རྩལ་སློབ་སྟོན་པ།
                        </span>
                        <h2 class="text-2xl sm:text-3xl font-bold text-white leading-snug">
                            ནོར་བུ་སློབ་སྟོན་རོགས་རམ་པར་དྲི་བ་འདྲི་བ།
                        </h2>
                        <p class="text-sm sm:text-base text-blue-100/90 leading-relaxed">
                            གློག་ཀླད་བེད་སྤྱོད་གཏོང་སྟངས་དང་། བོད་ཡིག་ཡིག་གཟུགས་སྒྲིག་སྟངས། མཉེན་ཆས་ཁག་གི་དཀའ་ངལ་གང་ཡང་བོད་ཡིག་ཐོག་ཐད་ཀར་དྲིས་ནས་གསལ་བཤད་དང་ལམ་སྟོན་ལེན་ཐུབ།
                        </p>
                        <div class="pt-2">
                            <button onclick="openAIChatDrawer()" class="inline-flex items-center gap-2.5 px-6 py-3.5 rounded-2xl bg-gold-500 hover:bg-gold-600 text-sapphire-950 font-bold text-base shadow-lg transition-all transform hover:-translate-y-0.5">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z"></path></svg>
                                <span>དྲི་བ་དྲིས་ལན་སྒེའུ་ཁུང་ཁ་ཕྱེ་བ།</span>
                            </button>
                        </div>
                    </div>

                    <!-- Quick Starter Prompts Card -->
                    <div class="lg:col-span-6 bg-white/10 backdrop-blur-md border border-white/20 rounded-2xl p-5 sm:p-6">
                        <h3 class="text-base font-bold text-gold-300 mb-3 flex items-center gap-2">
                            <span>💡</span> མགྱོགས་མྱུར་དྲི་བའི་དཔེ་མཚོན་ཁག (མནན་ནས་ཚོད་ལྟ་བྱོས།)
                        </h3>
                        <div class="space-y-2.5">
                            <button onclick="askAIPreset('གློག་ཀླད་ནང་བོད་ཡིག་གཏགས་ཐབས་ཇི་ལྟར་སྒྲིག་དགོས་སམ།')" class="w-full text-left p-3 rounded-xl bg-white/10 hover:bg-white/20 border border-white/15 text-sm text-white transition-all flex items-center justify-between gap-2 group">
                                <span>«གློག་ཀླད་ནང་བོད་ཡིག་གཏགས་ཐབས་ཇི་ལྟར་སྒྲིག་དགོས་སམ།»</span>
                                <span class="text-gold-400 group-hover:translate-x-1 transition-transform">→</span>
                            </button>
                            <button onclick="askAIPreset('གློག་ཀླད་འགོར་པོ་ཆགས་ན་གང་བྱེད་དགོས་སམ།')" class="w-full text-left p-3 rounded-xl bg-white/10 hover:bg-white/20 border border-white/15 text-sm text-white transition-all flex items-center justify-between gap-2 group">
                                <span>«གློག་ཀླད་འགོར་པོ་ཆགས་ན་གང་བྱེད་དགོས་སམ།»</span>
                                <span class="text-gold-400 group-hover:translate-x-1 transition-transform">→</span>
                            </button>
                            <button onclick="askAIPreset('Word ནང་བོད་ཡིག་ཡིག་གཟུགས་མཛེས་པོ་བཟོ་སྟངས་སྟོན་རོགས།')" class="w-full text-left p-3 rounded-xl bg-white/10 hover:bg-white/20 border border-white/15 text-sm text-white transition-all flex items-center justify-between gap-2 group">
                                <span>«Word ནང་བོད་ཡིག་ཡིག་གཟུགས་མཛེས་པོ་བཟོ་སྟངས་སྟོན་རོགས།»</span>
                                <span class="text-gold-400 group-hover:translate-x-1 transition-transform">→</span>
                            </button>
                            <button onclick="askAIPreset('དྲ་རྒྱའི་བདེ་འཇགས་སྲུང་སྐྱོབ་བྱེད་ཐབས་གཙོ་བོ་གང་དག་ཡིན་ནམ།')" class="w-full text-left p-3 rounded-xl bg-white/10 hover:bg-white/20 border border-white/15 text-sm text-white transition-all flex items-center justify-between gap-2 group">
                                <span>«དྲ་རྒྱའི་བདེ་འཇགས་སྲུང་སྐྱོབ་བྱེད་ཐབས་གཙོ་བོ་གང་དག་ཡིན་ནམ།»</span>
                                <span class="text-gold-400 group-hover:translate-x-1 transition-transform">→</span>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-sapphire-950 text-blue-100 border-t-4 border-gold-600 mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 pb-8 border-b border-sapphire-800">
                <div>
                    <div class="flex items-center gap-2.5 mb-3">
                        <span class="w-3 h-3 rounded-full bg-gold-500"></span>
                        <h3 class="text-xl font-bold text-white">ནོར་བུ་གློག་ཀླད་ཤེས་བྱ་ཀུན་འདུས།</h3>
                    </div>
                    <p class="text-sm text-blue-200/80 leading-relaxed">
                        བོད་ཀྱི་སྐད་ཡིག་ཐོག་དེང་རབས་ཀྱི་གློག་ཀླད་དང་འཕྲུལ་རིག་ཤེས་བྱ་ཁྱབ་སྤེལ་གཏོང་ཆེད་བཟོས་པའི་རིན་མེད་སློབ་སྦྱོང་སྡིངས་ཆ།
                    </p>
                </div>

                <div>
                    <h4 class="text-base font-bold text-gold-400 mb-3">མགྱོགས་མྱུར་དཀར་ཆག</h4>
                    <ul class="space-y-2 text-sm text-blue-200">
                        <li><a href="#basics" class="hover:text-gold-300 transition-colors">• གློག་ཀླད་བེད་སྤྱོད་གཏོང་སྟངས།</a></li>
                        <li><a href="#software" class="hover:text-gold-300 transition-colors">• མཉེན་ཆས་འདྲ་མིན་གྱི་ལམ་སྟོན།</a></li>
                        <li><a href="#troubleshooting" class="hover:text-gold-300 transition-colors">• དཀའ་ངལ་སེལ་ཐབས།</a></li>
                        <li><a href="#shortcuts" class="hover:text-gold-300 transition-colors">• མགྱོགས་མཐེབ་སྦྱོང་བརྡར།</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="text-base font-bold text-gold-400 mb-3">སློབ་སྦྱོང་གི་སྐུལ་མ།</h4>
                    <p class="text-sm text-blue-200/90 italic bg-sapphire-900/70 p-4 rounded-xl border border-sapphire-800">
                        «ཤེས་བྱ་ཡོན་ཏན་སྦྱོང་བ་ལ། བརྩོན་འགྲུས་ཆུ་བོའི་རྒྱུན་བཞིན་བསྟེན།» ཉིན་རེར་གློག་ཀླད་ཀྱི་ཤེས་བྱ་གསར་པ་རེ་སྦྱངས་ཏེ་དེང་རབས་འཕྲུལ་རིག་གི་རྗེས་སུ་བསྙེགས་པར་བྱེད།
                    </p>
                </div>
            </div>

            <div class="pt-6 flex flex-col sm:flex-row items-center justify-between text-xs text-blue-300/70 gap-2">
                <p>© ༢༠༢༦ ནོར་བུ་གློག་ཀླད་ཤེས་བྱ་ཀུན་འདུས། ཀུན་གྱིས་རིན་མེད་ངང་སློབ་སྦྱོང་བྱེད་ཆོག</p>
                <p>བཀྲ་ཤིས་བདེ་ལེགས། །</p>
            </div>
        </div>
    </footer>

    <!-- Lesson Detail Modal -->
    <div id="lesson-modal" class="fixed inset-0 z-50 hidden overflow-y-auto" aria-labelledby="modal-title" role="dialog" aria-modal="true">
        <div class="flex items-center justify-center min-h-screen px-4 pt-4 pb-20 text-center sm:p-0">
            <!-- Backdrop -->
            <div id="modal-backdrop" class="fixed inset-0 bg-slate-900/75 backdrop-blur-sm transition-opacity" onclick="closeModal()"></div>

            <!-- Modal Panel -->
            <div class="relative inline-block w-full max-w-3xl bg-white rounded-3xl text-left overflow-hidden shadow-2xl transform transition-all sm:my-8 border border-slate-200">
                <div class="tibetan-border-top w-full"></div>
                
                <!-- Modal Header -->
                <div class="bg-sapphire-900 text-white px-6 py-5 flex items-start justify-between gap-4">
                    <div>
                        <span id="modal-badge" class="inline-block px-3 py-1 rounded-full text-xs font-semibold bg-gold-500 text-sapphire-950 mb-2">སློབ་ཚན།</span>
                        <h3 id="modal-title" class="text-xl sm:text-2xl font-bold text-white"></h3>
                    </div>
                    <button onclick="closeModal()" aria-label="སྒོ་རྒྱག་པ།" class="p-2 rounded-xl bg-white/10 hover:bg-white/20 text-white transition-colors">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                    </button>
                </div>

                <!-- Modal Body -->
                <div class="px-6 py-6 max-h-[70vh] overflow-y-auto space-y-5 text-slate-700" id="modal-content">
                    <!-- Dynamic step-by-step instructions -->
                </div>

                <!-- Modal Footer -->
                <div class="bg-slate-50 px-6 py-4 border-t border-slate-200 flex flex-wrap items-center justify-between gap-3">
                    <button id="modal-ask-ai-btn" class="inline-flex items-center gap-2 px-4 py-2 bg-gold-500 hover:bg-gold-600 text-sapphire-950 text-sm font-bold rounded-xl shadow-sm transition-colors">
                        <span>✦</span> <span>སློབ་སྟོན་རོགས་རམ་པར་ཞིབ་ཕྲ་འདྲི་བ།</span>
                    </button>
                    <button onclick="closeModal()" class="px-5 py-2 bg-sapphire-900 hover:bg-sapphire-800 text-white text-sm font-medium rounded-xl shadow transition-colors">
                        སྒོ་རྒྱག་པ།
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Floating Tutor Assistant Trigger Button -->
    <button onclick="openAIChatDrawer()" id="floating-ai-btn" aria-label="སློབ་སྟོན་རོགས་རམ་པར་དྲི་བ་འདྲི་བ།" class="fixed bottom-5 right-5 z-40 flex items-center gap-2.5 px-5 py-3.5 rounded-full bg-gradient-to-r from-sapphire-900 to-sapphire-800 hover:from-sapphire-800 hover:to-sapphire-700 text-white font-bold text-sm shadow-2xl border-2 border-gold-500 transition-all transform hover:scale-105">
        <span class="w-2.5 h-2.5 rounded-full bg-gold-400 animate-ping"></span>
        <svg class="w-5 h-5 text-gold-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z"></path></svg>
        <span>དྲི་བ་དྲིས་ལན་རོགས་རམ་པ།</span>
    </button>

    <!-- Tutor Assistant Slide-over Chat Drawer -->
    <div id="ai-chat-drawer" class="fixed inset-0 z-50 hidden" role="dialog" aria-modal="true">
        <div class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm transition-opacity" onclick="closeAIChatDrawer()"></div>
        
        <div class="fixed inset-y-0 right-0 max-w-full flex pl-4 sm:pl-10">
            <div class="w-screen max-w-lg bg-white shadow-2xl flex flex-col h-full border-l border-slate-200">
                <div class="tibetan-border-top w-full shrink-0"></div>
                
                <!-- Drawer Header -->
                <div class="bg-sapphire-900 text-white px-5 py-4 flex items-center justify-between gap-3 shrink-0">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-gold-500/20 border border-gold-400/50 text-gold-400 flex items-center justify-center font-bold text-lg">
                            ✦
                        </div>
                        <div>
                            <h3 class="text-lg font-bold text-white leading-tight">ནོར་བུ་སློབ་སྟོན་རོགས་རམ་པ།</h3>
                            <p class="text-xs text-blue-200">བོད་ཡིག་གློག་ཀླད་སློབ་སྟོན་དང་དཀའ་ངལ་སེལ་རོགས།</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-1.5">
                        <button onclick="clearAIChat()" title="གླེང་མོལ་གཙང་སེལ།" class="p-2 rounded-xl bg-white/10 hover:bg-white/20 text-blue-200 hover:text-white text-xs transition-colors">
                            གསར་འགོད།
                        </button>
                        <button onclick="closeAIChatDrawer()" aria-label="སྒོ་རྒྱག་པ།" class="p-2 rounded-xl bg-white/10 hover:bg-white/20 text-white transition-colors">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                        </button>
                    </div>
                </div>

                <!-- Chat Messages Area -->
                <div id="ai-chat-messages" class="flex-1 overflow-y-auto p-4 sm:p-5 space-y-4 bg-slate-50">
                    <!-- Initial Welcome Message -->
                    <div class="flex items-start gap-3">
                        <div class="w-8 h-8 rounded-lg bg-sapphire-900 text-gold-400 flex items-center justify-center font-bold text-sm shrink-0 mt-1">✦</div>
                        <div class="bg-white border border-slate-200 rounded-2xl rounded-tl-none p-4 shadow-sm text-sm sm:text-base text-slate-800 space-y-2 max-w-[88%]">
                            <p class="font-bold text-sapphire-900">བཀྲ་ཤིས་བདེ་ལེགས། ང་ནི་«ནོར་བུ་གློག་ཀླད་ཤེས་བྱ་ཀུན་འདུས།» ཀྱི་སློབ་སྟོན་རོགས་རམ་པ་ཡིན།</p>
                            <p>ཁྱེད་ལ་གློག་ཀླད་བེད་སྤྱོད་གཏོང་སྟངས་དང་། བོད་ཡིག་ཡིག་གཟུགས་སྒྲིག་སྟངས། མཉེན་ཆས་ཁག་གི་ལག་ལེན། ཡང་ན་གློག་ཀླད་ཀྱི་དཀའ་ངལ་གང་འཕྲད་ཀྱང་གཤམ་དུ་དྲི་བ་འདྲི་རོགས།</p>
                        </div>
                    </div>
                </div>

                <!-- Quick Suggestion Chips inside Drawer -->
                <div class="px-4 py-2.5 bg-white border-t border-slate-100 overflow-x-auto flex items-center gap-2 shrink-0">
                    <button onclick="sendSuggestedChip('གློག་ཀླད་ནང་བོད་ཡིག་གཏགས་ཐབས་ཇི་ལྟར་སྒྲིག་དགོས་སམ།')" class="whitespace-nowrap px-3 py-1.5 rounded-full bg-sapphire-50 hover:bg-sapphire-100 text-sapphire-900 border border-sapphire-200 text-xs font-medium transition-colors">
                        བོད་ཡིག་གཏགས་ཐབས།
                    </button>
                    <button onclick="sendSuggestedChip('གློག་ཀླད་འགོར་པོ་ཆགས་ན་གང་བྱེད་དགོས་སམ།')" class="whitespace-nowrap px-3 py-1.5 rounded-full bg-sapphire-50 hover:bg-sapphire-100 text-sapphire-900 border border-sapphire-200 text-xs font-medium transition-colors">
                        གློག་ཀླད་འགོར་པོ་སེལ་ཐབས།
                    </button>
                    <button onclick="sendSuggestedChip('Word ནང་བོད་ཡིག་ཡིག་གཟུགས་མཛེས་པོ་བཟོ་སྟངས་སྟོན་རོགས།')" class="whitespace-nowrap px-3 py-1.5 rounded-full bg-sapphire-50 hover:bg-sapphire-100 text-sapphire-900 border border-sapphire-200 text-xs font-medium transition-colors">
                        Word བོད་ཡིག་སྒྲིག་སྟངས།
                    </button>
                    <button onclick="sendSuggestedChip('དྲ་རྒྱའི་བདེ་འཇགས་སྲུང་སྐྱོབ་བྱེད་ཐབས་གཙོ་བོ་གང་དག་ཡིན་ནམ།')" class="whitespace-nowrap px-3 py-1.5 rounded-full bg-sapphire-50 hover:bg-sapphire-100 text-sapphire-900 border border-sapphire-200 text-xs font-medium transition-colors">
                        དྲ་རྒྱའི་བདེ་འཇགས།
                    </button>
                </div>

                <!-- Chat Input Form -->
                <form id="ai-chat-form" class="p-4 bg-white border-t border-slate-200 shrink-0">
                    <div class="flex items-end gap-2">
                        <textarea 
                            id="ai-chat-input" 
                            rows="2" 
                            placeholder="འདི་རུ་བོད་ཡིག་གམ་དབྱིན་ཡིག་ཐོག་དྲི་བ་འབྲི་རོགས།..." 
                            class="flex-1 p-3 text-sm sm:text-base bg-slate-100 border border-slate-300 rounded-2xl focus:bg-white focus:outline-none focus:ring-2 focus:ring-gold-500 resize-none"
                            required
                        ></textarea>
                        <button 
                            type="submit" 
                            id="ai-send-btn"
                            class="px-5 py-3.5 rounded-2xl bg-sapphire-900 hover:bg-sapphire-800 disabled:opacity-50 text-white font-bold text-sm shadow transition-all flex items-center gap-1.5 shrink-0"
                        >
                            <span>གཏོང་བ།</span>
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"></path></svg>
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <!-- JavaScript Data & Application Logic -->
    <script>
        // ==========================================
        // 1. DATA REPOSITORY (IN NATURAL TIBETAN)
        // ==========================================

        const basicsData = [
            {
                id: 'basic-1',
                tag: 'རྨང་གཞིའི་ཤེས་བྱ།',
                title: 'གློག་ཀླད་ཀྱི་རྨང་གཞིའི་ཆ་ཤས་ངོ་སྤྲོད།',
                subtitle: 'མཁྲེགས་ཆས་ (Hardware) དང་མཉེན་ཆས་ (Software), Windows དང་ macOS སྐོར།',
                summary: 'གློག་ཀླད་ཀྱི་ཕྱིའི་ཆ་ཤས་ཁག་དང་། ནང་གི་བཀོལ་སྤྱོད་མ་ལག་ (Operating System) ཇི་ལྟར་ལས་ཀ་བྱེད་མིན་ངོ་སྤྲོད།',
                steps: [
                    { title: '༡. མཁྲེགས་ཆས་ (Hardware) ངོས་འཛིན།', desc: 'མིག་གིས་མཐོང་ཐུབ་པ་དང་ལག་པས་རེག་ཐུབ་པའི་ཆ་ཤས་ཏེ། འཆར་ཤེལ་ (Monitor) དང་། མཐེབ་གཞོང་ (Keyboard)། ཙི་གུ་ (Mouse)། གློག་ཀླད་ཀྱི་ཀླད་པ་ (CPU) བཅས་ཡིན།' },
                    { title: '༢. བཀོལ་སྤྱོད་མ་ལག་ (Operating System)།', desc: 'གློག་ཀླད་ཁ་ཕྱེ་སྐབས་ཐོག་མར་འཆར་བའི་མ་ལག་གཙོ་བོ་ཡིན། དེང་སང་འཛམ་གླིང་ནང་ Windows (Microsoft) དང་ macOS (Apple) གཉིས་དར་ཁྱབ་ཆེ་ཤོས་ཡིན།' },
                    { title: '༣. ཙི་གུ་ (Mouse) དང་མཐེབ་གཞོང་བེད་སྤྱོད།', desc: 'ཙི་གུའི་གཡོན་མཐེབ་ཀྱིས་ཡིག་ཆ་འདེམས་པ་དང་ཐེངས་གཉིས་བསྣུན་ན་ཁ་ཕྱེ་བ་དང་། གཡས་མཐེབ་ཀྱིས་གདམ་ཀའི་དཀར་ཆག་ (Menu) འདོན་པར་བྱེད།' }
                ],
                tip: 'གློག་ཀླད་སྒོ་རྒྱག་སྐབས་ཐད་ཀར་གློག་སྐུད་མི་འཐེན་པར་ Start Menu ནས་ Shut Down བརྒྱུད་སྒོ་རྒྱག་དགོས།'
            },
            {
                id: 'basic-2',
                tag: 'བོད་ཡིག་གཏགས་ཐབས།',
                title: 'བོད་ཡིག་གཏགས་ཐབས་དང་ཡིག་གཟུགས་སྒྲིག་སྟངས།',
                subtitle: 'Sambhota, Monlam, དང་ Himalayan མཐེབ་གཞོང་བེད་སྤྱོད་གཏོང་སྟངས།',
                summary: 'གློག་ཀླད་ནང་རྒྱལ་སྤྱིའི་ཚད་ལྡན་ (Unicode) བོད་ཡིག་སྒྲིག་འཇུག་དང་། སྨོན་ལམ་བོད་ཡིག་སོགས་གཏགས་སྟངས་སློབ་ཚན།',
                steps: [
                    { title: '༡. རྒྱལ་སྤྱིའི་ཚད་ལྡན་བོད་ཡིག་ (Unicode) སྒྲིག་པ།', desc: 'Windows 10/11 དང་ Mac ནང་བོད་ཡིག་མཐེབ་གཞོང་རང་ཆས་སུ་ཡོད། Settings > Time & Language > Language ནང་ནས་ Tibetan (PRC འམ་ India) ཁ་སྣོན་བྱེད་དགོས།' },
                    { title: '༢. སྨོན་ལམ་བོད་ཡིག་ (Monlam Bod-Yig) ནང་འཇུག', desc: 'སྨོན་ལམ་བརྡ་འཕྲིན་ཞིབ་འཇུག་ཁང་གི་དྲ་ཚིགས་ནས་ Monlam Font དང་ Keyboard ཕབ་ལེན་བྱས་ཏེ་ནང་འཇུག་བྱས་ན་ཡིག་གཟུགས་མཛེས་པོ་འཆར་ཐུབ།' },
                    { title: '༣. སྐད་ཡིག་བརྗེ་སྒྱུར་མགྱོགས་མཐེབ།', desc: 'Windows ནང་ Windows Key + Spacebar མཉམ་དུ་མནན་ནས་དབྱིན་ཡིག་དང་བོད་ཡིག་བར་མགྱོགས་པོ་བརྗེ་སྒྱུར་བྱེད་ཐུབ།' }
                ],
                tip: 'བརྩེགས་ཡིག་གཏགས་སྐབས་ Himalayan མཐེབ་གཞོང་ལ་ F མཐེབ་ཀྱིས་འདོགས་ཅན་བརྩེགས་པ་དང་། སྨོན་ལམ་མཐེབ་གཞོང་ལ་མགོ་ཅན་དང་འདོགས་ཅན་གྱི་མཐེབ་ལོགས་སུ་ཡོད།'
            },
            {
                id: 'basic-3',
                tag: 'ཡིག་ཆ་དོ་དམ།',
                title: 'ཡིག་ཆ་དང་ཡིག་ཁུག་ (File & Folder) དོ་དམ།',
                subtitle: 'ཡིག་ཆ་གོ་རིམ་ལྡན་པར་ཉར་ཚགས་དང་། མིང་བརྗེ་བ། འཚོལ་བཤེར་བྱེད་སྟངས།',
                summary: 'གློག་ཀླད་ནང་ཡིག་ཆ་མི་བོར་བ་དང་མགྱོགས་པོ་རྙེད་ཐུབ་ཆེད་ཡིག་ཁུག་ (Folders) གསར་བཟོ་དང་དོ་དམ་བྱེད་སྟངས།',
                steps: [
                    { title: '༡. ཡིག་ཁུག་གསར་པ་ (New Folder) བཟོ་སྟངས།', desc: 'Desktop འམ་ཡིག་སྣོད་ནང་ཙི་གུའི་གཡས་མཐེབ་མནན་ནས་ New > Folder བདམས་ཏེ་བོད་ཡིག་གམ་དབྱིན་ཡིག་ཏུ་མིང་འདོགས་དགོས།' },
                    { title: '༢. འདྲ་བཤུས་ (Copy) དང་སྤོ་བཤུས་ (Cut) བར་གྱི་ཁྱད་པར།', desc: 'Copy (Ctrl+C) བྱས་ན་ཡིག་ཆ་ངོ་མ་དེ་ས་གནས་རྙིང་པར་རང་འཇགས་བསྡད་ནས་འདྲ་བཤུས་གཞན་ཞིག་བཟོ་བ་དང་། Cut (Ctrl+X) བྱས་ན་ས་གནས་རྙིང་པ་ནས་སྤོས་ཏེ་ས་གནས་གསར་པར་འཇོག་པ་ཡིན།' },
                    { title: '༣. གད་སྙིགས་སྒམ་ (Recycle Bin / Trash)།', desc: 'ནོར་འཁྲུལ་གྱིས་ཡིག་ཆ་བསུབས་ཚེ་ Recycle Bin ཁ་ཕྱེ་ནས་ Restore མནན་ན་ཡིག་ཆ་ཕྱིར་ལེན་ཐུབ།' }
                ],
                tip: 'ལོ་དང་ཟླ་བ། བརྗོད་གཞི་ལྟར་ཡིག་ཁུག་དབྱེ་ནས་ཉར་ཚགས་བྱས་ན་ཡིག་ཆ་འཚོལ་བར་དུས་ཚོད་གྲོན་ཆུང་ཡོང་།'
            },
            {
                id: 'basic-4',
                tag: 'དྲ་རྒྱའི་བདེ་འཇགས།',
                title: 'དྲ་རྒྱ་བེད་སྤྱོད་དང་བདེ་འཇགས་སྲུང་སྐྱོབ།',
                subtitle: 'Web Browser བེད་སྤྱོད་དང་། གསང་ཚིག་སྲུང་སྐྱོབ། མགོ་སྐོར་དྲ་ཚིགས་འགོག་ཐབས།',
                summary: 'Google Chrome སོགས་བརྒྱུད་དྲ་རྒྱ་སྔོག་བཤེར་བྱེད་སྟངས་དང་། རང་ཉིད་ཀྱི་སྒེར་གྱི་གནས་ཚུལ་བདེ་འཇགས་ངང་ཉར་སྟངས།',
                steps: [
                    { title: '༡. དྲ་རྒྱ་སྔོག་བཤེར་མཉེན་ཆས་ (Browser)།', desc: 'Google Chrome, Microsoft Edge, དང་ Safari བཅས་ནི་དྲ་ཚིགས་ཁག་ལྟ་སའི་སྒོ་མོ་ཡིན། དྲ་བྱང་ (URL) འབྲི་སར་དྲ་ཚིགས་ཀྱི་ཁ་བྱང་བྲིས་ནས་ Enter མནན་དགོས།' },
                    { title: '༢. གསང་ཚིག་ (Password) བརྟན་པོ་བཟོ་སྟངས།', desc: 'གློག་འཕྲིན་ (Email) དང་སྤྱི་ཚོགས་དྲ་ལམ་གྱི་གསང་ཚིག་ནང་ཡིག་འབྲུ་ཆེ་ཆུང་དང་། ཨང་ཀི། རྟགས་ (@, #, $) བཅས་མཉམ་བསྲེས་བྱས་ནས་ཉུང་མཐར་ཡིག་འབྲུ་ ༡༢ ཅན་བཟོ་དགོས།' },
                    { title: '༣. དོགས་གཞི་ཅན་གྱི་འབྲེལ་ཐག་ (Phishing Links) ལ་གཟབ་པ།', desc: 'ངོ་མི་ཤེས་པའི་མི་ནས་འབྱོར་བའི་གློག་འཕྲིན་ནམ་བརྡ་འཕྲིན་ནང་གི་འབྲེལ་ཐག་ (Link) ཁ་མི་ཕྱེ་བ་དང་། དངུལ་ཁང་གི་གསང་ཚིག་སོགས་གཞན་ལ་ནམ་ཡང་མི་སྟེར་བ་བྱ་དགོས།' }
                ],
                tip: 'དྲ་ཚིགས་ཀྱི་མདུན་དུ་ཟྭ་རྟགས་ (🔒 HTTPS) ཡོད་མེད་བལྟས་ན་དྲ་ཚིགས་དེ་བདེ་འཇགས་ཡིན་མིན་ཤེས་ཐུབ།'
            }
        ];

        const softwareData = [
            {
                id: 'sw-word',
                category: 'office',
                categoryName: 'ཡིག་ཆ་བཟོ་ཆས།',
                name: 'Microsoft Word / LibreOffice Writer',
                subtitle: 'བོད་ཡིག་ཡིག་ཆ་ཇུས་འགོད་བྱེད་སྟངས།',
                desc: 'སྙན་ཞུ་དང་། རྩོམ་ཡིག དེབ་ཀྱི་མ་ཕྱི་སོགས་བོད་ཡིག་ཐོག་ཡིག་གཟུགས་དང་ཤོག་ངོས་སྒྲིག་སྟངས།',
                color: 'bg-blue-600',
                steps: [
                    { title: '༡. བོད་ཡིག་ཡིག་གཟུགས་དང་ཆེ་ཆུང་སྒྲིག་པ།', desc: 'ཡིག་ཆ་བྲིས་ཚར་རྗེས་ Ctrl+A མནན་ནས་ཡིག་ཆ་ཚང་མ་བདམས་ཏེ། ཡིག་གཟུགས་ (Font) ལ་ Monlam Uni OuChan1 འམ་ Microsoft Himalaya བདམས་ནས་ཡིག་ཚད་ 14 ནས་ 16 བར་བཞག་ན་ཀློག་བདེ་པོ་ཡོང་།' },
                    { title: '༢. ཐིག་ཕྲེང་བར་གྱི་བར་སྟོང་ (Line Spacing)།', desc: 'བོད་ཡིག་ལ་མགོ་ཅན་དང་འདོགས་ཅན་ཡོད་པས་ཐིག་ཕྲེང་བར་གྱི་བར་སྟོང་ (Line Spacing) 1.5 བཞག་ན་ཡིག་འབྲུ་ཕན་ཚུན་མི་ཐུག་པར་གཙང་མ་འཆར་ཐུབ།' },
                    { title: '༣. ཤོག་གྲངས་ (Page Number) དང་མགོ་བརྗོད་འཇོག་པ།', desc: 'Insert > Page Number བརྒྱུད་ཤོག་ངོས་ཀྱི་འོག་ཏུ་ཤོག་གྲངས་འགོད་ཐུབ།' }
                ],
                tip: 'ཡིག་ཆ་འབྲི་བཞིན་པའི་སྐབས་སྐར་མ་ལྔ་རེའི་མཚམས་སུ་ Ctrl+S མནན་ནས་ཉར་ཚགས་བྱེད་རྒྱུ་མ་བརྗེད་པ་བྱེད་དགོས།'
            },
            {
                id: 'sw-excel',
                category: 'office',
                categoryName: 'ཡིག་ཆ་བཟོ་ཆས།',
                name: 'Microsoft Excel / Google Sheets',
                subtitle: 'རེའུ་མིག་དང་རྩིས་རྒྱག་སྟངས།',
                desc: 'རྩིས་ཁྲ་ཉར་བ་དང་། སློབ་ཕྲུག་གི་རྒྱུགས་འབྲས་ཐོ་འགོད། རང་འགུལ་རྩིས་རྒྱག་སྟངས།',
                color: 'bg-emerald-600',
                steps: [
                    { title: '༡. དྲ་མིག་ (Cell) ནང་གྲངས་ཀ་དང་ཡི་གེ་འགོད་པ།', desc: 'Excel ནང་ཕྲེང་བ་ (Row - 1, 2, 3) དང་ཀ་བ་ (Column - A, B, C) གཉིས་འདུས་པའི་དྲ་མིག་ནང་གནས་ཚུལ་འགོད་དགོས།' },
                    { title: '༢. རང་འགུལ་བསྡོམས་རྩིས་ (SUM Formula)།', desc: 'གྲངས་ཀ་མང་པོ་མཉམ་དུ་བསྡོམས་དགོས་ཚེ་དྲ་མིག་སྟོང་པ་ཞིག་ཏུ་ =SUM(A1:A10) བྲིས་ནས་ Enter མནན་ན་རང་འགུལ་གྱིས་བསྡོམས་འབོར་འདོན་ཐུབ།' },
                    { title: '༣. རེའུ་མིག་ལ་མཐའ་ཐིག་ (Borders) བཟོ་བ།', desc: 'དཔར་བསྐྲུན་བྱེད་སྐབས་ཐིག་རིས་འཆར་ཆེད་དྲ་མིག་རྣམས་བདམས་ནས་ Home > Borders > All Borders འདེམས་དགོས།' }
                ],
                tip: 'བོད་ཡིག་མིང་ཐོ་ཀ་ཁའི་གོ་རིམ་ལྟར་སྒྲིག་དགོས་ན་ Data > Sort བེད་སྤྱོད་གཏོང་ཐུབ།'
            },
            {
                id: 'sw-photo',
                category: 'media',
                categoryName: 'པར་རིས་དང་བརྙན་འཕྲིན།',
                name: 'Adobe Photoshop / GIMP',
                subtitle: 'པར་རིས་བཟོ་བཅོས་དང་བོད་ཡིག་འགོད་སྟངས།',
                desc: 'འདྲ་པར་གྱི་ཚོན་མདངས་བཟོ་བཅོས་དང་། དྲིལ་བསྒྲགས་སྦྱར་ཡིག་བཟོ་སྟངས།',
                color: 'bg-indigo-600',
                steps: [
                    { title: '༡. བང་རིམ་ (Layers) གྱི་གལ་གནད།', desc: 'པར་རིས་བཟོ་བཅོས་བྱེད་སྐབས་རྒྱབ་ལྗོངས་དང་། འདྲ་པར། ཡི་གེ་བཅས་བང་རིམ་ (Layer) སོ་སོར་བཞག་ན་རྗེས་སུ་བཟོ་བཅོས་རྒྱག་བདེ་པོ་ཡོད།' },
                    { title: '༢. པར་གྱི་ཆེ་ཆུང་གཅོད་པ་ (Crop Tool)།', desc: 'Crop Tool (C) བེད་སྤྱད་ནས་པར་གྱི་མཐའ་འཁོར་མི་མཁོ་བ་རྣམས་བཅད་དེ་ཚད་གཞི་ངེས་ཅན་བཟོ་ཐུབ།' },
                    { title: '༣. པར་སྟེང་བོད་ཡིག་འགོད་སྟངས།', desc: 'Photoshop ནང་བོད་ཡིག་བརྩེགས་མ་ཆག་ན་ Edit > Preferences > Type ནང་ནས་ "World-Ready Layout" འདེམས་དགོས།' }
                ],
                tip: 'རིན་མེད་མཉེན་ཆས་དགོས་ན་ GIMP འམ་དྲ་ཐོག་ Photopea བེད་སྤྱོད་བཏང་ན་Photoshop དང་གཅིག་མཚུངས་ཡིན།'
            },
            {
                id: 'sw-zoom',
                category: 'web',
                categoryName: 'དྲ་རྒྱའི་མཉེན་ཆས།',
                name: 'Zoom / Google Meet',
                subtitle: 'དྲ་ཐོག་ཚོགས་འདུ་དང་སློབ་ཁྲིད་ཚོགས་སྟངས།',
                desc: 'རྒྱང་ཐག་རིང་པོ་ནས་དྲ་ཐོག་སློབ་ཁྲིད་དང་ཚོགས་འདུར་ཞུགས་སྟངས་དང་འཆར་ཤེལ་སྟོན་སྟངས།',
                color: 'bg-sky-600',
                steps: [
                    { title: '༡. ཚོགས་འདུར་འཛུལ་ཞུགས་བྱེད་སྟངས།', desc: 'ཚོགས་འདུའི་འབྲེལ་ཐག་ (Meeting Link) ལ་མནན་པའམ། Zoom ཁ་ཕྱེ་ནས་ Join Meeting ནང་ Meeting ID དང་ Passcode བཅུག་སྟེ་འཛུལ་དགོས།' },
                    { title: '༢. སྒྲ་སྐྱེད་ (Mute/Unmute) དང་བརྙན་པར་སྟངས་འཛིན།', desc: 'རང་ཉིད་ཀྱིས་སྐད་ཆ་མི་བཤད་པའི་སྐབས་སུ་སྒྲ་སྐྱེད་སྒོ་བརྒྱབ་ (Mute) བཞག་ན་གཞན་ལ་སྒྲ་འུར་གྱིས་བར་ཆད་མི་ཡོང་།' },
                    { title: '༣. འཆར་ཤེལ་མཉམ་སྤྱོད་ (Share Screen)།', desc: 'ཚོགས་འདུའི་འོག་གི་ Share Screen མཐེབ་ལ་མནན་ནས་རང་གི་གློག་ཀླད་སྟེང་གི་ཡིག་ཆའམ་སློབ་ཚན་གཞན་ལ་སྟོན་ཐུབ།' }
                ],
                tip: 'ཚོགས་འདུར་མ་ཞུགས་གོང་རང་གི་རྣ་ཉན་ (Headphones) དང་སྐད་སྒྲ་ཡག་པོ་འགྲོ་མིན་བརྟག་དཔྱད་བྱེད་དགོས།'
            },
            {
                id: 'sw-pdf',
                category: 'office',
                categoryName: 'ཡིག་ཆ་བཟོ་ཆས།',
                name: 'PDF ཡིག་ཆ་བཟོ་བ་དང་བསྒྱུར་བ།',
                subtitle: 'Word ནས་ PDF བཟོ་སྟངས་དང་ཡིག་ཆ་མཉམ་སྒྲིལ།',
                desc: 'བོད་ཡིག་ཡིག་གཟུགས་མི་འགྱུར་བར་གློག་ཀླད་དང་ཁ་པར་ཀུན་ཏུ་ཀློག་ཐུབ་པའི་ PDF བཟོ་སྟངས།',
                color: 'bg-rose-600',
                steps: [
                    { title: '༡. ཅིའི་ཕྱིར་ PDF བཟོ་དགོས་སམ།', desc: 'Word ཡིག་ཆ་གཞན་ལ་བསྐུར་སྐབས་ཁོང་ཚོའི་གློག་ཀླད་ནང་ཡིག་གཟུགས་མེད་ན་བོད་ཡིག་ཆག་འགྲོ། PDF བཟོས་ན་ཡིག་གཟུགས་དང་ཇུས་འགོད་རང་འཇགས་གནས་ཐུབ།' },
                    { title: '༢. Word ནས་ PDF ཐད་ཀར་ཉར་ཚགས་བྱེད་སྟངས།', desc: 'File > Save As (ཡང་ན་ Export) ནང་ཕྱིན་ནས་ཡིག་ཆའི་རིགས་ (File Type) ལ་ PDF (*.pdf) བདམས་ནས་ཉར་ཚགས་བྱེད་དགོས།' },
                    { title: '༣. PDF ཡིག་ཆ་མང་པོ་གཅིག་ཏུ་སྒྲིལ་བ།', desc: 'Mac ནང་ Preview མཉེན་ཆས་བརྒྱུད་ཤོག་ངོས་འདྲུད་བཞག་བྱེད་ཐུབ་པ་དང་། Windows ནང་ iLovePDF སོགས་དྲ་ཐོག་ཡོ་བྱད་བེད་སྤྱོད་གཏོང་ཐུབ།' }
                ],
                tip: 'གལ་ཆེའི་སྙན་ཞུ་དང་དཔེ་དེབ་གཞན་ལ་གློག་འཕྲིན་བརྒྱུད་གཏོང་སྐབས་ངེས་པར་དུ་ PDF ཐོག་ནས་གཏོང་དགོས།'
            }
        ];

        const troubleshootingData = {
            slow: {
                title: 'གློག་ཀླད་ཧ་ཅང་འགོར་པོ་ཆགས་པའི་སེལ་ཐབས།',
                steps: [
                    '༡. གློག་ཀླད་བསྐྱར་སློང་ (Restart) བྱེད་པ། ཉིན་མང་པོར་གློག་ཀླད་སྒོ་མ་བརྒྱབ་པར་བཞག་ན་འགོར་པོ་ཆགས་ཀྱི་ཡོད།',
                    '༢. མི་མཁོ་བའི་མཉེན་ཆས་སྒོ་རྒྱག་པ། དྲ་རྒྱའི་ངོས་ (Browser Tabs) མང་པོ་ཁ་ཕྱེ་ཡོད་ན་མི་མཁོ་བ་རྣམས་སྒོ་རྒྱག་དགོས།',
                    '༣. གསོག་འཇོག་བར་སྟོང་ (Disk Space) གཙང་སེལ། C: Drive གང་དྲགས་ན་གད་སྙིགས་སྒམ་ (Recycle Bin) སྟོང་པ་བཟོ་བ་དང་བརྙན་འཕྲིན་ཆེན་པོ་རྣམས་ཕྱིའི་གསོག་སྡེར་ (External Drive) ནང་སྤོ་དགོས།'
                ]
            },
            wifi: {
                title: 'དྲ་རྒྱ་ (Wi-Fi) མཐུད་མི་ཐུབ་པའི་སེལ་ཐབས།',
                steps: [
                    '༡. Airplane Mode བརྟག་དཔྱད། གློག་ཀླད་ཀྱི་གཡས་འོག་ཏུ་གནམ་གྲུའི་རྟགས་ (Airplane Mode) ཁ་ཕྱེ་ཡོད་མེད་བལྟས་ནས་ཡོད་ན་སྒོ་རྒྱག་དགོས།',
                    '༢. Wi-Fi སྒོ་བརྒྱབ་ནས་བསྐྱར་དུ་ཁ་ཕྱེ་བ། གློག་ཀླད་ཀྱི་ Wi-Fi སྐར་ཆ་ ༡༠ རིང་སྒོ་བརྒྱབ་ནས་བསྐྱར་དུ་ཁ་ཕྱེ་སྟེ་མཐུད་ཐབས་བྱེད་དགོས།',
                    '༣. དྲ་རྒྱའི་འཕྲུལ་ཆས་ (Router) བསྐྱར་སློང་། ཁྱིམ་གྱི་ Wi-Fi Router གློག་སྒོ་བརྒྱབ་ནས་སྐར་ཆ་ ༣༠ རྗེས་སླར་ཡང་གློག་སྦར་དགོས།'
                ]
            },
            font: {
                title: 'བོད་ཡིག་ཡིག་གཟུགས་ཆག་པའམ་གྲུ་བཞི་ (□□□) འཆར་བའི་སེལ་ཐབས།',
                steps: [
                    '༡. Unicode ཡིག་གཟུགས་ནང་འཇུག་བྱེད་པ། གྲུ་བཞི་རྟགས་འཆར་བ་ནི་གློག་ཀླད་ནང་ཚད་ལྡན་བོད་ཡིག་ཡིག་གཟུགས་མེད་པའི་རྟགས་ཡིན། Monlam Unicode འམ་ Noto Sans Tibetan ཕབ་ལེན་བྱས་ནས་ནང་འཇུག་བྱེད་དགོས།',
                    '༢. ཡིག་གཟུགས་བརྗེ་སྒྱུར། ཡིག་ཆའི་ནང་ཡིག་འབྲུ་བརྩེགས་མ་ཁ་གྱེས་ཡོད་ན་ཡིག་ཆ་ཡོངས་བདམས་ནས་ཡིག་གཟུགས་ "Microsoft Himalaya" འམ་ "Monlam Uni OuChan1" ལ་བསྒྱུར་དགོས།',
                    '༣. དྲ་རྒྱའི་སྔོག་བཤེར་བསྐྱར་སློང་། ཡིག་གཟུགས་གསར་པ་ནང་འཇུག་བྱས་རྗེས་ Chrome འམ་ Word སྒོ་བརྒྱབ་ནས་བསྐྱར་དུ་ཁ་ཕྱེ་དགོས།'
                ]
            },
            frozen: {
                title: 'གློག་ཀླད་འཁྱགས་པའམ་མཉེན་ཆས་འགུལ་མི་ཐུབ་པའི་སེལ་ཐབས།',
                steps: [
                    '༡. འགུལ་མི་ཐུབ་པའི་མཉེན་ཆས་གཅིག་པུ་སྒོ་རྒྱག་པ། Windows ནང་ Ctrl + Shift + Esc མཉམ་དུ་མནན་ནས་ Task Manager ཁ་ཕྱེ་སྟེ་འཁྱགས་པའི་མཉེན་ཆས་དེ་བདམས་ནས་ "End Task" མནན་དགོས།',
                    '༢. Mac ནང་བཙན་ཤེད་ཀྱིས་སྒོ་རྒྱག་པ། Command + Option + Esc མཉམ་དུ་མནན་ནས་ Force Quit བྱེད་དགོས།',
                    '༣. གལ་ཏེ་འཆར་ཤེལ་ཡོངས་རྫོགས་འགུལ་མི་ཐུབ་ན། གློག་ཀླད་ཀྱི་གློག་སྒོ་ (Power Button) སྐར་ཆ་ ༡༠ རིང་མནན་བཞག་ནས་སྒོ་བརྒྱབ་སྟེ་བསྐྱར་དུ་ཁ་ཕྱེ་དགོས།'
                ]
            },
            audio: {
                title: 'སྒྲ་མི་གྲགས་པའི་དཀའ་ངལ་སེལ་ཐབས།',
                steps: [
                    '༡. སྒྲ་སྒོ་བརྒྱབ་ (Mute) ཡོད་མེད་བལྟ་བ། འཆར་ཤེལ་གྱི་གཡས་འོག་ཏུ་སྒྲ་སྐྱེད་རྟགས་ (🔊) སྟེང་དུ་ X རྟགས་ཡོད་ན་དེ་ལ་མནན་ནས་སྒྲ་ཁ་ཕྱེ་དགོས།',
                    '༢. སྒྲ་འདོན་སའི་ཡོ་བྱད་ (Output Device) འདེམས་པ། རྣ་ཉན་ (Bluetooth Headphones) མཐུད་ཡོད་ན་སྒྲ་གློག་ཀླད་ནས་མི་གྲགས་པར་རྣ་ཉན་ནང་འགྲོ་བཞིན་ཡོད་པས་ Output Device ལ་ Speakers འདེམས་དགོས།',
                    '༣. YouTube འམ་བརྙན་འཕྲིན་མཉེན་ཆས་རང་གི་སྒྲ་མཐེབ་ཡར་འཐེན་དགོས།'
                ]
            }
        };

        const faqList = [
            {
                id: 'faq-1',
                question: 'གློག་ཀླད་འགོར་པོ་ཆགས་ན་ཇི་ལྟར་མགྱོགས་པོ་བཟོ་དགོས་སམ།',
                answer: troubleshootingData.slow.steps
            },
            {
                id: 'faq-2',
                question: 'དྲ་རྒྱ་ (Wi-Fi) མཐུད་མི་ཐུབ་པའམ་ཡང་ཡང་ཆད་ན་གང་བྱེད་དགོས།',
                answer: troubleshootingData.wifi.steps
            },
            {
                id: 'faq-3',
                question: 'བོད་ཡིག་ཡིག་གཟུགས་ཆག་པའམ་གྲུ་བཞི་རྟགས་ (□□) འཆར་ན་སེལ་ཐབས་གང་ཡོད།',
                answer: troubleshootingData.font.steps
            },
            {
                id: 'faq-4',
                question: 'གློག་ཀླད་འཁྱགས་ནས་ཙི་གུ་དང་མཐེབ་གཞོང་འགུལ་མི་ཐུབ་ན་ཇི་ལྟར་བྱེད།',
                answer: troubleshootingData.frozen.steps
            },
            {
                id: 'faq-5',
                question: 'བརྙན་འཕྲིན་བལྟ་སྐབས་སྒྲ་མི་གྲགས་ན་བརྟག་དཔྱད་ཇི་ལྟར་བྱེད་དགོས།',
                answer: troubleshootingData.audio.steps
            }
        ];

        const shortcutsData = [
            { func: 'འདྲ་བཤུས། (Copy)', win: 'Ctrl + C', mac: 'Cmd ⌘ + C', desc: 'བདམས་ཟིན་པའི་ཡི་གེའམ་ཡིག་ཆ་འདྲ་བཤུས་རྒྱག་པ།' },
            { func: 'སྦྱར་བ། (Paste)', win: 'Ctrl + V', mac: 'Cmd ⌘ + V', desc: 'འདྲ་བཤུས་བརྒྱབ་པའི་ཡི་གེའམ་ཡིག་ཆ་ས་གནས་གསར་པར་འཇོག་པ།' },
            { func: 'སྤོ་བཤུས། (Cut)', win: 'Ctrl + X', mac: 'Cmd ⌘ + X', desc: 'ཡི་གེའམ་ཡིག་ཆ་ས་གནས་རྙིང་པ་ནས་བླངས་ཏེ་སྤོ་བ།' },
            { func: 'ཕྱིར་འཐེན། (Undo)', win: 'Ctrl + Z', mac: 'Cmd ⌘ + Z', desc: 'ནོར་འཁྲུལ་ཤོར་བའི་ལས་ཀ་སྔོན་མ་དེ་ཕྱིར་འཐེན་བྱེད་པ།' },
            { func: 'ཉར་ཚགས། (Save)', win: 'Ctrl + S', mac: 'Cmd ⌘ + S', desc: 'བཟོ་བཅོས་བརྒྱབ་པའི་ཡིག་ཆ་འཕྲལ་དུ་ཉར་ཚགས་བྱེད་པ།' },
            { func: 'ཡོངས་རྫོགས་འདེམས་པ། (Select All)', win: 'Ctrl + A', mac: 'Cmd ⌘ + A', desc: 'ཤོག་ངོས་ནང་གི་ཡི་གེའམ་ཡིག་ཆ་ཚང་མ་མཉམ་དུ་འདེམས་པ།' },
            { func: 'འཚོལ་བ། (Find)', win: 'Ctrl + F', mac: 'Cmd ⌘ + F', desc: 'ཡིག་ཆའམ་དྲ་ངོས་ནང་མིང་ཚིག་བྱེ་བྲག་པ་ཞིག་འཚོལ་བ།' },
            { func: 'དཔར་བསྐྲུན། (Print)', win: 'Ctrl + P', mac: 'Cmd ⌘ + P', desc: 'ཡིག་ཆ་ཤོག་བུའི་སྟེང་དཔར་བསྐྲུན་རྒྱག་པའམ་ PDF བཟོ་བ།' },
            { func: 'སྐད་ཡིག་བརྗེ་སྒྱུར། (Switch Language)', win: 'Win + Space', mac: 'Ctrl + Space', desc: 'བོད་ཡིག་དང་དབྱིན་ཡིག་མཐེབ་གཞོང་བར་བརྗེ་སྒྱུར་བྱེད་པ།' }
        ];

        // ==========================================
        // 2. RENDER FUNCTIONS
        // ==========================================

        // Render Section 1: Basics Cards
        function renderBasics(filterText = '') {
            const container = document.getElementById('basics-grid');
            const filtered = basicsData.filter(item => 
                item.title.toLowerCase().includes(filterText) || 
                item.summary.toLowerCase().includes(filterText) ||
                item.subtitle.toLowerCase().includes(filterText)
            );

            if (filtered.length === 0) {
                container.innerHTML = `<div class="col-span-full text-center py-8 bg-white rounded-2xl border border-slate-200 text-slate-500">སྡེ་ཚན་འདིའི་ནང་འཚོལ་ཞིབ་དང་མཐུན་པའི་སློབ་ཚན་མ་རྙེད།</div>`;
                return;
            }

            container.innerHTML = filtered.map((item, idx) => `
                <div class="bg-white rounded-2xl border border-slate-200 hover:border-sapphire-700/40 p-6 shadow-sm hover:shadow-md transition-all flex flex-col justify-between group">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <span class="px-3 py-1 rounded-full text-xs font-semibold bg-sapphire-50 text-sapphire-900 border border-sapphire-100">${item.tag}</span>
                            <span class="text-xs font-bold text-slate-400">སློབ་ཚན་ ༠${idx + 1}</span>
                        </div>
                        <h3 class="text-xl font-bold text-sapphire-900 mb-2 group-hover:text-gold-600 transition-colors">${item.title}</h3>
                        <p class="text-xs font-medium text-gold-700 mb-3">${item.subtitle}</p>
                        <p class="text-sm text-slate-600 leading-relaxed mb-5">${item.summary}</p>
                    </div>
                    <div class="pt-4 border-t border-slate-100 flex items-center justify-between">
                        <span class="text-xs text-slate-400">གོམ་པ་ ${item.steps.length} ཅན་གྱི་ལམ་སྟོན།</span>
                        <button onclick="openLessonModal('basic', '${item.id}')" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-sapphire-900 hover:bg-sapphire-800 text-white text-sm font-medium transition-colors shadow-sm">
                            <span>སློབ་ཚན་ལྟ་བ།</span>
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path></svg>
                        </button>
                    </div>
                </div>
            `).join('');
        }

        // Render Section 2: Software Cards
        let currentSoftwareCategory = 'all';

        function renderSoftware(category = 'all', filterText = '') {
            currentSoftwareCategory = category;
            const container = document.getElementById('software-grid');
            
            const filtered = softwareData.filter(item => {
                const matchesCat = category === 'all' || item.category === category;
                const matchesSearch = item.name.toLowerCase().includes(filterText) || 
                                      item.subtitle.toLowerCase().includes(filterText) || 
                                      item.desc.toLowerCase().includes(filterText);
                return matchesCat && matchesSearch;
            });

            if (filtered.length === 0) {
                container.innerHTML = `<div class="col-span-full text-center py-8 bg-white rounded-2xl border border-slate-200 text-slate-500">མཉེན་ཆས་སྡེ་ཚན་འདིའི་ནང་འཚོལ་ཞིབ་དང་མཐུན་པ་མ་རྙེད།</div>`;
                return;
            }

            container.innerHTML = filtered.map(item => `
                <div class="bg-white rounded-2xl border border-slate-200 hover:border-gold-500/50 p-6 shadow-sm hover:shadow-md transition-all flex flex-col justify-between">
                    <div>
                        <div class="flex items-center gap-3 mb-4">
                            <div class="w-11 h-11 rounded-xl ${item.color} text-white flex items-center justify-center font-bold text-lg shadow-sm shrink-0">
                                ${item.name.charAt(0)}
                            </div>
                            <div>
                                <span class="text-xs font-semibold text-gold-600">${item.categoryName}</span>
                                <h3 class="text-lg font-bold text-slate-900 leading-snug">${item.name}</h3>
                            </div>
                        </div>
                        <h4 class="text-sm font-semibold text-sapphire-900 mb-2">${item.subtitle}</h4>
                        <p class="text-sm text-slate-600 leading-relaxed mb-5">${item.desc}</p>
                    </div>
                    <div class="pt-4 border-t border-slate-100 flex justify-end">
                        <button onclick="openLessonModal('software', '${item.id}')" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-sapphire-50 hover:bg-sapphire-900 text-sapphire-900 hover:text-white border border-sapphire-200 hover:border-sapphire-900 text-sm font-semibold transition-all">
                            <span>སློབ་ཚན་ལྟ་བ།</span>
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path></svg>
                        </button>
                    </div>
                </div>
            `).join('');
        }

        // Render Section 3: FAQ Accordion
        function renderFAQs(filterText = '') {
            const container = document.getElementById('faq-container');
            const filtered = faqList.filter(item => 
                item.question.toLowerCase().includes(filterText) || 
                item.answer.some(step => step.toLowerCase().includes(filterText))
            );

            if (filtered.length === 0) {
                container.innerHTML = `<div class="text-center py-8 bg-white rounded-2xl border border-slate-200 text-slate-500">དྲི་བ་དང་མཐུན་པའི་དཀའ་ངལ་སེལ་ཐབས་མ་རྙེད།</div>`;
                return;
            }

            container.innerHTML = filtered.map((faq, idx) => `
                <div class="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
                    <button onclick="toggleAccordion('${faq.id}')" class="w-full px-6 py-4 text-left flex items-center justify-between gap-4 hover:bg-slate-50 transition-colors focus:outline-none">
                        <span class="font-bold text-sapphire-900 text-base sm:text-lg">${faq.question}</span>
                        <span id="icon-${faq.id}" class="w-8 h-8 rounded-full bg-sapphire-50 text-sapphire-900 flex items-center justify-center shrink-0 transition-transform duration-200 ${idx === 0 ? 'rotate-180' : ''}">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        </span>
                    </button>
                    <div id="body-${faq.id}" class="${idx === 0 ? '' : 'hidden'} px-6 pb-5 pt-2 border-t border-slate-100 bg-slate-50/50">
                        <ul class="space-y-3 text-sm sm:text-base text-slate-700">
                            ${faq.answer.map(step => `<li class="flex items-start gap-2.5"><span class="text-gold-600 font-bold mt-0.5">✓</span><span>${step}</span></li>`).join('')}
                        </ul>
                    </div>
                </div>
            `).join('');
        }

        function toggleAccordion(id) {
            const body = document.getElementById(`body-${id}`);
            const icon = document.getElementById(`icon-${id}`);
            body.classList.toggle('hidden');
            icon.classList.toggle('rotate-180');
        }

        // Render Section 4: Keyboard Shortcuts
        let currentOS = 'windows';

        function switchOS(os) {
            currentOS = os;
            const winBtn = document.getElementById('os-win-btn');
            const macBtn = document.getElementById('os-mac-btn');

            if (os === 'windows') {
                winBtn.className = 'px-4 py-2 rounded-lg text-sm font-semibold bg-sapphire-900 text-white shadow transition-all';
                macBtn.className = 'px-4 py-2 rounded-lg text-sm font-semibold text-slate-700 hover:text-sapphire-900 transition-all';
            } else {
                macBtn.className = 'px-4 py-2 rounded-lg text-sm font-semibold bg-sapphire-900 text-white shadow transition-all';
                winBtn.className = 'px-4 py-2 rounded-lg text-sm font-semibold text-slate-700 hover:text-sapphire-900 transition-all';
            }
            renderShortcuts();
        }

        function renderShortcuts() {
            const tbody = document.getElementById('shortcuts-tbody');
            tbody.innerHTML = shortcutsData.map(item => `
                <tr class="hover:bg-sapphire-50/50 transition-colors">
                    <td class="py-3.5 px-4 font-bold text-slate-800">${item.func}</td>
                    <td class="py-3.5 px-4">
                        <kbd class="px-3 py-1.5 text-xs sm:text-sm font-mono font-bold text-sapphire-900 bg-slate-100 border border-slate-300 rounded-lg shadow-sm">
                            ${currentOS === 'windows' ? item.win : item.mac}
                        </kbd>
                    </td>
                    <td class="py-3.5 px-4 text-slate-600">${item.desc}</td>
                </tr>
            `).join('');
        }

        // ==========================================
        // 3. INTERACTIVE WIDGETS & MODAL LOGIC
        // ==========================================

        // Quick Troubleshooter Dropdown Logic
        document.getElementById('symptom-select').addEventListener('change', function(e) {
            const val = e.target.value;
            const resultBox = document.getElementById('diagnostic-result');

            if (!val || !troubleshootingData[val]) {
                resultBox.innerHTML = `<p class="text-sm text-blue-200 text-center">གོང་གི་རེའུ་མིག་ནས་དཀའ་ངལ་ཞིག་བདམས་ཚེ། འདིར་གོམ་པ་རིམ་བགྲོད་ཀྱི་སེལ་ཐབས་འཆར་ཡོང་།</p>`;
                return;
            }

            const data = troubleshootingData[val];
            resultBox.innerHTML = `
                <h4 class="font-bold text-gold-400 text-base mb-3 border-b border-white/20 pb-2">${data.title}</h4>
                <ul class="space-y-2.5 text-sm text-white mb-4">
                    ${data.steps.map(s => `<li class="leading-relaxed">${s}</li>`).join('')}
                </ul>
                <button onclick="askAIPreset('གློག་ཀླད་དཀའ་ངལ་འདིའི་སྐོར་ཞིབ་ཕྲ་འགྲེལ་བཤད་གནང་རོགས།: ${data.title}')" class="w-full py-2.5 px-4 rounded-xl bg-gold-500 hover:bg-gold-600 text-sapphire-950 font-bold text-xs sm:text-sm shadow transition-colors flex items-center justify-center gap-1.5">
                    <span>✦</span> <span>སློབ་སྟོན་རོགས་རམ་པར་ཞིབ་ཕྲ་འདྲི་བ།</span>
                </button>
            `;
        });

        // Software Category Tab Click Handler
        document.querySelectorAll('.sw-tab').forEach(btn => {
            btn.addEventListener('click', function() {
                document.querySelectorAll('.sw-tab').forEach(b => {
                    b.className = 'sw-tab px-4 py-2 rounded-xl text-sm font-medium bg-white text-slate-700 hover:bg-slate-100 border border-slate-200 transition-all';
                });
                this.className = 'sw-tab active px-4 py-2 rounded-xl text-sm font-medium bg-sapphire-900 text-white shadow-sm transition-all';
                
                const searchVal = document.getElementById('live-search').value.trim().toLowerCase();
                renderSoftware(this.dataset.category, searchVal);
            });
        });

        // Lesson Modal Functions
        function openLessonModal(type, id) {
            const modal = document.getElementById('lesson-modal');
            const titleEl = document.getElementById('modal-title');
            const badgeEl = document.getElementById('modal-badge');
            const contentEl = document.getElementById('modal-content');
            const modalAskAiBtn = document.getElementById('modal-ask-ai-btn');

            let lesson = null;
            if (type === 'basic') {
                lesson = basicsData.find(item => item.id === id);
                badgeEl.textContent = lesson.tag;
            } else {
                lesson = softwareData.find(item => item.id === id);
                badgeEl.textContent = `${lesson.categoryName} • ${lesson.name}`;
            }

            if (!lesson) return;

            const lessonTitleText = type === 'basic' ? lesson.title : `${lesson.name} — ${lesson.subtitle}`;
            titleEl.textContent = lessonTitleText;

            modalAskAiBtn.onclick = () => {
                closeModal();
                askAIPreset(`སློབ་ཚན་ «${lessonTitleText}» སྐོར་ལ་ཞིབ་ཕྲ་འགྲེལ་བཤད་དང་དཔེ་མཚོན་སྟོན་རོགས།`);
            };
            
            contentEl.innerHTML = `
                <p class="text-base text-slate-600 bg-slate-50 p-4 rounded-2xl border border-slate-200">
                    ${type === 'basic' ? lesson.summary : lesson.desc}
                </p>
                <div class="space-y-4">
                    <h4 class="font-bold text-sapphire-900 text-lg">གོམ་པ་རིམ་བགྲོད་ཀྱི་ལག་ལེན་ལམ་སྟོན།</h4>
                    ${lesson.steps.map(step => `
                        <div class="p-4 rounded-2xl border border-slate-200 bg-white shadow-sm">
                            <h5 class="font-bold text-sapphire-900 mb-1.5">${step.title}</h5>
                            <p class="text-sm sm:text-base text-slate-700 leading-relaxed">${step.desc}</p>
                        </div>
                    `).join('')}
                </div>
                <div class="p-4 rounded-2xl bg-gold-50 border border-gold-200 flex items-start gap-3">
                    <span class="text-gold-600 text-xl font-bold">💡</span>
                    <div>
                        <h5 class="font-bold text-gold-900 text-sm">དམིགས་བསལ་མན་ངག (Pro Tip):</h5>
                        <p class="text-sm text-gold-900/90 mt-0.5">${lesson.tip}</p>
                    </div>
                </div>
            `;

            modal.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeModal() {
            const modal = document.getElementById('lesson-modal');
            modal.classList.add('hidden');
            document.body.style.overflow = '';
        }

        // Close modal on Escape key
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                closeModal();
                closeAIChatDrawer();
            }
        });

        // ==========================================
        // 5. TUTOR ASSISTANT SERVICE (སློབ་སྟོན་རོགས་རམ་པ།)
        // ==========================================

        let aiChatHistory = [];
        let isAiLoading = false;

        const AI_SYSTEM_PROMPT = `You are 'ནོར་བུ་སློབ་སྟོན་རོགས་རམ་པ།' (Norbu Computer Tutor & Troubleshooter), a patient, polite, and highly knowledgeable Tibetan computer instructor for the website 'ནོར་བུ་གློག་ཀླད་ཤེས་བྱ་ཀུན་འདུས།'.
Rules:
1. Never refer to yourself as an AI or artificial intelligence; always introduce yourself simply as 'ནོར་བུ་སློབ་སྟོན་རོགས་རམ་པ།'.
2. Always respond primarily in clear, natural, polite, and easy-to-understand Tibetan (བོད་ཡིག).
3. When introducing technical terms, software names, or shortcuts, include the English term in parentheses for clarity—for example: ཡིག་ཁུག་ (Folder), མཉེན་ཆས་ (Software), འདྲ་བཤུས་ (Copy - Ctrl+C).
4. Structure your explanations cleanly using numbered steps (༡། ༢། ༣།) and bullet points so beginners can easily follow along.
5. Cover Windows, macOS, Tibetan Unicode/Monlam fonts, Microsoft Office, internet safety, and general hardware/software troubleshooting accurately.
6. Keep a warm, encouraging tone suitable for Tibetan students, elders, and office workers learning technology.`;

        function openAIChatDrawer(prefillText = '') {
            const drawer = document.getElementById('ai-chat-drawer');
            const input = document.getElementById('ai-chat-input');
            drawer.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
            if (prefillText) {
                input.value = prefillText;
            }
            setTimeout(() => input.focus(), 100);
        }

        function closeAIChatDrawer() {
            const drawer = document.getElementById('ai-chat-drawer');
            drawer.classList.add('hidden');
            document.body.style.overflow = '';
        }

        function askAIPreset(questionText) {
            openAIChatDrawer();
            const input = document.getElementById('ai-chat-input');
            input.value = questionText;
            handleSendAIMessage(questionText);
        }

        function sendSuggestedChip(questionText) {
            if (isAiLoading) return;
            const input = document.getElementById('ai-chat-input');
            input.value = questionText;
            handleSendAIMessage(questionText);
        }

        function clearAIChat() {
            aiChatHistory = [];
            const messagesContainer = document.getElementById('ai-chat-messages');
            messagesContainer.innerHTML = `
                <div class="flex items-start gap-3">
                    <div class="w-8 h-8 rounded-lg bg-sapphire-900 text-gold-400 flex items-center justify-center font-bold text-sm shrink-0 mt-1">✦</div>
                    <div class="bg-white border border-slate-200 rounded-2xl rounded-tl-none p-4 shadow-sm text-sm sm:text-base text-slate-800 space-y-2 max-w-[88%]">
                        <p class="font-bold text-sapphire-900">གླེང་མོལ་གསར་པ་འགོ་བཙུགས་ཡོད།</p>
                        <p>ཁྱེད་ལ་གློག་ཀླད་སྐོར་གྱི་དྲི་བ་གང་ཡོད་ན་འདྲི་རོགས།</p>
                    </div>
                </div>
            `;
        }

        function escapeHTML(str) {
            return str
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function formatAIResponse(rawText) {
            let safe = escapeHTML(rawText);
            // Bold (**text**)
            safe = safe.replace(/\*\*(.*?)\*\*/g, '<strong class="font-bold text-sapphire-900">$1</strong>');
            // Inline code (`code`)
            safe = safe.replace(/`([^`]+)`/g, '<code class="px-1.5 py-0.5 bg-slate-100 border border-slate-300 rounded text-xs font-mono text-sapphire-900">$1</code>');
            // Convert newlines to paragraphs/breaks cleanly
            const lines = safe.split('\n');
            return lines.map(line => {
                const trimmed = line.trim();
                if (!trimmed) return '<div class="h-2"></div>';
                if (trimmed.startsWith('- ') || trimmed.startsWith('* ')) {
                    return `<div class="flex items-start gap-2 pl-1"><span class="text-gold-600 font-bold">•</span><span>${trimmed.substring(2)}</span></div>`;
                }
                return `<p class="leading-relaxed">${trimmed}</p>`;
            }).join('');
        }

        function appendChatMessage(role, text, isError = false) {
            const messagesContainer = document.getElementById('ai-chat-messages');
            const wrapper = document.createElement('div');

            if (role === 'user') {
                wrapper.className = 'flex items-start justify-end gap-3';
                wrapper.innerHTML = `
                    <div class="bg-sapphire-900 text-white rounded-2xl rounded-tr-none px-4 py-3 shadow-sm text-sm sm:text-base max-w-[85%] leading-relaxed">
                        ${escapeHTML(text)}
                    </div>
                `;
            } else {
                wrapper.className = 'flex items-start gap-3';
                const bubbleStyle = isError
                    ? 'bg-rose-50 border-rose-200 text-rose-900'
                    : 'bg-white border-slate-200 text-slate-800';
                wrapper.innerHTML = `
                    <div class="w-8 h-8 rounded-lg bg-sapphire-900 text-gold-400 flex items-center justify-center font-bold text-sm shrink-0 mt-1">✦</div>
                    <div class="border ${bubbleStyle} rounded-2xl rounded-tl-none p-4 shadow-sm text-sm sm:text-base space-y-1.5 max-w-[88%]">
                        ${isError ? escapeHTML(text) : formatAIResponse(text)}
                    </div>
                `;
            }

            messagesContainer.appendChild(wrapper);
            messagesContainer.scrollTop = messagesContainer.scrollHeight;
        }

        function showLoadingIndicator() {
            const messagesContainer = document.getElementById('ai-chat-messages');
            const loader = document.createElement('div');
            loader.id = 'ai-loading-bubble';
            loader.className = 'flex items-start gap-3';
            loader.innerHTML = `
                <div class="w-8 h-8 rounded-lg bg-sapphire-900 text-gold-400 flex items-center justify-center font-bold text-sm shrink-0 mt-1">✦</div>
                <div class="bg-white border border-slate-200 rounded-2xl rounded-tl-none px-4 py-3 shadow-sm text-sm text-sapphire-900 flex items-center gap-2.5">
                    <span class="inline-block w-2 h-2 rounded-full bg-gold-500 animate-bounce"></span>
                    <span class="inline-block w-2 h-2 rounded-full bg-gold-500 animate-bounce" style="animation-delay: 0.15s"></span>
                    <span class="inline-block w-2 h-2 rounded-full bg-gold-500 animate-bounce" style="animation-delay: 0.3s"></span>
                    <span class="font-medium">ལན་འཚོལ་བཞིན་པ།...</span>
                </div>
            `;
            messagesContainer.appendChild(loader);
            messagesContainer.scrollTop = messagesContainer.scrollHeight;
        }

        function removeLoadingIndicator() {
            const loader = document.getElementById('ai-loading-bubble');
            if (loader) loader.remove();
        }

        async function fetchGeminiWithRetry(payload, maxRetries = 4) {
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
            let delay = 1000;

            for (let attempt = 0; attempt <= maxRetries; attempt++) {
                try {
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });

                    if (!response.ok) {
                        if ((response.status === 429 || response.status >= 500) && attempt < maxRetries) {
                            await new Promise(resolve => setTimeout(resolve, delay));
                            delay *= 2;
                            continue;
                        }
                        throw new Error(`API HTTP Error: ${response.status}`);
                    }

                    return await response.json();
                } catch (err) {
                    if (attempt < maxRetries) {
                        await new Promise(resolve => setTimeout(resolve, delay));
                        delay *= 2;
                    } else {
                        throw err;
                    }
                }
            }
        }

        async function handleSendAIMessage(userText) {
            const trimmed = userText.trim();
            if (!trimmed || isAiLoading) return;

            const input = document.getElementById('ai-chat-input');
            const sendBtn = document.getElementById('ai-send-btn');

            input.value = '';
            isAiLoading = true;
            sendBtn.disabled = true;

            appendChatMessage('user', trimmed);
            aiChatHistory.push({ role: 'user', parts: [{ text: trimmed }] });
            showLoadingIndicator();

            const payload = {
                contents: aiChatHistory,
                systemInstruction: {
                    parts: [{ text: AI_SYSTEM_PROMPT }]
                }
            };

            try {
                const result = await fetchGeminiWithRetry(payload);
                removeLoadingIndicator();

                const replyText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                if (replyText) {
                    aiChatHistory.push({ role: 'model', parts: [{ text: replyText }] });
                    appendChatMessage('model', replyText);
                } else {
                    aiChatHistory.pop();
                    appendChatMessage('model', 'དགོངས་དག ལན་འདེབས་འདོན་ཐུབ་མ་སོང་། ཡང་བསྐྱར་ཚོད་ལྟ་གནང་རོགས།', true);
                }
            } catch (error) {
                removeLoadingIndicator();
                aiChatHistory.pop();
                appendChatMessage('model', 'དྲ་རྒྱའི་འབྲེལ་མཐུད་ལ་དཀའ་ངལ་འཕྲད་སོང་། ཅུང་ཙམ་རྗེས་སུ་བསྐྱར་དུ་ཚོད་ལྟ་གནང་རོགས།', true);
            } finally {
                isAiLoading = false;
                sendBtn.disabled = false;
                input.focus();
            }
        }

        document.getElementById('ai-chat-form').addEventListener('submit', function(e) {
            e.preventDefault();
            const input = document.getElementById('ai-chat-input');
            handleSendAIMessage(input.value);
        });

        document.getElementById('ai-chat-input').addEventListener('keydown', function(e) {
            if (e.key === 'Enter' && !e.shiftKey) {
                e.preventDefault();
                handleSendAIMessage(this.value);
            }
        });

        // ==========================================
        // 4. LIVE SEARCH & MOBILE MENU
        // ==========================================

        const searchInput = document.getElementById('live-search');
        const clearSearchBtn = document.getElementById('clear-search');
        const searchBanner = document.getElementById('search-banner');
        const searchStatusText = document.getElementById('search-status-text');

        searchInput.addEventListener('input', function(e) {
            const query = e.target.value.trim().toLowerCase();
            
            if (query.length > 0) {
                clearSearchBtn.classList.remove('hidden');
                searchBanner.classList.remove('hidden');
                searchStatusText.textContent = `«${e.target.value}» ཞེས་པའི་འཚོལ་ཞིབ་འབྲས་བུ་གཤམ་གྱི་སྡེ་ཚན་ཁག་ཏུ་བཀོད་ཡོད།`;
            } else {
                clearSearchBtn.classList.add('hidden');
                searchBanner.classList.add('hidden');
            }

            renderBasics(query);
            renderSoftware(currentSoftwareCategory, query);
            renderFAQs(query);
        });

        function resetSearch() {
            searchInput.value = '';
            clearSearchBtn.classList.add('hidden');
            searchBanner.classList.add('hidden');
            renderBasics('');
            renderSoftware(currentSoftwareCategory, '');
            renderFAQs('');
        }

        clearSearchBtn.addEventListener('click', resetSearch);

        // Mobile Menu Toggle
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const navContainer = document.getElementById('nav-container');

        mobileMenuBtn.addEventListener('click', () => {
            navContainer.classList.toggle('hidden');
            navContainer.classList.toggle('flex');
        });

        // Close mobile menu when clicking a navigation link
        navContainer.querySelectorAll('a').forEach(link => {
            link.addEventListener('click', () => {
                if (window.innerWidth < 1024) {
                    navContainer.classList.add('hidden');
                    navContainer.classList.remove('flex');
                }
            });
        });

        // Initialize All Sections on Load
        window.addEventListener('DOMContentLoaded', () => {
            renderBasics();
            renderSoftware();
            renderFAQs();
            renderShortcuts();
        });
    </script>
</body>
</html>
