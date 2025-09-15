<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu 'Proses Stokastik'?", "id": "Proses Yang Memiliki Unsur Keacakan." },
  { "en": "Apa Itu 'Proses Acak'?", "id": "Sinonim Dari Proses Stokastik." },
  { "en": "Apa Itu 'Proses Gaussian'?", "id": "Proses Acak Dengan Distribusi Normal." },
  { "en": "Apa Itu 'Proses Markov'?", "id": "Proses Acak Tanpa Memori Masa Lalu." },
  { "en": "Apa Itu 'Proses Ergodik'?", "id": "Proses Di Mana Rata-Rata Waktu Sama." },
  { "en": "Apa Itu 'Proses Stasioner'?", "id": "Proses Dengan Statistik Konstan Seiring Waktu." },
  { "en": "Apa Itu 'Proses Wiener'?", "id": "Model Matematis Untuk Gerak Brown." },
  { "en": "Apa Itu 'Proses Poisson'?", "id": "Proses Penghitungan Peristiwa Acak Independen." },
  { "en": "Apa Itu 'Proses Bernoulli'?", "id": "Urutan Percobaan Biner Independen Dan Identik." },
  { "en": "Apa Itu 'Proses White Noise'?", "id": "Sinyal Acak Dengan Spektrum Daya Datar." },
  { "en": "Apa Itu 'Proses Sampling'?", "id": "Mengubah Sinyal Kontinu Menjadi Sinyal Diskrit." },
  { "en": "Apa Itu 'Proses Kuantisasi'?", "id": "Memetakan Nilai Sampel Ke Level Terbatas." },
  { "en": "Apa Itu 'Proses Modulasi'?", "id": "Menumpangkan Sinyal Informasi Ke Gelombang Pembawa." },
  { "en": "Apa Itu 'Proses Demodulasi'?", "id": "Memisahkan Sinyal Informasi Dari Gelombang Pembawa." },
  { "en": "Apa Itu 'Proses Encoding'?", "id": "Mengubah Data Menjadi Format Tertentu." },
  { "en": "Apa Itu 'Proses Decoding'?", "id": "Mengembalikan Data Dari Format Ter-encode." },
  { "en": "Apa Itu 'Proses Multiplexing'?", "id": "Menggabungkan Beberapa Sinyal Menjadi Satu Saluran." },
  { "en": "Apa Itu 'Proses Demultiplexing'?", "id": "Memisahkan Sinyal Gabungan Kembali." },
  { "en": "Apa Itu 'Proses Konvolusi'?", "id": "Operasi Matematis Untuk Output Sistem Lti." },
  { "en": "Apa Itu 'Proses Korelasi'?", "id": "Mengukur Kemiripan Antara Dua Sinyal." },
  { "en": "Apa Itu 'Proses Autokorelasi'?", "id": "Korelasi Sinyal Dengan Dirinya Sendiri." },
  { "en": "Apa Itu 'Proses Cross-Correlation'?", "id": "Korelasi Antara Dua Sinyal Yang Berbeda." },
  { "en": "Apa Itu 'Proses Filtering'?", "id": "Memodifikasi Atau Menghilangkan Komponen Frekuensi." },
  { "en": "Apa Itu 'Proses Ekualisasi'?", "id": "Mengkompensasi Distorsi Kanal Komunikasi." },
  { "en": "Apa Itu 'Proses Channel Coding'?", "id": "Menambahkan Redundansi Untuk Deteksi Kesalahan." },
  { "en": "Apa Itu 'Proses Source Coding'?", "id": "Menghilangkan Redundansi Untuk Kompresi Data." },
  { "en": "Apa Itu 'Proses Spreading'?", "id": "Menyebarkan Sinyal Ke Bandwidth Yang Lebar." },
  { "en": "Apa Itu 'Proses Despreading'?", "id": "Mengembalikan Sinyal Yang Tersebar Ke Bandwidth Asli." },
  { "en": "Apa Itu 'Proses Feedback'?", "id": "Menggunakan Output Untuk Mempengaruhi Input Sistem." },
  { "en": "Apa Itu 'Proses Feedforward'?", "id": "Mengantisipasi Gangguan Sebelum Mempengaruhi Output." },
  { "en": "Apa Itu 'Proses Estimasi'?", "id": "Memperkirakan Nilai Yang Tidak Diketahui." },
  { "en": "Apa Itu 'Proses Prediksi'?", "id": "Memperkirakan Nilai Masa Depan Suatu Sinyal." },
  { "en": "Apa Itu 'Proses Doping'?", "id": "Menambahkan Impuritas Ke Semikonduktor Murni." },
  { "en": "Apa Itu 'Proses Difusi'?", "id": "Pergerakan Partikel Dari Konsentrasi Tinggi Rendah." },
  { "en": "Apa Itu 'Proses Oksidasi'?", "id": "Membentuk Lapisan Oksida Pada Permukaan Silikon." },
  { "en": "Apa Itu 'Proses Litografi'?", "id": "Mentransfer Pola Ke Permukaan Wafer." },
  { "en": "Apa Itu 'Proses Etching'?", "id": "Menghilangkan Material Secara Selektif Dari Wafer." },
  { "en": "Apa Itu 'Proses Deposisi'?", "id": "Menambahkan Lapisan Tipis Material Ke Wafer." },
  { "en": "Apa Itu 'Proses Annealing'?", "id": "Pemanasan Untuk Memperbaiki Struktur Kristal." },
  { "en": "Apa Itu 'Proses Fabrikasi'?", "id": "Keseluruhan Proses Pembuatan Sirkuit Terpadu." },
  { "en": "Apa Itu 'Proses Pembangkitan'?", "id": "Membangkitkan Energi Listrik Dari Sumber Lain." },
  { "en": "Apa Itu 'Proses Transmisi'?", "id": "Menyalurkan Listrik Jarak Jauh Tegangan Tinggi." },
  { "en": "Apa Itu 'Proses Distribusi'?", "id": "Menyalurkan Listrik Ke Pelanggan Tegangan Rendah." },
  { "en": "Apa Itu 'Proses Sinkronisasi'?", "id": "Menyamakan Frekuensi Dan Fasa Generator." },
  { "en": "Apa Itu 'Proses Rectification'?", "id": "Mengubah Arus Bolak-Balik (Ac) Menjadi Searah (Dc)." },
  { "en": "Apa Itu 'Proses Inversi'?", "id": "Mengubah Arus Searah (Dc) Menjadi Bolak-Balik (Ac)." },
  { "en": "Apa Itu 'Proses Switching'?", "id": "Membuka Dan Menutup Rangkaian Listrik Cepat." },
  { "en": "Apa Itu 'Proses Amplifikasi'?", "id": "Meningkatkan Kekuatan Atau Amplitudo Sinyal." },
  { "en": "Apa Itu 'Proses Atenuasi'?", "id": "Melemahkan Kekuatan Atau Amplitudo Sinyal." },
  { "en": "Apa Itu 'Proses Osilasi'?", "id": "Membangkitkan Bentuk Gelombang Periodik Berulang." },
  { "en": "Apa Itu 'Proses Resonansi'?", "id": "Osilasi Besar Saat Frekuensi Paksa Sama Alami." },
  { "en": "Apa Itu 'Proses Histeresis'?", "id": "Ketergantungan Output Pada Sejarah Input Sistem." },
  { "en": "Apa Itu 'Proses Komputasi'?", "id": "Melakukan Perhitungan Menggunakan Perangkat Elektronik." },
  { "en": "Apa Itu 'Proses Adc'?", "id": "Konversi Dari Sinyal Analog Ke Digital." },
  { "en": "Apa Itu 'Proses Dac'?", "id": "Konversi Dari Sinyal Digital Ke Analog." },
  { "en": "Apa Itu 'Proses Handover'?", "id": "Perpindahan Koneksi Seluler Dari Satu Bts." },
  { "en": "Apa Itu 'Proses Roaming'?", "id": "Menggunakan Layanan Seluler Di Luar Jaringan Asal." },
  { "en": "Apa Itu 'Proses Fourier Transform'?", "id": "Menguraikan Sinyal Menjadi Komponen Frekuensinya." },
  { "en": "Apa Itu 'Proses Laplace Transform'?", "id": "Generalisasi Transformasi Fourier Untuk Analisis Sistem." },
  { "en": "Apa Itu 'Proses Z-Transform'?", "id": "Transformasi Matematis Untuk Sinyal Waktu Diskrit." },
  { "en": "Apa Itu 'Proses Deteksi'?", "id": "Mengidentifikasi Keberadaan Sinyal Dalam Derau." },
  { "en": "Apa Itu 'Proses Tracking'?", "id": "Mengikuti Perubahan Parameter Sinyal Seiring Waktu." },
  { "en": "Apa Itu 'Proses Akuisisi'?", "id": "Tahap Awal Pencarian Dan Penguncian Sinyal." },
  { "en": "Apa Itu 'Proses Interferensi'?", "id": "Superposisi Gelombang Yang Menghasilkan Pola Baru." },
  { "en": "Apa Itu 'Proses Difraksi'?", "id": "Penyebaran Gelombang Saat Melewati Celah." },
  { "en": "Apa Itu 'Proses Refleksi'?", "id": "Pemantulan Gelombang Saat Mengenai Sebuah Batas." },
  { "en": "Apa Itu 'Proses Refraksi'?", "id": "Pembelokan Gelombang Saat Melewati Medium Berbeda." },
  { "en": "Apa Itu 'Proses Propagasi'?", "id": "Perambatan Gelombang Elektromagnetik Melalui Ruang." },
  { "en": "Apa Itu 'Proses Fading'?", "id": "Fluktuasi Kekuatan Sinyal Yang Diterima." },
  { "en": "Apa Itu 'Proses Scattering'?", "id": "Hamburan Gelombang Oleh Objek Kecil." },
  { "en": "Apa Itu 'Proses Ionisasi'?", "id": "Proses Atom Mendapat Atau Kehilangan Elektron." },
  { "en": "Apa Itu 'Proses Rekombinasi'?", "id": "Elektron Dan Lubang Bergabung Kembali." },
  { "en": "Apa Itu 'Proses Avalanche Breakdown'?", "id": "Perbanyakan Pembawa Muatan Secara Eksponensial." },
  { "en": "Apa Itu 'Proses Tunneling'?", "id": "Partikel Menembus Penghalang Energi Potensial." },
  { "en": "Apa Itu 'Proses Kompresi'?", "id": "Mengurangi Ukuran Data Dengan Menghilangkan Redundansi." },
  { "en": "Apa Itu 'Proses Dekompresi'?", "id": "Mengembalikan Data Terkompresi Ke Bentuk Aslinya." },
  { "en": "Apa Itu 'Proses Enkripsi'?", "id": "Mengamankan Data Dengan Mengubahnya Menjadi Kode." },
  { "en": "Apa Itu 'Proses Dekripsi'?", "id": "Mengembalikan Data Terenkripsi Ke Bentuk Aslinya." },
  { "en": "Apa Itu 'Proses Interleaving'?", "id": "Mengubah Urutan Data Untuk Melawan Burst Error." },
  { "en": "Apa Itu 'Proses Deinterleaving'?", "id": "Mengembalikan Urutan Data Asli." },
  { "en": "Apa Itu 'Proses Jitter'?", "id": "Penyimpangan Dari Periodisitas Sinyal Yang Sebenarnya." },
  { "en": "Apa Itu 'Proses Wander'?", "id": "Jitter Frekuensi Sangat Rendah Jangka Panjang." },
  { "en": "Apa Itu 'Proses Noise Shaping'?", "id": "Memindahkan Derau Kuantisasi Ke Frekuensi Lain." },
  { "en": "Apa Itu 'Proses Dithering'?", "id": "Menambahkan Derau Untuk Mengurangi Kesalahan Kuantisasi." },
  { "en": "Apa Itu 'Proses Pipelining'?", "id": "Memecah Proses Menjadi Tahapan Paralel." },
  { "en": "Apa Itu 'Proses Caching'?", "id": "Menyimpan Data Sementara Untuk Akses Cepat." },
  { "en": "Apa Itu 'Proses Buffering'?", "id": "Menyimpan Data Sementara Selama Transmisi." },
  { "en": "Apa Itu 'Proses Handshaking'?", "id": "Negosiasi Parameter Komunikasi Antar Perangkat." },
  { "en": "Apa Itu 'Proses Protokol'?", "id": "Kumpulan Aturan Yang Mengatur Komunikasi Data." },
  { "en": "Apa Itu 'Proses Routing'?", "id": "Menentukan Jalur Untuk Paket Data Jaringan." },
  { "en": "Apa Itu 'Proses Switching Jaringan'?", "id": "Meneruskan Paket Data Ke Tujuan Spesifik." },
  { "en": "Apa Itu 'Proses Error Correction'?", "id": "Memperbaiki Kesalahan Dalam Data Yang Diterima." },
  { "en": "Apa Itu 'Proses Error Detection'?", "id": "Mendeteksi Keberadaan Kesalahan Dalam Data." },
  { "en": "Apa Itu 'Proses Parity Check'?", "id": "Metode Sederhana Untuk Deteksi Kesalahan." },
  { "en": "Apa Itu 'Proses Crc'?", "id": "Cyclic Redundancy Check Untuk Deteksi Kesalahan." },
  { "en": "Apa Itu 'Proses Checksum'?", "id": "Metode Lain Untuk Deteksi Integritas Data." },
  { "en": "Apa Itu 'Proses Wide-Sense Stationary'?", "id": "Proses Dengan Mean Dan Autokorelasi Konstan." },
  { "en": "Apa Itu 'Proses Cyclostationary'?", "id": "Proses Dengan Statistik Periodik Seiring Waktu." },
  { "en": "Apa Itu 'Proses Martingale'?", "id": "Model Stokastik Untuk Permainan Yang Adil." },
  { "en": "Apa Itu 'Proses Lévy'?", "id": "Proses Stokastik Dengan Kenaikan Independen Stasioner." },
  { "en": "Apa Itu 'Proses Renewal'?", "id": "Proses Penghitungan Peristiwa Dengan Waktu Acak." },
  { "en": "Apa Itu 'Proses Kelahiran-Kematian'?", "id": "Model Markov Untuk Perubahan Populasi." },
  { "en": "Apa Itu 'Proses Telegraf Acak'?", "id": "Sinyal Biner Yang Berganti Nilai Acak." },
  { "en": "Apa Itu 'Proses Shot Noise'?", "id": "Derau Akibat Kedatangan Peristiwa Diskrit." },
  { "en": "Apa Itu 'Proses Red Noise'?", "id": "Derau Dengan Energi Lebih Di Frekuensi Rendah." },
  { "en": "Apa Itu 'Proses Blue Noise'?", "id": "Derau Dengan Energi Lebih Di Frekuensi Tinggi." },
  { "en": "Apa Itu 'Proses Windowing'?", "id": "Mengalikan Sinyal Dengan Fungsi Jendela." },
  { "en": "Apa Itu 'Proses Zero-Padding'?", "id": "Menambahkan Sampel Nol Ke Sinyal." },
  { "en": "Apa Itu 'Proses Hilbert Transform'?", "id": "Menggeser Fasa Sinyal Sebesar 90 Derajat." },
  { "en": "Apa Itu 'Proses Cepstrum'?", "id": "Transformasi Sinyal Untuk Deteksi Periodisitas." },
  { "en": "Apa Itu 'Proses Liftering'?", "id": "Filtering Dalam Domain Cepstral." },
  { "en": "Apa Itu 'Proses Adaptive Filtering'?", "id": "Filter Yang Koefisiennya Berubah Otomatis." },
  { "en": "Apa Itu 'Proses LMS (Least Mean Squares)'?", "id": "Algoritma Adaptif Berbasis Kuadrat Rata-Rata Terkecil." },
  { "en": "Apa Itu 'Proses RLS (Recursive Least Squares)'?", "id": "Algoritma Adaptif Kuadrat Terkecil Rekursif." },
  { "en": "Apa Itu 'Proses PSK (Phase-Shift Keying)'?", "id": "Modulasi Dengan Mengubah Fasa Sinyal Pembawa." },
  { "en": "Apa Itu 'Proses FSK (Frequency-Shift Keying)'?", "id": "Modulasi Dengan Mengubah Frekuensi Sinyal Pembawa." },
  { "en": "Apa Itu 'Proses ASK (Amplitude-Shift Keying)'?", "id": "Modulasi Dengan Mengubah Amplitudo Sinyal Pembawa." },
  { "en": "Apa Itu 'Proses QAM (Quadrature Amplitude Modulation)'?", "id": "Modulasi Menggunakan Amplitudo Dan Fasa." },
  { "en": "Apa Itu 'Proses OFDM (Orthogonal Frequency-Division Multiplexing)'?", "id": "Modulasi Menggunakan Banyak Sub-Carrier Ortogonal." },
  { "en": "Apa Itu 'Proses Carrier Recovery'?", "id": "Mengekstrak Frekuensi Pembawa Di Penerima." },
  { "en": "Apa Itu 'Proses Timing Recovery'?", "id": "Mengekstrak Informasi Waktu Sinyal." },
  { "en": "Apa Itu 'Proses Entropy Calculation'?", "id": "Mengukur Ketidakpastian Informasi Suatu Sumber." },
  { "en": "Apa Itu 'Proses Mutual Information'?", "id": "Mengukur Informasi Bersama Antara Dua Variabel." },
  { "en": "Apa Itu 'Proses Channel Capacity'?", "id": "Laju Data Maksimum Melalui Sebuah Kanal." },
  { "en": "Apa Itu 'Proses State Observation'?", "id": "Memperkirakan Keadaan Internal Sistem." },
  { "en": "Apa Itu 'Proses System Identification'?", "id": "Membuat Model Matematis Dari Data Sistem." },
  { "en": "Apa Itu 'Proses Pole Placement'?", "id": "Menempatkan Pole Sistem Untuk Respon Diinginkan." },
  { "en": "Apa Itu 'Proses Edge Detection'?", "id": "Mengidentifikasi Batas Objek Dalam Gambar." },
  { "en": "Apa Itu 'Proses Segmentasi'?", "id": "Membagi Gambar Menjadi Beberapa Wilayah." },
  { "en": "Apa Itu 'Proses Feature Extraction'?", "id": "Mengekstrak Informasi Khas Dari Sinyal." },
  { "en": "Apa Itu 'Proses DCT (Discrete Cosine Transform)'?", "id": "Transformasi Kosinus Diskrit Untuk Kompresi." },
  { "en": "Apa Itu 'Proses Motion Estimation'?", "id": "Memperkirakan Gerakan Antara Frame Video." },
  { "en": "Apa Itu 'Proses Ion Implantation'?", "id": "Menembakkan Ion Ke Wafer Untuk Doping." },
  { "en": "Apa Itu 'Proses CVD (Chemical Vapor Deposition)'?", "id": "Deposisi Uap Kimia Untuk Lapisan Tipis." },
  { "en": "Apa Itu 'Proses PVD (Physical Vapor Deposition)'?", "id": "Deposisi Uap Fisik Untuk Lapisan Tipis." },
  { "en": "Apa Itu 'Proses CMP (Chemical-Mechanical Polishing)'?", "id": "Pemolesan Kimia-Mekanis Untuk Meratakan Wafer." },
  { "en": "Apa Itu 'Proses Impedance Matching'?", "id": "Menyesuaikan Impedansi Untuk Transfer Daya Maksimal." },
  { "en": "Apa Itu 'Proses Power Combining'?", "id": "Menggabungkan Daya Dari Beberapa Sumber." },
  { "en": "Apa Itu 'Proses Power Dividing'?", "id": "Membagi Daya Ke Beberapa Beban." },
  { "en": "Apa Itu 'Proses Frequency Synthesis'?", "id": "Membangkitkan Berbagai Frekuensi Dari Satu Referensi." },
  { "en": "Apa Itu 'Proses Mixing'?", "id": "Mengalikan Dua Sinyal Untuk Menggeser Frekuensi." },
  { "en": "Apa Itu 'Proses Downconversion'?", "id": "Mengubah Sinyal Frekuensi Tinggi Ke Rendah." },
  { "en": "Apa Itu 'Proses Upconversion'?", "id": "Mengubah Sinyal Frekuensi Rendah Ke Tinggi." },
  { "en": "Apa Itu 'Proses Homodyne Reception'?", "id": "Penerimaan Sinyal Dengan Lo Frekuensi Sama." },
  { "en": "Apa Itu 'Proses Heterodyne Reception'?", "id": "Penerimaan Sinyal Dengan Frekuensi Antara (If)." },
  { "en": "Apa Itu 'Proses Image Rejection'?", "id": "Menekan Frekuensi Bayangan Dalam Penerima." },
  { "en": "Apa Itu 'Proses Galvanisasi'?", "id": "Melapisi Logam Dengan Lapisan Pelindung." },
  { "en": "Apa Itu 'Proses Anodizing'?", "id": "Proses Oksidasi Elektrolitik Permukaan Logam." },
  { "en": "Apa Itu 'Proses Electroplating'?", "id": "Melapisi Objek Dengan Logam Menggunakan Listrik." },
  { "en": "Apa Itu 'Proses Elektrolisis'?", "id": "Menguraikan Senyawa Kimia Dengan Arus Listrik." },
  { "en": "Apa Itu 'Proses Dielectric Breakdown'?", "id": "Kegagalan Isulator Akibat Medan Listrik Kuat." },
  { "en": "Apa Itu 'Proses Corona Discharge'?", "id": "Pelepasan Listrik Akibat Ionisasi Fluida." },
  { "en": "Apa Itu 'Proses Arc Flash'?", "id": "Ledakan Listrik Berbahaya Suhu Sangat Tinggi." },
  { "en": "Apa Itu 'Proses Load Shedding'?", "id": "Pemadaman Listrik Terencana Untuk Mencegah Kegagalan." },
  { "en": "Apa Itu 'Proses Black Start'?", "id": "Memulihkan Jaringan Listrik Tanpa Daya Eksternal." },
  { "en": "Apa Itu 'Proses Islanding'?", "id": "Kondisi Generator Terdistribusi Tetap Menyala." },
  { "en": "Apa Itu 'Proses Grounding'?", "id": "Menghubungkan Sirkuit Listrik Ke Bumi." },
  { "en": "Apa Itu 'Proses Shielding'?", "id": "Melindungi Komponen Dari Interferensi Elektromagnetik." },
  { "en": "Apa Itu 'Proses Thermionic Emission'?", "id": "Emisi Elektron Dari Permukaan Yang Dipanaskan." },
  { "en": "Apa Itu 'Proses Photoelectric Effect'?", "id": "Emisi Elektron Akibat Paparan Cahaya." },
  { "en": "Apa Itu 'Proses Seebeck Effect'?", "id": "Menghasilkan Tegangan Akibat Perbedaan Suhu." },
  { "en": "Apa Itu 'Proses Peltier Effect'?", "id": "Menciptakan Perbedaan Suhu Akibat Arus Listrik." },
  { "en": "Apa Itu 'Proses Superkonduktivitas'?", "id": "Fenomena Resistansi Listrik Nol." },
  { "en": "Apa Itu 'Proses Hall Effect'?", "id": "Menghasilkan Tegangan Melintasi Konduktor." },
  { "en": "Apa Itu 'Proses Skin Effect'?", "id": "Kecenderungan Arus Ac Mengalir Di Permukaan." },
  { "en": "Apa Itu 'Proses Proximity Effect'?", "id": "Arus Terdistribusi Ulang Akibat Konduktor Dekat." },
  { "en": "Apa Itu 'Proses Latching'?", "id": "Kondisi Thyristor Tetap Menyala." },
  { "en": "Apa Itu 'Proses Clamping'?", "id": "Membatasi Tegangan Sinyal Ke Level Tertentu." },
  { "en": "Apa Itu 'Proses Clipping'?", "id": "Memotong Bagian Sinyal Di Atas Level." },
  { "en": "Apa Itu 'Proses Rectifying'?", "id": "Istilah Lain Untuk Proses Penyearahan." },
  { "en": "Apa Itu 'Proses Slicing'?", "id": "Membandingkan Sinyal Dengan Level Ambang Batas." },
  { "en": "Apa Itu 'Proses Thresholding'?", "id": "Mengubah Gambar Grayscale Menjadi Biner." },
  { "en": "Apa Itu 'Proses Dilation'?", "id": "Operasi Morfologi Untuk Memperbesar Objek." },
  { "en": "Apa Itu 'Proses Erosion'?", "id": "Operasi Morfologi Untuk Mengecilkan Objek." },
  { "en": "Apa Itu 'Proses Opening'?", "id": "Erosi Diikuti Dilasi Untuk Menghilangkan Derau." },
  { "en": "Apa Itu 'Proses Closing'?", "id": "Dilasi Diikuti Erosi Untuk Menutup Lubang." },
  { "en": "Apa Itu 'Proses Skeletonization'?", "id": "Mengurangi Objek Menjadi Representasi Kerangka." },
  { "en": "Apa Itu 'Proses Conduction'?", "id": "Transfer Panas Atau Listrik Melalui Kontak." },
  { "en": "Apa Itu 'Proses Convection'?", "id": "Transfer Panas Melalui Pergerakan Fluida." },
  { "en": "Apa Itu 'Proses Radiation'?", "id": "Transfer Panas Melalui Gelombang Elektromagnetik." },
  { "en": "Apa Itu 'Proses Debouncing'?", "id": "Menghilangkan Sinyal Palsu Dari Saklar Mekanis." },
  { "en": "Apa Itu 'Proses Polling'?", "id": "Memeriksa Status Perangkat Secara Berkala." },
  { "en": "Apa Itu 'Proses Interrupt'?", "id": "Sinyal Yang Menghentikan Prosesor Untuk Tugas." },
  { "en": "Apa Itu 'Proses DMA (Direct Memory Access)'?", "id": "Akses Memori Langsung, Transfer Data Cepat." },
  { "en": "Apa Itu 'Proses Booting'?", "id": "Proses Memulai Sistem Komputer." },
  { "en": "Apa Itu 'Proses Compilation'?", "id": "Mengubah Kode Sumber Menjadi Kode Mesin." },
  { "en": "Apa Itu 'Proses Interpretation'?", "id": "Mengeksekusi Kode Sumber Baris Per Baris." },
  { "en": "Apa Itu 'Proses Linking'?", "id": "Menggabungkan File Objek Menjadi File Eksekusi." },
  { "en": "Apa Itu 'Proses Loading'?", "id": "Memuat Program Ke Memori Untuk Eksekusi." },
  { "en": "Apa Itu 'Proses Debugging'?", "id": "Menemukan Dan Memperbaiki Kesalahan Dalam Kode." },
  { "en": "Apa Itu 'Proses Profiling'?", "id": "Menganalisis Kinerja Waktu Dan Memori Program." },
  { "en": "Apa Itu 'Proses FDMA (Frequency-Division Multiple Access)'?", "id": "Akses Jamak Dengan Membagi Frekuensi." },
  { "en": "Apa Itu 'Proses TDMA (Time-Division Multiple Access)'?", "id": "Akses Jamak Dengan Membagi Waktu." },
  { "en": "Apa Itu 'Proses CDMA (Code-Division Multiple Access)'?", "id": "Akses Jamak Dengan Menggunakan Kode Unik." },
  { "en": "Apa Itu 'Proses SDMA (Space-Division Multiple Access)'?", "id": "Akses Jamak Dengan Memisahkan Ruang." },
  { "en": "Apa Itu 'Proses Space Diversity'?", "id": "Menggunakan Beberapa Antena Untuk Melawan Fading." },
  { "en": "Apa Itu 'Proses Frequency Diversity'?", "id": "Mengirim Sinyal Pada Frekuensi Berbeda." },
  { "en": "Apa Itu 'Proses Time Diversity'?", "id": "Mengirim Sinyal Pada Waktu Berbeda." },
  { "en": "Apa Itu 'Proses Turbo Coding'?", "id": "Skema Koreksi Kesalahan Sangat Kuat." },
  { "en": "Apa Itu 'Proses LDPC (Low-Density Parity-Check) Coding'?", "id": "Kode Koreksi Kesalahan Mendekati Batas Shannon." },
  { "en": "Apa Itu 'Proses Convolutional Coding'?", "id": "Proses Pengkodean Berkelanjutan Menggunakan Memori." },
  { "en": "Apa Itu 'Proses Viterbi Decoding'?", "id": "Algoritma Untuk Mendekode Kode Konvolusional." },
  { "en": "Apa Itu 'Proses PID (Proportional-Integral-Derivative) Control'?", "id": "Proses Kontrol Umpan Balik Tiga Term." },
  { "en": "Apa Itu 'Proses State-Space Representation'?", "id": "Model Sistem Menggunakan Variabel Keadaan." },
  { "en": "Apa Itu 'Proses Observability'?", "id": "Kemampuan Mengamati Keadaan Internal Dari Output." },
  { "en": "Apa Itu 'Proses Controllability'?", "id": "Kemampuan Mengontrol Keadaan Internal Dari Input." },
  { "en": "Apa Itu 'Proses Lyapunov Stability'?", "id": "Analisis Kestabilan Sistem Dinamis." },
  { "en": "Apa Itu 'Proses Wave Propagation'?", "id": "Proses Perambatan Gelombang Melalui Medium." },
  { "en": "Apa Itu 'Proses Antenna Radiation'?", "id": "Proses Antena Memancarkan Gelombang Elektromagnetik." },
  { "en": "Apa Itu 'Proses Polarisasi'?", "id": "Proses Orientasi Medan Listrik Gelombang." },
  { "en": "Apa Itu 'Proses Waveguide Mode'?", "id": "Pola Medan Elektromagnetik Dalam Pemandu Gelombang." },
  { "en": "Apa Itu 'Proses Maximum Likelihood Estimation'?", "id": "Estimasi Parameter Dengan Memaksimalkan Kemungkinan." },
  { "en": "Apa Itu 'Proses Bayesian Inference'?", "id": "Inferensi Statistik Berdasarkan Teorema Bayes." },
  { "en": "Apa Itu 'Proses Rayleigh Fading'?", "id": "Model Fading Tanpa Jalur Langsung." },
  { "en": "Apa Itu 'Proses Rician Fading'?", "id": "Model Fading Dengan Jalur Langsung Dominan." },
  { "en": "Apa Itu 'Proses Fetch-Decode-Execute'?", "id": "Siklus Operasi Dasar Sebuah Prosesor." },
  { "en": "Apa Itu 'Proses Instruction Pipelining'?", "id": "Memproses Beberapa Instruksi Secara Tumpang Tindih." },
  { "en": "Apa Itu 'Proses Branch Prediction'?", "id": "Memprediksi Arah Percabangan Dalam Kode." },
  { "en": "Apa Itu 'Proses Memory Management'?", "id": "Proses Mengelola Hierarki Memori Komputer." },
  { "en": "Apa Itu 'Proses Stimulated Emission'?", "id": "Emisi Foton Akibat Foton Lain." },
  { "en": "Apa Itu 'Proses Spontaneous Emission'?", "id": "Emisi Foton Secara Spontan Tanpa Rangsangan." },
  { "en": "Apa Itu 'Proses Population Inversion'?", "id": "Kondisi Untuk Terjadinya Penguatan Cahaya." },
  { "en": "Apa Itu 'Proses Quantum Tunneling'?", "id": "Partikel Menembus Penghalang Energi Klasik." },
  { "en": "Apa Itu 'Proses Path Planning'?", "id": "Menemukan Jalur Optimal Untuk Robot." },
  { "en": "Apa Itu 'Proses SLAM (Simultaneous Localization and Mapping)'?", "id": "Memetakan Lingkungan Sambil Melacak Posisi." },
  { "en": "Apa Itu 'Proses Sensor Fusion'?", "id": "Menggabungkan Data Dari Beberapa Sensor." },
  { "en": "Apa Itu 'Proses Buck Conversion'?", "id": "Proses Menurunkan Tegangan Dc Secara Efisien." },
  { "en": "Apa Itu 'Proses Boost Conversion'?", "id": "Proses Menaikkan Tegangan Dc Secara Efisien." },
  { "en": "Apa Itu 'Proses Buck-Boost Conversion'?", "id": "Proses Menaikkan Atau Menurunkan Tegangan Dc." },
  { "en": "Apa Itu 'Proses PWM (Pulse-Width Modulation)'?", "id": "Memodulasi Sinyal Dengan Mengubah Lebar Pulsa." },
  { "en": "Apa Itu 'Proses Zero-Crossing Detection'?", "id": "Mendeteksi Waktu Sinyal Melewati Nol." },
  { "en": "Apa Itu 'Proses Handoff'?", "id": "Sinonim Untuk Proses Handover Jaringan Seluler." },
  { "en": "Apa Itu 'Proses Soft Handoff'?", "id": "Handover Dengan Koneksi Ganda Sementara." },
  { "en": "Apa Itu 'Proses Hard Handoff'?", "id": "Handover Dengan Pemutusan Koneksi Lama." },
  { "en": "Apa Itu 'Proses Kalman Filtering'?", "id": "Estimasi Keadaan Sistem Dari Pengukuran Derau." },
  { "en": "Apa Itu 'Proses Particle Filtering'?", "id": "Estimasi Menggunakan Sampel Acak (Partikel)." },
  { "en": "Apa Itu 'Proses Annealing Simulado'?", "id": "Metode Optimisasi Probabilistik Metaheuristik." },
  { "en": "Apa Itu 'Proses Algoritma Genetika'?", "id": "Teknik Pencarian Terinspirasi Evolusi Biologis." },
  { "en": "Apa Itu 'Proses Jaringan Saraf'?", "id": "Model Komputasi Terinspirasi Otak Biologis." },
  { "en": "Apa Itu 'Proses Deep Learning'?", "id": "Pembelajaran Mesin Menggunakan Jaringan Saraf Dalam." },
  { "en": "Apa Itu 'Proses Backpropagation'?", "id": "Algoritma Melatih Jaringan Saraf Tiruan." },
  { "en": "Apa Itu 'Proses Forward Propagation'?", "id": "Proses Input Melewati Jaringan Saraf." },
  { "en": "Apa Itu 'Proses Soldering'?", "id": "Proses Menyambung Komponen Dengan Timah Cair." },
  { "en": "Apa Itu 'Proses Desoldering'?", "id": "Proses Melepas Komponen Yang Telah Disolder." },
  { "en": "Apa Itu 'Proses Rework'?", "id": "Proses Perbaikan Papan Sirkuit Cetak." },
  { "en": "Apa Itu 'Proses Conformal Coating'?", "id": "Melapisi Pcb Dengan Lapisan Pelindung." },
  { "en": "Apa Itu 'Proses Potting'?", "id": "Mengisi Enklosur Elektronik Dengan Senyawa." },
  { "en": "Apa Itu 'Proses Overclocking'?", "id": "Menjalankan Komponen Lebih Cepat Dari Spesifikasi." },
  { "en": "Apa Itu 'Proses Underclocking'?", "id": "Menjalankan Komponen Lebih Lambat Untuk Hemat Daya." },
  { "en": "Apa Itu 'Proses Thermal Throttling'?", "id": "Mengurangi Kecepatan Prosesor Untuk Mencegah Panas." },
  { "en": "Apa Itu 'Proses Heat Dissipation'?", "id": "Proses Membuang Panas Dari Komponen." },
  { "en": "Apa Itu 'Proses Phase Locking'?", "id": "Menyinkronkan Sinyal Osilator Dengan Referensi." },
  { "en": "Apa Itu 'Proses Frequency Hopping'?", "id": "Mengubah Frekuensi Pembawa Secara Cepat." },
  { "en": "Apa Itu 'Proses Direct Sequence Spread Spectrum'?", "id": "Menyebarkan Sinyal Menggunakan Kode Pseudo-Noise." },
  { "en": "Apa Itu 'Proses Packet Switching'?", "id": "Mengirim Data Dalam Blok Kecil (Paket)." },
  { "en": "Apa Itu 'Proses Circuit Switching'?", "id": "Membangun Jalur Khusus Untuk Komunikasi." },
  { "en": "Apa Itu 'Proses Message Switching'?", "id": "Menyimpan Dan Meneruskan Pesan Secara Keseluruhan." },
  { "en": "Apa Itu 'Proses Eye Diagram Analysis'?", "id": "Menganalisis Kualitas Sinyal Komunikasi Digital." },
  { "en": "Apa Itu 'Proses Constellation Diagram Analysis'?", "id": "Menganalisis Sinyal Modulasi Digital Kompleks." },
  { "en": "Apa Itu 'Proses Bit Error Rate Testing'?", "id": "Mengukur Tingkat Kesalahan Bit Komunikasi." },
  { "en": "Apa Itu 'Proses Fourier Analysis'?", "id": "Analisis Sinyal Menggunakan Transformasi Fourier." },
  { "en": "Apa Itu 'Proses Spectral Analysis'?", "id": "Menganalisis Konten Frekuensi Suatu Sinyal." },
  { "en": "Apa Itu 'Proses Time-Domain Analysis'?", "id": "Menganalisis Perilaku Sinyal Terhadap Waktu." },
  { "en": "Apa Itu 'Proses Frequency-Domain Analysis'?", "id": "Menganalisis Perilaku Sinyal Terhadap Frekuensi." },
  { "en": "Apa Itu 'Proses Power-Up Sequence'?", "id": "Urutan Aktivasi Sirkuit Saat Dinyalakan." },
  { "en": "Apa Itu 'Proses Brownout'?", "id": "Penurunan Tegangan Listrik Jangka Pendek." },
  { "en": "Apa Itu 'Proses Surge'?", "id": "Kenaikan Tegangan Listrik Jangka Pendek." },
  { "en": "Apa Itu 'Proses Inrush Current Limiting'?", "id": "Membatasi Arus Tinggi Saat Perangkat Dinyalakan." },
  { "en": "Apa Itu 'Proses Active Rectification'?", "id": "Penyearahan Menggunakan Transistor Bukan Dioda." },
  { "en": "Apa Itu 'Proses Snubbing'?", "id": "Melindungi Komponen Dari Lonjakan Tegangan." },
  { "en": "Apa Itu 'Proses Class-A Amplification'?", "id": "Amplifier Dengan Konduksi 360 Derajat." },
  { "en": "Apa Itu 'Proses Class-B Amplification'?", "id": "Amplifier Dengan Konduksi 180 Derajat." },
  { "en": "Apa Itu 'Proses Class-AB Amplification'?", "id": "Kompromi Antara Amplifier Kelas A Dan B." },
  { "en": "Apa Itu 'Proses Class-D Amplification'?", "id": "Amplifier Switching Yang Sangat Efisien." },
  { "en": "Apa Itu 'Proses Negative Feedback'?", "id": "Mengurangi Penguatan Untuk Meningkatkan Stabilitas." },
  { "en": "Apa Itu 'Proses Positive Feedback'?", "id": "Meningkatkan Penguatan, Dapat Menyebabkan Osilasi." },
  { "en": "Apa Itu 'Proses Oscillation Startup'?", "id": "Kondisi Awal Osilator Mulai Bekerja." },
  { "en": "Apa Itu 'Proses Biasing'?", "id": "Mengatur Titik Operasi Dc Transistor." },
  { "en": "Apa Itu 'Proses Quiescent Point (Q-Point) Setting'?", "id": "Menentukan Titik Operasi Tanpa Sinyal Input." },
  { "en": "Apa Itu 'Proses Load Line Analysis'?", "id": "Analisis Grafis Untuk Menemukan Q-Point." },
  { "en": "Apa Itu 'Proses Small-Signal Analysis'?", "id": "Menganalisis Perilaku Amplifier Untuk Sinyal Kecil." },
  { "en": "Apa Itu 'Proses Large-Signal Analysis'?", "id": "Menganalisis Perilaku Amplifier Untuk Sinyal Besar." },
  { "en": "Apa Itu 'Proses Miller Effect'?", "id": "Peningkatan Kapasitansi Input Akibat Penguatan." },
  { "en": "Apa Itu 'Proses Early Effect'?", "id": "Modulasi Lebar Basis Pada Transistor Bjt." },
  { "en": "Apa Itu 'Proses Channel-Length Modulation'?", "id": "Efek Serupa Early Effect Pada Mosfet." },
  { "en": "Apa Itu 'Proses Saturation'?", "id": "Daerah Operasi Transistor Bertindak Saklar Tertutup." },
  { "en": "Apa Itu 'Proses Cutoff'?", "id": "Daerah Operasi Transistor Bertindak Saklar Terbuka." },
  { "en": "Apa Itu 'Proses Superposisi Kuantum'?", "id": "Partikel Ada Dalam Beberapa Keadaan Sekaligus." },
  { "en": "Apa Itu 'Proses Entanglement Kuantum'?", "id": "Keterkaitan Nasib Dua Partikel Kuantum." },
  { "en": "Apa Itu 'Proses Pumping Optik'?", "id": "Mengeksitasi Elektron Laser Menggunakan Sumber Cahaya." },
  { "en": "Apa Itu 'Proses Q-Switching'?", "id": "Menghasilkan Pulsa Laser Dengan Puncak Daya Tinggi." },
  { "en": "Apa Itu 'Proses Mode Locking'?", "id": "Menghasilkan Pulsa Laser Sangat Pendek." },
  { "en": "Apa Itu 'Proses Dispersi Kromatik'?", "id": "Penyebaran Pulsa Cahaya Akibat Beda Kecepatan." },
  { "en": "Apa Itu 'Proses Atenuasi Serat Optik'?", "id": "Pelemahan Sinyal Cahaya Dalam Serat." },
  { "en": "Apa Itu 'Proses EEG (Electroencephalography)'?", "id": "Merekam Aktivitas Listrik Otak Manusia." },
  { "en": "Apa Itu 'Proses ECG (Electrocardiography)'?", "id": "Merekam Aktivitas Listrik Jantung Manusia." },
  { "en": "Apa Itu 'Proses Rekonstruksi Citra MRI'?", "id": "Membangun Gambar Dari Sinyal Resonansi Magnetik." },
  { "en": "Apa Itu 'Proses Rekonstruksi Citra CT Scan'?", "id": "Membangun Gambar Dari Proyeksi Sinar-X." },
  { "en": "Apa Itu 'Proses MBE (Molecular Beam Epitaxy)'?", "id": "Menumbuhkan Lapisan Kristal Atom Demi Atom." },
  { "en": "Apa Itu 'Proses ALD (Atomic Layer Deposition)'?", "id": "Deposisi Lapisan Sangat Tipis Presisi Tinggi." },
  { "en": "Apa Itu 'Proses Self-Assembly'?", "id": "Komponen Secara Spontan Membentuk Struktur Teratur." },
  { "en": "Apa Itu 'Proses Flanging'?", "id": "Efek Audio Dibuat Dengan Filter Comb." },
  { "en": "Apa Itu 'Proses Phasing'?", "id": "Efek Audio Dibuat Dengan Filter All-Pass." },
  { "en": "Apa Itu 'Proses Reverberasi'?", "id": "Gema Kompleks Yang Dihasilkan Oleh Pantulan." },
  { "en": "Apa Itu 'Proses Kompresi Audio'?", "id": "Mengurangi Rentang Dinamis Sinyal Audio." },
  { "en": "Apa Itu 'Proses Limiting'?", "id": "Bentuk Ekstrem Kompresi Audio." },
  { "en": "Apa Itu 'Proses Gating Audio'?", "id": "Mematikan Sinyal Di Bawah Ambang Batas." },
  { "en": "Apa Itu 'Proses Packet Fragmentation'?", "id": "Memecah Paket Data Besar Menjadi Kecil." },
  { "en": "Apa Itu 'Proses ARP (Address Resolution Protocol) Resolution'?", "id": "Memetakan Alamat Ip Ke Alamat Mac." },
  { "en": "Apa Itu 'Proses DNS (Domain Name System) Lookup'?", "id": "Menerjemahkan Nama Domain Menjadi Alamat Ip." },
  { "en": "Apa Itu 'Proses Cryptographic Handshake'?", "id": "Proses Negosiasi Koneksi Aman." },
  { "en": "Apa Itu 'Proses Garbage Collection'?", "id": "Proses Membebaskan Memori Yang Tidak Digunakan." },
  { "en": "Apa Itu 'Proses Context Switching'?", "id": "Menyimpan Dan Memulihkan Keadaan Prosesor." },
  { "en": "Apa Itu 'Proses Multitasking'?", "id": "Menjalankan Beberapa Tugas Secara Bersamaan." },
  { "en": "Apa Itu 'Proses Firmware Flashing'?", "id": "Memperbarui Perangkat Lunak Tertanam." },
  { "en": "Apa Itu 'Proses Kalibrasi'?", "id": "Menyesuaikan Instrumen Dengan Standar Akurat." },
  { "en": "Apa Itu 'Proses Karakterisasi'?", "id": "Mengukur Dan Mendokumentasikan Kinerja Perangkat." },
  { "en": "Apa Itu 'Proses Validasi'?", "id": "Memastikan Produk Memenuhi Kebutuhan Pengguna." },
  { "en": "Apa Itu 'Proses Verifikasi'?", "id": "Memastikan Produk Memenuhi Spesifikasi Desain." },
  { "en": "Apa Itu 'Proses Image Registration'?", "id": "Menyelaraskan Dua Gambar Atau Lebih." },
  { "en": "Apa Itu 'Proses Stereo Vision Matching'?", "id": "Menemukan Korespondensi Antara Dua Gambar Stereo." },
  { "en": "Apa Itu 'Proses Inverse Kinematics'?", "id": "Menghitung Sudut Sendi Lengan Robot." },
  { "en": "Apa Itu 'Proses Forward Kinematics'?", "id": "Menghitung Posisi Ujung Lengan Robot." },
  { "en": "Apa Itu 'Proses Rasterization'?", "id": "Mengubah Grafik Vektor Menjadi Piksel." },
  { "en": "Apa Itu 'Proses Ray Tracing'?", "id": "Teknik Render Grafis Realistis." },
  { "en": "Apa Itu 'Proses Shading'?", "id": "Menghitung Warna Dan Kecerahan Permukaan." },
  { "en": "Apa Itu 'Proses Texture Mapping'?", "id": "Menerapkan Gambar Tekstur Ke Permukaan 3d." },
  { "en": "Apa Itu 'Proses Anti-Aliasing'?", "id": "Menghaluskan Tepi Bergerigi Dalam Gambar." },
  { "en": "Apa Itu 'Proses Dithering Warna'?", "id": "Mensimulasikan Warna Dengan Pola Piksel." },
  { "en": "Apa Itu 'Proses Subsampling Chroma'?", "id": "Mengurangi Resolusi Warna Untuk Kompresi Video." },
  { "en": "Apa Itu 'Proses Telecine'?", "id": "Mentransfer Film Ke Format Video." },
  { "en": "Apa Itu 'Proses Inverse Telecine'?", "id": "Mengembalikan Frame Rate Film Asli." },
  { "en": "Apa Itu 'Proses Deinterlacing'?", "id": "Mengubah Video Interlaced Menjadi Progresif." },
  { "en": "Apa Itu 'Proses Noise Reduction'?", "id": "Mengurangi Derau Visual Dalam Video." },
  { "en": "Apa Itu 'Proses Color Grading'?", "id": "Mengubah Estetika Warna Video." },
  { "en": "Apa Itu 'Proses Rendering'?", "id": "Menghasilkan Gambar Final Dari Model 2d/3d." },
  { "en": "Apa Itu 'Proses Compositing'?", "id": "Menggabungkan Beberapa Elemen Visual." },
  { "en": "Apa Itu 'Proses Keying (Chroma Key)'?", "id": "Menghilangkan Latar Belakang Berwarna Solid." },
  { "en": "Apa Itu 'Proses Rotoscoping'?", "id": "Menggambar Garis Animasi Frame Demi Frame." },
  { "en": "Apa Itu 'Proses Motion Tracking'?", "id": "Melacak Gerakan Objek Dalam Video." },
  { "en": "Apa Itu 'Proses Stabilization'?", "id": "Menghilangkan Goyangan Kamera Dari Video." },
  { "en": "Apa Itu 'Proses Demultiplexing Audio/Video'?", "id": "Memisahkan Aliran Audio Dan Video." },
  { "en": "Apa Itu 'Proses Multiplexing Audio/Video'?", "id": "Menggabungkan Aliran Audio Dan Video." },
  { "en": "Apa Itu 'Proses Transcoding'?", "id": "Mengubah File Dari Satu Format Ke Format Lain." },
  { "en": "Apa Itu 'Proses Streaming'?", "id": "Mengirim Media Secara Berkelanjutan Melalui Jaringan." },
  { "en": "Apa Itu 'Proses Adaptive Bitrate Streaming'?", "id": "Menyesuaikan Kualitas Video Dengan Kecepatan Jaringan." },
  { "en": "Apa Itu 'Proses Geocoding'?", "id": "Mengubah Alamat Fisik Menjadi Koordinat Geografis." },
  { "en": "Apa Itu 'Proses Reverse Geocoding'?", "id": "Mengubah Koordinat Menjadi Alamat Fisik." },
  { "en": "Apa Itu 'Proses Triangulasi'?", "id": "Menentukan Posisi Berdasarkan Geometri Segitiga." },
  { "en": "Apa Itu 'Proses Trilaterasi'?", "id": "Menentukan Posisi Berdasarkan Pengukuran Jarak." },
  { "en": "Apa Itu 'Proses Dead Reckoning'?", "id": "Memperkirakan Posisi Berdasarkan Posisi Terakhir." },
  { "en": "Apa Itu 'Proses Load Balancing'?", "id": "Mendistribusikan Beban Kerja Ke Beberapa Server." },
  { "en": "Apa Itu 'Proses Failover'?", "id": "Proses Beralih Ke Sistem Cadangan." },
  { "en": "Apa Itu 'Proses Replication'?", "id": "Menyalin Data Ke Beberapa Lokasi." },
  { "en": "Apa Itu 'Proses Sharding'?", "id": "Membagi Database Besar Menjadi Bagian Kecil." },
  { "en": "Apa Itu 'Proses Normalisasi Database'?", "id": "Mengurangi Redundansi Data Dalam Database." },
  { "en": "Apa Itu 'Proses Denormalisasi'?", "id": "Menambahkan Redundansi Untuk Meningkatkan Kinerja." },
  { "en": "Apa Itu 'Proses Indexing'?", "id": "Membuat Indeks Untuk Mempercepat Pencarian Database." },
  { "en": "Apa Itu 'Proses Query Optimization'?", "id": "Proses Memilih Rencana Eksekusi Query Terbaik." },
  { "en": "Apa Itu 'Proses Transaction'?", "id": "Satu Unit Kerja Logis Dalam Database." },
  { "en": "Apa Itu 'Proses Commit'?", "id": "Menyimpan Perubahan Transaksi Secara Permanen." },
  { "en": "Apa Itu 'Proses Rollback'?", "id": "Membatalkan Perubahan Transaksi Yang Gagal." },
  { "en": "Apa Itu 'Proses Two-Phase Commit'?", "id": "Protokol Transaksi Terdistribusi." },
  { "en": "Apa Itu 'Proses Pick-And-Place'?", "id": "Operasi Robotik Memindahkan Komponen." },
  { "en": "Apa Itu 'Proses Surface Mount Technology (SMT)'?", "id": "Memasang Komponen Langsung Di Permukaan Pcb." },
  { "en": "Apa Itu 'Proses Through-Hole Technology (THT)'?", "id": "Memasang Komponen Melalui Lubang Pcb." },
  { "en": "Apa Itu 'Proses Wave Soldering'?", "id": "Proses Solder Otomatis Untuk Komponen Thru-Hole." },
  { "en": "Apa Itu 'Proses Reflow Soldering'?", "id": "Proses Solder Otomatis Untuk Komponen Smd." },
  { "en": "Apa Itu 'Proses Sintering'?", "id": "Memadatkan Material Bubuk Dengan Panas." },
  { "en": "Apa Itu 'Proses Lamination'?", "id": "Menggabungkan Beberapa Lapisan Menjadi Satu." },
  { "en": "Apa Itu 'Proses Curing'?", "id": "Proses Pengerasan Material Melalui Pemanasan." },
  { "en": "Apa Itu 'Proses Outgassing'?", "id": "Pelepasan Gas Terperangkap Dari Suatu Material." },
  { "en": "Apa Itu 'Proses Superheterodyne'?", "id": "Arsitektur Penerima Radio Dengan Frekuensi Antara." },
  { "en": "Apa Itu 'Proses Direct Conversion'?", "id": "Arsitektur Penerima Radio Tanpa Frekuensi Antara." },
  { "en": "Apa Itu 'Proses Intermodulation'?", "id": "Pencampuran Sinyal Yang Menghasilkan Produk Palsu." },
  { "en": "Apa Itu 'Proses Desensitization'?", "id": "Penurunan Sensitivitas Penerima Akibat Sinyal Kuat." },
  { "en": "Apa Itu 'Proses Blocking'?", "id": "Sinyal Kuat Mengganggu Penerimaan Sinyal Lemah." },
  { "en": "Apa Itu 'Proses Cross-Modulation'?", "id": "Transfer Modulasi Dari Sinyal Kuat." },
  { "en": "Apa Itu 'Proses Spurious Emission'?", "id": "Emisi Yang Tidak Diinginkan Di Luar Bandwidth." },
  { "en": "Apa Itu 'Proses Phase Noise'?", "id": "Fluktuasi Acak Fasa Sinyal Osilator." },
  { "en": "Apa Itu 'Proses Jitter Cleaning'?", "id": "Mengurangi Jitter Dari Sinyal Clock." },
  { "en": "Apa Itu 'Proses De-Emphasis'?", "id": "Mengembalikan Respon Frekuensi Sinyal Fm." },
  { "en": "Apa Itu 'Proses Pre-Emphasis'?", "id": "Meningkatkan Frekuensi Tinggi Sebelum Modulasi Fm." },
  { "en": "Apa Itu 'Proses Yield Analysis'?", "id": "Menganalisis Persentase Keberhasilan Produksi Chip." },
  { "en": "Apa Itu 'Proses Statistical Process Control (SPC)'?", "id": "Memantau Dan Mengontrol Kualitas Proses Produksi." },
  { "en": "Apa Itu 'Proses Six Sigma'?", "id": "Metodologi Peningkatan Kualitas Mengurangi Cacat." },
  { "en": "Apa Itu 'Proses Failure Analysis'?", "id": "Investigasi Penyebab Kegagalan Komponen Elektronik." },
  { "en": "Apa Itu 'Proses SEM (Scanning Electron Microscope)'?", "id": "Pencitraan Resolusi Tinggi Permukaan Sampel." },
  { "en": "Apa Itu 'Proses FIB (Focused Ion Beam)'?", "id": "Pemesinan Dan Pencitraan Skala Nano." },
  { "en": "Apa Itu 'Proses Phase-Locked Loop (PLL) Lock'?", "id": "Proses Osilator Mengunci Frekuensi Referensi." },
  { "en": "Apa Itu 'Proses Capture Range'?", "id": "Rentang Frekuensi Awal Pll Dapat Mengunci." },
  { "en": "Apa Itu 'Proses Lock Range'?", "id": "Rentang Frekuensi Pll Dapat Tetap Terkunci." },
  { "en": "Apa Itu 'Proses Flash ADC'?", "id": "Konversi Analog-Digital Paralel Sangat Cepat." },
  { "en": "Apa Itu 'Proses SAR (Successive Approximation Register) ADC'?", "id": "Konversi Adc Efisien Dengan Pencarian Biner." },
  { "en": "Apa Itu 'Proses Sigma-Delta ADC'?", "id": "Konversi Adc Resolusi Tinggi Menggunakan Oversampling." },
  { "en": "Apa Itu 'Proses Radiated Emission Testing'?", "id": "Mengukur Interferensi Elektromagnetik Yang Dipancarkan." },
  { "en": "Apa Itu 'Proses Conducted Emission Testing'?", "id": "Mengukur Interferensi Yang Merambat Lewat Kabel." },
  { "en": "Apa Itu 'Proses Immunity Testing'?", "id": "Menguji Ketahanan Perangkat Terhadap Interferensi." },
  { "en": "Apa Itu 'Proses ESD (Electrostatic Discharge) Protection'?", "id": "Melindungi Sirkuit Dari Pelepasan Listrik Statis." },
  { "en": "Apa Itu 'Proses De-embedding'?", "id": "Menghilangkan Efek Fixture Dari Pengukuran." },
  { "en": "Apa Itu 'Proses S-Parameter Measurement'?", "id": "Mengkarakterisasi Perangkat Rf/Microwave." },
  { "en": "Apa Itu 'Proses Time-Domain Reflectometry (TDR)'?", "id": "Mengukur Refleksi Sinyal Untuk Mencari Diskontinuitas." },
  { "en": "Apa Itu 'Proses Vector Network Analysis (VNA)'?", "id": "Menganalisis Properti Amplitudo Dan Fasa Jaringan." },
  { "en": "Apa Itu 'Proses Plasma Etching'?", "id": "Proses Etching Kering Menggunakan Gas Terionisasi." },
  { "en": "Apa Itu 'Proses Cryogenic Cooling'?", "id": "Pendinginan Komponen Ke Suhu Sangat Rendah." },
  { "en": "Apa Itu 'Proses Beamforming'?", "id": "Memfokuskan Energi Sinyal Ke Arah Tertentu." },
  { "en": "Apa Itu 'Proses Null Steering'?", "id": "Mengarahkan Nol Pola Radiasi Antena." },
  { "en": "Apa Itu 'Proses Waterfall Development'?", "id": "Model Pengembangan Perangkat Lunak Sekuensial." },
  { "en": "Apa Itu 'Proses Agile Development'?", "id": "Model Pengembangan Perangkat Lunak Iteratif." },
  { "en": "Apa Itu 'Proses V-Model Development'?", "id": "Model Pengembangan Dengan Pengujian Di Setiap Tahap." },
  { "en": "Apa Itu 'Proses Scrum'?", "id": "Kerangka Kerja Agile Untuk Manajemen Proyek." },
  { "en": "Apa Itu 'Proses Sprint'?", "id": "Siklus Pengembangan Waktu-Tetap Dalam Scrum." },
  { "en": "Apa Itu 'Proses Interferometry'?", "id": "Teknik Pengukuran Berdasarkan Interferensi Gelombang." },
  { "en": "Apa Itu 'Proses Holography'?", "id": "Merekam Dan Merekonstruksi Bidang Cahaya 3d." },
  { "en": "Apa Itu 'Proses EDFA (Erbium-Doped Fiber Amplifier)'?", "id": "Menguatkan Sinyal Optik Langsung Di Serat." },
  { "en": "Apa Itu 'Proses Fault Analysis'?", "id": "Menganalisis Efek Gangguan Pada Sistem Tenaga." },
  { "en": "Apa Itu 'Proses State Estimation (Power System)'?", "id": "Memperkirakan Keadaan Jaringan Listrik." },
  { "en": "Apa Itu 'Proses Economic Dispatch'?", "id": "Menjadwalkan Pembangkit Listrik Paling Ekonomis." },
  { "en": "Apa Itu 'Proses Automatic Generation Control (AGC)'?", "id": "Mengatur Output Generator Menjaga Kestabilan Frekuensi." },
  { "en": "Apa Itu 'Proses Dielectric Curing'?", "id": "Memanaskan Material Isulator Menggunakan Medan Rf." },
  { "en": "Apa Itu 'Proses Induction Heating'?", "id": "Memanaskan Benda Konduktif Dengan Medan Magnet." },
  { "en": "Apa Itu 'Proses Sputtering'?", "id": "Proses Deposisi Fisik Menembakkan Ion." },
  { "en": "Apa Itu 'Proses Epitaxy'?", "id": "Menumbuhkan Lapisan Kristal Di Atas Substrat." },
  { "en": "Apa Itu 'Proses MEMS (Microelectromechanical Systems) Fabrication'?", "id": "Membuat Perangkat Mekanis Mikro." },
  { "en": "Apa Itu 'Proses Bulk Micromachining'?", "id": "Etching Substrat Wafer Untuk Membuat Struktur." },
  { "en": "Apa Itu 'Proses Surface Micromachining'?", "id": "Membangun Struktur Di Atas Permukaan Wafer." },
  { "en": "Apa Itu 'Proses LIGA'?", "id": "Teknik Fabrikasi Mems Aspek Rasio Tinggi." },
  { "en": "Apa Itu 'Proses Wafer Bonding'?", "id": "Menyambungkan Dua Wafer Semikonduktor." },
  { "en": "Apa Itu 'Proses Dicing'?", "id": "Memotong Wafer Menjadi Chip Individual." },
  { "en": "Apa Itu 'Proses Die Attachment'?", "id": "Memasang Chip Ke Kemasan." },
  { "en": "Apa Itu 'Proses Wire Bonding'?", "id": "Menghubungkan Chip Ke Pin Kemasan." },
  { "en": "Apa Itu 'Proses Encapsulation'?", "id": "Melindungi Chip Dengan Material Kemasan." },
  { "en": "Apa Itu 'Proses Burn-In Testing'?", "id": "Menguji Chip Pada Suhu Tinggi." },
  { "en": "Apa Itu 'Proses Hot Carrier Injection'?", "id": "Mekanisme Degradasi Dalam Transistor Mosfet." },
  { "en": "Apa Itu 'Proses Electromigration'?", "id": "Pergerakan Ion Logam Akibat Arus Elektron." },
  { "en": "Apa Itu 'Proses Time-Dependent Dielectric Breakdown (TDDB)'?", "id": "Mekanisme Kegagalan Jangka Panjang Isulator." },
  { "en": "Apa Itu 'Proses Latch-Up'?", "id": "Korsleting Internal Dalam Sirkuit Cmos." },
  { "en": "Apa Itu 'Proses Monte Carlo Simulation'?", "id": "Simulasi Berbasis Probabilitas Menggunakan Angka Acak." },
  { "en": "Apa Itu 'Proses Finite Element Method (FEM)'?", "id": "Metode Numerik Untuk Menyelesaikan Persamaan Diferensial." },
  { "en": "Apa Itu 'Proses Finite Difference Method (FDM)'?", "id": "Metode Numerik Berbasis Aproksimasi Turunan." },
  { "en": "Apa Itu 'Proses Method of Moments (MoM)'?", "id": "Metode Numerik Untuk Masalah Elektromagnetik." },
  { "en": "Apa Itu 'Proses Spice Simulation'?", "id": "Simulasi Sirkuit Elektronik Analog." },
  { "en": "Apa Itu 'Proses Transient Analysis'?", "id": "Menganalisis Respon Sirkuit Terhadap Waktu." },
  { "en": "Apa Itu 'Proses AC Analysis'?", "id": "Menganalisis Respon Sirkuit Terhadap Frekuensi." },
  { "en": "Apa Itu 'Proses DC Analysis'?", "id": "Menganalisis Titik Operasi Sirkuit Dc." },
  { "en": "Apa Itu 'Proses Corner Analysis'?", "id": "Menganalisis Sirkuit Di Bawah Kondisi Ekstrem." },
  { "en": "Apa Itu 'Proses Layout Versus Schematic (LVS)'?", "id": "Memverifikasi Layout Fisik Sesuai Skematik." },
  { "en": "Apa Itu 'Proses Design Rule Check (DRC)'?", "id": "Memverifikasi Layout Mematuhi Aturan Manufaktur." },
  { "en": "Apa Itu 'Proses Parasitic Extraction'?", "id": "Menghitung Komponen Parasit Dari Layout." },
  { "en": "Apa Itu 'Proses Back-Annotation'?", "id": "Memperbarui Skematik Dengan Informasi Dari Layout." },
  { "en": "Apa Itu 'Proses Place and Route'?", "id": "Penempatan Dan Penjaluran Otomatis Sirkuit Digital." },
  { "en": "Apa Itu 'Proses Clock Tree Synthesis (CTS)'?", "id": "Membangun Jaringan Distribusi Clock." },
  { "en": "Apa Itu 'Proses Static Timing Analysis (STA)'?", "id": "Menganalisis Waktu Tunda Sirkuit Tanpa Simulasi." },
  { "en": "Apa Itu 'Proses Power Gating'?", "id": "Mematikan Daya Bagian Chip." },
  { "en": "Apa Itu 'Proses Clock Gating'?", "id": "Mematikan Clock Bagian Chip." },
  { "en": "Apa Itu 'Proses Dynamic Voltage and Frequency Scaling (DVFS)'?", "id": "Menyesuaikan Tegangan Dan Frekuensi." },
  { "en": "Apa Itu 'Proses Logic Synthesis'?", "id": "Mengubah Deskripsi Hardware Menjadi Rangkaian Logika." },
  { "en": "Apa Itu 'Proses Hardware Description Language (HDL)'?", "id": "Bahasa Pemrograman Untuk Mendeskripsikan Hardware." },
  { "en": "Apa Itu 'Proses Emulation'?", "id": "Meniru Perilaku Satu Sistem Dengan Sistem Lain." },
  { "en": "Apa Itu 'Proses Prototyping'?", "id": "Membuat Model Awal Suatu Produk." },
  { "en": "Apa Itu 'Proses FPGA (Field-Programmable Gate Array) Prototyping'?", "id": "Membuat Prototipe Chip Menggunakan Fpga." },
  { "en": "Apa Itu 'Proses Code Coverage Analysis'?", "id": "Mengukur Seberapa Banyak Kode Dijalankan Pengujian." },
  { "en": "Apa Itu 'Proses Formal Verification'?", "id": "Verifikasi Desain Menggunakan Metode Matematis Formal." },
  { "en": "Apa Itu 'Proses Equivalence Checking'?", "id": "Membandingkan Fungsionalitas Dua Versi Desain." },
  { "en": "Apa Itu 'Proses Test Bench Development'?", "id": "Membuat Lingkungan Untuk Menguji Desain." },
  { "en": "Apa Itu 'Proses Assertion-Based Verification'?", "id": "Verifikasi Menggunakan Properti Atau Aturan." },
  { "en": "Apa Itu 'Proses Universal Verification Methodology (UVM)'?", "id": "Standar Metodologi Verifikasi Chip." },
  { "en": "Apa Itu 'Proses Hardware-in-the-Loop (HIL) Simulation'?", "id": "Simulasi Dengan Melibatkan Komponen Hardware Nyata." },
  { "en": "Apa Itu 'Proses Software-in-the-Loop (SIL) Simulation'?", "id": "Simulasi Kode Tertanam Di Lingkungan Host." },
  { "en": "Apa Itu 'Proses Model-in-the-Loop (MIL) Simulation'?", "id": "Simulasi Model Plant Dan Kontroler." },
  { "en": "Apa Itu 'Proses Rapid Prototyping'?", "id": "Proses Cepat Membuat Versi Awal Produk." },
  { "en": "Apa Itu 'Proses Code Generation'?", "id": "Menghasilkan Kode Sumber Secara Otomatis." },
  { "en": "Apa Itu 'Proses Autoclaving'?", "id": "Proses Sterilisasi Menggunakan Uap Bertekanan Tinggi." },
  { "en": "Apa Itu 'Proses Sonication'?", "id": "Menggunakan Gelombang Suara Untuk Mengagitasi Partikel." },
  { "en": "Apa Itu 'Proses Centrifugation'?", "id": "Memisahkan Zat Berdasarkan Kepadatan." },
  { "en": "Apa Itu 'Proses Chromatography'?", "id": "Teknik Memisahkan Komponen Dalam Campuran." },
  { "en": "Apa Itu 'Proses Electrophoresis'?", "id": "Memisahkan Molekul Berdasarkan Muatan Dan Ukuran." },
  { "en": "Apa Itu 'Proses Spectrometry'?", "id": "Mengukur Spektrum Interaksi Materi Dan Energi." },
  { "en": "Apa Itu 'Proses Acoustic Impedance Matching'?", "id": "Menyesuaikan Impedansi Akustik Untuk Transfer Energi." },
  { "en": "Apa Itu 'Proses Sonar Pinging'?", "id": "Mengirim Pulsa Suara Dan Menganalisis Gema." },
  { "en": "Apa Itu 'Proses Ultrasonic Imaging'?", "id": "Menciptakan Gambar Menggunakan Gelombang Suara Frekuensi Tinggi." },
  { "en": "Apa Itu 'Proses Doppler Ultrasound'?", "id": "Mengukur Kecepatan Aliran Darah Dengan Efek Doppler." },
  { "en": "Apa Itu 'Proses Key Exchange'?", "id": "Proses Aman Bertukar Kunci Kriptografi." },
  { "en": "Apa Itu 'Proses Digital Signature Generation'?", "id": "Membuat Tanda Tangan Digital Menggunakan Kunci Privat." },
  { "en": "Apa Itu 'Proses Digital Signature Verification'?", "id": "Memverifikasi Tanda Tangan Menggunakan Kunci Publik." },
  { "en": "Apa Itu 'Proses Hash Function Computation'?", "id": "Menghasilkan Nilai Hash Ukuran Tetap." },
  { "en": "Apa Itu 'Proses Backpropagation Through Time (BPTT)'?", "id": "Algoritma Pelatihan Jaringan Saraf Berulang (Rnn)." },
  { "en": "Apa Itu 'Proses Reinforcement Learning Cycle'?", "id": "Siklus Agen-Aksi-Lingkungan-Reward." },
  { "en": "Apa Itu 'Proses Data Normalization'?", "id": "Menskalakan Data Ke Rentang Tertentu [0, 1]." },
  { "en": "Apa Itu 'Proses Data Standardization'?", "id": "Menskalakan Data Dengan Mean Nol Standar Deviasi Satu." },
  { "en": "Apa Itu 'Proses Visual Servoing'?", "id": "Menggunakan Umpan Balik Visual Untuk Mengontrol Robot." },
  { "en": "Apa Itu 'Proses Occupancy Grid Mapping'?", "id": "Membangun Peta Ruang Kosong Dan Terisi." },
  { "en": "Apa Itu 'Proses Trajectory Planning'?", "id": "Menghitung Jalur Gerakan Untuk Robot." },
  { "en": "Apa Itu 'Proses FDTD (Finite-Difference Time-Domain)'?", "id": "Metode Simulasi Numerik Elektromagnetik." },
  { "en": "Apa Itu 'Proses Thermography'?", "id": "Menciptakan Gambar Dari Radiasi Inframerah." },
  { "en": "Apa Itu 'Proses X-Ray Diffraction (XRD)'?", "id": "Menganalisis Struktur Kristal Material." },
  { "en": "Apa Itu 'Proses Atomic Force Microscopy (AFM)'?", "id": "Pencitraan Permukaan Resolusi Sangat Tinggi." },
  { "en": "Apa Itu 'Proses RTOS (Real-Time Operating System) Scheduling'?", "id": "Menjadwalkan Tugas Dengan Batasan Waktu Ketat." },
  { "en": "Apa Itu 'Proses Bootloader Sequence'?", "id": "Proses Inisialisasi Awal Perangkat Tertanam." },
  { "en": "Apa Itu 'Proses Interrupt Handling'?", "id": "Proses Menanggapi Sinyal Interupsi Perangkat Keras." },
  { "en": "Apa Itu 'Proses TCP (Transmission Control Protocol) Congestion Control'?", "id": "Mengatur Laju Pengiriman Data Mencegah Kemacetan." },
  { "en": "Apa Itu 'Proses DNS Caching'?", "id": "Menyimpan Hasil Dns Lookup Sementara." },
  { "en": "Apa Itu 'Proses Network Address Translation (NAT)'?", "id": "Memetakan Alamat Ip Privat Ke Publik." },
  { "en": "Apa Itu 'Proses Packet Sniffing'?", "id": "Menangkap Dan Menganalisis Lalu Lintas Jaringan." },
  { "en": "Apa Itu 'Proses Port Scanning'?", "id": "Memeriksa Port Terbuka Pada Sebuah Host." },
  { "en": "Apa Itu 'Proses Man-in-the-Middle (MITM) Attack'?", "id": "Menyadap Komunikasi Antara Dua Pihak." },
  { "en": "Apa Itu 'Proses Denial-of-Service (DoS) Attack'?", "id": "Membanjiri Server Hingga Tidak Dapat Diakses." },
  { "en": "Apa Itu 'Proses Phishing'?", "id": "Upaya Mendapatkan Informasi Sensitif Dengan Menipu." },
  { "en": "Apa Itu 'Proses Logic Bomb'?", "id": "Kode Jahat Yang Aktif Pada Kondisi Tertentu." },
  { "en": "Apa Itu 'Proses Rootkit Installation'?", "id": "Menginstal Malware Yang Menyembunyikan Keberadaannya." },
  { "en": "Apa Itu 'Proses Sandboxing'?", "id": "Menjalankan Kode Dalam Lingkungan Terisolasi." },
  { "en": "Apa Itu 'Proses Fuzzing'?", "id": "Pengujian Perangkat Lunak Dengan Input Acak." },
  { "en": "Apa Itu 'Proses Penetration Testing'?", "id": "Simulasi Serangan Cyber Untuk Mencari Kerentanan." },
  { "en": "Apa Itu 'Proses Vulnerability Scanning'?", "id": "Pemindaian Otomatis Untuk Kerentanan Yang Diketahui." },
  { "en": "Apa Itu 'Proses Intrusion Detection System (IDS)'?", "id": "Sistem Yang Mendeteksi Aktivitas Jaringan Mencurigakan." },
  { "en": "Apa Itu 'Proses Intrusion Prevention System (IPS)'?", "id": "Sistem Yang Mendeteksi Dan Memblokir Serangan." },
  { "en": "Apa Itu 'Proses Firewall Filtering'?", "id": "Menyaring Lalu Lintas Jaringan Berdasarkan Aturan." },
  { "en": "Apa Itu 'Proses Access Control'?", "id": "Membatasi Akses Ke Sumber Daya Sistem." },
  { "en": "Apa Itu 'Proses Authentication'?", "id": "Proses Memverifikasi Identitas Pengguna." },
  { "en": "Apa Itu 'Proses Authorization'?", "id": "Proses Memberikan Hak Akses Ke Pengguna." },
  { "en": "Apa Itu 'Proses Accounting (AAA)'?", "id": "Mencatat Penggunaan Sumber Daya Oleh Pengguna." },
  { "en": "Apa Itu 'Proses Single Sign-On (SSO)'?", "id": "Login Sekali Untuk Mengakses Beberapa Sistem." },
  { "en": "Apa Itu 'Proses Multi-Factor Authentication (MFA)'?", "id": "Membutuhkan Beberapa Bukti Untuk Verifikasi Identitas." },
  { "en": "Apa Itu 'Proses Biometric Authentication'?", "id": "Otentikasi Menggunakan Karakteristik Fisik." },
  { "en": "Apa Itu 'Proses Public Key Infrastructure (PKI)'?", "id": "Infrastruktur Untuk Mengelola Sertifikat Digital." },
  { "en": "Apa Itu 'Proses Certificate Authority (CA)'?", "id": "Entitas Yang Menerbitkan Sertifikat Digital." },
  { "en": "Apa Itu 'Proses Certificate Revocation'?", "id": "Membatalkan Sertifikat Digital Sebelum Kadaluwarsa." },
  { "en": "Apa Itu 'Proses Secure Hashing Algorithm (SHA)'?", "id": "Keluarga Fungsi Hash Kriptografis." },
  { "en": "Apa Itu 'Proses Advanced Encryption Standard (AES)'?", "id": "Standar Enkripsi Simetris Yang Populer." },
  { "en": "Apa Itu 'Proses Rivest-Shamir-Adleman (RSA)'?", "id": "Algoritma Enkripsi Asimetris Populer." },
  { "en": "Apa Itu 'Proses Elliptic Curve Cryptography (ECC)'?", "id": "Kriptografi Kunci Publik Berbasis Kurva Eliptik." },
  { "en": "Apa Itu 'Proses Diffie-Hellman Key Exchange'?", "id": "Metode Aman Bertukar Kunci Kriptografi." },
  { "en": "Apa Itu 'Proses Zero-Knowledge Proof'?", "id": "Membuktikan Pernyataan Tanpa Mengungkap Informasi." },
  { "en": "Apa Itu 'Proses Blockchain Transaction'?", "id": "Mencatat Transaksi Dalam Buku Besar Terdistribusi." },
  { "en": "Apa Itu 'Proses Mining (Cryptocurrency)'?", "id": "Memvalidasi Transaksi Dan Menambahkannya Ke Blockchain." },
  { "en": "Apa Itu 'Proses Consensus Algorithm'?", "id": "Proses Mencapai Kesepakatan Dalam Sistem Terdistribusi." },
  { "en": "Apa Itu 'Proses Proof-of-Work (PoW)'?", "id": "Algoritma Konsensus Yang Membutuhkan Upaya Komputasi." },
  { "en": "Apa Itu 'Proses Proof-of-Stake (PoS)'?", "id": "Algoritma Konsensus Berdasarkan Kepemilikan Koin." },
  { "en": "Apa Itu 'Proses Smart Contract Execution'?", "id": "Menjalankan Kontrak Digital Secara Otomatis." },
  { "en": "Apa Itu 'Proses Tokenization'?", "id": "Mengganti Data Sensitif Dengan Token Unik." },
  { "en": "Apa Itu 'Proses Data Anonymization'?", "id": "Menghapus Informasi Identitas Pribadi Dari Data." },
  { "en": "Apa Itu 'Proses Data Pseudonymization'?", "id": "Mengganti Pengidentifikasi Dengan Nama Samaran." },
  { "en": "Apa Itu 'Proses Data Masking'?", "id": "Menyembunyikan Data Asli Dengan Data Acak." },
  { "en": "Apa Itu 'Proses Data Leakage Prevention (DLP)'?", "id": "Mencegah Data Sensitif Keluar Jaringan." },
  { "en": "Apa Itu 'Proses Honeypot Deployment'?", "id": "Menyiapkan Sistem Umpan Untuk Menarik Penyerang." },
  { "en": "Apa Itu 'Proses Threat Intelligence Gathering'?", "id": "Mengumpulkan Informasi Tentang Ancaman Cyber." },
  { "en": "Apa Itu 'Proses Incident Response'?", "id": "Proses Menanggapi Insiden Keamanan." },
  { "en": "Apa Itu 'Proses Digital Forensics'?", "id": "Investigasi Kejahatan Digital." },
  { "en": "Apa Itu 'Proses Chain of Custody'?", "id": "Mendokumentasikan Penanganan Bukti Digital." },
  { "en": "Apa Itu 'Proses File Carving'?", "id": "Memulihkan File Dari Data Mentah." },
  { "en": "Apa Itu 'Proses Memory Forensics'?", "id": "Menganalisis Memori Ram Untuk Bukti." },
  { "en": "Apa Itu 'Proses Network Forensics'?", "id": "Menganalisis Lalu Lintas Jaringan Untuk Investigasi." },
  { "en": "Apa Itu 'Proses Steganalysis'?", "id": "Mendeteksi Pesan Tersembunyi Dalam Media." },
  { "en": "Apa Itu 'Proses Malware Analysis'?", "id": "Menganalisis Perangkat Lunak Berbahaya." },
  { "en": "Apa Itu 'Proses Reverse Engineering'?", "id": "Menganalisis Produk Untuk Memahami Cara Kerjanya." },
  { "en": "Apa Itu 'Proses Decompilation'?", "id": "Mengubah Kode Mesin Kembali Ke Kode Sumber." },
  { "en": "Apa Itu 'Proses Obfuscation'?", "id": "Membuat Kode Sulit Untuk Dipahami Manusia." },
  { "en": "Apa Itu 'Proses Code Signing'?", "id": "Menandatangani Kode Secara Digital Untuk Verifikasi." },
  { "en": "Apa Itu 'Proses Secure Boot'?", "id": "Memastikan Hanya Perangkat Lunak Terpercaya Yang Dimuat." },
  { "en": "Apa Itu 'Proses Trusted Execution Environment (TEE)'?", "id": "Lingkungan Eksekusi Aman Di Dalam Prosesor." },
  { "en": "Apa Itu 'Proses Side-Channel Attack'?", "id": "Serangan Berdasarkan Informasi Fisik Sistem." },
  { "en": "Apa Itu 'Proses Timing Attack'?", "id": "Serangan Berdasarkan Waktu Eksekusi Operasi." },
  { "en": "Apa Itu 'Proses Power Analysis Attack'?", "id": "Serangan Berdasarkan Analisis Konsumsi Daya." },
  { "en": "Apa Itu 'Proses Fault Injection Attack'?", "id": "Serangan Dengan Memasukkan Kesalahan Fisik." },
  { "en": "Apa Itu 'Proses Virtualization'?", "id": "Membuat Versi Virtual Dari Sumber Daya Komputasi." },
  { "en": "Apa Itu 'Proses Hypervisor Management'?", "id": "Mengelola Mesin Virtual (Vm)." },
  { "en": "Apa Itu 'Proses Containerization'?", "id": "Mengisolasi Aplikasi Dalam Kontainer Ringan." },
  { "en": "Apa Itu 'Proses Orchestration'?", "id": "Manajemen Otomatis Sistem Kompleks." },
  { "en": "Apa Itu 'Proses Infrastructure as Code (IaC)'?", "id": "Mengelola Infrastruktur Melalui File Konfigurasi." },
  { "en": "Apa Itu 'Proses Continuous Integration (CI)'?", "id": "Mengintegrasikan Perubahan Kode Secara Otomatis." },
  { "en": "Apa Itu 'Proses Continuous Deployment (CD)'?", "id": "Men-deploy Perubahan Kode Ke Produksi Otomatis." },
  { "en": "Apa Itu 'Proses Generasi Entropi'?", "id": "Proses Peningkatan Ketidakteraturan Dalam Sistem." },
  { "en": "Apa Itu 'Proses Keseimbangan Termal'?", "id": "Kondisi Suhu Seragam Tanpa Aliran Panas." },
  { "en": "Apa Itu 'Proses Transisi Fasa'?", "id": "Perubahan Dari Satu Wujud Materi." },
  { "en": "Apa Itu 'Proses Second-Harmonic Generation'?", "id": "Proses Optik Nonlinier Menggandakan Frekuensi Cahaya." },
  { "en": "Apa Itu 'Proses Fluoresensi'?", "id": "Emisi Cahaya Cepat Setelah Penyerapan." },
  { "en": "Apa Itu 'Proses Fosforesensi'?", "id": "Emisi Cahaya Lambat Setelah Penyerapan." },
  { "en": "Apa Itu 'Proses Optimal Control'?", "id": "Menemukan Sinyal Kontrol Terbaik Untuk Tugas." },
  { "en": "Apa Itu 'Proses Robust Control'?", "id": "Desain Kontroler Yang Tahan Terhadap Ketidakpastian." },
  { "en": "Apa Itu 'Proses Fuzzy Logic Control'?", "id": "Kontrol Berdasarkan Aturan Logika Samar." },
  { "en": "Apa Itu 'Proses Rate-Distortion Theory'?", "id": "Teori Yang Menyeimbangkan Laju Bit Kompresi." },
  { "en": "Apa Itu 'Proses Source-Channel Separation Theorem'?", "id": "Memungkinkan Desain Source Dan Channel Coding Terpisah." },
  { "en": "Apa Itu 'Proses Joint Source-Channel Coding'?", "id": "Menggabungkan Pengkodean Sumber Dan Saluran." },
  { "en": "Apa Itu 'Proses Texture Synthesis'?", "id": "Membuat Gambar Tekstur Besar Dari Sampel Kecil." },
  { "en": "Apa Itu 'Proses Volumetric Rendering'?", "id": "Visualisasi Data Tiga Dimensi." },
  { "en": "Apa Itu 'Proses Stereoscopy'?", "id": "Menciptakan Ilusi Kedalaman Dari Gambar 2d." },
  { "en": "Apa Itu 'Proses Crystal Growth'?", "id": "Proses Pembentukan Struktur Kristal." },
  { "en": "Apa Itu 'Proses Quenching'?", "id": "Pendinginan Cepat Untuk Mengunci Struktur Material." },
  { "en": "Apa Itu 'Proses Tempering'?", "id": "Memanaskan Kembali Logam Untuk Mengurangi Kerapuhan." },
  { "en": "Apa Itu 'Proses Hardware/Software Co-Design'?", "id": "Merancang Perangkat Keras Dan Lunak Bersamaan." },
  { "en": "Apa Itu 'Proses Bus Arbitration'?", "id": "Proses Mengatur Perangkat Mana Yang Menggunakan Bus." },
  { "en": "Apa Itu 'Proses PMU (Power Management Unit) Operation'?", "id": "Mengelola Konsumsi Daya Dalam Sistem." },
  { "en": "Apa Itu 'Proses Sequence Alignment'?", "id": "Menyelaraskan Urutan Dna Atau Protein." },
  { "en": "Apa Itu 'Proses Phylogenetic Tree Construction'?", "id": "Membangun Pohon Evolusi Dari Data Genetik." },
  { "en": "Apa Itu 'Proses Clock Skew'?", "id": "Perbedaan Waktu Tiba Sinyal Clock." },
  { "en": "Apa Itu 'Proses De-Skewing'?", "id": "Mengurangi Atau Menghilangkan Clock Skew." },
  { "en": "Apa Itu 'Proses Mesochronous'?", "id": "Sinyal Dengan Frekuensi Sama Tetapi Fasa Berbeda." },
  { "en": "Apa Itu 'Proses Plesiochronous'?", "id": "Sinyal Dengan Frekuensi Hampir Sama." },
  { "en": "Apa Itu 'Proses Jitter Transfer'?", "id": "Bagaimana Jitter Merambat Melalui Suatu Sistem." },
  { "en": "Apa Itu 'Proses Jitter Generation'?", "id": "Proses Jitter Dihasilkan Di Dalam Komponen." },
  { "en": "Apa Itu 'Proses Jitter Tolerance'?", "id": "Kemampuan Perangkat Menerima Jitter Tanpa Kesalahan." },
  { "en": "Apa Itu 'Proses Spread Spectrum Clocking'?", "id": "Memodulasi Frekuensi Clock Untuk Mengurangi Emi." },
  { "en": "Apa Itu 'Proses Bus Contention'?", "id": "Dua Perangkat Mencoba Menggunakan Bus Bersamaan." },
  { "en": "Apa Itu 'Proses Deadlock'?", "id": "Dua Proses Saling Menunggu Tanpa Batas." },
  { "en": "Apa Itu 'Proses Livelock'?", "id": "Proses Sibuk Tapi Tidak Membuat Kemajuan." },
  { "en": "Apa Itu 'Proses Starvation'?", "id": "Proses Tidak Pernah Mendapatkan Sumber Daya." },
  { "en": "Apa Itu 'Proses Race Condition'?", "id": "Hasil Bergantung Pada Urutan Eksekusi." },
  { "en": "Apa Itu 'Proses Mutual Exclusion'?", "id": "Memastikan Hanya Satu Proses Mengakses Sumber Daya." },
  { "en": "Apa Itu 'Proses Semaphore Operation'?", "id": "Mekanisme Sinkronisasi Untuk Mengontrol Akses." },
  { "en": "Apa Itu 'Proses Mutex Operation'?", "id": "Objek Kunci Untuk Mutual Exclusion." },
  { "en": "Apa Itu 'Proses Critical Section'?", "id": "Bagian Kode Yang Mengakses Sumber Daya Bersama." },
  { "en": "Apa Itu 'Proses Thread Scheduling'?", "id": "Proses Menentukan Thread Mana Yang Dijalankan." },
  { "en": "Apa Itu 'Proses Preemptive Multitasking'?", "id": "Sistem Operasi Dapat Menginterupsi Tugas." },
  { "en": "Apa Itu 'Proses Cooperative Multitasking'?", "id": "Tugas Secara Sukarela Menyerahkan Kontrol." },
  { "en": "Apa Itu 'Proses Time Slicing'?", "id": "Membagi Waktu Cpu Di Antara Tugas." },
  { "en": "Apa Itu 'Proses Real-Time Scheduling'?", "id": "Penjadwalan Tugas Dengan Tenggat Waktu." },
  { "en": "Apa Itu 'Proses Rate-Monotonic Scheduling'?", "id": "Prioritas Berdasarkan Frekuensi Tugas." },
  { "en": "Apa Itu 'Proses Earliest Deadline First (EDF) Scheduling'?", "id": "Prioritas Berdasarkan Tenggat Waktu Terdekat." },
  { "en": "Apa Itu 'Proses Priority Inversion'?", "id": "Tugas Prioritas Rendah Menghalangi Prioritas Tinggi." },
  { "en": "Apa Itu 'Proses Watchdog Timer'?", "id": "Mendeteksi Dan Memulihkan Kegagalan Perangkat Lunak." },
  { "en": "Apa Itu 'Proses Bit Banging'?", "id": "Mengimplementasikan Protokol Serial Secara Manual." },
  { "en": "Apa Itu 'Proses Bus Snooping'?", "id": "Prosesor Memantau Aktivitas Di Bus Memori." },
  { "en": "Apa Itu 'Proses Cache Coherency'?", "id": "Menjaga Konsistensi Data Di Berbagai Cache." },
  { "en": "Apa Itu 'Proses Memory Scrubbing'?", "id": "Mendeteksi Dan Memperbaiki Kesalahan Memori." },
  { "en": "Apa Itu 'Proses Wear Leveling'?", "id": "Mendistribusikan Penulisan Merata Di Memori Flash." },
  { "en": "Apa Itu 'Proses Garbage Collection (Flash Memory)'?", "id": "Mengatur Ulang Blok Memori Flash." },
  { "en": "Apa Itu 'Proses Read Disturb'?", "id": "Membaca Satu Sel Mempengaruhi Sel Terdekat." },
  { "en": "Apa Itu 'Proses Write Amplification'?", "id": "Penulisan Data Aktual Lebih Besar." },
  { "en": "Apa Itu 'Proses Provisioning'?", "id": "Proses Menyiapkan Dan Mengkonfigurasi Sumber Daya." },
  { "en": "Apa Itu 'Proses Deprovisioning'?", "id": "Proses Menghapus Akses Ke Sumber Daya." },
  { "en": "Apa Itu 'Proses Orchestration (Cloud)'?", "id": "Otomatisasi Alur Kerja Multi-Komponen." },
  { "en": "Apa Itu 'Proses Autoscaling'?", "id": "Menyesuaikan Sumber Daya Komputasi Secara Otomatis." },
  { "en": "Apa Itu 'Proses Service Discovery'?", "id": "Menemukan Lokasi Jaringan Layanan Secara Otomatis." },
  { "en": "Apa Itu 'Proses Circuit Breaker Pattern'?", "id": "Pola Desain Mencegah Kegagalan Berulang." },
  { "en": "Apa Itu 'Proses Sidecar Pattern'?", "id": "Menyebarkan Komponen Tambahan Di Samping Aplikasi." },
  { "en": "Apa Itu 'Proses Event Sourcing'?", "id": "Menyimpan Semua Perubahan Sebagai Urutan Peristiwa." },
  { "en": "Apa Itu 'Proses CQRS (Command Query Responsibility Segregation)'?", "id": "Memisahkan Model Baca Dan Tulis Data." },
  { "en": "Apa Itu 'Proses Idempotent Operation'?", "id": "Operasi Yang Hasilnya Sama Jika Diulang." },
  { "en": "Apa Itu 'Proses Atomic Operation'?", "id": "Operasi Yang Tidak Dapat Dibagi." },
  { "en": "Apa Itu 'Proses Database Migration'?", "id": "Proses Memindahkan Data Antar Database." },
  { "en": "Apa Itu 'Proses Schema Migration'?", "id": "Mengelola Perubahan Terhadap Skema Database." },
  { "en": "Apa Itu 'Proses ETL (Extract, Transform, Load)'?", "id": "Proses Integrasi Data Tiga Langkah." },
  { "en": "Apa Itu 'Proses ELT (Extract, Load, Transform)'?", "id": "Varian Dari Proses Integrasi Data." },
  { "en": "Apa Itu 'Proses Data Warehousing'?", "id": "Mengumpulkan Dan Mengelola Data Untuk Analisis." },
  { "en": "Apa Itu 'Proses Data Mining'?", "id": "Menemukan Pola Dalam Kumpulan Data Besar." },
  { "en": "Apa Itu 'Proses OLAP (Online Analytical Processing)'?", "id": "Analisis Data Multi-Dimensi." },
  { "en": "Apa Itu 'Proses OLTP (Online Transaction Processing)'?", "id": "Manajemen Aplikasi Berorientasi Transaksi." },
  { "en": "Apa Itu 'Proses Normalization (Statistics)'?", "id": "Mengubah Variabel Agar Dapat Dibandingkan." },
  { "en": "Apa Itu 'Proses Feature Engineering'?", "id": "Membuat Fitur Baru Dari Data Mentah." },
  { "en": "Apa Itu 'Proses Dimensionality Reduction'?", "id": "Mengurangi Jumlah Variabel Dalam Data." },
  { "en": "Apa Itu 'Proses Clustering'?", "id": "Mengelompokkan Data Serupa Secara Bersamaan." },
  { "en": "Apa Itu 'Proses Classification'?", "id": "Menetapkan Label Kategori Ke Data." },
  { "en": "Apa Itu 'Proses Regression'?", "id": "Memprediksi Nilai Kontinu Dari Data." },
  { "en": "Apa Itu 'Proses Cross-Validation'?", "id": "Teknik Mengevaluasi Kinerja Model." },
  { "en": "Apa Itu 'Proses Regularization (Machine Learning)'?", "id": "Mencegah Overfitting Dengan Menambahkan Penalti." },
  { "en": "Apa Itu 'Proses Ensemble Learning'?", "id": "Menggabungkan Beberapa Model Untuk Meningkatkan Kinerja." },
  { "en": "Apa Itu 'Proses Bagging'?", "id": "Teknik Ensemble Dengan Sampel Bootstrap." },
  { "en": "Apa Itu 'Proses Boosting'?", "id": "Teknik Ensemble Yang Melatih Model Berurutan." },
  { "en": "Apa Itu 'Proses Transfer Learning'?", "id": "Menggunakan Kembali Model Yang Telah Dilatih." },
  { "en": "Apa Itu 'Proses Fine-Tuning'?", "id": "Menyesuaikan Model Pra-Latih Dengan Data Baru." },
  { "en": "Apa Itu 'Proses Hyperparameter Tuning'?", "id": "Mencari Konfigurasi Parameter Model Terbaik." },
  { "en": "Apa Itu 'Proses Gradient Descent'?", "id": "Algoritma Optimisasi Untuk Menemukan Minimum." },
  { "en": "Apa Itu 'Proses Stochastic Gradient Descent (SGD)'?", "id": "Varian Gradient Descent Menggunakan Mini-Batch." },
  { "en": "Apa Itu 'Proses Activation Function'?", "id": "Fungsi Yang Menentukan Output Sebuah Neuron." },
  { "en": "Apa Itu 'Proses Loss Function'?", "id": "Mengukur Seberapa Buruk Prediksi Model." },
  { "en": "Apa Itu 'Proses Quantum Decoherence'?", "id": "Hilangnya Sifat Kuantum Akibat Interaksi Lingkungan." },
  { "en": "Apa Itu 'Proses Quantum Zeno Effect'?", "id": "Pengamatan Terus-Menerus Melambatkan Evolusi Kuantum." },
  { "en": "Apa Itu 'Proses Fermi-Dirac Statistics'?", "id": "Distribusi Statistik Partikel Fermion." },
  { "en": "Apa Itu 'Proses Boltzmann Transport'?", "id": "Persamaan Yang Mendeskripsikan Perilaku Pembawa Muatan." },
  { "en": "Apa Itu 'Proses Seismic Inversion'?", "id": "Memperkirakan Properti Bawah Permukaan Dari Data Seismik." },
  { "en": "Apa Itu 'Proses SAR (Synthetic Aperture Radar) Imaging'?", "id": "Menciptakan Gambar Radar Resolusi Tinggi." },
  { "en": "Apa Itu 'Proses Atmospheric Lidar'?", "id": "Mengukur Properti Atmosfer Menggunakan Laser." },
  { "en": "Apa Itu 'Proses Electrophoresis'?", "id": "Gerakan Partikel Bermuatan Dalam Medan Listrik." },
  { "en": "Apa Itu 'Proses Dielectrophoresis'?", "id": "Gerakan Partikel Netral Dalam Medan Listrik." },
  { "en": "Apa Itu 'Proses Microfluidic Mixing'?", "id": "Mencampur Cairan Dalam Volume Sangat Kecil." },
  { "en": "Apa Itu 'Proses Phonetic Analysis'?", "id": "Menganalisis Suara Dasar Dalam Ucapan." },
  { "en": "Apa Itu 'Proses Prosody Modification'?", "id": "Mengubah Irama Dan Intonasi Ucapan." },
  { "en": "Apa Itu 'Proses VAD (Voice Activity Detection)'?", "id": "Mendeteksi Keberadaan Ucapan Manusia." },
  { "en": "Apa Itu 'Proses Piezoelectric Effect'?", "id": "Menghasilkan Tegangan Akibat Tekanan Mekanis." },
  { "en": "Apa Itu 'Proses Magnetostriction'?", "id": "Perubahan Bentuk Material Akibat Medan Magnet." },
  { "en": "Apa Itu 'Proses Acoustic Resonance'?", "id": "Amplifikasi Gelombang Suara Dalam Sebuah Rongga." },
  { "en": "Apa Itu 'Proses Monte Carlo Integration'?", "id": "Integrasi Numerik Menggunakan Angka Acak." },
  { "en": "Apa Itu 'Proses Finite Volume Method (FVM)'?", "id": "Metode Numerik Untuk Masalah Aliran Fluida." },
  { "en": "Apa Itu 'Proses Boundary Element Method (BEM)'?", "id": "Metode Numerik Berbasis Persamaan Batas." },
  { "en": "Apa Itu 'Proses Fault Tree Analysis (FTA)'?", "id": "Analisis Penyebab Kegagalan Sistem Top-Down." },
  { "en": "Apa Itu 'Proses FMEA (Failure Modes and Effects Analysis)'?", "id": "Analisis Potensi Kegagalan Sistem Bottom-Up." },
  { "en": "Apa Itu 'Proses Hazard Analysis'?", "id": "Mengidentifikasi Bahaya Potensial Dalam Sistem." },
  { "en": "Apa Itu 'Proses Ambient Occlusion'?", "id": "Teknik Shading Untuk Efek Kontak Bayangan." },
  { "en": "Apa Itu 'Proses Global Illumination'?", "id": "Simulasi Cahaya Yang Memantul Secara Realistis." },
  { "en": "Apa Itu 'Proses Procedural Generation'?", "id": "Membuat Konten Secara Algoritmik." },
  { "en": "Apa Itu 'Proses Gibbs Sampling'?", "id": "Algoritma Mcmc Untuk Menghasilkan Sampel Acak." },
  { "en": "Apa Itu 'Proses Metropolis-Hastings Algorithm'?", "id": "Algoritma Lain Untuk Menghasilkan Sampel Acak." },
  { "en": "Apa Itu 'Proses Expectation-Maximization (EM) Algorithm'?", "id": "Algoritma Estimasi Parameter Dalam Model Probabilistik." },
  { "en": "Apa Itu 'Proses Principal Component Analysis (PCA)'?", "id": "Mengurangi Dimensi Data Dengan Proyeksi Ortogonal." },
  { "en": "Apa Itu 'Proses Independent Component Analysis (ICA)'?", "id": "Memisahkan Sinyal Sumber Yang Tercampur." },
  { "en": "Apa Itu 'Proses Linear Discriminant Analysis (LDA)'?", "id": "Metode Statistik Untuk Menemukan Kombinasi Fitur." },
  { "en": "Apa Itu 'Proses Singular Value Decomposition (SVD)'?", "id": "Dekomposisi Matriks Menjadi Tiga Matriks." },
  { "en": "Apa Itu 'Proses QR Decomposition'?", "id": "Dekomposisi Matriks Menjadi Matriks Ortogonal." },
  { "en": "Apa Itu 'Proses LU Decomposition'?", "id": "Faktorisasi Matriks Menjadi Matriks Segitiga." },
  { "en": "Apa Itu 'Proses Cholesky Decomposition'?", "id": "Dekomposisi Matriks Simetris Positif." },
  { "en": "Apa Itu 'Proses Eigendecomposition'?", "id": "Dekomposisi Matriks Menjadi Eigenvector Dan Eigenvalue." },
  { "en": "Apa Itu 'Proses Fourier Series Expansion'?", "id": "Menguraikan Sinyal Periodik Menjadi Sinusoida." },
  { "en": "Apa Itu 'Proses Taylor Series Expansion'?", "id": "Aproksimasi Fungsi Sebagai Jumlah Polinomial." },
  { "en": "Apa Itu 'Proses Numerical Integration'?", "id": "Menghitung Integral Secara Numerik." },
  { "en": "Apa Itu 'Proses Numerical Differentiation'?", "id": "Menghitung Turunan Secara Numerik." },
  { "en": "Apa Itu 'Proses Root Finding'?", "id": "Mencari Akar Persamaan Non-Linier." },
  { "en": "Apa Itu 'Proses Newton-Raphson Method'?", "id": "Metode Pencarian Akar Iteratif." },
  { "en": "Apa Itu 'Proses Bisection Method'?", "id": "Metode Pencarian Akar Sederhana Dan Andal." },
  { "en": "Apa Itu 'Proses Interpolation'?", "id": "Memperkirakan Nilai Di Antara Titik Data." },
  { "en": "Apa Itu 'Proses Extrapolation'?", "id": "Memperkirakan Nilai Di Luar Rentang Data." },
  { "en": "Apa Itu 'Proses Polynomial Interpolation'?", "id": "Interpolasi Menggunakan Fungsi Polinomial." },
  { "en": "Apa Itu 'Proses Spline Interpolation'?", "id": "Interpolasi Menggunakan Fungsi Spline." },
  { "en": "Apa Itu 'Proses Linear Regression'?", "id": "Memodelkan Hubungan Linier Antara Variabel." },
  { "en": "Apa Itu 'Proses Logistic Regression'?", "id": "Model Regresi Untuk Variabel Kategori." },
  { "en": "Apa Itu 'Proses K-Means Clustering'?", "id": "Algoritma Pengelompokan Berbasis Jarak." },
  { "en": "Apa Itu 'Proses Hierarchical Clustering'?", "id": "Membangun Hirarki Kelompok Data." },
  { "en": "Apa Itu 'Proses DBSCAN (Density-Based Spatial Clustering of Applications with Noise)'?", "id": "Algoritma Pengelompokan Berbasis Kepadatan." },
  { "en": "Apa Itu 'Proses Support Vector Machine (SVM)'?", "id": "Model Klasifikasi Dengan Batas Keputusan." },
  { "en": "Apa Itu 'Proses Decision Tree Learning'?", "id": "Membangun Model Prediktif Berbentuk Pohon." },
  { "en": "Apa Itu 'Proses Random Forest'?", "id": "Metode Ensemble Menggunakan Banyak Pohon Keputusan." },
  { "en": "Apa Itu 'Proses Gradient Boosting'?", "id": "Metode Ensemble Yang Membangun Model Berurutan." },
  { "en": "Apa Itu 'Proses Convolutional Neural Network (CNN)'?", "id": "Jaringan Saraf Untuk Pemrosesan Data Grid." },
  { "en": "Apa Itu 'Proses Recurrent Neural Network (RNN)'?", "id": "Jaringan Saraf Untuk Memproses Data Sekuensial." },
  { "en": "Apa Itu 'Proses Long Short-Term Memory (LSTM)'?", "id": "Jenis Arsitektur Rnn." },
  { "en": "Apa Itu 'Proses Gated Recurrent Unit (GRU)'?", "id": "Jenis Arsitektur Rnn Yang Lebih Sederhana." },
  { "en": "Apa Itu 'Proses Transformer Network'?", "id": "Arsitektur Perhatian Untuk Pemrosesan Sekuensial." },
  { "en": "Apa Itu 'Proses Generative Adversarial Network (GAN)'?", "id": "Jaringan Generatif Melalui Kompetisi." },
  { "en": "Apa Itu 'Proses Autoencoder'?", "id": "Jaringan Saraf Untuk Pembelajaran Representasi." },
  { "en": "Apa Itu 'Proses Variational Autoencoder (VAE)'?", "id": "Model Generatif Berbasis Autoencoder." },
  { "en": "Apa Itu 'Proses Q-Learning'?", "id": "Algoritma Reinforcement Learning Tanpa Model." },
  { "en": "Apa Itu 'Proses Policy Gradient Method'?", "id": "Metode Reinforcement Learning Berbasis Kebijakan." },
  { "en": "Apa Itu 'Proses Actor-Critic Method'?", "id": "Metode Reinforcement Learning Hibrida." },
  { "en": "Apa Itu 'Proses Natural Language Processing (NLP)'?", "id": "Memproses Dan Menganalisis Bahasa Manusia." },
  { "en": "Apa Itu 'Proses Tokenization (NLP)'?", "id": "Memecah Teks Menjadi Kata Atau Token." },
  { "en": "Apa Itu 'Proses Stemming'?", "id": "Mengurangi Kata Ke Bentuk Dasarnya." },
  { "en": "Apa Itu 'Proses Lemmatization'?", "id": "Mengurangi Kata Ke Bentuk Kamus." },
  { "en": "Apa Itu 'Proses Part-of-Speech (POS) Tagging'?", "id": "Memberi Label Jenis Kata." },
  { "en": "Apa Itu 'Proses Named Entity Recognition (NER)'?", "id": "Mengidentifikasi Entitas Bernama Dalam Teks." },
  { "en": "Apa Itu 'Proses Sentiment Analysis'?", "id": "Menentukan Sentimen Emosional Dalam Teks." },
  { "en": "Apa Itu 'Proses Word Embedding'?", "id": "Merepresentasikan Kata Sebagai Vektor Angka." },
  { "en": "Apa Itu 'Proses Machine Translation'?", "id": "Menerjemahkan Teks Dari Satu Bahasa." },
  { "en": "Apa Itu 'Proses Speech Recognition'?", "id": "Mengubah Ucapan Lisan Menjadi Teks." },
  { "en": "Apa Itu 'Proses Text-to-Speech (TTS) Synthesis'?", "id": "Menghasilkan Ucapan Buatan Dari Teks." },
  { "en": "Apa Itu 'Proses Optical Character Recognition (OCR)'?", "id": "Mengenali Teks Dalam Gambar." },
  { "en": "Apa Itu 'Proses Computer Vision'?", "id": "Memungkinkan Komputer 'Melihat' Dunia." },
  { "en": "Apa Itu 'Proses Image Classification'?", "id": "Memberi Label Kategori Pada Gambar." },
  { "en": "Apa Itu 'Proses Object Detection'?", "id": "Menemukan Dan Mengklasifikasikan Objek." },
  { "en": "Apa Itu 'Proses Semantic Segmentation'?", "id": "Memberi Label Kategori Setiap Piksel." },
  { "en": "Apa Itu 'Proses Instance Segmentation'?", "id": "Membedakan Antar Instans Objek." },
  { "en": "Apa Itu 'Proses Facial Recognition'?", "id": "Mengidentifikasi Individu Dari Wajahnya." },
  { "en": "Apa Itu 'Proses Anomaly Detection'?", "id": "Mengidentifikasi Data Yang Tidak Biasa." },
  { "en": "Apa Itu 'Proses Recommender System'?", "id": "Memprediksi Preferensi Pengguna." },
  { "en": "Apa Itu 'Proses Collaborative Filtering'?", "id": "Membuat Rekomendasi Berdasarkan Perilaku Pengguna." },
  { "en": "Apa Itu 'Proses Content-Based Filtering'?", "id": "Membuat Rekomendasi Berdasarkan Atribut Item." },
  { "en": "Apa Itu 'Proses Knowledge Graph Construction'?", "id": "Membangun Basis Pengetahuan Terstruktur." },
  { "en": "Apa Itu 'Proses Ontology Engineering'?", "id": "Merancang Dan Membangun Ontologi Pengetahuan." },
  { "en": "Apa Itu 'Proses Data Visualization'?", "id": "Menyajikan Data Secara Grafis." },
  { "en": "Apa Itu 'Proses Information Retrieval'?", "id": "Menemukan Informasi Relevan Dari Kumpulan Data." },
  { "en": "Apa Itu 'Proses Battery Charging'?", "id": "Proses Menyimpan Energi Kimia Dalam Baterai." },
  { "en": "Apa Itu 'Proses Battery Discharging'?", "id": "Proses Melepas Energi Kimia Dari Baterai." },
  { "en": "Apa Itu 'Proses Self-Discharge'?", "id": "Baterai Kehilangan Muatan Tanpa Digunakan." },
  { "en": "Apa Itu 'Proses Sulfation'?", "id": "Pembentukan Kristal Sulfat Pada Baterai Asam Timbal." },
  { "en": "Apa Itu 'Proses Intercalation'?", "id": "Proses Ion Lithium Masuk Ke Elektroda." },
  { "en": "Apa Itu 'Proses Korosi Elektrolitik'?", "id": "Kerusakan Logam Akibat Arus Listrik." },
  { "en": "Apa Itu 'Proses Anodic Protection'?", "id": "Teknik Mengurangi Korosi Dengan Arus Anodik." },
  { "en": "Apa Itu 'Proses Cathodic Protection'?", "id": "Teknik Melindungi Logam Dengan Menjadikannya Katoda." },
  { "en": "Apa Itu 'Proses Rankine Cycle'?", "id": "Siklus Termodinamika Ideal Untuk Pembangkit Uap." },
  { "en": "Apa Itu 'Proses Brayton Cycle'?", "id": "Siklus Termodinamika Ideal Untuk Turbin Gas." },
  { "en": "Apa Itu 'Proses Stirling Cycle'?", "id": "Siklus Termodinamika Regeneratif Efisiensi Tinggi." },
  { "en": "Apa Itu 'Proses Refrigeration Cycle'?", "id": "Siklus Termodinamika Untuk Proses Pendinginan." },
  { "en": "Apa Itu 'Proses Wave Soldering'?", "id": "Proses Solder Otomatis Menggunakan Gelombang Timah." },
  { "en": "Apa Itu 'Proses Reflow Soldering'?", "id": "Proses Solder Dengan Melelehkan Pasta Timah." },
  { "en": "Apa Itu 'Proses PCB (Printed Circuit Board) Lamination'?", "id": "Menggabungkan Lapisan Papan Sirkuit Cetak." },
  { "en": "Apa Itu 'Proses Drilling (PCB)'?", "id": "Membuat Lubang Pada Papan Sirkuit Cetak." },
  { "en": "Apa Itu 'Proses Plating (PCB)'?", "id": "Melapisi Dinding Lubang Pcb Dengan Tembaga." },
  { "en": "Apa Itu 'Proses Solder Masking'?", "id": "Menerapkan Lapisan Pelindung Hijau Pada Pcb." },
  { "en": "Apa Itu 'Proses Silkscreening'?", "id": "Mencetak Label Komponen Di Atas Pcb." },
  { "en": "Apa Itu 'Proses Wire Drawing'?", "id": "Proses Menarik Logam Untuk Membuat Kawat." },
  { "en": "Apa Itu 'Proses Lift-Off (Microfabrication)'?", "id": "Teknik Membuat Pola Dengan Mengangkat Material." },
  { "en": "Apa Itu 'Proses Sputtering'?", "id": "Proses Deposisi Fisik Untuk Lapisan Tipis." },
  { "en": "Apa Itu 'Proses Electrospinning'?", "id": "Membuat Serat Nano Menggunakan Medan Listrik." },
  { "en": "Apa Itu 'Proses Sound Reflection'?", "id": "Pemantulan Gelombang Suara Dari Permukaan." },
  { "en": "Apa Itu 'Proses Sound Absorption'?", "id": "Penyerapan Energi Suara Oleh Material." },
  { "en": "Apa Itu 'Proses Sound Transmission'?", "id": "Perambatan Suara Melalui Sebuah Penghalang." },
  { "en": "Apa Itu 'Proses Sound Diffusion'?", "id": "Penyebaran Energi Suara Secara Merata." },
  { "en": "Apa Itu 'Proses LED (Light Emitting Diode) Operation'?", "id": "Rekombinasi Elektron-Lubang Menghasilkan Cahaya." },
  { "en": "Apa Itu 'Proses LCD (Liquid Crystal Display) Pixel Switching'?", "id": "Kristal Cair Mengatur Polarisasi Cahaya." },
  { "en": "Apa Itu 'Proses OLED (Organic Light Emitting Diode) Operation'?", "id": "Lapisan Organik Memancarkan Cahaya." },
  { "en": "Apa Itu 'Proses Plasma Display Operation'?", "id": "Gas Terionisasi (Plasma) Menghasilkan Cahaya Uv." },
  { "en": "Apa Itu 'Proses Fault Detection'?", "id": "Mendeteksi Kondisi Abnormal Dalam Sistem Tenaga." },
  { "en": "Apa Itu 'Proses Circuit Breaking'?", "id": "Memutuskan Aliran Arus Secara Cepat." },
  { "en": "Apa Itu 'Proses Reclosing'?", "id": "Menyambung Kembali Sirkuit Setelah Gangguan." },
  { "en": "Apa Itu 'Proses Strain Gauge Operation'?", "id": "Perubahan Resistansi Akibat Regangan Mekanis." },
  { "en": "Apa Itu 'Proses Thermocouple Operation'?", "id": "Menghasilkan Tegangan Berdasarkan Perbedaan Suhu." },
  { "en": "Apa Itu 'Proses Accelerometer Operation'?", "id": "Mengukur Percepatan Atau Getaran." },
  { "en": "Apa Itu 'Proses Piezoresistive Effect'?", "id": "Perubahan Resistivitas Material Akibat Tegangan." },
  { "en": "Apa Itu 'Proses Capacitive Sensing'?", "id": "Mendeteksi Perubahan Kapasitansi." },
  { "en": "Apa Itu 'Proses Inductive Sensing'?", "id": "Mendeteksi Perubahan Induktansi." },
  { "en": "Apa Itu 'Proses Optical Encoder Operation'?", "id": "Mengukur Posisi Sudut Menggunakan Cahaya." },
  { "en": "Apa Itu 'Proses Magnetic Encoder Operation'?", "id": "Mengukur Posisi Sudut Menggunakan Medan Magnet." },
  { "en": "Apa Itu 'Proses LVDT (Linear Variable Differential Transformer) Operation'?", "id": "Mengukur Perpindahan Linier Secara Akurat." },
  { "en": "Apa Itu 'Proses Ultrasonic Ranging'?", "id": "Mengukur Jarak Menggunakan Gelombang Ultrasonik." },
  { "en": "Apa Itu 'Proses Infrared Ranging'?", "id": "Mengukur Jarak Menggunakan Cahaya Inframerah." },
  { "en": "Apa Itu 'Proses Laser Ranging'?", "id": "Mengukur Jarak Akurasi Tinggi Dengan Laser." },
  { "en": "Apa Itu 'Proses Load Cell Operation'?", "id": "Mengubah Gaya Atau Beban Menjadi Sinyal Listrik." },
  { "en": "Apa Itu 'Proses Flow Metering'?", "id": "Mengukur Laju Aliran Fluida." },
  { "en": "Apa Itu 'Proses pH Measurement'?", "id": "Mengukur Keasaman Atau Kebasaan Larutan." },
  { "en": "Apa Itu 'Proses Conductivity Measurement'?", "id": "Mengukur Kemampuan Larutan Menghantarkan Listrik." },
  { "en": "Apa Itu 'Proses Signal Conditioning'?", "id": "Memanipulasi Sinyal Sensor Agar Sesuai." },
  { "en": "Apa Itu 'Proses Cold Junction Compensation'?", "id": "Koreksi Untuk Pengukuran Termokopel Akurat." },
  { "en": "Apa Itu 'Proses Bridge Rectification'?", "id": "Penyearahan Gelombang Penuh Menggunakan Empat Dioda." },
  { "en": "Apa Itu 'Proses Zener Regulation'?", "id": "Mengatur Tegangan Menggunakan Dioda Zener." },
  { "en": "Apa Itu 'Proses Voltage Doubling'?", "id": "Rangkaian Yang Menggandakan Tegangan Input Dc." },
  { "en": "Apa Itu 'Proses Crowbar Protection'?", "id": "Sirkuit Proteksi Tegangan Berlebih." },
  { "en": "Apa Itu 'Proses Soft Start'?", "id": "Meningkatkan Tegangan Secara Bertahap Saat Dinyalakan." },
  { "en": "Apa Itu 'Proses Flyback Conversion'?", "id": "Topologi Smps Menggunakan Transformator Flyback." },
  { "en": "Apa Itu 'Proses Forward Conversion'?", "id": "Topologi Smps Lain Yang Populer." },
  { "en": "Apa Itu 'Proses Resonant Conversion'?", "id": "Konverter Switching Yang Menggunakan Resonansi." },
  { "en": "Apa Itu 'Proses Zero-Voltage Switching (ZVS)'?", "id": "Switching Saat Tegangan Melintasi Nol." },
  { "en": "Apa Itu 'Proses Zero-Current Switching (ZCS)'?", "id": "Switching Saat Arus Melintasi Nol." },
  { "en": "Apa Itu 'Proses Power Factor Correction (PFC)'?", "id": "Membuat Beban Listrik Terlihat Seperti Resistor." },
  { "en": "Apa Itu 'Proses Active Power Factor Correction'?", "id": "Koreksi Faktor Daya Menggunakan Elektronika Aktif." },
  { "en": "Apa Itu 'Proses Ballast Operation'?", "id": "Membatasi Arus Listrik Untuk Lampu." },
  { "en": "Apa Itu 'Proses Arc Suppression'?", "id": "Mencegah Atau Memadamkan Busur Api Listrik." },
  { "en": "Apa Itu 'Proses Gas Discharge'?", "id": "Proses Arus Listrik Mengalir Melalui Gas." },
  { "en": "Apa Itu 'Proses Field Emission'?", "id": "Emisi Elektron Akibat Medan Listrik Eksternal." },
  { "en": "Apa Itu 'Proses Secondary Emission'?", "id": "Emisi Elektron Akibat Tumbukan Partikel." },
  { "en": "Apa Itu 'Proses Cathode Ray Tube (CRT) Operation'?", "id": "Membelokkan Sinar Elektron Untuk Membentuk Gambar." },
  { "en": "Apa Itu 'Proses Magnetron Operation'?", "id": "Menghasilkan Gelombang Mikro Menggunakan Medan Magnet." },
  { "en": "Apa Itu 'Proses Klystron Operation'?", "id": "Menguatkan Sinyal Frekuensi Radio Daya Tinggi." },
  { "en": "Apa Itu 'Proses Traveling-Wave Tube (TWT) Operation'?", "id": "Amplifier Gelombang Mikro Broadband." },
  { "en": "Apa Itu 'Proses Gyrotron Operation'?", "id": "Menghasilkan Sinar Gelombang Milimeter Daya Tinggi." },
  { "en": "Apa Itu 'Proses Gunn Diode Oscillation'?", "id": "Osilasi Gelombang Mikro Akibat Efek Gunn." },
  { "en": "Apa Itu 'Proses IMPATT Diode Oscillation'?", "id": "Osilator Gelombang Mikro Berbasis Avalanche Transit-Time." },
  { "en": "Apa Itu 'Proses TRAPATT Diode Operation'?", "id": "Osilator Gelombang Mikro Daya Tinggi Lainnya." },
  { "en": "Apa Itu 'Proses Varactor Tuning'?", "id": "Mengubah Frekuensi Menggunakan Kapasitansi Dioda." },
  { "en": "Apa Itu 'Proses Tunnel Diode Oscillation'?", "id": "Osilator Berbasis Efek Terowongan Kuantum." },
  { "en": "Apa Itu 'Proses PIN Diode Switching'?", "id": "Menggunakan Dioda Pin Sebagai Saklar Rf." },
  { "en": "Apa Itu 'Proses Schottky Diode Rectification'?", "id": "Penyearahan Cepat Dengan Penurunan Tegangan Rendah." },
  { "en": "Apa Itu 'Proses Hot-Carrier Diode Operation'?", "id": "Sinonim Untuk Dioda Schottky." },
  { "en": "Apa Itu 'Proses Photodiode Operation'?", "id": "Mengubah Cahaya Menjadi Arus Listrik." },
  { "en": "Apa Itu 'Proses Phototransistor Operation'?", "id": "Transistor Yang Diaktifkan Oleh Cahaya." },
  { "en": "Apa Itu 'Proses Opto-isolator Operation'?", "id": "Mengisolasi Sirkuit Menggunakan Cahaya." },
  { "en": "Apa Itu 'Proses Solar Cell Operation'?", "id": "Mengubah Sinar Matahari Langsung Menjadi Listrik." },
  { "en": "Apa Itu 'Proses Photovoltaic Effect'?", "id": "Dasar Ilmiah Untuk Operasi Sel Surya." },
  { "en": "Apa Itu 'Proses Maximum Power Point Tracking (MPPT)'?", "id": "Mengekstrak Daya Maksimal Dari Sel Surya." },
  { "en": "Apa Itu 'Proses Thermoelectric Generation'?", "id": "Menghasilkan Listrik Dari Aliran Panas." },
  { "en": "Apa Itu 'Proses Pyroelectric Effect'?", "id": "Menghasilkan Tegangan Akibat Perubahan Suhu." },
  { "en": "Apa Itu 'Proses Electro-Optic Effect'?", "id": "Perubahan Sifat Optik Akibat Medan Listrik." },
  { "en": "Apa Itu 'Proses Acousto-Optic Effect'?", "id": "Interaksi Antara Gelombang Suara Dan Cahaya." },
  { "en": "Apa Itu 'Proses Magneto-Optic Effect'?", "id": "Interaksi Antara Medan Magnet Dan Cahaya." },
  { "en": "Apa Itu 'Proses Faraday Rotation'?", "id": "Rotasi Polarisasi Cahaya Oleh Medan Magnet." },
  { "en": "Apa Itu 'Proses Kerr Effect'?", "id": "Efek Elektro-Optik Orde Dua." },
  { "en": "Apa Itu 'Proses Pockels Effect'?", "id": "Efek Elektro-Optik Orde Pertama." },
  { "en": "Apa Itu 'Proses Requirements Gathering'?", "id": "Proses Mengumpulkan Kebutuhan Untuk Proyek." },
  { "en": "Apa Itu 'Proses System Integration'?", "id": "Menggabungkan Sub-Sistem Menjadi Satu Sistem." },
  { "en": "Apa Itu 'Proses V&V (Validation & Verification)'?", "id": "Memastikan Produk Benar Dan Sesuai Kebutuhan." },
  { "en": "Apa Itu 'Proses Configuration Management'?", "id": "Mengelola Perubahan Pada Produk Secara Sistematis." },
  { "en": "Apa Itu 'Proses CE (Conformité Européenne) Marking'?", "id": "Menandai Produk Sesuai Standar Keselamatan Ue." },
  { "en": "Apa Itu 'Proses FCC (Federal Communications Commission) Certification'?", "id": "Sertifikasi Perangkat Elektronik Di Amerika Serikat." },
  { "en": "Apa Itu 'Proses UL (Underwriters Laboratories) Listing'?", "id": "Sertifikasi Standar Keamanan Produk." },
  { "en": "Apa Itu 'Proses ISO (International Organization for Standardization) Compliance'?", "id": "Mematuhi Standar Internasional Untuk Kualitas." },
  { "en": "Apa Itu 'Proses IEEE (Institute of Electrical and Electronics Engineers) Standardization'?", "id": "Proses Pengembangan Dan Penerapan Standar Teknik." },
  { "en": "Apa Itu 'Proses Usability Testing'?", "id": "Menguji Kemudahan Penggunaan Produk." },
  { "en": "Apa Itu 'Proses UI (User Interface) Design'?", "id": "Merancang Tampilan Antarmuka Pengguna." },
  { "en": "Apa Itu 'Proses UX (User Experience) Design'?", "id": "Merancang Keseluruhan Pengalaman Pengguna." },
  { "en": "Apa Itu 'Proses Wireframing'?", "id": "Membuat Kerangka Dasar Desain Ui." },
  { "en": "Apa Itu 'Proses Prototyping (UI/UX)'?", "id": "Membuat Model Interaktif Dari Desain." },
  { "en": "Apa Itu 'Proses Quantum Annealing'?", "id": "Proses Komputasi Kuantum Untuk Masalah Optimisasi." },
  { "en": "Apa Itu 'Proses Gate Model Computation'?", "id": "Komputasi Kuantum Berbasis Gerbang Logika Kuantum." },
  { "en": "Apa Itu 'Proses Qubit State Preparation'?", "id": "Menginisialisasi Qubit Ke Keadaan Awal." },
  { "en": "Apa Itu 'Proses Qubit Measurement'?", "id": "Mengukur Keadaan Akhir Sebuah Qubit." },
  { "en": "Apa Itu 'Proses Meissner Effect'?", "id": "Penolakan Medan Magnet Oleh Superkonduktor." },
  { "en": "Apa Itu 'Proses Topological Insulator Operation'?", "id": "Isolator Di Dalam, Konduktor Di Permukaan." },
  { "en": "Apa Itu 'Proses Spintronics'?", "id": "Elektronik Berbasis Sifat Spin Elektron." },
  { "en": "Apa Itu 'Proses Giant Magnetoresistance (GMR)'?", "id": "Perubahan Resistansi Besar Akibat Medan Magnet." },
  { "en": "Apa Itu 'Proses Tunnel Magnetoresistance (TMR)'?", "id": "Efek Gmr Melalui Lapisan Isulator Tipis." },
  { "en": "Apa Itu 'Proses Relay Logic Operation'?", "id": "Logika Komputasi Menggunakan Saklar Elektromekanis." },
  { "en": "Apa Itu 'Proses Core Memory Operation'?", "id": "Membaca/Menulis Data Menggunakan Inti Ferit." },
  { "en": "Apa Itu 'Proses A/B Testing'?", "id": "Membandingkan Dua Versi Untuk Melihat Performa." },
  { "en": "Apa Itu 'Proses Cohort Analysis'?", "id": "Menganalisis Kelompok Pengguna Dengan Karakteristik Sama." },
  { "en": "Apa Itu 'Proses Funnel Analysis'?", "id": "Menganalisis Perjalanan Pengguna Melalui Tahapan." },
  { "en": "Apa Itu 'Proses Patent Application'?", "id": "Proses Mengajukan Hak Paten Atas Penemuan." },
  { "en": "Apa Itu 'Proses IP (Intellectual Property) Protection'?", "id": "Melindungi Aset Intelektual Seperti Paten." },
  { "en": "Apa Itu 'Proses Technology Licensing'?", "id": "Memberi Izin Penggunaan Teknologi Kepada Pihak Lain." },
  { "en": "Apa Itu 'Proses Obsolescence Management'?", "id": "Mengelola Komponen Yang Tidak Diproduksi Lagi." },
  { "en": "Apa Itu 'Proses Root Cause Analysis (RCA)'?", "id": "Mencari Penyebab Akar Suatu Masalah." },
  { "en": "Apa Itu 'Proses Five Whys'?", "id": "Teknik Rca Dengan Bertanya 'Mengapa' Lima Kali." },
  { "en": "Apa Itu 'Proses Fishbone Diagram (Ishikawa)'?", "id": "Alat Visualisasi Untuk Analisis Penyebab Akibat." },
  { "en": "Apa Itu 'Proses Pareto Analysis'?", "id": "Analisis 80/20 Untuk Fokus Pada Masalah Vital." },
  { "en": "Apa Itu 'Proses Fagan Inspection'?", "id": "Metode Tinjauan Formal Dokumen Atau Kode." },
  { "en": "Apa Itu 'Proses Code Review'?", "id": "Tinjauan Kode Sumber Oleh Rekan Kerja." },
  { "en": "Apa Itu 'Proses Pair Programming'?", "id": "Dua Programmer Bekerja Bersama Di Satu Komputer." },
  { "en": "Apa Itu 'Proses Refactoring'?", "id": "Memperbaiki Struktur Internal Kode." },
  { "en": "Apa Itu 'Proses Technical Debt Management'?", "id": "Mengelola Implikasi Jangka Panjang Dari Pintasan." },
  { "en": "Apa Itu 'Proses Benchmarking'?", "id": "Membandingkan Kinerja Dengan Standar Atau Pesaing." },
  { "en": "Apa Itu 'Proses Load Testing'?", "id": "Menguji Kinerja Sistem Di Bawah Beban Normal." },
  { "en": "Apa Itu 'Proses Stress Testing'?", "id": "Menguji Kinerja Sistem Di Luar Beban Normal." },
  { "en": "Apa Itu 'Proses Soak Testing'?", "id": "Menguji Kinerja Sistem Dalam Jangka Waktu Lama." },
  { "en": "Apa Itu 'Proses Spike Testing'?", "id": "Menguji Kinerja Sistem Terhadap Lonjakan Beban." },
  { "en": "Apa Itu 'Proses Acceptance Testing'?", "id": "Pengujian Formal Untuk Memverifikasi Sistem." },
  { "en": "Apa Itu 'Proses Regression Testing'?", "id": "Menguji Ulang Untuk Memastikan Perubahan Tidak Merusak." },
  { "en": "Apa Itu 'Proses Smoke Testing'?", "id": "Pengujian Awal Untuk Memastikan Fungsi Dasar." },
  { "en": "Apa Itu 'Proses Sanity Testing'?", "id": "Pengujian Cepat Untuk Memastikan Fungsionalitas Logis." },
  { "en": "Apa Itu 'Proses Alpha Testing'?", "id": "Pengujian Internal Sebelum Rilis Ke Pengguna." },
  { "en": "Apa Itu 'Proses Beta Testing'?", "id": "Pengujian Oleh Pengguna Eksternal Terbatas." },
  { "en": "Apa Itu 'Proses ATE (Automated Test Equipment)'?", "id": "Peralatan Yang Menguji Perangkat Secara Otomatis." },
  { "en": "Apa Itu 'Proses In-Circuit Testing (ICT)'?", "id": "Pengujian Pcb Dengan Mengakses Titik Uji." },
  { "en": "Apa Itu 'Proses Flying Probe Testing'?", "id": "Pengujian Pcb Menggunakan Probe Robotik." },
  { "en": "Apa Itu 'Proses Functional Testing'?", "id": "Menguji Fungsi Perangkat Sesuai Spesifikasi." },
  { "en": "Apa Itu 'Proses Boundary Scan (JTAG)'?", "id": "Metode Pengujian Pcb Melalui Antarmuka Serial." },
  { "en": "Apa Itu 'Proses BIST (Built-In Self-Test)'?", "id": "Sirkuit Internal Untuk Pengujian Diri." },
  { "en": "Apa Itu 'Proses ATPG (Automatic Test Pattern Generation)'?", "id": "Membuat Pola Uji Digital Otomatis." },
  { "en": "Apa Itu 'Proses Fault Simulation'?", "id": "Mensimulasikan Perilaku Sirkuit Dengan Cacat." },
  { "en": "Apa Itu 'Proses Fault Grading'?", "id": "Mengukur Persentase Cacat Yang Terdeteksi." },
  { "en": "Apa Itu 'Proses Signal Integrity Analysis'?", "id": "Menganalisis Kualitas Sinyal Listrik." },
  { "en": "Apa Itu 'Proses Power Integrity Analysis'?", "id": "Menganalisis Kualitas Jaringan Distribusi Daya." },
  { "en": "Apa Itu 'Proses Thermal Analysis'?", "id": "Menganalisis Distribusi Panas Dalam Sistem." },
  { "en": "Apa Itu 'Proses Electromagnetic Interference (EMI) Analysis'?", "id": "Menganalisis Potensi Interferensi Elektromagnetik." },
  { "en": "Apa Itu 'Proses Electromagnetic Compatibility (EMC) Design'?", "id": "Merancang Sistem Agar Kompatibel Secara Elektromagnetik." },
  { "en": "Apa Itu 'Proses Anechoic Chamber Measurement'?", "id": "Pengukuran Emisi Radio Dalam Ruang Bebas Gema." },
  { "en": "Apa Itu 'Proses TEM (Transverse Electromagnetic) Cell Testing'?", "id": "Pengujian Emc Dalam Lingkungan Terkontrol." },
  { "en": "Apa Itu 'Proses Gating (Measurement)'?", "id": "Mengisolasi Bagian Sinyal Untuk Analisis." },
  { "en": "Apa Itu 'Proses ADC Linearity Testing'?", "id": "Menguji Seberapa Linier Respon Adc." },
  { "en": "Apa Itu 'Proses DNL (Differential Non-Linearity)'?", "id": "Ukuran Kesalahan Antara Langkah Adc." },
  { "en": "Apa Itu 'Proses INL (Integral Non-Linearity)'?", "id": "Ukuran Penyimpangan Fungsi Transfer Adc." },
  { "en": "Apa Itu 'Proses Spurious-Free Dynamic Range (SFDR) Measurement'?", "id": "Mengukur Rentang Dinamis Bebas Spur." },
  { "en": "Apa Itu 'Proses ENOB (Effective Number of Bits) Calculation'?", "id": "Menghitung Jumlah Bit Efektif Adc." },
  { "en": "Apa Itu 'Proses Settling Time Measurement'?", "id": "Mengukur Waktu Dac Untuk Stabil." },
  { "en": "Apa Itu 'Proses Glitch Energy Measurement'?", "id": "Mengukur Energi Glitch Pada Output Dac." },
  { "en": "Apa Itu 'Proses Phase Margin Analysis'?", "id": "Menganalisis Stabilitas Sistem Umpan Balik." },
  { "en": "Apa Itu 'Proses Gain Margin Analysis'?", "id": "Ukuran Lain Stabilitas Sistem Umpan Balik." },
  { "en": "Apa Itu 'Proses Root Locus Analysis'?", "id": "Menganalisis Stabilitas Dan Respon Sistem." },
  { "en": "Apa Itu 'Proses Bode Plot Analysis'?", "id": "Menganalisis Respon Frekuensi Sistem." },
  { "en": "Apa Itu 'Proses Nyquist Stability Analysis'?", "id": "Metode Grafis Untuk Menganalisis Stabilitas." },
  { "en": "Apa Itu 'Proses Nichols Chart Analysis'?", "id": "Alat Grafis Lain Untuk Desain Kontrol." },
  { "en": "Apa Itu 'Proses Kalman Filter Tuning'?", "id": "Menyesuaikan Parameter Filter Kalman." },
  { "en": "Apa Itu 'Proses PID Controller Tuning'?", "id": "Menyesuaikan Parameter Kontroler Pid." },
  { "en": "Apa Itu 'Proses Ziegler-Nichols Tuning'?", "id": "Metode Heuristik Untuk Tuning Pid." },
  { "en": "Apa Itu 'Proses Cohen-Coon Tuning'?", "id": "Metode Lain Untuk Tuning Kontroler Pid." },
  { "en": "Apa Itu 'Proses System Modeling'?", "id": "Membuat Representasi Matematis Suatu Sistem." },
  { "en": "Apa Itu 'Proses Linearization'?", "id": "Membuat Aproksimasi Linier Sistem Non-Linier." },
  { "en": "Apa Itu 'Proses Discretization'?", "id": "Mengubah Model Kontinu Menjadi Model Diskrit." },
  { "en": "Apa Itu 'Proses Decoupling'?", "id": "Memisahkan Interaksi Dalam Sistem Multi-Input." },
  { "en": "Apa Itu 'Proses Feedforward Control'?", "id": "Mengkompensasi Gangguan Sebelum Mempengaruhi Output." },
  { "en": "Apa Itu 'Proses Cascade Control'?", "id": "Struktur Kontrol Dengan Loop Dalam Dan Luar." },
  { "en": "Apa Itu 'Proses Ratio Control'?", "id": "Menjaga Rasio Antara Dua Variabel Proses." },
  { "en": "Apa Itu 'Proses Adaptive Control'?", "id": "Kontroler Yang Menyesuaikan Parameternya." },
  { "en": "Apa Itu 'Proses Predictive Control'?", "id": "Menggunakan Model Untuk Memprediksi Perilaku." },
  { "en": "Apa Itu 'Proses Fuzzy Control'?", "id": "Sistem Kontrol Berdasarkan Logika Fuzzy." },
  { "en": "Apa Itu 'Proses Neural Network Control'?", "id": "Menggunakan Jaringan Saraf Untuk Mengontrol Sistem." },
  { "en": "Apa Itu 'Proses MPPT (Maximum Power Point Tracking)'?", "id": "Mengekstrak Daya Maksimal Dari Panel Surya." },
  { "en": "Apa Itu 'Proses Wind Turbine Pitch Control'?", "id": "Mengatur Sudut Bilah Turbin Angin." },
  { "en": "Apa Itu 'Proses Yaw Control (Wind Turbine)'?", "id": "Mengarahkan Turbin Angin Menghadap Angin." },
  { "en": "Apa Itu 'Proses Grid Integration'?", "id": "Menghubungkan Sumber Energi Terbarukan Ke Jaringan." },
  { "en": "Apa Itu 'Proses Islanding Detection'?", "id": "Mendeteksi Kondisi Jaringan Lokal Terisolasi." },
  { "en": "Apa Itu 'Proses BMS (Battery Management System) Operation'?", "id": "Mengelola Dan Melindungi Baterai Isi Ulang." },
  { "en": "Apa Itu 'Proses Cell Balancing'?", "id": "Menyeimbangkan Tegangan Sel Baterai." },
  { "en": "Apa Itu 'Proses State of Charge (SoC) Estimation'?", "id": "Memperkirakan Sisa Kapasitas Baterai." },
  { "en": "Apa Itu 'Proses State of Health (SoH) Estimation'?", "id": "Memperkirakan Kondisi Kesehatan Baterai." },
  { "en": "Apa Itu 'Proses Regenerative Braking'?", "id": "Mengubah Energi Kinetik Menjadi Listrik." },
  { "en": "Apa Itu 'Proses EV (Electric Vehicle) Charging Protocol'?", "id": "Aturan Komunikasi Antara Mobil Dan Charger." },
  { "en": "Apa Itu 'Proses V2G (Vehicle-to-Grid)'?", "id": "Mobil Listrik Menyuplai Daya Ke Jaringan." },
  { "en": "Apa Itu 'Proses IoT (Internet of Things) Device Provisioning'?", "id": "Mendaftarkan Dan Mengkonfigurasi Perangkat Iot." },
  { "en": "Apa Itu 'Proses OTA (Over-the-Air) Update'?", "id": "Memperbarui Perangkat Lunak Perangkat Dari Jarak Jauh." },
  { "en": "Apa Itu 'Proses MQTT (Message Queuing Telemetry Transport)'?", "id": "Protokol Komunikasi Ringan Untuk Iot." },
  { "en": "Apa Itu 'Proses CoAP (Constrained Application Protocol)'?", "id": "Protokol Web Untuk Perangkat Iot." },
  { "en": "Apa Itu 'Proses SLAM (Simultaneous Localization and Mapping)'?", "id": "Membuat Peta Sambil Melacak Lokasi." },
  { "en": "Apa Itu 'Proses Path Following'?", "id": "Membuat Robot Mengikuti Jalur Yang Ditentukan." },
  { "en": "Apa Itu 'Proses Sensor Fusion (Robotics)'?", "id": "Menggabungkan Data Sensor Untuk Navigasi." },
  { "en": "Apa Itu 'Proses Neural Spike Sorting'?", "id": "Memisahkan Sinyal Dari Neuron Individual." },
  { "en": "Apa Itu 'Proses Medical Image Segmentation'?", "id": "Mengidentifikasi Organ Atau Jaringan Dalam Gambar." },
  { "en": "Apa Itu 'Proses Bioinformatics Sequence Analysis'?", "id": "Menganalisis Urutan Dna, Rna, Atau Protein." },
  { "en": "Apa Itu 'Proses Impedance Tuning'?", "id": "Menyesuaikan Impedansi Sirkuit Rf." },
  { "en": "Apa Itu 'Proses Network Synthesis'?", "id": "Merancang Sirkuit Dari Respon Frekuensi." },
  { "en": "Apa Itu 'Proses Antenna Array Phasing'?", "id": "Mengatur Fasa Elemen Antena." },
  { "en": "Apa Itu 'Proses Beam Steering'?", "id": "Mengubah Arah Pancaran Utama Antena." },
  { "en": "Apa Itu 'Proses Inventory Management'?", "id": "Proses Mengelola Stok Barang." },
  { "en": "Apa Itu 'Proses Optimization'?", "id": "Mencari Solusi Terbaik Dari Kumpulan Pilihan." },
  { "en": "Apa Itu 'Proses Linear Programming'?", "id": "Teknik Optimisasi Untuk Masalah Linier." },
  { "en": "Apa Itu 'Proses Cyber-Physical System (CPS) Interaction'?", "id": "Interaksi Antara Komputasi Dan Proses Fisik." },
  { "en": "Apa Itu 'Proses Digital Twin Creation'?", "id": "Membuat Model Virtual Dari Aset Fisik." },
  { "en": "Apa Itu 'Proses Predictive Maintenance'?", "id": "Memprediksi Kapan Perawatan Diperlukan." },
  { "en": "Apa Itu 'Proses Anomaly Detection (Industrial)'?", "id": "Mendeteksi Perilaku Abnormal Pada Mesin." },
  { "en": "Apa Itu 'Proses SCADA (Supervisory Control and Data Acquisition)'?", "id": "Sistem Kontrol Dan Akuisisi Data Industri." },
  { "en": "Apa Itu 'Proses PLC (Programmable Logic Controller) Execution'?", "id": "Menjalankan Logika Kontrol Industri." },
  { "en": "Apa Itu 'Proses HMI (Human-Machine Interface) Interaction'?", "id": "Interaksi Manusia Dengan Mesin." },
  { "en": "Apa Itu 'Proses DCS (Distributed Control System)'?", "id": "Sistem Kontrol Yang Tersebar Di Seluruh Pabrik." },
  { "en": "Apa Itu 'Proses Fieldbus Communication'?", "id": "Komunikasi Digital Antara Instrumen Lapangan." },
  { "en": "Apa Itu 'Proses HART Protocol Communication'?", "id": "Protokol Komunikasi Hibrida Analog-Digital." },
  { "en": "Apa Itu 'Proses Actuation'?", "id": "Proses Komponen Bergerak Atau Mengontrol Mekanisme." },
  { "en": "Apa Itu 'Proses Solenoid Actuation'?", "id": "Aktuasi Menggunakan Kumparan Elektromagnetik." },
  { "en": "Apa Itu 'Proses Pneumatic Actuation'?", "id": "Aktuasi Menggunakan Udara Bertekanan." },
  { "en": "Apa Itu 'Proses Hydraulic Actuation'?", "id": "Aktuasi Menggunakan Cairan Bertekanan." },
  { "en": "Apa Itu 'Proses Motor Control'?", "id": "Mengatur Kecepatan, Torsi, Atau Posisi Motor." },
  { "en": "Apa Itu 'Proses VFD (Variable Frequency Drive) Operation'?", "id": "Mengontrol Kecepatan Motor Ac." },
  { "en": "Apa Itu 'Proses Stepper Motor Control'?", "id": "Mengontrol Motor Dalam Langkah-Langkah Diskrit." },
  { "en": "Apa Itu 'Proses Servo Motor Control'?", "id": "Kontrol Motor Umpan Balik Presisi Tinggi." },
  { "en": "Apa Itu 'Proses BLDC (Brushless DC) Motor Commutation'?", "id": "Proses Pergantian Arus Elektronik Motor Bldc." },
  { "en": "Apa Itu 'Proses Back EMF (Electromotive Force) Sensing'?", "id": "Mendeteksi Posisi Rotor Motor Bldc." },
  { "en": "Apa Itu 'Proses Field-Oriented Control (FOC)'?", "id": "Metode Kontrol Motor Ac Kinerja Tinggi." },
  { "en": "Apa Itu 'Proses Direct Torque Control (DTC)'?", "id": "Metode Kontrol Motor Ac Alternatif." },
  { "en": "Apa Itu 'Proses Encoder Feedback'?", "id": "Umpan Balik Posisi Dari Sensor Encoder." },
  { "en": "Apa Itu 'Proses Resolver Feedback'?", "id": "Umpan Balik Posisi Analog Yang Kuat." },
  { "en": "Apa Itu 'Proses Hall Effect Sensing (Motor)'?", "id": "Mendeteksi Posisi Rotor Dengan Sensor Hall." },
  { "en": "Apa Itu 'Proses Microstepping'?", "id": "Meningkatkan Resolusi Gerakan Motor Stepper." },
  { "en": "Apa Itu 'Proses Power Transmission'?", "id": "Transmisi Daya Mekanis Dari Motor." },
  { "en": "Apa Itu 'Proses Gear Reduction'?", "id": "Mengurangi Kecepatan Dan Meningkatkan Torsi." },
  { "en": "Apa Itu 'Proses Belt Drive Transmission'?", "id": "Transmisi Daya Menggunakan Sabuk." },
  { "en": "Apa Itu 'Proses Chain Drive Transmission'?", "id": "Transmisi Daya Menggunakan Rantai." },
  { "en": "Apa Itu 'Proses Magnetic Levitation'?", "id": "Mengambangkan Objek Menggunakan Medan Magnet." },
  { "en": "Apa Itu 'Proses Inductive Charging'?", "id": "Pengisian Nirkabel Menggunakan Induksi Elektromagnetik." },
  { "en": "Apa Itu 'Proses Resonant Inductive Coupling'?", "id": "Transfer Daya Nirkabel Jarak Lebih Jauh." },
  { "en": "Apa Itu 'Proses RF Energy Harvesting'?", "id": "Memanen Energi Dari Gelombang Radio." },
  { "en": "Apa Itu 'Proses Thermoelectric Harvesting'?", "id": "Memanen Energi Dari Perbedaan Suhu." },
  { "en": "Apa Itu 'Proses Piezoelectric Harvesting'?", "id": "Memanen Energi Dari Getaran Mekanis." },
  { "en": "Apa Itu 'Proses Photovoltaic Energy Harvesting'?", "id": "Memanen Energi Dari Cahaya." },
  { "en": "Apa Itu 'Proses Data Logging'?", "id": "Mencatat Data Dari Sensor Seiring Waktu." },
  { "en": "Apa Itu 'Proses Time Stamping'?", "id": "Memberi Tanda Waktu Pada Data." },
  { "en": "Apa Itu 'Proses Network Time Protocol (NTP)'?", "id": "Protokol Sinkronisasi Waktu Jam Komputer." },
  { "en": "Apa Itu 'Proses Precision Time Protocol (PTP)'?", "id": "Protokol Sinkronisasi Waktu Akurasi Tinggi." },
  { "en": "Apa Itu 'Proses Data Aggregation'?", "id": "Menggabungkan Data Dari Berbagai Sumber." },
  { "en": "Apa Itu 'Proses Data Fusion'?", "id": "Mengintegrasikan Data Untuk Informasi Lebih Akurat." },
  { "en": "Apa Itu 'Proses Edge Computing'?", "id": "Memproses Data Dekat Dengan Sumbernya." },
  { "en": "Apa Itu 'Proses Fog Computing'?", "id": "Lapisan Komputasi Antara Edge Dan Cloud." },
  { "en": "Apa Itu 'Proses Cloud Computing'?", "id": "Menyediakan Layanan Komputasi Melalui Internet." },
  { "en": "Apa Itu 'Proses Virtual Machine (VM) Migration'?", "id": "Memindahkan Mesin Virtual Antar Host Fisik." },
  { "en": "Apa Itu 'Proses Load balancing (Cloud)'?", "id": "Mendistribusikan Lalu Lintas Antar Sumber Daya Cloud." },
  { "en": "Apa Itu 'Proses API (Application Programming Interface) Gateway'?", "id": "Titik Masuk Tunggal Untuk Api." },
  { "en": "Apa Itu 'Proses Serverless Computing'?", "id": "Menjalankan Kode Tanpa Mengelola Server." },
  { "en": "Apa Itu 'Proses Function as a Service (FaaS)'?", "id": "Model Komputasi Serverless Berbasis Fungsi." },
  { "en": "Apa Itu 'Proses Microservices Architecture'?", "id": "Membangun Aplikasi Sebagai Kumpulan Layanan Kecil." },
  { "en": "Apa Itu 'Proses Monolithic Architecture'?", "id": "Membangun Aplikasi Sebagai Satu Unit Tunggal." },
  { "en": "Apa Itu 'Proses DevOps'?", "id": "Kombinasi Praktik Pengembangan Dan Operasi." },
  { "en": "Apa Itu 'Proses Site Reliability Engineering (SRE)'?", "id": "Disiplin Rekayasa Perangkat Lunak Untuk Operasi." },
  { "en": "Apa Itu 'Proses Blameless Postmortem'?", "id": "Menganalisis Insiden Tanpa Menyalahkan." },
  { "en": "Apa Itu 'Proses Chaos Engineering'?", "id": "Eksperimen Pada Sistem Untuk Membangun Kepercayaan." },
  { "en": "Apa Itu 'Proses AIOps'?", "id": "Menggunakan Ai Untuk Mengotomatiskan Operasi It." },
  { "en": "Apa Itu 'Proses MLOps'?", "id": "Praktik DevOps Untuk Pembelajaran Mesin." },
  { "en": "Apa Itu 'Proses Model Deployment'?", "id": "Menyebarkan Model Ml Ke Lingkungan Produksi." },
  { "en": "Apa Itu 'Proses Model Monitoring'?", "id": "Memantau Kinerja Model Ml Di Produksi." },
  { "en": "Apa Itu 'Proses Concept Drift'?", "id": "Perubahan Hubungan Statistik Dalam Data." },
  { "en": "Apa Itu 'Proses Data Drift'?", "id": "Perubahan Statistik Data Input Model." },
  { "en": "Apa Itu 'Proses Automated Machine Learning (AutoML)'?", "id": "Mengotomatiskan Tugas Pembelajaran Mesin." },
  { "en": "Apa Itu 'Proses Explainable AI (XAI)'?", "id": "Membuat Keputusan Model Ai Dapat Dipahami." },
  { "en": "Apa Itu 'Proses Federated Learning'?", "id": "Melatih Model Ml Tanpa Pertukaran Data." },
  { "en": "Apa Itu 'Proses Shor's Algorithm'?", "id": "Algoritma Kuantum Untuk Faktorisasi Bilangan." },
  { "en": "Apa Itu 'Proses Grover's Algorithm'?", "id": "Algoritma Kuantum Untuk Pencarian Database." },
  { "en": "Apa Itu 'Proses Quantum Error Correction'?", "id": "Melindungi Qubit Dari Kesalahan Dan Decoherence." },
  { "en": "Apa Itu 'Proses Quantum Teleportation'?", "id": "Memindahkan Keadaan Kuantum Ke Lokasi Lain." },
  { "en": "Apa Itu 'Proses Superdense Coding'?", "id": "Mengirim Dua Bit Klasik Dengan Satu Qubit." },
  { "en": "Apa Itu 'Proses Four-Wave Mixing'?", "id": "Interaksi Optik Nonlinier Antara Empat Gelombang." },
  { "en": "Apa Itu 'Proses Self-Phase Modulation'?", "id": "Perubahan Fasa Pulsa Optik Oleh Dirinya." },
  { "en": "Apa Itu 'Proses Stimulated Raman Scattering'?", "id": "Hamburan Cahaya Tidak Elastis Dalam Medium." },
  { "en": "Apa Itu 'Proses Ambisonics Decoding'?", "id": "Mengubah Sinyal B-Format Menjadi Output Speaker." },
  { "en": "Apa Itu 'Proses Binaural Synthesis'?", "id": "Menciptakan Audio 3d Realistis Untuk Headphone." },
  { "en": "Apa Itu 'Proses Acoustic Modeling'?", "id": "Membuat Model Matematis Perilaku Suara." },
  { "en": "Apa Itu 'Proses Graph Wavelet Transform'?", "id": "Analisis Multi-Skala Sinyal Pada Graf." },
  { "en": "Apa Itu 'Proses Manifold Learning'?", "id": "Menemukan Manifold Dimensi Rendah Dalam Data." },
  { "en": "Apa Itu 'Proses Spectral Clustering'?", "id": "Pengelompokan Menggunakan Eigenvector Matriks Graf." },
  { "en": "Apa Itu 'Proses Spiking Neural Network (SNN)'?", "id": "Jaringan Saraf Yang Berkomunikasi Dengan Pulsa." },
  { "en": "Apa Itu 'Proses Spike-Timing-Dependent Plasticity (STDP)'?", "id": "Aturan Belajar Biologis Untuk Sinapsis." },
  { "en": "Apa Itu 'Proses Neuromorphic Computing'?", "id": "Komputasi Yang Meniru Arsitektur Otak." },
  { "en": "Apa Itu 'Proses Homomorphic Encryption'?", "id": "Enkripsi Yang Memungkinkan Komputasi Data Terenkripsi." },
  { "en": "Apa Itu 'Proses Zero-Knowledge Proof'?", "id": "Membuktikan Pengetahuan Tanpa Mengungkapkannya." },
  { "en": "Apa Itu 'Proses Secure Multi-Party Computation'?", "id": "Komputasi Bersama Tanpa Membagi Input." },
  { "en": "Apa Itu 'Proses High-Frequency Trading (HFT)'?", "id": "Perdagangan Algoritmik Dengan Latensi Sangat Rendah." },
  { "en": "Apa Itu 'Proses Quantitative Analysis (Finance)'?", "id": "Analisis Keuangan Menggunakan Model Matematis." },
  { "en": "Apa Itu 'Proses Gene Regulatory Network Inference'?", "id": "Menyimpulkan Jaringan Interaksi Gen." },
  { "en": "Apa Itu 'Proses Metabolic Pathway Analysis'?", "id": "Menganalisis Jaringan Reaksi Biokimia." },
  { "en": "Apa Itu 'Proses Chirp Spread Spectrum (CSS)'?", "id": "Teknik Modulasi Menggunakan Sinyal Chirp." },
  { "en": "Apa Itu 'Proses LoRa (Long Range) Modulation'?", "id": "Modulasi Css Untuk Komunikasi Jarak Jauh." },
  { "en": "Apa Itu 'Proses Time-of-Flight (ToF) Measurement'?", "id": "Mengukur Jarak Berdasarkan Waktu Tempuh Sinyal." },
  { "en": "Apa Itu 'Proses Phase Difference of Arrival (PDoA)'?", "id": "Mengukur Sudut Berdasarkan Perbedaan Fasa." },
  { "en": "Apa Itu 'Proses Angle of Arrival (AoA)'?", "id": "Estimasi Arah Sinyal Radio." },
  { "en": "Apa Itu 'Proses Angle of Departure (AoD)'?", "id": "Estimasi Arah Keberangkatan Sinyal." },
  { "en": "Apa Itu 'Proses Channel Sounding'?", "id": "Mengukur Karakteristik Kanal Komunikasi Nirkabel." },
  { "en": "Apa Itu 'Proses Link Budget Analysis'?", "id": "Menghitung Rugi-Rugi Daya Dalam Tautan Komunikasi." },
  { "en": "Apa Itu 'Proses Received Signal Strength Indicator (RSSI)'?", "id": "Ukuran Kekuatan Sinyal Yang Diterima." },
  { "en": "Apa Itu 'Proses Carrier-to-Noise Ratio (CNR)'?", "id": "Rasio Daya Pembawa Terhadap Daya Derau." },
  { "en": "Apa Itu 'Proses Signal-to-Interference-plus-Noise Ratio (SINR)'?", "id": "Ukuran Kualitas Sinyal Dalam Kehadiran Interferensi." },
  { "en": "Apa Itu 'Proses Orthogonality'?", "id": "Sifat Dua Sinyal Yang Tidak Berinterferensi." },
  { "en": "Apa Itu 'Proses Gram-Schmidt Orthogonalization'?", "id": "Membuat Himpunan Vektor Ortogonal." },
  { "en": "Apa Itu 'Proses Matched Filtering'?", "id": "Memaksimalkan Snr Untuk Deteksi Sinyal." },
  { "en": "Apa Itu 'Proses Barker Code Correlation'?", "id": "Menggunakan Kode Dengan Sifat Autokorelasi Baik." },
  { "en": "Apa Itu 'Proses Gold Code Generation'?", "id": "Membuat Kode Pseudo-Noise Untuk Cdma." },
  { "en": "Apa Itu 'Proses Walsh-Hadamard Transform'?", "id": "Transformasi Ortogonal Menggunakan Kode Walsh." },
  { "en": "Apa Itu 'Proses Slotted ALOHA'?", "id": "Protokol Akses Jamak Acak Dengan Slot Waktu." },
  { "en": "Apa Itu 'Proses CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance)'?", "id": "Akses Jamak Dengan Pencegahan Tabrakan." },
  { "en": "Apa Itu 'Proses CSMA/CD (Carrier Sense Multiple Access with Collision Detection)'?", "id": "Akses Jamak Dengan Deteksi Tabrakan." },
  { "en": "Apa Itu 'Proses Inter-Symbol Interference (ISI) Cancellation'?", "id": "Mengurangi Interferensi Antar Simbol." },
  { "en": "Apa Itu 'Proses Multi-User Interference (MUI) Cancellation'?", "id": "Mengurangi Interferensi Antar Pengguna." },
  { "en": "Apa Itu 'Proses Successive Interference Cancellation (SIC)'?", "id": "Membatalkan Interferensi Secara Berurutan." },
  { "en": "Apa Itu 'Proses Parallel Interference Cancellation (PIC)'?", "id": "Membatalkan Interferensi Secara Paralel." },
  { "en": "Apa Itu 'Proses Dirty Paper Coding'?", "id": "Teknik Precoding Untuk Menghilangkan Interferensi." },
  { "en": "Apa Itu 'Proses Tomlinson-Harashima Precoding'?", "id": "Implementasi Praktis Dari Dirty Paper Coding." },
  { "en": "Apa Itu 'Proses Vector Perturbation Precoding'?", "id": "Teknik Precoding Lain Untuk Sistem Mimo." },
  { "en": "Apa Itu 'Proses Zero-Forcing (ZF) Precoding'?", "id": "Precoding Yang Membatalkan Interferensi Antar Pengguna." },
  { "en": "Apa Itu 'Proses MMSE (Minimum Mean Square Error) Precoding'?", "id": "Precoding Yang Meminimalkan Kesalahan Kuadrat Rata-Rata." },
  { "en": "Apa Itu 'Proses Massive MIMO (Multiple-Input Multiple-Output)'?", "id": "Sistem Mimo Dengan Jumlah Antena Sangat Banyak." },
  { "en": "Apa Itu 'Proses Channel Hardening'?", "id": "Fenomena Fading Menjadi Kurang Acak." },
  { "en": "Apa Itu 'Proses Favorable Propagation'?", "id": "Kanal Menjadi Hampir Ortogonal." },
  { "en": "Apa Itu 'Proses Pilot Contamination'?", "id": "Interferensi Akibat Penggunaan Kembali Sinyal Pilot." },
  { "en": "Apa Itu 'Proses Cell-Free Massive MIMO'?", "id": "Arsitektur Mimo Tanpa Batas Sel." },
  { "en": "Apa Itu 'Proses Coordinated Multi-Point (CoMP)'?", "id": "Koordinasi Transmisi Antara Beberapa Base Station." },
  { "en": "Apa Itu 'Proses Network Slicing'?", "id": "Membuat Jaringan Virtual Di Atas Infrastruktur Fisik." },
  { "en": "Apa Itu 'Proses Software-Defined Networking (SDN)'?", "id": "Memisahkan Bidang Kontrol Dan Data Jaringan." },
  { "en": "Apa Itu 'Proses Network Function Virtualization (NFV)'?", "id": "Virtualisasi Fungsi Jaringan." },
  { "en": "Apa Itu 'Proses Service Chaining'?", "id": "Mengarahkan Lalu Lintas Melalui Rangkaian Layanan." },
  { "en": "Apa Itu 'Proses Quality of Service (QoS) Management'?", "id": "Mengelola Kinerja Lalu Lintas Jaringan." },
  { "en": "Apa Itu 'Proses Traffic Shaping'?", "id": "Mengatur Laju Lalu Lintas Jaringan." },
  { "en": "Apa Itu 'Proses Packet Scheduling'?", "id": "Menentukan Urutan Pengiriman Paket." },
  { "en": "Apa Itu 'Proses Latency Management'?", "id": "Mengelola Dan Mengurangi Penundaan Jaringan." },
  { "en": "Apa Itu 'Proses Jitter Buffering'?", "id": "Mengkompensasi Variasi Penundaan Paket." },
  { "en": "Apa Itu 'Proses Packet Loss Concealment (PLC)'?", "id": "Menyembunyikan Efek Paket Yang Hilang." },
  { "en": "Apa Itu 'Proses Forward Error Correction (FEC)'?", "id": "Mengirim Data Redundan Untuk Koreksi Kesalahan." },
  { "en": "Apa Itu 'Proses Automatic Repeat Request (ARQ)'?", "id": "Meminta Ulang Paket Yang Rusak Atau Hilang." },
  { "en": "Apa Itu 'Proses Hybrid ARQ (HARQ)'?", "id": "Menggabungkan Fec Dan Arq." },
  { "en": "Apa Itu 'Proses Chase Combining'?", "id": "Teknik Menggabungkan Transmisi Ulang Dalam Harq." },
  { "en": "Apa Itu 'Proses Incremental Redundancy'?", "id": "Mengirim Informasi Redundansi Tambahan." },
  { "en": "Apa Itu 'Proses Rate Adaptation'?", "id": "Menyesuaikan Laju Data Sesuai Kondisi Kanal." },
  { "en": "Apa Itu 'Proses Power Control'?", "id": "Menyesuaikan Daya Transmisi Sinyal Nirkabel." },
  { "en": "Apa Itu 'Proses Open-Loop Power Control'?", "id": "Kontrol Daya Tanpa Umpan Balik Penerima." },
  { "en": "Apa Itu 'Proses Closed-Loop Power Control'?", "id": "Kontrol Daya Dengan Umpan Balik Penerima." },
  { "en": "Apa Itu 'Proses Near-Far Problem'?", "id": "Masalah Sinyal Dekat Mengalahkan Sinyal Jauh." },
  { "en": "Apa Itu 'Proses Inter-Cell Interference Coordination (ICIC)'?", "id": "Mengurangi Interferensi Antara Sel Tetangga." },
  { "en": "Apa Itu 'Proses Fractional Frequency Reuse (FFR)'?", "id": "Teknik Penggunaan Kembali Frekuensi." },
  { "en": "Apa Itu 'Proses Self-Organizing Network (SON)'?", "id": "Jaringan Nirkabel Yang Mengkonfigurasi Diri Sendiri." },
  { "en": "Apa Itu 'Proses Cognitive Radio'?", "id": "Radio Cerdas Yang Dapat Mengubah Parameter." },
  { "en": "Apa Itu 'Proses Spectrum Sensing'?", "id": "Mendeteksi Spektrum Frekuensi Yang Tidak Digunakan." },
  { "en": "Apa Itu 'Proses Dynamic Spectrum Access'?", "id": "Mengakses Spektrum Secara Oportunistik." },
  { "en": "Apa Itu 'Proses Spectrum Sharing'?", "id": "Berbagi Spektrum Frekuensi Antara Pengguna." },
  { "en": "Apa Itu 'Proses Beam Management (5G)'?", "id": "Mengelola Arah Beamforming Dalam Jaringan 5g." },
  { "en": "Apa Itu 'Proses Initial Access (5G)'?", "id": "Prosedur Perangkat Terhubung Ke Jaringan 5g." },
  { "en": "Apa Itu 'Proses Synchronization Signal Block (SSB)'?", "id": "Sinyal Untuk Sinkronisasi Awal 5g." },
  { "en": "Apa Itu 'Proses Random Access Channel (RACH)'?", "id": "Kanal Untuk Permintaan Akses Awal." },
  { "en": "Apa Itu 'Proses Paging'?", "id": "Proses Jaringan Memberi Tahu Perangkat." },
  { "en": "Apa Itu 'Proses Mobility Management'?", "id": "Mengelola Pergerakan Perangkat Dalam Jaringan." },
  { "en": "Apa Itu 'Proses Location Update'?", "id": "Perangkat Melaporkan Lokasinya Ke Jaringan." },
  { "en": "Apa Itu 'Proses Session Management'?", "id": "Mengelola Sesi Koneksi Data Pengguna." },
  { "en": "Apa Itu 'Proses Slew Rate Limiting'?", "id": "Keterbatasan Laju Perubahan Tegangan Output." },
  { "en": "Apa Itu 'Proses Common-Mode Rejection'?", "id": "Menolak Sinyal Yang Sama Di Kedua Input." },
  { "en": "Apa Itu 'Proses Thermal Runaway'?", "id": "Peningkatan Suhu Menyebabkan Peningkatan Arus." },
  { "en": "Apa Itu 'Proses Cuk Conversion'?", "id": "Topologi Konverter Dc-Dc Inverting." },
  { "en": "Apa Itu 'Proses SEPIC (Single-Ended Primary-Inductor Converter)'?", "id": "Konverter Dc-Dc Non-Inverting Buck-Boost." },
  { "en": "Apa Itu 'Proses Z-Source Inverter'?", "id": "Topologi Inverter Dengan Kemampuan Buck-Boost." },
  { "en": "Apa Itu 'Proses Sliding Mode Control'?", "id": "Teknik Kontrol Nonlinier Yang Kuat." },
  { "en": "Apa Itu 'Proses Hysteresis Control'?", "id": "Kontroler Yang Beralih Saat Variabel Keluar Batas." },
  { "en": "Apa Itu 'Proses Clock Domain Crossing (CDC)'?", "id": "Transfer Sinyal Antara Domain Clock Berbeda." },
  { "en": "Apa Itu 'Proses Scan Chain Insertion'?", "id": "Teknik Desain Untuk Pengujian Chip." },
  { "en": "Apa Itu 'Proses Formal Equivalence Checking'?", "id": "Memverifikasi Kesetaraan Logis Dua Desain." },
  { "en": "Apa Itu 'Proses Stiction (MEMS)'?", "id": "Kecenderungan Permukaan Mikro Melekat." },
  { "en": "Apa Itu 'Proses Pull-In Voltage Effect'?", "id": "Tegangan Yang Menyebabkan Aktuator Mems Runtuh." },
  { "en": "Apa Itu 'Proses Resonant Frequency Tuning'?", "id": "Menyesuaikan Frekuensi Resonansi Perangkat." },
  { "en": "Apa Itu 'Proses Lock-In Amplification'?", "id": "Mengekstrak Sinyal Ac Dari Derau." },
  { "en": "Apa Itu 'Proses Boxcar Averaging'?", "id": "Teknik Pengurangan Derau Sinyal Berulang." },
  { "en": "Apa Itu 'Proses Deconvolution (Measurement)'?", "id": "Menghilangkan Efek Respon Instrumen." },
  { "en": "Apa Itu 'Proses Motion Compensation'?", "id": "Memanfaatkan Redundansi Temporal Dalam Video." },
  { "en": "Apa Itu 'Proses CABAC (Context-Adaptive Binary Arithmetic Coding)'?", "id": "Bentuk Efisien Entropy Coding Video." },
  { "en": "Apa Itu 'Proses CAVLC (Context-Adaptive Variable-Length Coding)'?", "id": "Bentuk Lain Entropy Coding Video." },
  { "en": "Apa Itu 'Proses Quantization Matrix Application'?", "id": "Menerapkan Kuantisasi Berbeda Pada Frekuensi." },
  { "en": "Apa Itu 'Proses MACD (Moving Average Convergence Divergence)'?", "id": "Indikator Momentum Tren Dalam Analisis Teknis." },
  { "en": "Apa Itu 'Proses RSI (Relative Strength Index)'?", "id": "Indikator Momentum Osilator." },
  { "en": "Apa Itu 'Proses Bollinger Bands Calculation'?", "id": "Menghitung Pita Volatilitas Di Sekitar Rata-Rata." },
  { "en": "Apa Itu 'Proses Psychoacoustic Masking'?", "id": "Satu Suara Membuat Suara Lain Terdengar." },
  { "en": "Apa Itu 'Proses Critical Band Analysis'?", "id": "Menganalisis Suara Berdasarkan Filter Auditori." },
  { "en": "Apa Itu 'Proses HRTF (Head-Related Transfer Function) Measurement'?", "id": "Mengukur Bagaimana Telinga Memfilter Suara." },
  { "en": "Apa Itu 'Proses Interaural Time Difference (ITD)'?", "id": "Perbedaan Waktu Tiba Suara Di Telinga." },
  { "en": "Apa Itu 'Proses Interaural Level Difference (ILD)'?", "id": "Perbedaan Level Suara Di Antara Telinga." },
  { "en": "Apa Itu 'Proses Doppler Effect'?", "id": "Perubahan Frekuensi Akibat Gerakan Sumber." },
  { "en": "Apa Itu 'Proses Gibbs Phenomenon'?", "id": "Overshoot Dekat Diskontinuitas Dalam Deret Fourier." },
  { "en": "Apa Itu 'Proses Aliasing'?", "id": "Distorsi Akibat Sampling Di Bawah Laju Nyquist." },
  { "en": "Apa Itu 'Proses Spectral Leakage'?", "id": "Penyebaran Energi Spektral Akibat Jendela." },
  { "en": "Apa Itu 'Proses Scalloping Loss'?", "id": "Kehilangan Amplitudo Dalam Analisis Fft." },
  { "en": "Apa Itu 'Proses Picket-Fence Effect'?", "id": "Kesalahan Melihat Spektrum Melalui Jendela." },
  { "en": "Apa Itu 'Proses Zero-Forcing Equalization'?", "id": "Ekualisasi Yang Membalikkan Respon Kanal." },
  { "en": "Apa Itu 'Proses MMSE (Minimum Mean Square Error) Equalization'?", "id": "Ekualisasi Yang Meminimalkan Kesalahan Kuadrat." },
  { "en": "Apa Itu 'Proses Decision Feedback Equalization (DFE)'?", "id": "Ekualisasi Nonlinier Menggunakan Keputusan Lalu." },
  { "en": "Apa Itu 'Proses Blind Equalization'?", "id": "Ekualisasi Tanpa Menggunakan Sinyal Latihan." },
  { "en": "Apa Itu 'Proses Constant Modulus Algorithm (CMA)'?", "id": "Algoritma Ekualisasi Buta Populer." },
  { "en": "Apa Itu 'Proses Eye Opening'?", "id": "Membuka Diagram Mata Untuk Meningkatkan Kinerja." },
  { "en": "Apa Itu 'Proses Intersymbol Interference (ISI)'?", "id": "Gangguan Satu Simbol Pada Simbol Berikutnya." },
  { "en": "Apa Itu 'Proses Nyquist ISI Criterion'?", "id": "Kriteria Desain Pulsa Untuk Isi Nol." },
  { "en": "Apa Itu 'Proses Raised-Cosine Filtering'?", "id": "Filter Pembentuk Pulsa Untuk Menghilangkan Isi." },
  { "en": "Apa Itu 'Proses Root-Raised-Cosine (RRC) Filtering'?", "id": "Filter Yang Digunakan Di Pemancar Penerima." },
  { "en": "Apa Itu 'Proses Pulse Shaping'?", "id": "Membentuk Pulsa Sinyal Untuk Efisiensi Spektral." },
  { "en": "Apa Itu 'Proses Symbol Timing Recovery'?", "id": "Menemukan Momen Terbaik Untuk Mengambil Sampel." },
  { "en": "Apa Itu 'Proses Gardner Timing Recovery'?", "id": "Algoritma Pemulihan Waktu Tanpa Data." },
  { "en": "Apa Itu 'Proses Mueller and Müller Timing Recovery'?", "id": "Algoritma Pemulihan Waktu Berbasis Keputusan." },
  { "en": "Apa Itu 'Proses Carrier Phase Recovery'?", "id": "Memulihkan Fasa Gelombang Pembawa." },
  { "en": "Apa Itu 'Proses Costas Loop'?", "id": "Sirkuit Pll Untuk Pemulihan Pembawa." },
  { "en": "Apa Itu 'Proses Squaring Loop'?", "id": "Teknik Pemulihan Pembawa Sederhana." },
  { "en": "Apa Itu 'Proses Frequency Offset Estimation'?", "id": "Memperkirakan Perbedaan Frekuensi Pembawa." },
  { "en": "Apa Itu 'Proses Frame Synchronization'?", "id": "Mendeteksi Awal Dari Sebuah Frame Data." },
  { "en": "Apa Itu 'Proses Packet Detection'?", "id": "Mendeteksi Keberadaan Paket Data." },
  { "en": "Apa Itu 'Proses Preamble Correlation'?", "id": "Mencari Pola Preamble Dalam Sinyal." },
  { "en": "Apa Itu 'Proses Channel Estimation'?", "id": "Memperkirakan Efek Kanal Komunikasi." },
  { "en": "Apa Itu 'Proses Training Sequence Based Estimation'?", "id": "Estimasi Kanal Menggunakan Sinyal Dikenal." },
  { "en": "Apa Itu 'Proses Blind Channel Estimation'?", "id": "Estimasi Kanal Tanpa Sinyal Dikenal." },
  { "en": "Apa Itu 'Proses Amplitude Shift Keying (ASK)'?", "id": "Modulasi Digital Menggunakan Amplitudo." },
  { "en": "Apa Itu 'Proses Frequency Shift Keying (FSK)'?", "id": "Modulasi Digital Menggunakan Frekuensi." },
  { "en": "Apa Itu 'Proses Phase Shift Keying (PSK)'?", "id": "Modulasi Digital Menggunakan Fasa." },
  { "en": "Apa Itu 'Proses Differential PSK (DPSK)'?", "id": "Psk Yang Mengkode Data Dalam Perubahan Fasa." },
  { "en": "Apa Itu 'Proses Quadrature PSK (QPSK)'?", "id": "Psk Yang Menggunakan Empat Titik Fasa." },
  { "en": "Apa Itu 'Proses Offset QPSK (OQPSK)'?", "id": "Varian Qpsk Dengan Transisi Amplitudo Rendah." },
  { "en": "Apa Itu 'Proses Minimum Shift Keying (MSK)'?", "id": "Jenis Modulasi Fsk Fasa Kontinu." },
  { "en": "Apa Itu 'Proses Gaussian MSK (GMSK)'?", "id": "Msk Dengan Filter Gaussian Untuk Efisiensi." },
  { "en": "Apa Itu 'Proses Trellis Coded Modulation (TCM)'?", "id": "Menggabungkan Pengkodean Dan Modulasi." },
  { "en": "Apa Itu 'Proses Ungerboeck Set Partitioning'?", "id": "Aturan Kunci Dalam Desain Tcm." },
  { "en": "Apa Itu 'Proses Orthogonal Frequency-Division Multiplexing (OFDM)'?", "id": "Teknik Modulasi Multi-Carrier." },
  { "en": "Apa Itu 'Proses Cyclic Prefix Insertion'?", "id": "Menambahkan Awalan Siklik Dalam Sinyal Ofdm." },
  { "en": "Apa Itu 'Proses Peak-to-Average Power Ratio (PAPR) Reduction'?", "id": "Mengurangi Rasio Daya Puncak Dalam Ofdm." },
  { "en": "Apa Itu 'Proses Single-Carrier FDMA (SC-FDMA)'?", "id": "Skema Uplink Mirip Ofdm Dalam Lte." },
  { "en": "Apa Itu 'Proses Rake Receiver'?", "id": "Penerima Untuk Melawan Efek Multipath." },
  { "en": "Apa Itu 'Proses Maximal Ratio Combining (MRC)'?", "id": "Teknik Penggabungan Sinyal Diversity Optimal." },
  { "en": "Apa Itu 'Proses Equal Gain Combining (EGC)'?", "id": "Teknik Penggabungan Sinyal Diversity Sederhana." },
  { "en": "Apa Itu 'Proses Selection Combining (SC)'?", "id": "Memilih Sinyal Terbaik Dari Beberapa Cabang." },
  { "en": "Apa Itu 'Proses Space-Time Coding (STC)'?", "id": "Pengkodean Data Melintasi Ruang Dan Waktu." },
  { "en": "Apa Itu 'Proses Alamouti Code'?", "id": "Kode Ruang-Waktu Sederhana Untuk Dua Antena." },
  { "en": "Apa Itu 'Proses Spatial Multiplexing'?", "id": "Mengirim Aliran Data Paralel Melalui Mimo." },
  { "en": "Apa Itu 'Proses V-BLAST (Vertical Bell Labs Layered Space-Time)'?", "id": "Algoritma Deteksi Untuk Multiplexing Spasial." },
  { "en": "Apa Itu 'Proses Singular Value Decomposition (SVD) for MIMO'?", "id": "Memecah Kanal Mimo Menjadi Sub-Kanal Paralel." },
  { "en": "Apa Itu 'Proses Channel State Information (CSI)'?", "id": "Pengetahuan Tentang Karakteristik Kanal." },
  { "en": "Apa Itu 'Proses Limited Feedback'?", "id": "Mengirim Csi Terkuantisasi Kembali Ke Pemancar." },
  { "en": "Apa Itu 'Proses Codebook Design'?", "id": "Merancang Buku Kode Untuk Umpan Balik Terbatas." },
  { "en": "Apa Itu 'Proses Downlink Scheduling'?", "id": "Mengalokasikan Sumber Daya Untuk Pengguna Downlink." },
  { "en": "Apa Itu 'Proses Uplink Scheduling'?", "id": "Mengalokasikan Sumber Daya Untuk Pengguna Uplink." },
  { "en": "Apa Itu 'Proses Proportional Fair Scheduling'?", "id": "Algoritma Penjadwalan Yang Menyeimbangkan Keadilan." },
  { "en": "Apa Itu 'Proses Round-Robin Scheduling'?", "id": "Memberi Setiap Pengguna Giliran Yang Sama." },
  { "en": "Apa Itu 'Proses Max-Min Fair Scheduling'?", "id": "Memaksimalkan Laju Data Pengguna Terlemah." },
  { "en": "Apa Itu 'Proses Admission Control'?", "id": "Mengontrol Jumlah Pengguna Dalam Jaringan." },
  { "en": "Apa Itu 'Proses Congestion Control'?", "id": "Mencegah Kemacetan Dalam Jaringan Data." },
  { "en": "Apa Itu 'Proses Flow Control'?", "id": "Mengatur Laju Data Antara Pengirim Penerima." },
  { "en": "Apa Itu 'Proses Sliding Window Protocol'?", "id": "Protokol Kontrol Aliran Dan Kesalahan." },
  { "en": "Apa Itu 'Proses Go-Back-N ARQ'?", "id": "Protokol Jendela Geser." },
  { "en": "Apa Itu 'Proses Selective Repeat ARQ'?", "id": "Protokol Jendela Geser Yang Lebih Efisien." },
  { "en": "Apa Itu 'Proses Photorefractivity'?", "id": "Perubahan Indeks Bias Optik Akibat Cahaya." },
  { "en": "Apa Itu 'Proses Optical Rectification'?", "id": "Menghasilkan Medan Listrik Dc Dari Cahaya." },
  { "en": "Apa Itu 'Proses Optical Parametric Amplification'?", "id": "Penguatan Sinyal Cahaya Dalam Kristal Nonlinier." },
  { "en": "Apa Itu 'Proses Cavitation'?", "id": "Pembentukan Gelembung Uap Dalam Cairan." },
  { "en": "Apa Itu 'Proses Transduction'?", "id": "Konversi Energi Dari Satu Bentuk Ke Bentuk Lain." },
  { "en": "Apa Itu 'Proses Acoustic Levitation'?", "id": "Mengambangkan Objek Menggunakan Gelombang Suara." },
  { "en": "Apa Itu 'Proses Transient Stability'?", "id": "Kemampuan Sistem Tenaga Kembali Stabil." },
  { "en": "Apa Itu 'Proses Voltage Collapse'?", "id": "Penurunan Tegangan Progresif Tak Terkendali." },
  { "en": "Apa Itu 'Proses Subsynchronous Resonance'?", "id": "Osilasi Frekuensi Rendah Dalam Sistem Tenaga." },
  { "en": "Apa Itu 'Proses IKE (Internet Key Exchange)'?", "id": "Protokol Untuk Menyiapkan Koneksi Ipsec Aman." },
  { "en": "Apa Itu 'Proses Digital Watermarking'?", "id": "Menyematkan Informasi Hak Cipta Tak Terlihat." },
  { "en": "Apa Itu 'Proses Blockchain Consensus'?", "id": "Proses Node Jaringan Mencapai Kesepakatan." },
  { "en": "Apa Itu 'Proses Dekatron Tube Operation'?", "id": "Tabung Penghitung Dekade Berisi Gas." },
  { "en": "Apa Itu 'Proses Delay-Line Memory'?", "id": "Menyimpan Data Sebagai Gelombang Dalam Medium." },
  { "en": "Apa Itu 'Proses Core Rope Memory'?", "id": "Memori Read-Only Awal Yang Ditenun." },
  { "en": "Apa Itu 'Proses Thomson Effect'?", "id": "Pemanasan Atau Pendinginan Konduktor." },
  { "en": "Apa Itu 'Proses Magnetic Recording'?", "id": "Menyimpan Data Dengan Memagnetisasi Medium." },
  { "en": "Apa Itu 'Proses Electron Tunneling (SSD)'?", "id": "Proses Menulis Data Ke Memori Flash." },
  { "en": "Apa Itu 'Proses Optical Disc Reading'?", "id": "Membaca Data Menggunakan Sinar Laser." },
  { "en": "Apa Itu 'Proses Kalman Smoothing'?", "id": "Memperhalus Estimasi Kalman Menggunakan Data Masa Depan." },
  { "en": "Apa Itu 'Proses Particle Swarm Optimization'?", "id": "Algoritma Optimisasi Terinspirasi Perilaku Kawanan." },
  { "en": "Apa Itu 'Proses Reinforcement Learning State-Action Cycle'?", "id": "Siklus Observasi, Aksi, Dan Reward." },
  { "en": "Apa Itu 'Proses Bus Mastering'?", "id": "Perangkat Mengambil Alih Kontrol Bus Sistem." },
  { "en": "Apa Itu 'Proses Direct Memory Access (DMA) Transfer'?", "id": "Transfer Data Tanpa Melibatkan Cpu." },
  { "en": "Apa Itu 'Proses Cache Write-Through'?", "id": "Menulis Data Ke Cache Dan Memori Bersamaan." },
  { "en": "Apa Itu 'Proses Cache Write-Back'?", "id": "Menulis Data Ke Cache, Memperbarui Memori Nanti." },
  { "en": "Apa Itu 'Proses Cache Eviction'?", "id": "Menghapus Data Dari Cache Membuat Ruang." },
  { "en": "Apa Itu 'Proses Speculative Execution'?", "id": "Mengeksekusi Instruksi Sebelum Dibutuhkan." },
  { "en": "Apa Itu 'Proses Out-of-Order Execution'?", "id": "Mengeksekusi Instruksi Tidak Sesuai Urutan Program." },
  { "en": "Apa Itu 'Proses Register Renaming'?", "id": "Menghilangkan Dependensi Palsu Antar Instruksi." },
  { "en": "Apa Itu 'Proses Microcode Execution'?", "id": "Menerjemahkan Instruksi Kompleks Menjadi Operasi Mikro." },
  { "en": "Apa Itu 'Proses System Management Mode (SMM)'?", "id": "Mode Operasi Prosesor Untuk Manajemen Sistem." },
  { "en": "Apa Itu 'Proses Virtual Memory Paging'?", "id": "Mengelola Memori Virtual Menggunakan Halaman." },
  { "en": "Apa Itu 'Proses Page Fault Handling'?", "id": "Menangani Akses Ke Halaman Memori." },
  { "en": "Apa Itu 'Proses Memory Segmentation'?", "id": "Membagi Memori Menjadi Segmen-Segmen." },
  { "en": "Apa Itu 'Proses Translation Lookaside Buffer (TLB)'?", "id": "Cache Untuk Terjemahan Alamat Virtual." },
  { "en": "Apa Itu 'Proses Interrupt Vectoring'?", "id": "Mengarahkan Interupsi Ke Handler Yang Tepat." },
  { "en": "Apa Itu 'Proses Non-Maskable Interrupt (NMI)'?", "id": "Interupsi Prioritas Tinggi Yang Tidak Dapat Diabaikan." },
  { "en": "Apa Itu 'Proses System Call'?", "id": "Program Meminta Layanan Dari Kernel." },
  { "en": "Apa Itu 'Proses Kernel Mode Switching'?", "id": "Beralih Ke Mode Operasi Istimewa." },
  { "en": "Apa Itu 'Proses User Mode Switching'?", "id": "Beralih Kembali Ke Mode Operasi Terbatas." },
  { "en": "Apa Itu 'Proses Thread Synchronization'?", "id": "Mengkoordinasikan Eksekusi Beberapa Thread." },
  { "en": "Apa Itu 'Proses Atomic Compare-and-Swap (CAS)'?", "id": "Operasi Atomik Untuk Sinkronisasi Bebas Kunci." },
  { "en": "Apa Itu 'Proses Memory Barrier'?", "id": "Memastikan Urutan Operasi Memori Yang Benar." },
  { "en": "Apa Itu 'Proses Spinlock'?", "id": "Kunci Yang Menyebabkan Thread Menunggu Aktif." },
  { "en": "Apa Itu 'Proses Dead Code Elimination'?", "id": "Optimisasi Kompiler Menghapus Kode Tak Terpakai." },
  { "en": "Apa Itu 'Proses Loop Unrolling'?", "id": "Optimisasi Kompiler Menggandakan Badan Loop." },
  { "en": "Apa Itu 'Proses Inlining'?", "id": "Optimisasi Kompiler Mengganti Panggilan Fungsi." },
  { "en": "Apa Itu 'Proses Just-In-Time (JIT) Compilation'?", "id": "Kompilasi Kode Selama Eksekusi." },
  { "en": "Apa Itu 'Proses Ahead-of-Time (AOT) Compilation'?", "id": "Kompilasi Kode Sebelum Eksekusi." },
  { "en": "Apa Itu 'Proses Dynamic Dispatch'?", "id": "Memilih Implementasi Metode Saat Runtime." },
  { "en": "Apa Itu 'Proses Static Dispatch'?", "id": "Memilih Implementasi Metode Saat Kompilasi." },
  { "en": "Apa Itu 'Proses Type Inference'?", "id": "Kompiler Menyimpulkan Tipe Data Secara Otomatis." },
  { "en": "Apa Itu 'Proses Code Generation (Compiler)'?", "id": "Menghasilkan Kode Mesin Dari Representasi Antara." },
  { "en": "Apa Itu 'Proses Lexical Analysis'?", "id": "Mengubah Kode Sumber Menjadi Token." },
  { "en": "Apa Itu 'Proses Parsing (Syntax Analysis)'?", "id": "Menganalisis Struktur Sintaksis Token." },
  { "en": "Apa Itu 'Proses Abstract Syntax Tree (AST) Generation'?", "id": "Membuat Representasi Pohon Dari Kode." },
  { "en": "Apa Itu 'Proses Semantic Analysis'?", "id": "Memeriksa Aturan Semantik Bahasa." },
  { "en": "Apa Itu 'Proses Intermediate Representation (IR) Generation'?", "id": "Membuat Representasi Kode Internal." },
  { "en": "Apa Itu 'Proses Link Time Optimization (LTO)'?", "id": "Optimisasi Lintas File Objek." },
  { "en": "Apa Itu 'Proses Profile-Guided Optimization (PGO)'?", "id": "Optimisasi Berdasarkan Data Kinerja Runtime." },
  { "en": "Apa Itu 'Proses Symbol Resolution'?", "id": "Menemukan Definisi Simbol Selama Linking." },
  { "en": "Apa Itu 'Proses Relocation'?", "id": "Menyesuaikan Alamat Kode Setelah Linking." },
  { "en": "Apa Itu 'Proses Dynamic Linking'?", "id": "Linking Pustaka Bersama Saat Runtime." },
  { "en": "Apa Itu 'Proses Static Linking'?", "id": "Menyalin Kode Pustaka Ke Dalam Eksekusi." },
  { "en": "Apa Itu 'Proses Power-On Self-Test (POST)'?", "id": "Diagnostik Awal Saat Komputer Dinyalakan." },
  { "en": "Apa Itu 'Proses BIOS (Basic Input/Output System) Initialization'?", "id": "Inisialisasi Perangkat Keras Awal." },
  { "en": "Apa Itu 'Proses UEFI (Unified Extensible Firmware Interface) Boot'?", "id": "Proses Boot Modern Menggantikan Bios." },
  { "en": "Apa Itu 'Proses Master Boot Record (MBR) Loading'?", "id": "Memuat Sektor Boot Pertama Dari Disk." },
  { "en": "Apa Itu 'Proses GUID Partition Table (GPT) Parsing'?", "id": "Membaca Skema Partisi Disk Modern." },
  { "en": "Apa Itu 'Proses Operating System Loading'?", "id": "Memuat Kernel Sistem Operasi Ke Memori." },
  { "en": "Apa Itu 'Proses Kernel Initialization'?", "id": "Inisialisasi Komponen Inti Sistem Operasi." },
  { "en": "Apa Itu 'Proses Driver Loading'?", "id": "Memuat Driver Perangkat Keras Ke Kernel." },
  { "en": "Apa Itu 'Proses User Session Logon'?", "id": "Proses Pengguna Masuk Ke Sistem." },
  { "en": "Apa Itu 'Proses Service Startup'?", "id": "Memulai Layanan Latar Belakang Sistem Operasi." },
  { "en": "Apa Itu 'Proses Hot Swapping'?", "id": "Mengganti Komponen Tanpa Mematikan Sistem." },
  { "en": "Apa Itu 'Proses Plug and Play (PnP)'?", "id": "Konfigurasi Perangkat Keras Otomatis." },
  { "en": "Apa Itu 'Proses ACPI (Advanced Configuration and Power Interface)'?", "id": "Manajemen Daya Tingkat Lanjut." },
  { "en": "Apa Itu 'Proses Thermal Management'?", "id": "Mengontrol Suhu Sistem Elektronik." },
  { "en": "Apa Itu 'Proses Fan Speed Control'?", "id": "Menyesuaikan Kecepatan Kipas Pendingin." },
  { "en": "Apa Itu 'Proses Data Migration'?", "id": "Memindahkan Data Antara Sistem Penyimpanan." },
  { "en": "Apa Itu 'Proses Data Archiving'?", "id": "Menyimpan Data Jangka Panjang." },
  { "en": "Apa Itu 'Proses Data Purging'?", "id": "Menghapus Data Secara Permanen." },
  { "en": "Apa Itu 'Proses Data Backup'?", "id": "Membuat Salinan Data Untuk Pemulihan." },
  { "en": "Apa Itu 'Proses Data Restoration'?", "id": "Mengembalikan Data Dari Cadangan." },
  { "en": "Apa Itu 'Proses Disaster Recovery'?", "id": "Proses Memulihkan Operasi Setelah Bencana." },
  { "en": "Apa Itu 'Proses Business Continuity Planning'?", "id": "Merencanakan Agar Operasi Tetap Berjalan." },
  { "en": "Apa Itu 'Proses High Availability (HA) Clustering'?", "id": "Memastikan Layanan Tetap Tersedia." },
  { "en": "Apa Itu 'Proses Fault Tolerance'?", "id": "Kemampuan Sistem Beroperasi Meski Ada Kegagalan." },
  { "en": "Apa Itu 'Proses Redundancy'?", "id": "Menyediakan Komponen Cadangan Untuk Keandalan." },
  { "en": "Apa Itu 'Proses RAID (Redundant Array of Independent Disks)'?", "id": "Menggabungkan Beberapa Disk Untuk Kinerja." },
  { "en": "Apa Itu 'Proses Disk Striping (RAID 0)'?", "id": "Menulis Data Tersebar Di Beberapa Disk." },
  { "en": "Apa Itu 'Proses Disk Mirroring (RAID 1)'?", "id": "Menyalin Data Yang Sama Ke Disk Lain." },
  { "en": "Apa Itu 'Proses Distributed Parity (RAID 5)'?", "id": "Menyebar Data Paritas Di Seluruh Disk." },
  { "en": "Apa Itu 'Proses Data Deduplication'?", "id": "Menghilangkan Salinan Data Yang Berulang." },
  { "en": "Apa Itu 'Proses Synchrophasor Measurement'?", "id": "Mengukur Magnitudo Dan Fasa Tegangan Jaringan." },
  { "en": "Apa Itu 'Proses Smart Grid Self-Healing'?", "id": "Jaringan Listrik Memperbaiki Diri Secara Otomatis." },
  { "en": "Apa Itu 'Proses Demand-Side Management'?", "id": "Mempengaruhi Penggunaan Listrik Sisi Pelanggan." },
  { "en": "Apa Itu 'Proses Gain Scheduling'?", "id": "Menyesuaikan Parameter Kontroler Berdasarkan Kondisi." },
  { "en": "Apa Itu 'Proses Feed-Forward Control'?", "id": "Mengantisipasi Gangguan Sebelum Mempengaruhi Sistem." },
  { "en": "Apa Itu 'Proses Cascade Control'?", "id": "Struktur Kontrol Dengan Loop Bertingkat." },
  { "en": "Apa Itu 'Proses Orbital Mechanics Calculation'?", "id": "Menghitung Gerakan Satelit Di Orbit." },
  { "en": "Apa Itu 'Proses Satellite Station-Keeping'?", "id": "Menjaga Satelit Tetap Di Orbitnya." },
  { "en": "Apa Itu 'Proses Telemetry/Telecommand Operation'?", "id": "Mengirim Perintah Dan Menerima Data Satelit." },
  { "en": "Apa Itu 'Proses Beat Detection'?", "id": "Mendeteksi Denyut Atau Tempo Dalam Musik." },
  { "en": "Apa Itu 'Proses Chord Recognition'?", "id": "Mengenali Akord Harmonik Dalam Audio." },
  { "en": "Apa Itu 'Proses Source Separation (Audio)'?", "id": "Memisahkan Instrumen Individual Dari Campuran." },
  { "en": "Apa Itu 'Proses EMG (Electromyography) Signal Processing'?", "id": "Menganalisis Sinyal Listrik Dari Otot." },
  { "en": "Apa Itu 'Proses EOG (Electrooculography)'?", "id": "Mengukur Gerakan Mata Dengan Sinyal Listrik." },
  { "en": "Apa Itu 'Proses Pacemaker Operation'?", "id": "Mengatur Ritme Jantung Dengan Pulsa Listrik." },
  { "en": "Apa Itu 'Proses Saccadic Eye Movement'?", "id": "Gerakan Mata Cepat Antara Titik Fiksasi." },
  { "en": "Apa Itu 'Proses Auditory Brainstem Response (ABR)'?", "id": "Respon Saraf Pendengaran Terhadap Suara." },
  { "en": "Apa Itu 'Proses Cognitive Load Measurement'?", "id": "Mengukur Beban Mental Seseorang." },
  { "en": "Apa Itu 'Proses CVI (Chemical Vapor Infiltration)'?", "id": "Menginfiltrasi Matriks Berpori Dengan Uap." },
  { "en": "Apa Itu 'Proses Sol-Gel Synthesis'?", "id": "Membuat Material Padat Dari Larutan Koloid." },
  { "en": "Apa Itu 'Proses EIS (Electrochemical Impedance Spectroscopy)'?", "id": "Menganalisis Properti Elektrokimia Dengan Impedansi." },
  { "en": "Apa Itu 'Proses Boolean Satisfiability (SAT)'?", "id": "Menentukan Apakah Formula Logika Bisa Benar." },
  { "en": "Apa Itu 'Proses Binary Decision Diagram (BDD)'?", "id": "Representasi Grafis Untuk Fungsi Boolean." },
  { "en": "Apa Itu 'Proses Model Checking'?", "id": "Verifikasi Formal Model Sistem." },
  { "en": "Apa Itu 'Proses Temporal Logic'?", "id": "Logika Untuk Penalaran Tentang Waktu." },
  { "en": "Apa Itu 'Proses State Machine Synthesis'?", "id": "Membuat Sirkuit Dari Deskripsi Mesin Keadaan." },
  { "en": "Apa Itu 'Proses Logic Minimization'?", "id": "Menyederhanakan Ekspresi Logika Boolean." },
  { "en": "Apa Itu 'Proses Karnaugh Map (K-Map)'?", "id": "Metode Grafis Untuk Minimisasi Logika." },
  { "en": "Apa Itu 'Proses Quine-McCluskey Algorithm'?", "id": "Metode Tabular Untuk Minimisasi Logika." },
  { "en": "Apa Itu 'Proses Hazard Detection and Elimination'?", "id": "Mendeteksi Dan Menghilangkan Glitch Logika." },
  { "en": "Apa Itu 'Proses Arithmetic Logic Unit (ALU) Operation'?", "id": "Melakukan Operasi Aritmetika Dan Logika." },
  { "en": "Apa Itu 'Proses Floating Point Unit (FPU) Operation'?", "id": "Melakukan Operasi Aritmetika Titik Mengambang." },
  { "en": "Apa Itu 'Proses Single Instruction, Multiple Data (SIMD)'?", "id": "Satu Instruksi Dijalankan Pada Banyak Data." },
  { "en": "Apa Itu 'Proses Multiple Instruction, Multiple Data (MIMD)'?", "id": "Banyak Instruksi Pada Banyak Data." },
  { "en": "Apa Itu 'Proses Very Long Instruction Word (VLIW)'?", "id": "Arsitektur Prosesor Dengan Instruksi Sangat Panjang." },
  { "en": "Apa Itu 'Proses Systolic Array'?", "id": "Jaringan Prosesor Untuk Komputasi Paralel." },
  { "en": "Apa Itu 'Proses Content-Addressable Memory (CAM)'?", "id": "Memori Yang Dicari Berdasarkan Konten." },
  { "en": "Apa Itu 'Proses Ternary CAM (TCAM)'?", "id": "Cam Yang Mendukung Keadaan 'Don't Care'." },
  { "en": "Apa Itu 'Proses Network-on-Chip (NoC)'?", "id": "Infrastruktur Komunikasi Pada Sebuah Chip." },
  { "en": "Apa Itu 'Proses Packet Routing (NoC)'?", "id": "Merutekan Paket Data Di Dalam Chip." },
  { "en": "Apa Itu 'Proses Flow Control (NoC)'?", "id": "Mengatur Aliran Data Di Dalam Chip." },
  { "en": "Apa Itu 'Proses 3D IC (Integrated Circuit) Stacking'?", "id": "Menumpuk Beberapa Chip Secara Vertikal." },
  { "en": "Apa Itu 'Proses Through-Silicon Via (TSV)'?", "id": "Koneksi Vertikal Melalui Wafer Silikon." },
  { "en": "Apa Itu 'Proses System in Package (SiP)'?", "id": "Mengintegrasikan Beberapa Chip Dalam Satu Kemasan." },
  { "en": "Apa Itu 'Proses Chiplet Integration'?", "id": "Menggabungkan Chiplet Kecil Untuk Membangun Prosesor." },
  { "en": "Apa Itu 'Proses Wafer-Level Packaging (WLP)'?", "id": "Mengemas Chip Saat Masih Di Wafer." },
  { "en": "Apa Itu 'Proses Fan-Out Wafer-Level Packaging (FOWLP)'?", "id": "Teknik Pengemasan Lanjutan Untuk Lebih Banyak I/O." },
  { "en": "Apa Itu 'Proses Ball Grid Array (BGA) Mounting'?", "id": "Memasang Kemasan Chip Menggunakan Bola Timah." },
  { "en": "Apa Itu 'Proses Flip-Chip Bonding'?", "id": "Memasang Chip Terbalik Langsung Ke Papan." },
  { "en": "Apa Itu 'Proses Underfill'?", "id": "Mengisi Celah Di Bawah Chip." },
  { "en": "Apa Itu 'Proses Photolithography'?", "id": "Proses Inti Dalam Fabrikasi Semikonduktor." },
  { "en": "Apa Itu 'Proses Immersion Lithography'?", "id": "Litografi Menggunakan Cairan Antara Lensa Dan Wafer." },
  { "en": "Apa Itu 'Proses Extreme Ultraviolet (EUV) Lithography'?", "id": "Litografi Generasi Berikutnya Menggunakan Cahaya Euv." },
  { "en": "Apa Itu 'Proses Multi-Patterning'?", "id": "Menggunakan Beberapa Langkah Litografi." },
  { "en": "Apa Itu 'Proses Optical Proximity Correction (OPC)'?", "id": "Mengubah Pola Masker Untuk Kompensasi Distorsi." },
  { "en": "Apa Itu 'Proses Phase-Shift Mask (PSM)'?", "id": "Masker Litografi Yang Menggunakan Interferensi Fasa." },
  { "en": "Apa Itu 'Proses Reactive-Ion Etching (RIE)'?", "id": "Teknik Etching Anisotropik Kering." },
  { "en": "Apa Itu 'Proses Deep RIE (DRIE)'?", "id": "Etching Sangat Dalam Untuk Mems." },
  { "en": "Apa Itu 'Proses Plasma Ashing'?", "id": "Menghilangkan Photoresist Menggunakan Plasma Oksigen." },
  { "en": "Apa Itu 'Proses Wet Etching'?", "id": "Etching Menggunakan Reagen Kimia Cair." },
  { "en": "Apa Itu 'Proses Isotropic Etching'?", "id": "Etching Dengan Laju Sama Di Semua Arah." },
  { "en": "Apa Itu 'Proses Anisotropic Etching'?", "id": "Etching Dengan Laju Berbeda Di Arah Berbeda." },
  { "en": "Apa Itu 'Proses Selective Etching'?", "id": "Etching Satu Material Lebih Cepat." },
  { "en": "Apa Itu 'Proses Rapid Thermal Annealing (RTA)'?", "id": "Annealing Cepat Menggunakan Lampu Intensitas Tinggi." },
  { "en": "Apa Itu 'Proses Czochralski (CZ) Crystal Growth'?", "id": "Metode Menumbuhkan Ingot Silikon Kristal Tunggal." },
  { "en": "Apa Itu 'Proses Float-Zone (FZ) Silicon Growth'?", "id": "Metode Menumbuhkan Silikon Kemurnian Sangat Tinggi." },
  { "en": "Apa Itu 'Proses Gettering'?", "id": "Menghilangkan Kontaminasi Logam Dari Wafer." },
  { "en": "Apa Itu 'Proses Silicidation'?", "id": "Membentuk Silisida Logam Untuk Kontak Resistansi Rendah." },
  { "en": "Apa Itu 'Proses Salicide (Self-Aligned Silicide)'?", "id": "Proses Silisida Yang Menyelaraskan Diri." },
  { "en": "Apa Itu 'Proses Planarization'?", "id": "Membuat Permukaan Wafer Datar." },
  { "en": "Apa Itu 'Proses Interconnect Metallization'?", "id": "Membentuk Jalur Logam Yang Menghubungkan Transistor." },
  { "en": "Apa Itu 'Proses Damascene'?", "id": "Proses Fabrikasi Untuk Interkoneksi Tembaga." },
  { "en": "Apa Itu 'Proses Dual Damascene'?", "id": "Membentuk Via Dan Jalur Secara Bersamaan." },
  { "en": "Apa Itu 'Proses Air Gap Dielectric'?", "id": "Menggunakan Udara Sebagai Isulator Antar Jalur." },
  { "en": "Apa Itu 'Proses High-K Dielectric Deposition'?", "id": "Deposisi Isulator Gerbang Konstanta Dielektrik Tinggi." },
  { "en": "Apa Itu 'Proses Metal Gate Integration'?", "id": "Menggunakan Logam Sebagai Elektroda Gerbang." },
  { "en": "Apa Itu 'Proses Strained Silicon'?", "id": "Meregangkan Kisi Silikon Untuk Meningkatkan Mobilitas." },
  { "en": "Apa Itu 'Proses Silicon on Insulator (SOI)'?", "id": "Teknologi Wafer Dengan Lapisan Oksida Terkubur." },
  { "en": "Apa Itu 'Proses FinFET Fabrication'?", "id": "Membuat Transistor Tiga Dimensi." },
  { "en": "Apa Itu 'Proses Gate-All-Around (GAA) FET'?", "id": "Arsitektur Transistor Generasi Berikutnya." },
  { "en": "Apa Itu 'Proses Quantum Dot Synthesis'?", "id": "Membuat Partikel Nano Semikonduktor." },
  { "en": "Apa Itu 'Proses Carbon Nanotube (CNT) Growth'?", "id": "Menumbuhkan Tabung Nano Karbon." },
  { "en": "Apa Itu 'Proses Graphene Exfoliation'?", "id": "Memisahkan Lapisan Graphene Dari Grafit." },
  { "en": "Apa Itu 'Proses MEMS Stiction Prevention'?", "id": "Mencegah Perangkat Mikro Melekat." },
  { "en": "Apa Itu 'Proses Piezoelectric Actuation'?", "id": "Menggunakan Efek Piezoelektrik Untuk Gerakan." },
  { "en": "Apa Itu 'Proses Electrostatic Actuation'?", "id": "Menggunakan Gaya Elektrostatik Untuk Gerakan." },
  { "en": "Apa Itu 'Proses Thermal Actuation'?", "id": "Menggunakan Ekspansi Termal Untuk Gerakan." },
  { "en": "Apa Itu 'Proses Magnetic Actuation'?", "id": "Menggunakan Gaya Magnetik Untuk Gerakan." },
  { "en": "Apa Itu 'Proses Micro-Opto-Electro-Mechanical Systems (MOEMS)'?", "id": "Sistem Mems Yang Memanipulasi Cahaya." },
  { "en": "Apa Itu 'Proses Digital Micromirror Device (DMD)'?", "id": "Perangkat Moems Inti Dalam Proyektor Dlp." },
  { "en": "Apa Itu 'Proses Lab-on-a-Chip (LOC) Operation'?", "id": "Mengintegrasikan Fungsi Laboratorium Dalam Satu Chip." },
  { "en": "Apa Itu 'Proses DNA Microarray'?", "id": "Mengukur Ekspresi Ribuan Gen Sekaligus." },
  { "en": "Apa Itu 'Proses Polymerase Chain Reaction (PCR)'?", "id": "Menggandakan Segmen Dna Secara Eksponensial." },
  { "en": "Apa Itu 'Proses Electroporation'?", "id": "Menggunakan Pulsa Listrik Untuk Memasukkan Dna." },
  { "en": "Apa Itu 'Proses Ion Channel Gating'?", "id": "Proses Kanal Ion Membuka Dan Menutup." },
  { "en": "Apa Itu 'Proses Action Potential Propagation'?", "id": "Perambatan Sinyal Saraf Di Sepanjang Akson." },
  { "en": "Apa Itu 'Proses Josephson Effect'?", "id": "Fenomena Kuantum Dalam Sambungan Superkonduktor." },
  { "en": "Apa Itu 'Proses Quantum Hall Effect'?", "id": "Efek Kuantum Resistansi Hall Terkuantisasi." },
  { "en": "Apa Itu 'Proses Reversible Computing'?", "id": "Komputasi Yang Secara Teoretis Tidak Menghasilkan Panas." },
  { "en": "Apa Itu 'Proses Adiabatic Computing'?", "id": "Komputasi Efisien Energi Dengan Mengubah Keadaan Perlahan." },
  { "en": "Apa Itu 'Proses DNA Computing'?", "id": "Komputasi Menggunakan Molekul Dna." },
  { "en": "Apa Itu 'Proses Cherenkov Radiation'?", "id": "Radiasi Elektromagnetik Dari Partikel Superluminal." },
  { "en": "Apa Itu 'Proses Bremsstrahlung'?", "id": "Radiasi Akibat Perlambatan Partikel Bermuatan." },
  { "en": "Apa Itu 'Proses Synchrotron Radiation'?", "id": "Radiasi Dari Partikel Bermuatan Yang Dibelokkan." },
  { "en": "Apa Itu 'Proses Spherical Convolution'?", "id": "Konvolusi Sinyal Yang Didefinisikan Di Permukaan Bola." },
  { "en": "Apa Itu 'Proses Spherical Harmonic Analysis'?", "id": "Analisis Fourier Untuk Sinyal Di Permukaan Bola." },
  { "en": "Apa Itu 'Proses Polar Codes'?", "id": "Kode Koreksi Kesalahan Yang Mencapai Kapasitas Kanal." },
  { "en": "Apa Itu 'Proses Fountain Codes'?", "id": "Kode Tanpa Laju Untuk Kanal Penghapusan." },
  { "en": "Apa Itu 'Proses Network Coding'?", "id": "Node Jaringan Mencampur Paket Data." },
  { "en": "Apa Itu 'Proses Generative Art'?", "id": "Seni Yang Dibuat Menggunakan Sistem Otonom." },
  { "en": "Apa Itu 'Proses Circuit Bending'?", "id": "Memodifikasi Sirkuit Audio Untuk Suara Baru." },
  { "en": "Apa Itu 'Proses Sonification'?", "id": "Merepresentasikan Data Menggunakan Suara Non-Ucapan." },
  { "en": "Apa Itu 'Proses Spectrum Allocation'?", "id": "Proses Regulasi Mengalokasikan Pita Frekuensi Radio." },
  { "en": "Apa Itu 'Proses Net Neutrality Enforcement'?", "id": "Memastikan Semua Lalu Lintas Internet Diperlakukan Sama." },
  { "en": "Apa Itu 'Proses Technology Standards Adoption'?", "id": "Proses Industri Mengadopsi Standar Bersama." },
  { "en": "Apa Itu 'Proses Polarization Matching'?", "id": "Menyelaraskan Polarisasi Antena Untuk Penerimaan Maksimal." },
  { "en": "Apa Itu 'Proses Droop Control'?", "id": "Metode Berbagi Beban Antara Generator Paralel." },
  { "en": "Apa Itu 'Proses Glitch Analysis'?", "id": "Menganalisis Transisi Palsu Dalam Sinyal Digital." },
  { "en": "Apa Itu 'Proses Metastability'?", "id": "Keadaan Tidak Stabil Dalam Sirkuit Digital." },
  { "en": "Apa Itu 'Proses Synchronizer Design'?", "id": "Merancang Sirkuit Untuk Menangani Sinyal Asinkron." },
  { "en": "Apa Itu 'Proses Arbiter Design'?", "id": "Merancang Sirkuit Untuk Mengatur Akses Sumber Daya." },
  { "en": "Apa Itu 'Proses FIFO (First-In, First-Out) Buffer'?", "id": "Penyangga Data Di Mana Data Pertama Masuk." },
  { "en": "Apa Itu 'Proses LIFO (Last-In, First-Out) Buffer'?", "id": "Penyangga Data Tumpukan (Stack)." },
  { "en": "Apa Itu 'Proses Round-Robin Arbitration'?", "id": "Arbitrasi Yang Memberi Setiap Permintaan Giliran." },
  { "en": "Apa Itu 'Proses Fixed-Priority Arbitration'?", "id": "Arbitrasi Berdasarkan Tingkat Prioritas Tetap." },
  { "en": "Apa Itu 'Proses One-Hot Encoding'?", "id": "Representasi Di Mana Hanya Satu Bit Aktif." },
  { "en": "Apa Itu 'Proses Gray Coding'?", "id": "Pengkodean Di Mana Nilai Berurutan Berbeda Satu Bit." },
  { "en": "Apa Itu 'Proses Hamming Distance Calculation'?", "id": "Menghitung Jumlah Posisi Bit Yang Berbeda." },
  { "en": "Apa Itu 'Proses Error Detection and Correction (EDAC)'?", "id": "Sirkuit Untuk Mendeteksi Dan Memperbaiki Kesalahan." },
  { "en": "Apa Itu 'Proses Galois Field Arithmetic'?", "id": "Aritmetika Bidang Hingga Untuk Kode Koreksi Kesalahan." },
  { "en": "Apa Itu 'Proses Reed-Solomon Coding'?", "id": "Kode Koreksi Kesalahan Berbasis Blok Non-Biner." },
  { "en": "Apa Itu 'Proses BCH (Bose-Chaudhuri-Hocquenghem) Coding'?", "id": "Kelas Kode Koreksi Kesalahan Siklik." },
  { "en": "Apa Itu 'Proses Checksum Calculation'?", "id": "Menghitung Jumlah Data Untuk Verifikasi Integritas." },
  { "en": "Apa Itu 'Proses Cyclic Redundancy Check (CRC)'?", "id": "Teknik Deteksi Kesalahan Berbasis Pembagian Polinomial." },
  { "en": "Apa Itu 'Proses Bit Stuffing'?", "id": "Menyisipkan Bit Untuk Mencegah Pola Bendera." },
  { "en": "Apa Itu 'Proses Escape Sequence'?", "id": "Karakter Yang Mengubah Interpretasi Karakter Berikutnya." },
  { "en": "Apa Itu 'Proses Manchester Encoding'?", "id": "Pengkodean Garis Yang Menggabungkan Clock Dan Data." },
  { "en": "Apa Itu 'Proses Differential Manchester Encoding'?", "id": "Varian Pengkodean Manchester." },
  { "en": "Apa Itu 'Proses Non-Return-to-Zero (NRZ)'?", "id": "Pengkodean Garis Sederhana." },
  { "en": "Apa Itu 'Proses Non-Return-to-Zero Inverted (NRZI)'?", "id": "Varian Nrz." },
  { "en": "Apa Itu 'Proses 4B/5B Encoding'?", "id": "Mengkodekan 4 Bit Data Menjadi Simbol 5 Bit." },
  { "en": "Apa Itu 'Proses 8B/10B Encoding'?", "id": "Mengkodekan 8 Bit Data Menjadi Simbol 10 Bit." },
  { "en": "Apa Itu 'Proses Scrambling (Data)'?", "id": "Mengacak Data Untuk Menghindari Urutan Panjang." },
  { "en": "Apa Itu 'Proses Descrambling'?", "id": "Mengembalikan Data Yang Telah Diacak." },
  { "en": "Apa Itu 'Proses Nyquist Filtering'?", "id": "Pemfilteran Pulsa Untuk Memenuhi Kriteria Nyquist Isi." },
  { "en": "Apa Itu 'Proses Vestigial Sideband (VSB) Modulation'?", "id": "Modulasi Amplitudo Di Mana Satu Sideband Ditekan." },
  { "en": "Apa Itu 'Proses Single-Sideband (SSB) Modulation'?", "id": "Modulasi Amplitudo Dengan Pembawa Dan Satu Sideband." },
  { "en": "Apa Itu 'Proses Quadrature Mirror Filtering (QMF)'?", "id": "Filter Bank Untuk Rekonstruksi Sempurna." },
  { "en": "Apa Itu 'Proses Wavelet Packet Decomposition'?", "id": "Dekomposisi Sinyal Berbasis Wavelet." },
  { "en": "Apa Itu 'Proses Gabor Transform'?", "id": "Analisis Waktu-Frekuensi Menggunakan Jendela Gaussian." },
  { "en": "Apa Itu 'Proses Wigner-Ville Distribution'?", "id": "Representasi Waktu-Frekuensi Kepadatan Energi." },
  { "en": "Apa Itu 'Proses Ambiguity Function'?", "id": "Fungsi Yang Digunakan Dalam Analisis Radar." },
  { "en": "Apa Itu 'Proses Radon Transform'?", "id": "Transformasi Integral Untuk Rekonstruksi Gambar." },
  { "en": "Apa Itu 'Proses Hough Transform'?", "id": "Teknik Deteksi Fitur Untuk Menemukan Bentuk." },
  { "en": "Apa Itu 'Proses Waveform Synthesis'?", "id": "Menghasilkan Bentuk Gelombang Secara Buatan." },
  { "en": "Apa Itu 'Proses Additive Synthesis'?", "id": "Sintesis Suara Dengan Menambahkan Gelombang Sinus." },
  { "en": "Apa Itu 'Proses Subtractive Synthesis'?", "id": "Sintesis Suara Dengan Memfilter Bentuk Gelombang." },
  { "en": "Apa Itu 'Proses Granular Synthesis'?", "id": "Sintesis Suara Dari Potongan Audio Kecil." },
  { "en": "Apa Itu 'Proses Physical Modelling Synthesis'?", "id": "Sintesis Suara Dengan Mensimulasikan Instrumen Fisik." },
  { "en": "Apa Itu 'Proses Pitch Shifting'?", "id": "Mengubah Pitch Audio Tanpa Mengubah Tempo." },
  { "en": "Apa Itu 'Proses Time Stretching'?", "id": "Mengubah Tempo Audio Tanpa Mengubah Pitch." },
  { "en": "Apa Itu 'Proses Vocoding'?", "id": "Menganalisis Dan Mensintesis Suara Manusia." },
  { "en": "Apa Itu 'Proses Linear Predictive Coding (LPC)'?", "id": "Metode Representasi Sinyal Ucapan." },
  { "en": "Apa Itu 'Proses Mel-Frequency Cepstral Coefficients (MFCC)'?", "id": "Fitur Audio Untuk Pengenalan Ucapan." },
  { "en": "Apa Itu 'Proses Dynamic Time Warping (DTW)'?", "id": "Menyelaraskan Dua Sinyal Dengan Kecepatan Bervariasi." },
  { "en": "Apa Itu 'Proses Hidden Markov Model (HMM)'?", "id": "Model Statistik Untuk Sistem Markov." },
  { "en": "Apa Itu 'Proses Gaussian Mixture Model (GMM)'?", "id": "Model Probabilistik Campuran Distribusi Gaussian." },
  { "en": "Apa Itu 'Proses Kalman Tracking'?", "id": "Menggunakan Filter Kalman Untuk Melacak Objek." },
  { "en": "Apa Itu 'Proses Alpha-Beta Filtering'?", "id": "Filter Pelacakan Sederhana." },
  { "en": "Apa Itu 'Proses Multiple Hypothesis Tracking (MHT)'?", "id": "Algoritma Pelacakan Multi-Target." },
  { "en": "Apa Itu 'Proses Joint Probabilistic Data Association (JPDA)'?", "id": "Teknik Asosiasi Data Probabilistik." },
  { "en": "Apa Itu 'Proses Random Finite Set (RFS) Filtering'?", "id": "Pendekatan Statistik Untuk Pelacakan Multi-Target." },
  { "en": "Apa Itu 'Proses Cardinality Balanced Multi-Bernoulli (CBMeMBer)'?", "id": "Filter Rfs Lanjutan." },
  { "en": "Apa Itu 'Proses Information Bottleneck Method'?", "id": "Kompresi Variabel Acak Sambil Mempertahankan Informasi." },
  { "en": "Apa Itu 'Proses Annealed Importance Sampling'?", "id": "Metode Monte Carlo Untuk Menghitung Integral." },
  { "en": "Apa Itu 'Proses Sequential Monte Carlo (SMC)'?", "id": "Kelas Metode Berbasis Partikel." },
  { "en": "Apa Itu 'Proses Approximate Bayesian Computation (ABC)'?", "id": "Kelas Metode Komputasi Bayesian." },
  { "en": "Apa Itu 'Proses Markov Chain Monte Carlo (MCMC)'?", "id": "Kelas Algoritma Untuk Sampling." },
  { "en": "Apa Itu 'Proses Gibbs Sampling'?", "id": "Algoritma Mcmc." },
  { "en": "Apa Itu 'Proses Bayesian Filtering'?", "id": "Estimasi Keadaan Berdasarkan Teorema Bayes." },
  { "en": "Apa Itu 'Proses Grid-Based SLAM'?", "id": "Slam Menggunakan Peta Berbasis Grid." },
  { "en": "Apa Itu 'Proses Graph-Based SLAM'?", "id": "Slam Dengan Membangun Graf Kendala." },
  { "en": "Apa Itu 'Proses Visual Odometry'?", "id": "Memperkirakan Gerakan Kamera Dari Gambar." },
  { "en": "Apa Itu 'Proses Structure from Motion (SfM)'?", "id": "Merekonstruksi Adegan 3d Dari Gambar 2d." },
  { "en": "Apa Itu 'Proses Photogrammetry'?", "id": "Ilmu Pengukuran Dari Foto." },
  { "en": "Apa Itu 'Proses Epipolar Geometry'?", "id": "Geometri Penglihatan Stereo." },
  { "en": "Apa Itu 'Proses Homography Estimation'?", "id": "Memperkirakan Transformasi Proyektif Antar Bidang." },
  { "en": "Apa Itu 'Proses Image Rectification'?", "id": "Mentransformasi Gambar Untuk Korespondensi Horizontal." },
  { "en": "Apa Itu 'Proses Dense Stereo Matching'?", "id": "Menghitung Peta Kedalaman Untuk Setiap Piksel." },
  { "en": "Apa Itu 'Proses Sparse Stereo Matching'?", "id": "Menghitung Peta Kedalaman Untuk Fitur Kunci." },
  { "en": "Apa Itu 'Proses Optical Flow Estimation'?", "id": "Memperkirakan Gerakan Antara Dua Frame." },
  { "en": "Apa Itu 'Proses Lucas-Kanade Method'?", "id": "Algoritma Aliran Optik Diferensial." }




        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
