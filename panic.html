<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PANIC BUTTON - DAMKAR KAB. BEKASI</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap');
        body { 
            font-family: 'Inter', sans-serif; 
            background-color: #f0f4f8; 
        }
        .pleton-1 { background-color: #fef2f2; color: #b91c1c; border-left: 4px solid #ef4444; }
        .pleton-2 { background-color: #eff6ff; color: #1d4ed8; border-left: 4px solid #3b82f6; }
        .pleton-3 { background-color: #f0fdf4; color: #15803d; border-left: 4px solid #22c55e; }

        @media print {
            body * { visibility: hidden; }
            #printableArea, #printableArea * { visibility: visible; }
            #printableArea { position: absolute; left: 0; top: 0; width: 100%; padding: 0; }
            .no-print { display: none !important; }
        }

        /* Modal Style */
        .modal-overlay {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.7);
            z-index: 999;
            align-items: center;
            justify-content: center;
            padding: 1rem;
        }
    </style>
</head>
<body class="p-4 md:p-8 flex flex-col min-h-screen">

    <div id="photoReminderModal" class="modal-overlay">
        <div class="bg-white rounded-2xl p-6 max-w-sm w-full shadow-2xl text-center">
            <div class="w-16 h-16 bg-yellow-100 text-yellow-600 rounded-full flex items-center justify-center mx-auto mb-4">
                <i class="fas fa-camera text-2xl"></i>
            </div>
            <h3 class="text-lg font-bold text-gray-800 mb-2">Laporan Terkirim!</h3>
            <p class="text-sm text-gray-600 mb-6">Mohon <span class="font-bold text-red-600">Lampirkan Foto Kejadian</span> di chat WhatsApp agar petugas dapat merespon lebih cepat.</p>
            <button onclick="closeModal()" class="w-full bg-red-700 text-white font-bold py-3 rounded-xl hover:bg-red-800 transition">
                Siap, Saya Mengerti
            </button>
        </div>
    </div>

    <div class="max-w-4xl mx-auto w-full bg-white shadow-xl rounded-xl overflow-hidden mb-8 flex-grow">
        <div class="bg-red-800 p-6 text-white text-center">
            <img src="https://upload.wikimedia.org/wikipedia/id/9/9f/Logo_Damkar.png" alt="Logo Damkar" class="w-24 h-24 mb-3 object-contain mx-auto">
            <h1 class="text-2xl font-extrabold uppercase tracking-wide">Pleton Jaga</h1>
            <p class="text-red-200 text-sm mt-1">DINAS PEMADAM KEBAKARAN KABUPATEN BEKASI</p>
        </div>

        <div class="p-5 bg-red-50 border-b border-red-200 no-print">
            <h3 class="text-xl font-bold text-red-800 mb-4 flex items-center">
                <i class="fas fa-headset mr-2"></i> Panggilan Darurat (Hubungi Piket)
            </h3>
            
            <div id="dutyOfficerInfo" class="text-sm font-semibold mb-4 p-4 bg-white rounded-lg border border-red-300 shadow-inner text-center">
                Mengecek Petugas Jaga Aktif...
            </div>
            
            <div class="mb-4">
                <label class="block text-sm font-medium text-gray-700 mb-1">Jenis Kejadian / Penyelamatan (Wajib)</label>
                <input type="text" id="incidentInput" placeholder="Contoh: Kebakaran rumah, Evakuasi sarang tawon" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-red-500 outline-none">
            </div>

            <button onclick="sendWhatsApp()" class="w-full bg-red-700 hover:bg-red-800 text-white font-extrabold py-4 rounded-lg shadow-xl transition flex items-center justify-center text-lg">
                <i class="fab fa-whatsapp text-2xl mr-3"></i> LAPOR (WhatsApp)
            </button>
            <p class="text-[10px] text-gray-500 mt-2 text-center">*Sistem akan mencoba melampirkan koordinat GPS Anda secara otomatis.</p>
        </div>

        <div class="p-5 bg-white border-b border-gray-100 no-print">
            <h3 class="text-lg font-bold text-gray-800 mb-4 flex items-center">
                <i class="fas fa-phone-alt text-red-600 mr-2"></i> Call Centre & Pos Pemadam
            </h3>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
                <a href="tel:02122137870" class="flex justify-between items-center p-3 bg-gray-50 hover:bg-red-50 border border-gray-200 rounded-lg transition-colors group">
                    <span class="font-medium text-gray-700 group-hover:text-red-700 text-sm">Kantor Dinas Pemadam Kebakaran</span>
                    <div class="flex items-center text-red-600 font-bold text-sm">
                        021-22137870
                        <i class="fas fa-phone-volume ml-2 bg-red-100 p-2 rounded-full group-hover:bg-red-600 group-hover:text-white transition-colors"></i>
                    </div>
                </a>
                <a href="tel:02189077000" class="flex justify-between items-center p-3 bg-gray-50 hover:bg-red-50 border border-gray-200 rounded-lg transition-colors group">
                    <span class="font-medium text-gray-700 group-hover:text-red-700 text-sm">Pos Cikarang Utara</span>
                    <div class="flex items-center text-red-600 font-bold text-sm">
                        021-89077000
                        <i class="fas fa-phone-volume ml-2 bg-red-100 p-2 rounded-full group-hover:bg-red-600 group-hover:text-white transition-colors"></i>
                    </div>
                </a>
                <a href="tel:02189881900" class="flex justify-between items-center p-3 bg-gray-50 hover:bg-red-50 border border-gray-200 rounded-lg transition-colors group">
                    <span class="font-medium text-gray-700 group-hover:text-red-700 text-sm">Pos Cikarang Selatan</span>
                    <div class="flex items-center text-red-600 font-bold text-sm">
                        021-89881900
                        <i class="fas fa-phone-volume ml-2 bg-red-100 p-2 rounded-full group-hover:bg-red-600 group-hover:text-white transition-colors"></i>
                    </div>
                </a>
                <a href="tel:02189119000" class="flex justify-between items-center p-3 bg-gray-50 hover:bg-red-50 border border-gray-200 rounded-lg transition-colors group">
                    <span class="font-medium text-gray-700 group-hover:text-red-700 text-sm">Pos Pemda Kab. Bekasi</span>
                    <div class="flex items-center text-red-600 font-bold text-sm">
                        021-89119000
                        <i class="fas fa-phone-volume ml-2 bg-red-100 p-2 rounded-full group-hover:bg-red-600 group-hover:text-white transition-colors"></i>
                    </div>
                </a>
                <a href="tel:02189239900" class="flex justify-between items-center p-3 bg-gray-50 hover:bg-red-50 border border-gray-200 rounded-lg transition-colors group">
                    <span class="font-medium text-gray-700 group-hover:text-red-700 text-sm">Pos Babelan</span>
                    <div class="flex items-center text-red-600 font-bold text-sm">
                        021-89239900
                        <i class="fas fa-phone-volume ml-2 bg-red-100 p-2 rounded-full group-hover:bg-red-600 group-hover:text-white transition-colors"></i>
                    </div>
                </a>
                <a href="tel:02189098803" class="flex justify-between items-center p-3 bg-gray-50 hover:bg-red-50 border border-gray-200 rounded-lg transition-colors group">
                    <span class="font-medium text-gray-700 group-hover:text-red-700 text-sm">Pos Serang Baru</span>
                    <div class="flex items-center text-red-600 font-bold text-sm">
                        021-89098803
                        <i class="fas fa-phone-volume ml-2 bg-red-100 p-2 rounded-full group-hover:bg-red-600 group-hover:text-white transition-colors"></i>
                    </div>
                </a>
                <a href="tel:02189097913" class="flex justify-between items-center p-3 bg-gray-50 hover:bg-red-50 border border-gray-200 rounded-lg transition-colors group">
                    <span class="font-medium text-gray-700 group-hover:text-red-700 text-sm">Pos Sukatani</span>
                    <div class="flex items-center text-red-600 font-bold text-sm">
                        021-89097913
                        <i class="fas fa-phone-volume ml-2 bg-red-100 p-2 rounded-full group-hover:bg-red-600 group-hover:text-white transition-colors"></i>
                    </div>
                </a>
                 <a href="tel:08151844113" class="flex justify-between items-center p-3 bg-gray-50 hover:bg-red-50 border border-gray-200 rounded-lg transition-colors group">
                    <span class="font-medium text-gray-700 group-hover:text-red-700 text-sm">Pos Tarumajaya</span>
                    <div class="flex items-center text-red-600 font-bold text-sm">
                        0815-1844-113
                        <i class="fas fa-phone-volume ml-2 bg-red-100 p-2 rounded-full group-hover:bg-red-600 group-hover:text-white transition-colors"></i>
                    </div>
                </a>
            </div>
            
        </div>

        <div class="p-5 border-b border-gray-100 no-print bg-gray-50">
            <div class="grid grid-cols-2 md:grid-cols-4 gap-3">
                <select id="bulanSelect" class="p-2 border border-gray-300 rounded-lg text-sm"></select>
                <select id="tahunSelect" class="p-2 border border-gray-300 rounded-lg text-sm"></select>
                <button onclick="generateSchedule()" class="bg-red-600 text-white py-2 rounded-lg text-sm hover:bg-red-700 transition">Tampilkan</button>
                <button onclick="window.print()" class="bg-gray-600 text-white py-2 rounded-lg text-sm hover:bg-gray-700 transition">Cetak</button>
            </div>
        </div>

        <div id="printableArea" class="p-5">
            <div class="text-center mb-4">
                <h2 class="text-xl font-bold text-gray-800" id="scheduleTitle">Jadwal Dinas</h2>
            </div>
            <div class="overflow-x-auto">
                <table class="min-w-full border border-gray-200">
                    <thead class="bg-gray-50">
                        <tr>
                            <th class="py-3 px-4 text-left text-xs font-bold text-gray-600 uppercase">Tanggal</th>
                            <th class="py-3 px-4 text-center text-xs font-bold text-gray-600 uppercase">Hari</th>
                            <th class="py-3 px-4 text-center text-xs font-bold text-gray-600 uppercase">Jam Dinas</th>
                            <th class="py-3 px-4 text-center text-xs font-bold text-red-700 uppercase bg-red-100">Pleton</th>
                        </tr>
                    </thead>
                    <tbody id="scheduleBody" class="bg-white divide-y"></tbody>
                </table>
            </div>
        </div>

        <div class="bg-gray-800 text-gray-300 p-6 no-print rounded-b-xl">
            <div class="flex flex-col md:flex-row justify-center items-center gap-6 mb-4">
                <a href="https://www.instagram.com/humasdisdamkar.kabbekasi" target="_blank" class="flex items-center hover:text-white transition group">
                    <div class="w-10 h-10 rounded-full bg-gray-700 group-hover:bg-pink-600 flex items-center justify-center mr-3 transition-colors">
                        <i class="fab fa-instagram text-xl"></i>
                    </div>
                    <span class="text-sm font-medium">@humasdisdamkar.kabbekasi</span>
                </a>
                
                <a href="https://www.facebook.com/humasdisdamkar.kabbekasi" target="_blank" class="flex items-center hover:text-white transition group">
                    <div class="w-10 h-10 rounded-full bg-gray-700 group-hover:bg-blue-600 flex items-center justify-center mr-3 transition-colors">
                        <i class="fab fa-facebook-f text-xl"></i>
                    </div>
                    <span class="text-sm font-medium">humasdisdamkar.kabbekasi</span>
                </a>

                <a href="https://www.disdamkar.bekasikab.go.id" target="_blank" class="flex items-center hover:text-white transition group">
                    <div class="w-10 h-10 rounded-full bg-gray-700 group-hover:bg-red-600 flex items-center justify-center mr-3 transition-colors">
                        <i class="fas fa-globe text-xl"></i>
                    </div>
                    <span class="text-sm font-medium">www.disdamkar.bekasikab.go.id</span>
                </a>
            </div>
            <div class="text-center text-xs text-gray-500 border-t border-gray-700 pt-4">
                &copy; 2026 Dinas Pemadam Kebakaran Kabupaten Bekasi.
            </div>
        </div>
        </div>

    <script>
        const anchorDateUtc = Date.UTC(2025, 11, 15);
        const pletonList = ['Pleton 1', 'Pleton 2', 'Pleton 3'];
        const pletonClasses = ['pleton-1', 'pleton-2', 'pleton-3'];
        const dayNames = ['Minggu', 'Senin', 'Selasa', 'Rabu', 'Kamis', 'Jumat', 'Sabtu'];
        const monthNames = ['Januari', 'Februari', 'Maret', 'April', 'Mei', 'Juni', 'Juli', 'Agustus', 'September', 'Oktober', 'November', 'Desember'];
        const whatsappNumbers = { 'Pleton 1': '6282110976399', 'Pleton 2': '6281310091869', 'Pleton 3': '6281389123310' };

        const positiveModulo = (n, m) => ((n % m) + m) % m;

        function updateDutyInfo() {
            const now = new Date();
            const currentHour = now.getHours();
            let dutyDate = new Date(now);
            if (currentHour < 8) dutyDate.setDate(now.getDate() - 1);

            const dutyUtc = Date.UTC(dutyDate.getFullYear(), dutyDate.getMonth(), dutyDate.getDate());
            const diffDays = Math.floor((dutyUtc - anchorDateUtc) / (1000 * 60 * 60 * 24));
            const idx = positiveModulo(diffDays, 3);
            
            document.getElementById('dutyOfficerInfo').innerHTML = `
                <div class="text-gray-600 mb-1">Petugas Jaga Aktif:</div>
                <div class="font-extrabold text-2xl p-2 rounded-lg ${pletonClasses[idx]}">${pletonList[idx]}</div>
            `;
            return { name: pletonList[idx], number: whatsappNumbers[pletonList[idx]] };
        }

        function closeModal() {
            document.getElementById('photoReminderModal').style.display = 'none';
        }

        function sendWhatsApp() {
            const inc = document.getElementById('incidentInput').value.trim();
            if (!inc) { alert('Mohon isi jenis kejadian!'); return; }

            const duty = updateDutyInfo();
            let baseMsg = `*LAPOR DARURAT DAMKAR*\n\n*Pleton:* ${duty.name}\n*Jenis:* ${inc}`;

            setTimeout(() => {
                document.getElementById('photoReminderModal').style.display = 'flex';
            }, 1000);

            if (navigator.geolocation) {
                navigator.geolocation.getCurrentPosition(
                    (pos) => {
                        const mapsLink = `http://maps.google.com/maps?q=${pos.coords.latitude},${pos.coords.longitude}`;
                        const finalMsg = `${baseMsg}\n*Lokasi (GPS):* ${mapsLink}\n\n_Mohon segera ditindaklanjuti. Foto kejadian akan dilampirkan setelah pesan ini._`;
                        window.open(`https://wa.me/${duty.number}?text=${encodeURIComponent(finalMsg)}`, '_blank');
                    },
                    () => {
                        const finalMsg = `${baseMsg}\n\n_Catatan: Lokasi GPS tidak aktif. Foto kejadian akan dilampirkan setelah pesan ini._`;
                        window.open(`https://wa.me/${duty.number}?text=${encodeURIComponent(finalMsg)}`, '_blank');
                    }
                );
            } else {
                window.open(`https://wa.me/${duty.number}?text=${encodeURIComponent(baseMsg)}`, '_blank');
            }
        }

        function generateSchedule() {
            const m = parseInt(document.getElementById('bulanSelect').value);
            const y = parseInt(document.getElementById('tahunSelect').value);
            const tbody = document.getElementById('scheduleBody');
            document.getElementById('scheduleTitle').innerText = `Jadwal Dinas - ${monthNames[m]} ${y}`;
            tbody.innerHTML = '';

            const daysInMonth = new Date(y, m + 1, 0).getDate();
            for (let d = 1; d <= daysInMonth; d++) {
                const curUtc = Date.UTC(y, m, d);
                const diff = Math.floor((curUtc - anchorDateUtc) / (1000 * 60 * 60 * 24));
                const idx = positiveModulo(diff, 3);
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td class="py-3 px-4 text-sm font-medium">${d} ${monthNames[m].substring(0,3)}</td>
                    <td class="py-3 px-4 text-center text-sm">${dayNames[new Date(y,m,d).getDay()]}</td>
                    <td class="py-3 px-4 text-center text-[10px] text-gray-500">08:00 - 08:00</td>
                    <td class="py-3 px-4 text-center text-sm font-bold ${pletonClasses[idx]}">${pletonList[idx]}</td>
                `;
                tbody.appendChild(tr);
            }
        }

        window.onload = () => {
            const mSel = document.getElementById('bulanSelect');
            const ySel = document.getElementById('tahunSelect');
            monthNames.forEach((n, i) => mSel.add(new Option(n, i)));
            for (let y = 2025; y <= 2027; y++) ySel.add(new Option(y, y));
            mSel.value = new Date().getMonth();
            ySel.value = new Date().getFullYear();
            updateDutyInfo();
            generateSchedule();
        };
    </script>
</body>
</html>
