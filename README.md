<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Content Operation & Calendar</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;600&display=swap');
        body { font-family: 'Kanit', sans-serif; background-color: #f0f2f5; }
        .sidebar-active { background-color: #4f46e5; color: white; shadow: 0 4px 6px -1px rgba(79, 70, 229, 0.4); }
        .calendar-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 2px; background-color: #e5e7eb; border: 2px solid #e5e7eb; border-radius: 0.75rem; overflow: hidden; }
        .calendar-day { background: white; min-height: 165px; padding: 0.5rem; transition: background 0.2s; position: relative; }
        .calendar-day:hover { background: #f9fafb; }
        .calendar-header { background: #f8fafc; padding: 0.75rem; text-align: center; font-weight: 600; font-size: 0.85rem; color: #475569; }
        
        /* Event Styles */
        .event-active { background-color: #dcfce7; color: #166534; border: 1px solid #bbf7d0; font-size: 0.65rem; padding: 4px 6px; border-radius: 4px; margin-top: 3px; display: block; font-weight: 600; }
        .event-pending { background-color: #fee2e2; color: #991b1b; border: 1px solid #fecaca; font-size: 0.65rem; padding: 3px 6px; border-radius: 4px; margin-top: 2px; display: block; }
        .red-box-label { background: #ef4444; color: white; font-size: 0.65rem; padding: 2px 6px; border-radius: 4px; margin-top: 4px; margin-bottom: 2px; display: inline-flex; align-items: center; gap: 4px; font-weight: bold; width: 100%; justify-content: center; }
        .inactive-day { background-color: #fcfcfc; opacity: 0.3; }
        
        .progress-card { background: linear-gradient(135deg, #4f46e5 0%, #7c3aed 100%); }
    </style>
</head>
<body class="text-gray-800">

<div class="min-h-screen flex flex-col lg:flex-row">
    <!-- Sidebar -->
    <aside class="w-full lg:w-72 bg-white border-r border-gray-200 p-6 flex-shrink-0 flex flex-col">
        <div class="flex items-center gap-3 mb-8">
            <div class="bg-indigo-600 p-2 rounded-xl text-white shadow-lg shadow-indigo-100">
                <i class="fas fa-clapperboard text-xl"></i>
            </div>
            <h2 class="text-xl font-bold text-gray-800 uppercase tracking-wider">Content Hub</h2>
        </div>

        <div class="space-y-6 flex-1">
            <div>
                <p class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-3">View Modes</p>
                <nav class="space-y-2">
                    <button class="w-full flex items-center p-3 rounded-xl sidebar-active font-semibold">
                        <i class="fas fa-calendar-alt mr-3"></i> 30-Day Calendar
                    </button>
                </nav>
            </div>

            <div class="p-4 bg-gray-50 rounded-2xl border border-gray-100">
                <p class="text-xs font-bold text-gray-500 uppercase mb-3">Skill Status (Updated Mar 16)</p>
                <div class="space-y-3">
                    <div>
                        <div class="flex justify-between text-xs mb-1">
                            <span>Prompt AI (AW/Video)</span>
                            <span class="text-green-600 font-bold">READY</span>
                        </div>
                        <div class="w-full bg-gray-200 h-1.5 rounded-full">
                            <div class="bg-green-500 h-1.5 rounded-full w-full"></div>
                        </div>
                    </div>
                    <div>
                        <div class="flex justify-between text-xs mb-1">
                            <span>ตัดต่อ (Mew Social)</span>
                            <span class="text-orange-500 font-bold">LEARNING</span>
                        </div>
                        <div class="w-full bg-gray-200 h-1.5 rounded-full">
                            <div class="bg-orange-400 h-1.5 rounded-full w-3/4"></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="mt-6 p-4 bg-indigo-50 rounded-2xl border border-indigo-100">
            <p class="text-xs font-semibold text-indigo-400 uppercase">Target Release</p>
            <p class="text-sm font-bold text-indigo-900 mt-1">เร็วสุด: สิ้นเดือนนี้</p>
            <p class="text-xs text-indigo-700">ช้าสุด: กลางเดือนหน้า</p>
        </div>
    </aside>

    <!-- Main Content -->
    <main class="flex-1 p-6 lg:p-10 overflow-y-auto">
        <header class="flex flex-col md:flex-row justify-between items-start md:items-center mb-8 gap-4">
            <div>
                <div class="flex items-center gap-4">
                    <h1 id="month-title" class="text-3xl font-bold text-gray-900">มีนาคม 2026 : แผนงาน</h1>
                    <select id="month-selector" onchange="changeMonth()" class="bg-white border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-indigo-500 focus:border-indigo-500 block p-2.5 shadow-sm outline-none cursor-pointer">
                        <option value="march" selected>มีนาคม 2026</option>
                        <option value="april">เมษายน 2026</option>
                        <option value="may">พฤษภาคม 2026</option>
                        <option value="June">มิถุนายน 2026</option>
                        <option value="July">กรกฎาคม 2026</option>
                    </select>
                </div>
                <div class="flex items-center gap-2 mt-1 text-gray-500">
                    <i class="fas fa-clock text-indigo-500"></i>
                    <span id="update-text">อัปเดตปัจจุบัน: วันจันทร์ที่ 16 มีนาคม</span>
                </div>
            </div>
            <div class="bg-white px-4 py-2 rounded-xl shadow-sm border border-gray-100 flex items-center gap-6 text-sm">
                <div class="flex items-center gap-2"><span class="w-3 h-3 rounded-full bg-green-500"></span> <span>Active / บทวิเคราะห์</span></div>
                <div class="flex items-center gap-2"><span class="w-3 h-3 rounded-full bg-red-500"></span> <span>Short / แผนงานวันข่าว</span></div>
            </div>
        </header>

        <!-- Calendar -->
        <div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-4 mb-8">
            <div class="calendar-grid">
                <div class="calendar-header">SUN</div>
                <div class="calendar-header">MON</div>
                <div class="calendar-header">TUE</div>
                <div class="calendar-header">WED</div>
                <div class="calendar-header">THU</div>
                <div class="calendar-header">FRI</div>
                <div class="calendar-header">SAT</div>

                <div id="calendar-body" class="contents"></div>
            </div>
        </div>

        <!-- Strategy Summary Footer -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm">
                <h3 class="font-bold text-gray-800 mb-4 flex items-center">
                    <span class="w-2 h-6 bg-red-500 rounded mr-3"></span> Weekday Content (Mon-Fri)
                </h3>
                <ul class="space-y-3 text-sm text-gray-600">
                    <li class="flex items-start gap-3">
                        <i class="fas fa-file-alt text-green-500 mt-1"></i>
                        <span><strong>บทวิเคราะห์:</strong> ทุกวันทำการ (Active)</span>
                    </li>
                    <li class="flex items-start gap-3">
                        <i class="fas fa-video text-red-500 mt-1"></i>
                        <span><strong>Short Video:</strong> ผลิตเฉพาะวันที่มี "ข่าวกล่องแดง" (Graph Replay + Realtime)</span>
                    </li>
                </ul>
            </div>
            <div class="bg-white p-6 rounded-2xl border border-gray-200 shadow-sm">
                <h3 class="font-bold text-gray-800 mb-4 flex items-center">
                    <span class="w-2 h-6 bg-green-500 rounded mr-3"></span> Weekend Content (Sat-Sun)
                </h3>
                <ul class="space-y-3 text-sm text-gray-600">
                    <li class="flex items-start gap-3">
                        <i class="fas fa-film text-gray-400 mt-1"></i>
                        <span><strong>วันเสาร์:</strong> Recap ตลาดสัปดาห์ที่ผ่านมา (Pending)</span>
                    </li>
                    <li class="flex items-start gap-3">
                        <i class="fas fa-microphone-lines text-green-600 mt-1"></i>
                        <span class="text-green-700 font-semibold"><strong>วันอาทิตย์:</strong> Podcast รายสัปดาห์ (Active)</span>
                    </li>
                </ul>
            </div>
        </div>
    </main>
</div>

<script>
    const CONFIG = {
        march: {
            title: "มีนาคม 2026",
            update: "อัปเดตปัจจุบัน: วันจันทร์ที่ 16 มีนาคม",
            days: 31,
            startDay: 0, // Sunday
            currentDay: 16,
            newsDays: [2, 4, 5, 6, 11, 12, 13, 18, 19, 24, 26, 31]
        },
        april: {
            title: "เมษายน 2026",
            update: "แผนงานล่วงหน้า: เดือนเมษายน",
            days: 30,
            startDay: 3, // Wednesday
            currentDay: 0,
            newsDays: [1, 2, 3, 9, 10, 14, 16, 23, 30]
        },
        may: {
            title: "พฤษภาคม 2026",
            update: "แผนงานล่วงหน้า: เดือนพฤษภาคม",
            days: 31,
            startDay: 5, // May 1 2026 = Friday
            currentDay: 0,
            newsDays: []
        },
        June: {
            title: "มิถุนายน 2026",
            update: "แผนงานล่วงหน้า: เดือนมิถุนายน",
            days: 30,
            startDay: 5, // June 1 2026 = Monday
            currentDay: 0,
            newsDays: []
        },
        July: {
            title: "กรกฎาคม 2026",
            update: "แผนงานล่วงหน้า: เดือนมิถุนายน",
            days: 31,
            startDay: 5, // July 1 2026 = Wednesday
            currentDay: 0,
            newsDays: []
        }
    

    
    };

    const events = {
       march: {
        16: "Content จากห้างทอง",
        },
       april: {
     //    8: "Content จากห้างทอง",
     //   15: "Content จากห้างทอง"
    
       
    },
       may: {
     //    4: "Content จากห้างทอง",
     //   11: "Content จากห้างทอง"
    
       
    },

};

    let selectedMonth = 'march';

    function changeMonth() {
        selectedMonth = document.getElementById('month-selector').value;
        renderCalendar();
    }

    function renderCalendar() {
        const data = CONFIG[selectedMonth];
        const body = document.getElementById('calendar-body');
        const monthTitle = document.getElementById('month-title');
        const updateText = document.getElementById('update-text');
        
        body.innerHTML = '';
        monthTitle.innerText = data.title + " : แผนงาน";
        updateText.innerText = data.update;

        // Empty slots
        for (let s = 0; s < data.startDay; s++) {
            const emptyDiv = document.createElement('div');
            emptyDiv.className = 'calendar-day bg-gray-50 border-r border-b border-gray-100 opacity-20';
            body.appendChild(emptyDiv);
        }

        for (let i = 1; i <= data.days; i++) {
            const dayDiv = document.createElement('div');
            dayDiv.className = 'calendar-day border-r border-b border-gray-100';
            
            if (selectedMonth === 'march' && i < data.currentDay) {
                dayDiv.classList.add('inactive-day');
            }
            
            const dayNum = document.createElement('span');
            dayNum.className = 'text-sm font-bold ' + 
                (selectedMonth === 'march' && i === data.currentDay ? 'bg-indigo-600 text-white w-6 h-6 flex items-center justify-center rounded-full shadow-lg border-2 border-indigo-200' : 'text-gray-400');
            dayNum.innerText = i;
            dayDiv.appendChild(dayNum);

            if (selectedMonth === 'march' && i < data.currentDay) {
                body.appendChild(dayDiv);
                continue;
            }

            const dayOfWeek = ((i + data.startDay - 1) % 7) + 1;

            // Weekday Logic
            if (dayOfWeek >= 2 && dayOfWeek <= 6) {
                // บทวิเคราะห์
                const cText = document.createElement('span');
                cText.className = 'event-active';
                cText.innerHTML = '<i class="fas fa-file-lines"></i> บทวิเคราะห์';
                dayDiv.appendChild(cText);

                // Content จากห้างทอง (เฉพาะวันที่ระบุ)
            if (events[selectedMonth] && events[selectedMonth][i]) {
                const cGold = document.createElement('span');
                cGold.className = 'event-active bg-yellow-50 text-yellow-800 border-yellow-200';
                cGold.innerHTML = '<i class="fas fa-coins text-yellow-600"></i> ' + events[selectedMonth][i];
                dayDiv.appendChild(cGold);
            }

                // News Box Logic
                if (data.newsDays.includes(i)) {
                    const label = document.createElement('div');
                    label.className = 'red-box-label';
                    label.innerText = 'ข่าวกล่องแดง';
                    dayDiv.appendChild(label);



    const cReplay = document.createElement('span');

                // March = แดงทั้งหมด
            if (selectedMonth === 'march') {
    cReplay.className = 'event-pending bg-red-100 text-red-800 border-red-200';
}
                // เดือนอื่นใช้ logic เดิม
            else if (i > 3) {
        cReplay.className = 'event-pending bg-green-100 text-green-800 border-green-200';
            } else {
        cReplay.className = 'event-pending bg-yellow-100 text-yellow-800 border-yellow-200';
            }

        cReplay.innerHTML = '<b>Short:</b> Graph Replay';
        dayDiv.appendChild(cReplay);



    const cRealtime = document.createElement('span');

                // April วันที่ 1–3 = เหลือง
            if (selectedMonth === 'april' && i <= 3) {
         cRealtime.className = 'event-pending bg-yellow-100 text-yellow-800 border-yellow-200 font-semibold';
            }
                // เดือน April (วันที่อื่น) + May + June = เขียว
            else if (selectedMonth === 'april' || selectedMonth === 'may' || selectedMonth === 'june') {
        cRealtime.className = 'event-pending bg-green-100 text-green-800 border-green-200 font-semibold';
            }
                // March = default
            else {
        cRealtime.className = 'event-pending font-semibold';
            }

            cRealtime.innerHTML = '<i class="fas fa-bolt"></i> Realtime (หลังข่าว 30 นาที)';
            dayDiv.appendChild(cRealtime);
                }
            }

            // Weekend Logic
            if (dayOfWeek === 7) {
                const cLong = document.createElement('span');
                cLong.className = 'event-pending opacity-60 mt-2';
                cLong.innerHTML = '<i class="fas fa-film"></i> Recap ตลาดสัปดาห์ที่ผ่านมา';
                dayDiv.appendChild(cLong);
            }

            if (dayOfWeek === 1) {
                const cPod = document.createElement('span');
                cPod.className = 'event-active shadow-sm mt-2';
                cPod.innerHTML = '<i class="fas fa-microphone-lines"></i> Podcast รายสัปดาห์';
                dayDiv.appendChild(cPod);
            }

            body.appendChild(dayDiv);
        }
    }

    window.onload = renderCalendar;
</script>

</body>
</html>
