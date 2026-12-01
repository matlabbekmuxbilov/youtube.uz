<!DOCTYPE html>
<html lang="uz" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>YouTube UZ — Video Platforma</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Roboto -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Roboto', 'Inter', 'sans-serif'],
                    },
                    colors: {
                        yt: {
                            dark: '#0f0f0f',
                            darkElevated: '#272727',
                            darkHover: '#3f3f3f',
                            red: '#ff0000',
                            lightHover: '#f2f2f2',
                            lightElevated: '#f2f2f2'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(144, 144, 144, 0.4);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(144, 144, 144, 0.7);
        }
        /* Hide scrollbar for category pills */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        /* Line clamp utilities */
        .line-clamp-2 {
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
    </style>
</head>
<body class="bg-white text-zinc-900 dark:bg-[#0f0f0f] dark:text-[#f1f1f1] transition-colors duration-200 selection:bg-red-600 selection:text-white">

    <!-- ==================== HEADER ==================== -->
    <header class="fixed top-0 left-0 right-0 h-14 bg-white/95 dark:bg-[#0f0f0f]/95 backdrop-blur-md z-50 px-3 sm:px-4 flex items-center justify-between border-b border-zinc-200/70 dark:border-zinc-800/70">
        <!-- Left: Menu & Logo -->
        <div class="flex items-center gap-2 sm:gap-4">
            <button id="menuToggleBtn" class="p-2 rounded-full hover:bg-zinc-200 dark:hover:bg-[#272727] transition active:scale-95" title="Menyu">
                <i data-lucide="menu" class="w-5 h-5"></i>
            </button>
            <a href="#" id="logoHomeBtn" class="flex items-center gap-1.5 group">
                <div class="w-8 h-6 bg-[#ff0000] rounded-lg flex items-center justify-center shadow-sm group-hover:scale-105 transition-transform">
                    <svg viewBox="0 0 24 24" class="w-4 h-4 fill-white ml-0.5">
                        <path d="M8 5v14l11-7z"/>
                    </svg>
                </div>
                <div class="flex items-start">
                    <span class="font-bold text-lg sm:text-xl tracking-tighter">YouTube</span>
                    <span class="text-[10px] font-semibold text-zinc-500 dark:text-zinc-400 ml-1 mt-0.5">UZ</span>
                </div>
            </a>
        </div>

        <!-- Center: Search Bar -->
        <div class="flex-1 max-w-2xl mx-2 sm:mx-6 flex items-center gap-2">
            <form id="searchForm" class="flex-1 flex items-center">
                <div class="flex flex-1 items-center bg-zinc-100 dark:bg-[#121212] border border-zinc-300 dark:border-[#303030] focus-within:border-blue-500 dark:focus-within:border-blue-500 rounded-l-full px-3 sm:px-4 h-9 sm:h-10 transition">
                    <i data-lucide="search" class="w-4 h-4 text-zinc-400 hidden sm:block mr-2"></i>
                    <input 
                        type="text" 
                        id="searchInput" 
                        placeholder="Qidirish..." 
                        class="w-full bg-transparent outline-none text-sm placeholder-zinc-500 dark:placeholder-zinc-400"
                    >
                    <button type="button" id="clearSearchBtn" class="hidden text-zinc-400 hover:text-zinc-600 dark:hover:text-white p-1">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>
                <button type="submit" class="h-9 sm:h-10 px-4 sm:px-5 bg-zinc-200/80 dark:bg-[#222222] hover:bg-zinc-300 dark:hover:bg-[#303030] border border-l-0 border-zinc-300 dark:border-[#303030] rounded-r-full flex items-center justify-center transition" title="Qidirish">
                    <i data-lucide="search" class="w-4 h-4 sm:w-5 sm:h-5"></i>
                </button>
            </form>
            <button id="voiceSearchBtn" class="hidden md:flex p-2.5 rounded-full bg-zinc-100 dark:bg-[#222222] hover:bg-zinc-200 dark:hover:bg-[#303030] transition active:scale-95" title="Ovozli qidiruv">
                <i data-lucide="mic" class="w-5 h-5"></i>
            </button>
        </div>

        <!-- Right: Actions & Profile -->
        <div class="flex items-center gap-1.5 sm:gap-2.5">
            <!-- Theme Toggle -->
            <button id="themeToggleBtn" class="p-2 rounded-full hover:bg-zinc-200 dark:hover:bg-[#272727] transition" title="Mavzuni o'zgartirish">
                <i data-lucide="sun" class="w-5 h-5 hidden dark:block text-amber-400"></i>
                <i data-lucide="moon" class="w-5 h-5 block dark:hidden text-zinc-700"></i>
            </button>

            <!-- Create / Upload Button -->
            <button id="openUploadModalBtn" class="flex items-center gap-1.5 px-3 py-1.5 sm:px-3.5 sm:py-2 rounded-full bg-zinc-100 dark:bg-[#272727] hover:bg-zinc-200 dark:hover:bg-[#3f3f3f] text-sm font-medium transition active:scale-95">
                <i data-lucide="plus" class="w-4 h-4 sm:w-5 sm:h-5"></i>
                <span class="hidden sm:inline">Yaratish</span>
            </button>

            <!-- Notifications -->
            <div class="relative">
                <button id="notifBtn" class="p-2 rounded-full hover:bg-zinc-200 dark:hover:bg-[#272727] transition relative" title="Bildirishnomalar">
                    <i data-lucide="bell" class="w-5 h-5"></i>
                    <span class="absolute top-1.5 right-1.5 w-2 h-2 bg-red-600 rounded-full"></span>
                </button>
                <!-- Notifications Dropdown -->
                <div id="notifDropdown" class="hidden absolute right-0 mt-2 w-80 bg-white dark:bg-[#222222] border border-zinc-200 dark:border-zinc-700 rounded-2xl shadow-2xl overflow-hidden z-50">
                    <div class="px-4 py-3 border-b border-zinc-200 dark:border-zinc-700 flex justify-between items-center">
                        <span class="font-semibold text-sm">Bildirishnomalar</span>
                        <span class="text-xs text-blue-500 cursor-pointer hover:underline" id="markReadBtn">O'qilgan deb belgilash</span>
                    </div>
                    <div class="max-h-72 overflow-y-auto divide-y divide-zinc-100 dark:divide-zinc-800">
                        <div class="p-3 hover:bg-zinc-100 dark:hover:bg-zinc-800/70 flex gap-3 cursor-pointer">
                            <div class="w-9 h-9 rounded-full bg-blue-600 text-white flex items-center justify-center font-bold text-xs shrink-0">UT</div>
                            <div>
                                <p class="text-xs leading-snug"><span class="font-semibold">Uzbek Tech</span> yangi video yukladi: "2026-yilda Sun'iy Intellekt"</p>
                                <span class="text-[11px] text-zinc-500">2 soat oldin</span>
                            </div>
                        </div>
                        <div class="p-3 hover:bg-zinc-100 dark:hover:bg-zinc-800/70 flex gap-3 cursor-pointer">
                            <div class="w-9 h-9 rounded-full bg-emerald-600 text-white flex items-center justify-center font-bold text-xs shrink-0">SF</div>
                            <div>
                                <p class="text-xs leading-snug"><span class="font-semibold">Sport Futbol UZ</span> jonli efirni boshladi!</p>
                                <span class="text-[11px] text-zinc-500">5 soat oldin</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- User Avatar -->
            <button id="profileBtn" class="w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-gradient-to-tr from-red-600 to-orange-500 text-white font-semibold text-sm flex items-center justify-center shadow hover:opacity-90 transition ml-1" title="Sizning profilingiz">
                A
            </button>
        </div>
    </header>

    <!-- ==================== MAIN CONTAINER ==================== -->
    <div class="pt-14 flex min-h-screen">

        <!-- Mobile Backdrop for Sidebar -->
        <div id="sidebarBackdrop" class="fixed inset-0 bg-black/50 z-30 hidden lg:hidden"></div>

        <!-- ==================== SIDEBAR ==================== -->
        <aside id="sidebar" class="fixed top-14 left-0 bottom-0 w-60 bg-white dark:bg-[#0f0f0f] border-r border-zinc-200/70 dark:border-zinc-800/70 z-40 overflow-y-auto transition-transform duration-200 -translate-x-full lg:translate-x-0 px-3 py-3">
            <!-- Primary Links -->
            <nav class="space-y-1">
                <button data-nav="home" class="nav-item active w-full flex items-center gap-4 px-3 py-2.5 rounded-xl text-sm font-medium bg-zinc-200/80 dark:bg-[#272727] transition">
                    <i data-lucide="home" class="w-5 h-5"></i>
                    <span>Asosiy</span>
                </button>
                <button data-nav="shorts" class="nav-item w-full flex items-center gap-4 px-3 py-2.5 rounded-xl text-sm font-medium hover:bg-zinc-100 dark:hover:bg-[#272727] transition">
                    <i data-lucide="zap" class="w-5 h-5 text-red-500"></i>
                    <span>Shorts</span>
                </button>
                <button data-nav="subscriptions" class="nav-item w-full flex items-center gap-4 px-3 py-2.5 rounded-xl text-sm font-medium hover:bg-zinc-100 dark:hover:bg-[#272727] transition">
                    <i data-lucide="users" class="w-5 h-5"></i>
                    <span>Obunalar</span>
                </button>
            </nav>

            <hr class="my-3 border-zinc-200 dark:border-zinc-800">

            <!-- Library Links -->
            <div class="space-y-1">
                <div class="px-3 py-1.5 text-xs font-semibold uppercase tracking-wider text-zinc-500 dark:text-zinc-400">
                    Siz uchun
                </div>
                <button data-nav="history" class="nav-item w-full flex items-center gap-4 px-3 py-2.5 rounded-xl text-sm font-medium hover:bg-zinc-100 dark:hover:bg-[#272727] transition">
                    <i data-lucide="history" class="w-5 h-5"></i>
                    <span>Tarix</span>
                </button>
                <button data-nav="liked" class="nav-item w-full flex items-center gap-4 px-3 py-2.5 rounded-xl text-sm font-medium hover:bg-zinc-100 dark:hover:bg-[#272727] transition">
                    <i data-lucide="thumbs-up" class="w-5 h-5"></i>
                    <span>Yoqqan videolar</span>
                </button>
            </div>

            <hr class="my-3 border-zinc-200 dark:border-zinc-800">

            <!-- Subscribed Channels -->
            <div class="space-y-1">
                <div class="px-3 py-1.5 text-xs font-semibold uppercase tracking-wider text-zinc-500 dark:text-zinc-400">
                    Obuna bo'lingan kanallar
                </div>
                <div id="sidebarSubscriptionsList" class="space-y-1">
                    <!-- Populated via JS -->
                </div>
            </div>

            <hr class="my-3 border-zinc-200 dark:border-zinc-800">
            <div class="px-3 py-2 text-[11px] text-zinc-500 dark:text-zinc-500 space-y-1">
                <p>YouTube UZ Klon © 2026</p>
                <p>O'zbek tilidagi zamonaviy video platforma</p>
            </div>
        </aside>

        <!-- ==================== MAIN CONTENT AREA ==================== -->
        <main id="mainContent" class="flex-1 lg:ml-60 transition-all duration-200 min-w-0">
            
            <!-- VIEW 1: HOME / FEED VIEW -->
            <div id="feedView" class="block">
                <!-- Category Filter Pills -->
                <div class="sticky top-14 z-20 bg-white/95 dark:bg-[#0f0f0f]/95 backdrop-blur-md px-4 py-3 border-b border-zinc-200/50 dark:border-zinc-800/50">
                    <div id="categoryPills" class="flex items-center gap-2.5 overflow-x-auto no-scrollbar">
                        <!-- Pills generated by JS -->
                    </div>
                </div>

                <!-- Section Banner (shows when viewing History / Liked / Subscriptions / Search) -->
                <div id="feedHeaderBanner" class="hidden px-4 sm:px-6 pt-5 pb-1 flex items-center justify-between">
                    <div>
                        <h2 id="feedHeaderTitle" class="text-xl font-bold"></h2>
                        <p id="feedHeaderSubtitle" class="text-xs text-zinc-500 dark:text-zinc-400 mt-0.5"></p>
                    </div>
                    <button id="resetFilterBtn" class="text-xs font-medium px-3 py-1.5 rounded-full bg-zinc-200 dark:bg-[#272727] hover:bg-zinc-300 dark:hover:bg-[#3f3f3f] transition">
                        Barchasini ko'rish
                    </button>
                </div>

                <!-- Video Grid -->
                <div id="videoGrid" class="p-4 sm:p-6 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-x-4 gap-y-7">
                    <!-- Video Cards populated via JS -->
                </div>

                <!-- Empty State -->
                <div id="emptyState" class="hidden flex-col items-center justify-center py-20 px-4 text-center">
                    <div class="w-16 h-16 rounded-full bg-zinc-100 dark:bg-[#272727] flex items-center justify-center mb-4">
                        <i data-lucide="video-off" class="w-8 h-8 text-zinc-400"></i>
                    </div>
                    <h3 class="text-lg font-semibold">Hech qanday video topilmadi</h3>
                    <p class="text-sm text-zinc-500 dark:text-zinc-400 max-w-md mt-1">Qidiruv so'zini o'zgartirib ko'ring yoki "+ Yaratish" tugmasi orqali yangi video qo'shing.</p>
                </div>
            </div>

            <!-- VIEW 2: WATCH / VIDEO PLAYER VIEW -->
            <div id="watchView" class="hidden max-w-[1600px] mx-auto px-3 sm:px-6 py-5">
                <div class="flex flex-col xl:flex-row gap-6">
                    
                    <!-- Left Column: Player, Details, Comments -->
                    <div class="flex-1 min-w-0">
                        <!-- Video Player Container -->
                        <div class="relative w-full aspect-video bg-black rounded-2xl overflow-hidden shadow-xl border border-zinc-200/20 dark:border-zinc-800">
                            <div id="playerContainer" class="w-full h-full">
                                <!-- Iframe or HTML5 Video injected here -->
                            </div>
                        </div>

                        <!-- Video Title -->
                        <h1 id="watchTitle" class="text-lg sm:text-xl font-bold mt-4 leading-snug"></h1>

                        <!-- Channel Info & Action Buttons Bar -->
                        <div class="mt-3 flex flex-col md:flex-row md:items-center justify-between gap-4 pb-3 border-b border-zinc-200 dark:border-zinc-800">
                            <!-- Channel Info + Subscribe -->
                            <div class="flex items-center justify-between sm:justify-start gap-4">
                                <div class="flex items-center gap-3">
                                    <div id="watchChannelAvatar" class="w-10 h-10 rounded-full flex items-center justify-center text-white font-bold text-sm shrink-0"></div>
                                    <div>
                                        <div class="flex items-center gap-1">
                                            <h3 id="watchChannelName" class="font-semibold text-sm sm:text-base"></h3>
                                            <i data-lucide="check-circle-2" class="w-3.5 h-3.5 text-zinc-500"></i>
                                        </div>
                                        <p id="watchChannelSubs" class="text-xs text-zinc-500 dark:text-zinc-400"></p>
                                    </div>
                                </div>

                                <button id="watchSubscribeBtn" class="px-4 py-2 rounded-full text-sm font-semibold transition active:scale-95">
                                    Obuna bo'lish
                                </button>
                            </div>

                            <!-- Action Pills (Like / Dislike / Share) -->
                            <div class="flex items-center gap-2 overflow-x-auto no-scrollbar">
                                <!-- Like / Dislike Combined Pill -->
                                <div class="flex items-center bg-zinc-100 dark:bg-[#272727] rounded-full overflow-hidden">
                                    <button id="watchLikeBtn" class="flex items-center gap-2 px-4 py-2 text-sm font-medium hover:bg-zinc-200 dark:hover:bg-[#3f3f3f] transition">
                                        <i data-lucide="thumbs-up" class="w-4 h-4"></i>
                                        <span id="watchLikeCount">0</span>
                                    </button>
                                    <div class="w-[1px] h-5 bg-zinc-300 dark:bg-zinc-600"></div>
                                    <button id="watchDislikeBtn" class="px-3.5 py-2 hover:bg-zinc-200 dark:hover:bg-[#3f3f3f] transition" title="Yoqmadi">
                                        <i data-lucide="thumbs-down" class="w-4 h-4"></i>
                                    </button>
                                </div>

                                <!-- Share Button -->
                                <button id="watchShareBtn" class="flex items-center gap-2 px-4 py-2 rounded-full bg-zinc-100 dark:bg-[#272727] hover:bg-zinc-200 dark:hover:bg-[#3f3f3f] text-sm font-medium transition active:scale-95">
                                    <i data-lucide="share-2" class="w-4 h-4"></i>
                                    <span>Ulashish</span>
                                </button>

                                <!-- Back to Feed Button -->
                                <button id="backToFeedBtn" class="flex items-center gap-1.5 px-3.5 py-2 rounded-full bg-zinc-100 dark:bg-[#272727] hover:bg-zinc-200 dark:hover:bg-[#3f3f3f] text-sm font-medium transition">
                                    <i data-lucide="arrow-left" class="w-4 h-4"></i>
                                    <span class="hidden sm:inline">Ortga</span>
                                </button>
                            </div>
                        </div>

                        <!-- Description Box -->
                        <div class="mt-3 p-3.5 rounded-xl bg-zinc-100 dark:bg-[#272727]/80 hover:bg-zinc-200/70 dark:hover:bg-[#272727] transition cursor-pointer" id="descriptionBox">
                            <div class="flex items-center gap-2 text-xs sm:text-sm font-semibold mb-1.5">
                                <span id="watchViews"></span>
                                <span>•</span>
                                <span id="watchDate"></span>
                                <span id="watchCategoryBadge" class="ml-1 px-2 py-0.5 rounded-md bg-blue-500/15 text-blue-500 text-xs"></span>
                            </div>
                            <p id="watchDescription" class="text-sm text-zinc-700 dark:text-zinc-300 whitespace-pre-line leading-relaxed"></p>
                        </div>

                        <!-- Comments Section -->
                        <div class="mt-6">
                            <div class="flex items-center gap-4 mb-4">
                                <h3 class="text-base sm:text-lg font-bold"><span id="commentsCount">0</span> ta izoh</h3>
                            </div>

                            <!-- Add Comment Form -->
                            <form id="commentForm" class="flex items-start gap-3 mb-6">
                                <div class="w-9 h-9 rounded-full bg-gradient-to-tr from-red-600 to-orange-500 text-white font-semibold text-sm flex items-center justify-center shrink-0">
                                    A
                                </div>
                                <div class="flex-1">
                                    <input 
                                        type="text" 
                                        id="commentInput" 
                                        placeholder="Izoh qoldiring..." 
                                        class="w-full bg-transparent border-b border-zinc-300 dark:border-zinc-700 focus:border-zinc-900 dark:focus:border-white py-1.5 text-sm outline-none transition"
                                        required
                                    >
                                    <div class="flex justify-end gap-2 mt-2">
                                        <button type="button" id="cancelCommentBtn" class="px-3.5 py-1.5 rounded-full text-xs font-medium hover:bg-zinc-200 dark:hover:bg-[#272727] transition">
                                            Bekor qilish
                                        </button>
                                        <button type="submit" class="px-4 py-1.5 rounded-full text-xs font-semibold bg-blue-600 hover:bg-blue-700 text-white transition">
                                            Izoh qoldirish
                                        </button>
                                    </div>
                                </div>
                            </form>

                            <!-- Comments List -->
                            <div id="commentsList" class="space-y-4">
                                <!-- Populated via JS -->
                            </div>
                        </div>
                    </div>

                    <!-- Right Column: Up Next Sidebar -->
                    <div class="w-full xl:w-[400px] shrink-0">
                        <div class="flex items-center justify-between mb-3">
                            <h3 class="font-bold text-base">Keyingi videolar</h3>
                        </div>
                        <div id="upNextList" class="space-y-3">
                            <!-- Populated via JS -->
                        </div>
                    </div>

                </div>
            </div>

        </main>
    </div>

    <!-- ==================== ADD VIDEO MODAL (+ Yaratish) ==================== -->
    <div id="uploadModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/70 backdrop-blur-sm p-4">
        <div class="bg-white dark:bg-[#212121] border border-zinc-200 dark:border-zinc-700 w-full max-w-lg rounded-2xl shadow-2xl overflow-hidden animate-in fade-in zoom-in-95 duration-150">
            <div class="px-5 py-4 border-b border-zinc-200 dark:border-zinc-700 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <div class="w-7 h-7 rounded-full bg-red-600 text-white flex items-center justify-center">
                        <i data-lucide="upload" class="w-4 h-4"></i>
                    </div>
                    <h3 class="font-bold text-base sm:text-lg">Yangi video yuklash</h3>
                </div>
                <button id="closeUploadModalBtn" class="p-1.5 rounded-full hover:bg-zinc-200 dark:hover:bg-zinc-700 transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form id="uploadVideoForm" class="p-5 space-y-4 max-h-[80vh] overflow-y-auto">
                <div>
                    <label class="block text-xs font-semibold uppercase text-zinc-500 dark:text-zinc-400 mb-1">Video sarlavhasi *</label>
                    <input type="text" id="newVideoTitle" required placeholder="Masalan: JavaScript 1 soatda to'liq kurs" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-[#121212] border border-zinc-300 dark:border-zinc-700 text-sm outline-none focus:border-blue-500">
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold uppercase text-zinc-500 dark:text-zinc-400 mb-1">Kanal nomi *</label>
                        <input type="text" id="newVideoChannel" required placeholder="Masalan: Dasturchi UZ" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-[#121212] border border-zinc-300 dark:border-zinc-700 text-sm outline-none focus:border-blue-500">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold uppercase text-zinc-500 dark:text-zinc-400 mb-1">Kategoriya *</label>
                        <select id="newVideoCategory" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-[#121212] border border-zinc-300 dark:border-zinc-700 text-sm outline-none focus:border-blue-500">
                            <option value="Dasturlash">Dasturlash</option>
                            <option value="Futbol">Futbol</option>
                            <option value="Musiqa">Musiqa</option>
                            <option value="O‘yinlar">O‘yinlar</option>
                            <option value="Texnologiya">Texnologiya</option>
                            <option value="Sayohat">Sayohat</option>
                        </select>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase text-zinc-500 dark:text-zinc-400 mb-1">YouTube havola yoki Video URL *</label>
                    <input type="text" id="newVideoUrl" required placeholder="https://www.youtube.com/watch?v=... yoki MP4 havola" class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-[#121212] border border-zinc-300 dark:border-zinc-700 text-sm outline-none focus:border-blue-500">
                    <p class="text-[11px] text-zinc-500 mt-1">YouTube video havolasi kiritilsa, muqova avtomatik olinadi!</p>
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase text-zinc-500 dark:text-zinc-400 mb-1">Muqova (Thumbnail) URL (ixtiyoriy)</label>
                    <input type="url" id="newVideoThumb" placeholder="https://..." class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-[#121212] border border-zinc-300 dark:border-zinc-700 text-sm outline-none focus:border-blue-500">
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase text-zinc-500 dark:text-zinc-400 mb-1">Video tavsifi</label>
                    <textarea id="newVideoDesc" rows="2" placeholder="Video haqida qisqacha ma'lumot..." class="w-full px-3.5 py-2 rounded-xl bg-zinc-100 dark:bg-[#121212] border border-zinc-300 dark:border-zinc-700 text-sm outline-none focus:border-blue-500"></textarea>
                </div>

                <div class="pt-2 flex justify-end gap-2">
                    <button type="button" id="cancelUploadBtn" class="px-4 py-2 rounded-full text-sm font-medium hover:bg-zinc-200 dark:hover:bg-zinc-700 transition">
                        Bekor qilish
                    </button>
                    <button type="submit" class="px-5 py-2 rounded-full text-sm font-semibold bg-red-600 hover:bg-red-700 text-white shadow transition">
                        Nashr qilish
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- ==================== TOAST NOTIFICATION ==================== -->
    <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden items-center gap-2.5 px-4 py-3 rounded-xl bg-zinc-900 dark:bg-zinc-100 text-white dark:text-zinc-900 text-sm font-medium shadow-2xl transition-all">
        <i data-lucide="check-circle" class="w-4 h-4 text-emerald-400 dark:text-emerald-600"></i>
        <span id="toastMessage">Amal bajarildi</span>
    </div>

    <!-- ==================== JAVASCRIPT LOGIC ==================== -->
    <script>
        // --- 1. INITIAL DATA ---
        const CATEGORIES = ['Hammasi', 'Dasturlash', 'Futbol', 'Musiqa', 'O‘yinlar', 'Texnologiya', 'Sayohat'];

        const INITIAL_VIDEOS = [
            {
                id: 'v1',
                title: 'HTML, CSS va JavaScript asoslari — Noldan professional veb-sayt yaratish!',
                channel: 'Uzbek Code Academy',
                channelColor: '#2563eb',
                subsCount: '148 ming obunachi',
                views: '84 ming marta ko‘rildi',
                uploadedAt: '3 kun oldin',
                duration: '24:15',
                category: 'Dasturlash',
                youtubeId: 'W6NZfCO5SIk',
                thumbnail: 'https://i.ytimg.com/vi/W6NZfCO5SIk/hqdefault.jpg',
                likes: 4200,
                isShort: false,
                description: 'Ushbu darsda zamonaviy veb dasturlash texnologiyalari: HTML5, Tailwind CSS va JavaScript tilini amaliy loyiha misolida o‘rganamiz.\n\nKanalimizga obuna bo‘ling va izohlarda savollaringizni qoldiring!',
                comments: [
                    { author: 'Sardorbek', text: 'Juda tushunarli dars bo‘libdi, rahmat ustoz!', time: '1 kun oldin' },
                    { author: 'Madina_dev', text: 'Keyingi darsda React haqida ham video chiqaring iltimos.', time: '5 soat oldin' }
                ]
            },
            {
                id: 'v2',
                title: 'O‘zbekiston Terma Jamoasi — Eng chiroyli gollar va unutilmas g‘alabalar sharhi!',
                channel: 'Sport Futbol UZ',
                channelColor: '#059669',
                subsCount: '520 ming obunachi',
                views: '312 ming marta ko‘rildi',
                uploadedAt: '1 hafta oldin',
                duration: '12:48',
                category: 'Futbol',
                youtubeId: 'aqz-KE-bpKQ',
                thumbnail: 'https://images.unsplash.com/photo-1574629810360-7efbbe195018?auto=format&fit=crop&w=800&q=80',
                likes: 18500,
                isShort: false,
                description: 'O‘zbekiston milliy terma jamoasining saralash bahslaridagi eng yorqin lahzalari, tezkor hujumlar va super gollar jamlanmasi.',
                comments: [
                    { author: 'Jahongir77', text: 'Olg‘a O‘zbekiston! Jahon chempionatida omad!', time: '2 kun oldin' }
                ]
            },
            {
                id: 'v3',
                title: 'Samarqand va Buxoro bo‘ylab 4K sayohat — Qadimiy obidalar siri',
                channel: 'Sayohat Kundaligi',
                channelColor: '#d97706',
                subsCount: '95 ming obunachi',
                views: '67 ming marta ko‘rildi',
                uploadedAt: '2 hafta oldin',
                duration: '18:30',
                category: 'Sayohat',
                youtubeId: 'LXb3EKWsInQ',
                thumbnail: 'https://images.unsplash.com/photo-1596484552834-6a58f850e0a1?auto=format&fit=crop&w=800&q=80',
                likes: 5100,
                isShort: false,
                description: 'Registon maydoni, Shohi Zinda majmuasi va qadimiy Buxoro ko‘chalariga 4K sifatdagi unutilmas virtual sayohat.',
                comments: [
                    { author: 'Aziza Travel', text: 'Samarqandning kechki manzarasi juda go‘zal ekan!', time: '4 kun oldin' }
                ]
            },
            {
                id: 'v4',
                title: '2026-yilning eng kuchli flagman smartfonlari taqqoslandi — Qaysi biri yaxshi?',
                channel: 'Texno Obzor UZ',
                channelColor: '#7c3aed',
                subsCount: '210 ming obunachi',
                views: '129 ming marta ko‘rildi',
                uploadedAt: '4 kun oldin',
                duration: '15:10',
                category: 'Texnologiya',
                youtubeId: 'M7lc1UVf-VE',
                thumbnail: 'https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=80',
                likes: 7300,
                isShort: false,
                description: 'Kamera, batareya quvvati, protsessor tezligi va sun’iy intellekt imkoniyatlari bo‘yicha to‘liq texnik tahlil.',
                comments: []
            },
            {
                id: 'v5',
                title: 'Kiber Sport: CS2 va Valorant bo‘yicha Toshkent turniri final uchrashuvi!',
                channel: 'UzGamer Pro',
                channelColor: '#dc2626',
                subsCount: '340 ming obunachi',
                views: '195 ming marta ko‘rildi',
                uploadedAt: '5 kun oldin',
                duration: '42:05',
                category: 'O‘yinlar',
                youtubeId: 'jNQXAC9IVRw',
                thumbnail: 'https://images.unsplash.com/photo-1542751371-adc38448a05e?auto=format&fit=crop&w=800&q=80',
                likes: 11200,
                isShort: true,
                description: 'O‘zbekistonning eng kuchli kiber sport jamoalari o‘rtasidagi shiddatli final bahsi va eng yaxshi fraglar.',
                comments: [
                    { author: 'ProPlayer_UZ', text: 'Oxirgi raunddagi klatch shunchaki dahshat!', time: '3 kun oldin' }
                ]
            },
            {
                id: 'v6',
                title: 'Dasturlash va ish uchun eng yaxshi Lo-Fi Chill musiqa to‘plami (24/7)',
                channel: 'Milliy Lo-Fi',
                channelColor: '#0891b2',
                subsCount: '88 ming obunachi',
                views: '410 ming marta ko‘rildi',
                uploadedAt: '1 oy oldin',
                duration: '1:05:20',
                category: 'Musiqa',
                youtubeId: 'jfKfPfyJRdk',
                thumbnail: 'https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4?auto=format&fit=crop&w=800&q=80',
                likes: 24900,
                isShort: false,
                description: 'Kod yozish, kitob o‘qish va dam olish uchun sokin hamda yoqimli instrumental ohanglar.',
                comments: [
                    { author: 'Behruz', text: 'Har kuni loyiha qilayotganda shuni eshitaman.', time: '1 hafta oldin' }
                ]
            },
            {
                id: 'v7',
                title: 'Python va Sun’iy Intellekt: O‘z Telegram botingizni 20 daqiqada yarating',
                channel: 'Uzbek Code Academy',
                channelColor: '#2563eb',
                subsCount: '148 ming obunachi',
                views: '53 ming marta ko‘rildi',
                uploadedAt: '6 kun oldin',
                duration: '20:44',
                category: 'Dasturlash',
                youtubeId: 'rfscVS0vtbw',
                thumbnail: 'https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?auto=format&fit=crop&w=800&q=80',
                likes: 3890,
                isShort: true,
                description: 'Aiogram kutubxonasi yordamida tezkor va aqlli Telegram bot yaratish bo‘yicha amaliy qo‘llanma.',
                comments: []
            },
            {
                id: 'v8',
                title: 'Chempionlar Ligasi: Eng dramatika va sensatsiyaga boy o‘yinlar tahlili',
                channel: 'Sport Futbol UZ',
                channelColor: '#059669',
                subsCount: '520 ming obunachi',
                views: '275 ming marta ko‘rildi',
                uploadedAt: '3 kun oldin',
                duration: '16:12',
                category: 'Futbol',
                youtubeId: 'ysz5S6PUM-U',
                thumbnail: 'https://images.unsplash.com/photo-1508098682722-e99c43a406b2?auto=format&fit=crop&w=800&q=80',
                likes: 14600,
                isShort: false,
                description: 'Yevropa futbol kechasidagi kutilmagan natijalar va murabbiylar taktikasi haqida batafsil sharh.',
                comments: []
            }
        ];

        // --- 2. APPLICATION STATE ---
        let state = {
            videos: [...INITIAL_VIDEOS],
            selectedCategory: 'Hammasi',
            searchQuery: '',
            currentNav: 'home', // 'home', 'shorts', 'subscriptions', 'history', 'liked'
            activeVideoId: null,
            subscribedChannels: ['Uzbek Code Academy', 'Sport Futbol UZ'],
            likedVideoIds: ['v1'],
            dislikedVideoIds: [],
            historyVideoIds: ['v1', 'v3'],
            sidebarOpen: window.innerWidth >= 1024
        };

        // --- 3. DOM ELEMENTS ---
        const videoGrid = document.getElementById('videoGrid');
        const categoryPills = document.getElementById('categoryPills');
        const feedView = document.getElementById('feedView');
        const watchView = document.getElementById('watchView');
        const emptyState = document.getElementById('emptyState');
        const feedHeaderBanner = document.getElementById('feedHeaderBanner');
        const feedHeaderTitle = document.getElementById('feedHeaderTitle');
        const feedHeaderSubtitle = document.getElementById('feedHeaderSubtitle');
        const searchInput = document.getElementById('searchInput');
        const clearSearchBtn = document.getElementById('clearSearchBtn');
        const sidebar = document.getElementById('sidebar');
        const sidebarBackdrop = document.getElementById('sidebarBackdrop');
        const mainContent = document.getElementById('mainContent');

        // --- 4. HELPER FUNCTIONS ---
        function showToast(msg) {
            const toast = document.getElementById('toast');
            const toastMsg = document.getElementById('toastMessage');
            toastMsg.textContent = msg;
            toast.classList.remove('hidden');
            toast.classList.add('flex');
            lucide.createIcons();
            clearTimeout(window.toastTimeout);
            window.toastTimeout = setTimeout(() => {
                toast.classList.add('hidden');
                toast.classList.remove('flex');
            }, 3000);
        }

        function formatNumber(num) {
            if (num >= 1000000) return (num / 1000000).toFixed(1) + ' mln';
            if (num >= 1000) return (num / 1000).toFixed(1).replace('.0', '') + ' ming';
            return num.toString();
        }

        function extractYouTubeId(url) {
            const regExp = /^.*(youtu.be\/|v\/|u\/\w\/|embed\/|watch\?v=|\&v=)([^#\&\?]*).*/;
            const match = url.match(regExp);
            return (match && match[2].length === 11) ? match[2] : null;
        }

        function getInitials(name) {
            return name.split(' ').map(n => n[0]).join('').substring(0, 2).toUpperCase();
        }

        // --- 5. RENDER FUNCTIONS ---
        function renderCategories() {
            categoryPills.innerHTML = CATEGORIES.map(cat => {
                const isActive = state.selectedCategory === cat;
                return `
                    <button 
                        onclick="selectCategory('${cat}')"
                        class="px-3.5 py-1.5 rounded-lg text-sm font-medium whitespace-nowrap transition active:scale-95 ${
                            isActive 
                            ? 'bg-zinc-900 text-white dark:bg-white dark:text-zinc-900 shadow-sm' 
                            : 'bg-zinc-100 text-zinc-800 hover:bg-zinc-200 dark:bg-[#272727] dark:text-zinc-200 dark:hover:bg-[#3f3f3f]'
                        }"
                    >
                        ${cat}
                    </button>
                `;
            }).join('');
        }

        function renderSidebarSubscriptions() {
            const container = document.getElementById('sidebarSubscriptionsList');
            if (state.subscribedChannels.length === 0) {
                container.innerHTML = `<p class="px-3 py-2 text-xs text-zinc-500">Hozircha obunalar yo‘q</p>`;
                return;
            }
            container.innerHTML = state.subscribedChannels.map(channelName => {
                const videoMatch = state.videos.find(v => v.channel === channelName);
                const color = videoMatch ? videoMatch.channelColor : '#e11d48';
                return `
                    <button onclick="filterByChannel('${channelName.replace(/'/g, "\\'")}')" class="w-full flex items-center gap-3 px-3 py-2 rounded-xl text-sm hover:bg-zinc-100 dark:hover:bg-[#272727] transition text-left">
                        <div class="w-6 h-6 rounded-full text-white text-[10px] font-bold flex items-center justify-center shrink-0" style="background-color: ${color}">
                            ${getInitials(channelName)}
                        </div>
                        <span class="truncate flex-1">${channelName}</span>
                        <span class="w-1.5 h-1.5 rounded-full bg-blue-500"></span>
                    </button>
                `;
            }).join('');
        }

        function getFilteredVideos() {
            return state.videos.filter(video => {
                // Navigation tab filters
                if (state.currentNav === 'shorts' && !video.isShort) return false;
                if (state.currentNav === 'subscriptions' && !state.subscribedChannels.includes(video.channel)) return false;
                if (state.currentNav === 'history' && !state.historyVideoIds.includes(video.id)) return false;
                if (state.currentNav === 'liked' && !state.likedVideoIds.includes(video.id)) return false;

                // Category pill filter
                if (state.selectedCategory !== 'Hammasi' && video.category !== state.selectedCategory) {
                    return false;
                }

                // Search query filter
                if (state.searchQuery.trim() !== '') {
                    const q = state.searchQuery.toLowerCase();
                    const matchTitle = video.title.toLowerCase().includes(q);
                    const matchChannel = video.channel.toLowerCase().includes(q);
                    const matchCat = video.category.toLowerCase().includes(q);
                    return matchTitle || matchChannel || matchCat;
                }

                return true;
            });
        }

        function renderFeed() {
            const filtered = getFilteredVideos();

            // Update Banner for special sections or search
            if (state.currentNav !== 'home' || state.searchQuery.trim() !== '') {
                feedHeaderBanner.classList.remove('hidden');
                const navTitles = {
                    shorts: ['Shorts videolar', 'Qisqa va qiziqarli videolar to‘plami'],
                    subscriptions: ['Obunalar', 'Siz obuna bo‘lgan kanallarning so‘nggi videolari'],
                    history: ['Tomosha tarixi', 'Siz yaqinda ko‘rgan videolar'],
                    liked: ['Yoqqan videolar', 'Siz layk bosgan barcha videolar']
                };
                if (state.searchQuery.trim() !== '') {
                    feedHeaderTitle.textContent = `"${state.searchQuery}" bo‘yicha qidiruv natijalari`;
                    feedHeaderSubtitle.textContent = `${filtered.length} ta video topildi`;
                } else {
                    feedHeaderTitle.textContent = navTitles[state.currentNav][0];
                    feedHeaderSubtitle.textContent = navTitles[state.currentNav][1];
                }
            } else {
                feedHeaderBanner.classList.add('hidden');
            }

            if (filtered.length === 0) {
                videoGrid.innerHTML = '';
                emptyState.classList.remove('hidden');
                emptyState.classList.add('flex');
                lucide.createIcons();
                return;
            }

            emptyState.classList.add('hidden');
            emptyState.classList.remove('flex');

            videoGrid.innerHTML = filtered.map(video => `
                <article onclick="openWatchView('${video.id}')" class="group cursor-pointer flex flex-col">
                    <!-- Thumbnail Wrapper -->
                    <div class="relative w-full aspect-video rounded-xl overflow-hidden bg-zinc-200 dark:bg-[#272727]">
                        <img 
                            src="${video.thumbnail}" 
                            alt="${video.title}" 
                            onerror="this.src='https://placehold.co/640x360/1f2937/ffffff?text=YouTube+UZ'"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        >
                        ${video.isShort ? `
                            <span class="absolute top-2 left-2 px-2 py-0.5 rounded bg-red-600 text-white text-[11px] font-bold flex items-center gap-1 shadow">
                                <i data-lucide="zap" class="w-3 h-3"></i> Shorts
                            </span>
                        ` : ''}
                        <span class="absolute bottom-2 right-2 px-1.5 py-0.5 rounded bg-black/85 text-white text-xs font-medium">
                            ${video.duration}
                        </span>
                    </div>

                    <!-- Card Info -->
                    <div class="flex gap-3 mt-3">
                        <div class="w-9 h-9 rounded-full text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5 shadow-sm" style="background-color: ${video.channelColor}">
                            ${getInitials(video.channel)}
                        </div>
                        <div class="flex-1 min-w-0">
                            <h3 class="font-semibold text-[15px] leading-snug line-clamp-2 group-hover:text-blue-600 dark:group-hover:text-blue-400 transition-colors">
                                ${video.title}
                            </h3>
                            <div class="mt-1 text-xs text-zinc-600 dark:text-zinc-400 flex items-center gap-1">
                                <span class="hover:text-zinc-900 dark:hover:text-white truncate">${video.channel}</span>
                                <i data-lucide="check-circle-2" class="w-3.5 h-3.5 text-zinc-400 shrink-0"></i>
                            </div>
                            <div class="text-xs text-zinc-500 dark:text-zinc-400 mt-0.5">
                                ${video.views} • ${video.uploadedAt}
                            </div>
                        </div>
                    </div>
                </article>
            `).join('');

            lucide.createIcons();
        }

        // --- 6. WATCH VIEW LOGIC ---
        function openWatchView(videoId) {
            const video = state.videos.find(v => v.id === videoId);
            if (!video) return;

            state.activeVideoId = videoId;

            // Add to watch history
            state.historyVideoIds = [videoId, ...state.historyVideoIds.filter(id => id !== videoId)];

            // Switch Views
            feedView.classList.add('hidden');
            watchView.classList.remove('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });

            // Render Player (YouTube Embed or HTML5 Video)
            const playerContainer = document.getElementById('playerContainer');
            if (video.youtubeId) {
                playerContainer.innerHTML = `
                    <iframe 
                        class="w-full h-full"
                        src="https://www.youtube.com/embed/${video.youtubeId}?autoplay=1&rel=0" 
                        title="${video.title}"
                        frameborder="0" 
                        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                        allowfullscreen
                    ></iframe>
                `;
            } else if (video.videoUrl) {
                playerContainer.innerHTML = `
                    <video class="w-full h-full bg-black" controls autoplay src="${video.videoUrl}">
                        Brauzeringiz video tegini qo‘llab-quvvatlamaydi.
                    </video>
                `;
            }

            // Populate Metadata
            document.getElementById('watchTitle').textContent = video.title;
            const avatarEl = document.getElementById('watchChannelAvatar');
            avatarEl.textContent = getInitials(video.channel);
            avatarEl.style.backgroundColor = video.channelColor;

            document.getElementById('watchChannelName').textContent = video.channel;
            document.getElementById('watchChannelSubs').textContent = video.subsCount;
            document.getElementById('watchViews').textContent = video.views;
            document.getElementById('watchDate').textContent = video.uploadedAt;
            document.getElementById('watchCategoryBadge').textContent = '#' + video.category;
            document.getElementById('watchDescription').textContent = video.description;

            updateSubscribeButtonUI(video.channel);
            updateLikeButtonsUI(video);
            renderComments(video);
            renderUpNext(video.id);
            lucide.createIcons();
        }

        function updateSubscribeButtonUI(channelName) {
            const btn = document.getElementById('watchSubscribeBtn');
            const isSub = state.subscribedChannels.includes(channelName);
            if (isSub) {
                btn.textContent = 'Obuna bo‘lingan ✓';
                btn.className = 'px-4 py-2 rounded-full text-sm font-semibold bg-zinc-200 dark:bg-[#272727] text-zinc-800 dark:text-zinc-200 hover:bg-zinc-300 dark:hover:bg-[#3f3f3f] transition active:scale-95';
            } else {
                btn.textContent = 'Obuna bo‘lish';
                btn.className = 'px-4 py-2 rounded-full text-sm font-semibold bg-zinc-900 dark:bg-white text-white dark:text-zinc-900 hover:opacity-90 transition active:scale-95';
            }
        }

        function updateLikeButtonsUI(video) {
            const likeBtn = document.getElementById('watchLikeBtn');
            const dislikeBtn = document.getElementById('watchDislikeBtn');
            const likeCountEl = document.getElementById('watchLikeCount');

            const isLiked = state.likedVideoIds.includes(video.id);
            const isDisliked = state.dislikedVideoIds.includes(video.id);

            likeCountEl.textContent = formatNumber(video.likes + (isLiked ? 1 : 0));

            if (isLiked) {
                likeBtn.classList.add('text-blue-600', 'dark:text-blue-400', 'font-bold');
            } else {
                likeBtn.classList.remove('text-blue-600', 'dark:text-blue-400', 'font-bold');
            }

            if (isDisliked) {
                dislikeBtn.classList.add('text-red-500');
            } else {
                dislikeBtn.classList.remove('text-red-500');
            }
        }

        function renderComments(video) {
            const list = document.getElementById('commentsList');
            document.getElementById('commentsCount').textContent = video.comments.length;

            if (video.comments.length === 0) {
                list.innerHTML = `<p class="text-sm text-zinc-500 py-4">Hozircha izohlar yo‘q. Birinchi bo‘lib fikr bildiring!</p>`;
                return;
            }

            list.innerHTML = video.comments.map(c => `
                <div class="flex gap-3">
                    <div class="w-9 h-9 rounded-full bg-zinc-700 text-white font-semibold text-xs flex items-center justify-center shrink-0">
                        ${getInitials(c.author)}
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="text-xs font-semibold">@${c.author}</span>
                            <span class="text-[11px] text-zinc-500">${c.time}</span>
                        </div>
                        <p class="text-sm mt-1 text-zinc-800 dark:text-zinc-200">${c.text}</p>
                    </div>
                </div>
            `).join('');
        }

        function renderUpNext(currentId) {
            const upNextList = document.getElementById('upNextList');
            const others = state.videos.filter(v => v.id !== currentId);

            upNextList.innerHTML = others.map(v => `
                <div onclick="openWatchView('${v.id}')" class="flex gap-2.5 cursor-pointer group">
                    <div class="relative w-40 aspect-video rounded-lg overflow-hidden bg-zinc-800 shrink-0">
                        <img src="${v.thumbnail}" onerror="this.src='https://placehold.co/320x180/1f2937/ffffff?text=Video'" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-200">
                        <span class="absolute bottom-1 right-1 px-1 py-0.5 rounded bg-black/85 text-white text-[10px] font-medium">
                            ${v.duration}
                        </span>
                    </div>
                    <div class="flex-1 min-w-0">
                        <h4 class="text-sm font-semibold leading-snug line-clamp-2 group-hover:text-blue-500 transition-colors">
                            ${v.title}
                        </h4>
                        <p class="text-xs text-zinc-500 dark:text-zinc-400 mt-1 truncate">${v.channel}</p>
                        <p class="text-[11px] text-zinc-500 dark:text-zinc-400">${v.views} • ${v.uploadedAt}</p>
                    </div>
                </div>
            `).join('');
        }

        function closeWatchView() {
            document.getElementById('playerContainer').innerHTML = ''; // Stop video playback
            watchView.classList.add('hidden');
            feedView.classList.remove('hidden');
            state.activeVideoId = null;
            renderFeed();
        }

        // --- 7. INTERACTIVE ACTIONS ---
        window.selectCategory = function(cat) {
            state.selectedCategory = cat;
            renderCategories();
            renderFeed();
        };

        window.filterByChannel = function(channelName) {
            closeWatchView();
            state.currentNav = 'home';
            state.selectedCategory = 'Hammasi';
            state.searchQuery = channelName;
            searchInput.value = channelName;
            clearSearchBtn.classList.remove('hidden');
            updateNavUI('home');
            renderCategories();
            renderFeed();
        };

        function updateNavUI(activeNav) {
            document.querySelectorAll('.nav-item').forEach(btn => {
                if (btn.dataset.nav === activeNav) {
                    btn.classList.add('bg-zinc-200/80', 'dark:bg-[#272727]');
                } else {
                    btn.classList.remove('bg-zinc-200/80', 'dark:bg-[#272727]');
                }
            });
        }

        // Sidebar Navigation Clicks
        document.querySelectorAll('.nav-item').forEach(btn => {
            btn.addEventListener('click', () => {
                const nav = btn.dataset.nav;
                state.currentNav = nav;
                state.searchQuery = '';
                searchInput.value = '';
                clearSearchBtn.classList.add('hidden');
                updateNavUI(nav);
                closeWatchView();

                // Close sidebar on mobile after click
                if (window.innerWidth < 1024) {
                    toggleSidebar(false);
                }
            });
        });

        // Reset Filter Button
        document.getElementById('resetFilterBtn').addEventListener('click', () => {
            state.currentNav = 'home';
            state.selectedCategory = 'Hammasi';
            state.searchQuery = '';
            searchInput.value = '';
            clearSearchBtn.classList.add('hidden');
            updateNavUI('home');
            renderCategories();
            renderFeed();
        });

        // Logo Home Click
        document.getElementById('logoHomeBtn').addEventListener('click', (e) => {
            e.preventDefault();
            state.currentNav = 'home';
            state.selectedCategory = 'Hammasi';
            state.searchQuery = '';
            searchInput.value = '';
            clearSearchBtn.classList.add('hidden');
            updateNavUI('home');
            renderCategories();
            closeWatchView();
        });

        // Search Functionality
        document.getElementById('searchForm').addEventListener('submit', (e) => {
            e.preventDefault();
            state.searchQuery = searchInput.value;
            closeWatchView();
        });

        searchInput.addEventListener('input', (e) => {
            state.searchQuery = e.target.value;
            if (state.searchQuery.length > 0) {
                clearSearchBtn.classList.remove('hidden');
            } else {
                clearSearchBtn.classList.add('hidden');
            }
            if (!watchView.classList.contains('hidden')) return;
            renderFeed();
        });

        clearSearchBtn.addEventListener('click', () => {
            searchInput.value = '';
            state.searchQuery = '';
            clearSearchBtn.classList.add('hidden');
            renderFeed();
        });

        // Voice Search Simulation
        document.getElementById('voiceSearchBtn').addEventListener('click', () => {
            showToast('Ovozli qidiruv tinglanmoqda... (Namuna: "Dasturlash")');
            setTimeout(() => {
                searchInput.value = 'Dasturlash';
                state.searchQuery = 'Dasturlash';
                clearSearchBtn.classList.remove('hidden');
                closeWatchView();
            }, 1200);
        });

        // Sidebar Toggle
        function toggleSidebar(forceState) {
            state.sidebarOpen = typeof forceState === 'boolean' ? forceState : !state.sidebarOpen;
            if (window.innerWidth < 1024) {
                if (state.sidebarOpen) {
                    sidebar.classList.remove('-translate-x-full');
                    sidebarBackdrop.classList.remove('hidden');
                } else {
                    sidebar.classList.add('-translate-x-full');
                    sidebarBackdrop.classList.add('hidden');
                }
            } else {
                if (state.sidebarOpen) {
                    sidebar.classList.remove('lg:-translate-x-full');
                    mainContent.classList.add('lg:ml-60');
                } else {
                    sidebar.classList.add('lg:-translate-x-full');
                    mainContent.classList.remove('lg:ml-60');
                }
            }
        }

        document.getElementById('menuToggleBtn').addEventListener('click', () => toggleSidebar());
        sidebarBackdrop.addEventListener('click', () => toggleSidebar(false));

        // Theme Toggle (Dark/Light)
        document.getElementById('themeToggleBtn').addEventListener('click', () => {
            const html = document.documentElement;
            html.classList.toggle('dark');
            const isDark = html.classList.contains('dark');
            showToast(isDark ? 'Qorong‘i rejim yoqildi' : 'Yorug‘ rejim yoqildi');
        });

        // Notifications Dropdown
        const notifBtn = document.getElementById('notifBtn');
        const notifDropdown = document.getElementById('notifDropdown');
        notifBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            notifDropdown.classList.toggle('hidden');
        });
        document.addEventListener('click', () => notifDropdown.classList.add('hidden'));
        document.getElementById('markReadBtn').addEventListener('click', () => {
            showToast('Barcha bildirishnomalar o‘qildi');
            notifDropdown.classList.add('hidden');
        });

        // Watch Page Actions: Subscribe, Like, Dislike, Share, Comment
        document.getElementById('watchSubscribeBtn').addEventListener('click', () => {
            const video = state.videos.find(v => v.id === state.activeVideoId);
            if (!video) return;
            const idx = state.subscribedChannels.indexOf(video.channel);
            if (idx > -1) {
                state.subscribedChannels.splice(idx, 1);
                showToast(`${video.channel} kanalidan obuna bekor qilindi`);
            } else {
                state.subscribedChannels.push(video.channel);
                showToast(`${video.channel} kanaliga obuna bo‘ldingiz!`);
            }
            updateSubscribeButtonUI(video.channel);
            renderSidebarSubscriptions();
        });

        document.getElementById('watchLikeBtn').addEventListener('click', () => {
            const video = state.videos.find(v => v.id === state.activeVideoId);
            if (!video) return;
            const idx = state.likedVideoIds.indexOf(video.id);
            if (idx > -1) {
                state.likedVideoIds.splice(idx, 1);
            } else {
                state.likedVideoIds.push(video.id);
                state.dislikedVideoIds = state.dislikedVideoIds.filter(id => id !== video.id);
                showToast('Yoqqan videolarga qo‘shildi');
            }
            updateLikeButtonsUI(video);
        });

        document.getElementById('watchDislikeBtn').addEventListener('click', () => {
            const video = state.videos.find(v => v.id === state.activeVideoId);
            if (!video) return;
            const idx = state.dislikedVideoIds.indexOf(video.id);
            if (idx > -1) {
                state.dislikedVideoIds.splice(idx, 1);
            } else {
                state.dislikedVideoIds.push(video.id);
                state.likedVideoIds = state.likedVideoIds.filter(id => id !== video.id);
                showToast('Fikringiz inobatga olindi');
            }
            updateLikeButtonsUI(video);
        });

        document.getElementById('watchShareBtn').addEventListener('click', () => {
            const dummyInput = document.createElement('input');
            dummyInput.value = window.location.href + '?v=' + state.activeVideoId;
            document.body.appendChild(dummyInput);
            dummyInput.select();
            document.execCommand('copy');
            document.body.removeChild(dummyInput);
            showToast('Video havolasi buferga nusxalandi!');
        });

        document.getElementById('backToFeedBtn').addEventListener('click', closeWatchView);

        // Add Comment
        document.getElementById('commentForm').addEventListener('submit', (e) => {
            e.preventDefault();
            const input = document.getElementById('commentInput');
            const text = input.value.trim();
            if (!text) return;

            const video = state.videos.find(v => v.id === state.activeVideoId);
            if (!video) return;

            video.comments.unshift({
                author: 'Siz (Foydalanuvchi)',
                text: text,
                time: 'Hozirgina'
            });

            input.value = '';
            renderComments(video);
            showToast('Izohingiz qo‘shildi!');
        });

        document.getElementById('cancelCommentBtn').addEventListener('click', () => {
            document.getElementById('commentInput').value = '';
        });

        // --- 8. UPLOAD / ADD VIDEO MODAL LOGIC ---
        const uploadModal = document.getElementById('uploadModal');
        const openUploadModalBtn = document.getElementById('openUploadModalBtn');
        const closeUploadModalBtn = document.getElementById('closeUploadModalBtn');
        const cancelUploadBtn = document.getElementById('cancelUploadBtn');

        function toggleUploadModal(show) {
            if (show) {
                uploadModal.classList.remove('hidden');
                uploadModal.classList.add('flex');
            } else {
                uploadModal.classList.add('hidden');
                uploadModal.classList.remove('flex');
            }
        }

        openUploadModalBtn.addEventListener('click', () => toggleUploadModal(true));
        closeUploadModalBtn.addEventListener('click', () => toggleUploadModal(false));
        cancelUploadBtn.addEventListener('click', () => toggleUploadModal(false));

        document.getElementById('uploadVideoForm').addEventListener('submit', (e) => {
            e.preventDefault();

            const title = document.getElementById('newVideoTitle').value.trim();
            const channel = document.getElementById('newVideoChannel').value.trim();
            const category = document.getElementById('newVideoCategory').value;
            const rawUrl = document.getElementById('newVideoUrl').value.trim();
            const customThumb = document.getElementById('newVideoThumb').value.trim();
            const desc = document.getElementById('newVideoDesc').value.trim();

            const ytId = extractYouTubeId(rawUrl);
            const colors = ['#e11d48', '#2563eb', '#059669', '#7c3aed', '#d97706'];
            const randomColor = colors[Math.floor(Math.random() * colors.length)];

            const fallbackThumb = ytId 
                ? `https://i.ytimg.com/vi/${ytId}/hqdefault.jpg`
                : 'https://images.unsplash.com/photo-1611162617474-5b21e879e113?auto=format&fit=crop&w=800&q=80';

            const newVideo = {
                id: 'v_' + Date.now(),
                title: title,
                channel: channel,
                channelColor: randomColor,
                subsCount: '1.2 ming obunachi',
                views: '1 marta ko‘rildi',
                uploadedAt: 'Hozirgina',
                duration: '10:00',
                category: category,
                youtubeId: ytId || null,
                videoUrl: ytId ? null : rawUrl,
                thumbnail: customThumb || fallbackThumb,
                likes: 1,
                isShort: false,
                description: desc || `${channel} kanali tomonidan yuklangan yangi video.`,
                comments: []
            };

            state.videos.unshift(newVideo);
            e.target.reset();
            toggleUploadModal(false);
            closeWatchView();
            showToast('Yangi video muvaffaqiyatli yuklandi!');
        });

        // --- 9. INITIALIZE APP ---
        window.addEventListener('DOMContentLoaded', () => {
            renderCategories();
            renderSidebarSubscriptions();
            renderFeed();
            lucide.createIcons();
        });
    </script>
</body>
</html>
