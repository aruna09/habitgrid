<!DOCTYPE html>
<html lang="fa" dir="rtl" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>فلو پلنر | سیستم جامع برنامه‌ریزی شخصی و تحلیل بهره‌وری</title>
    
    <!-- فونت وزیرمتن از گوگل فونت -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@100..900&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Vazirmatn', 'sans-serif'],
                    },
                    colors: {
                        slate: {
                            850: '#172033',
                            950: '#090d16',
                        }
                    }
                }
            }
        }
    </script>

    <!-- Chart.js CDN -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    
    <!-- Lucide Icons CDN -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <style>
        /* تنظیمات سفارشی برای اسکرول‌بار و انیمیشن‌ها */
        body {
            font-family: 'Vazirmatn', sans-serif;
            overflow-x: hidden;
        }
        
        /* اسکرول‌بار زیبا */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(148, 163, 184, 0.3);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(148, 163, 184, 0.5);
        }

        /* انیمیشن پالس برای تایمر فعال */
        @keyframes pulse-ring {
            0% { transform: scale(0.95); opacity: 0.7; }
            50% { transform: scale(1.05); opacity: 0.3; }
            100% { transform: scale(0.95); opacity: 0.7; }
        }
        .timer-active-glow {
            animation: pulse-ring 2s infinite ease-in-out;
        }

        /* اعداد فارسی و تراز جدول */
        .tabular-nums {
            font-variant-numeric: tabular-nums;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-300 pb-20 md:pb-0">

    <!-- بنر اطلاع‌رسانی داده‌های نمونه (در صورت فعال بودن) -->
    <div id="demoBanner" class="hidden bg-indigo-600 text-white px-4 py-2.5 text-xs sm:text-sm flex flex-wrap items-center justify-between gap-2 shadow-md relative z-50">
        <div class="flex items-center gap-2">
            <i data-lucide="sparkles" class="w-4 h-4 shrink-0"></i>
            <span>شما در حال مشاهده <strong>داده‌های نمونه ۲۱ روزه</strong> هستید تا نمودارها و هیت‌مپ گیت‌هابی را بررسی کنید.</span>
        </div>
        <div class="flex items-center gap-2">
            <button onclick="app.clearDemoData()" class="bg-white text-indigo-700 hover:bg-indigo-50 px-3 py-1 rounded-lg font-bold transition shadow-sm">
                پاک کردن و شروع تمیز
            </button>
            <button onclick="document.getElementById('demoBanner').classList.add('hidden')" class="p-1 hover:bg-indigo-500 rounded-lg" title="بستن اعلان">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>
        </div>
    </div>

    <!-- سیستم اعلان‌های غیرمزاحم (Toast Notification) -->
    <div id="toastContainer" class="fixed top-4 left-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none"></div>

    <!-- ویجت تایمر پومودورو / تمرکز عمیق (شناور / داک شده در بالا) -->
    <div id="pomodoroBar" class="sticky top-0 z-40 bg-white/90 dark:bg-slate-900/90 backdrop-blur-md border-b border-slate-200 dark:border-slate-800 px-4 py-2.5 transition-all">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
            <!-- اطلاعات تسک در حال تمرکز -->
            <div class="flex items-center gap-3 min-w-0">
                <div id="timerStatusIndicator" class="w-3 h-3 rounded-full bg-slate-400 shrink-0"></div>
                <div class="truncate">
                    <span class="text-[11px] text-slate-500 dark:text-slate-400 block">جلسه تمرکز عمیق (Pomodoro)</span>
                    <p id="activeFocusTaskTitle" class="text-sm font-bold truncate text-slate-800 dark:text-slate-100">
                        تمرکز آزاد (بدون تسک انتخابی)
                    </p>
                </div>
            </div>

            <!-- کنترل‌های تایمر -->
            <div class="flex items-center gap-2 sm:gap-4 mr-auto sm:mr-0">
                <!-- انتخاب زمان پیش‌فرض -->
                <div class="hidden sm:flex items-center bg-slate-100 dark:bg-slate-800 p-1 rounded-xl text-xs">
                    <button onclick="app.setTimerDuration(25)" class="timer-preset-btn px-2.5 py-1 rounded-lg font-medium hover:bg-white dark:hover:bg-slate-700 transition" data-mins="25">۲۵ دقیقه</button>
                    <button onclick="app.setTimerDuration(50)" class="timer-preset-btn px-2.5 py-1 rounded-lg font-medium hover:bg-white dark:hover:bg-slate-700 transition" data-mins="50">۵۰ دقیقه</button>
                    <button onclick="app.openCustomTimerModal()" class="px-2.5 py-1 rounded-lg font-medium hover:bg-white dark:hover:bg-slate-700 transition">دلخواه</button>
                </div>

                <!-- نمایشگر زمان -->
                <div class="bg-slate-900 dark:bg-slate-950 text-emerald-400 font-mono text-xl sm:text-2xl font-bold px-3.5 py-1 rounded-xl border border-slate-700 tabular-nums tracking-wider" id="timerDisplay">
                    25:00
                </div>

                <!-- دکمه‌های شروع / توقف / ثبت -->
                <div class="flex items-center gap-1.5">
                    <button id="timerToggleBtn" onclick="app.toggleTimer()" class="bg-indigo-600 hover:bg-indigo-500 text-white p-2 sm:px-3.5 sm:py-2 rounded-xl flex items-center gap-1.5 text-xs sm:text-sm font-bold shadow-lg shadow-indigo-600/20 transition">
                        <i data-lucide="play" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">شروع</span>
                    </button>
                    <button onclick="app.completeTimerSession()" title="ثبت زمان سپری شده و تکمیل جلسه" class="bg-emerald-600 hover:bg-emerald-500 text-white p-2 rounded-xl transition shadow-sm">
                        <i data-lucide="check-circle-2" class="w-4 h-4"></i>
                    </button>
                    <button onclick="app.resetTimer()" title="بازنشانی تایمر" class="bg-slate-200 dark:bg-slate-800 hover:bg-slate-300 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-300 p-2 rounded-xl transition">
                        <i data-lucide="rotate-ccw" class="w-4 h-4"></i>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ساختار اصلی: سایدبار دسکتاپ + محتوای اصلی -->
    <div class="max-w-7xl mx-auto flex min-h-[calc(100vh-64px)]">
        
        <!-- سایدبار ثابت سمت راست برای دسکتاپ -->
        <aside class="hidden md:flex flex-col w-64 shrink-0 border-l border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900/50 p-4 justify-between">
            <div>
                <!-- برند و لوگو -->
                <div class="flex items-center justify-between mb-8 px-2">
                    <div class="flex items-center gap-2.5">
                        <div class="w-9 h-9 rounded-xl bg-gradient-to-tr from-indigo-600 to-emerald-500 flex items-center justify-center text-white shadow-lg shadow-indigo-500/30">
                            <i data-lucide="layers" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <h1 class="font-black text-base tracking-tight">فلو پلنر</h1>
                            <span class="text-[11px] text-slate-500 dark:text-slate-400">نسخه اجرایی شخصی</span>
                        </div>
                    </div>
                    <button onclick="app.toggleTheme()" class="p-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 hover:text-indigo-500 transition" title="تغییر تم روشن/تاریک">
                        <i data-lucide="sun" class="w-4 h-4 hidden dark:block"></i>
                        <i data-lucide="moon" class="w-4 h-4 block dark:hidden"></i>
                    </button>
                </div>

                <!-- منوی ناوبری -->
                <nav class="space-y-1.5" id="desktopNav">
                    <button onclick="app.switchTab('planner')" data-tab="planner" class="nav-btn w-full flex items-center gap-3 px-3.5 py-3 rounded-xl text-sm font-semibold transition">
                        <i data-lucide="calendar-check" class="w-5 h-5"></i>
                        <span>برنامه‌ریز روزانه</span>
                    </button>
                    <button onclick="app.switchTab('habits')" data-tab="habits" class="nav-btn w-full flex items-center gap-3 px-3.5 py-3 rounded-xl text-sm font-semibold transition">
                        <i data-lucide="flame" class="w-5 h-5"></i>
                        <span>ردیاب عادت‌ها</span>
                    </button>
                    <button onclick="app.switchTab('analytics')" data-tab="analytics" class="nav-btn w-full flex items-center gap-3 px-3.5 py-3 rounded-xl text-sm font-semibold transition">
                        <i data-lucide="bar-chart-3" class="w-5 h-5"></i>
                        <span>آمار و تحلیل حرفه‌ای</span>
                    </button>
                    <button onclick="app.switchTab('settings')" data-tab="settings" class="nav-btn w-full flex items-center gap-3 px-3.5 py-3 rounded-xl text-sm font-semibold transition">
                        <i data-lucide="sliders" class="w-5 h-5"></i>
                        <span>شخصی‌سازی و پشتیبان</span>
                    </button>
                </nav>
            </div>

            <!-- کارت وضعیت هدف روزانه در پایین سایدبار -->
            <div class="bg-slate-100 dark:bg-slate-800/80 rounded-2xl p-4 border border-slate-200 dark:border-slate-700/60">
                <div class="flex items-center justify-between text-xs mb-2">
                    <span class="text-slate-500 dark:text-slate-400">هدف تمرکز امروز</span>
                    <span id="sidebarFocusProgressText" class="font-bold text-indigo-600 dark:text-indigo-400">0 / 4 ساعت</span>
                </div>
                <div class="w-full bg-slate-200 dark:bg-slate-700 h-2 rounded-full overflow-hidden">
                    <div id="sidebarFocusProgressBar" class="bg-gradient-to-l from-indigo-500 to-emerald-500 h-full rounded-full transition-all duration-500" style="width: 0%"></div>
                </div>
                <p class="text-[11px] text-slate-500 dark:text-slate-400 mt-2.5 flex items-center gap-1">
                    <i data-lucide="shield-check" class="w-3.5 h-3.5 text-emerald-500"></i>
                    ذخیره خودکار در مرورگر شما
                </p>
            </div>
        </aside>

        <!-- محتوای اصلی صفحات -->
        <main class="flex-1 p-4 sm:p-6 lg:p-8 max-w-full overflow-x-hidden">
            
            <!-- هدر موبایل (فقط در نمایشگرهای کوچک) -->
            <div class="flex md:hidden items-center justify-between mb-5 pb-3 border-b border-slate-200 dark:border-slate-800">
                <div class="flex items-center gap-2">
                    <div class="w-8 h-8 rounded-xl bg-gradient-to-tr from-indigo-600 to-emerald-500 flex items-center justify-center text-white">
                        <i data-lucide="layers" class="w-4 h-4"></i>
                    </div>
                    <span class="font-black text-base">فلو پلنر</span>
                </div>
                <button onclick="app.toggleTheme()" class="p-2 rounded-xl bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300">
                    <i data-lucide="sun" class="w-4 h-4 hidden dark:block"></i>
                    <i data-lucide="moon" class="w-4 h-4 block dark:hidden"></i>
                </button>
            </div>

            <!-- ========================================== -->
            <!-- تب ۱: برنامه‌ریز روزانه (Daily Planner)     -->
            <!-- ========================================== -->
            <section id="tab-planner" class="tab-section space-y-6">
                
                <!-- نوار ناوبری تاریخ و آمار خلاصه روز -->
                <div class="bg-white dark:bg-slate-900 rounded-2xl p-4 sm:p-5 border border-slate-200 dark:border-slate-800 shadow-sm">
                    <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                        <!-- کنترل‌های تاریخ -->
                        <div class="flex items-center justify-between sm:justify-start gap-2">
                            <button onclick="app.changeDate(-1)" class="p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition" title="روز قبل">
                                <i data-lucide="chevron-right" class="w-5 h-5"></i>
                            </button>
                            
                            <div class="text-center sm:text-right px-2">
                                <h2 id="selectedDatePersian" class="text-base sm:text-lg font-extrabold text-slate-900 dark:text-white">
                                    در حال بارگذاری تاریخ...
                                </h2>
                                <div class="flex items-center justify-center sm:justify-start gap-2 mt-0.5">
                                    <span id="dateRelativeBadge" class="text-xs px-2 py-0.5 rounded-md bg-indigo-500/10 text-indigo-600 dark:text-indigo-400 font-semibold">امروز</span>
                                    <input type="date" id="datePickerInput" onchange="app.setDate(this.value)" class="text-xs bg-transparent text-slate-500 dark:text-slate-400 border border-slate-200 dark:border-slate-700 rounded-lg px-2 py-0.5 cursor-pointer">
                                </div>
                            </div>

                            <button onclick="app.changeDate(1)" class="p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 transition" title="روز بعد">
                                <i data-lucide="chevron-left" class="w-5 h-5"></i>
                            </button>

                            <button onclick="app.goToToday()" class="mr-1 px-3 py-2 rounded-xl text-xs font-bold bg-indigo-50 dark:bg-indigo-950/60 text-indigo-600 dark:text-indigo-400 border border-indigo-200 dark:border-indigo-800/60 hover:bg-indigo-100 transition">
                                امروز
                            </button>
                        </div>

                        <!-- نوار پیشرفت روزانه -->
                        <div class="flex items-center gap-4 bg-slate-50 dark:bg-slate-850 p-3 rounded-xl border border-slate-200/70 dark:border-slate-800">
                            <div class="flex-1 min-w-[140px]">
                                <div class="flex justify-between text-xs mb-1.5">
                                    <span class="text-slate-500 dark:text-slate-400">پیشرفت تسک‌های روز</span>
                                    <span id="dailyCompletionPercent" class="font-bold text-emerald-600 dark:text-emerald-400">0%</span>
                                </div>
                                <div class="w-full h-2 bg-slate-200 dark:bg-slate-700 rounded-full overflow-hidden">
                                    <div id="dailyProgressBar" class="bg-emerald-500 h-full rounded-full transition-all duration-500" style="width: 0%"></div>
                                </div>
                            </div>
                            <div class="border-r border-slate-200 dark:border-slate-700 pr-4 text-center">
                                <span class="text-[11px] text-slate-500 dark:text-slate-400 block">تمرکز ثبت‌شده</span>
                                <span id="dailyFocusMinutes" class="text-sm font-black text-indigo-600 dark:text-indigo-400 tabular-nums">۰ دقیقه</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- فرم افزودن سریع تسک (Quick-Add) -->
                <form id="addTaskForm" onsubmit="app.handleAddTask(event)" class="bg-white dark:bg-slate-900 rounded-2xl p-4 sm:p-5 border border-slate-200 dark:border-slate-800 shadow-sm">
                    <div class="grid grid-cols-1 md:grid-cols-12 gap-3">
                        <!-- عنوان تسک -->
                        <div class="md:col-span-5">
                            <label class="block text-xs font-semibold text-slate-500 dark:text-slate-400 mb-1">عنوان برنامه یا تسک</label>
                            <input type="text" id="taskTitleInput" required placeholder="مثلاً: کدنویسی ماژول احراز هویت یا مطالعه کتاب..." 
                                class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                        </div>

                        <!-- دسته‌بندی -->
                        <div class="md:col-span-2">
                            <label class="block text-xs font-semibold text-slate-500 dark:text-slate-400 mb-1">دسته‌بندی</label>
                            <select id="taskCategorySelect" class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-3 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                            </select>
                        </div>

                        <!-- اولویت -->
                        <div class="md:col-span-2">
                            <label class="block text-xs font-semibold text-slate-500 dark:text-slate-400 mb-1">اولویت</label>
                            <select id="taskPrioritySelect" class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-3 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                                <option value="high">🔴 بالا (فوری)</option>
                                <option value="medium" selected>🟡 متوسط</option>
                                <option value="low">🟢 عادی</option>
                            </select>
                        </div>

                        <!-- زمان‌بندی (Time Block) -->
                        <div class="grid grid-cols-2 gap-2 md:col-span-3">
                            <div>
                                <label class="block text-xs font-semibold text-slate-500 dark:text-slate-400 mb-1">ساعت شروع</label>
                                <input type="time" id="taskTimeInput" value="09:00" class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-2.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-500 dark:text-slate-400 mb-1">تخمین (دقیقه)</label>
                                <input type="number" id="taskEstInput" value="45" min="5" max="600" step="5" class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-2.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                            </div>
                        </div>
                    </div>

                    <div class="mt-3 pt-3 border-t border-slate-100 dark:border-slate-800 flex justify-end">
                        <button type="submit" class="w-full sm:w-auto bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-sm px-5 py-2.5 rounded-xl flex items-center justify-center gap-2 shadow-lg shadow-indigo-600/20 transition">
                            <i data-lucide="plus-circle" class="w-4 h-4"></i>
                            <span>افزودن به برنامه روزانه</span>
                        </button>
                    </div>
                </form>

                <!-- نوار فیلتر تسک‌ها -->
                <div class="flex flex-wrap items-center justify-between gap-3">
                    <div class="flex items-center gap-1.5 bg-white dark:bg-slate-900 p-1 rounded-xl border border-slate-200 dark:border-slate-800">
                        <button onclick="app.setTaskFilter('all')" class="task-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold transition" data-filter="all">همه تسک‌ها</button>
                        <button onclick="app.setTaskFilter('pending')" class="task-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold transition" data-filter="pending">در انتظار</button>
                        <button onclick="app.setTaskFilter('completed')" class="task-filter-btn px-3 py-1.5 rounded-lg text-xs font-bold transition" data-filter="completed">تکمیل‌شده</button>
                    </div>

                    <div class="flex items-center gap-2">
                        <span class="text-xs text-slate-500">فیلتر دسته:</span>
                        <select id="filterCategorySelect" onchange="app.setCategoryFilter(this.value)" class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-xl px-3 py-1.5 text-xs font-semibold">
                            <option value="all">همه دسته‌بندی‌ها</option>
                        </select>
                    </div>
                </div>

                <!-- لیست تسک‌های روز -->
                <div id="tasksListContainer" class="space-y-3">
                    <!-- کارت‌های تسک به صورت پویا رندر می‌شوند -->
                </div>
            </section>

            <!-- ========================================== -->
            <!-- تب ۲: ردیاب عادت‌ها (Habit Tracker)         -->
            <!-- ========================================== -->
            <section id="tab-habits" class="tab-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800">
                    <div>
                        <h2 class="text-lg font-extrabold flex items-center gap-2">
                            <i data-lucide="flame" class="w-5 h-5 text-amber-500"></i>
                            ردیاب عادت‌ها و روتین‌های روزانه
                        </h2>
                        <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">الهام‌گرفته از Loop Habit Tracker — تداوم روزانه کلید ساختن سیستم‌های پایدار است.</p>
                    </div>

                    <!-- فرم افزودن عادت جدید -->
                    <form onsubmit="app.handleAddHabit(event)" class="flex gap-2">
                        <input type="text" id="newHabitInput" required placeholder="نام عادت جدید (مثلاً: مطالعه ۳۰ دقیقه)..." 
                            class="bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm w-full sm:w-64 focus:outline-none focus:ring-2 focus:ring-amber-500">
                        <button type="submit" class="bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold text-xs sm:text-sm px-4 py-2 rounded-xl shrink-0 flex items-center gap-1.5 transition">
                            <i data-lucide="plus" class="w-4 h-4"></i>
                            <span>افزودن</span>
                        </button>
                    </form>
                </div>

                <!-- ماتریس ۷ روزه عادت‌ها -->
                <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 overflow-hidden shadow-sm">
                    <div class="overflow-x-auto">
                        <table class="w-full text-right border-collapse">
                            <thead>
                                <tr id="habitsTableHeader" class="border-b border-slate-200 dark:border-slate-800 bg-slate-50/70 dark:bg-slate-850 text-xs text-slate-500 dark:text-slate-400">
                                    <!-- سرستون‌های ۷ روز اخیر توسط JS پر می‌شوند -->
                                </tr>
                            </thead>
                            <tbody id="habitsTableBody" class="divide-y divide-slate-100 dark:divide-slate-800/70 text-sm">
                                <!-- ردیف‌های عادت توسط JS پر می‌شوند -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- ========================================== -->
            <!-- تب ۳: آمار و تحلیل حرفه‌ای (Analytics)      -->
            <!-- ========================================== -->
            <section id="tab-analytics" class="tab-section hidden space-y-6">
                
                <!-- ۴ کارت شاخص کلیدی عملکرد (KPI Cards) -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                    <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
                        <div class="flex items-center justify-between mb-3">
                            <span class="text-xs font-semibold text-slate-500 dark:text-slate-400">نرخ تکمیل تسک‌ها (۳۰ روز)</span>
                            <div class="w-8 h-8 rounded-xl bg-emerald-500/10 text-emerald-500 flex items-center justify-center">
                                <i data-lucide="check-circle" class="w-4 h-4"></i>
                            </div>
                        </div>
                        <div class="text-2xl font-black tabular-nums" id="kpiCompletionRate">0%</div>
                        <p class="text-[11px] text-slate-400 mt-1" id="kpiCompletionSub">0 از 0 تسک انجام شده</p>
                    </div>

                    <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
                        <div class="flex items-center justify-between mb-3">
                            <span class="text-xs font-semibold text-slate-500 dark:text-slate-400">مجموع تمرکز عمیق</span>
                            <div class="w-8 h-8 rounded-xl bg-indigo-500/10 text-indigo-500 flex items-center justify-center">
                                <i data-lucide="clock" class="w-4 h-4"></i>
                            </div>
                        </div>
                        <div class="text-2xl font-black tabular-nums" id="kpiDeepWorkHours">0 ساعت</div>
                        <p class="text-[11px] text-slate-400 mt-1" id="kpiDeepWorkSub">میانگین روزانه: 0 دقیقه</p>
                    </div>

                    <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
                        <div class="flex items-center justify-between mb-3">
                            <span class="text-xs font-semibold text-slate-500 dark:text-slate-400">امتیاز بهره‌وری روزانه</span>
                            <div class="w-8 h-8 rounded-xl bg-amber-500/10 text-amber-500 flex items-center justify-center">
                                <i data-lucide="zap" class="w-4 h-4"></i>
                            </div>
                        </div>
                        <div class="text-2xl font-black tabular-nums" id="kpiProductivityScore">0 / 100</div>
                        <p class="text-[11px] text-slate-400 mt-1">ترکیب تکمیل تسک، عادت و تمرکز</p>
                    </div>

                    <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
                        <div class="flex items-center justify-between mb-3">
                            <span class="text-xs font-semibold text-slate-500 dark:text-slate-400">فعال‌ترین دسته‌بندی</span>
                            <div class="w-8 h-8 rounded-xl bg-purple-500/10 text-purple-500 flex items-center justify-center">
                                <i data-lucide="award" class="w-4 h-4"></i>
                            </div>
                        </div>
                        <div class="text-xl font-black truncate" id="kpiTopCategory">—</div>
                        <p class="text-[11px] text-slate-400 mt-1" id="kpiTopCategorySub">بیشترین زمان اختصاص‌یافته</p>
                    </div>
                </div>

                <!-- هیت‌مپ فعالیت گیت‌هابی (GitHub-Style Activity Heatmap - 16 Weeks) -->
                <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                        <div>
                            <h3 class="text-base font-extrabold flex items-center gap-2">
                                <i data-lucide="git-commit" class="w-5 h-5 text-emerald-500"></i>
                                نقشه حرارتی استمرار فعالیت (۱۶ هفته اخیر)
                            </h3>
                            <p class="text-xs text-slate-500 dark:text-slate-400">نشان‌دهنده شدت انجام تسک‌ها، عادت‌ها و دقایق تمرکز در ۱۱۲ روز گذشته</p>
                        </div>
                        <div class="flex items-center gap-1.5 text-[11px] text-slate-500">
                            <span>کمتر</span>
                            <span class="w-3 h-3 rounded-sm bg-slate-200 dark:bg-slate-800"></span>
                            <span class="w-3 h-3 rounded-sm bg-emerald-900/60 dark:bg-emerald-900"></span>
                            <span class="w-3 h-3 rounded-sm bg-emerald-600"></span>
                            <span class="w-3 h-3 rounded-sm bg-emerald-400"></span>
                            <span>بیشتر</span>
                        </div>
                    </div>

                    <div class="overflow-x-auto pb-2">
                        <div id="githubHeatmapGrid" class="inline-grid grid-flow-col grid-rows-7 gap-1.5 min-w-max">
                            <!-- خانه‌های هیت‌مپ ۱۱۲ روزه توسط JS تولید می‌شوند -->
                        </div>
                    </div>
                    <div id="heatmapTooltip" class="mt-2 text-xs text-slate-500 dark:text-slate-400 h-5">
                        برای مشاهده جزئیات هر روز، نشانگر ماوس را روی خانه‌ها ببرید یا لمس کنید.
                    </div>
                </div>

                <!-- نمودارهای تحلیلی Chart.js -->
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <!-- نمودار ترکیبی ۱۴ روز اخیر -->
                    <div class="lg:col-span-2 bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
                        <h3 class="text-sm font-extrabold mb-4">روند تکمیل تسک‌ها و ساعات تمرکز (۱۴ روز گذشته)</h3>
                        <div class="relative h-64 w-full">
                            <canvas id="trendChart"></canvas>
                        </div>
                    </div>

                    <!-- نمودار دونات دسته‌بندی‌ها -->
                    <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
                        <h3 class="text-sm font-extrabold mb-4">توزیع فعالیت بر اساس دسته‌بندی</h3>
                        <div class="relative h-64 w-full flex items-center justify-center">
                            <canvas id="categoryChart"></canvas>
                        </div>
                    </div>
                </div>

                <!-- نمودار بهره‌وری بر اساس روزهای هفته -->
                <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm">
                    <h3 class="text-sm font-extrabold mb-4">الگوی بهره‌وری بر اساس روزهای هفته (شنبه تا جمعه)</h3>
                    <div class="relative h-56 w-full">
                        <canvas id="weekdayChart"></canvas>
                    </div>
                </div>
            </section>

            <!-- ========================================== -->
            <!-- تب ۴: شخصی‌سازی و مدیریت داده (Settings)    -->
            <!-- ========================================== -->
            <section id="tab-settings" class="tab-section hidden space-y-6">
                
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                    <!-- مدیریت دسته‌بندی‌های شخصی -->
                    <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-4">
                        <h3 class="text-base font-extrabold flex items-center gap-2">
                            <i data-lucide="tags" class="w-5 h-5 text-indigo-500"></i>
                            مدیریت دسته‌بندی‌های شخصی
                        </h3>
                        <p class="text-xs text-slate-500 dark:text-slate-400">دسته‌بندی‌های متناسب با پروژه‌ها، تحصیل یا زندگی شخصی خود را بسازید.</p>

                        <form onsubmit="app.handleAddCategory(event)" class="flex gap-2">
                            <input type="text" id="newCatNameInput" required placeholder="نام دسته‌بندی (مثلاً: فریلنسینگ)" 
                                class="flex-1 bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm">
                            <input type="color" id="newCatColorInput" value="#6366f1" title="انتخاب رنگ" 
                                class="w-11 h-10 rounded-xl border border-slate-200 dark:border-slate-700 bg-transparent cursor-pointer p-1">
                            <button type="submit" class="bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-xs px-4 py-2 rounded-xl transition">
                                افزودن
                            </button>
                        </form>

                        <div id="categoriesListContainer" class="space-y-2 pt-2">
                            <!-- لیست دسته‌بندی‌ها -->
                        </div>
                    </div>

                    <!-- تنظیمات اهداف و پومودورو -->
                    <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-4">
                        <h3 class="text-base font-extrabold flex items-center gap-2">
                            <i data-lucide="target" class="w-5 h-5 text-emerald-500"></i>
                            تنظیمات اهداف و تایمر تمرکز
                        </h3>
                        
                        <div class="space-y-4 pt-2">
                            <div>
                                <label class="block text-xs font-semibold text-slate-500 dark:text-slate-400 mb-1.5">هدف ساعت تمرکز عمیق روزانه (ساعت)</label>
                                <input type="number" id="settingDailyGoal" min="1" max="16" step="0.5" onchange="app.saveSettings()" 
                                    class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm">
                            </div>

                            <div>
                                <label class="block text-xs font-semibold text-slate-500 dark:text-slate-400 mb-1.5">مدت زمان پیش‌فرض تایمر پومودورو (دقیقه)</label>
                                <input type="number" id="settingDefaultPomodoro" min="5" max="120" step="5" onchange="app.saveSettings()" 
                                    class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2 text-sm">
                            </div>
                        </div>
                    </div>
                </div>

                <!-- پشتیبان‌گیری، انتقال بین دستگاه‌ها و خروجی اکسل -->
                <div class="bg-white dark:bg-slate-900 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm space-y-4">
                    <h3 class="text-base font-extrabold flex items-center gap-2">
                        <i data-lucide="database" class="w-5 h-5 text-amber-500"></i>
                        مدیریت داده‌ها و انتقال بین موبایل و لپ‌تاپ (Local-First)
                    </h3>
                    <p class="text-xs text-slate-500 dark:text-slate-400 leading-relaxed">
                        تمام اطلاعات شما با امنیت کامل در حافظه محلی مرورگر (LocalStorage) ذخیره می‌شود و به هیچ سروری ارسال نمی‌گردد. برای همگام‌سازی بین گوشی و لپ‌تاپ یا نگهداری نسخه پشتیبان، از دکمه‌های زیر استفاده کنید:
                    </p>

                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 pt-2">
                        <button onclick="app.exportJSON()" class="flex items-center justify-center gap-2 bg-indigo-600 hover:bg-indigo-500 text-white font-bold text-xs sm:text-sm py-3 px-4 rounded-xl transition shadow-sm">
                            <i data-lucide="download" class="w-4 h-4"></i>
                            <span>خروجی پشتیبان (JSON)</span>
                        </button>

                        <label class="flex items-center justify-center gap-2 bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs sm:text-sm py-3 px-4 rounded-xl transition shadow-sm cursor-pointer">
                            <i data-lucide="upload" class="w-4 h-4"></i>
                            <span>بازیابی از فایل (JSON)</span>
                            <input type="file" accept=".json" onchange="app.importJSON(event)" class="hidden">
                        </label>

                        <button onclick="app.exportCSV()" class="flex items-center justify-center gap-2 bg-slate-800 hover:bg-slate-700 dark:bg-slate-800 dark:hover:bg-slate-700 text-white font-bold text-xs sm:text-sm py-3 px-4 rounded-xl transition border border-slate-700">
                            <i data-lucide="file-spreadsheet" class="w-4 h-4"></i>
                            <span>خروجی اکسل / CSV</span>
                        </button>

                        <button onclick="app.requestCleanReset()" class="flex items-center justify-center gap-2 bg-rose-500/10 hover:bg-rose-500/20 text-rose-600 dark:text-rose-400 border border-rose-500/30 font-bold text-xs sm:text-sm py-3 px-4 rounded-xl transition">
                            <i data-lucide="trash-2" class="w-4 h-4"></i>
                            <span>پاک کردن کل داده‌ها</span>
                        </button>
                    </div>
                </div>

                <!-- راهنمای سریع دیپلوی روی GitHub Pages / Cloudflare Pages -->
                <div class="bg-slate-100 dark:bg-slate-900/60 p-5 rounded-2xl border border-slate-200 dark:border-slate-800 text-xs text-slate-600 dark:text-slate-400 space-y-2">
                    <h4 class="font-bold text-slate-800 dark:text-slate-200 flex items-center gap-1.5">
                        <i data-lucide="globe" class="w-4 h-4 text-indigo-500"></i>
                        راهنمای انتشار رایگان روی GitHub Pages یا Cloudflare Pages:
                    </h4>
                    <p>۱. این فایل را با نام <code class="bg-slate-200 dark:bg-slate-800 px-1.5 py-0.5 rounded font-mono">index.html</code> در یک مخزن (Repository) در گیت‌هاب آپلود کنید.</p>
                    <p>۲. در تنظیمات مخزن گیت‌هاب به بخش <strong>Pages</strong> بروید و شاخه <strong>main</strong> را انتخاب کنید (یا مخزن را به Cloudflare Pages متصل کنید).</p>
                    <p>۳. لینک اختصاصی شما در کمتر از ۱ دقیقه آماده است و می‌توانید آن را به صفحه اصلی گوشی (Add to Home Screen) اضافه کنید تا مانند یک اپلیکیشن نصب‌شده اجرا شود.</p>
                </div>
            </section>

        </main>
    </div>

    <!-- نوار ناوبری پایین برای موبایل (Mobile Bottom Navigation) -->
    <nav class="md:hidden fixed bottom-0 inset-x-0 z-40 bg-white/95 dark:bg-slate-900/95 backdrop-blur-md border-t border-slate-200 dark:border-slate-800 grid grid-cols-4 py-1.5 px-2">
        <button onclick="app.switchTab('planner')" data-tab="planner" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] font-bold transition">
            <i data-lucide="calendar-check" class="w-5 h-5 mb-0.5"></i>
            <span>برنامه‌ریز</span>
        </button>
        <button onclick="app.switchTab('habits')" data-tab="habits" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] font-bold transition">
            <i data-lucide="flame" class="w-5 h-5 mb-0.5"></i>
            <span>عادت‌ها</span>
        </button>
        <button onclick="app.switchTab('analytics')" data-tab="analytics" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] font-bold transition">
            <i data-lucide="bar-chart-3" class="w-5 h-5 mb-0.5"></i>
            <span>آمار و تحلیل</span>
        </button>
        <button onclick="app.switchTab('settings')" data-tab="settings" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-xl text-[11px] font-bold transition">
            <i data-lucide="sliders" class="w-5 h-5 mb-0.5"></i>
            <span>تنظیمات</span>
        </button>
    </nav>

    <!-- مودال سفارشی برای ویرایش تسک / تایید حذف / زمان دلخواه -->
    <div id="customModal" class="hidden fixed inset-0 z-50 bg-slate-950/70 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl max-w-md w-full p-5 shadow-2xl space-y-4">
            <div class="flex items-center justify-between border-b border-slate-100 dark:border-slate-800 pb-3">
                <h3 id="modalTitle" class="font-extrabold text-base">عنوان مودال</h3>
                <button onclick="app.closeModal()" class="p-1 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
            </div>
            <div id="modalBody" class="text-sm"></div>
            <div id="modalFooter" class="flex justify-end gap-2 pt-2"></div>
        </div>
    </div>

    <script>
        /**
         * برنامه جامع برنامه‌ریزی شخصی، ردیاب عادت و داشبورد تحلیلی (فلو پلنر)
         * معماری Local-First بدون وابستگی به سرور با ذخیره‌سازی در LocalStorage
         */
        class FlowPlannerApp {
            constructor() {
                this.STORAGE_KEY = 'flow_planner_fa_v1';
                this.currentTab = 'planner';
                this.selectedDate = this.getTodayISO();
                this.taskFilter = 'all';
                this.categoryFilter = 'all';
                
                // وضعیت تایمر پومودورو
                this.timer = {
                    durationSeconds: 25 * 60,
                    remainingSeconds: 25 * 60,
                    isRunning: false,
                    intervalId: null,
                    activeTaskId: null,
                    elapsedSessionSeconds: 0
                };

                // نمونه‌های نمودار Chart.js
                this.charts = {
                    trend: null,
                    category: null,
                    weekday: null
                };

                // بارگذاری داده‌ها یا تولید داده‌های نمونه اولیه
                this.loadState();
                this.initUI();
            }

            // دریافت تاریخ امروز به فرمت YYYY-MM-DD (محلی)
            getTodayISO(offsetDays = 0) {
                const d = new Date();
                d.setDate(d.getDate() + offsetDays);
                const year = d.getFullYear();
                const month = String(d.getMonth() + 1).padStart(2, '0');
                const day = String(d.getDate()).padStart(2, '0');
                return `${year}-${month}-${day}`;
            }

            // تبدیل تاریخ YYYY-MM-DD به فرمت فارسی خوانا
            formatPersianDate(isoDate, options = { dateStyle: 'full' }) {
                const [y, m, d] = isoDate.split('-').map(Number);
                const dateObj = new Date(y, m - 1, d);
                return new Intl.DateTimeFormat('fa-IR', options).format(dateObj);
            }

            // تبدیل اعداد انگلیسی به فارسی
            toPersianDigits(num) {
                const persianDigits = ['۰', '۱', '۲', '۳', '۴', '۵', '۶', '۷', '۸', '۹'];
                return String(num).replace(/\d/g, d => persianDigits[d]);
            }

            // بارگذاری وضعیت از LocalStorage
            loadState() {
                const saved = localStorage.getItem(this.STORAGE_KEY);
                if (saved) {
                    try {
                        this.state = JSON.parse(saved);
                    } catch (e) {
                        console.error('خطا در خواندن داده‌ها:', e);
                        this.seedDemoData();
                    }
                } else {
                    this.seedDemoData();
                }

                // تنظیم زمان تایمر بر اساس تنظیمات ذخیره شده
                const defaultMins = this.state.settings?.defaultPomodoro || 25;
                this.timer.durationSeconds = defaultMins * 60;
                this.timer.remainingSeconds = defaultMins * 60;
            }

            // ذخیره وضعیت در LocalStorage
            saveState() {
                localStorage.setItem(this.STORAGE_KEY, JSON.stringify(this.state));
                this.updateSidebarProgress();
            }

            // تولید داده‌های نمونه واقعی برای ۲۱ روز گذشته (در اولین اجرا)
            seedDemoData() {
                const categories = [
                    { id: 'cat-dev', name: 'توسعه و برنامه‌نویسی', color: '#6366f1' },
                    { id: 'cat-study', name: 'مطالعه و یادگیری', color: '#10b981' },
                    { id: 'cat-work', name: 'کارهای اجرایی و جلسات', color: '#f59e0b' },
                    { id: 'cat-health', name: 'ورزش و سلامت', color: '#ec4899' }
                ];

                const habits = [
                    { id: 'hab-1', title: 'مطالعه مستندات فنی (۳۰ دقیقه)', logs: {} },
                    { id: 'hab-2', title: 'ورزش و تحرک روزانه', logs: {} },
                    { id: 'hab-3', title: 'مرور زبان انگلیسی', logs: {} },
                    { id: 'hab-4', title: 'بدون شبکه‌های اجتماعی قبل از ظهر', logs: {} }
                ];

                const tasks = [];
                const sampleTitles = [
                    { title: 'بازبینی معماری پروژه و بهینه‌سازی کدها', cat: 'cat-dev', prio: 'high', est: 90 },
                    { title: 'مطالعه فصل جدید کتاب طراحی سیستم', cat: 'cat-study', prio: 'medium', est: 45 },
                    { title: 'برنامه‌ریزی اهداف هفتگی و اولویت‌بندی', cat: 'cat-work', prio: 'high', est: 30 },
                    { title: 'تمرین هوازی و کششی عصرگاهی', cat: 'cat-health', prio: 'low', est: 40 },
                    { title: 'پیاده‌سازی داشبورد آمار و نمودارها', cat: 'cat-dev', prio: 'high', est: 120 },
                    { title: 'پاسخ به ایمیل‌ها و هماهنگی تیمی', cat: 'cat-work', prio: 'medium', est: 30 }
                ];

                // تولید سابقه ۲۱ روز اخیر
                for (let i = 20; i >= 0; i--) {
                    const dateStr = this.getTodayISO(-i);
                    const isToday = i === 0;
                    const taskCount = isToday ? 4 : Math.floor(Math.random() * 3) + 2;

                    for (let t = 0; t < taskCount; t++) {
                        const sample = sampleTitles[(i + t) % sampleTitles.length];
                        const completed = isToday ? (t < 2) : (Math.random() > 0.22);
                        const focusMins = completed ? sample.est : (isToday && t === 2 ? 25 : 0);

                        tasks.push({
                            id: `task-${dateStr}-${t}`,
                            date: dateStr,
                            title: sample.title,
                            categoryId: sample.cat,
                            priority: sample.prio,
                            timeSlot: `${String(9 + t * 2).padStart(2, '0')}:00`,
                            estimatedMinutes: sample.est,
                            actualMinutes: focusMins,
                            completed: completed
                        });
                    }

                    // پر کردن عادت‌ها برای ۲۱ روز اخیر
                    habits.forEach((h, idx) => {
                        if (Math.random() > (0.25 + idx * 0.05)) {
                            h.logs[dateStr] = true;
                        }
                    });
                }

                this.state = {
                    isDemo: true,
                    theme: 'dark',
                    categories,
                    tasks,
                    habits,
                    settings: {
                        dailyFocusGoalHours: 4,
                        defaultPomodoro: 25
                    }
                };

                this.saveState();
            }

            // راه‌اندازی اولیه رابط کاربری
            initUI() {
                // اعمال تم ذخیره شده
                if (this.state.theme === 'light') {
                    document.documentElement.classList.remove('dark');
                } else {
                    document.documentElement.classList.add('dark');
                }

                // نمایش بنر دمو در صورت فعال بودن
                if (this.state.isDemo) {
                    document.getElementById('demoBanner').classList.remove('hidden');
                }

                // مقداردهی ورودی‌های تنظیمات
                document.getElementById('settingDailyGoal').value = this.state.settings.dailyFocusGoalHours;
                document.getElementById('settingDefaultPomodoro').value = this.state.settings.defaultPomodoro;

                this.updateTimerDisplay();
                this.switchTab('planner');
                this.populateCategoryDropdowns();
                this.renderPlanner();
                this.updateSidebarProgress();
                lucide.createIcons();
            }

            // تغییر تم روشن و تاریک
            toggleTheme() {
                const html = document.documentElement;
                if (html.classList.contains('dark')) {
                    html.classList.remove('dark');
                    this.state.theme = 'light';
                } else {
                    html.classList.add('dark');
                    this.state.theme = 'dark';
                }
                this.saveState();
                if (this.currentTab === 'analytics') {
                    this.renderAnalytics();
                }
            }

            // جابجایی بین تب‌های برنامه
            switchTab(tabName) {
                this.currentTab = tabName;

                // مخفی کردن تمام بخش‌ها
                document.querySelectorAll('.tab-section').forEach(el => el.classList.add('hidden'));
                document.getElementById(`tab-${tabName}`).classList.remove('hidden');

                // بروزرسانی استایل دکمه‌های منوی دسکتاپ
                document.querySelectorAll('.nav-btn').forEach(btn => {
                    if (btn.dataset.tab === tabName) {
                        btn.classList.add('bg-indigo-600', 'text-white', 'shadow-md', 'shadow-indigo-600/20');
                        btn.classList.remove('text-slate-600', 'dark:text-slate-400', 'hover:bg-slate-100', 'dark:hover:bg-slate-800');
                    } else {
                        btn.classList.remove('bg-indigo-600', 'text-white', 'shadow-md', 'shadow-indigo-600/20');
                        btn.classList.add('text-slate-600', 'dark:text-slate-400', 'hover:bg-slate-100', 'dark:hover:bg-slate-800');
                    }
                });

                // بروزرسانی استایل دکمه‌های منوی موبایل
                document.querySelectorAll('.mobile-nav-btn').forEach(btn => {
                    if (btn.dataset.tab === tabName) {
                        btn.classList.add('text-indigo-600', 'dark:text-indigo-400', 'bg-indigo-50', 'dark:bg-indigo-950/50');
                        btn.classList.remove('text-slate-500', 'dark:text-slate-400');
                    } else {
                        btn.classList.remove('text-indigo-600', 'dark:text-indigo-400', 'bg-indigo-50', 'dark:bg-indigo-950/50');
                        btn.classList.add('text-slate-500', 'dark:text-slate-400');
                    }
                });

                // رندر اختصاصی هر تب
                if (tabName === 'planner') this.renderPlanner();
                if (tabName === 'habits') this.renderHabits();
                if (tabName === 'analytics') this.renderAnalytics();
                if (tabName === 'settings') this.renderSettings();

                lucide.createIcons();
            }

            // نمایش اعلان Toast
            showToast(message, type = 'success') {
                const container = document.getElementById('toastContainer');
                const toast = document.createElement('div');
                const colors = {
                    success: 'bg-emerald-600 text-white',
                    info: 'bg-indigo-600 text-white',
                    warning: 'bg-amber-500 text-slate-950',
                    error: 'bg-rose-600 text-white'
                };
                toast.className = `${colors[type] || colors.info} px-4 py-3 rounded-xl shadow-lg text-xs sm:text-sm font-bold flex items-center gap-2 pointer-events-auto transition-all duration-300 transform translate-y-0`;
                toast.innerHTML = `<i data-lucide="info" class="w-4 h-4 shrink-0"></i><span>${message}</span>`;
                container.appendChild(toast);
                lucide.createIcons();

                setTimeout(() => {
                    toast.classList.add('opacity-0', '-translate-y-2');
                    setTimeout(() => toast.remove(), 300);
                }, 3200);
            }

            // ==========================================
            // منطق تب ۱: برنامه‌ریز روزانه
            // ==========================================

            changeDate(offset) {
                const [y, m, d] = this.selectedDate.split('-').map(Number);
                const dateObj = new Date(y, m - 1, d);
                dateObj.setDate(dateObj.getDate() + offset);
                const year = dateObj.getFullYear();
                const month = String(dateObj.getMonth() + 1).padStart(2, '0');
                const day = String(dateObj.getDate()).padStart(2, '0');
                this.selectedDate = `${year}-${month}-${day}`;
                this.renderPlanner();
            }

            setDate(isoDate) {
                if (!isoDate) return;
                this.selectedDate = isoDate;
                this.renderPlanner();
            }

            goToToday() {
                this.selectedDate = this.getTodayISO();
                this.renderPlanner();
            }

            populateCategoryDropdowns() {
                const taskSelect = document.getElementById('taskCategorySelect');
                const filterSelect = document.getElementById('filterCategorySelect');
                
                taskSelect.innerHTML = '';
                filterSelect.innerHTML = '<option value="all">همه دسته‌بندی‌ها</option>';

                this.state.categories.forEach(cat => {
                    const opt1 = document.createElement('option');
                    opt1.value = cat.id;
                    opt1.textContent = cat.name;
                    taskSelect.appendChild(opt1);

                    const opt2 = document.createElement('option');
                    opt2.value = cat.id;
                    opt2.textContent = cat.name;
                    filterSelect.appendChild(opt2);
                });
            }

            handleAddTask(e) {
                e.preventDefault();
                const title = document.getElementById('taskTitleInput').value.trim();
                const categoryId = document.getElementById('taskCategorySelect').value;
                const priority = document.getElementById('taskPrioritySelect').value;
                const timeSlot = document.getElementById('taskTimeInput').value || '09:00';
                const estimatedMinutes = parseInt(document.getElementById('taskEstInput').value) || 30;

                if (!title) return;

                const newTask = {
                    id: 'task-' + Date.now(),
                    date: this.selectedDate,
                    title,
                    categoryId,
                    priority,
                    timeSlot,
                    estimatedMinutes,
                    actualMinutes: 0,
                    completed: false
                };

                this.state.tasks.push(newTask);
                this.saveState();

                document.getElementById('taskTitleInput').value = '';
                this.renderPlanner();
                this.showToast('تسک جدید به برنامه روزانه اضافه شد.');
            }

            toggleTaskComplete(taskId) {
                const task = this.state.tasks.find(t => t.id === taskId);
                if (!task) return;
                task.completed = !task.completed;
                this.saveState();
                this.renderPlanner();
                if (task.completed) {
                    this.showToast('آفرین! تسک تکمیل شد.', 'success');
                }
            }

            deleteTask(taskId) {
                this.state.tasks = this.state.tasks.filter(t => t.id !== taskId);
                if (this.timer.activeTaskId === taskId) {
                    this.timer.activeTaskId = null;
                    document.getElementById('activeFocusTaskTitle').textContent = 'تمرکز آزاد (بدون تسک انتخابی)';
                }
                this.saveState();
                this.renderPlanner();
                this.showToast('تسک حذف شد.', 'warning');
            }

            openEditTaskModal(taskId) {
                const task = this.state.tasks.find(t => t.id === taskId);
                if (!task) return;

                const catOptions = this.state.categories.map(c => 
                    `<option value="${c.id}" ${c.id === task.categoryId ? 'selected' : ''}>${c.name}</option>`
                ).join('');

                document.getElementById('modalTitle').textContent = 'ویرایش برنامه / تسک';
                document.getElementById('modalBody').innerHTML = `
                    <div class="space-y-3">
                        <div>
                            <label class="block text-xs text-slate-500 mb-1">عنوان تسک</label>
                            <input type="text" id="editTaskTitle" value="${task.title}" class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-3 py-2">
                        </div>
                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <label class="block text-xs text-slate-500 mb-1">دسته‌بندی</label>
                                <select id="editTaskCat" class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-3 py-2">${catOptions}</select>
                            </div>
                            <div>
                                <label class="block text-xs text-slate-500 mb-1">اولویت</label>
                                <select id="editTaskPrio" class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-3 py-2">
                                    <option value="high" ${task.priority === 'high' ? 'selected' : ''}>بالا</option>
                                    <option value="medium" ${task.priority === 'medium' ? 'selected' : ''}>متوسط</option>
                                    <option value="low" ${task.priority === 'low' ? 'selected' : ''}>عادی</option>
                                </select>
                            </div>
                        </div>
                        <div class="grid grid-cols-3 gap-2">
                            <div>
                                <label class="block text-xs text-slate-500 mb-1">ساعت</label>
                                <input type="time" id="editTaskTime" value="${task.timeSlot}" class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-2 py-2">
                            </div>
                            <div>
                                <label class="block text-xs text-slate-500 mb-1">تخمین (دقیقه)</label>
                                <input type="number" id="editTaskEst" value="${task.estimatedMinutes}" class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-2 py-2">
                            </div>
                            <div>
                                <label class="block text-xs text-slate-500 mb-1">تمرکز ثبت‌شده</label>
                                <input type="number" id="editTaskActual" value="${task.actualMinutes}" class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-2 py-2">
                            </div>
                        </div>
                    </div>
                `;
                document.getElementById('modalFooter').innerHTML = `
                    <button onclick="app.closeModal()" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-200 dark:bg-slate-800">انصراف</button>
                    <button onclick="app.saveEditedTask('${task.id}')" class="px-4 py-2 rounded-xl text-xs font-bold bg-indigo-600 text-white">ذخیره تغییرات</button>
                `;
                document.getElementById('customModal').classList.remove('hidden');
            }

            saveEditedTask(taskId) {
                const task = this.state.tasks.find(t => t.id === taskId);
                if (!task) return;

                task.title = document.getElementById('editTaskTitle').value.trim() || task.title;
                task.categoryId = document.getElementById('editTaskCat').value;
                task.priority = document.getElementById('editTaskPrio').value;
                task.timeSlot = document.getElementById('editTaskTime').value;
                task.estimatedMinutes = parseInt(document.getElementById('editTaskEst').value) || 30;
                task.actualMinutes = parseInt(document.getElementById('editTaskActual').value) || 0;

                this.saveState();
                this.closeModal();
                this.renderPlanner();
                this.showToast('تغییرات تسک ذخیره شد.');
            }

            setTaskFilter(filter) {
                this.taskFilter = filter;
                this.renderPlanner();
            }

            setCategoryFilter(catId) {
                this.categoryFilter = catId;
                this.renderPlanner();
            }

            renderPlanner() {
                // بروزرسانی هدر تاریخ
                document.getElementById('selectedDatePersian').textContent = this.formatPersianDate(this.selectedDate);
                document.getElementById('datePickerInput').value = this.selectedDate;

                const todayISO = this.getTodayISO();
                const relBadge = document.getElementById('dateRelativeBadge');
                if (this.selectedDate === todayISO) {
                    relBadge.textContent = 'امروز';
                    relBadge.className = 'text-xs px-2 py-0.5 rounded-md bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 font-bold';
                } else if (this.selectedDate === this.getTodayISO(-1)) {
                    relBadge.textContent = 'دیروز';
                    relBadge.className = 'text-xs px-2 py-0.5 rounded-md bg-slate-500/15 text-slate-500 font-semibold';
                } else if (this.selectedDate === this.getTodayISO(1)) {
                    relBadge.textContent = 'فردا';
                    relBadge.className = 'text-xs px-2 py-0.5 rounded-md bg-indigo-500/15 text-indigo-500 font-semibold';
                } else {
                    relBadge.textContent = 'تاریخ انتخابی';
                    relBadge.className = 'text-xs px-2 py-0.5 rounded-md bg-slate-500/15 text-slate-500 font-semibold';
                }

                // استایل دکمه‌های فیلتر
                document.querySelectorAll('.task-filter-btn').forEach(btn => {
                    if (btn.dataset.filter === this.taskFilter) {
                        btn.classList.add('bg-indigo-600', 'text-white');
                        btn.classList.remove('text-slate-500', 'hover:bg-slate-100', 'dark:hover:bg-slate-800');
                    } else {
                        btn.classList.remove('bg-indigo-600', 'text-white');
                        btn.classList.add('text-slate-500', 'hover:bg-slate-100', 'dark:hover:bg-slate-800');
                    }
                });

                // فیلتر کردن تسک‌های روز
                const dayTasks = this.state.tasks
                    .filter(t => t.date === this.selectedDate)
                    .sort((a, b) => a.timeSlot.localeCompare(b.timeSlot));

                // محاسبه آمار روز
                const totalTasks = dayTasks.length;
                const completedTasks = dayTasks.filter(t => t.completed).length;
                const percent = totalTasks === 0 ? 0 : Math.round((completedTasks / totalTasks) * 100);
                const totalFocusMins = dayTasks.reduce((sum, t) => sum + (t.actualMinutes || 0), 0);

                document.getElementById('dailyCompletionPercent').textContent = `${this.toPersianDigits(percent)}%`;
                document.getElementById('dailyProgressBar').style.width = `${percent}%`;
                document.getElementById('dailyFocusMinutes').textContent = `${this.toPersianDigits(totalFocusMins)} دقیقه`;

                // اعمال فیلتر وضعیت و دسته‌بندی برای نمایش
                const filteredTasks = dayTasks.filter(t => {
                    if (this.taskFilter === 'pending' && t.completed) return false;
                    if (this.taskFilter === 'completed' && !t.completed) return false;
                    if (this.categoryFilter !== 'all' && t.categoryId !== this.categoryFilter) return false;
                    return true;
                });

                const container = document.getElementById('tasksListContainer');
                if (filteredTasks.length === 0) {
                    container.innerHTML = `
                        <div class="bg-white dark:bg-slate-900/60 border border-dashed border-slate-300 dark:border-slate-800 rounded-2xl p-10 text-center">
                            <div class="w-12 h-12 rounded-2xl bg-slate-100 dark:bg-slate-800 text-slate-400 flex items-center justify-center mx-auto mb-3">
                                <i data-lucide="clipboard-list" class="w-6 h-6"></i>
                            </div>
                            <h4 class="font-bold text-slate-700 dark:text-slate-300 text-sm">هیچ برنامه‌ای در این بخش ثبت نشده است</h4>
                            <p class="text-xs text-slate-500 mt-1">از فرم بالا برای افزودن اولین برنامه یا تسک روزانه استفاده کنید.</p>
                        </div>
                    `;
                    lucide.createIcons();
                    return;
                }

                const priorityLabels = {
                    high: { text: 'اولویت بالا', classes: 'bg-rose-500/10 text-rose-600 dark:text-rose-400 border-rose-500/20' },
                    medium: { text: 'متوسط', classes: 'bg-amber-500/10 text-amber-600 dark:text-amber-400 border-amber-500/20' },
                    low: { text: 'عادی', classes: 'bg-emerald-500/10 text-emerald-600 dark:text-emerald-400 border-emerald-500/20' }
                };

                container.innerHTML = filteredTasks.map(task => {
                    const category = this.state.categories.find(c => c.id === task.categoryId) || { name: 'عمومی', color: '#64748b' };
                    const prio = priorityLabels[task.priority] || priorityLabels.medium;
                    const isFocused = this.timer.activeTaskId === task.id;

                    return `
                        <div class="group bg-white dark:bg-slate-900 rounded-2xl p-4 border ${isFocused ? 'border-indigo-500 ring-2 ring-indigo-500/20' : 'border-slate-200 dark:border-slate-800'} transition-all hover:shadow-md flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            
                            <div class="flex items-start gap-3.5 min-w-0">
                                <!-- چک‌باکس تکمیل -->
                                <button onclick="app.toggleTaskComplete('${task.id}')" 
                                    class="mt-0.5 w-6 h-6 rounded-lg border-2 flex items-center justify-center shrink-0 transition ${task.completed ? 'bg-emerald-500 border-emerald-500 text-white' : 'border-slate-300 dark:border-slate-600 hover:border-indigo-500'}">
                                    ${task.completed ? '<i data-lucide="check" class="w-4 h-4"></i>' : ''}
                                </button>

                                <div class="min-w-0 flex-1">
                                    <div class="flex flex-wrap items-center gap-2 mb-1">
                                        <!-- ساعت تایم‌بلاک -->
                                        <span class="text-xs font-mono font-bold px-2 py-0.5 rounded-md bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 flex items-center gap-1">
                                            <i data-lucide="clock" class="w-3 h-3 text-indigo-500"></i>
                                            ${this.toPersianDigits(task.timeSlot)}
                                        </span>

                                        <!-- برچسب دسته‌بندی -->
                                        <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full" style="background-color: ${category.color}20; color: ${category.color}">
                                            ${category.name}
                                        </span>

                                        <!-- برچسب اولویت -->
                                        <span class="text-[11px] font-semibold px-2 py-0.5 rounded-md border ${prio.classes}">
                                            ${prio.text}
                                        </span>
                                    </div>

                                    <h4 class="text-sm sm:text-base font-bold ${task.completed ? 'line-through text-slate-400 dark:text-slate-500' : 'text-slate-900 dark:text-slate-100'}">
                                        ${task.title}
                                    </h4>

                                    <div class="flex items-center gap-4 mt-1.5 text-xs text-slate-500 dark:text-slate-400">
                                        <span>تخمین: <strong>${this.toPersianDigits(task.estimatedMinutes)}</strong> دقیقه</span>
                                        <span>تمرکز ثبت‌شده: <strong class="text-indigo-600 dark:text-indigo-400">${this.toPersianDigits(task.actualMinutes || 0)}</strong> دقیقه</span>
                                    </div>
                                </div>
                            </div>

                            <!-- دکمه‌های عملیاتی -->
                            <div class="flex items-center justify-end gap-2 shrink-0 border-t sm:border-t-0 pt-3 sm:pt-0 border-slate-100 dark:border-slate-800">
                                <button onclick="app.startFocusOnTask('${task.id}')" 
                                    class="px-3 py-1.5 rounded-xl text-xs font-bold flex items-center gap-1.5 transition ${isFocused ? 'bg-indigo-600 text-white' : 'bg-indigo-50 dark:bg-indigo-950/60 text-indigo-600 dark:text-indigo-400 hover:bg-indigo-100 dark:hover:bg-indigo-900/60'}">
                                    <i data-lucide="play-circle" class="w-3.5 h-3.5"></i>
                                    <span>${isFocused ? 'در حال تمرکز' : 'شروع تمرکز'}</span>
                                </button>

                                <button onclick="app.openEditTaskModal('${task.id}')" title="ویرایش" class="p-2 rounded-xl text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
                                    <i data-lucide="edit-3" class="w-4 h-4"></i>
                                </button>

                                <button onclick="app.deleteTask('${task.id}')" title="حذف" class="p-2 rounded-xl text-rose-500 hover:bg-rose-500/10 transition">
                                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                                </button>
                            </div>
                        </div>
                    `;
                }).join('');

                lucide.createIcons();
            }

            // ==========================================
            // منطق تایمر پومودورو / تمرکز عمیق
            // ==========================================

            setTimerDuration(minutes) {
                if (this.timer.isRunning) {
                    this.pauseTimer();
                }
                this.timer.durationSeconds = minutes * 60;
                this.timer.remainingSeconds = minutes * 60;
                this.timer.elapsedSessionSeconds = 0;
                this.updateTimerDisplay();
            }

            openCustomTimerModal() {
                document.getElementById('modalTitle').textContent = 'تنظیم زمان دلخواه تایمر';
                document.getElementById('modalBody').innerHTML = `
                    <div>
                        <label class="block text-xs text-slate-500 mb-1.5">مدت زمان تمرکز (دقیقه)</label>
                        <input type="number" id="customTimerMinutesInput" value="40" min="1" max="180" class="w-full bg-slate-50 dark:bg-slate-850 border border-slate-200 dark:border-slate-700 rounded-xl px-3.5 py-2.5 text-sm">
                    </div>
                `;
                document.getElementById('modalFooter').innerHTML = `
                    <button onclick="app.closeModal()" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-200 dark:bg-slate-800">انصراف</button>
                    <button onclick="app.applyCustomTimer()" class="px-4 py-2 rounded-xl text-xs font-bold bg-indigo-600 text-white">تنظیم زمان</button>
                `;
                document.getElementById('customModal').classList.remove('hidden');
            }

            applyCustomTimer() {
                const mins = parseInt(document.getElementById('customTimerMinutesInput').value);
                if (mins && mins > 0) {
                    this.setTimerDuration(mins);
                }
                this.closeModal();
            }

            startFocusOnTask(taskId) {
                const task = this.state.tasks.find(t => t.id === taskId);
                if (!task) return;

                this.timer.activeTaskId = task.id;
                document.getElementById('activeFocusTaskTitle').textContent = task.title;
                
                if (!this.timer.isRunning) {
                    this.startTimer();
                }
                this.renderPlanner();
                this.showToast(`تمرکز روی «${task.title}» آغاز شد.`, 'info');
            }

            toggleTimer() {
                if (this.timer.isRunning) {
                    this.pauseTimer();
                } else {
                    this.startTimer();
                }
            }

            startTimer() {
                if (this.timer.isRunning) return;
                this.timer.isRunning = true;

                const btn = document.getElementById('timerToggleBtn');
                btn.innerHTML = `<i data-lucide="pause" class="w-4 h-4"></i><span class="hidden sm:inline">توقف</span>`;
                btn.classList.replace('bg-indigo-600', 'bg-amber-500');
                btn.classList.replace('hover:bg-indigo-500', 'hover:bg-amber-600');
                btn.classList.add('text-slate-950');

                const indicator = document.getElementById('timerStatusIndicator');
                indicator.className = 'w-3 h-3 rounded-full bg-emerald-500 timer-active-glow shrink-0';

                lucide.createIcons();

                this.timer.intervalId = setInterval(() => {
                    if (this.timer.remainingSeconds > 0) {
                        this.timer.remainingSeconds--;
                        this.timer.elapsedSessionSeconds++;
                        this.updateTimerDisplay();
                    } else {
                        this.completeTimerSession();
                    }
                }, 1000);
            }

            pauseTimer() {
                this.timer.isRunning = false;
                clearInterval(this.timer.intervalId);

                const btn = document.getElementById('timerToggleBtn');
                btn.innerHTML = `<i data-lucide="play" class="w-4 h-4"></i><span class="hidden sm:inline">ادامه</span>`;
                btn.classList.replace('bg-amber-500', 'bg-indigo-600');
                btn.classList.replace('hover:bg-amber-600', 'hover:bg-indigo-500');
                btn.classList.remove('text-slate-950');

                const indicator = document.getElementById('timerStatusIndicator');
                indicator.className = 'w-3 h-3 rounded-full bg-amber-400 shrink-0';

                lucide.createIcons();
            }

            resetTimer() {
                this.pauseTimer();
                this.timer.remainingSeconds = this.timer.durationSeconds;
                this.timer.elapsedSessionSeconds = 0;
                document.getElementById('timerToggleBtn').innerHTML = `<i data-lucide="play" class="w-4 h-4"></i><span class="hidden sm:inline">شروع</span>`;
                document.getElementById('timerStatusIndicator').className = 'w-3 h-3 rounded-full bg-slate-400 shrink-0';
                this.updateTimerDisplay();
                lucide.createIcons();
            }

            completeTimerSession() {
                this.pauseTimer();
                // محاسبه دقایق سپری شده (حداقل ۱ دقیقه اگر بیشتر از ۱۵ ثانیه گذشته باشد)
                const loggedMinutes = Math.max(1, Math.round(this.timer.elapsedSessionSeconds / 60));

                if (this.timer.elapsedSessionSeconds >= 10) {
                    if (this.timer.activeTaskId) {
                        const task = this.state.tasks.find(t => t.id === this.timer.activeTaskId);
                        if (task) {
                            task.actualMinutes = (task.actualMinutes || 0) + loggedMinutes;
                        }
                    } else {
                        // اگر تسکی انتخاب نشده بود، یک رکورد تمرکز آزاد برای امروز ایجاد یا بروزرسانی کن
                        const todayISO = this.getTodayISO();
                        let freeTask = this.state.tasks.find(t => t.date === todayISO && t.id.startsWith('free-focus-'));
                        if (!freeTask) {
                            freeTask = {
                                id: 'free-focus-' + todayISO,
                                date: todayISO,
                                title: 'جلسات تمرکز عمیق آزاد',
                                categoryId: this.state.categories[0]?.id || 'cat-dev',
                                priority: 'medium',
                                timeSlot: new Date().toTimeString().slice(0, 5),
                                estimatedMinutes: loggedMinutes,
                                actualMinutes: loggedMinutes,
                                completed: true
                            };
                            this.state.tasks.push(freeTask);
                        } else {
                            freeTask.actualMinutes += loggedMinutes;
                        }
                    }

                    this.saveState();
                    this.showToast(`${this.toPersianDigits(loggedMinutes)} دقیقه تمرکز عمیق با موفقیت ثبت شد!`, 'success');
                }

                this.resetTimer();
                if (this.currentTab === 'planner') this.renderPlanner();
                if (this.currentTab === 'analytics') this.renderAnalytics();
            }

            updateTimerDisplay() {
                const mins = Math.floor(this.timer.remainingSeconds / 60);
                const secs = this.timer.remainingSeconds % 60;
                const formatted = `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`;
                document.getElementById('timerDisplay').textContent = formatted;
            }

            updateSidebarProgress() {
                const todayISO = this.getTodayISO();
                const todayMins = this.state.tasks
                    .filter(t => t.date === todayISO)
                    .reduce((sum, t) => sum + (t.actualMinutes || 0), 0);
                
                const goalHours = this.state.settings?.dailyFocusGoalHours || 4;
                const goalMins = goalHours * 60;
                const currentHours = (todayMins / 60).toFixed(1);
                const pct = Math.min(100, Math.round((todayMins / goalMins) * 100));

                document.getElementById('sidebarFocusProgressText').textContent = `${this.toPersianDigits(currentHours)} / ${this.toPersianDigits(goalHours)} ساعت`;
                document.getElementById('sidebarFocusProgressBar').style.width = `${pct}%`;
            }

            // ==========================================
            // منطق تب ۲: ردیاب عادت‌ها (Habit Tracker)
            // ==========================================

            handleAddHabit(e) {
                e.preventDefault();
                const input = document.getElementById('newHabitInput');
                const title = input.value.trim();
                if (!title) return;

                this.state.habits.push({
                    id: 'hab-' + Date.now(),
                    title,
                    logs: {}
                });
                input.value = '';
                this.saveState();
                this.renderHabits();
                this.showToast('عادت جدید اضافه شد.');
            }

            toggleHabitLog(habitId, dateStr) {
                const habit = this.state.habits.find(h => h.id === habitId);
                if (!habit) return;

                if (habit.logs[dateStr]) {
                    delete habit.logs[dateStr];
                } else {
                    habit.logs[dateStr] = true;
                }

                this.saveState();
                this.renderHabits();
            }

            deleteHabit(habitId) {
                this.state.habits = this.state.habits.filter(h => h.id !== habitId);
                this.saveState();
                this.renderHabits();
                this.showToast('عادت حذف شد.', 'warning');
            }

            calculateHabitStreak(habit) {
                let streak = 0;
                let offset = 0;
                // اگر امروز انجام نشده بود، از دیروز شمارش را شروع کن
                if (!habit.logs[this.getTodayISO(0)]) {
                    offset = -1;
                }
                while (true) {
                    const d = this.getTodayISO(offset);
                    if (habit.logs[d]) {
                        streak++;
                        offset--;
                    } else {
                        break;
                    }
                }
                return streak;
            }

            renderHabits() {
                // ساخت آرایه ۷ روز اخیر (از ۶ روز قبل تا امروز)
                const last7Days = [];
                for (let i = 6; i >= 0; i--) {
                    const iso = this.getTodayISO(-i);
                    const [y, m, d] = iso.split('-').map(Number);
                    const dateObj = new Date(y, m - 1, d);
                    const weekday = new Intl.DateTimeFormat('fa-IR', { weekday: 'short' }).format(dateObj);
                    const dayNum = new Intl.DateTimeFormat('fa-IR', { day: 'numeric' }).format(dateObj);
                    last7Days.push({ iso, weekday, dayNum, isToday: i === 0 });
                }

                // رندر سرستون جدول
                const headerEl = document.getElementById('habitsTableHeader');
                headerEl.innerHTML = `
                    <th class="py-3.5 px-4 font-bold text-slate-700 dark:text-slate-200 min-w-[200px]">عنوان عادت</th>
                    ${last7Days.map(d => `
                        <th class="py-3 px-2 text-center min-w-[54px] ${d.isToday ? 'text-indigo-600 dark:text-indigo-400 font-black' : ''}">
                            <div class="text-[11px]">${d.weekday}</div>
                            <div class="text-xs mt-0.5">${d.dayNum}</div>
                        </th>
                    `).join('')}
                    <th class="py-3 px-3 text-center">زنجیره فعلی</th>
                    <th class="py-3 px-3 text-center">نرخ ۳۰ روز</th>
                    <th class="py-3 px-3 text-center">عملیات</th>
                `;

                const bodyEl = document.getElementById('habitsTableBody');
                if (this.state.habits.length === 0) {
                    bodyEl.innerHTML = `
                        <tr>
                            <td colspan="11" class="py-10 text-center text-slate-500 text-xs">
                                هنوز عادتی ثبت نکرده‌اید. از کادر بالا اولین عادت روزانه خود را ایجاد کنید!
                            </td>
                        </tr>
                    `;
                    return;
                }

                bodyEl.innerHTML = this.state.habits.map(habit => {
                    const streak = this.calculateHabitStreak(habit);
                    
                    // محاسبه درصد تکمیل در ۳۰ روز گذشته
                    let completed30 = 0;
                    for (let i = 0; i < 30; i++) {
                        if (habit.logs[this.getTodayISO(-i)]) completed30++;
                    }
                    const rate30 = Math.round((completed30 / 30) * 100);

                    return `
                        <tr class="hover:bg-slate-50/80 dark:hover:bg-slate-850/60 transition">
                            <td class="py-3.5 px-4 font-bold text-slate-800 dark:text-slate-100">${habit.title}</td>
                            ${last7Days.map(d => {
                                const checked = !!habit.logs[d.iso];
                                return `
                                    <td class="py-2.5 px-2 text-center">
                                        <button onclick="app.toggleHabitLog('${habit.id}', '${d.iso}')" 
                                            class="w-8 h-8 rounded-xl inline-flex items-center justify-center transition transform active:scale-90 ${checked ? 'bg-emerald-500 text-white shadow-sm shadow-emerald-500/30' : 'bg-slate-100 dark:bg-slate-800 text-slate-400 hover:bg-slate-200 dark:hover:bg-slate-700'}">
                                            <i data-lucide="${checked ? 'check' : 'minus'}" class="w-4 h-4"></i>
                                        </button>
                                    </td>
                                `;
                            }).join('')}
                            <td class="py-3 px-3 text-center">
                                <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-xs font-bold bg-amber-500/10 text-amber-600 dark:text-amber-400">
                                    <i data-lucide="flame" class="w-3.5 h-3.5"></i>
                                    ${this.toPersianDigits(streak)} روز
                                </span>
                            </td>
                            <td class="py-3 px-3 text-center font-bold text-xs text-slate-600 dark:text-slate-300 tabular-nums">
                                ${this.toPersianDigits(rate30)}%
                            </td>
                            <td class="py-3 px-3 text-center">
                                <button onclick="app.deleteHabit('${habit.id}')" class="p-1.5 rounded-lg text-rose-500 hover:bg-rose-500/10 transition" title="حذف عادت">
                                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                                </button>
                            </td>
                        </tr>
                    `;
                }).join('');

                lucide.createIcons();
            }

            // ==========================================
            // منطق تب ۳: آمار، هیت‌مپ و نمودارهای حرفه‌ای
            // ==========================================

            renderAnalytics() {
                // ۱. محاسبه KPI ها برای ۳۰ روز اخیر
                const last30Dates = new Set();
                for (let i = 0; i < 30; i++) last30Dates.add(this.getTodayISO(-i));

                const recentTasks = this.state.tasks.filter(t => last30Dates.has(t.date));
                const totalRecent = recentTasks.length;
                const completedRecent = recentTasks.filter(t => t.completed).length;
                const completionRate = totalRecent === 0 ? 0 : Math.round((completedRecent / totalRecent) * 100);

                const totalFocusMins = recentTasks.reduce((sum, t) => sum + (t.actualMinutes || 0), 0);
                const totalFocusHours = (totalFocusMins / 60).toFixed(1);
                const avgDailyMins = Math.round(totalFocusMins / 30);

                // محاسبه امتیاز بهره‌وری روزانه (ترکیبی از نرخ تکمیل تسک + عادت‌ها + تحقق هدف تمرکز)
                let habitChecks30 = 0;
                const totalPossibleHabits30 = this.state.habits.length * 30;
                this.state.habits.forEach(h => {
                    last30Dates.forEach(d => { if (h.logs[d]) habitChecks30++; });
                });
                const habitRate = totalPossibleHabits30 === 0 ? 0 : (habitChecks30 / totalPossibleHabits30) * 100;
                const focusGoalRate = Math.min(100, (avgDailyMins / ((this.state.settings.dailyFocusGoalHours || 4) * 60)) * 100);
                const productivityScore = Math.round((completionRate * 0.45) + (habitRate * 0.30) + (focusGoalRate * 0.25));

                // فعال‌ترین دسته‌بندی
                const catMap = {};
                recentTasks.forEach(t => {
                    const weight = (t.actualMinutes || 0) + (t.completed ? 30 : 10);
                    catMap[t.categoryId] = (catMap[t.categoryId] || 0) + weight;
                });
                let topCatId = null;
                let maxCatVal = 0;
                Object.entries(catMap).forEach(([cid, val]) => {
                    if (val > maxCatVal) {
                        maxCatVal = val;
                        topCatId = cid;
                    }
                });
                const topCategory = this.state.categories.find(c => c.id === topCatId);

                document.getElementById('kpiCompletionRate').textContent = `${this.toPersianDigits(completionRate)}%`;
                document.getElementById('kpiCompletionSub').textContent = `${this.toPersianDigits(completedRecent)} از ${this.toPersianDigits(totalRecent)} تسک انجام شده`;
                
                document.getElementById('kpiDeepWorkHours').textContent = `${this.toPersianDigits(totalFocusHours)} ساعت`;
                document.getElementById('kpiDeepWorkSub').textContent = `میانگین روزانه: ${this.toPersianDigits(avgDailyMins)} دقیقه`;

                document.getElementById('kpiProductivityScore').textContent = `${this.toPersianDigits(productivityScore)} / ۱۰۰`;
                
                document.getElementById('kpiTopCategory').textContent = topCategory ? topCategory.name : 'ثبت نشده';
                document.getElementById('kpiTopCategorySub').textContent = topCategory ? 'بیشترین سهم زمان و تمرکز' : 'داده‌ای موجود نیست';

                // ۲. رندر هیت‌مپ گیت‌هابی (۱۶ هفته = ۱۱۲ روز)
                this.renderGithubHeatmap();

                // ۳. رندر نمودارهای Chart.js
                this.renderCharts();
            }

            renderGithubHeatmap() {
                const grid = document.getElementById('githubHeatmapGrid');
                const tooltip = document.getElementById('heatmapTooltip');
                grid.innerHTML = '';

                // محاسبه امتیاز فعالیت برای ۱۱۲ روز گذشته
                for (let i = 111; i >= 0; i--) {
                    const iso = this.getTodayISO(-i);
                    const dayTasks = this.state.tasks.filter(t => t.date === iso);
                    const completedCount = dayTasks.filter(t => t.completed).length;
                    const focusMins = dayTasks.reduce((s, t) => s + (t.actualMinutes || 0), 0);
                    
                    let habitsDone = 0;
                    this.state.habits.forEach(h => { if (h.logs[iso]) habitsDone++; });

                    const score = (completedCount * 2) + habitsDone + Math.floor(focusMins / 30);

                    let colorClass = 'bg-slate-200 dark:bg-slate-800';
                    if (score >= 1 && score <= 3) colorClass = 'bg-emerald-300 dark:bg-emerald-900';
                    else if (score >= 4 && score <= 7) colorClass = 'bg-emerald-500 dark:bg-emerald-600';
                    else if (score >= 8) colorClass = 'bg-emerald-600 dark:bg-emerald-400';

                    const cell = document.createElement('div');
                    cell.className = `w-3.5 h-3.5 sm:w-4 sm:h-4 rounded-sm ${colorClass} cursor-pointer transition-transform hover:scale-125`;
                    
                    const persianDate = this.formatPersianDate(iso, { month: 'long', day: 'numeric', weekday: 'short' });
                    const infoText = `${persianDate}: ${this.toPersianDigits(completedCount)} تسک تکمیل‌شده، ${this.toPersianDigits(habitsDone)} عادت و ${this.toPersianDigits(focusMins)} دقیقه تمرکز`;

                    cell.addEventListener('mouseenter', () => {
                        tooltip.textContent = infoText;
                        tooltip.classList.add('text-emerald-600', 'dark:text-emerald-400', 'font-bold');
                    });
                    cell.addEventListener('click', () => {
                        tooltip.textContent = infoText;
                    });

                    grid.appendChild(cell);
                }
            }

            renderCharts() {
                const isDark = document.documentElement.classList.contains('dark');
                const textColor = isDark ? '#94a3b8' : '#475569';
                const gridColor = isDark ? 'rgba(148, 163, 184, 0.1)' : 'rgba(148, 163, 184, 0.2)';

                Chart.defaults.font.family = 'Vazirmatn, sans-serif';
                Chart.defaults.color = textColor;

                // تخریب نمودارهای قبلی در صورت وجود
                if (this.charts.trend) this.charts.trend.destroy();
                if (this.charts.category) this.charts.category.destroy();
                if (this.charts.weekday) this.charts.weekday.destroy();

                // --- نمودار ۱: روند ۱۴ روز اخیر ---
                const labels14 = [];
                const completedData14 = [];
                const focusHoursData14 = [];

                for (let i = 13; i >= 0; i--) {
                    const iso = this.getTodayISO(-i);
                    labels14.push(this.formatPersianDate(iso, { month: 'short', day: 'numeric' }));
                    const dayTasks = this.state.tasks.filter(t => t.date === iso);
                    completedData14.push(dayTasks.filter(t => t.completed).length);
                    const mins = dayTasks.reduce((s, t) => s + (t.actualMinutes || 0), 0);
                    focusHoursData14.push(Number((mins / 60).toFixed(1)));
                }

                const ctxTrend = document.getElementById('trendChart').getContext('2d');
                this.charts.trend = new Chart(ctxTrend, {
                    type: 'bar',
                    data: {
                        labels: labels14,
                        datasets: [
                            {
                                label: 'ساعات تمرکز عمیق',
                                data: focusHoursData14,
                                type: 'line',
                                borderColor: '#10b981',
                                backgroundColor: 'rgba(16, 185, 129, 0.15)',
                                borderWidth: 3,
                                tension: 0.35,
                                fill: true,
                                yAxisID: 'y1'
                            },
                            {
                                label: 'تسک‌های تکمیل‌شده',
                                data: completedData14,
                                backgroundColor: '#6366f1',
                                borderRadius: 6,
                                yAxisID: 'y'
                            }
                        ]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        interaction: { mode: 'index', intersect: false },
                        scales: {
                            x: { grid: { display: false } },
                            y: {
                                type: 'linear',
                                position: 'right',
                                beginAtZero: true,
                                grid: { color: gridColor },
                                title: { display: true, text: 'تعداد تسک' }
                            },
                            y1: {
                                type: 'linear',
                                position: 'left',
                                beginAtZero: true,
                                grid: { drawOnChartArea: false },
                                title: { display: true, text: 'ساعت تمرکز' }
                            }
                        }
                    }
                });

                // --- نمودار ۲: توزیع دسته‌بندی‌ها (Doughnut) ---
                const catLabels = [];
                const catValues = [];
                const catColors = [];

                this.state.categories.forEach(cat => {
                    const catTasks = this.state.tasks.filter(t => t.categoryId === cat.id);
                    const totalVal = catTasks.reduce((sum, t) => sum + (t.actualMinutes || t.estimatedMinutes || 15), 0);
                    if (totalVal > 0) {
                        catLabels.push(cat.name);
                        catValues.push(totalVal);
                        catColors.push(cat.color);
                    }
                });

                const ctxCat = document.getElementById('categoryChart').getContext('2d');
                this.charts.category = new Chart(ctxCat, {
                    type: 'doughnut',
                    data: {
                        labels: catLabels.length ? catLabels : ['بدون داده'],
                        datasets: [{
                            data: catValues.length ? catValues : [1],
                            backgroundColor: catColors.length ? catColors : ['#334155'],
                            borderWidth: 0,
                            hoverOffset: 6
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        cutout: '68%',
                        plugins: {
                            legend: { position: 'bottom', labels: { padding: 14, boxWidth: 12 } }
                        }
                    }
                });

                // --- نمودار ۳: بهره‌وری بر اساس روزهای هفته (شنبه تا جمعه) ---
                // در جاوااسکریپت getDay(): 0=یکشنبه ... 6=شنبه
                const persianWeekdays = ['شنبه', 'یکشنبه', 'دوشنبه', 'سه‌شنبه', 'چهارشنبه', 'پنج‌شنبه', 'جمعه'];
                const jsDayToPersianIdx = { 6: 0, 0: 1, 1: 2, 2: 3, 3: 4, 4: 5, 5: 6 };
                const weekdayFocus = [0, 0, 0, 0, 0, 0, 0];

                this.state.tasks.forEach(t => {
                    const [y, m, d] = t.date.split('-').map(Number);
                    const jsDay = new Date(y, m - 1, d).getDay();
                    const pIdx = jsDayToPersianIdx[jsDay];
                    weekdayFocus[pIdx] += (t.actualMinutes || (t.completed ? 30 : 0));
                });

                const ctxWeek = document.getElementById('weekdayChart').getContext('2d');
                this.charts.weekday = new Chart(ctxWeek, {
                    type: 'bar',
                    data: {
                        labels: persianWeekdays,
                        datasets: [{
                            label: 'مجموع دقایق تمرکز و فعالیت',
                            data: weekdayFocus,
                            backgroundColor: 'rgba(99, 102, 241, 0.85)',
                            borderRadius: 8
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: { legend: { display: false } },
                        scales: {
                            x: { grid: { display: false } },
                            y: { beginAtZero: true, grid: { color: gridColor } }
                        }
                    }
                });
            }

            // ==========================================
            // منطق تب ۴: شخصی‌سازی و پشتیبان‌گیری
            // ==========================================

            renderSettings() {
                const container = document.getElementById('categoriesListContainer');
                container.innerHTML = this.state.categories.map(cat => `
                    <div class="flex items-center justify-between p-3 rounded-xl bg-slate-50 dark:bg-slate-850 border border-slate-200/70 dark:border-slate-800">
                        <div class="flex items-center gap-2.5">
                            <span class="w-4 h-4 rounded-full shrink-0" style="background-color: ${cat.color}"></span>
                            <span class="text-sm font-bold">${cat.name}</span>
                        </div>
                        ${this.state.categories.length > 1 ? `
                            <button onclick="app.deleteCategory('${cat.id}')" class="p-1.5 text-rose-500 hover:bg-rose-500/10 rounded-lg transition" title="حذف دسته‌بندی">
                                <i data-lucide="trash-2" class="w-4 h-4"></i>
                            </button>
                        ` : '<span class="text-[11px] text-slate-400">پیش‌فرض</span>'}
                    </div>
                `).join('');
                lucide.createIcons();
            }

            handleAddCategory(e) {
                e.preventDefault();
                const name = document.getElementById('newCatNameInput').value.trim();
                const color = document.getElementById('newCatColorInput').value;
                if (!name) return;

                this.state.categories.push({
                    id: 'cat-' + Date.now(),
                    name,
                    color
                });

                document.getElementById('newCatNameInput').value = '';
                this.saveState();
                this.populateCategoryDropdowns();
                this.renderSettings();
                this.showToast('دسته‌بندی جدید ایجاد شد.');
            }

            deleteCategory(catId) {
                if (this.state.categories.length <= 1) return;
                const fallbackId = this.state.categories.find(c => c.id !== catId).id;
                
                // انتقال تسک‌های این دسته به دسته جایگزین
                this.state.tasks.forEach(t => {
                    if (t.categoryId === catId) t.categoryId = fallbackId;
                });

                this.state.categories = this.state.categories.filter(c => c.id !== catId);
                this.saveState();
                this.populateCategoryDropdowns();
                this.renderSettings();
                this.showToast('دسته‌بندی حذف شد.', 'warning');
            }

            saveSettings() {
                const goal = parseFloat(document.getElementById('settingDailyGoal').value) || 4;
                const pomo = parseInt(document.getElementById('settingDefaultPomodoro').value) || 25;
                this.state.settings.dailyFocusGoalHours = goal;
                this.state.settings.defaultPomodoro = pomo;
                this.saveState();
                this.setTimerDuration(pomo);
                this.showToast('تنظیمات ذخیره شد.');
            }

            // خروجی گرفتن فایل پشتیبان JSON
            exportJSON() {
                const dataStr = JSON.stringify(this.state, null, 2);
                const blob = new Blob([dataStr], { type: 'application/json' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = `flow-planner-backup-${this.getTodayISO()}.json`;
                a.click();
                URL.revokeObjectURL(url);
                this.showToast('فایل پشتیبان JSON دانلود شد.');
            }

            // بازیابی از فایل JSON
            importJSON(event) {
                const file = event.target.files[0];
                if (!file) return;

                const reader = new FileReader();
                reader.onload = (e) => {
                    try {
                        const imported = JSON.parse(e.target.result);
                        if (imported && Array.isArray(imported.tasks) && Array.isArray(imported.categories)) {
                            this.state = imported;
                            this.state.isDemo = false;
                            document.getElementById('demoBanner').classList.add('hidden');
                            this.saveState();
                            this.initUI();
                            this.showToast('داده‌ها با موفقیت بازیابی شدند!', 'success');
                        } else {
                            this.showToast('ساختار فایل پشتیبان معتبر نیست.', 'error');
                        }
                    } catch (err) {
                        this.showToast('خطا در خواندن فایل JSON.', 'error');
                    }
                };
                reader.readAsText(file);
                event.target.value = '';
            }

            // خروجی اکسل / CSV با پشتیبانی از کاراکترهای فارسی (UTF-8 BOM)
            exportCSV() {
                const headers = ['تاریخ', 'عنوان تسک', 'دسته‌بندی', 'اولویت', 'ساعت', 'تخمین (دقیقه)', 'تمرکز ثبت‌شده (دقیقه)', 'وضعیت'];
                const rows = this.state.tasks.map(t => {
                    const cat = this.state.categories.find(c => c.id === t.categoryId)?.name || 'عمومی';
                    const status = t.completed ? 'تکمیل‌شده' : 'در انتظار';
                    return [
                        t.date,
                        `"${t.title.replace(/"/g, '""')}"`,
                        `"${cat}"`,
                        t.priority,
                        t.timeSlot,
                        t.estimatedMinutes,
                        t.actualMinutes || 0,
                        status
                    ].join(',');
                });

                const csvContent = '\uFEFF' + [headers.join(','), ...rows].join('\n');
                const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = `flow-planner-tasks-${this.getTodayISO()}.csv`;
                a.click();
                URL.revokeObjectURL(url);
                this.showToast('فایل اکسل (CSV) آماده و دانلود شد.');
            }

            // پاک کردن داده‌های نمونه و شروع تمیز
            clearDemoData() {
                this.state.isDemo = false;
                this.state.tasks = [];
                this.state.habits.forEach(h => h.logs = {});
                this.saveState();
                document.getElementById('demoBanner').classList.add('hidden');
                this.switchTab(this.currentTab);
                this.showToast('داده‌های نمونه پاک شدند. محیط شما آماده برنامه‌ریزی شخصی است!');
            }

            requestCleanReset() {
                document.getElementById('modalTitle').textContent = 'تایید پاک‌سازی کامل داده‌ها';
                document.getElementById('modalBody').innerHTML = `
                    <p class="text-slate-600 dark:text-slate-300 leading-relaxed">
                        آیا مطمئن هستید که می‌خواهید تمام تسک‌ها، سوابق عادت‌ها و آمارهای فعلی را پاک کنید؟ پیشنهاد می‌شود قبل از این کار یک <strong>خروجی پشتیبان (JSON)</strong> بگیرید.
                    </p>
                `;
                document.getElementById('modalFooter').innerHTML = `
                    <button onclick="app.closeModal()" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-200 dark:bg-slate-800">انصراف</button>
                    <button onclick="app.confirmCleanReset()" class="px-4 py-2 rounded-xl text-xs font-bold bg-rose-600 text-white">بله، همه را پاک کن</button>
                `;
                document.getElementById('customModal').classList.remove('hidden');
            }

            confirmCleanReset() {
                this.clearDemoData();
                this.state.habits = [];
                this.saveState();
                this.closeModal();
                this.switchTab('planner');
            }

            closeModal() {
                document.getElementById('customModal').classList.add('hidden');
            }
        }

        // راه‌اندازی برنامه پس از بارگذاری کامل صفحه
        let app;
        window.addEventListener('DOMContentLoaded', () => {
            app = new FlowPlannerApp();
        });
    </script>
</body>
</html>
