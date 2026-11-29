 <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Class 10th Kashmir Timetable Manager</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    body { font-family: 'Inter', system-ui, -apple-system, sans-serif; background-color: #f7f5f0; color: #1e293b; }
    .tab-active { background-color: #14532d; color: #ffffff; }
    .row-active { box-shadow: inset 4px 0 0 #b45309; background-color: #fffbeb; }
    .row-done { opacity: 0.72; }
    .row-done .slot-title { text-decoration: line-through; color: #64748b; }
  </style>
</head>
<body class="min-h-screen antialiased">
  <div class="max-w-5xl mx-auto px-4 py-5 sm:px-6 lg:px-8 space-y-5">

    <!-- Header -->
    <header class="bg-gradient-to-br from-emerald-900 via-emerald-800 to-teal-900 text-white rounded-2xl p-5 sm:p-6 shadow-md">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
        <div>
          <div class="inline-flex items-center gap-2 text-xs font-medium uppercase tracking-wider text-emerald-200 bg-emerald-950/50 px-2.5 py-1 rounded-full mb-2">
            <span>Class 10th</span>
            <span>•</span>
            <span>Kashmir (Srinagar) Timings</span>
          </div>
          <h1 class="text-xl sm:text-2xl font-bold tracking-tight">Daily Study, Salah &amp; Meal Manager</h1>
          <p class="text-sm text-emerald-100 mt-1" id="currentDateLine">Loading date...</p>
        </div>
        <div class="flex flex-col sm:items-end gap-1.5 bg-white/10 backdrop-blur rounded-xl px-4 py-3 border border-white/15">
          <div class="text-xs text-emerald-100 uppercase tracking-wide">Next Salah</div>
          <div class="text-lg font-bold flex items-baseline gap-2">
            <span id="nextSalahName">—</span>
            <span class="text-amber-300 text-sm font-semibold" id="nextSalahCountdown">—</span>
          </div>
          <div class="text-xs text-emerald-100">Now: <span id="liveClock" class="font-medium text-white">--:--</span></div>
        </div>
      </div>

      <!-- Salah Strip -->
      <div class="mt-4 pt-4 border-t border-white/15 flex flex-wrap items-center justify-between gap-3">
        <div class="grid grid-cols-5 gap-2 flex-1 min-w-[260px]" id="salahStrip"></div>
        <div class="flex items-center gap-1.5 bg-emerald-950/60 p-1 rounded-lg text-xs">
          <button type="button" id="btnHanafi" class="px-2.5 py-1 rounded-md font-medium transition">Hanafi Asr</button>
          <button type="button" id="btnShafii" class="px-2.5 py-1 rounded-md font-medium transition">Shafi'i Asr</button>
        </div>
      </div>
    </header>

    <!-- KPI & Focus Timer Row -->
    <section class="grid grid-cols-1 lg:grid-cols-3 gap-4">
      <!-- Progress Summary -->
      <div class="lg:col-span-2 bg-white rounded-2xl p-4 sm:p-5 border border-stone-200 shadow-sm flex flex-col justify-between gap-4">
        <div class="flex items-center justify-between">
          <h2 class="text-sm font-semibold text-stone-700 uppercase tracking-wide">Today's Progress</h2>
          <span class="text-xs font-medium text-emerald-800 bg-emerald-50 px-2.5 py-1 rounded-full" id="modeBadge">Full-Day Study Mode</span>
        </div>
        <div class="grid grid-cols-3 gap-3">
          <div class="bg-stone-50 rounded-xl p-3 border border-stone-100">
            <div class="text-xs text-stone-500">Blocks Done</div>
            <div class="text-lg sm:text-xl font-bold text-stone-900 mt-0.5" id="kpiBlocks">0 / 21</div>
          </div>
          <div class="bg-teal-50/70 rounded-xl p-3 border border-teal-100">
            <div class="text-xs text-teal-700">Study Hours</div>
            <div class="text-lg sm:text-xl font-bold text-teal-900 mt-0.5" id="kpiStudy">0.0 / 8.5h</div>
          </div>
          <div class="bg-emerald-50/70 rounded-xl p-3 border border-emerald-100">
            <div class="text-xs text-emerald-700">Salah Done</div>
            <div class="text-lg sm:text-xl font-bold text-emerald-900 mt-0.5" id="kpiSalah">0 / 5</div>
          </div>
        </div>
        <div>
          <div class="flex justify-between text-xs text-stone-500 mb-1.5">
            <span>Overall Completion</span>
            <span id="progressPercent" class="font-semibold text-stone-800">0%</span>
          </div>
          <div class="w-full h-2.5 bg-stone-100 rounded-full overflow-hidden">
            <div id="progressBar" class="h-full bg-emerald-700 rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>
        </div>
      </div>

      <!-- Focus Timer -->
      <div class="bg-white rounded-2xl p-4 sm:p-5 border border-stone-200 shadow-sm flex flex-col justify-between gap-3">
        <div class="flex items-center justify-between">
          <h2 class="text-sm font-semibold text-stone-700 uppercase tracking-wide">Study Focus Timer</h2>
          <div class="flex gap-1 text-xs">
            <button type="button" data-mins="25" class="timer-preset px-2 py-0.5 rounded bg-stone-100 hover:bg-stone-200 font-medium">25m</button>
            <button type="button" data-mins="45" class="timer-preset px-2 py-0.5 rounded bg-stone-100 hover:bg-stone-200 font-medium">45m</button>
            <button type="button" data-mins="60" class="timer-preset px-2 py-0.5 rounded bg-stone-100 hover:bg-stone-200 font-medium">60m</button>
          </div>
        </div>
        <div class="text-center py-1">
          <div id="timerDisplay" class="text-3xl font-bold tracking-tight text-stone-900 tabular-nums">45:00</div>
          <div id="timerLabel" class="text-xs text-stone-500 mt-0.5 truncate">Select a study block or start timer</div>
        </div>
        <div class="flex gap-2">
          <button type="button" id="btnTimerToggle" class="flex-1 bg-emerald-800 hover:bg-emerald-900 text-white text-sm font-medium py-2 px-3 rounded-xl transition">Start</button>
          <button type="button" id="btnTimerReset" class="bg-stone-100 hover:bg-stone-200 text-stone-700 text-sm font-medium py-2 px-3 rounded-xl transition">Reset</button>
        </div>
      </div>
    </section>

    <!-- Controls Toolbar -->
    <section class="bg-white rounded-2xl p-4 border border-stone-200 shadow-sm space-y-3">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <!-- Category Filters -->
        <div class="flex flex-wrap gap-1.5" id="filterPills">
          <button type="button" data-cat="All" class="filter-btn tab-active px-3 py-1.5 rounded-lg text-xs font-medium transition">All</button>
          <button type="button" data-cat="Study" class="filter-btn bg-stone-100 text-stone-700 hover:bg-stone-200 px-3 py-1.5 rounded-lg text-xs font-medium transition">Study</button>
          <button type="button" data-cat="Salah" class="filter-btn bg-stone-100 text-stone-700 hover:bg-stone-200 px-3 py-1.5 rounded-lg text-xs font-medium transition">Salah</button>
          <button type="button" data-cat="Food" class="filter-btn bg-stone-100 text-stone-700 hover:bg-stone-200 px-3 py-1.5 rounded-lg text-xs font-medium transition">Kashmiri Food</button>
          <button type="button" data-cat="Break" class="filter-btn bg-stone-100 text-stone-700 hover:bg-stone-200 px-3 py-1.5 rounded-lg text-xs font-medium transition">Breaks</button>
        </div>

        <!-- Action Buttons -->
        <div class="flex flex-wrap items-center gap-2">
          <button type="button" id="btnSwitchMode" class="text-xs font-medium px-3 py-1.5 rounded-lg border border-stone-300 hover:bg-stone-50 text-stone-700 transition">Switch to School Day</button>
          <button type="button" id="btnAddSlot" class="text-xs font-medium px-3 py-1.5 rounded-lg bg-amber-700 hover:bg-amber-800 text-white transition">+ Add Slot</button>
          <button type="button" id="btnResetConfirm" class="text-xs font-medium px-3 py-1.5 rounded-lg text-rose-700 hover:bg-rose-50 transition">Reset Day</button>
        </div>
      </div>

      <!-- Search -->
      <div class="relative">
        <input id="searchInput" type="text" placeholder="Search subjects, Salah, or Kashmiri meals (e.g., Maths, Noon Chai, Batte)..." class="w-full text-sm bg-stone-50 border border-stone-200 rounded-xl pl-3.5 pr-9 py-2 focus:outline-none focus:ring-2 focus:ring-emerald-700" />
        <button type="button" id="btnClearSearch" class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 text-xs text-stone-400 hover:text-stone-700 px-1.5 py-0.5">Clear</button>
      </div>
    </section>

    <!-- Timetable List -->
    <main class="bg-white rounded-2xl border border-stone-200 shadow-sm overflow-hidden">
      <div id="scheduleList" class="divide-y divide-stone-100"></div>
      <div id="emptyState" class="hidden p-8 text-center text-sm text-stone-500">
        No timetable blocks match your filter. Try clearing the search or switching categories.
      </div>
    </main>
  </div>

  <!-- Add / Edit Modal -->
  <div id="slotModal" class="hidden fixed inset-0 z-50 bg-stone-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-5 shadow-xl border border-stone-200 space-y-4">
      <div class="flex items-center justify-between">
        <h3 id="modalTitle" class="text-base font-bold text-stone-900">Add Timetable Slot</h3>
        <button type="button" id="btnCloseModal" class="text-stone-400 hover:text-stone-700 text-lg leading-none px-1">&times;</button>
      </div>
      <form id="slotForm" class="space-y-3">
        <input type="hidden" id="editSlotId" />
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="slotStart" class="block text-xs font-medium text-stone-600 mb-1">Start Time</label>
            <input id="slotStart" type="time" required class="w-full text-sm border border-stone-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-emerald-700" />
          </div>
          <div>
            <label for="slotEnd" class="block text-xs font-medium text-stone-600 mb-1">End Time</label>
            <input id="slotEnd" type="time" required class="w-full text-sm border border-stone-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-emerald-700" />
          </div>
        </div>
        <div>
          <label for="slotTitle" class="block text-xs font-medium text-stone-600 mb-1">Activity Title</label>
          <input id="slotTitle" type="text" required placeholder="e.g., Study Block: Physics Numericals" class="w-full text-sm border border-stone-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-emerald-700" />
        </div>
        <div>
          <label for="slotCategory" class="block text-xs font-medium text-stone-600 mb-1">Category</label>
          <select id="slotCategory" class="w-full text-sm border border-stone-300 rounded-lg px-3 py-2 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-700">
            <option value="Study">Study</option>
            <option value="Salah">Salah</option>
            <option value="Food">Food</option>
            <option value="Break">Break</option>
          </select>
        </div>
        <div>
          <label for="slotDetails" class="block text-xs font-medium text-stone-600 mb-1">Details / Notes</label>
          <textarea id="slotDetails" rows="2" placeholder="Chapters, meal items, or prayer notes..." class="w-full text-sm border border-stone-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-2 focus:ring-emerald-700"></textarea>
        </div>
        <div id="formError" class="hidden text-xs text-rose-600 font-medium"></div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" id="btnCancelModal" class="px-4 py-2 text-sm font-medium text-stone-600 hover:bg-stone-100 rounded-xl transition">Cancel</button>
          <button type="submit" class="px-4 py-2 text-sm font-medium bg-emerald-800 hover:bg-emerald-900 text-white rounded-xl transition">Save Slot</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Reset Confirmation Modal -->
  <div id="resetModal" class="hidden fixed inset-0 z-50 bg-stone-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-5 shadow-xl border border-stone-200 space-y-4">
      <h3 class="text-base font-bold text-stone-900">Reset Today's Timetable?</h3>
      <p class="text-sm text-stone-600">This will clear your completed checkmarks and restore the default Kashmir Class 10th schedule for the active mode.</p>
      <div class="flex justify-end gap-2">
        <button type="button" id="btnCancelReset" class="px-4 py-2 text-sm font-medium text-stone-600 hover:bg-stone-100 rounded-xl transition">Cancel</button>
        <button type="button" id="btnConfirmReset" class="px-4 py-2 text-sm font-medium bg-rose-700 hover:bg-rose-800 text-white rounded-xl transition">Reset</button>
      </div>
    </div>
  </div>

  <!-- Toast -->
  <div id="toast" class="hidden fixed bottom-5 right-5 z-50 bg-stone-900 text-white text-xs font-medium px-4 py-2.5 rounded-xl shadow-lg"></div>

  <script>
    const STORAGE_KEY = 'kashmir_class10_timetable_v1';

    const SALAH_BASE = [
      { id: 'fajr', name: 'Fajr', time: '05:48' },
      { id: 'dhuhr', name: 'Dhuhr', time: '12:19' },
      { id: 'asr', name: 'Asr', timeHanafi: '15:44', timeShafii: '15:03' },
      { id: 'maghrib', name: 'Maghrib', time: '17:22' },
      { id: 'isha', name: 'Isha', time: '18:50' }
    ];

    const FULL_DAY_DEFAULT = [
      { id: '1', start: '05:35', end: '06:10', title: 'Fajr Salah (5:48 AM) & Quran', category: 'Salah', details: 'Fajr begins at 5:48 AM; short Quran recitation', done: false },
      { id: '2', start: '06:10', end: '06:30', title: 'Morning Tea & Light Snack', category: 'Food', details: 'Warm Noon Chai or Kahwa with soaked almonds/walnuts', done: false },
      { id: '3', start: '06:30', end: '08:00', title: 'Study Block 1: Mathematics', category: 'Study', details: 'Practice problem sets and formulas while the mind is fresh', done: false },
      { id: '4', start: '08:00', end: '08:40', title: 'Breakfast & Refresh Break', category: 'Food', details: 'Girda or Lavasa with Noon Chai, butter, or boiled egg', done: false },
      { id: '5', start: '08:40', end: '10:10', title: 'Study Block 2: Science', category: 'Study', details: 'Physics/Chemistry numericals or Biology diagrams and notes', done: false },
      { id: '6', start: '10:10', end: '10:25', title: 'Morning Stretch Break', category: 'Break', details: 'Walk around, hydrate, rest eyes away from screens/books', done: false },
      { id: '7', start: '10:25', end: '11:55', title: 'Study Block 3: Social Science', category: 'Study', details: 'History/Geography/Civics chapter reading and key dates', done: false },
      { id: '8', start: '11:55', end: '12:15', title: 'Short Break & Prep for Prayer', category: 'Break', details: 'Relax, tidy desk, perform Wudu', done: false },
      { id: '9', start: '12:15', end: '12:45', title: 'Dhuhr Salah (12:19 PM)', category: 'Salah', details: 'Dhuhr begins at 12:19 PM', done: false },
      { id: '10', start: '12:45', end: '13:30', title: 'Lunch (Batte)', category: 'Food', details: 'Batte (rice) with Haakh, Dal/Rajma, or Nadru & chutney', done: false },
      { id: '11', start: '13:30', end: '14:15', title: 'Afternoon Rest / Power Nap', category: 'Break', details: 'Short rest to recharge for the afternoon session', done: false },
      { id: '12', start: '14:15', end: '15:35', title: 'Study Block 4: English', category: 'Study', details: 'Grammar, comprehension, and writing practice', done: false },
      { id: '13', start: '15:35', end: '16:05', title: 'Asr Salah (3:44 PM)', category: 'Salah', details: 'Hanafi Asr at 3:44 PM (Shafi\'i at 3:03 PM)', done: false, isAsr: true },
      { id: '14', start: '16:05', end: '16:45', title: 'Evening Tea & Outdoor Break', category: 'Food', details: 'Noon Chai or Kahwa with Bakarkhani/Kulcha; light walk', done: false },
      { id: '15', start: '16:45', end: '17:15', title: 'Study Block 5: Urdu / Hindi / Kashmiri', category: 'Study', details: 'Literature, essay writing, and vocabulary', done: false },
      { id: '16', start: '17:15', end: '17:45', title: 'Maghrib Salah (5:22 PM)', category: 'Salah', details: 'Maghrib begins at 5:22 PM; brief family time', done: false },
      { id: '17', start: '17:45', end: '18:45', title: 'Study Block 6: Sample Papers', category: 'Study', details: 'Timed past-year questions or weak-topic practice', done: false },
      { id: '18', start: '18:45', end: '19:20', title: 'Isha Salah (6:50 PM)', category: 'Salah', details: 'Isha begins at 6:50 PM', done: false },
      { id: '19', start: '19:20', end: '20:00', title: 'Dinner', category: 'Food', details: 'Light Batte with Sabzi/Dal or Roti with warm curry', done: false },
      { id: '20', start: '20:00', end: '21:15', title: 'Study Block 7: Daily Revision', category: 'Study', details: 'Quick flashcards, formula recap, and next-day planning', done: false },
      { id: '21', start: '21:15', end: '22:00', title: 'Wind Down & Sleep Prep', category: 'Break', details: 'Warm milk, pack books for tomorrow, sleep by 10:00 PM', done: false }
    ];

    const SCHOOL_DAY_DEFAULT = [
      { id: 's1', start: '05:35', end: '06:10', title: 'Fajr Salah (5:48 AM) & Quran', category: 'Salah', details: 'Fajr begins at 5:48 AM; short Quran recitation', done: false },
      { id: 's2', start: '06:10', end: '07:10', title: 'Morning Study: Mathematics / Science', category: 'Study', details: 'Quick formula & homework review before school', done: false },
      { id: 's3', start: '07:10', end: '08:00', title: 'Breakfast & School Prep', category: 'Food', details: 'Girda or Lavasa with Noon Chai & boiled egg; pack bag', done: false },
      { id: 's4', start: '09:00', end: '15:00', title: 'School Hours (Including Dhuhr & Lunch)', category: 'Study', details: 'Attend classes; offer Dhuhr (12:19 PM) and eat Batte/Tiffin', done: false },
      { id: 's5', start: '15:35', end: '16:05', title: 'Asr Salah (3:44 PM)', category: 'Salah', details: 'Hanafi Asr at 3:44 PM (Shafi\'i at 3:03 PM)', done: false, isAsr: true },
      { id: 's6', start: '16:05', end: '16:45', title: 'Evening Tea & Rest', category: 'Food', details: 'Noon Chai or Kahwa with Bakarkhani/Kulcha; unwind', done: false },
      { id: 's7', start: '16:45', end: '17:15', title: 'School Homework & Notes', category: 'Study', details: 'Complete daily school assignments', done: false },
      { id: 's8', start: '17:15', end: '17:45', title: 'Maghrib Salah (5:22 PM)', category: 'Salah', details: 'Maghrib begins at 5:22 PM; brief family time', done: false },
      { id: 's9', start: '17:45', end: '18:45', title: 'Study Block: Science & Social Science', category: 'Study', details: 'Revise today\'s school topics and practice numericals', done: false },
      { id: 's10', start: '18:45', end: '19:20', title: 'Isha Salah (6:50 PM)', category: 'Salah', details: 'Isha begins at 6:50 PM', done: false },
      { id: 's11', start: '19:20', end: '20:00', title: 'Dinner', category: 'Food', details: 'Light Batte with Sabzi/Dal or Roti with warm curry', done: false },
      { id: 's12', start: '20:00', end: '21:15', title: 'Study Block: English / Urdu / Sample Papers', category: 'Study', details: 'Language prep and timed past-paper questions', done: false },
      { id: 's13', start: '21:15', end: '22:00', title: 'Wind Down & Sleep Prep', category: 'Break', details: 'Warm milk, pack bag for school, sleep by 10:00 PM', done: false }
    ];

    let state = {
      mode: 'full', // 'full' | 'school'
      asrSchool:
