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


  { "en": "Apa Definisi Dari Medan Magnet?", "id": "Daerah Di Sekitar Magnet." },
  { "en": "Apa Satuan SI (Sistem Internasional) Untuk Medan Magnet?", "id": "Tesla Atau Weber Per Meter Persegi." },
  { "en": "Kutub Apa Yang Saling Tolak Menolak?", "id": "Kutub Yang Sejenis." },
  { "en": "Kutub Apa Yang Saling Tarik Menarik?", "id": "Kutub Yang Berlawanan Jenis." },
  { "en": "Garis Gaya Magnet Keluar Dari Kutub Mana?", "id": "Keluar Dari Kutub Utara." },
  { "en": "Garis Gaya Magnet Masuk Ke Kutub Mana?", "id": "Masuk Ke Kutub Selatan." },
  { "en": "Alat Apa Untuk Mendeteksi Arah Medan Magnet?", "id": "Kompas Magnetik." },
  { "en": "Bumi Memiliki Sifat Apa Secara Magnetik?", "id": "Seperti Magnet Batang Raksasa." },
  { "en": "Siapa Penemu Hubungan Listrik Dan Magnet?", "id": "Hans Christian Oersted." },
  { "en": "Apa Nama Bahan Yang Ditarik Kuat Magnet?", "id": "Bahan Feromagnetik." },
  { "en": "Apa Nama Bahan Yang Ditolak Lemah Magnet?", "id": "Bahan Diamagnetik." },
  { "en": "Apa Nama Bahan Yang Ditarik Lemah Magnet?", "id": "Bahan Paramagnetik." },
  { "en": "Besi Termasuk Jenis Bahan Magnet Apa?", "id": "Bahan Feromagnetik." },
  { "en": "Emas Termasuk Jenis Bahan Magnet Apa?", "id": "Bahan Diamagnetik." },
  { "en": "Aluminium Termasuk Jenis Bahan Magnet Apa?", "id": "Bahan Paramagnetik." },
  { "en": "Apa Simbol Besaran Fisika Medan Magnet?", "id": "Simbol B Besar." },
  { "en": "Apa Itu Garis Gaya Magnet?", "id": "Garis Imajiner Penunjuk Arah Magnet." },
  { "en": "Bagaimana Kerapatan Garis Gaya Pada Kutub?", "id": "Sangat Rapat." },
  { "en": "Di Mana Medan Magnet Paling Kuat?", "id": "Di Bagian Kutub Magnet." },
  { "en": "Apa Hukum Yang Menjelaskan Induksi Elektromagnetik?", "id": "Hukum Faraday." },
  { "en": "Apa Itu Solenoida (Kumparan Kawat)?", "id": "Kawat Melingkar Dialiri Arus." },
  { "en": "Medan Magnet Di Dalam Solenoida Bersifat?", "id": "Homogen Dan Kuat." },
  { "en": "Apa Aturan Untuk Menentukan Arah Medan?", "id": "Kaidah Tangan Kanan." },
  { "en": "Jari Mana Menunjukkan Arah Arus Listrik?", "id": "Ibu Jari Tangan Kanan." },
  { "en": "Jari Mana Menunjukkan Arah Medan Magnet?", "id": "Empat Jari Lainnya." },
  { "en": "Apa Itu Gaya Lorentz?", "id": "Gaya Pada Muatan Bergerak." },
  { "en": "Gaya Lorentz Terjadi Karena Adanya Apa?", "id": "Medan Magnet Dan Arus Listrik." },
  { "en": "Apa Satuan Fluks Magnetik?", "id": "Weber." },
  { "en": "Apa Simbol Untuk Fluks Magnetik?", "id": "Phi Yunani." },
  { "en": "Apakah Monopole (Satu Kutub) Magnet Ada?", "id": "Tidak, Selalu Dipol." },
  { "en": "Jika Magnet Potong Dua, Apa Terjadi?", "id": "Menjadi Dua Magnet Baru." },
  { "en": "Apa Itu Sudut Deklinasi?", "id": "Sudut Antara Utara Sejati, Magnet." },
  { "en": "Apa Itu Sudut Inklinasi?", "id": "Sudut Magnet Dengan Bidang Horizontal." },
  { "en": "Apa Sifat Garis Gaya Magnet?", "id": "Tidak Pernah Saling Berpotongan." },
  { "en": "Medan Magnet Merupakan Besaran Apa?", "id": "Besaran Vektor." },
  { "en": "Apa Itu Elektromagnet?", "id": "Magnet Dari Arus Listrik." },
  { "en": "Bagaimana Cara Memperkuat Elektromagnet?", "id": "Tambah Jumlah Lilitan Kawat." },
  { "en": "Inti Apa Yang Bagus Untuk Elektromagnet?", "id": "Inti Besi Lunak." },
  { "en": "Arus Listrik Menghasilkan Apa Di Sekitarnya?", "id": "Medan Magnet." },
  { "en": "Siapa Perumus Hukum Biot Savart?", "id": "Jean Baptiste Biot, Felix Savart." },
  { "en": "Apa Fungsi Transformator (Trafo)?", "id": "Mengubah Tegangan Listrik AC." },
  { "en": "Transformator Bekerja Berdasarkan Prinsip Apa?", "id": "Induksi Elektromagnetik." },
  { "en": "Apa Itu GGL (Gaya Gerak Listrik) Induksi?", "id": "Beda Potensial Akibat Perubahan Fluks." },
  { "en": "Hukum Lenz Menjelaskan Tentang Apa?", "id": "Arah Arus Induksi." },
  { "en": "Apa Itu Generator Listrik?", "id": "Pengubah Gerak Menjadi Listrik." },
  { "en": "Generator Menggunakan Prinsip Apa?", "id": "Induksi Elektromagnetik." },
  { "en": "Apa Perbedaan Motor Listrik Dan Generator?", "id": "Konversi Energinya Berlawanan." },
  { "en": "Motor Listrik Mengubah Energi Apa?", "id": "Listrik Menjadi Gerak." },
  { "en": "Apa Yang Mempengaruhi Besar Gaya Lorentz?", "id": "Kuat Arus, Medan, Panjang Kawat." },
  { "en": "Rumus Gaya Lorentz Pada Kawat Lurus?", "id": "F Sama Dengan B I L." },
  { "en": "Sudut Apa Yang Memaksimalkan Gaya Lorentz?", "id": "Sembilan Puluh Derajat." },
  { "en": "Jika Arus Sejajar Medan, Gayanya Berapa?", "id": "Nol Atau Tidak Ada Gaya." },
  { "en": "Partikel Bermuatan Diam Di Medan Magnet?", "id": "Tidak Mengalami Gaya Magnet." },
  { "en": "Lintasan Partikel Tegak Lurus Medan Magnet?", "id": "Berbentuk Lingkaran." },
  { "en": "Apa Itu Spektrometer Massa?", "id": "Alat Ukur Massa Atom." },
  { "en": "Siklotron Digunakan Untuk Apa?", "id": "Mempercepat Partikel Bermuatan." },
  { "en": "Aurora Terjadi Karena Apa?", "id": "Interaksi Partikel Surya, Medan Bumi." },
  { "en": "Di Mana Aurora Biasanya Terlihat?", "id": "Di Dekat Kutub Bumi." },
  { "en": "Magnet Permanen Dibuat Dari Apa?", "id": "Baja Atau Campuran Logam." },
  { "en": "Sifat Kemagnetan Bisa Hilang Karena Apa?", "id": "Dipanaskan Atau Dipukul Keras." },
  { "en": "Apa Itu Titik Curie?", "id": "Suhu Hilangnya Sifat Magnet." },
  { "en": "Apakah Tembaga Bisa Dibuat Magnet Permanen?", "id": "Tidak Bisa." },
  { "en": "Apa Itu Domain Magnetik?", "id": "Daerah Magnet Kecil Dalam Bahan." },
  { "en": "Pada Magnet, Bagaimana Arah Domainnya?", "id": "Tersusun Teratur Satu Arah." },
  { "en": "Pada Besi Biasa, Bagaimana Arah Domainnya?", "id": "Acak Ke Segala Arah." },
  { "en": "Cara Membuat Magnet Dengan Gosokan?", "id": "Gosok Satu Arah Saja." },
  { "en": "Cara Membuat Magnet Dengan Induksi?", "id": "Dekatkan Dengan Magnet Kuat." },
  { "en": "Kutub Induksi Berlawanan Atau Sejenis?", "id": "Berlawanan Dengan Kutub Pemicu." },
  { "en": "Apa Itu Histeresis Magnetik?", "id": "Keterlambatan Magnetisasi Bahan." },
  { "en": "Bahan Untuk Membuat Magnet Sementara?", "id": "Besi Lunak." },
  { "en": "Apa Itu Permeabilitas Magnetik?", "id": "Kemampuan Bahan Menghantarkan Fluks." },
  { "en": "Permeabilitas Ruang Hampa Dilambangkan Apa?", "id": "Mu Nol." },
  { "en": "Nilai Mu Nol Adalah?", "id": "Empat Phi Kali Sepuluh Min Tujuh." },
  { "en": "Hukum Ampere Menghubungkan Apa?", "id": "Integral Medan Magnet Dan Arus." },
  { "en": "Arus Searah Menghasilkan Medan Apa?", "id": "Medan Magnet Tetap." },
  { "en": "Arus Bolak Balik Menghasilkan Medan Apa?", "id": "Medan Magnet Berubah Ubah." },
  { "en": "Gelombang Elektromagnetik Terdiri Dari Apa?", "id": "Medan Listrik Dan Magnet." },
  { "en": "Bagaimana Arah Medan Listrik Dan Magnet?", "id": "Saling Tegak Lurus." },
  { "en": "Kecepatan Gelombang Elektromagnetik Sama Dengan?", "id": "Kecepatan Cahaya." },
  { "en": "MRI (Magnetic Resonance Imaging) Pakai Apa?", "id": "Medan Magnet Sangat Kuat." },
  { "en": "Burung Migrasi Memanfaatkan Apa?", "id": "Medan Magnet Bumi." },
  { "en": "Apa Itu Maglev (Magnetic Levitation)?", "id": "Kereta Mengapung Karena Magnet." },
  { "en": "Maglev Mengurangi Gaya Apa?", "id": "Gaya Gesek Rel." },
  { "en": "Speaker Mengubah Sinyal Listrik Jadi Apa?", "id": "Gelombang Suara." },
  { "en": "Speaker Menggunakan Komponen Apa?", "id": "Magnet Dan Kumparan." },
  { "en": "Mikrofon Mengubah Suara Jadi Apa?", "id": "Sinyal Listrik." },
  { "en": "Galvanometer Mengukur Apa?", "id": "Arus Listrik Kecil." },
  { "en": "Prinsip Kerja Galvanometer Adalah?", "id": "Gaya Lorentz Pada Kumparan." },
  { "en": "Apa Fungsi Sikat Karbon Di Motor?", "id": "Menghubungkan Arus Ke Rotor." },
  { "en": "Apa Fungsi Komutator Di Motor DC?", "id": "Membalik Arah Arus." },
  { "en": "Toroida Adalah Solenoida Yang Bagaimana?", "id": "Melengkung Membentuk Lingkaran." },
  { "en": "Medan Magnet Di Luar Toroida Adalah?", "id": "Nol." },
  { "en": "Nikol Tesla Terkenal Karena Apa?", "id": "Penemuan Motor Induksi AC." },
  { "en": "Apa Itu Fluks Bocor?", "id": "Fluks Yang Tidak Melewati Jalur." },
  { "en": "Relai Magnetik Berfungsi Sebagai Apa?", "id": "Sakelar Yang Dioperasikan Listrik." },
  { "en": "Bel Listrik Menggunakan Prinsip Apa?", "id": "Elektromagnetisme." },
  { "en": "Kaset Pita Merekam Suara Secara?", "id": "Pola Magnetik Pada Pita." },
  { "en": "Kartu Kredit Memiliki Apa Di Belakang?", "id": "Pita Magnetik Data." },
  { "en": "Hard Disk Komputer Menyimpan Data Secara?", "id": "Magnetik Pada Piringan." },
  { "en": "Kapan Medan Magnet Ditemukan?", "id": "Sudah Dikenal Sejak Zaman Kuno." },
  { "en": "Apa Satuan CGS (Centimeter Gram Second) Untuk Medan Magnet?", "id": "Gauss." },
  { "en": "Satu Tesla Setara Dengan Berapa Gauss?", "id": "Sepuluh Pangkat Empat Gauss." },
  { "en": "Apa Fungsi Aturan Tangan Kiri Fleming?", "id": "Menentukan Arah Gaya Pada Motor." },
  { "en": "Apa Fungsi Aturan Tangan Kanan Fleming?", "id": "Menentukan Arah Arus Induksi Generator." },
  { "en": "Apa Komponen Penyimpan Energi Dalam Bentuk Medan Magnet?", "id": "Induktor." },
  { "en": "Apa Satuan SI (Sistem Internasional) Untuk Induktansi?", "id": "Henry." },
  { "en": "Energi Pada Induktor Berbanding Lurus Dengan Apa?", "id": "Kuadrat Arus Listrik." },
  { "en": "Inti Transformator Dibuat Berlamina Untuk Mengurangi Apa?", "id": "Arus Pusar Atau Eddy Current." },
  { "en": "Apa Itu Arus Pusar (Eddy Current)?", "id": "Arus Putar Dalam Logam Konduktor." },
  { "en": "Apa Dampak Negatif Dari Arus Pusar?", "id": "Menimbulkan Panas Yang Merugikan." },
  { "en": "Bahan Magnet Keras (Hard Magnetic) Memiliki Sifat Apa?", "id": "Sulit Dihilangkan Sifat Kemagnetannya." },
  { "en": "Bahan Magnet Lunak (Soft Magnetic) Memiliki Sifat Apa?", "id": "Mudah Dihilangkan Sifat Kemagnetannya." },
  { "en": "Apa Itu Retentivitas Magnetik?", "id": "Kemampuan Menyimpan Magnet Sisa." },
  { "en": "Apa Itu Koersivitas Magnetik?", "id": "Gaya Untuk Menghilangkan Kemagnetan." },
  { "en": "Magnet Alam Yang Ditemukan Orang Yunani Disebut?", "id": "Lodestone Atau Magnetite." },
  { "en": "Apa Rumus Kimia Dari Magnetite?", "id": "Fe Tiga O Empat." },
  { "en": "Berapa Besar Sudut Inklinasi Di Khatulistiwa?", "id": "Nol Derajat." },
  { "en": "Berapa Besar Sudut Inklinasi Di Kutub Bumi?", "id": "Sembilan Puluh Derajat." },
  { "en": "Sabuk Van Allen Melindungi Bumi Dari Apa?", "id": "Partikel Bermuatan Dari Angin Surya." },
  { "en": "Apa Nama Cahaya Kutub Di Belahan Utara?", "id": "Aurora Borealis." },
  { "en": "Apa Nama Cahaya Kutub Di Belahan Selatan?", "id": "Aurora Australis." },
  { "en": "Efek Meissner Terjadi Pada Bahan Apa?", "id": "Bahan Superkonduktor." },
  { "en": "Apa Yang Terjadi Pada Medan Magnet Di Superkonduktor?", "id": "Medan Magnet Ditolak Keluar." },
  { "en": "Apa Syarat Terjadinya Efek Meissner?", "id": "Suhu Di Bawah Suhu Kritis." },
  { "en": "Dua Kawat Sejajar Arus Searah Akan Bagaimana?", "id": "Saling Tarik Menarik." },
  { "en": "Dua Kawat Sejajar Arus Berlawanan Akan Bagaimana?", "id": "Saling Tolak Menolak." },
  { "en": "Definisi Satu Ampere Didasarkan Pada Apa?", "id": "Gaya Antara Dua Kawat Sejajar." },
  { "en": "Apa Itu Momen Magnetik?", "id": "Kekuatan Magnet Untuk Berputar." },
  { "en": "Bohr Magneton Adalah Satuan Untuk Apa?", "id": "Momen Magnetik Elektron." },
  { "en": "Sifat Paramagnetik Dipengaruhi Oleh Apa?", "id": "Suhu Bahan." },
  { "en": "Hukum Curie Menjelaskan Hubungan Apa?", "id": "Suhu Dan Kerentanan Magnetik." },
  { "en": "Apa Itu Reluktansi Dalam Rangkaian Magnet?", "id": "Hambatan Terhadap Fluks Magnet." },
  { "en": "Apa Analogi Reluktansi Dalam Rangkaian Listrik?", "id": "Resistansi Atau Hambatan." },
  { "en": "Apa Satuan Dari Gaya Gerak Magnet (GGM)?", "id": "Ampere Turn Atau Ampere Lilitan." },
  { "en": "Apa Simbol Untuk Kuat Medan Magnet (Intensitas)?", "id": "Simbol H Besar." },
  { "en": "Apa Hubungan Antara B Dan H?", "id": "B Sama Dengan Mu Kali H." },
  { "en": "Apa Itu Reaktansi Induktif?", "id": "Hambatan Induktor Terhadap Arus AC." },
  { "en": "Apa Satuan Reaktansi Induktif?", "id": "Ohm." },
  { "en": "Pada Induktor Murni, Tegangan Mendahului Arus Berapa?", "id": "Sembilan Puluh Derajat." },
  { "en": "Transformator Step Up Berfungsi Untuk Apa?", "id": "Menaikkan Tegangan Listrik." },
  { "en": "Transformator Step Down Berfungsi Untuk Apa?", "id": "Menurunkan Tegangan Listrik." },
  { "en": "Jika Tegangan Naik Pada Trafo, Arus Bagaimana?", "id": "Arus Akan Turun." },
  { "en": "Apa Itu Efisiensi Transformator?", "id": "Perbandingan Daya Keluar Dan Masuk." },
  { "en": "Trafo Ideal Memiliki Efisiensi Berapa?", "id": "Seratus Persen." },
  { "en": "Kehilangan Daya Tembaga Disebabkan Oleh Apa?", "id": "Hambatan Kawat Kumparan." },
  { "en": "Bagaimana Cara Mengurangi Rugi Histeresis?", "id": "Gunakan Besi Lunak." },
  { "en": "Motor Induksi AC Menggunakan Rotor Apa?", "id": "Rotor Sangkar Tupai." },
  { "en": "Bagian Diam Pada Motor Disebut Apa?", "id": "Stator." },
  { "en": "Bagian Bergerak Pada Motor Disebut Apa?", "id": "Rotor." },
  { "en": "Apa Fungsi Cincin Belah (Split Ring) Di Motor DC?", "id": "Sebagai Komutator Pembalik Arus." },
  { "en": "Apa Fungsi Cincin Geser (Slip Ring) Di Generator AC?", "id": "Menghubungkan Kumparan Ke Rangkaian Luar." },
  { "en": "Kapan GGL Balik (Back EMF) Muncul?", "id": "Saat Motor Listrik Berputar." },
  { "en": "Apa Itu Induksi Diri?", "id": "GGL Akibat Perubahan Arus Sendiri." },
  { "en": "Apa Itu Induksi Silang (Mutual Induction)?", "id": "Induksi Antara Dua Kumparan Berdekatan." },
  { "en": "Koefisien Kopling Menunjukkan Apa?", "id": "Kecingkatan Hubungan Magnetik Dua Kumparan." },
  { "en": "Kopling Sempurna Memiliki Nilai K Berapa?", "id": "Satu." },
  { "en": "Hukum Gauss Untuk Magnetisme Menyatakan Apa?", "id": "Fluks Magnetik Total Tertutup Nol." },
  { "en": "Apa Arti Dari Div B Sama Dengan Nol?", "id": "Tidak Ada Monopole Magnetik." },
  { "en": "Medan Magnet Di Ujung Solenoida Bernilai?", "id": "Setengah Dari Medan Di Pusat." },
  { "en": "Kumparan Helmholtz Digunakan Untuk Apa?", "id": "Menghasilkan Medan Magnet Homogen." },
  { "en": "Apa Itu Botol Magnetik?", "id": "Perangkap Plasma Menggunakan Medan Magnet." },
  { "en": "Efek Hall Menghasilkan Beda Potensial Di Mana?", "id": "Tegak Lurus Arus Dan Medan." },
  { "en": "Probe Hall Digunakan Untuk Mengukur Apa?", "id": "Kuat Medan Magnet." },
  { "en": "Berapa Usaha Gaya Magnet Pada Muatan Bergerak?", "id": "Nol Joule." },
  { "en": "Mengapa Gaya Magnet Tidak Melakukan Usaha?", "id": "Gaya Tegak Lurus Arah Gerak." },
  { "en": "Energi Kinetik Muatan Di Medan Magnet Tetap Adalah?", "id": "Konstan Atau Tetap." },
  { "en": "Jari Jari Lintasan Partikel Berbanding Lurus Dengan?", "id": "Massa Dan Kecepatan." },
  { "en": "Jari Jari Lintasan Partikel Berbanding Terbalik Dengan?", "id": "Muatan Dan Medan Magnet." },
  { "en": "Apa Itu Selektor Kecepatan?", "id": "Penyaring Partikel Berdasarkan Kecepatan." },
  { "en": "Syarat Lolos Selektor Kecepatan Adalah?", "id": "Gaya Listrik Sama Dengan Magnet." },
  { "en": "Percobaan J.J. Thomson Menemukan Apa?", "id": "Rasio Muatan Dan Massa Elektron." },
  { "en": "Sinar Katoda Dibelokkan Oleh Apa?", "id": "Medan Listrik Dan Magnet." },
  { "en": "Kompor Induksi Memanaskan Panci Menggunakan Apa?", "id": "Arus Pusar Pada Dasar Panci." },
  { "en": "Panci Apa Yang Bisa Dipakai Kompor Induksi?", "id": "Panci Berbahan Feromagnetik." },
  { "en": "Metal Detector Bekerja Berdasarkan Prinsip Apa?", "id": "Perubahan Induktansi Kumparan." },
  { "en": "RFID (Radio Frequency Identification) Menggunakan Apa?", "id": "Gelombang Elektromagnetik Dan Induksi." },
  { "en": "Kartu ATM Menggunakan Teknologi Apa?", "id": "Pita Magnetik Atau Chip." },
  { "en": "Berapa Jumlah Persamaan Maxwell?", "id": "Empat Persamaan." },
  { "en": "Persamaan Maxwell Menggabungkan Apa?", "id": "Listrik, Magnet, Dan Optik." },
  { "en": "Siapa Yang Membuktikan Gelombang Elektromagnetik?", "id": "Heinrich Hertz." },
  { "en": "Permeabilitas Relatif Bahan Feromagnetik Adalah?", "id": "Sangat Besar." },
  { "en": "Permeabilitas Relatif Bahan Diamagnetik Adalah?", "id": "Kurang Dari Satu." },
  { "en": "Permeabilitas Relatif Udara Mendekati Berapa?", "id": "Satu." },
  { "en": "Bahan Alnico Campuran Dari Apa?", "id": "Aluminium, Nikel, Dan Cobalt." },
  { "en": "Magnet Neodymium Terbuat Dari Apa?", "id": "Neodymium, Besi, Dan Boron." },
  { "en": "Suseptibilitas Magnetik Positif Kecil Dimiliki Oleh?", "id": "Bahan Paramagnetik." },
  { "en": "Suseptibilitas Magnetik Negatif Dimiliki Oleh?", "id": "Bahan Diamagnetik." },
  { "en": "Pelindung Magnetik (Shielding) Biasanya Menggunakan?", "id": "Mu Metal Atau Besi Lunak." },
  { "en": "Apa Fungsi Celah Udara Pada Magnet?", "id": "Menyimpan Energi Magnetik." },
  { "en": "Flux Linkage Adalah Istilah Untuk?", "id": "Jumlah Lilitan Dikali Fluks." },
  { "en": "Apa Itu Kawat Email?", "id": "Kawat Tembaga Berlapis Isolator Tipis." },
  { "en": "Mengapa Kumparan Pakai Kawat Email?", "id": "Mencegah Hubungan Singkat Antar Lilitan." },
  { "en": "Apa Itu Inklinometer?", "id": "Alat Ukur Sudut Inklinasi." },
  { "en": "Paleomagnetisme Mempelajari Tentang Apa?", "id": "Sejarah Medan Magnet Bumi." },
  { "en": "Kutub Utara Magnet Bumi Ada Di Mana?", "id": "Dekat Kutub Selatan Geografis." },
  { "en": "Kutub Selatan Magnet Bumi Ada Di Mana?", "id": "Dekat Kutub Utara Geografis." },
  { "en": "Apakah Letak Kutub Magnet Bumi Tetap?", "id": "Tidak, Selalu Bergeser." },
  { "en": "Pembalikan Kutub Bumi Terjadi Setiap Kapan?", "id": "Ratusan Ribu Tahun Sekali." },
  { "en": "Apa Nama Batuan Yang Merekam Magnet Bumi?", "id": "Batuan Beku Basalt." },
  { "en": "Hewan Apa Yang Punya Kompas Alami?", "id": "Penyu, Burung, Dan Lebah." },
  { "en": "Apa Kepanjangan Dari Singkatan MRI?", "id": "Magnetic Resonance Imaging." },
  { "en": "MRI (Magnetic Resonance Imaging) Mendeteksi Atom Apa?", "id": "Atom Hidrogen Dalam Tubuh." },
  { "en": "Apa Satuan CGS (Centimeter Gram Second) Untuk Fluks?", "id": "Maxwell." },
  { "en": "Satu Weber Setara Dengan Berapa Maxwell?", "id": "Sepuluh Pangkat Delapan Maxwell." },
  { "en": "Apa Nama Bahan Yang Menolak Garis Gaya?", "id": "Bahan Diamagnetik." },
  { "en": "Apa Nama Bahan Yang Mengumpulkan Garis Gaya?", "id": "Bahan Feromagnetik." },
  { "en": "Induktor Menghambat Perubahan Besaran Listrik Apa?", "id": "Perubahan Arus Listrik." },
  { "en": "Apa Fungsi Ballast Pada Lampu Neon Lama?", "id": "Pembangkit Tegangan Tinggi Sesaat." },
  { "en": "Komutator Pada Motor DC (Direct Current) Terbuat Dari?", "id": "Logam Tembaga." },
  { "en": "Dinamo Sepeda Menghasilkan Jenis Arus Apa?", "id": "Arus Bolak Balik Atau AC." },
  { "en": "Alat Apa Pengubah AC (Alternating Current) Ke DC?", "id": "Dioda Atau Rectifier." },
  { "en": "Apa Itu Sudut Fasa Pada Rangkaian Induktif?", "id": "Beda Sudut Tegangan Dan Arus." },
  { "en": "Pada Induktor Murni, Siapa Yang Tertinggal?", "id": "Arus Tertinggal Dari Tegangan." },
  { "en": "Berapa Besar Sudut Fase Pada Induktor Murni?", "id": "Sembilan Puluh Derajat." },
  { "en": "Apa Rumus Konstanta Waktu Rangkaian RL (Resistor Induktor)?", "id": "L Dibagi R." },
  { "en": "Konstanta Waktu Menentukan Kecepatan Apa?", "id": "Kecepatan Arus Mencapai Maksimum." },
  { "en": "Apa Itu Degaussing Pada Layar Monitor Tabung?", "id": "Menghilangkan Kemagnetan Sisa." },
  { "en": "Magnetron Adalah Komponen Utama Alat Apa?", "id": "Oven Microwave Dan Radar." },
  { "en": "Magnetron Menggunakan Interaksi Antara Apa?", "id": "Elektron Dan Medan Magnet Kuat." },
  { "en": "Apa Sifat Bismuth Terhadap Magnet?", "id": "Sangat Diamagnetik." },
  { "en": "Apa Sifat Nikel Terhadap Magnet?", "id": "Bahan Feromagnetik." },
  { "en": "Apa Sifat Kayu Terhadap Magnet?", "id": "Bahan Non Magnetik Atau Diamagnetik." },
  { "en": "Gaya Lorentz Tegak Lurus Terhadap Dua Vektor?", "id": "Vektor Kecepatan Dan Medan Magnet." },
  { "en": "Operasi Vektor Apa Pada Rumus Gaya Lorentz?", "id": "Perkalian Silang Atau Cross Product." },
  { "en": "Apa Satuan Lain Untuk Volt Detik?", "id": "Weber." },
  { "en": "Apa Satuan Lain Untuk Weber Per Ampere?", "id": "Henry." },
  { "en": "Apa Satuan Lain Untuk Joule Per Tesla?", "id": "Ampere Meter Persegi." },
  { "en": "Neutron Yang Bergerak Di Medan Magnet Akan?", "id": "Bergerak Lurus Tanpa Dibelokkan." },
  { "en": "Mengapa Neutron Tidak Dibelokkan Medan Magnet?", "id": "Karena Tidak Bermuatan Listrik." },
  { "en": "Positron Dibelokkan Ke Arah Mana Dibanding Elektron?", "id": "Arah Berlawanan Dengan Elektron." },
  { "en": "Jari Jari Lintasan Proton Dibanding Elektron Adalah?", "id": "Jauh Lebih Besar Proton." },
  { "en": "Apa Itu SQUID (Superconducting Quantum Interference Device)?", "id": "Pengukur Medan Magnet Sangat Lemah." },
  { "en": "SQUID (Superconducting Quantum Interference Device) Menggunakan Efek?", "id": "Efek Josephson." },
  { "en": "Apa Sumber Medan Magnet Utama Bumi?", "id": "Arus Konveksi Logam Cair Inti." },
  { "en": "Apa Itu Badai Magnetik Matahari?", "id": "Gangguan Medan Magnet Bumi." },
  { "en": "Apa Dampak Badai Magnetik Pada Komunikasi?", "id": "Gangguan Sinyal Radio Dan GPS." },
  { "en": "Garis Gaya Magnet Di Dalam Magnet Mengarah?", "id": "Dari Selatan Ke Utara." },
  { "en": "Garis Gaya Magnet Di Luar Magnet Mengarah?", "id": "Dari Utara Ke Selatan." },
  { "en": "Apa Definisi Satu Henry?", "id": "Satu Volt Detik Per Ampere." },
  { "en": "Energi Induktor Tersimpan Dalam Bentuk Apa?", "id": "Medan Magnet." },
  { "en": "Energi Kapasitor Tersimpan Dalam Bentuk Apa?", "id": "Medan Listrik." },
  { "en": "Rumus Energi Yang Tersimpan Di Induktor?", "id": "Setengah L Kali I Kuadrat." },
  { "en": "Kerapatan Energi Magnetik Berbanding Lurus Dengan?", "id": "Kuadrat Medan Magnet." },
  { "en": "Apa Itu Solenoida Ideal?", "id": "Solenoida Dengan Panjang Tak Hingga." },
  { "en": "Bagaimana Medan Magnet Di Luar Solenoida Ideal?", "id": "Bernilai Nol." },
  { "en": "Hukum Ampere Integral Garis B Adalah?", "id": "Mu Nol Kali Arus Tercakup." },
  { "en": "Apa Itu Arus Pergeseran Maxwell?", "id": "Arus Akibat Perubahan Medan Listrik." },
  { "en": "Perubahan Medan Listrik Menghasilkan Apa?", "id": "Medan Magnet." },
  { "en": "Perubahan Medan Magnet Menghasilkan Apa?", "id": "Medan Listrik." },
  { "en": "Gelombang Elektromagnetik Tidak Memerlukan Apa?", "id": "Medium Perambat." },
  { "en": "Apa Itu Momen Dipol Magnetik?", "id": "Ukuran Kekuatan Sumber Magnet." },
  { "en": "Arah Momen Dipol Magnet Adalah?", "id": "Selatan Ke Utara Magnet." },
  { "en": "Apa Itu Magnetometer?", "id": "Alat Ukur Kekuatan Medan Magnet." },
  { "en": "Prinsip Kerja Kunci Pintu Magnetik Adalah?", "id": "Elektromagnet Menarik Pelat Besi." },
  { "en": "Apa Fungsi Relay Dalam Rangkaian Mobil?", "id": "Sakelar Arus Besar Pakai Arus Kecil." },
  { "en": "MCB (Miniature Circuit Breaker) Memutus Arus Saat?", "id": "Terjadi Hubungan Singkat Atau Lebih Beban." },
  { "en": "Komponen MCB (Miniature Circuit Breaker) Yang Bekerja Magnetik?", "id": "Solenoida Pemutus Cepat." },
  { "en": "Komponen MCB (Miniature Circuit Breaker) Yang Bekerja Termal?", "id": "Bimetal Untuk Beban Lebih." },
  { "en": "Apa Itu Permeance Dalam Sirkuit Magnet?", "id": "Kebalikan Dari Reluktansi." },
  { "en": "Satuan Permeance Adalah?", "id": "Weber Per Ampere Turn." },
  { "en": "Apa Itu Torsi Magnetik?", "id": "Gaya Putar Pada Kumparan Berarus." },
  { "en": "Torsi Maksimum Terjadi Saat Sudut Kumparan?", "id": "Sejajar Dengan Garis Medan." },
  { "en": "Torsi Nol Terjadi Saat Sudut Kumparan?", "id": "Tegak Lurus Garis Medan." },
  { "en": "Galvanometer D'Arsonval Menggunakan Magnet Bentuk Apa?", "id": "Magnet Permanen Bentuk U." },
  { "en": "Mengapa Skala Galvanometer Linear?", "id": "Medan Magnet Radial." },
  { "en": "Perkalian Skalar Dua Vektor Menghasilkan?", "id": "Besaran Skalar." },
  { "en": "Perkalian Silang Dua Vektor Menghasilkan?", "id": "Besaran Vektor." },
  { "en": "Beda Potensial Hall Sebanding Dengan Apa?", "id": "Kuat Medan Magnet Dan Arus." },
  { "en": "Muatan Listrik Diam Menghasilkan Medan Apa?", "id": "Hanya Medan Listrik." },
  { "en": "Muatan Listrik Bergerak Konstan Menghasilkan?", "id": "Medan Listrik Dan Magnet Tetap." },
  { "en": "Muatan Listrik Dipercepat Menghasilkan Apa?", "id": "Gelombang Elektromagnetik." },
  { "en": "Siklotron Tidak Bisa Mempercepat Partikel Apa?", "id": "Elektron Karena Efek Relativistik." },
  { "en": "Sinkrotron Adalah Pengembangan Dari Alat Apa?", "id": "Siklotron." },
  { "en": "Jari Jari Lintasan Sinkrotron Adalah?", "id": "Tetap Atau Konstan." },
  { "en": "Apa Fungsi Teras Besi Pada Trafo?", "id": "Mengarahkan Fluks Magnetik." },
  { "en": "Apa Itu Flux Leakage Atau Fluks Bocor?", "id": "Fluks Yang Tidak Sampai Sekunder." },
  { "en": "Cara Memperkecil Fluks Bocor Adalah?", "id": "Mendekatkan Kumparan Primer Dan Sekunder." },
  { "en": "Hukum Faraday Menggunakan Turunan Terhadap Apa?", "id": "Turunan Terhadap Waktu." },
  { "en": "GGL (Gaya Gerak Listrik) Gerak Terjadi Pada?", "id": "Kawat Memotong Medan Magnet." },
  { "en": "Rumus GGL (Gaya Gerak Listrik) Gerak Adalah?", "id": "B Kali L Kali V." },
  { "en": "Satuan Oersted Adalah Satuan Untuk Besaran?", "id": "Kuat Medan Magnet H." },
  { "en": "Apakah Monopole Magnetik Sudah Ditemukan?", "id": "Belum Pernah Ditemukan." },
  { "en": "Apa Itu Gradien Medan Magnet?", "id": "Perubahan Kekuatan Medan Terhadap Jarak." },
  { "en": "Gaya Pada Dipol Magnet Disebabkan Oleh?", "id": "Medan Magnet Tidak Homogen." },
  { "en": "MRI (Magnetic Resonance Imaging) Menggunakan Magnet Jenis?", "id": "Elektromagnet Superkonduktor." },
  { "en": "Mengapa MRI (Magnetic Resonance Imaging) Perlu Helium Cair?", "id": "Mendinginkan Kawat Superkonduktor." },
  { "en": "Apa Bunyi Hukum Biot Savart Singkat?", "id": "Arus Menciptakan Medan Magnet Kecil." },
  { "en": "Jarak Dua Kawat Sejajar Dijauhkan, Gayanya?", "id": "Gaya Makin Lemah." },
  { "en": "Arah Medan Magnet Di Pusat Lingkaran?", "id": "Tegak Lurus Bidang Lingkaran." },
  { "en": "Apa Itu Magnetostriksi?", "id": "Perubahan Ukuran Saat Dimagnetisasi." },
  { "en": "Bunyi Dengung Trafo Disebabkan Oleh Apa?", "id": "Efek Magnetostriksi Pada Inti." },
  { "en": "Cincin Rowland Digunakan Untuk Mengukur?", "id": "Sifat Magnetik Bahan." },
  { "en": "Tape Recorder Menggunakan Kepala Rekam Jenis?", "id": "Elektromagnetik." },
  { "en": "Apa Itu Remanensi Magnetik?", "id": "Magnet Sisa Setelah Medan Hilang." },
  { "en": "Suhu Kritis Superkonduktor Adalah Suhu Saat?", "id": "Hambatan Listrik Menjadi Nol." },
  { "en": "Pada Suhu Kritis, Sifat Magnet Menjadi?", "id": "Diamagnetik Sempurna." },
  { "en": "Levitasi Magnetik Stabil Memerlukan Apa?", "id": "Bahan Diamagnetik Atau Superkonduktor." },
  { "en": "Teorema Earnshaw Menyatakan Tentang Levitasi?", "id": "Levitasi Magnet Statis Tidak Stabil." },
  { "en": "Mainan Levitasi Magnet Menggunakan Bantuan Apa?", "id": "Putaran Atau Gyroscopic." },
  { "en": "Apa Satuan Internasional Untuk Momen Dipol Magnet?", "id": "Ampere Meter Persegi." },
  { "en": "Energi Potensial Dipol Magnet Minimum Saat Posisi?", "id": "Sejajar Dengan Medan Magnet." },
  { "en": "Energi Potensial Dipol Magnet Maksimum Saat Posisi?", "id": "Berlawanan Arah Medan Magnet." },
  { "en": "Torsi Magnetik Berusaha Memutar Dipol Ke Arah?", "id": "Searah Dengan Medan Magnet." },
  { "en": "Apa Definisi Satu Gauss Dalam Tesla?", "id": "Sepuluh Pangkat Min Empat Tesla." },
  { "en": "Apa Nama Alat Pengukur Inklinasi Magnet Bumi?", "id": "Dip Circle Atau Inklinometer." },
  { "en": "Garis Aagonik Adalah Garis Dengan Deklinasi Berapa?", "id": "Deklinasi Nol Derajat." },
  { "en": "Garis Isogonik Menghubungkan Tempat Dengan Apa Sama?", "id": "Sudut Deklinasi Yang Sama." },
  { "en": "Garis Isoklin Menghubungkan Tempat Dengan Apa Sama?", "id": "Sudut Inklinasi Yang Sama." },
  { "en": "Garis Aklinik Disebut Juga Sebagai Apa?", "id": "Khatulistiwa Magnetik Bumi." },
  { "en": "Di Khatulistiwa Magnetik, Jarum Kompas Posisi Bagaimana?", "id": "Mendatar Atau Horizontal." },
  { "en": "Hukum Ampere Berlaku Untuk Arus Listrik Apa?", "id": "Arus Konstan Dan Tertutup." },
  { "en": "Apa Itu Solenoida Toroida Ideal?", "id": "Toroida Tanpa Ujung." },
  { "en": "Medan Magnet Di Pusat Toroida Bergantung Pada?", "id": "Jari Jari Dan Jumlah Lilitan." },
  { "en": "Pada Kawat Lurus, Medan Magnet Berbanding Terbalik?", "id": "Dengan Jarak Dari Kawat." },
  { "en": "Pada Kawat Lurus, Medan Magnet Berbanding Lurus?", "id": "Dengan Kuat Arus Listrik." },
  { "en": "Apa Bentuk Garis Medan Di Sekitar Kawat Lurus?", "id": "Lingkaran Konsentris." },
  { "en": "Siapa Penemu Induksi Elektromagnetik Selain Faraday?", "id": "Joseph Henry." },
  { "en": "Induktansi Bersama (Mutual Inductance) Tergantung Pada Apa?", "id": "Geometri Dan Posisi Kumparan." },
  { "en": "Apa Satuan Permeabilitas Relatif Bahan?", "id": "Tidak Memiliki Satuan." },
  { "en": "Bahan Dengan Permeabilitas Relatif Tetap Disebut?", "id": "Bahan Linear." },
  { "en": "Bahan Dengan Permeabilitas Relatif Berubah Disebut?", "id": "Bahan Non Linear." },
  { "en": "Kurva Histeresis Menggambarkan Hubungan Apa?", "id": "Medan Magnet B Dan H." },
  { "en": "Luas Kurva Histeresis Menunjukkan Apa?", "id": "Energi Yang Hilang Sebagai Panas." },
  { "en": "Untuk Trafo, Diperlukan Kurva Histeresis Bagaimana?", "id": "Kurva Yang Sempit Atau Kurus." },
  { "en": "Untuk Magnet Permanen, Diperlukan Kurva Histeresis Bagaimana?", "id": "Kurva Yang Lebar Atau Gemuk." },
  { "en": "Apa Itu Magnet Keramik Atau Ferrite?", "id": "Oksida Besi Dengan Barium." },
  { "en": "Apa Keunggulan Magnet Ferrite Dibanding Logam?", "id": "Tahanan Listrik Tinggi, Kurangi Eddy." },
  { "en": "Apa Itu Kabel Koaksial Dalam Transmisi?", "id": "Kabel Dengan Konduktor Terlindung." },
  { "en": "Mengapa Kabel Koaksial Tidak Memancarkan Medan Magnet?", "id": "Arus Bolak Balik Saling Meniadakan." },
  { "en": "Dua Kawat Sejajar Arus Searah Tarik Menarik?", "id": "Ya, Saling Tarik Menarik." },
  { "en": "Apa Syarat Agar Partikel Bergerak Lurus Di Medan?", "id": "Bergerak Sejajar Medan Magnet." },
  { "en": "Frekuensi Putaran Partikel Di Siklotron Disebut?", "id": "Frekuensi Siklotron Atau Gyrofrequency." },
  { "en": "Apakah Periode Siklotron Bergantung Kecepatan Partikel?", "id": "Tidak, Periode Konstan." },
  { "en": "Apakah Periode Siklotron Bergantung Jari Jari?", "id": "Tidak Bergantung Jari Jari." },
  { "en": "Rumus Frekuensi Siklotron Adalah?", "id": "Q Kali B Bagi Dua Pi M." },
  { "en": "Efek Hall Digunakan Untuk Menentukan Jenis Apa?", "id": "Jenis Pembawa Muatan Semikonduktor." },
  { "en": "Jika Pembawa Muatan Positif, Potensial Hall Bagaimana?", "id": "Positif Pada Sisi Tertentu." },
  { "en": "Alat Velocity Selector (Selektor Kecepatan) Memilih Apa?", "id": "Partikel Dengan Kecepatan Tertentu." },
  { "en": "Pada Velocity Selector, Gaya Apa Yang Seimbang?", "id": "Gaya Listrik Dan Gaya Magnet." },
  { "en": "Rumus Kecepatan Pada Velocity Selector Adalah?", "id": "Medan Listrik Bagi Medan Magnet." },
  { "en": "Spektrometer Massa Bainbridge Menggunakan Apa?", "id": "Selektor Kecepatan Dan Defleksi Magnet." },
  { "en": "Isotop Dapat Dipisahkan Menggunakan Alat Apa?", "id": "Spektrometer Massa." },
  { "en": "Jari Jari Lintasan Di Spektrometer Massa Bergantung?", "id": "Massa Partikel." },
  { "en": "Partikel Massa Lebih Besar Memiliki Lintasan Bagaimana?", "id": "Jari Jari Lintasan Lebih Besar." },
  { "en": "Apa Itu Gaya Gerak Magnet (GGM)?", "id": "Penyebab Timbulnya Fluks Magnetik." },
  { "en": "Rumus Gaya Gerak Magnet (GGM) Adalah?", "id": "Jumlah Lilitan Kali Arus." },
  { "en": "Hukum Kirchoff Untuk Rangkaian Magnetik Adalah?", "id": "Total Fluks Di Titik Percabangan Nol." },
  { "en": "Jumlah Gaya Gerak Magnet Dalam Loop Adalah?", "id": "Total Penurunan Potensial Magnetik." },
  { "en": "Analogi Konduktivitas Listrik Dalam Magnet Adalah?", "id": "Permeabilitas." },
  { "en": "Analogi Arus Listrik Dalam Magnet Adalah?", "id": "Fluks Magnetik." },
  { "en": "Analogi Tegangan Listrik Dalam Magnet Adalah?", "id": "Gaya Gerak Magnet." },
  { "en": "Analogi Resistansi Listrik Dalam Magnet Adalah?", "id": "Reluktansi." },
  { "en": "Motor Listrik DC (Direct Current) Tanpa Sikat Disebut?", "id": "Brushless DC Motor (BLDC)." },
  { "en": "Apa Keuntungan Motor Brushless Dibanding Brushed?", "id": "Lebih Awet Dan Efisien." },
  { "en": "Bagaimana Cara Membalik Putaran Motor DC?", "id": "Balik Kutub Baterai Atau Magnet." },
  { "en": "Bagaimana Cara Membalik Putaran Motor 3 Fasa?", "id": "Tukar Dua Dari Tiga Kabel." },
  { "en": "Apa Itu Medan Magnet Putar?", "id": "Medan Yang Berputar Pada Stator." },
  { "en": "Siapa Penemu Medan Magnet Putar?", "id": "Nikola Tesla." },
  { "en": "Kecepatan Sinkron Motor Bergantung Pada Apa?", "id": "Frekuensi Dan Jumlah Kutub." },
  { "en": "Apa Itu Slip Pada Motor Induksi?", "id": "Selisih Kecepatan Rotor Dan Stator." },
  { "en": "Jika Slip Nol, Apakah Ada Torsi Motor?", "id": "Tidak Ada Torsi." },
  { "en": "Generator Sinkron Disebut Juga Sebagai?", "id": "Alternator." },
  { "en": "Penguat Medan (Exciter) Pada Generator Berupa?", "id": "Sumber Arus DC Kecil." },
  { "en": "Kutub Bayangan (Shaded Pole) Digunakan Pada?", "id": "Motor Induksi Kecil Satu Fasa." },
  { "en": "Apa Itu Motor Stepper?", "id": "Motor Bergerak Langkah Demi Langkah." },
  { "en": "Motor Stepper Banyak Digunakan Di Mana?", "id": "Printer Dan Robotika." },
  { "en": "Relay Elektromagnetik Terdiri Dari Apa?", "id": "Kumparan, Inti Besi, Dan Kontak." },
  { "en": "Kontak Normally Open (NO) Artinya?", "id": "Terbuka Saat Tidak Ada Arus." },
  { "en": "Kontak Normally Closed (NC) Artinya?", "id": "Tertutup Saat Tidak Ada Arus." },
  { "en": "Apa Fungsi Solenoida Pada Kunci Pintu Mobil?", "id": "Menggerakkan Mekanisme Kunci." },
  { "en": "Speaker Dinamis Menggunakan Magnet Permanen Di Mana?", "id": "Di Bagian Belakang Speaker." },
  { "en": "Voice Coil Pada Speaker Bergerak Karena Apa?", "id": "Gaya Lorentz Akibat Sinyal Audio." },
  { "en": "Mikrofon Dinamis Adalah Kebalikan Dari Apa?", "id": "Speaker." },
  { "en": "Apa Itu Pickup Pada Gitar Listrik?", "id": "Transduser Magnetik Pendeteksi Senar." },
  { "en": "Pickup Gitar Menggunakan Prinsip Apa?", "id": "Induksi Elektromagnetik." },
  { "en": "Trafo Isolasi Memiliki Rasio Lilitan Berapa?", "id": "Satu Banding Satu." },
  { "en": "Apa Fungsi Trafo Isolasi?", "id": "Pemisah Keamanan Listrik." },
  { "en": "Autotrafo Hanya Memiliki Berapa Kumparan?", "id": "Satu Kumparan Tunggal." },
  { "en": "Apa Kelemahan Autotrafo Dibanding Trafo Biasa?", "id": "Tidak Ada Isolasi Listrik." },
  { "en": "Apa Itu Rugi Tembaga Pada Trafo?", "id": "Panas Akibat Resistansi Kawat." },
  { "en": "Apa Itu Rugi Inti Pada Trafo?", "id": "Panas Akibat Eddy Current Histeresis." },
  { "en": "Minyak Trafo Berfungsi Sebagai Apa?", "id": "Pendingin Dan Isolator Listrik." },
  { "en": "Trafo Tegangan Tinggi Menggunakan Pendingin Apa?", "id": "Minyak Atau Gas SF Enam." },
  { "en": "Apa Itu Buchholz Relay Pada Trafo?", "id": "Pengaman Deteksi Gas Dalam Minyak." },
  { "en": "Apa Itu Tang Ampere (Clamp Meter)?", "id": "Pengukur Arus Tanpa Memutus Kabel." },
  { "en": "Tang Ampere Mengukur Medan Magnet Di Mana?", "id": "Di Sekeliling Kabel Berarus." },
  { "en": "Medan Magnet Di Pusat Loop Persegi Adalah?", "id": "Jumlah Medan Dari Empat Sisi." },
  { "en": "Berapa Nilai Permeabilitas Vakum?", "id": "Empat Pi Kali Sepuluh Min Tujuh." },
  { "en": "Satuan Medan Magnet H Dalam SI Adalah?", "id": "Ampere Per Meter." },
  { "en": "Konversi Satu Tesla Ke Gauss Adalah?", "id": "Sepuluh Ribu Gauss." },
  { "en": "Medan Magnet Bumi Paling Lemah Di Mana?", "id": "Di Garis Khatulistiwa Magnetik." },
  { "en": "Geomagnetisme Adalah Cabang Ilmu Tentang?", "id": "Medan Magnet Bumi." },
  { "en": "Apa Itu Badai Geomagnetik?", "id": "Gangguan Sementara Magnetosfer Bumi." },
  { "en": "Indeks Kp (Planetary K-index) Mengukur Apa?", "id": "Tingkat Gangguan Geomagnetik." },
  { "en": "Apa Itu Magnetostriksi Pada Bahan?", "id": "Perubahan Dimensi Akibat Magnetisasi." },
  { "en": "Sensor Magnetik Fluxgate Digunakan Untuk?", "id": "Kompas Elektronik Presisi Tinggi." },
  { "en": "Hall Effect Sensor Sering Dipakai Untuk?", "id": "Deteksi Posisi Dan Kecepatan Putar." },
  { "en": "Reed Switch Adalah Sakelar Yang Diaktifkan Oleh?", "id": "Dekatnya Magnet Permanen." },
  { "en": "Apa Itu Bahan Antiferromagnetik?", "id": "Momen Magnetik Atom Saling Meniadakan." },
  { "en": "Apa Contoh Bahan Antiferromagnetik?", "id": "Mangan Oksida Atau MnO." },
  { "en": "Apa Itu Bahan Ferrimagnetik?", "id": "Momen Magnetik Berlawanan Tidak Sama Besar." },
  { "en": "Magnet Keramik Termasuk Jenis Bahan Apa?", "id": "Bahan Ferrimagnetik." },
  { "en": "Apa Itu Suhu Neel?", "id": "Suhu Transisi Bahan Antiferromagnetik." },
  { "en": "Di Atas Suhu Neel Bahan Menjadi?", "id": "Bahan Paramagnetik." },
  { "en": "Apa Fungsi Ferrite Bead Pada Kabel?", "id": "Meredam Gangguan Frekuensi Tinggi." },
  { "en": "Ferrite Bead Bekerja Sebagai Komponen Apa?", "id": "Induktor Pasif." },
  { "en": "Apa Itu EMI (Electromagnetic Interference)?", "id": "Gangguan Sinyal Akibat Medan Elektromagnetik." },
  { "en": "Apa Itu EMC (Electromagnetic Compatibility)?", "id": "Kemampuan Perangkat Beroperasi Tanpa Gangguan." },
  { "en": "Apa Sumber Alami EMI (Electromagnetic Interference)?", "id": "Petir Dan Badai Matahari." },
  { "en": "Apa Sumber Buatan EMI (Electromagnetic Interference)?", "id": "Motor Listrik Dan Pemancar Radio." },
  { "en": "Sangkar Faraday Berfungsi Untuk Apa?", "id": "Memblokir Medan Listrik Dan Elektromagnetik." },
  { "en": "Apakah Sinyal HP Masuk Ke Sangkar Faraday?", "id": "Tidak Bisa Masuk." },
  { "en": "Mobil Tersambar Petir Aman Karena Apa?", "id": "Prinsip Sangkar Faraday." },
  { "en": "Apa Itu Vektor Poynting?", "id": "Arah Aliran Energi Gelombang Elektromagnetik." },
  { "en": "Arah Vektor Poynting Tegak Lurus Terhadap?", "id": "Medan Listrik Dan Medan Magnet." },
  { "en": "Satuan Vektor Poynting Adalah?", "id": "Watt Per Meter Persegi." },
  { "en": "Apa Itu Motor Universal?", "id": "Motor Bisa Pakai AC Dan DC." },
  { "en": "Ciri Khas Motor Universal Adalah?", "id": "Kecepatan Tinggi Dan Suara Bising." },
  { "en": "Alat Rumah Tangga Yang Pakai Motor Universal?", "id": "Blender Dan Bor Listrik." },
  { "en": "Apa Itu Motor Sinkron?", "id": "Putaran Rotor Sama Dengan Medan Stator." },
  { "en": "Apakah Motor Sinkron Bisa Start Sendiri?", "id": "Umumnya Tidak Bisa Start Sendiri." },
  { "en": "Planet Mana Yang Punya Magnet Terkuat?", "id": "Planet Jupiter." },
  { "en": "Apakah Planet Mars Punya Medan Global?", "id": "Tidak, Hanya Magnetisme Sisa Batuan." },
  { "en": "Magnetosfer Jupiter Terbentuk Oleh Apa?", "id": "Hidrogen Metalik Di Intinya." },
  { "en": "Ekor Magnetosfer Bumi Disebut Apa?", "id": "Magnetotail." },
  { "en": "Apa Itu Plasma Dalam Fisika Magnet?", "id": "Gas Terionisasi Bermuatan Listrik." },
  { "en": "Plasma Sangat Responsif Terhadap Apa?", "id": "Medan Elektromagnetik." },
  { "en": "Matahari Terdiri Dari Wujud Zat Apa?", "id": "Plasma Panas." },
  { "en": "Bintik Matahari (Sunspot) Disebabkan Oleh?", "id": "Konsentrasi Medan Magnet Kuat." },
  { "en": "Suhu Bintik Matahari Lebih Dingin Atau Panas?", "id": "Lebih Dingin Dari Sekitarnya." },
  { "en": "Apa Itu Flare Matahari?", "id": "Ledakan Energi Magnetik Di Matahari." },
  { "en": "Coronal Mass Ejection (CME) Adalah?", "id": "Lontaran Massa Korona Matahari." },
  { "en": "Apa Itu Superkonduktor Tipe Satu?", "id": "Menolak Medan Magnet Sepenuhnya." },
  { "en": "Apa Itu Superkonduktor Tipe Dua?", "id": "Medan Magnet Bisa Masuk Sebagian." },
  { "en": "Vortex Adalah Istilah Pada Superkonduktor Apa?", "id": "Superkonduktor Tipe Dua." },
  { "en": "Apa Itu Kereta Maglev EDS (Electrodynamic Suspension)?", "id": "Levitasi Menggunakan Superkonduktor Tolak Menolak." },
  { "en": "Apa Itu Kereta Maglev EMS (Electromagnetic Suspension)?", "id": "Levitasi Menggunakan Elektromagnet Tarik Menarik." },
  { "en": "Apa Kelemahan Maglev EMS (Electromagnetic Suspension)?", "id": "Perlu Sistem Kontrol Sangat Cepat." },
  { "en": "Induktor Penahan Frekuensi Radio Disebut?", "id": "RFC Atau Radio Frequency Choke." },
  { "en": "Apa Fungsi Choke Pada Rangkaian?", "id": "Menahan AC Lewatkan DC." },
  { "en": "Lilitan Bifilar Bertujuan Untuk Apa?", "id": "Menghilangkan Induktansi Diri." },
  { "en": "Bagaimana Cara Melilit Bifilar?", "id": "Dua Kawat Dililit Berlawanan Arah." },
  { "en": "Resistor Kawat (Wirewound) Memiliki Sifat Apa?", "id": "Memiliki Induktansi Parasit." },
  { "en": "Apa Itu Induktansi Parasit?", "id": "Induktansi Yang Tidak Diinginkan." },
  { "en": "Kapasitansi Parasit Pada Induktor Terjadi Di Mana?", "id": "Antar Lilitan Kawat." },
  { "en": "Resonansi Diri Induktor Terjadi Kapan?", "id": "Reaktansi Induktif Sama Dengan Kapasitif." },
  { "en": "Di Atas Frekuensi Resonansi, Induktor Bersifat?", "id": "Bersifat Seperti Kapasitor." },
  { "en": "Apa Itu Faktor Q (Quality Factor) Induktor?", "id": "Perbandingan Reatansi Dan Resistansi." },
  { "en": "Nilai Q Tinggi Menunjukkan Apa?", "id": "Efisiensi Tinggi Rugi Rendah." },
  { "en": "Inti Udara Digunakan Untuk Frekuensi Apa?", "id": "Frekuensi Radio Tinggi." },
  { "en": "Inti Besi Serbuk Digunakan Untuk Frekuensi?", "id": "Frekuensi Menengah Hingga Tinggi." },
  { "en": "Satuan Kerapatan Fluks Magnetik Adalah?", "id": "Tesla." },
  { "en": "Satuan Intensitas Medan Magnet Adalah?", "id": "Ampere Per Meter." },
  { "en": "Rumus Energi Rapat Medan Magnet?", "id": "B Kuadrat Bagi Dua Mu Nol." },
  { "en": "Apa Itu Magnetometer Proton?", "id": "Alat Ukur Magnet Bumi Presisi." },
  { "en": "Teslameter Adalah Nama Lain Dari?", "id": "Gaussmeter." },
  { "en": "Alat Pacu Jantung Bisa Terganggu Oleh?", "id": "Medan Magnet Kuat." },
  { "en": "Peringatan Pada Pasien MRI (Magnetic Resonance Imaging)?", "id": "Lepas Semua Logam Dan Elektronik." },
  { "en": "Tato Tinta Logam Bisa Apa Saat MRI?", "id": "Bisa Terasa Panas Atau Terbakar." },
  { "en": "Biomagnetisme Mempelajari Tentang Apa?", "id": "Fenomena Magnetik Pada Makhluk Hidup." },
  { "en": "Bakteri Magnetotactic Memiliki Apa Di Tubuhnya?", "id": "Magnetosome Atau Kristal Magnetik." },
  { "en": "Apa Fungsi Magnetosome Bagi Bakteri?", "id": "Navigasi Searah Medan Bumi." },
  { "en": "Hiu Mendeteksi Mangsa Menggunakan Apa?", "id": "Medan Listrik Lemah Mangsa." },
  { "en": "Organ Hiu Pendeteksi Listrik Disebut?", "id": "Ampullae Of Lorenzini." },
  { "en": "Apakah Manusia Punya Indera Magnetik?", "id": "Belum Terbukti Secara Ilmiah." },
  { "en": "Terapi TMS (Transcranial Magnetic Stimulation) Menggunakan?", "id": "Pulsa Magnetik Ke Otak." },
  { "en": "TMS (Transcranial Magnetic Stimulation) Digunakan Untuk Mengobati?", "id": "Depresi Berat." },
  { "en": "Hukum Induksi Faraday Menjelaskan Prinsip Apa?", "id": "Pembangkitan Listrik." },
  { "en": "GGL (Gaya Gerak Listrik) Maksimum Generator Saat Sudut?", "id": "Sembilan Puluh Derajat Terhadap Medan." },
  { "en": "GGL (Gaya Gerak Listrik) Nol Generator Saat Sudut?", "id": "Nol Derajat Terhadap Medan." },
  { "en": "Apa Itu Rangkaian RLC (Resistor Induktor Kapasitor)?", "id": "Rangkaian Resistor, Induktor, Kapasitor." },
  { "en": "Impedansi Adalah Gabungan Dari Apa?", "id": "Resistansi Dan Reaktansi." },
  { "en": "Satuan Impedansi Adalah?", "id": "Ohm." },
  { "en": "Pada Resonansi RLC Seri, Impedansi Bernilai?", "id": "Minimum Sebesar Nilai Resistor." },
  { "en": "Pada Resonansi RLC Seri, Arus Bernilai?", "id": "Maksimum." },
  { "en": "Pada Resonansi RLC Paralel, Impedansi Bernilai?", "id": "Maksimum." },
  { "en": "Frekuensi Resonansi Berbanding Terbalik Dengan?", "id": "Akar Induktansi Kali Kapasitansi." },
  { "en": "Filter Low Pass Induktor Meneruskan Apa?", "id": "Frekuensi Rendah." },
  { "en": "Filter High Pass Induktor Menahan Apa?", "id": "Frekuensi Rendah." },
  { "en": "Filter Band Pass Meneruskan Apa?", "id": "Rentang Frekuensi Tertentu." },
  { "en": "Crossover Audio Menggunakan Komponen Apa?", "id": "Induktor Dan Kapasitor." },
  { "en": "Tweeter Speaker Diberi Filter Jenis Apa?", "id": "High Pass Filter." },
  { "en": "Woofer Speaker Diberi Filter Jenis Apa?", "id": "Low Pass Filter." },
  { "en": "Apa Fungsi Trafo Matching Impedansi?", "id": "Menyesuaikan Beban Dengan Sumber." },
  { "en": "Contoh Penggunaan Trafo Matching Adalah?", "id": "Koneksi Amplifier Ke Speaker." },
  { "en": "Kabel Twisted Pair Mengurangi Apa?", "id": "Interferensi Elektromagnetik." },
  { "en": "Mengapa Kabel Dipilin (Twisted)?", "id": "Agar Medan Magnet Saling Meniadakan." },
  { "en": "Kabel UTP (Unshielded Twisted Pair) Tidak Punya?", "id": "Pelindung Aluminium Foil." },
  { "en": "Kabel STP (Shielded Twisted Pair) Punya Apa?", "id": "Pelindung Aluminium Foil." },
  { "en": "Konektor BNC (Bayonet Neill Concelman) Digunakan Untuk?", "id": "Kabel Koaksial." },
  { "en": "Apa Itu Crosstalk Pada Kabel?", "id": "Kebocoran Sinyal Ke Kabel Sebelah." },
  { "en": "Induksi Magnetik Menyebabkan Crosstalk Tipe Apa?", "id": "Inductive Coupling." },
  { "en": "Ground Loop Menyebabkan Masalah Apa?", "id": "Dengung Atau Hum Pada Audio." },
  { "en": "Cara Mengatasi Ground Loop Adalah?", "id": "Satu Titik Grounding Pusat." },
  { "en": "Trafo Balun Berfungsi Untuk Apa?", "id": "Mengubah Sinyal Seimbang Ke Tak Seimbang." },
  { "en": "Antena Dipol Termasuk Jenis Apa?", "id": "Antena Seimbang (Balanced)." },
  { "en": "Kabel Koaksial Termasuk Jenis Apa?", "id": "Saluran Tak Seimbang (Unbalanced)." },
  { "en": "Apa Itu GMR (Giant Magnetoresistance)?", "id": "Perubahan Resistansi Besar Akibat Magnet." },
  { "en": "GMR (Giant Magnetoresistance) Digunakan Pada Komponen Apa?", "id": "Kepala Baca Hard Disk Modern." },
  { "en": "Siapa Penemu Efek GMR (Giant Magnetoresistance)?", "id": "Albert Fert Dan Peter Grunberg." },
  { "en": "Apa Itu Ferrofluid Atau Cairan Magnetik?", "id": "Cairan Yang Tertarik Medan Magnet." },
  { "en": "Ferrofluid Terdiri Dari Partikel Ukuran Apa?", "id": "Nanopartikel Magnetik." },
  { "en": "Apa Bentuk Ferrofluid Saat Didekatkan Magnet?", "id": "Membentuk Duri Duri Tajam." },
  { "en": "Apa Fungsi Ferrofluid Pada Speaker?", "id": "Mendinginkan Voice Coil." },
  { "en": "Apa Itu Efek Kulit (Skin Effect)?", "id": "Arus Mengalir Di Permukaan Konduktor." },
  { "en": "Efek Kulit Terjadi Pada Frekuensi Apa?", "id": "Frekuensi Tinggi AC." },
  { "en": "Dampak Efek Kulit Pada Resistansi Kabel?", "id": "Resistansi Efektif Menjadi Lebih Besar." },
  { "en": "Hukum Hopkinson Berlaku Untuk Rangkaian Apa?", "id": "Rangkaian Magnetik." },
  { "en": "Hukum Hopkinson Analog Dengan Hukum Apa?", "id": "Hukum Ohm Di Listrik." },
  { "en": "Rumus Hukum Hopkinson Adalah?", "id": "GGM Sama Dengan Fluks Kali Reluktansi." },
  { "en": "Baja Silikon Digunakan Untuk Inti Apa?", "id": "Inti Transformator Dan Motor." },
  { "en": "Mengapa Silikon Ditambahkan Ke Baja Magnet?", "id": "Meningkatkan Resistivitas Listrik Bahan." },
  { "en": "Apa Keuntungan Resistivitas Tinggi Pada Inti?", "id": "Arus Pusar Menjadi Lebih Kecil." },
  { "en": "Apa Itu Sifat Anisotropi Magnetik?", "id": "Sifat Magnet Berbeda Tergantung Arah." },
  { "en": "Bahan Isotropik Memiliki Sifat Magnet Bagaimana?", "id": "Sama Kuat Ke Segala Arah." },
  { "en": "Tabung Sinar Katoda (CRT) Menggunakan Magnet Untuk?", "id": "Membelokkan Berkas Elektron." },
  { "en": "Kumparan Defleksi Pada TV Tabung Disebut?", "id": "Yoke Defleksi." },
  { "en": "Siklus Matahari Mempengaruhi Medan Magnet Apa?", "id": "Medan Magnet Antarplanet." },
  { "en": "Berapa Lama Satu Siklus Aktivitas Matahari?", "id": "Sekitar Sebelas Tahun." },
  { "en": "Apa Itu Magnetometer Fluxgate?", "id": "Sensor Arah Medan Magnet Sensitif." },
  { "en": "Kompas Gyro Bekerja Berdasarkan Prinsip Apa?", "id": "Momentum Sudut Dan Rotasi Bumi." },
  { "en": "Apakah Kompas Gyro Perlu Magnet Bumi?", "id": "Tidak Perlu Medan Magnet Bumi." },
  { "en": "Apa Itu Rem Magnetik?", "id": "Pengereman Tanpa Kontak Fisik." },
  { "en": "Rem Magnetik Memanfaatkan Prinsip Apa?", "id": "Arus Pusar Atau Eddy Current." },
  { "en": "Kereta Roller Coaster Menggunakan Rem Apa?", "id": "Rem Magnetik Permanen." },
  { "en": "Kwh Meter Analog Menggunakan Piringan Apa?", "id": "Piringan Aluminium Berputar." },
  { "en": "Piringan Kwh Meter Berputar Karena Apa?", "id": "Induksi Medan Magnet Arus Tegangan." },
  { "en": "Apa Itu Spintronika Dalam Fisika?", "id": "Elektronika Berbasis Spin Elektron." },
  { "en": "Spin Elektron Menghasilkan Momen Apa?", "id": "Momen Magnetik Intrinsik." },
  { "en": "Partikel Alpha Dibelokkan Magnet Ke Mana?", "id": "Berlawanan Arah Dengan Elektron." },
  { "en": "Partikel Gamma Dibelokkan Magnet Ke Mana?", "id": "Tidak Dibelokkan Sama Sekali." },
  { "en": "Mengapa Sinar Gamma Tidak Dibelokkan?", "id": "Karena Tidak Bermuatan Listrik." },
  { "en": "Apa Itu Betatron?", "id": "Akselerator Partikel Beta Atau Elektron." },
  { "en": "Betatron Menggunakan Perubahan Apa?", "id": "Perubahan Fluks Magnetik." },
  { "en": "Apa Itu Teras Toroida?", "id": "Inti Magnet Berbentuk Donat." },
  { "en": "Keunggulan Teras Toroida Adalah?", "id": "Minim Kebocoran Fluks Magnet." },
  { "en": "Balun (Balance Unbalance) Menggunakan Inti Apa?", "id": "Inti Ferrite Toroid." },
  { "en": "Apa Itu Magnetic Amplifier (Mag Amp)?", "id": "Penguat Sinyal Menggunakan Saturasi Inti." },
  { "en": "Kapan Magnetic Amplifier Populer Digunakan?", "id": "Sebelum Era Transistor." },
  { "en": "Saturasi Magnetik Artinya Apa?", "id": "Magnetisasi Bahan Sudah Maksimal." },
  { "en": "Saat Saturasi, Kenaikan Arus Menyebabkan?", "id": "Tidak Ada Kenaikan Kemagnetan Signifikan." },
  { "en": "Bahaya Trafo Yang Mengalami Saturasi?", "id": "Panas Berlebih Dan Gelombang Cacat." },
  { "en": "Apa Itu Magnet Superkonduktor?", "id": "Elektromagnet Dari Kawat Superkonduktor." },
  { "en": "Magnet Superkonduktor Mampu Menghasilkan Apa?", "id": "Medan Magnet Sangat Kuat Stabil." },
  { "en": "LHC (Large Hadron Collider) Menggunakan Magnet Apa?", "id": "Ribuan Magnet Superkonduktor." },
  { "en": "Apa Fungsi Magnet Di LHC (Large Hadron Collider)?", "id": "Membelokkan Dan Fokuskan Partikel." },
  { "en": "Berapa Suhu Operasional Magnet LHC?", "id": "Mendekati Nol Mutlak." },
  { "en": "Quench Pada Magnet Superkonduktor Adalah?", "id": "Hilangnya Sifat Superkonduktivitas Mendadak." },
  { "en": "Bahaya Quench Adalah?", "id": "Pelepasan Energi Panas Eksplosif." },
  { "en": "Apa Itu Magnetic Bottle?", "id": "Wadah Medan Magnet Untuk Plasma." },
  { "en": "Fusi Nuklir Membutuhkan Wadah Apa?", "id": "Tokamak Atau Botol Magnetik." },
  { "en": "Tokamak Menggunakan Medan Bentuk Apa?", "id": "Bentuk Toroida Atau Donat." },
  { "en": "ITER Adalah Proyek Tentang Apa?", "id": "Reaktor Fusi Nuklir Tokamak." },
  { "en": "Apa Itu TMR (Tunnel Magnetoresistance)?", "id": "Efek Terowongan Kuantum Magnetik." },
  { "en": "TMR Digunakan Pada Memori Jenis Apa?", "id": "MRAM (Magnetic Random Access Memory)." },
  { "en": "Keunggulan MRAM (Magnetic Random Access Memory) Adalah?", "id": "Cepat Dan Data Tidak Hilang." },
  { "en": "Apa Itu Magnetostriksi Joule?", "id": "Bahan Memanjang Saat Dimagnetisasi." },
  { "en": "Apa Itu Efek Villari?", "id": "Kebalikan Dari Magnetostriksi." },
  { "en": "Efek Villari Adalah Perubahan Apa?", "id": "Magnetisasi Akibat Tekanan Mekanik." },
  { "en": "Sensor Torsi Mobil Menggunakan Prinsip?", "id": "Magnetostriksi." },
  { "en": "Sonar Bawah Air Menggunakan Transduser Apa?", "id": "Transduser Magnetostriktif." },
  { "en": "Apa Itu Gradien Coil Pada MRI?", "id": "Kumparan Pengatur Lokasi Sinyal." },
  { "en": "Bunyi Bising MRI Berasal Dari Mana?", "id": "Getaran Gradien Coil." },
  { "en": "Apa Itu Shim Coil Pada MRI?", "id": "Kumparan Penyeragam Medan Magnet." },
  { "en": "Medan Magnet Statis MRI Diukur Dalam?", "id": "Tesla." },
  { "en": "Satu Tesla Sama Dengan Berapa Militesla?", "id": "Seribu Militesla." },
  { "en": "Satu Mikrotesla Sama Dengan Berapa Nanotesla?", "id": "Seribu Nanotesla." },
  { "en": "Berapa Kuat Medan Magnet Bumi Rata Rata?", "id": "Sekitar Lima Puluh Mikrotesla." },
  { "en": "Magnet Kulkas Memiliki Kekuatan Berapa?", "id": "Sekitar Lima Militesla." },
  { "en": "Magnet Neodymium Kecil Bisa Mencapai Berapa?", "id": "Satu Koma Dua Tesla." },
  { "en": "Apa Itu SAR (Specific Absorption Rate)?", "id": "Laju Penyerapan Energi Elektromagnetik Tubuh." },
  { "en": "Batas Aman SAR Untuk Ponsel Adalah?", "id": "Di Bawah Dua Watt Per Kilogram." },
  { "en": "Radiasi HP Termasuk Radiasi Apa?", "id": "Non Ionisasi." },
  { "en": "Gelombang Mikro Memanaskan Air Dengan Cara?", "id": "Rotasi Dipol Molekul Air." },
  { "en": "Apakah Gelombang Mikro Memerlukan Medan Magnet?", "id": "Ya, Bagian Dari Gelombang Elektromagnetik." },
  { "en": "Polarisasi Cahaya Dapat Putar Karena Magnet?", "id": "Ya, Efek Faraday." },
  { "en": "Efek Faraday Optik Terjadi Di Mana?", "id": "Dalam Bahan Dielektrik Bermedan Magnet." },
  { "en": "Efek Kerr Magneto-Optik Adalah?", "id": "Pemantulan Cahaya Di Permukaan Magnet." },
  { "en": "Isolator Optik Menggunakan Prinsip Apa?", "id": "Efek Faraday." },
  { "en": "Fungsi Isolator Optik Adalah?", "id": "Cahaya Hanya Lewat Satu Arah." },
  { "en": "Kabel Fiber Optik Terganggu Magnet Tidak?", "id": "Sama Sekali Tidak Terganggu." },
  { "en": "Mengapa Fiber Optik Kebal EMI?", "id": "Menggunakan Cahaya Bukan Listrik." },
  { "en": "Apa Itu Magnetic Heading?", "id": "Arah Pesawat Terhadap Utara Magnet." },
  { "en": "Apa Itu True Heading?", "id": "Arah Pesawat Terhadap Utara Sejati." },
  { "en": "Variasi Magnetik Adalah Beda Antara?", "id": "Utara Sejati Dan Utara Magnet." },
  { "en": "Deviasi Magnetik Disebabkan Oleh Apa?", "id": "Logam Dan Listrik Di Pesawat." },
  { "en": "Kompensasi Kompas Dilakukan Untuk Apa?", "id": "Menghilangkan Deviasi Magnetik." },
  { "en": "Magnetometer SQUID Perlu Pendingin Apa?", "id": "Nitrogen Cair Atau Helium Cair." },
  { "en": "Sensor Hall Linier Outputnya Berupa?", "id": "Tegangan Analog Sebanding Medan." },
  { "en": "Sensor Hall Digital Outputnya Berupa?", "id": "Logika High Atau Low." },
  { "en": "Aplikasi Sensor Hall Digital Adalah?", "id": "Penghitung Putaran Roda." },
  { "en": "Encoder Motor Menggunakan Sensor Apa?", "id": "Sensor Hall Atau Optik." },
  { "en": "Apa Itu Resolver Pada Motor?", "id": "Sensor Sudut Rotasi Transformer Putar." },
  { "en": "LVDT (Linear Variable Differential Transformer) Adalah?", "id": "Sensor Posisi Linear Induktif." },
  { "en": "Inti LVDT Bergerak Di Dalam Apa?", "id": "Di Dalam Kumparan." },
  { "en": "Apa Itu Fringing Effect Pada Celah Udara?", "id": "Garis Gaya Magnet Melebar Keluar." },
  { "en": "Fringing Effect Menyebabkan Kerapatan Fluks Menjadi?", "id": "Berkurang Di Bagian Celah Udara." },
  { "en": "Apa Itu Faktor Tumpuk (Stacking Factor) Inti?", "id": "Rasio Logam Murni Terhadap Volume." },
  { "en": "Mengapa Faktor Tumpuk Selalu Kurang Dari Satu?", "id": "Karena Adanya Lapisan Isolasi Laminasi." },
  { "en": "Apa Itu Reaksi Jangkar Pada Generator DC?", "id": "Distorsi Medan Utama Oleh Arus Jangkar." },
  { "en": "Apa Dampak Negatif Dari Reaksi Jangkar?", "id": "Timbul Bunga Api Pada Komutator." },
  { "en": "Apa Fungsi Kutub Bantu (Interpole) Pada Motor?", "id": "Memperbaiki Komutasi Dan Reaksi Jangkar." },
  { "en": "Kutub Bantu Dipasang Seri Dengan Apa?", "id": "Seri Dengan Kumparan Jangkar." },
  { "en": "Apa Itu Efek Barkhausen Pada Magnet?", "id": "Lompatan Magnetisasi Akibat Pergeseran Domain." },
  { "en": "Efek Barkhausen Menghasilkan Suara Berupa?", "id": "Bunyi Desis Saat Dikuatkan." },
  { "en": "Efek Einstein De Haas Menunjukkan Apa?", "id": "Hubungan Magnetisme Dengan Momentum Sudut." },
  { "en": "Benda Yang Dimagnetisasi Tiba Tiba Akan?", "id": "Berotasi Sedikit." },
  { "en": "Apa Kebalikan Dari Efek Einstein De Haas?", "id": "Efek Barnett." },
  { "en": "Efek Barnett Terjadi Jika Benda Feromagnetik Diapakan?", "id": "Diputar Dengan Kecepatan Tinggi." },
  { "en": "Head Tulis Hard Disk Menggunakan Prinsip?", "id": "Induksi Elektromagnetik Cincin Terbelah." },
  { "en": "Apa Itu PMR (Perpendicular Magnetic Recording)?", "id": "Perekaman Data Dengan Bit Tegak." },
  { "en": "Keunggulan PMR (Perpendicular Magnetic Recording) Adalah?", "id": "Kerapatan Data Lebih Tinggi." },
  { "en": "SMR (Shingled Magnetic Recording) Menulis Data Secara?", "id": "Tumpang Tindih Seperti Genteng Atap." },
  { "en": "Bias AC (Alternating Current) Pada Pita Kaset Untuk?", "id": "Mengurangi Distorsi Rekaman Audio." },
  { "en": "NFC (Near Field Communication) Menggunakan Prinsip Apa?", "id": "Induksi Magnetik Jarak Pendek." },
  { "en": "Frekuensi Operasional NFC (Near Field Communication) Adalah?", "id": "Tiga Belas Koma Lima Enam Megahertz." },
  { "en": "Berapa Jarak Maksimum NFC (Near Field Communication)?", "id": "Kurang Dari Sepuluh Sentimeter." },
  { "en": "Wireless Charging Menggunakan Dua Kumparan Yaitu?", "id": "Transmitter Dan Receiver." },
  { "en": "Standar Qi Pada Wireless Charging Menggunakan?", "id": "Induksi Magnetik Resonansi." },
  { "en": "Apa Itu Efek Proximitas Pada Kabel?", "id": "Arus Terdesak Medan Kabel Sebelah." },
  { "en": "Efek Proximitas Menyebabkan Kenaikan Apa?", "id": "Resistansi AC Konduktor." },
  { "en": "Kawat Litz Terdiri Dari Apa?", "id": "Banyak Serabut Kawat Terisolasi." },
  { "en": "Tujuan Penggunaan Kawat Litz Adalah?", "id": "Mengurangi Efek Kulit Dan Proximitas." },
  { "en": "Permalloy Adalah Paduan Logam Apa?", "id": "Nikel Dan Besi." },
  { "en": "Sifat Utama Permalloy Adalah?", "id": "Permeabilitas Sangat Tinggi." },
  { "en": "Mu Metal Digunakan Khusus Untuk Apa?", "id": "Pelindung Interferensi Magnetik." },
  { "en": "Mengapa Mu Metal Harus Dianil (Annealing)?", "id": "Mengembalikan Sifat Magnetik Setelah Dibentuk." },
  { "en": "Neraca Gouy Digunakan Untuk Mengukur Besaran?", "id": "Suseptibilitas Magnetik Sampel." },
  { "en": "Pada Neraca Gouy Sampel Ditarik Oleh?", "id": "Gradien Medan Magnet." },
  { "en": "Apa Itu Potensial Vektor Magnetik A?", "id": "Besaran Vektor Pembantu Hitung Medan." },
  { "en": "Rotasi Dari Potensial Vektor A Menghasilkan?", "id": "Medan Magnet B." },
  { "en": "Potensial Skalar Magnetik Hanya Berlaku Di?", "id": "Daerah Tanpa Arus Listrik." },
  { "en": "Apa Itu Sabuk Van Allen Dalam?", "id": "Sabuk Radiasi Proton Energi Tinggi." },
  { "en": "Apa Itu Sabuk Van Allen Luar?", "id": "Sabuk Radiasi Elektron Energi Tinggi." },
  { "en": "Anomali Atlantik Selatan Adalah Wilayah Apa?", "id": "Medan Magnet Bumi Terlemah." },
  { "en": "Satelit Yang Lewat Anomali Atlantik Selatan Harus?", "id": "Mematikan Sensor Sensitif." },
  { "en": "Dinamo Tamiya Menggunakan Magnet Di Mana?", "id": "Di Stator Atau Casing." },
  { "en": "Rotor Dinamo Mainan Biasanya Memiliki Berapa Kutub?", "id": "Tiga Kutub." },
  { "en": "Apa Fungsi Kapasitor Di Dinamo Mainan?", "id": "Meredam Percikan Api Komutator." },
  { "en": "Buzzer Piezoelektrik Menggunakan Magnet Tidak?", "id": "Tidak Menggunakan Magnet." },
  { "en": "Buzzer Magnetik Menggunakan Komponen Apa?", "id": "Kumparan Dan Pelat Logam." },
  { "en": "Apa Itu Waktu Mati (Dead Time) Inverter?", "id": "Jeda Waktu Mencegah Korsleting." },
  { "en": "Trafo Pulsa Digunakan Untuk Mentransfer Apa?", "id": "Sinyal Pemicu Gate MOSFET." },
  { "en": "Sifat Trafo Pulsa Yang Penting Adalah?", "id": "Kapasitansi Parasit Rendah." },
  { "en": "Induktansi Bocor Pada Trafo Disebabkan Oleh?", "id": "Fluks Yang Tidak Melingkupi Sekunder." },
  { "en": "Snubber Circuit Berfungsi Untuk Apa?", "id": "Meredam Lonjakan Tegangan Induktif." },
  { "en": "Dioda Flyback Dipasang Paralel Dengan?", "id": "Beban Induktif Seperti Relay." },
  { "en": "Fungsi Dioda Flyback Adalah?", "id": "Mengalirkan Arus Balik Saat Off." },
  { "en": "Apa Itu Coilgun Atau Gauss Gun?", "id": "Senjata Elektromagnetik Pelempar Proyektil." },
  { "en": "Coilgun Menggunakan Prinsip Tarikan Apa?", "id": "Tarikan Solenoida Terhadap Feromagnetik." },
  { "en": "Apa Itu Railgun?", "id": "Peluncur Proyektil Dengan Rel Konduktor." },
  { "en": "Railgun Menggunakan Gaya Apa?", "id": "Gaya Lorentz Arus Tinggi." },
  { "en": "Apa Kendala Utama Membuat Railgun?", "id": "Rel Cepat Rusak Karena Gesekan." },
  { "en": "Apa Itu Magnetic Stirrer Laboratorium?", "id": "Pengaduk Larutan Menggunakan Magnet Putar." },
  { "en": "Batang Pengaduk Magnetic Stirrer Dilapisi Apa?", "id": "Plastik Teflon Atau PTFE." },
  { "en": "Mengapa Dilapisi Teflon?", "id": "Agar Tahan Bahan Kimia." },
  { "en": "Separator Magnetik Digunakan Di Industri Untuk?", "id": "Memisahkan Logam Dari Non Logam." },
  { "en": "Contoh Penggunaan Separator Magnetik Adalah?", "id": "Pabrik Pengolahan Makanan." },
  { "en": "Kopling Magnetik Menghubungkan Poros Tanpa?", "id": "Tanpa Kontak Fisik Langsung." },
  { "en": "Keuntungan Pompa Kopling Magnetik Adalah?", "id": "Tidak Ada Kebocoran Seal." },
  { "en": "Apa Itu Magnet Alnico?", "id": "Magnet Paduan Aluminium Nikel Cobalt." },
  { "en": "Kelebihan Magnet Alnico Adalah?", "id": "Tahan Suhu Sangat Tinggi." },
  { "en": "Kekurangan Magnet Alnico Adalah?", "id": "Mudah Demagnetisasi Jika Salah Penanganan." },
  { "en": "Magnet Samarium Cobalt Termasuk Jenis?", "id": "Magnet Tanah Jarang (Rare Earth)." },
  { "en": "Apa Keunggulan Samarium Cobalt Dibanding Neodymium?", "id": "Lebih Tahan Karat Dan Panas." },
  { "en": "Apa Itu Tegangan Hall?", "id": "Beda Potensial Akibat Efek Hall." },
  { "en": "Koefisien Hall Bergantung Pada?", "id": "Jumlah Pembawa Muatan Bahan." },
  { "en": "Semikonduktor Tipe N Memiliki Koefisien Hall?", "id": "Bernilai Negatif." },
  { "en": "Semikonduktor Tipe P Memiliki Koefisien Hall?", "id": "Bernilai Positif." },
  { "en": "Flowmeter Elektromagnetik Mengukur Debit Cairan?", "id": "Cairan Yang Konduktif Saja." },
  { "en": "Prinsip Flowmeter Elektromagnetik Adalah?", "id": "Hukum Induksi Faraday." },
  { "en": "Apa Itu Magnetorquer Pada Satelit?", "id": "Kumparan Pengatur Posisi Satelit." },
  { "en": "Magnetorquer Berinteraksi Dengan Apa?", "id": "Medan Magnet Bumi." },
  { "en": "Yo-yo De-spin Menggunakan Prinsip Apa?", "id": "Kekekalan Momentum Sudut." },
  { "en": "Apakah Cahaya Dipengaruhi Medan Magnet Vakum?", "id": "Tidak Dipengaruhi Secara Langsung." },
  { "en": "Efek Zeeman Adalah Terpecahnya Apa?", "id": "Garis Spektrum Atom Dalam Magnet." },
  { "en": "Efek Zeeman Digunakan Astronom Untuk?", "id": "Mengukur Medan Magnet Bintang." },
  { "en": "Efek Voigt Adalah Birefringence Magneto-Optik Pada?", "id": "Uap Gas." },
  { "en": "Cotton-Mouton Effect Adalah Analog Listrik Dari?", "id": "Efek Kerr Elektro-Optik." },
  { "en": "Hukum Gauss Magnetisme Merupakan Persamaan Maxwell Ke?", "id": "Kedua." },
  { "en": "Hukum Ampere Merupakan Persamaan Maxwell Ke?", "id": "Keempat." },
  { "en": "Hukum Faraday Merupakan Persamaan Maxwell Ke?", "id": "Ketiga." },
  { "en": "Hukum Gauss Listrik Merupakan Persamaan Maxwell Ke?", "id": "Pertama." },
  { "en": "Medan Listrik Statis Bersifat Konservatif Artinya?", "id": "Integral Tertutupnya Nol." },
  { "en": "Apakah Medan Listrik Induksi Bersifat Konservatif?", "id": "Tidak, Non Konservatif." },
  { "en": "Garis Medan Listrik Induksi Bentuknya?", "id": "Melimgkar Tertutup." },
  { "en": "Apa Itu Arus Magnetisasi?", "id": "Arus Imajiner Di Permukaan Material." },
  { "en": "Bound Current Atau Arus Terikat Muncul Di?", "id": "Dalam Bahan Yang Termagnetisasi." },
  { "en": "Free Current Atau Arus Bebas Mengalir Di?", "id": "Kawat Konduktor." },
  { "en": "Persamaan Gelombang Elektromagnetik Diturunkan Dari?", "id": "Empat Persamaan Maxwell." },
  { "en": "Impedansi Ruang Hampa Bernilai Sekitar?", "id": "Tiga Ratus Tujuh Puluh Tujuh Ohm." },
  { "en": "Laju Cahaya Adalah Satu Per Akar?", "id": "Mu Nol Kali Epsilon Nol." },
  { "en": "Apa Itu Efek Magnetokalorik Pada Bahan?", "id": "Perubahan Suhu Akibat Perubahan Magnetisasi." },
  { "en": "Efek Magnetokalorik Digunakan Untuk Aplikasi Apa?", "id": "Pendingin Magnetik Atau Kulkas Magnetik." },
  { "en": "Apa Nama Bahan Magnetik Transparan Cahaya?", "id": "Yttrium Iron Garnet." },
  { "en": "Motor Linear Menghasilkan Gerakan Jenis Apa?", "id": "Gerakan Lurus Atau Translasi." },
  { "en": "Kereta Maglev Menggunakan Motor Jenis Apa?", "id": "Motor Linear Sinkron." },
  { "en": "Apa Fungsi Automatic Voltage Regulator Generator?", "id": "Menstabilkan Tegangan Keluaran Generator." },
  { "en": "Automatic Voltage Regulator Mengatur Arus Apa?", "id": "Arus Penguat Medan Atau Exciter." },
  { "en": "Apa Itu Fluxgate Compass?", "id": "Kompas Elektronik Tanpa Jarum Bergerak." },
  { "en": "Fluxgate Compass Banyak Digunakan Di Mana?", "id": "Pesawat Terbang Dan Kapal Laut." },
  { "en": "Apa Itu Magnetic Bubble Memory?", "id": "Memori Non Volatil Teknologi Lama." },
  { "en": "Data Pada Bubble Memory Disimpan Di?", "id": "Domain Magnetik Berbentuk Gelembung." },
  { "en": "Apa Itu Bahan Sendust?", "id": "Serbuk Logam Besi Silikon Aluminium." },
  { "en": "Apa Keunggulan Bahan Inti Sendust?", "id": "Rugi Histeresis Rendah Frekuensi Tinggi." },
  { "en": "Inti Bubuk Besi Digunakan Untuk Apa?", "id": "Induktor Filter Dan Choke." },
  { "en": "Apa Itu Celah Udara Terdistribusi?", "id": "Celah Udara Mikroskopis Antar Serbuk." },
  { "en": "Apa Fungsi Damper Winding Pada Generator?", "id": "Meredam Osilasi Saat Perubahan Beban." },
  { "en": "Damper Winding Mirip Dengan Rotor Apa?", "id": "Rotor Sangkar Tupai." },
  { "en": "Apa Itu Magnetic Clutch Pada Mobil?", "id": "Kopling Kompresor AC Mobil." },
  { "en": "Kapan Magnetic Clutch Terhubung?", "id": "Saat Arus Mengalir Ke Solenoida." },
  { "en": "Apa Itu Voice Coil Motor Hard Disk?", "id": "Penggerak Lengan Pembaca Hard Disk." },
  { "en": "Voice Coil Motor Menggunakan Magnet Apa?", "id": "Magnet Neodymium Sangat Kuat." },
  { "en": "Apa Itu Platter Pada Hard Disk?", "id": "Piringan Tempat Menyimpan Data Magnetik." },
  { "en": "Platter Terbuat Dari Bahan Dasar Apa?", "id": "Kaca Atau Aluminium Berlapis Magnet." },
  { "en": "Sektor Pada Hard Disk Adalah?", "id": "Bagian Terkecil Penyimpanan Data." },
  { "en": "Track Pada Hard Disk Berbentuk Apa?", "id": "Lingkaran Konsentris." },
  { "en": "Apa Itu Spindle Motor?", "id": "Motor Pemutar Piringan Hard Disk." },
  { "en": "Kecepatan Putar Hard Disk Diukur Dalam?", "id": "Rotasi Per Menit." },
  { "en": "Apa Itu De Gausing Coil Di TV?", "id": "Kumparan Penghilang Magnet Tabung Gambar." },
  { "en": "Warna Layar TV Belang Disebabkan Oleh?", "id": "Magnetisasi Masker Bayangan Tabung." },
  { "en": "Resonansi Feromagnetik Terjadi Pada Gelombang Apa?", "id": "Gelombang Mikro." },
  { "en": "Gyrator Adalah Komponen Pasif Dua Kutub?", "id": "Ya, Pembalik Impedansi." },
  { "en": "Gyrator Dapat Menyimulasikan Sifat Komponen Apa?", "id": "Komponen Induktor." },
  { "en": "Sirkulator Magnetik Memiliki Berapa Port?", "id": "Tiga Atau Empat Port." },
  { "en": "Fungsi Sirkulator Pada Radar Adalah?", "id": "Memisahkan Sinyal Kirim Dan Terima." },
  { "en": "Sirkulator Menggunakan Bahan Magnetik Apa?", "id": "Bahan Ferrite." },
  { "en": "Apa Itu YIG (Yttrium Iron Garnet)?", "id": "Kristal Ferrite Sintetis." },
  { "en": "YIG (Yttrium Iron Garnet) Digunakan Sebagai?", "id": "Filter Dan Osilator Gelombang Mikro." },
  { "en": "Filter YIG Dapat Ditala Menggunakan Apa?", "id": "Mengubah Kuat Medan Magnet Luar." },
  { "en": "Apa Itu Magnetometer Proton Precession?", "id": "Pengukur Magnet Menggunakan Resonansi Proton." },
  { "en": "Cairan Apa Yang Dipakai Magnetometer Proton?", "id": "Air Murni Atau Minyak Tanah." },
  { "en": "Apa Itu Magnetometer Overhauser?", "id": "Versi Canggih Dari Magnetometer Proton." },
  { "en": "Satuan Gamma Dalam Magnet Setara Dengan?", "id": "Satu Nanotesla." },
  { "en": "Apa Itu Paleointensitas?", "id": "Kekuatan Medan Magnet Bumi Purba." },
  { "en": "Kapan Medan Magnet Bumi Terkuat?", "id": "Sekitar Dua Ribu Tahun Lalu." },
  { "en": "Apakah Medan Magnet Bumi Sedang Melemah?", "id": "Ya, Sedang Mengalami Pelemahan." },
  { "en": "Ekskursi Geomagnetik Adalah Peristiwa Apa?", "id": "Pembalikan Kutub Yang Tidak Sempurna." },
  { "en": "Peristiwa Laschamp Adalah Contoh Dari Apa?", "id": "Ekskursi Geomagnetik Singkat." },
  { "en": "Apa Itu Magnetopause?", "id": "Batas Magnetosfer Dan Angin Surya." },
  { "en": "Apa Itu Bow Shock?", "id": "Gelombang Kejut Depan Magnetosfer." },
  { "en": "Jarak Magnetopause Dari Bumi Adalah?", "id": "Sekitar Sepuluh Kali Jari Jari Bumi." },
  { "en": "Sabuk Radiasi Ketiga Muncul Saat Apa?", "id": "Badai Matahari Sangat Kuat." },
  { "en": "Apa Itu Arus Cincin Atau Ring Current?", "id": "Arus Listrik Mengelilingi Bumi." },
  { "en": "Arus Cincin Menyebabkan Penurunan Apa?", "id": "Kuat Medan Magnet Permukaan Bumi." },
  { "en": "Indeks Dst Mengukur Kekuatan Apa?", "id": "Kekuatan Arus Cincin Magnetosfer." },
  { "en": "Apa Itu Electrojet Auroral?", "id": "Arus Listrik Di Ionosfer Kutub." },
  { "en": "GIC (Geomagnetically Induced Current) Berbahaya Bagi?", "id": "Jaringan Listrik Tegangan Ekstra Tinggi." },
  { "en": "Trafo Gardu Induk Bisa Rusak Karena?", "id": "Arus Searah Induksi Geomagnetik." },
  { "en": "Apa Itu Superparamagnetisme?", "id": "Fluktuasi Magnetik Pada Nanopartikel." },
  { "en": "Nanopartikel Magnetik Digunakan Dalam Medis Untuk?", "id": "Pengantaran Obat Tertarget." },
  { "en": "Hipertermia Magnetik Adalah Terapi Untuk?", "id": "Membunuh Sel Kanker Dengan Panas." },
  { "en": "Bahan Apa Yang Dipakai Hipertermia Magnetik?", "id": "Nanopartikel Besi Oksida." },
  { "en": "Apakah Emas Bersifat Magnetik?", "id": "Bersifat Diamagnetik Lemah." },
  { "en": "Apakah Perak Bersifat Magnetik?", "id": "Bersifat Diamagnetik Lemah." },
  { "en": "Pyrolytic Carbon Adalah Bahan Paling?", "id": "Paling Diamagnetik Di Alam." },
  { "en": "Benda Apa Yang Bisa Melayang Diatas Karbon?", "id": "Magnet Neodymium Kecil." },
  { "en": "Apa Itu Magnet Cair Ferromagnetik?", "id": "Belum Ditemukan Secara Alami." },
  { "en": "Ferrofluid Berbeda Dengan Magnet Cair Karena?", "id": "Ferrofluid Perlu Medan Magnet Luar." },
  { "en": "Apa Itu Spin Glass?", "id": "Sistem Magnetik Dengan Spin Acak." },
  { "en": "Frustrasi Magnetik Terjadi Ketika?", "id": "Spin Tidak Bisa Stabil Sempurna." },
  { "en": "Es Spin Atau Spin Ice Adalah?", "id": "Bahan Dengan Perilaku Mirip Es." },
  { "en": "Monopole Magnetik Muncul Semu Di Mana?", "id": "Di Dalam Bahan Es Spin." },
  { "en": "Apa Itu Magnetar?", "id": "Bintang Neutron Medan Magnet Ekstrem." },
  { "en": "Kekuatan Medan Magnetar Mencapai?", "id": "Miliaran Hingga Triliunan Tesla." },
  { "en": "Gempa Bintang Atau Starquake Terjadi Di?", "id": "Kerak Bintang Magnetar." },
  { "en": "Soft Gamma Repeater Adalah Emisi Dari?", "id": "Magnetar Yang Sedang Aktif." },
  { "en": "Galaksi Bima Sakti Punya Medan Magnet?", "id": "Ya, Memiliki Medan Magnet Lemah." },
  { "en": "Asal Usul Medan Magnet Galaksi Adalah?", "id": "Teori Dinamo Galaksi." },
  { "en": "Apa Itu Efek Zeeman Normal?", "id": "Pemisahan Garis Spektrum Menjadi Tiga." },
  { "en": "Apa Itu Efek Zeeman Anomalous?", "id": "Pemisahan Menjadi Lebih Banyak Garis." },
  { "en": "Efek Paschen Back Terjadi Saat?", "id": "Medan Magnet Sangat Kuat." },
  { "en": "Bilangan Kuantum Magnetik Menentukan Apa?", "id": "Orientasi Orbital Dalam Ruang." },
  { "en": "Simbol Bilangan Kuantum Magnetik Adalah?", "id": "M Kecil." },
  { "en": "Nilai Bilangan Kuantum Magnetik Berkisar?", "id": "Dari Min L Sampai Plus L." },
  { "en": "Eksperimen Stern Gerlach Membuktikan Adanya?", "id": "Kuantisasi Momentum Sudut Dan Spin." },
  { "en": "Dalam Stern Gerlach, Atom Perak Terbelah?", "id": "Menjadi Dua Berkas Terpisah." },
  { "en": "Resonansi Paramagnetik Elektron (EPR) Adalah?", "id": "Spektroskopi Untuk Elektron Tak Berpasangan." },
  { "en": "EPR (Electron Paramagnetic Resonance) Mirip Dengan?", "id": "NMR Atau MRI Tapi Elektron." },
  { "en": "Frekuensi EPR Biasanya Pada Kisaran?", "id": "Gelombang Mikro." },
  { "en": "Radikal Bebas Dideteksi Menggunakan Alat?", "id": "Spektrometer EPR." },
  { "en": "Apa Itu Magnetisme Inti?", "id": "Sifat Magnetik Dari Inti Atom." },
  { "en": "Magneton Nuklir Jauh Lebih Kecil Dari?", "id": "Magneton Bohr." },
  { "en": "Rasio Gyromagnetic Adalah Perbandingan?", "id": "Momen Magnetik Dan Momentum Sudut." },
  { "en": "Frekuensi Larmor Adalah Frekuensi Apa?", "id": "Presesi Momen Magnetik Dalam Medan." },
  { "en": "Rumus Frekuensi Larmor Adalah?", "id": "Gamma Kali B." },
  { "en": "Waktu Relaksasi T1 Pada MRI Adalah?", "id": "Waktu Pemulihan Magnetisasi Longitudinal." },
  { "en": "Waktu Relaksasi T2 Pada MRI Adalah?", "id": "Waktu Hilangnya Magnetisasi Transversal." },
  { "en": "Kontras Gambar MRI Bergantung Pada?", "id": "Perbedaan T1 Dan T2 Jaringan." },
  { "en": "Apa Itu Pickup Humbucker Pada Gitar Listrik?", "id": "Pickup Ganda Pengurang Dengung." },
  { "en": "Bagaimana Cara Kerja Pickup Humbucker?", "id": "Dua Kumparan Fasa Berlawanan." },
  { "en": "Apa Itu Mikrofon Pita Atau Ribbon Microphone?", "id": "Mikrofon Menggunakan Pita Aluminium Tipis." },
  { "en": "Mikrofon Pita Sangat Sensitif Terhadap Apa?", "id": "Kecepatan Udara Dan Magnet Kuat." },
  { "en": "Apa Itu AMR (Anisotropic Magnetoresistance)?", "id": "Resistansi Berubah Sesuai Sudut Magnet." },
  { "en": "Sensor AMR (Anisotropic Magnetoresistance) Digunakan Untuk?", "id": "Kompas Digital Pada Ponsel Lama." },
  { "en": "Apa Itu Efek Wiegand?", "id": "Pulsa Listrik Dari Kawat Khusus." },
  { "en": "Kawat Wiegand Digunakan Pada Kartu Apa?", "id": "Kartu Kunci Hotel Model Lama." },
  { "en": "Apa Itu Metamaterial Magnetik?", "id": "Bahan Buatan Dengan Permeabilitas Negatif." },
  { "en": "Metamaterial Dapat Membuat Cahaya Menjadi?", "id": "Membelok Aneh Atau Terlihat Hilang." },
  { "en": "Apa Itu Logam Amorf Atau Metglas?", "id": "Logam Tanpa Struktur Kristal Teratur." },
  { "en": "Keunggulan Logam Amorf Pada Trafo Adalah?", "id": "Rugi Inti Sangat Rendah." },
  { "en": "Apa Itu Bahan Nanocrystalline?", "id": "Bahan Dengan Butiran Kristal Nanometer." },
  { "en": "Nanocrystalline Digunakan Untuk Komponen Apa?", "id": "Common Mode Choke." },
  { "en": "Apa Itu Common Mode Choke?", "id": "Induktor Penghilang Gangguan Pada Dua Kabel." },
  { "en": "Common Mode Choke Menahan Arus Apa?", "id": "Arus Gangguan Yang Searah Fasa." },
  { "en": "Apa Itu Differential Mode Choke?", "id": "Induktor Penyaring Arus Normal." },
  { "en": "Apa Itu Gelombang Alfven?", "id": "Gelombang Magnetik Dalam Plasma." },
  { "en": "Siapa Penemu Gelombang Alfven?", "id": "Hannes Alfven." },
  { "en": "Apa Itu Rekoneksi Magnetik?", "id": "Garis Medan Putus Dan Sambung Lagi." },
  { "en": "Rekoneksi Magnetik Melepaskan Energi Dalam Bentuk?", "id": "Panas Dan Energi Kinetik Partikel." },
  { "en": "Spiral Parker Menjelaskan Bentuk Apa?", "id": "Medan Magnet Antarplanet Tata Surya." },
  { "en": "Mengapa Medan Magnet Surya Berbentuk Spiral?", "id": "Karena Rotasi Matahari." },
  { "en": "Apa Itu Motor Reluktansi Beralih (Switched Reluctance)?", "id": "Motor Tanpa Magnet Permanen Di Rotor." },
  { "en": "Rotor Motor Reluktansi Terbuat Dari?", "id": "Baja Laminasi Bergerigi." },
  { "en": "Prinsip Kerja Motor Reluktansi Adalah?", "id": "Rotor Mencari Posisi Reluktansi Minimum." },
  { "en": "Apa Itu Motor Histeresis?", "id": "Motor Dengan Rotor Logam Keras." },
  { "en": "Kelebihan Motor Histeresis Adalah?", "id": "Putaran Sangat Halus Dan Tenang." },
  { "en": "Motor Histeresis Dulu Dipakai Untuk?", "id": "Pemutar Piringan Hitam Dan Jam." },
  { "en": "Apa Itu Bantalan Magnetik Aktif?", "id": "Bantalan Elektromagnet Dengan Kontrol Posisi." },
  { "en": "Aplikasi Bantalan Magnetik Aktif Adalah?", "id": "Kompresor Gas Dan Turbin Vakum." },
  { "en": "Apa Itu Bantalan Magnetik Pasif?", "id": "Bantalan Magnet Permanen Tanpa Listrik." },
  { "en": "Kelemahan Bantalan Magnetik Pasif Adalah?", "id": "Sulit Stabil Tanpa Bantuan Mekanis." },
  { "en": "Apa Itu Magnetofosfen?", "id": "Kilatan Cahaya Akibat Medan Magnet Kuat." },
  { "en": "Magnetofosfen Terjadi Di Organ Apa?", "id": "Retina Mata Manusia." },
  { "en": "Apa Itu STT-MRAM (Spin Transfer Torque)?", "id": "Memori Magnetik Generasi Baru." },
  { "en": "STT-MRAM Menulis Data Menggunakan?", "id": "Arus Listrik Terpolarisasi Spin." },
  { "en": "Apa Itu Racetrack Memory?", "id": "Memori Domain Wall Bergerak Di Kawat." },
  { "en": "Apa Itu Skyrmion Magnetik?", "id": "Pusaran Magnetik Stabil Ukuran Nano." },
  { "en": "Skyrmion Berpotensi Digunakan Untuk?", "id": "Penyimpanan Data Masa Depan." },
  { "en": "Apa Itu Saturable Reactor?", "id": "Induktor Dengan Inti Mudah Jenuh." },
  { "en": "Saturable Reactor Digunakan Sebagai?", "id": "Sakelar Atau Penguat Magnetik." },
  { "en": "Apa Itu Fluxgate Sensor?", "id": "Sensor Magnetik Presisi Rendah Daya." },
  { "en": "Apa Itu Magnetic Ink Character Recognition (MICR)?", "id": "Teknologi Tulisan Magnetik Pada Cek." },
  { "en": "Mengapa Cek Bank Menggunakan Tinta Magnet?", "id": "Mencegah Pemalsuan Dan Memudahkan Baca." },
  { "en": "Apa Itu Garis Koersivitas Tinggi (HiCo)?", "id": "Pita Magnetik Hitam Pada Kartu." },
  { "en": "Apa Itu Garis Koersivitas Rendah (LoCo)?", "id": "Pita Magnetik Cokelat Pada Kartu." },
  { "en": "Kartu Kredit Menggunakan Pita Jenis Apa?", "id": "Biasanya HiCo Agar Awet." },
  { "en": "Tiket Parkir Menggunakan Pita Jenis Apa?", "id": "Biasanya LoCo Agar Murah." },
  { "en": "Apa Itu Mainan Levitron?", "id": "Gasing Melayang Di Atas Magnet." },
  { "en": "Mengapa Levitron Bisa Stabil?", "id": "Efek Giroskopik Gasing." },
  { "en": "Grafit Pirolitik Digunakan Untuk Demonstrasi Apa?", "id": "Levitasi Diamagnetik." },
  { "en": "Apa Itu Quadrupole Magnetik?", "id": "Susunan Empat Kutub Magnet." },
  { "en": "Fungsi Quadrupole Pada Akselerator Partikel?", "id": "Memfokuskan Berkas Partikel." },
  { "en": "Apa Itu Sextupole Magnetik?", "id": "Susunan Enam Kutub Magnet." },
  { "en": "Fungsi Sextupole Pada Akselerator Partikel?", "id": "Koreksi Aberasi Kromatik Berkas." },
  { "en": "Apa Itu Undulator?", "id": "Deretan Magnet Bolak Balik." },
  { "en": "Undulator Menghasilkan Cahaya Apa?", "id": "Radiasi Sinkrotron Sinar X." },
  { "en": "Apa Itu Wiggler Magnet?", "id": "Mirip Undulator Tapi Medan Lebih Kuat." },
  { "en": "Apa Itu Pompa Elektromagnetik?", "id": "Pompa Cairan Logam Tanpa Baling Baling." },
  { "en": "Pompa Elektromagnetik Digunakan Di Reaktor Apa?", "id": "Reaktor Nuklir Pendingin Logam Cair." },
  { "en": "Apa Itu MHD (Magnetohydrodynamics)?", "id": "Studi Dinamika Fluida Konduktif Magnetik." },
  { "en": "Generator MHD Menghasilkan Listrik Dari?", "id": "Gas Plasma Yang Bergerak Cepat." },
  { "en": "Kapal Yamato 1 Menggunakan Penggerak Apa?", "id": "Penggerak Magnetohidrodinamik." },
  { "en": "Apa Kelemahan Penggerak Magnetohidrodinamik Kapal?", "id": "Efisiensi Rendah Dan Butuh Magnet Kuat." },
  { "en": "Apa Itu Efek Aharonov Bohm?", "id": "Partikel Dipengaruhi Potensial Vektor." },
  { "en": "Efek Aharonov Bohm Terjadi Di Daerah?", "id": "Daerah Tanpa Medan Magnet B." },
  { "en": "Apa Itu Dirac String?", "id": "Garis Fluks Imajiner Monopole." },
  { "en": "Teori Grand Unified Theory Memprediksi Apa?", "id": "Keberadaan Monopole Magnetik Berat." },
  { "en": "Apa Itu Magnetik Viskositas?", "id": "Keterlambatan Perubahan Magnetisasi Terhadap Waktu." },
  { "en": "Apa Itu Aftereffect Magnetik?", "id": "Perubahan Magnetisasi Setelah Medan Konstan." },
  { "en": "Hukum Snellius Berlaku Untuk Gelombang Elektromagnetik?", "id": "Ya, Pembiasan Cahaya." },
  { "en": "Apa Itu Konstanta Verdet?", "id": "Ukuran Kekuatan Rotasi Faraday Material." },
  { "en": "Bahan Dengan Konstanta Verdet Tinggi Adalah?", "id": "Kaca Timbal Berat Dan TGG." },
  { "en": "Apa Itu Kumparan Helmholtz?", "id": "Dua Kumparan Sejajar Jarak Sama Jari Jari." },
  { "en": "Keunggulan Kumparan Helmholtz Adalah?", "id": "Medan Magnet Sangat Homogen Di Tengah." },
  { "en": "Apa Itu Kumparan Maxwell?", "id": "Tiga Kumparan Untuk Medan Lebih Homogen." },
  { "en": "Apa Itu Kalibrasi Gaussmeter?", "id": "Menstandarkan Alat Ukur Medan Magnet." },
  { "en": "Zero Chamber Digunakan Untuk Apa?", "id": "Kalibrasi Titik Nol Gaussmeter." },
  { "en": "Apa Itu Hall Probe Transversal?", "id": "Probe Untuk Mengukur Medan Tegak Lurus." },
  { "en": "Apa Itu Hall Probe Axial?", "id": "Probe Untuk Mengukur Medan Searah Batang." },
  { "en": "Apa Itu Magnetic Pole Identifier?", "id": "Alat Cek Kutub Utara Atau Selatan." },
  { "en": "Apa Itu Viewing Film Magnetik?", "id": "Lembaran Hijau Melihat Pola Magnet." },
  { "en": "Prinsip Viewing Film Adalah?", "id": "Partikel Nikel Dalam Cairan Mikrokapsul." },
  { "en": "Apa Itu Magnet Bonded?", "id": "Serbuk Magnet Dicampur Plastik Atau Karet." },
  { "en": "Keunggulan Magnet Bonded Adalah?", "id": "Bisa Dibentuk Rumit Dan Fleksibel." },
  { "en": "Magnet Kulkas Promosi Termasuk Jenis?", "id": "Magnet Bonded Fleksibel." },
  { "en": "Apa Itu Magnet Sintered?", "id": "Serbuk Magnet Yang Ditekan Dan Dipanaskan." },
  { "en": "Keunggulan Magnet Sintered Adalah?", "id": "Kekuatan Magnet Paling Tinggi." },
  { "en": "Apakah Magnet Neodymium Tahan Korosi?", "id": "Tidak, Mudah Berkarat Tanpa Lapisan." },
  { "en": "Lapisan Pelindung Magnet Neodymium Biasanya?", "id": "Nikel Tembaga Nikel." },
  { "en": "Apa Itu Grading Magnet (N35, N52)?", "id": "Kode Kekuatan Energi Produk Maksimum." },
  { "en": "Mana Lebih Kuat N35 Atau N52?", "id": "N52 Jauh Lebih Kuat." },
  { "en": "Huruf Di Belakang Grade (M, H, SH) Artinya?", "id": "Ketahanan Terhadap Suhu Tinggi." },
  { "en": "Sifat Magnetik Stainless Steel 304 Adalah?", "id": "Umumnya Non Magnetik." },
  { "en": "Sifat Magnetik Stainless Steel 430 Adalah?", "id": "Bersifat Ferromagnetik Atau Menempel Magnet." },
  { "en": "Siapa Penulis Buku De Magnete Tahun 1600?", "id": "William Gilbert." },
  { "en": "William Gilbert Menyebut Bumi Sebagai Apa?", "id": "Magnet Raksasa." },
  { "en": "Apa Itu Penjaga Magnet Atau Keeper?", "id": "Besi Lunak Penutup Kutub Magnet." },
  { "en": "Apa Fungsi Penjaga Magnet Atau Keeper?", "id": "Mencegah Hilangnya Kemagnetan." },
  { "en": "Magnet Ladam Atau Tapal Kuda Berbentuk?", "id": "Huruf U." },
  { "en": "Mengapa Magnet Ladam Lebih Kuat Dari Batang?", "id": "Kutub Berdekatan Memperpendek Jalur Udara." },
  { "en": "Apa Itu Magnet Buatan?", "id": "Magnet Yang Dibuat Oleh Manusia." },
  { "en": "Apa Itu Lodestone?", "id": "Batu Magnet Alam." },
  { "en": "Cara Menyimpan Magnet Batang Yang Benar?", "id": "Berpasangan Dengan Kutub Berlawanan." },
  { "en": "Apa Itu Demagnetizer?", "id": "Alat Penghilang Sifat Magnet." },
  { "en": "Arus Bolak Balik Digunakan Untuk Demagnetisasi Karena?", "id": "Arah Domain Menjadi Acak." },
  { "en": "Apa Warna Silica Gel Trafo Saat Kering?", "id": "Berwarna Biru." },
  { "en": "Apa Warna Silica Gel Trafo Saat Basah?", "id": "Berwarna Merah Muda Atau Pink." },
  { "en": "Apa Fungsi Silica Gel Pada Transformator?", "id": "Menyerap Kelembaban Udara Pernapasan Trafo." },
  { "en": "Apa Fungsi Tangki Konservator Pada Trafo?", "id": "Menampung Pemuaian Minyak Trafo." },
  { "en": "Trafo Arus Atau Current Transformer Digunakan Untuk?", "id": "Mengukur Arus Besar Dengan Aman." },
  { "en": "Sisi Sekunder Trafo Arus Tidak Boleh Apa?", "id": "Tidak Boleh Rangkaian Terbuka." },
  { "en": "Trafo Tegangan Atau Potential Transformer Digunakan Untuk?", "id": "Mengukur Tegangan Tinggi." },
  { "en": "Apa Itu Shunt Resistor Pada Amperemeter?", "id": "Resistor Paralel Bernilai Sangat Rendah." },
  { "en": "Fungsi Shunt Resistor Adalah?", "id": "Membagi Arus Agar Meter Aman." },
  { "en": "Apa Itu Multiplier Resistor Pada Voltmeter?", "id": "Resistor Seri Bernilai Sangat Tinggi." },
  { "en": "Fungsi Multiplier Resistor Adalah?", "id": "Menahan Sebagian Besar Tegangan." },
  { "en": "Motor DC (Direct Current) Seri Memiliki Torsi?", "id": "Torsi Awal Sangat Tinggi." },
  { "en": "Motor DC (Direct Current) Shunt Memiliki Kecepatan?", "id": "Kecepatan Konstan Atau Stabil." },
  { "en": "Motor DC Seri Tidak Boleh Dinyalakan Tanpa?", "id": "Tanpa Beban." },
  { "en": "Mengapa Motor Seri Bahaya Tanpa Beban?", "id": "Kecepatan Akan Naik Tak Terkendali." },
  { "en": "Apa Itu Compound Motor?", "id": "Gabungan Motor Seri Dan Shunt." },
  { "en": "Hukum Lenz Sesuai Dengan Hukum Kekekalan?", "id": "Hukum Kekekalan Energi." },
  { "en": "Arus Foucault Adalah Nama Lain Dari?", "id": "Arus Pusar Atau Eddy Current." },
  { "en": "Apa Itu Rugi Histeresis Per Siklus?", "id": "Energi Panas Dari Gesekan Domain." },
  { "en": "Rumus Steinmetz Digunakan Untuk Menghitung?", "id": "Rugi Histeresis Pada Inti Besi." },
  { "en": "Rugi Eddy Current Berbanding Lurus Dengan?", "id": "Kuadrat Frekuensi Dan Ketebalan." },
  { "en": "Tanda Titik (Dot Convention) Pada Trafo Menandakan?", "id": "Polaritas Fasa Yang Sama." },
  { "en": "Apa Itu Flux Density Atau Kerapatan Fluks?", "id": "Fluks Magnetik Per Satuan Luas." },
  { "en": "Simbol Kerapatan Fluks Adalah?", "id": "B Besar." },
  { "en": "Apa Itu Intensitas Magnetik?", "id": "Gaya Magnet Per Satuan Kutub." },
  { "en": "Hubungan Reluktansi Dengan Panjang Jalur?", "id": "Berbanding Lurus." },
  { "en": "Hubungan Reluktansi Dengan Luas Penampang?", "id": "Berbanding Terbalik." },
  { "en": "Satuan Reluktansi Dalam SI Adalah?", "id": "Ampere Turn Per Weber." },
  { "en": "Kebalikan Dari Resistansi Adalah Konduktansi, Magnet?", "id": "Kebalikan Reluktansi Adalah Permeance." },
  { "en": "Garis Gaya Magnet Selalu Membentuk?", "id": "Kurva Tertutup." },
  { "en": "Apakah Garis Gaya Magnet Memiliki Ujung?", "id": "Tidak Ada Ujung Atau Pangkal." },
  { "en": "Apa Itu Pole Pitch Pada Motor?", "id": "Jarak Antara Dua Kutub Utama." },
  { "en": "Alat Ukur Megger Menggunakan Generator Apa?", "id": "Generator DC Tangan Atau Baterai." },
  { "en": "Apa Itu Magnetic Particle Inspection (MPI)?", "id": "Metode Uji Retak Non Destruktif." },
  { "en": "Prinsip Magnetic Particle Inspection Adalah?", "id": "Kebocoran Fluks Di Celah Retakan." },
  { "en": "Cairan Apa Yang Dipakai Di Magnetic Particle Inspection?", "id": "Minyak Dengan Serbuk Besi Fluoresens." },
  { "en": "Apa Itu Magnetic Separator Drum?", "id": "Drum Berputar Dengan Magnet Internal." },
  { "en": "Magnetic Separator Drum Memisahkan Bijih Apa?", "id": "Bijih Besi Dari Tanah." },
  { "en": "Crane Magnetik Mengangkat Besi Menggunakan?", "id": "Elektromagnet Raksasa." },
  { "en": "Apa Bahaya Crane Magnetik Saat Listrik Padam?", "id": "Beban Jatuh Tiba Tiba." },
  { "en": "Sistem Cadangan Pada Crane Magnetik Adalah?", "id": "Baterai Cadangan." },
  { "en": "Apa Itu Magnetic Switch Atau Kontaktor?", "id": "Sakelar Daya Besar Berbasis Magnet." },
  { "en": "Bunyi Cetek Pada Kontaktor Berasal Dari?", "id": "Tumbukan Inti Besi Elektromagnet." },
  { "en": "Cincin Hubung Singkat (Shading Coil) Pada Kontaktor?", "id": "Mencegah Dengung Pada Arus AC." },
  { "en": "Solenoida Valve Digunakan Untuk Mengontrol?", "id": "Aliran Cairan Atau Gas." },
  { "en": "Apa Itu Linear Motor Launch Coaster?", "id": "Roller Coaster Diluncurkan Dengan Magnet." },
  { "en": "Superkonduktor Ditemukan Oleh Siapa?", "id": "Heike Kamerlingh Onnes." },
  { "en": "Tahun Berapa Superkonduktivitas Ditemukan?", "id": "Tahun Sembilan Belas Sebelas." },
  { "en": "Pada Logam, Resistansi Turun Jika Suhu?", "id": "Suhu Turun." },
  { "en": "Apa Itu Magnetostriksi Volum?", "id": "Perubahan Volume Total Bahan." },
  { "en": "Kompas Cairan Berisi Apa?", "id": "Campuran Alkohol Dan Air." },
  { "en": "Fungsi Cairan Pada Kompas Adalah?", "id": "Meredam Goyangan Jarum." },
  { "en": "Apa Itu Arah Azimuth?", "id": "Sudut Putar Dari Utara." },
  { "en": "Bearing Magnetik Adalah?", "id": "Arah Objek Terhadap Utara Magnet." },
  { "en": "Back Bearing Adalah?", "id": "Arah Kebalikan Dari Bearing." },
  { "en": "Apa Itu Variasi Harian Magnet Bumi?", "id": "Perubahan Kecil Medan Magnet Siang Malam." },
  { "en": "Penyebab Variasi Harian Adalah?", "id": "Arus Ionosfer Akibat Matahari." },
  { "en": "Apa Itu Magnetometer Overhauser?", "id": "Sensor Magnetik Presisi Tinggi." },
  { "en": "Apa Itu Fluxmeter?", "id": "Alat Ukur Total Fluks Magnetik." },
  { "en": "Fluxmeter Menggunakan Prinsip?", "id": "Integrasi Tegangan Induksi." },
  { "en": "Search Coil Atau Kumparan Pencari Adalah?", "id": "Sensor Fluks Sederhana." },
  { "en": "Standar Weber Adalah?", "id": "Fluks Yang Memotong Satu Volt Detik." },
  { "en": "Eksperimen Oersted Menggunakan Apa?", "id": "Kawat Berarus Dan Kompas." },
  { "en": "Kesimpulan Eksperimen Oersted Adalah?", "id": "Arus Listrik Menghasilkan Magnet." },
  { "en": "Eksperimen Faraday Menggunakan Apa?", "id": "Magnet Batang Dan Kumparan." },
  { "en": "Kesimpulan Eksperimen Faraday Adalah?", "id": "Medan Berubah Menghasilkan Listrik." },
  { "en": "Hukum Bio Savart Dinyatakan Dalam Bentuk?", "id": "Persamaan Diferensial." },
  { "en": "Hukum Ampere Dinyatakan Dalam Bentuk?", "id": "Persamaan Integral." },
  { "en": "Konstanta Mu Nol Disebut Juga?", "id": "Permeabilitas Ruang Hampa." },
  { "en": "Konstanta Epsilon Nol Disebut Juga?", "id": "Permitivitas Ruang Hampa." },
  { "en": "Hasil Kali Mu Nol Dan Epsilon Nol?", "id": "Satu Per Kecepatan Cahaya Kuadrat." },
  { "en": "Apa Itu Magnet Dipole Radiation?", "id": "Radiasi Dari Dipol Magnet Berubah." },
  { "en": "Antena Loop Kecil Bersifat Sebagai?", "id": "Dipol Magnetik." },
  { "en": "Antena Batang Ferit Digunakan Pada?", "id": "Radio AM Penerima." },
  { "en": "Fungsi Batang Ferit Pada Antena?", "id": "Mengkonsentrasikan Medan Magnet Sinyal." },
  { "en": "Apa Itu Magnetic North Pole?", "id": "Titik Di Mana Inklinasi Vertikal." },
  { "en": "Apa Itu Geomagnetic North Pole?", "id": "Titik Kutub Model Dipol Teoretis." },
  { "en": "Apakah Kutub Magnet Dan Geomagnet Sama?", "id": "Berbeda Lokasinya." },
  { "en": "Kutub Selatan Magnet Kompas Menunjuk?", "id": "Selatan Bumi." },
  { "en": "Kutub Utara Magnet Kompas Menunjuk?", "id": "Utara Bumi." },
  { "en": "Secara Fisika Kutub Utara Bumi Adalah?", "id": "Kutub Selatan Magnet." },
  { "en": "Secara Fisika Kutub Selatan Bumi Adalah?", "id": "Kutub Utara Magnet." },
  { "en": "Apa Itu Demagnetisasi Adiabatik?", "id": "Metode Pendinginan Suhu Sangat Rendah." },
  { "en": "Pendinginan Magnetik Mencapai Suhu Berapa?", "id": "Di Bawah Satu Kelvin." },
  { "en": "Garam Paramagnetik Digunakan Untuk?", "id": "Proses Demagnetisasi Adiabatik." },
  { "en": "Entropi Sistem Magnetik Turun Saat?", "id": "Medan Magnet Diberikan." },
  { "en": "Entropi Sistem Magnetik Naik Saat?", "id": "Medan Magnet Dihilangkan." },
  { "en": "Apa Itu Satuan Kuat Kutub Magnet?", "id": "Ampere Meter." },
  { "en": "Dimensi Dari Kuat Kutub Magnet Adalah?", "id": "L Kali I." },
  { "en": "Apa Itu Garis Isodinamik Peta Magnet?", "id": "Garis Kekuatan Medan Magnet Sama." },
  { "en": "Apa Itu Garis Isoporic Peta Magnet?", "id": "Garis Perubahan Sekuler Magnet Sama." },
  { "en": "Apa Itu Variasi Sekuler Magnet Bumi?", "id": "Perubahan Medan Magnet Jangka Panjang." },
  { "en": "Satu Siklus Variasi Sekuler Berlangsung Berapa Lama?", "id": "Ratusan Hingga Ribuan Tahun." },
  { "en": "Apa Itu Magnetometer Tipe Fluxgate?", "id": "Sensor Arah Medan Magnet Elektronik." },
  { "en": "Apa Kelebihan Magnetometer Fluxgate?", "id": "Sensitif Dan Konsumsi Daya Rendah." },
  { "en": "Magnetometer SQUID Perlu Suhu Berapa?", "id": "Sangat Rendah Mendekati Nol Mutlak." },
  { "en": "Apa Kepanjangan Dari SQUID?", "id": "Superconducting Quantum Interference Device." },
  { "en": "SQUID Mampu Mendeteksi Medan Magnet Dari?", "id": "Aktivitas Otak Manusia." },
  { "en": "Apa Itu Magnetokardiografi (MCG)?", "id": "Rekaman Medan Magnet Jantung." },
  { "en": "Apa Itu Magnetoensefalografi (MEG)?", "id": "Rekaman Medan Magnet Otak." },
  { "en": "Apa Keunggulan MEG Dibanding EEG?", "id": "Resolusi Spasial Lebih Baik." },
  { "en": "Sinyal Magnetik Tubuh Manusia Sangat?", "id": "Sangat Lemah Sekali." },
  { "en": "Ruangan Terlindung Magnet Disebut?", "id": "Magnetic Shielded Room." },
  { "en": "Bahan Dinding Ruangan Terlindung Magnet Adalah?", "id": "Logam Mu Metal Tebal." },
  { "en": "Apa Itu Efek Hall Kuantum?", "id": "Konduktansi Hall Terkuantisasi Pada Suhu Rendah." },
  { "en": "Siapa Penemu Efek Hall Kuantum?", "id": "Klaus Von Klitzing." },
  { "en": "Efek Hall Kuantum Digunakan Untuk Standar Apa?", "id": "Standar Resistansi Listrik." },
  { "en": "Konstanta Von Klitzing Bernilai Sekitar?", "id": "Dua Puluh Lima Ribu Ohm." },
  { "en": "Apa Itu Magneton Nuklir?", "id": "Momen Magnetik Inti Atom." },
  { "en": "Massa Proton Lebih Besar Dari Elektron Berapa?", "id": "Sekitar Seribu Delapan Ratus Kali." },
  { "en": "Momen Magnetik Proton Lebih Kecil Karena?", "id": "Massa Proton Jauh Lebih Besar." },
  { "en": "Apa Itu Resonansi Feromagnetik?", "id": "Presesi Momen Magnetik Dalam Ferromagnet." },
  { "en": "Resonansi Feromagnetik Digunakan Pada Piranti Apa?", "id": "Osilator Dan Filter YIG." },
  { "en": "Apa Itu Gelombang Spin Atau Magnon?", "id": "Rambatan Gangguan Spin Dalam Kisi." },
  { "en": "Magnon Adalah Kuasipartikel Dari?", "id": "Gelombang Spin." },
  { "en": "Magnonik Adalah Bidang Studi Tentang?", "id": "Pengolahan Informasi Menggunakan Gelombang Spin." },
  { "en": "Keunggulan Magnonik Dibanding Elektronik Adalah?", "id": "Tanpa Aliran Arus Jadi Dingin." },
  { "en": "Apa Itu Torsi Pemulih Pada Kompas?", "id": "Gaya Mengembalikan Jarum Ke Utara." },
  { "en": "Torsi Pemulih Kompas Bergantung Pada?", "id": "Kuat Medan Bumi Dan Momen Magnet." },
  { "en": "Periode Ayunan Kompas Bergantung Pada?", "id": "Momen Inersia Dan Medan Magnet." },
  { "en": "Rumus Periode Osilasi Magnet Batang?", "id": "Dua Pi Akar I Bagi MB." },
  { "en": "Metode Osilasi Digunakan Untuk Mengukur?", "id": "Perbandingan Momen Magnetik." },
  { "en": "Metode Defleksi Digunakan Untuk Menghitung?", "id": "Kuat Medan Magnet." },
  { "en": "Posisi Gauss A (End On) Adalah?", "id": "Magnet Tegak Lurus Jarum Kompas." },
  { "en": "Posisi Gauss B (Broadside On) Adalah?", "id": "Magnet Sejajar Jarum Kompas." },
  { "en": "Magnetometer Tan Tangen Menggunakan Prinsip?", "id": "Hukum Tangen Magnetisme." },
  { "en": "Kelemahan Magnetometer Jarum Adalah?", "id": "Gesekan Pada Poros Jarum." },
  { "en": "Vibration Sample Magnetometer (VSM) Mengukur Apa?", "id": "Histeresis Loop Sampel Kecil." },
  { "en": "Sampel Pada VSM Digerakkan Secara?", "id": "Bergetar Naik Turun." },
  { "en": "Sinyal Yang Diukur VSM Adalah?", "id": "GGL Induksi Pada Kumparan Detektor." },
  { "en": "Apa Itu Suseptibilitas Massa?", "id": "Suseptibilitas Dibagi Densitas Bahan." },
  { "en": "Apa Itu Suseptibilitas Molar?", "id": "Suseptibilitas Massa Kali Berat Molekul." },
  { "en": "Hukum Curie Weiss Berlaku Di Atas?", "id": "Di Atas Suhu Curie." },
  { "en": "Konstanta Weiss Menunjukkan Adanya?", "id": "Interaksi Antar Momen Atom." },
  { "en": "Jika Konstanta Weiss Positif Bahannya Adalah?", "id": "Ferromagnetik." },
  { "en": "Jika Konstanta Weiss Negatif Bahannya Adalah?", "id": "Antiferromagnetik." },
  { "en": "Apa Itu Exchange Interaction?", "id": "Interaksi Kuantum Penentu Arah Spin." },
  { "en": "Energi Pertukaran Minimum Saat Spin Sejajar?", "id": "Pada Bahan Ferromagnetik." },
  { "en": "Energi Pertukaran Minimum Saat Spin Berlawanan?", "id": "Pada Bahan Antiferromagnetik." },
  { "en": "Apa Itu Superexchange?", "id": "Interaksi Tidak Langsung Lewat Anion." },
  { "en": "Superexchange Biasanya Menghasilkan Sifat?", "id": "Antiferromagnetik." },
  { "en": "Apa Itu RKKY Interaction?", "id": "Interaksi Lewat Elektron Konduksi Logam." },
  { "en": "Apa Itu Magnetit Bakteri?", "id": "Kristal Magnet Dalam Tubuh Bakteri." },
  { "en": "Fungsi Magnetotaksis Pada Bakteri?", "id": "Mencari Arah Ke Dasar Lumpur." },
  { "en": "Merpati Pos Menggunakan Magnet Untuk?", "id": "Navigasi Pulang Ke Kandang." },
  { "en": "Dimana Letak Sensor Magnet Merpati?", "id": "Di Paruh Bagian Atas." },
  { "en": "Apa Itu Kriptokrom Pada Mata Burung?", "id": "Protein Sensitif Magnet Cahaya Biru." },
  { "en": "Navigasi Magnetik Penyu Laut Berdasarkan?", "id": "Inklinasi Dan Intensitas Medan Bumi." },
  { "en": "Apa Itu Magnetic Signature Kapal Selam?", "id": "Pola Medan Magnet Badan Kapal." },
  { "en": "Degaussing Kapal Perang Bertujuan Untuk?", "id": "Menghindari Ranjau Laut Magnetik." },
  { "en": "Kumparan Degaussing Kapal Dipasang Di?", "id": "Keliling Lambung Kapal." },
  { "en": "Ranjau Magnetik Meledak Jika?", "id": "Mendeteksi Perubahan Medan Magnet." },
  { "en": "Apa Itu MAD (Magnetic Anomaly Detector)?", "id": "Alat Pesawat Pendeteksi Kapal Selam." },
  { "en": "MAD Mendeteksi Gangguan Pada?", "id": "Medan Magnet Bumi Lokal." },
  { "en": "Kabel Bawah Laut Menggunakan Repeater Untuk?", "id": "Menguatkan Sinyal Optik." },
  { "en": "Listrik Untuk Repeater Bawah Laut Lewat?", "id": "Konduktor Tembaga Di Pusat Kabel." },
  { "en": "Arus Balik Kabel Bawah Laut Lewat?", "id": "Air Laut." },
  { "en": "Apakah Kabel Laut Mengganggu Hiu?", "id": "Bisa Menarik Perhatian Hiu." },
  { "en": "Pelindung Kabel Laut Dari Hiu Adalah?", "id": "Lapisan Logam Atau Polietilen Keras." },
  { "en": "Trafo Distribusi Tiang Listrik Berbentuk?", "id": "Tabung Silinder Atau Kotak." },
  { "en": "Trafo Distribusi Menurunkan Tegangan Menjadi?", "id": "Dua Ratus Dua Puluh Volt." },
  { "en": "Apa Itu Bushing Pada Trafo?", "id": "Isolator Terminal Keluar Masuk." },
  { "en": "Bushing Tegangan Tinggi Bentuknya?", "id": "Lebih Panjang Dan Beririp." },
  { "en": "Sirip Pada Bushing Berfungsi Untuk?", "id": "Memperpanjang Lintasan Arus Bocor." },
  { "en": "Apa Itu Tap Changer Pada Trafo?", "id": "Pengubah Rasio Lilitan." },
  { "en": "Tap Changer Berfungsi Mengatur?", "id": "Tegangan Keluaran Agar Stabil." },
  { "en": "On Load Tap Changer Artinya?", "id": "Mengubah Tap Saat Berbeban." },
  { "en": "Off Load Tap Changer Artinya?", "id": "Mengubah Tap Saat Mati Listrik." },
  { "en": "Minyak Trafo Harus Memiliki Kekuatan?", "id": "Kekuatan Dielektrik Tinggi." },
  { "en": "Uji Tegangan Tembus Minyak Trafo Menggunakan?", "id": "Dua Bola Elektroda Dalam Minyak." },
  { "en": "Gas Terlarut Dalam Minyak Trafo Menandakan?", "id": "Adanya Kerusakan Internal Trafo." },
  { "en": "DGA (Dissolved Gas Analysis) Adalah?", "id": "Analisis Gas Dalam Minyak Trafo." },
  { "en": "Gas Asetilena Dalam Trafo Menandakan?", "id": "Terjadi Busur Api Listrik." },
  { "en": "Apa Itu CT Jenuh?", "id": "Inti Trafo Arus Penuh Fluks." },
  { "en": "Dampak CT Jenuh Pada Proteksi?", "id": "Relay Gagal Membaca Arus Gangguan." },
  { "en": "Kelas Akurasi CT Metering Adalah?", "id": "Sangat Teliti Pada Beban Normal." },
  { "en": "Kelas Akurasi CT Proteksi Adalah?", "id": "Teliti Saat Arus Hubung Singkat." },
  { "en": "Apa Itu Burden Pada Trafo Arus?", "id": "Beban Impedansi Sisi Sekunder." },
  { "en": "Burden Diukur Dalam Satuan Apa?", "id": "Volt Ampere." },
  { "en": "Kabel Sekunder CT Harus Berukuran?", "id": "Cukup Besar Agar Resistansi Kecil." },
  { "en": "Apa Itu Rogowski Coil?", "id": "Sensor Arus Tanpa Inti Besi." },
  { "en": "Kelebihan Rogowski Coil Adalah?", "id": "Tidak Bisa Jenuh Dan Linear." },
  { "en": "Output Rogowski Coil Sebanding Dengan?", "id": "Turunan Arus Terhadap Waktu." },
  { "en": "Integrator Diperlukan Untuk Rogowski Coil?", "id": "Ya, Untuk Mendapatkan Bentuk Arus." },
  { "en": "Apa Itu Metode Pendinginan ONAN Pada Trafo?", "id": "Minyak Alami Udara Alami." },
  { "en": "Apa Itu Metode Pendinginan ONAF Pada Trafo?", "id": "Minyak Alami Udara Paksa Kipas." },
  { "en": "Apa Itu Vector Group Pada Transformator?", "id": "Konfigurasi Sambungan Lilitan Tiga Fasa." },
  { "en": "Simbol D Pada Vector Group Artinya?", "id": "Sambungan Delta Atau Segitiga." },
  { "en": "Simbol Y Pada Vector Group Artinya?", "id": "Sambungan Wye Atau Bintang." },
  { "en": "Simbol N Kecil Pada Vector Group Artinya?", "id": "Titik Netral Dikeluarkan." },
  { "en": "Angka Jam Pada Vector Group Menunjukkan?", "id": "Pergeseran Fasa Tegangan." },
  { "en": "Dyn11 Berarti Pergeseran Fasa Berapa Derajat?", "id": "Minus Tiga Puluh Derajat." },
  { "en": "Trafo Delta Bintang Sering Dipakai Di Mana?", "id": "Trafo Distribusi Ke Rumah." },
  { "en": "Trafo Bintang Bintang Memiliki Masalah Apa?", "id": "Harmonisa Ketiga Yang Tinggi." },
  { "en": "Trafo Zig Zag Digunakan Untuk Apa?", "id": "Membuat Titik Netral Buatan." },
  { "en": "Apa Itu Inrush Current Trafo?", "id": "Lonjakan Arus Saat Trafo Dinyalakan." },
  { "en": "Penyebab Inrush Current Adalah?", "id": "Saturasi Inti Magnetik Sesaat." },
  { "en": "Inrush Current Bisa Menyebabkan Apa?", "id": "Sekring Putus Atau Relay Trip." },
  { "en": "Apa Itu Harmonisa Pada Sistem Listrik?", "id": "Gelombang Cacat Kelipatan Frekuensi Dasar." },
  { "en": "Beban Non Linear Menghasilkan Apa?", "id": "Arus Harmonisa." },
  { "en": "Contoh Beban Non Linear Adalah?", "id": "Lampu LED Dan Komputer." },
  { "en": "Harmonisa Menyebabkan Inti Trafo Menjadi?", "id": "Lebih Cepat Panas." },
  { "en": "Apa Itu K Factor Pada Trafo?", "id": "Kemampuan Trafo Menangani Harmonisa." },
  { "en": "Trafo K-13 Digunakan Untuk Beban Apa?", "id": "Beban Elektronik Berat." },
  { "en": "Apa Itu Skin Depth Pada Konduktor?", "id": "Kedalaman Penetrasi Arus AC." },
  { "en": "Skin Depth Berbanding Terbalik Dengan?", "id": "Akar Frekuensi Dan Konduktivitas." },
  { "en": "Untuk Frekuensi Tinggi Gunakan Konduktor Bentuk?", "id": "Pipa Kosong Atau Lembaran Tipis." },
  { "en": "Busbar Tembaga Berlubang Berguna Untuk?", "id": "Pendinginan Dan Mengurangi Efek Kulit." },
  { "en": "Apa Itu Medan Dekat Atau Near Field?", "id": "Wilayah Dekat Sumber Radiasi." },
  { "en": "Sifat Medan Dekat Didominasi Oleh?", "id": "Energi Simpanan Induktif Kapasitif." },
  { "en": "Apa Itu Medan Jauh Atau Far Field?", "id": "Wilayah Radiasi Gelombang Elektromagnetik." },
  { "en": "Pada Medan Jauh E Dan B Saling?", "id": "Tegak Lurus Dan Sepase." },
  { "en": "Batas Medan Dekat Dan Jauh Adalah?", "id": "Sekitar Seperenam Panjang Gelombang." },
  { "en": "Apa Itu Antena Yagi Uda?", "id": "Antena Pengarah TV Analog." },
  { "en": "Elemen Reflektor Pada Yagi Lebih Panjang Dari?", "id": "Elemen Dipol Utama." },
  { "en": "Elemen Director Pada Yagi Lebih Pendek Dari?", "id": "Elemen Dipol Utama." },
  { "en": "Antena Parabola Menggunakan Prinsip?", "id": "Pemantulan Cahaya Cermin Cekung." },
  { "en": "Titik Fokus Parabola Adalah Tempat?", "id": "LNB Atau Penerima Sinyal." },
  { "en": "LNB (Low Noise Block) Berfungsi Untuk?", "id": "Menurunkan Frekuensi Sinyal Satelit." },
  { "en": "Polarisasi Horizontal Sinyal Artinya?", "id": "Medan Listrik Mendatar." },
  { "en": "Polarisasi Vertikal Sinyal Artinya?", "id": "Medan Listrik Tegak." },
  { "en": "Apa Itu Polarisasi Sirkular Kanan (RHCP)?", "id": "Gelombang Berputar Searah Jarum Jam." },
  { "en": "Sinyal GPS Menggunakan Polarisasi Apa?", "id": "Polarisasi Sirkular Kanan." },
  { "en": "Mengapa GPS Pakai Polarisasi Sirkular?", "id": "Agar Sinyal Tembus Ionosfer Stabil." },
  { "en": "Apa Itu Atenuasi Hujan?", "id": "Penyeraan Gelombang Mikro Oleh Hujan." },
  { "en": "Frekuensi Ku Band Terganggu Oleh Apa?", "id": "Hujan Deras." },
  { "en": "Frekuensi C Band Lebih Tahan Terhadap?", "id": "Cuaca Hujan." },
  { "en": "Apa Itu Ionosfer Bumi?", "id": "Lapisan Atmosfer Terionisasi Matahari." },
  { "en": "Lapisan D Pada Ionosfer Menyerap Apa?", "id": "Gelombang Radio Frekuensi Rendah." },
  { "en": "Lapisan F Memantulkan Gelombang Apa?", "id": "Gelombang Radio Gelombang Pendek (SW)." },
  { "en": "Komunikasi Radio AM Jarak Jauh Memanfaatkan?", "id": "Pantulan Lapisan Ionosfer Malam Hari." },
  { "en": "Apa Itu Zona Hening Atau Skip Zone?", "id": "Area Tanpa Sinyal Radio." },
  { "en": "Gelombang Tanah Atau Ground Wave Merambat Di?", "id": "Permukaan Tanah Mengikuti Lengkungan." },
  { "en": "Gelombang Langit Atau Sky Wave Merambat Ke?", "id": "Ionosfer Lalu Pantul Ke Bumi." },
  { "en": "Apa Itu MUF (Maximum Usable Frequency)?", "id": "Frekuensi Tertinggi Yang Bisa Dipantulkan." },
  { "en": "Jika Frekuensi Di Atas MUF Maka?", "id": "Sinyal Tembus Ke Luar Angkasa." },
  { "en": "Apa Itu Critical Frequency Ionosfer?", "id": "Frekuensi Pantul Tegak Lurus." },
  { "en": "Siapa Penemu Lapisan Heaviside?", "id": "Oliver Heaviside Dan Arthur Kennelly." },
  { "en": "Apa Itu Whistler Mode?", "id": "Gelombang Radio Sepanjang Garis Magnet." },
  { "en": "Suara Whistler Mirip Dengan?", "id": "Siulan Menurun Pitch Nya." },
  { "en": "Gelombang VLF (Very Low Frequency) Digunakan Untuk?", "id": "Komunikasi Kapal Selam." },
  { "en": "Mengapa VLF Bisa Menembus Air Laut?", "id": "Karena Skin Depth Nya Besar." },
  { "en": "Panjang Gelombang VLF Adalah?", "id": "Puluhan Kilometer." },
  { "en": "Antena VLF Memerlukan Ukuran?", "id": "Sangat Besar Dan Panjang." },
  { "en": "Sistem HAARP Di Alaska Meneliti Apa?", "id": "Sifat Ionosfer Menggunakan Gelombang Radio." },
  { "en": "Apa Itu Magneto-hidrodinamika (MHD) Drive?", "id": "Propulsi Kapal Tanpa Baling Baling." },
  { "en": "Prinsip Kerja MHD Drive Adalah?", "id": "Gaya Lorentz Pada Air Asin." },
  { "en": "Apa Itu Efek Hall Pada Plasma?", "id": "Pemisahan Muatan Dalam Plasma." },
  { "en": "Mesin Roket Ion Menggunakan Medan Magnet Untuk?", "id": "Menahan Dan Mengarahkan Elektron." },
  { "en": "Thruster Efek Hall Digunakan Pada?", "id": "Satelit Untuk Koreksi Orbit." },
  { "en": "Gas Pendorong Thruster Hall Biasanya?", "id": "Gas Xenon." },
  { "en": "Apa Itu Gyrotron?", "id": "Sumber Gelombang Millimeter Daya Tinggi." },
  { "en": "Gyrotron Digunakan Untuk Memanaskan?", "id": "Plasma Pada Reaktor Fusi." },
  { "en": "Klystron Adalah Tabung Vakum Untuk?", "id": "Menguatkan Sinyal Gelombang Mikro." },
  { "en": "Klystron Menggunakan Resonator Rongga Dan?", "id": "Berkas Elektron Terfokus Magnet." },
  { "en": "Magnet Fokus Klystron Berfungsi?", "id": "Mencegah Elektron Menabrak Dinding." },
  { "en": "Traveling Wave Tube (TWT) Digunakan Di?", "id": "Satelit Komunikasi Sebagai Penguat." },
  { "en": "Apa Itu Slow Wave Structure Di TWT?", "id": "Helix Kawat Memperlambat Gelombang." },
  { "en": "Magnet Pada TWT (Traveling Wave Tube) Bersifat?", "id": "Periodik Permanen Magnet (PPM)." },
  { "en": "Apa Itu Cross Field Amplifier?", "id": "Penguat Mikrogelombang Medan Silang." },
  { "en": "Magnetron Termasuk Jenis Tabung?", "id": "Cross Field Oscillator." },
  { "en": "Frekuensi Oven Microwave Rumahan Adalah?", "id": "Dua Koma Empat Lima Gigahertz." },
  { "en": "Mengapa Piringan Microwave Berputar?", "id": "Meratakan Panas Karena Gelombang Stasioner." },
  { "en": "Hot Spot Pada Microwave Disebabkan Oleh?", "id": "Interferensi Konstruktif Gelombang." },
  { "en": "Apa Itu Cyclotron Frequency?", "id": "Frekuensi Putar Partikel Di Magnet." },
  { "en": "Pada Magnetron Elektron Bergerak Secara?", "id": "Melimgkar Spiral Menuju Anoda." },
  { "en": "Kutub Magnet Bumi Bergerak Berapa Km Pertahun?", "id": "Sekitar Lima Puluh Kilometer." },
  { "en": "Arah Pergerakan Kutub Utara Magnet Saat Ini?", "id": "Menuju Siberia Rusia." },
  { "en": "Apa Itu Jerk Geomagnetik?", "id": "Perubahan Tiba Tiba Percepatan Sekuler." },
  { "en": "Model Magnet Dunia (WMM) Diperbarui Setiap?", "id": "Lima Tahun Sekali." },
  { "en": "WMM (World Magnetic Model) Digunakan Oleh?", "id": "Sistem Navigasi GPS Dan Militer." },
  { "en": "Apa Itu IGRF (International Geomagnetic Reference Field)?", "id": "Model Standar Medan Magnet Bumi." },
  { "en": "Satuan Oersted Dikonversi Ke Ampere Per Meter?", "id": "Dikali Seribu Seratus Bagi Empat Pi." },
  { "en": "Konversi Satu Gauss Ke Oersted Di Udara?", "id": "Satu Banding Satu." },
  { "en": "Apa Itu Magnetostriksi Terfenol-D?", "id": "Bahan Magnetostriksi Paling Kuat." },
  { "en": "Terfenol-D Terbuat Dari Paduan?", "id": "Terbium Besi Dan Dysprosium." },
  { "en": "Aplikasi Terfenol-D Adalah?", "id": "Sonar Dan Speaker Bawah Air." },
  { "en": "Apa Itu Galfenol?", "id": "Paduan Besi Dan Gallium." },
  { "en": "Kelebihan Galfenol Dibanding Terfenol-D?", "id": "Lebih Kuat Secara Mekanik." },
  { "en": "Shape Memory Alloy Magnetik Adalah?", "id": "Berubah Bentuk Karena Medan Magnet." },
  { "en": "Bahan Heusler Adalah Contoh Dari?", "id": "Ferromagnetik Meski Unsur Penyusun Tidak." },
  { "en": "Contoh Paduan Heusler Adalah?", "id": "Tembaga Mangan Aluminium." },
  { "en": "Apa Itu Konstanta Permeabilitas Relatif Bahan?", "id": "Perbandingan Permeabilitas Bahan Dan Vakum." },
  { "en": "Apa Itu Reluktansi Spesifik?", "id": "Reluktansi Per Satuan Panjang." },
  { "en": "Histeresis Loop Sempit Menandakan Apa?", "id": "Energi Hilang Sedikit Atau Efisien." },
  { "en": "Histeresis Loop Lebar Menandakan Apa?", "id": "Energi Hilang Banyak Atau Panas." },
  { "en": "Apa Itu Titik Jenuh Magnetik?", "id": "Momen Dipol Sudah Sejajar Semua." },
  { "en": "Bagaimana Cara Menghilangkan Sifat Magnet Permanen?", "id": "Pukul Atau Bakar Suhu Tinggi." },
  { "en": "Apa Itu Gaya Tarik Magnetik?", "id": "Gaya Antara Magnet Dan Besi." },
  { "en": "Rumus Gaya Tarik Magnet Pada Celah?", "id": "B Kuadrat Luas Bagi Dua Mu." },
  { "en": "Apa Itu Lifting Magnet?", "id": "Magnet Pengangkat Besi Tua." },
  { "en": "Sumber Energi Lifting Magnet Adalah?", "id": "Arus Listrik Searah Atau DC." },
  { "en": "Apa Itu Magnetic Chuck Pada Mesin Bubut?", "id": "Pemegang Benda Kerja Berbasis Magnet." },
  { "en": "Magnetic Chuck Permanen Menggunakan Tuas Untuk?", "id": "Menggeser Posisi Magnet Internal." },
  { "en": "Apa Itu Gaussmeter Probe Axial?", "id": "Mengukur Medan Searah Gagang Probe." },
  { "en": "Apa Itu Gaussmeter Probe Transversal?", "id": "Mengukur Medan Tegak Lurus Probe." },
  { "en": "Apa Itu Efek Kelvin Pada Kabel?", "id": "Nama Lain Dari Efek Kulit." },
  { "en": "Kabel Litz Mengurangi Rugi Apa?", "id": "Rugi Efek Kulit Frekuensi Tinggi." },
  { "en": "Apa Itu Medan Magnet Konservatif?", "id": "Integral Tertutupnya Bernilai Nol." },
  { "en": "Apakah Medan Magnet B Bersifat Konservatif?", "id": "Tidak, Karena Garisnya Tertutup." },
  { "en": "Medan Listrik Induksi Bersifat Apa?", "id": "Non Konservatif Atau Rotasional." },
  { "en": "Apa Itu Arus Konveksi?", "id": "Arus Akibat Gerakan Fisik Muatan." },
  { "en": "Apa Itu Arus Konduksi?", "id": "Arus Elektron Dalam Kawat Logam." },
  { "en": "Arus Konveksi Menghasilkan Medan Magnet?", "id": "Ya, Sama Seperti Arus Konduksi." },
  { "en": "Petir Menghasilkan Medan Magnet Kuat?", "id": "Ya, Sangat Kuat Dan Sesaat." },
  { "en": "Apa Kepanjangan Dari Singkatan EMP?", "id": "Electromagnetic Pulse." },
  { "en": "Gelombang Kejut EMP Dapat Merusak Apa?", "id": "Peralatan Elektronik Tanpa Pelindung." },
  { "en": "Bom Nuklir Menghasilkan Efek Magnet Apa?", "id": "Efek EMP Yang Sangat Luas." },
  { "en": "Cara Melindungi Diri Dari EMP?", "id": "Masuk Ruang Bawah Tanah Terlindung." },
  { "en": "Apa Itu Geomagnetic Storm Level G5?", "id": "Badai Magnetik Skala Ekstrem." },
  { "en": "Dampak Badai G5 Pada Listrik?", "id": "Kerusakan Trafo Dan Pemadaman Luas." },
  { "en": "Peristiwa Carrington Tahun 1859 Adalah?", "id": "Badai Matahari Terbesar Sejarah Modern." },
  { "en": "Dampak Peristiwa Carrington Saat Itu?", "id": "Kawat Telegraf Terbakar Sendiri." },
  { "en": "Apa Itu Aurora Merah?", "id": "Cahaya Oksigen Di Ketinggian Tinggi." },
  { "en": "Apa Itu Aurora Hijau?", "id": "Cahaya Oksigen Di Ketinggian Rendah." },
  { "en": "Satelit DSCOVR Berfungsi Untuk Apa?", "id": "Memantau Angin Surya Jarak Jauh." },
  { "en": "Titik Lagrange L1 Adalah Lokasi?", "id": "Lokasi Satelit Pemantau Matahari." },
  { "en": "Magnetometer Pada Satelit DSCOVR Mengukur?", "id": "Medan Magnet Angin Surya." },
  { "en": "Arah Medan Magnet Selatan Bz Memicu?", "id": "Badai Geomagnetik Lebih Kuat." },
  { "en": "Apa Itu Indeks Kp 9?", "id": "Indeks Badai Magnetik Tertinggi." },
  { "en": "Satuan Nano Tesla Sering Dipakai Di?", "id": "Geofisika Dan Survei Magnetik." },
  { "en": "Satu Gamma Sama Dengan Berapa Tesla?", "id": "Sepuluh Pangkat Min Sembilan Tesla." },
  { "en": "Apa Itu Magnetic Equator?", "id": "Garis Di Mana Inklinasi Nol." },
  { "en": "Apa Itu Magnetic Dip Pole?", "id": "Kutub Inklinasi Sembilan Puluh Derajat." },
  { "en": "Kompas Suunto Menggunakan Bantalan Apa?", "id": "Bantalan Batu Safir." },
  { "en": "Cairan Peredam Kompas Agar Apa?", "id": "Jarum Stabil Tidak Goyang." },
  { "en": "Gelembung Udara Di Kompas Menandakan?", "id": "Kebocoran Cairan Peredam." },
  { "en": "Apa Itu Deklinometer?", "id": "Alat Ukur Sudut Deklinasi Magnet." },
  { "en": "Kapal Laut Wajib Punya Apa?", "id": "Kompas Magnetik Cadangan." },
  { "en": "Apa Itu Binnacle Pada Kapal?", "id": "Dudukan Kompas Pelindung Magnetik." },
  { "en": "Bola Besi Di Kanan Kiri Kompas?", "id": "Bola Kelvin Untuk Kompensasi." },
  { "en": "Flinder's Bar Digunakan Untuk Apa?", "id": "Mengoreksi Magnetisme Vertikal Kapal." },
  { "en": "Apa Itu Magnetisme Permanen Kapal?", "id": "Magnetisme Badan Kapal Saat Dibuat." },
  { "en": "Apa Itu Magnetisme Induksi Kapal?", "id": "Magnetisme Berubah Sesuai Arah Kapal." },
  { "en": "Apa Itu Degaussing Station?", "id": "Tempat Menghilangkan Magnet Kapal." },
  { "en": "Apa Itu Range Demagnetisasi?", "id": "Area Laut Untuk Kalibrasi Magnet." },
  { "en": "Kabel Coaxial RG58 Impedansinya Berapa?", "id": "Lima Puluh Ohm." },
  { "en": "Kabel Coaxial RG6 Impedansinya Berapa?", "id": "Tujuh Puluh Lima Ohm." },
  { "en": "Impedansi Karakteristik Kabel Tergantung Pada?", "id": "Induktansi Dan Kapasitansi Per Meter." },
  { "en": "Rumus Impedansi Karakteristik Saluran?", "id": "Akar L Dibagi C." },
  { "en": "Nilai VSWR (Voltage Standing Wave Ratio) Ideal Adalah?", "id": "Satu Banding Satu." },
  { "en": "Jika VSWR Tinggi Berarti Apa?", "id": "Banyak Daya Yang Mantul Kembali." },
  { "en": "Daya Pantul Merusak Komponen Apa?", "id": "Transistor Penguat Akhir Pemancar." },
  { "en": "Alat Ukur SWR Meter Menggunakan Prinsip?", "id": "Coupler Arah Induksi Magnetik." },
  { "en": "Dummy Load Mengubah Daya RF Menjadi?", "id": "Energi Panas." },
  { "en": "Resistor Dummy Load Harus Non Induktif?", "id": "Ya, Agar Impedansi Murni Resistif." },
  { "en": "Apa Itu Ferromagnetisme Lemah?", "id": "Sifat Magnet Pada Hematit." },
  { "en": "Hematit Adalah Bijih Besi Rumus?", "id": "Fe Dua O Tiga." },
  { "en": "Magnetit Adalah Bijih Besi Rumus?", "id": "Fe Tiga O Empat." },
  { "en": "Apa Itu Siderit?", "id": "Bijih Besi Karbonat Lemah Magnet." },
  { "en": "Pasir Besi Mengandung Mineral Apa?", "id": "Magnetit Dan Titanomagnetit." },
  { "en": "Cara Memisahkan Pasir Besi?", "id": "Menggunakan Magnet Batang Atau Separator." },
  { "en": "Apa Itu Taconite?", "id": "Batuan Keras Bijih Besi Rendah." },
  { "en": "Proses Peletisasi Bijih Besi Menggunakan?", "id": "Pemanasan Dan Binder Lempung." },
  { "en": "Benda Feromagnetik Di Medan Homogen Mengalami?", "id": "Hanya Mengalami Torsi Putar." },
  { "en": "Benda Feromagnetik Di Medan Non Homogen?", "id": "Mengalami Gaya Tarik Dan Torsi." },
  { "en": "Bubuk Toner Printer Laser Mengandung?", "id": "Partikel Magnetik Halus." },
  { "en": "Developer Roll Printer Laser Bersifat?", "id": "Magnetik Menarik Toner." },
  { "en": "Apa Kepanjangan MICR Pada Cek Bank?", "id": "Magnetic Ink Character Recognition." },
  { "en": "Huruf MICR Dibaca Menggunakan Apa?", "id": "Head Pembaca Magnetik Khusus." },
  { "en": "Keamanan MICR Terletak Pada Apa?", "id": "Tinta Khusus Sinyal Magnetik." },
  { "en": "Apa Itu Stripe Card Reader?", "id": "Pembaca Gesek Kartu Magnetik." },
  { "en": "Head Reader Kartu Terdiri Dari?", "id": "Kumparan Kawat Inti Besi Celah." },
  { "en": "Data Pada Pita Magnetik Adalah?", "id": "Pola Kutub Utara Selatan Mikroskopis." },
  { "en": "Apa Itu Encoding F2F (Frequency Double Frequency)?", "id": "Metode Pengkodean Data Kartu Magnetik." },
  { "en": "Nol Biner Pada F2F Adalah?", "id": "Satu Siklus Fluks Per Bit." },
  { "en": "Satu Biner Pada F2F Adalah?", "id": "Dua Siklus Fluks Per Bit." },
  { "en": "Apa Itu Skimming ATM?", "id": "Pencurian Data Pita Magnetik Ilegal." },
  { "en": "Chip EMV Menggantikan Pita Magnetik Karena?", "id": "Lebih Aman Dengan Enkripsi Dinamis." },
  { "en": "Apa Itu Gelombang Radio AM?", "id": "Modulasi Amplitudo Gelombang Pembawa." },
  { "en": "Apa Itu Gelombang Radio FM?", "id": "Modulasi Frekuensi Gelombang Pembawa." },
  { "en": "FM Lebih Tahan Gangguan Listrik Karena?", "id": "Amplitudo Tidak Membawa Informasi." },
  { "en": "Gangguan Petir Bersifat Modulasi Apa?", "id": "Modulasi Amplitudo Sinyal." },
  { "en": "Pre-emphasis Pada FM Bertujuan Untuk?", "id": "Menguatkan Nada Tinggi Sebelum Dipancar." },
  { "en": "De-emphasis Pada Penerima FM Bertujuan?", "id": "Menormalkan Nada Tinggi Dan Noise." },
  { "en": "Stereo Multiplexing Menggunakan Sinyal Pilot?", "id": "Sembilan Belas Kilohertz." },
  { "en": "Sinyal L Kurang R Dimodulasi Pada?", "id": "Tiga Puluh Delapan Kilohertz AM." },
  { "en": "Apa Itu Bias Tape Recorder?", "id": "Sinyal Frekuensi Tinggi Ultrasonik." },
  { "en": "Fungsi Bias Frekuensi Tinggi Adalah?", "id": "Melinearkan Kurva Histeresis Pita." },
  { "en": "Tanpa Bias, Suara Rekaman Akan?", "id": "Cacat Dan Pecah Distorsi." },
  { "en": "Kaset Metal Tipe IV Menggunakan?", "id": "Serbuk Besi Murni Tanpa Oksida." },
  { "en": "Kaset Chrome Tipe II Menggunakan?", "id": "Kromium Dioksida." },
  { "en": "Apa Itu Dinding Bloch Pada Domain Magnetik?", "id": "Daerah Transisi Antara Dua Domain." },
  { "en": "Bagaimana Arah Spin Di Dalam Dinding Bloch?", "id": "Berputar Secara Bertahap." },
  { "en": "Apa Itu Dinding Neel Pada Film Tipis?", "id": "Transisi Domain Pada Bahan Tipis." },
  { "en": "Logam Permendur Terdiri Dari Campuran Apa Saja?", "id": "Lima Puluh Persen Besi Dan Kobalt." },
  { "en": "Apa Keunggulan Utama Dari Logam Permendur?", "id": "Saturasi Magnetik Sangat Tinggi." },
  { "en": "Logam Vicalloy Terdiri Dari Campuran Apa Saja?", "id": "Vanadium, Besi, Dan Kobalt." },
  { "en": "Apa Itu Paduan Cunife Dalam Magnet?", "id": "Tembaga, Nikel, Dan Besi." },
  { "en": "Apa Itu Paduan Cunico Dalam Magnet?", "id": "Tembaga, Nikel, Dan Kobalt." },
  { "en": "Apa Sifat Mekanik Dari Magnet Cunife?", "id": "Bisa Ditempa Dan Dipotong Mesin." },
  { "en": "Apa Itu Magnetic Aftereffect Atau Viskositas Magnetik?", "id": "Keterlambatan Magnetisasi Terhadap Waktu." },
  { "en": "Apa Itu Magnetic Aging Atau Penuaan Magnetik?", "id": "Perubahan Sifat Magnet Seiring Waktu." },
  { "en": "Faktor Apa Yang Mempercepat Penuaan Magnet?", "id": "Suhu Tinggi Dan Getaran." },
  { "en": "Apa Itu Stabilization Pada Magnet Permanen?", "id": "Proses Agar Kekuatan Magnet Stabil." },
  { "en": "Siklus Suhu Digunakan Untuk Tujuan Apa?", "id": "Menstabilkan Magnet Permanen." },
  { "en": "Apa Itu Keeper Pada Magnet Tapal Kuda?", "id": "Besi Penutup Kutub Magnet." },
  { "en": "Keeper Berfungsi Menjaga Agar Magnet Tidak?", "id": "Tidak Cepat Kehilangan Kekuatan." },
  { "en": "Apa Itu Air Gap Atau Celah Udara?", "id": "Ruang Non Magnetik Di Jalur Fluks." },
  { "en": "Celah Udara Menyebabkan Reluktansi Menjadi?", "id": "Menjadi Sangat Besar." },
  { "en": "Energi Magnetik Terpusat Di Bagian Mana?", "id": "Di Celah Udara." },
  { "en": "Mengapa Inti Induktor Diberi Celah Udara?", "id": "Mencegah Saturasi Inti." },
  { "en": "Apa Itu Flux Fringing Pada Celah Udara?", "id": "Garis Fluks Menggelembung Keluar Celah." },
  { "en": "Fringing Effect Menyebabkan Luas Efektif Celah?", "id": "Menjadi Lebih Besar Dari Fisiknya." },
  { "en": "Apa Itu Faktor Carter Pada Mesin Listrik?", "id": "Koreksi Reluktansi Akibat Celah Gigi." },
  { "en": "Apa Itu Magnetic Leakage Atau Kebocoran Magnet?", "id": "Fluks Yang Tidak Melalui Jalur Berguna." },
  { "en": "Koefisien Kebocoran Magnet Selalu Bernilai?", "id": "Lebih Besar Dari Satu." },
  { "en": "Rumus Koefisien Kebocoran Magnet Adalah?", "id": "Fluks Total Dibagi Fluks Berguna." },
  { "en": "Apa Itu Lodestone Secara Geologi?", "id": "Batuan Magnetit Yang Termagnetisasi Alami." },
  { "en": "Siapa Yang Pertama Kali Menggunakan Kompas?", "id": "Bangsa Tiongkok Kuno." },
  { "en": "Kapan Kompas Mulai Digunakan Untuk Navigasi?", "id": "Sekitar Abad Ke Sebelas." },
  { "en": "Apa Itu Terrella Yang Dibuat Gilbert?", "id": "Model Bumi Dari Bola Magnet." },
  { "en": "Apa Kesimpulan William Gilbert Tentang Bumi?", "id": "Bumi Itu Sendiri Adalah Magnet." },
  { "en": "Apa Itu Magnetic Dip Circle?", "id": "Alat Ukur Inklinasi Magnetik." },
  { "en": "Di Kutub Utara Jarum Dip Circle Menunjuk?", "id": "Tegak Lurus Ke Bawah." },
  { "en": "Di Khatulistiwa Jarum Dip Circle Menunjuk?", "id": "Mendatar Atau Horizontal." },
  { "en": "Apa Itu Variometer Magnetik?", "id": "Alat Ukur Variasi Medan Magnet." },
  { "en": "Observatorium Magnetik Harus Jauh Dari Apa?", "id": "Jauh Dari Kota Dan Lalu Lintas." },
  { "en": "Mengapa Kereta Api Mengganggu Observatorium Magnet?", "id": "Arus Listrik Dan Massa Besi." },
  { "en": "Apa Itu Aeromagnetic Survey?", "id": "Survei Magnetik Menggunakan Pesawat." },
  { "en": "Sensor Apa Yang Ditarik Pesawat Survei?", "id": "Magnetometer Cesium Atau Proton." },
  { "en": "Apa Itu Burung Magnetik Atau Mag Bird?", "id": "Sensor Yang Digantung Di Bawah Pesawat." },
  { "en": "Apa Guna Survei Magnetik Udara?", "id": "Mencari Tambang Mineral Dan Minyak." },
  { "en": "Batuan Sedimen Biasanya Memiliki Sifat Magnet?", "id": "Sangat Lemah Atau Non Magnetik." },
  { "en": "Batuan Beku Biasanya Memiliki Sifat Magnet?", "id": "Kuat Karena Mengandung Magnetit." },
  { "en": "Apa Itu Anomali Magnetik Lokal?", "id": "Penyimpangan Medan Magnet Setempat." },
  { "en": "Bangkai Kapal Besi Menghasilkan Apa?", "id": "Anomali Magnetik Di Dasar Laut." },
  { "en": "Arkeologi Menggunakan Magnetometer Untuk Apa?", "id": "Menemukan Tembok Atau Tungku Terpendam." },
  { "en": "Tanah Bekas Bakaran Api Memiliki Sifat?", "id": "Magnetisme Termoremanen Yang Kuat." },
  { "en": "Apa Itu Magnetisme Termoremanen?", "id": "Magnetisme Saat Pendinginan Dari Suhu Tinggi." },
  { "en": "Apa Itu Magnetisme Detrital Remanent?", "id": "Magnetisme Endapan Sedimen Di Air." },
  { "en": "Apa Itu Magnetisme Chemical Remanent?", "id": "Magnetisme Akibat Perubahan Kimia Batuan." },
  { "en": "Apa Itu Magnetic Susceptibility Meter?", "id": "Alat Ukur Kerentanan Magnetik Tanah." },
  { "en": "Tanah Subur Biasanya Memiliki Suseptibilitas?", "id": "Lebih Tinggi Karena Bakteri Magnetik." },
  { "en": "Apa Itu Ferrofluid Display?", "id": "Mainan Cairan Magnet Dalam Botol." },
  { "en": "Mengapa Ferrofluid Membentuk Duri?", "id": "Keseimbangan Energi Magnet Dan Gravitasi." },
  { "en": "Apa Pelarut Yang Digunakan Ferrofluid?", "id": "Minyak Tanah Atau Oli Sintetis." },
  { "en": "Apa Itu Surfactant Pada Ferrofluid?", "id": "Zat Pelapis Mencegah Penggumpalan Partikel." },
  { "en": "Speaker Ferrofluid Lebih Awet Karena?", "id": "Panas Voice Coil Cepat Dibuang." },
  { "en": "Apa Itu Magnetic Putty Atau Lumpur Magnet?", "id": "Plastisin Mengandung Serbuk Besi." },
  { "en": "Jika Magnet Ditaruh Di Magnetic Putty?", "id": "Magnet Akan Ditelan Perlahan." },
  { "en": "Apa Itu Sakelar Reed Atau Reed Switch?", "id": "Sakelar Kaca Aktif Oleh Magnet." },
  { "en": "Di Mana Reed Switch Sering Dipakai?", "id": "Sensor Pintu Alarm Rumah." },
  { "en": "Apa Itu Reed Relay?", "id": "Relay Menggunakan Kontak Reed Switch." },
  { "en": "Keunggulan Reed Relay Adalah?", "id": "Cepat Dan Tahan Debu." },
  { "en": "Apa Itu Latching Relay?", "id": "Relay Yang Mengunci Posisi Terakhir." },
  { "en": "Latching Relay Menggunakan Komponen Apa?", "id": "Magnet Permanen Kecil Internal." },
  { "en": "Bagaimana Cara Mematikan Latching Relay?", "id": "Membalik Arah Arus Pemicu." },
  { "en": "Apa Itu Solenoida Push Pull?", "id": "Solenoida Bisa Dorong Dan Tarik." },
  { "en": "Solenoida Tubular Bentuknya Seperti Apa?", "id": "Silinder Logam Tertutup." },
  { "en": "Apa Itu Duty Cycle Solenoida?", "id": "Persentase Waktu Nyala Banding Mati." },
  { "en": "Solenoida Kontinu Boleh Menyala Berapa Lama?", "id": "Terus Menerus Tanpa Henti." },
  { "en": "Solenoida Intermiten Boleh Menyala Berapa Lama?", "id": "Hanya Sebentar Agar Tidak Terbakar." },
  { "en": "Panas Berlebih Pada Solenoida Menyebabkan?", "id": "Isolasi Kawat Meleleh Dan Rusak." },
  { "en": "Apa Itu Flux Ring Pada Speaker?", "id": "Cincin Besi Fokuskan Medan Magnet." },
  { "en": "Apa Itu T Yoke Pada Speaker?", "id": "Tiang Tengah Penopang Magnet Speaker." },
  { "en": "Celah Sempit Di Speaker Berfungsi Untuk?", "id": "Tempat Bergeraknya Voice Coil." },
  { "en": "Magnet Speaker Biasanya Jenis Apa?", "id": "Ferrite Atau Neodymium." },
  { "en": "Speaker Neodymium Lebih Ringan Karena?", "id": "Magnet Kecil Tapi Sangat Kuat." },
  { "en": "Apa Itu Planar Magnetic Headphone?", "id": "Headphone Dengan Diafragma Datar Lebar." },
  { "en": "Konduktor Pada Planar Headphone Berbentuk?", "id": "Jalur Tipis Di Atas Diafragma." },
  { "en": "Apa Keunggulan Planar Magnetic Headphone?", "id": "Distorsi Rendah Dan Respon Cepat." },
  { "en": "Apa Itu Balanced Armature Driver?", "id": "Speaker Miniatur Untuk Alat Bantu Dengar." },
  { "en": "Balanced Armature Menggunakan Prinsip Apa?", "id": "Jangkar Seimbang Di Medan Magnet." },
  { "en": "Apa Itu Electrostatic Headphone?", "id": "Headphone Menggunakan Listrik Statis Tinggi." },
  { "en": "Apakah Electrostatic Headphone Pakai Magnet?", "id": "Tidak Menggunakan Magnet Sama Sekali." },
  { "en": "Dynamic Microphone Menggunakan Komponen Apa?", "id": "Kumparan Bergerak Di Medan Magnet." },
  { "en": "Condenser Microphone Menggunakan Prinsip Apa?", "id": "Kapasitor Keping Sejajar." },
  { "en": "Apakah Condenser Mic Punya Magnet?", "id": "Tidak, Menggunakan Tegangan Bias." },
  { "en": "Ribbon Mic Menggunakan Magnet Jenis Apa?", "id": "Magnet Permanen Sangat Kuat." },
  { "en": "Hati Hati Menggunakan Ribbon Mic Karena?", "id": "Pita Sangat Tipis Mudah Putus." },
  { "en": "Phantom Power Dibutuhkan Oleh Mic Apa?", "id": "Condenser Microphone." },
  { "en": "Apakah Dynamic Mic Butuh Phantom Power?", "id": "Tidak Butuh Phantom Power." },
  { "en": "Trafo Step Up Di Ribbon Mic Untuk?", "id": "Menaikkan Tegangan Sinyal Pita Kecil." },
  { "en": "Kabel Mic XLR Menggunakan Sistem Apa?", "id": "Sistem Balanced Audio." },
  { "en": "Noise Induksi Pada Kabel XLR Akan?", "id": "Hilang Karena Saling Meniadakan." },
  { "en": "Apa Itu Shielding Kabel Audio?", "id": "Anyaman Kawat Pembungkus Kabel." },
  { "en": "Shielding Berfungsi Menangkap Apa?", "id": "Interferensi Frekuensi Radio." },
  { "en": "Ground Hum Adalah Suara Frekuensi?", "id": "Lima Puluh Atau Enam Puluh Hertz." },
  { "en": "Apa Itu Susunan Magnet Halbach Array?", "id": "Susunan Magnet Memperkuat Satu Sisi Saja." },
  { "en": "Apa Keunggulan Utama Halbach Array?", "id": "Sisi Sebelahnya Hampir Tanpa Medan Magnet." },
  { "en": "Magnet Kulkas Menggunakan Susunan Apa?", "id": "Menggunakan Prinsip Halbach Array." },
  { "en": "Apa Itu Baja Silikon Berorientasi Butiran?", "id": "Kristal Logam Diarahkan Ke Satu Arah." },
  { "en": "Baja Silikon Berorientasi Butiran Dipakai Di?", "id": "Inti Transformator Daya Efisiensi Tinggi." },
  { "en": "Apa Itu Baja Silikon Non Orientasi?", "id": "Kristal Logam Acak Ke Segala Arah." },
  { "en": "Baja Silikon Non Orientasi Dipakai Di?", "id": "Motor Listrik Dan Generator." },
  { "en": "Mengapa Motor Butuh Baja Non Orientasi?", "id": "Arah Fluks Berubah Ubah Saat Berputar." },
  { "en": "Apa Itu Rugi Dielektrik Pada Kapasitor?", "id": "Energi Hilang Pada Bahan Isolator." },
  { "en": "Apakah Induktor Memiliki Rugi Dielektrik?", "id": "Ya, Pada Isolasi Antar Lilitan Kawat." },
  { "en": "Apa Itu Faktor Kualitas Q Pada Kumparan?", "id": "Perbandingan Reatansi Induktif Dan Resistansi." },
  { "en": "Kumparan Q Tinggi Bagus Untuk Apa?", "id": "Rangkaian Penala Radio Selektivitas Tinggi." },
  { "en": "Apa Itu Kumparan Bifilar Non Induktif?", "id": "Lilitan Balik Meniadakan Medan Magnet." },
  { "en": "Resistor Kawat Presisi Menggunakan Lilitan Apa?", "id": "Menggunakan Lilitan Bifilar." },
  { "en": "Apa Itu Gaya Apung Magnetik?", "id": "Gaya Tolak Magnet Melawan Gravitasi." },
  { "en": "Cairan Oksigen Ditarik Magnet Karena?", "id": "Bersifat Paramagnetik Cukup Kuat." },
  { "en": "Apa Itu Magnetokimia?", "id": "Studi Sifat Magnetik Senyawa Kimia." },
  { "en": "Elektron Tak Berpasangan Menyebabkan Sifat?", "id": "Sifat Paramagnetik Pada Molekul." },
  { "en": "Semua Elektron Berpasangan Menyebabkan Sifat?", "id": "Sifat Diamagnetik Pada Molekul." },
  { "en": "Apa Itu Neraca Magnetik Faraday?", "id": "Alat Ukur Suseptibilitas Magnetik." },
  { "en": "Siapa Penulis Surat Tentang Magnet Tahun 1269?", "id": "Petrus Peregrinus De Maricourt." },
  { "en": "Apa Kontribusi Petrus Peregrinus?", "id": "Menjelaskan Kutub Dan Kompas Apung." },
  { "en": "Apa Itu Efek Magneto-optik Kerr?", "id": "Rotasi Cahaya Pantul Oleh Magnet." },
  { "en": "Efek Kerr Digunakan Untuk Membaca Apa?", "id": "Data Pada Cakram Magneto Optik." },
  { "en": "Apa Itu Isolator Topologis?", "id": "Bahan Isolator Tapi Permukaan Konduktor." },
  { "en": "Isolator Topologis Memiliki Sifat Tahan Apa?", "id": "Tahan Terhadap Gangguan Magnetik." },
  { "en": "Apa Itu Flux Pinning Pada Superkonduktor?", "id": "Garis Fluks Terkunci Di Cacat Kristal." },
  { "en": "Flux Pinning Menyebabkan Fenomena Apa?", "id": "Levitasi Stabil Tanpa Goyang." },
  { "en": "Apa Itu Quantum Locking?", "id": "Istilah Lain Untuk Flux Pinning." },
  { "en": "Superkonduktor Jenis Apa Yang Bisa Locking?", "id": "Superkonduktor Tipe Dua." },
  { "en": "Apa Itu Cryostat?", "id": "Wadah Pendingin Untuk Magnet Superkonduktor." },
  { "en": "Lapisan Apa Yang Ada Di Dalam Cryostat?", "id": "Ruang Hampa Dan Perisai Radiasi." },
  { "en": "Apa Itu Magnet Bitter?", "id": "Elektromagnet Kuat Dari Pelat Tembaga." },
  { "en": "Magnet Bitter Menggunakan Pendingin Apa?", "id": "Air Bertekanan Tinggi Lewat Lubang." },
  { "en": "Laboratorium Medan Magnet Tinggi Menggunakan?", "id": "Magnet Bitter Atau Magnet Hibrida." },
  { "en": "Apa Itu Magnet Hibrida?", "id": "Gabungan Magnet Resistif Dan Superkonduktor." },
  { "en": "Rekor Medan Magnet Non Destruktif Adalah?", "id": "Sekitar Seratus Tesla." },
  { "en": "Magnet Pulsa Dapat Mencapai Medan Berapa?", "id": "Lebih Tinggi Tapi Hancur." },
  { "en": "Apa Itu Flux Compression Generator?", "id": "Ledakan Memampatkan Medan Magnet." },
  { "en": "Flux Compression Generator Menghasilkan Apa?", "id": "Pulsa Listrik Dan Magnet Dahsyat." },
  { "en": "Apa Itu Senjata Gelombang Mikro (E-Bomb)?", "id": "Senjata Perusak Elektronik Musuh." },
  { "en": "Apa Itu Magnetosheath Bumi?", "id": "Wilayah Turbulen Di Belakang Bow Shock." },
  { "en": "Apa Itu Magnetotail Lobe?", "id": "Bagian Ekor Magnetosfer Yang Kosong." },
  { "en": "Plasma Sheet Terletak Di Mana?", "id": "Di Antara Dua Lobe Magnetotail." },
  { "en": "Substai Auroral Disebabkan Oleh?", "id": "Pelepasan Energi Dari Magnetotail." },
  { "en": "Apa Itu Indeks Ae (Auroral Electrojet)?", "id": "Indeks Aktivitas Magnetik Zona Aurora." },
  { "en": "Gangguan Ionosfer Mendadak Disebabkan Oleh?", "id": "Sinar X Dari Suar Matahari." },
  { "en": "Apa Itu Efek Dellinger?", "id": "Putusnya Komunikasi Radio Gelombang Pendek." },
  { "en": "Apa Itu Polar Cap Absorption (PCA)?", "id": "Penyerapan Sinyal Radio Di Kutub." },
  { "en": "Proton Energi Tinggi Menyebabkan Apa?", "id": "Kejadian Polar Cap Absorption." },
  { "en": "Satelit Di Orbit Geosinkron Rawan Apa?", "id": "Pemuatan Listrik Statis Akibat Plasma." },
  { "en": "Discharge Listrik Pada Satelit Dapat?", "id": "Merusak Panel Surya Dan Elektronik." },
  { "en": "Apa Itu Flux Rope Di Matahari?", "id": "Tabung Garis Medan Magnet Terpilin." },
  { "en": "Letusan Flux Rope Menyebabkan Apa?", "id": "Coronal Mass Ejection." },
  { "en": "Apa Itu Helioseismologi?", "id": "Mempelajari Gelombang Suara Matahari." },
  { "en": "Medan Magnet Matahari Dihasilkan Di?", "id": "Tachocline Antara Radiasi Dan Konveksi." },
  { "en": "Siklus Hale Adalah Siklus Magnetik?", "id": "Dua Puluh Dua Tahun." },
  { "en": "Setiap Sebelas Tahun Kutub Matahari?", "id": "Berbalik Arah Utara Selatan." },
  { "en": "Apa Itu Maunder Minimum?", "id": "Periode Sedikit Bintik Matahari." },
  { "en": "Maunder Minimum Menyebabkan Iklim Apa?", "id": "Zaman Es Kecil Di Eropa." },
  { "en": "Apa Itu Gaya Lorentz Pada Kawat Sejajar?", "id": "Gaya Tarik Atau Tolak Dua Kawat." },
  { "en": "Definisi Ampere Baru 2019 Berdasarkan?", "id": "Muatan Elementer Elektron." },
  { "en": "Definisi Ampere Lama Berdasarkan Apa?", "id": "Gaya Magnetik Antar Kawat Sejajar." },
  { "en": "Timbangan Kibble (Watt Balance) Menggunakan?", "id": "Gaya Lorentz Untuk Menimbang Massa." },
  { "en": "Timbangan Kibble Menghubungkan Massa Dengan?", "id": "Konstanta Planck." },
  { "en": "Apa Itu Efek Josephson AC?", "id": "Osilasi Tegangan Di Sambungan Superkonduktor." },
  { "en": "Efek Josephson Digunakan Untuk Standar?", "id": "Standar Tegangan Volt." },
  { "en": "Satu Volt Didefinisikan Menggunakan?", "id": "Frekuensi Dan Konstanta Josephson." },
  { "en": "Apa Itu Transduser Magnetostriktif?", "id": "Pengubah Energi Magnetik Ke Mekanik." },
  { "en": "Pembersih Ultrasonik Menggunakan Transduser Apa?", "id": "Piezoelektrik Atau Magnetostriktif." },
  { "en": "Fogger Atau Pembuat Kabut Menggunakan?", "id": "Getaran Ultrasonik Frekuensi Tinggi." },
  { "en": "Apa Itu Magnetic Bearings Pada Turbo?", "id": "Bantalan Tanpa Gesekan Untuk Putaran Tinggi." },
  { "en": "Kelebihan Magnetic Bearings Adalah?", "id": "Tidak Butuh Pelumas Oli." },
  { "en": "Flywheel Energy Storage Menggunakan Apa?", "id": "Roda Gila Mengambang Magnetik." },
  { "en": "Apa Itu Motor Homopolar?", "id": "Motor DC Paling Sederhana." },
  { "en": "Motor Homopolar Ditemukan Oleh Siapa?", "id": "Michael Faraday." },
  { "en": "Komponen Motor Homopolar Adalah?", "id": "Baterai, Magnet, Dan Kawat." },
  { "en": "Arah Putaran Motor Homopolar Mengikuti?", "id": "Aturan Tangan Kiri." },
  { "en": "Apa Itu Generator Homopolar?", "id": "Pembangkit Arus DC Tegangan Rendah." },
  { "en": "Generator Homopolar Menghasilkan Arus?", "id": "Arus Sangat Besar Tanpa Ripple." },
  { "en": "Railgun Kapal Perang Membutuhkan?", "id": "Kapasitor Bank Raksasa." },
  { "en": "Energi Kinetik Proyektil Railgun Setara?", "id": "Kecepatan Hipersonik Mach Tujuh." },
  { "en": "Gaya Mundur (Recoil) Railgun Dibebankan Ke?", "id": "Rel Dan Dudukan Meriam." },
  { "en": "Apa Itu Plasma Armature Pada Railgun?", "id": "Gas Logam Pendorong Proyektil." },
  { "en": "Erosi Rel Railgun Disebabkan Oleh?", "id": "Panas Gesekan Dan Plasma." },
  { "en": "Apa Itu Coilgun Bertingkat?", "id": "Banyak Kumparan Dinyalakan Bergantian." },
  { "en": "Sensor Optik Pada Coilgun Berfungsi?", "id": "Mendeteksi Posisi Peluru." },
  { "en": "Efisiensi Coilgun Umumnya Berapa?", "id": "Sangat Rendah Di Bawah Sepuluh Persen." },
  { "en": "Apa Itu Efek Meissner Ochsenfeld?", "id": "Nama Lengkap Efek Meissner." },
  { "en": "Kedalaman Penetrasi London Adalah?", "id": "Jarak Medan Masuk Superkonduktor." },
  { "en": "Teori BCS Menjelaskan Superkonduktivitas Dengan?", "id": "Pasangan Cooper Elektron." },
  { "en": "Pasangan Cooper Adalah Dua Elektron Yang?", "id": "Saling Tarik Lewat Getaran Kisi." },
  { "en": "Phonon Adalah Kuantum Dari Apa?", "id": "Getaran Kisi Kristal." },
  { "en": "Superkonduktor Suhu Tinggi Biasanya Berupa?", "id": "Keramik Kuprat Oksida." },
  { "en": "Bahan YBCO Adalah Superkonduktor Suhu?", "id": "Suhu Tinggi Di Atas Nitrogen Cair." },
  { "en": "Rumus Kimia YBCO Adalah?", "id": "Yttrium Barium Copper Oxide." },
  { "en": "Kabel Superkonduktor HTS Digunakan Untuk?", "id": "Transmisi Daya Tanpa Rugi." },
  { "en": "Kendala Utama Kabel Superkonduktor Adalah?", "id": "Biaya Pendinginan Nitrogen Cair." },
  { "en": "Fault Current Limiter Superkonduktor Adalah?", "id": "Pembatas Arus Hubung Singkat." },
  { "en": "Apa Hubungan Permeabilitas Relatif Dan Suseptibilitas?", "id": "Permeabilitas Sama Dengan Satu Tambah Suseptibilitas." },
  { "en": "Suseptibilitas Magnetik Vakum Bernilai Berapa?", "id": "Bernilai Nol." },
  { "en": "Apa Itu Remanensi Pada Kurva Histeresis?", "id": "Magnetisasi Sisa Saat Medan Nol." },
  { "en": "Apa Itu Koersivitas Pada Kurva Histeresis?", "id": "Medan Pembalik Untuk Menghilangkan Magnet." },
  { "en": "Apa Itu Produk Energi Maksimum Magnet?", "id": "Ukuran Kekuatan Kerja Magnet Permanen." },
  { "en": "Satuan Produk Energi Maksimum Adalah?", "id": "Mega Gauss Oersted." },
  { "en": "Magnet Neodymium Grade N52 Memiliki Energi?", "id": "Lima Puluh Dua Mega Gauss Oersted." },
  { "en": "Apa Itu Kurva Demagnetisasi?", "id": "Kuadran Kedua Dari Loop Histeresis." },
  { "en": "Desain Magnet Permanen Menggunakan Kurva Apa?", "id": "Kurva Demagnetisasi." },
  { "en": "Apa Itu Garis Beban Atau Load Line?", "id": "Garis Operasi Magnet Pada Rangkaian." },
  { "en": "Kemiringan Garis Beban Bergantung Pada?", "id": "Geometri Magnet Dan Celah Udara." },
  { "en": "Apa Itu Titik Operasi Magnet?", "id": "Perpotongan Garis Beban Dan Demagnetisasi." },
  { "en": "Jika Suhu Naik Titik Operasi Bergeser?", "id": "Bergeser Ke Arah Fluks Rendah." },
  { "en": "Koefisien Suhu Magnet Neodymium Bernilai?", "id": "Negatif Atau Cepat Hilang Magnet." },
  { "en": "Magnet Samarium Cobalt Lebih Tahan Terhadap?", "id": "Suhu Tinggi Dan Demagnetisasi." },
  { "en": "Apa Itu Magnet Rubber Atau Karet?", "id": "Serbuk Ferrite Dicampur Karet Sintetis." },
  { "en": "Magnet Karet Sering Digunakan Untuk Apa?", "id": "Segel Pintu Kulkas Dan Iklan." },
  { "en": "Apa Itu Magnet Plastik?", "id": "Magnet Bonded Dengan Pengikat Plastik." },
  { "en": "Keunggulan Magnet Plastik Adalah?", "id": "Bisa Dicetak Injeksi Bentuk Rumit." },
  { "en": "Apa Itu Magnet Anisotropik?", "id": "Punya Arah Magnetisasi Pilihan Kuat." },
  { "en": "Apa Itu Magnet Isotropik?", "id": "Sifat Magnet Sama Segala Arah." },
  { "en": "Mana Lebih Kuat Anisotropik Atau Isotropik?", "id": "Magnet Anisotropik Jauh Lebih Kuat." },
  { "en": "Proses Pembuatan Magnet Anisotropik Melibatkan?", "id": "Medan Magnet Saat Pencetakan." },
  { "en": "Apa Itu Magnetic Shielding Effectiveness?", "id": "Kemampuan Bahan Memblokir Medan Magnet." },
  { "en": "Satuan Shielding Effectiveness Adalah?", "id": "Desibel." },
  { "en": "Untuk Frekuensi Rendah Shielding Butuh?", "id": "Bahan Permeabilitas Tinggi Tebal." },
  { "en": "Untuk Frekuensi Tinggi Shielding Butuh?", "id": "Bahan Konduktivitas Tinggi Seperti Tembaga." },
  { "en": "Apa Itu Magnetic Force Microscopy (MFM)?", "id": "Mikroskop Pemetaan Struktur Domain Magnetik." },
  { "en": "Ujung Probe MFM Dilapisi Apa?", "id": "Bahan Magnetik Tipis." },
  { "en": "Resolusi MFM Mencapai Skala Apa?", "id": "Skala Nanometer." },
  { "en": "Apa Itu Lorentz Transmission Electron Microscopy?", "id": "Mikroskop Elektron Melihat Domain Magnet." },
  { "en": "Apa Itu Magneto-Resistance Random Access Memory?", "id": "Memori MRAM Non Volatil." },
  { "en": "Sel Memori MRAM Menyimpan Data Sebagai?", "id": "Arah Magnetisasi Lapisan Bebas." },
  { "en": "Apa Itu Magnetic Tunnel Junction (MTJ)?", "id": "Komponen Utama Memori MRAM." },
  { "en": "MTJ (Magnetic Tunnel Junction) Terdiri Dari?", "id": "Dua Ferromagnet Pemisah Isolator Tipis." },
  { "en": "Arus Terowongan MTJ Bergantung Pada?", "id": "Orientasi Relatif Kedua Magnet." },
  { "en": "Jika Orientasi Paralel Resistansi MTJ?", "id": "Resistansi Rendah." },
  { "en": "Jika Orientasi Antiparalel Resistansi MTJ?", "id": "Resistansi Tinggi." },
  { "en": "Apa Itu Spin Valve?", "id": "Perangkat Spintronik Pengatur Arus." },
  { "en": "Spin Valve Digunakan Pada?", "id": "Head Hard Disk GMR." },
  { "en": "Apa Itu Giant Magneto Impedance (GMI)?", "id": "Perubahan Impedansi Besar Pada Kawat." },
  { "en": "GMI (Giant Magneto Impedance) Sensitif Pada Frekuensi?", "id": "Frekuensi Tinggi." },
  { "en": "Aplikasi Sensor GMI Adalah?", "id": "Kompas Elektronik Sangat Sensitif." },
  { "en": "Apa Itu Fluxgate Gradiometer?", "id": "Mengukur Gradien Medan Magnet." },
  { "en": "Keunggulan Gradiometer Dibanding Magnetometer?", "id": "Menolak Noise Medan Jarak Jauh." },
  { "en": "Gradiometer Digunakan Untuk Mendeteksi?", "id": "Objek Magnetik Dekat Terkubur." },
  { "en": "Apa Itu Magnetic Resonance Force Microscopy?", "id": "Gabungan MRI Dan Mikroskop Gaya." },
  { "en": "Tujuan MRFM (Magnetic Resonance Force Microscopy) Adalah?", "id": "Pencitraan MRI Skala Molekul." },
  { "en": "Apa Itu Spin Hall Effect?", "id": "Pemisahan Spin Tanpa Medan Magnet." },
  { "en": "Spin Hall Effect Disebabkan Oleh?", "id": "Interaksi Spin Orbit Kuat." },
  { "en": "Apa Itu Inverse Spin Hall Effect?", "id": "Konversi Arus Spin Ke Listrik." },
  { "en": "Apa Itu Spin Pumping?", "id": "Injeksi Arus Spin Ke Logam." },
  { "en": "Apa Itu Magnon Spintronics?", "id": "Logika Menggunakan Gelombang Spin." },
  { "en": "Apa Itu YIG Sphere?", "id": "Bola Kristal Yttrium Iron Garnet." },
  { "en": "YIG Sphere Digunakan Sebagai Resonator Apa?", "id": "Resonator Gelombang Mikro Kualitas Tinggi." },
  { "en": "Apa Itu Ferromagnetic Resonance (FMR)?", "id": "Teknik Karakterisasi Bahan Magnetik." },
  { "en": "FMR Mengukur Parameter Apa?", "id": "Anisotropi Dan Redaman Magnetik." },
  { "en": "Lebar Garis FMR Menunjukkan Apa?", "id": "Rugi Rugi Energi Dalam Bahan." },
  { "en": "Apa Itu Gilbert Damping?", "id": "Parameter Relaksasi Magnetisasi." },
  { "en": "Nilai Damping Rendah Bagus Untuk?", "id": "Osilator Dan Filter Magnetik." },
  { "en": "Nilai Damping Tinggi Bagus Untuk?", "id": "Penyerap Gelombang Radar." },
  { "en": "Apa Itu RAM atau Radar Absorbent Material?", "id": "Bahan Penyerap Gelombang Radar." },
  { "en": "Bahan Apa Yang Dipakai RAM?", "id": "Serbuk Besi Karbonil Atau Ferrite." },
  { "en": "Pesawat Stealth Menggunakan Cat Apa?", "id": "Cat Penyerap Radar Magnetik." },
  { "en": "Bentuk Pesawat Stealth Dirancang Untuk?", "id": "Memantulkan Radar Ke Arah Lain." },
  { "en": "Apa Itu Magnetic Mirror Effect?", "id": "Partikel Bermuatan Memantul Di Kutub." },
  { "en": "Magnetic Mirror Menjaga Plasma Di?", "id": "Sabuk Van Allen Bumi." },
  { "en": "Apa Itu Loss Cone Pada Magnetic Mirror?", "id": "Sudut Dimana Partikel Lolos Keluar." },
  { "en": "Partikel Yang Masuk Loss Cone Akan?", "id": "Menabrak Atmosfer Jadi Aurora." },
  { "en": "Apa Itu Magnetic Reconnection Di Matahari?", "id": "Pemicu Utama Ledakan Suar Matahari." },
  { "en": "Energi Magnetik Berubah Menjadi Apa?", "id": "Panas Dan Energi Kinetik." },
  { "en": "Apa Itu Null Point Pada Rekoneksi?", "id": "Titik Medan Magnet Nol." },
  { "en": "Sweet Parker Model Menjelaskan Apa?", "id": "Laju Rekoneksi Magnetik Lambat." },
  { "en": "Petschek Model Menjelaskan Apa?", "id": "Laju Rekoneksi Magnetik Cepat." },
  { "en": "Apa Itu Flux Transfer Event?", "id": "Rekoneksi Magnet Bumi Dan Matahari." },
  { "en": "Flux Transfer Event Membuka Lubang Di?", "id": "Perisai Magnetosfer Bumi." },
  { "en": "Apa Itu Cusp Polar?", "id": "Corong Magnetik Di Kutub Bumi." },
  { "en": "Angin Surya Bisa Masuk Lewat Mana?", "id": "Lewat Cusp Polar." },
  { "en": "Apa Itu Chapman Ferraro Current?", "id": "Arus Di Batas Magnetopause." },
  { "en": "Apa Itu Birkeland Current?", "id": "Arus Sejajar Garis Medan Magnet." },
  { "en": "Birkeland Current Menghubungkan Apa?", "id": "Magnetosfer Dan Ionosfer." },
  { "en": "Siapa Penemu Arus Birkeland?", "id": "Kristian Birkeland." },
  { "en": "Mengapa Birkeland Diejek Saat Hidup?", "id": "Teorinya Dianggap Tidak Masuk Akal." },
  { "en": "Kapan Teori Birkeland Terbukti Benar?", "id": "Setelah Ada Satelit Antariksa." },
  { "en": "Apa Itu Indeks DST (Disturbance Storm Time)?", "id": "Ukuran Depresi Medan Magnet Ekuator." },
  { "en": "Nilai DST Negatif Menunjukkan Apa?", "id": "Sedang Terjadi Badai Magnetik." },
  { "en": "Apa Itu Sudden Storm Commencement?", "id": "Awal Tiba Tiba Badai Magnetik." },
  { "en": "Disebabkan Oleh Apa Sudden Storm Commencement?", "id": "Gelombang Kejut Angin Surya Tiba." },
  { "en": "Apa Itu Forbush Decrease?", "id": "Penurunan Sinar Kosmik Saat Badai." },
  { "en": "Mengapa Sinar Kosmik Berkurang Saat Badai?", "id": "Dihalau Oleh Medan Magnet Matahari." },
  { "en": "Apa Itu Dynamo Theory?", "id": "Teori Asal Usul Magnet Bumi." },
  { "en": "Syarat Terjadinya Dinamo Bumi Adalah?", "id": "Cairan Konduktif, Rotasi, Konveksi." },
  { "en": "Cairan Apa Di Inti Luar Bumi?", "id": "Besi Dan Nikel Cair." },
  { "en": "Sumber Panas Konveksi Inti Bumi?", "id": "Kristalisasi Inti Dan Peluruhan Radioaktif." },
  { "en": "Apa Itu Gaya Coriolis Pada Dinamo?", "id": "Gaya Memilin Aliran Fluida." },
  { "en": "Tanpa Gaya Coriolis Medan Bumi Akan?", "id": "Tidak Akan Terbentuk Dipol Stabil." },
  { "en": "Apakah Mars Punya Dinamo Aktif?", "id": "Tidak, Intinya Sudah Membeku." },
  { "en": "Apakah Venus Punya Dinamo Aktif?", "id": "Tidak, Rotasinya Terlalu Lambat." },
  { "en": "Apakah Merkurius Punya Medan Magnet?", "id": "Ya, Tapi Sangat Lemah." },
  { "en": "Apa Itu Reluktansi Magnetik Spesifik?", "id": "Kebalikan Dari Permeabilitas Bahan." },
  { "en": "Satuan Reluktansi Adalah Kebalikan Dari Satuan Apa?", "id": "Kebalikan Dari Satuan Induktansi Henry." },
  { "en": "Apa Itu Permeance Dalam Rangkaian Magnet?", "id": "Kemudahan Fluks Mengalir Di Bahan." },
  { "en": "Satuan SI (Sistem Internasional) Untuk Permeance Adalah?", "id": "Henry." },
  { "en": "Hukum Ohm Untuk Rangkaian Magnetik Adalah?", "id": "Gaya Gerak Magnet Bagi Reluktansi." },
  { "en": "Apa Itu Gaya Gerak Magnet Atau GGM?", "id": "Sumber Pendorong Fluks Magnetik." },
  { "en": "Apa Itu Drop Potensial Magnetik?", "id": "Energi Yang Hilang Di Reluktansi." },
  { "en": "Hukum Kirchhoff Pertama Rangkaian Magnetik Menyatakan?", "id": "Jumlah Fluks Di Percabangan Nol." },
  { "en": "Hukum Kirchhoff Kedua Rangkaian Magnetik Menyatakan?", "id": "Total GGM Sama Dengan Drop Potensial." },
  { "en": "Rangkaian Magnetik Seri Memiliki Fluks Bagaimana?", "id": "Fluks Sama Di Semua Bagian." },
  { "en": "Rangkaian Magnetik Paralel Memiliki Fluks Bagaimana?", "id": "Fluks Terbagi Ke Cabang Cabang." },
  { "en": "Apa Itu Leakage Flux Atau Fluks Bocor?", "id": "Fluks Yang Tidak Melewati Celah Udara." },
  { "en": "Fringing Flux Menyebabkan Kerapatan Fluks Celah?", "id": "Kerapatan Fluks Menjadi Berkurang." },
  { "en": "Luas Efektif Celah Udara Akibat Fringing?", "id": "Menjadi Lebih Besar Dari Luas Inti." },
  { "en": "Apa Itu Magnetic Saturation Atau Jenuh?", "id": "Semua Domain Magnet Sudah Searah." },
  { "en": "Apa Tanda Inti Trafo Mengalami Saturasi?", "id": "Arus Masuk Naik, Tegangan Tidak Naik." },
  { "en": "Apa Itu Kurva Magnetisasi Atau Kurva BH?", "id": "Grafik Hubungan Medan Dan Fluks." },
  { "en": "Daerah Linear Kurva BH Adalah?", "id": "Permeabilitas Bahan Bernilai Konstan." },
  { "en": "Daerah Lutut Atau Knee Kurva BH?", "id": "Mulai Terjadi Saturasi Magnetik." },
  { "en": "Bahan Ferromagnetik Lunak Memiliki Loop Histeresis?", "id": "Loop Yang Sempit Dan Kurus." },
  { "en": "Bahan Ferromagnetik Keras Memiliki Loop Histeresis?", "id": "Loop Yang Lebar Dan Luas." },
  { "en": "Area Di Dalam Loop Histeresis Menunjukkan?", "id": "Energi Yang Hilang Jadi Panas." },
  { "en": "Magnet Permanen Dibuat Dari Bahan Loop?", "id": "Bahan Dengan Loop Sangat Lebar." },
  { "en": "Inti Transformator Dibuat Dari Bahan Loop?", "id": "Bahan Dengan Loop Sangat Sempit." },
  { "en": "Apa Itu Besi Lunak Atau Soft Iron?", "id": "Besi Dengan Kandungan Karbon Rendah." },
  { "en": "Sifat Besi Lunak Terhadap Magnet Adalah?", "id": "Mudah Jadi Magnet Mudah Hilang." },
  { "en": "Baja Keras Atau Hard Steel Digunakan Untuk?", "id": "Membuat Magnet Permanen Sederhana." },
  { "en": "Apa Itu Paduan Alnico?", "id": "Aluminium, Nikel, Kobalt, Dan Besi." },
  { "en": "Apa Itu Paduan Permalloy?", "id": "Besi Dan Nikel Permeabilitas Tinggi." },
  { "en": "Apa Itu Supermalloy?", "id": "Permeabilitas Lebih Tinggi Dari Permalloy." },
  { "en": "Bahan Inti Ferit Digunakan Pada Frekuensi?", "id": "Frekuensi Tinggi Atau Radio." },
  { "en": "Mengapa Ferit Bagus Untuk Frekuensi Tinggi?", "id": "Resistansi Listrik Tinggi Mencegah Eddy." },
  { "en": "Apa Itu Magnet Keramik?", "id": "Magnet Permanen Dari Bahan Ferit." },
  { "en": "Magnet Neodymium Terbuat Dari Unsur Apa?", "id": "Neodymium, Besi, Dan Boron." },
  { "en": "Apa Kelemahan Utama Magnet Neodymium?", "id": "Suhu Curie Rendah Dan Mudah Karat." },
  { "en": "Magnet Samarium Kobalt Lebih Unggul Dalam?", "id": "Ketahanan Terhadap Suhu Panas." },
  { "en": "Apa Itu Magnet Bonded Neodymium?", "id": "Serbuk Neodymium Dicampur Plastik." },
  { "en": "Bentuk Magnet Bonded Bisa Dibuat Bagaimana?", "id": "Bisa Dicetak Bentuk Rumit Presisi." },
  { "en": "Apa Itu Induksi Diri Atau Self Induction?", "id": "GGL Lawan Akibat Perubahan Arus Sendiri." },
  { "en": "Arah GGL Induksi Diri Selalu?", "id": "Melawan Perubahan Arus Penyebabnya." },
  { "en": "Hukum Lenz Adalah Konsekuensi Dari Hukum?", "id": "Hukum Kekekalan Energi." },
  { "en": "Induktansi Diri Solenoida Berbanding Lurus Dengan?", "id": "Kuadrat Jumlah Lilitan Kawat." },
  { "en": "Jika Lilitan Dua Kali Lipat Induktansi?", "id": "Induktansi Menjadi Empat Kali Lipat." },
  { "en": "Induktansi Diri Solenoida Berbanding Lurus Luas?", "id": "Berbanding Lurus Dengan Luas Penampang." },
  { "en": "Induktansi Diri Solenoida Berbanding Terbalik Panjang?", "id": "Berbanding Terbalik Dengan Panjang Solenoida." },
  { "en": "Energi Yang Tersimpan Dalam Induktor Adalah?", "id": "Energi Potensial Magnetik." },
  { "en": "Rumus Energi Magnetik Induktor Adalah?", "id": "Setengah L Kali I Kuadrat." },
  { "en": "Rapat Energi Medan Magnet Adalah?", "id": "Energi Per Satuan Volume." },
  { "en": "Apa Itu Induktansi Bersama Atau Mutual?", "id": "Imbas Magnet Antara Dua Kumparan." },
  { "en": "Satuan Induktansi Bersama Adalah?", "id": "Henry." },
  { "en": "Apa Itu Koefisien Kopling K?", "id": "Efisiensi Transfer Fluks Antar Kumparan." },
  { "en": "Nilai Koefisien Kopling Berkisar Antara?", "id": "Nol Sampai Dengan Satu." },
  { "en": "Jika K Sama Dengan Satu Artinya?", "id": "Seluruh Fluks Primer Memotong Sekunder." },
  { "en": "Trafo Ideal Memiliki Koefisien Kopling Berapa?", "id": "Mendekati Satu." },
  { "en": "Trafo Udara Memiliki Koefisien Kopling Berapa?", "id": "Sangat Kecil Jauh Di Bawah Satu." },
  { "en": "Apa Itu Aturan Titik Atau Dot Convention?", "id": "Menentukan Polaritas Tegangan Induksi Bersama." },
  { "en": "Arus Masuk Titik Menghasilkan Tegangan Apa?", "id": "Positif Di Titik Kumparan Lain." },
  { "en": "Apa Itu Variometer Dalam Radio?", "id": "Induktor Variabel Dua Kumparan Seri." },
  { "en": "Cara Mengubah Induktansi Variometer Adalah?", "id": "Memutar Posisi Satu Kumparan Dalam." },
  { "en": "Apa Itu LVDT (Linear Variable Differential Transformer)?", "id": "Sensor Posisi Linear Akurasi Tinggi." },
  { "en": "Inti Besi LVDT Bergerak Di Mana?", "id": "Di Antara Kumparan Primer Sekunder." },
  { "en": "Output LVDT Saat Inti Di Tengah?", "id": "Tegangan Nol Atau Null Position." },
  { "en": "Apa Itu RVDT (Rotary Variable Differential Transformer)?", "id": "Sensor Posisi Sudut Putar Induktif." },
  { "en": "Apa Itu Resolver Pada Motor Listrik?", "id": "Sensor Posisi Rotor Motor AC." },
  { "en": "Resolver Bekerja Seperti Apa?", "id": "Seperti Trafo Yang Bisa Berputar." },
  { "en": "Apa Itu Synchro Transmitter Receiver?", "id": "Sistem Pengirim Sudut Putar Jarak Jauh." },
  { "en": "Synchro Digunakan Di Mana Jaman Dulu?", "id": "Kompas Kapal Dan Radar Lama." },
  { "en": "Apa Itu Magnetic Amplifier Atau Mag Amp?", "id": "Penguat Sinyal Pakai Saturasi Inti." },
  { "en": "Kelebihan Magnetic Amplifier Adalah?", "id": "Sangat Kuat Tahan Getaran Dan Radiasi." },
  { "en": "Kumparan Kontrol Pada Mag Amp Berfungsi?", "id": "Mengatur Saturasi Inti Besi." },
  { "en": "Apa Itu Ferroresonansi Pada Trafo?", "id": "Osilasi Antara Induktansi Jenuh Kapasitansi." },
  { "en": "Bahaya Ferroresonansi Adalah?", "id": "Tegangan Lebih Merusak Isolasi Trafo." },
  { "en": "Apa Itu Efek Kulit Atau Skin Effect?", "id": "Arus AC Mengalir Di Kulit Kawat." },
  { "en": "Tebal Kulit Atau Skin Depth Menurun Jika?", "id": "Frekuensi Listrik Semakin Tinggi." },
  { "en": "Kawat Litz Digunakan Untuk Mengurangi?", "id": "Rugi Resistansi Akibat Efek Kulit." },
  { "en": "Apa Itu Efek Proximitas?", "id": "Arus Terganggu Kabel Di Dekatnya." },
  { "en": "Efek Proximitas Meningkatkan Apa?", "id": "Resistansi AC Pada Kabel Berdekatan." },
  { "en": "Apa Itu Arus Eddy Atau Arus Pusar?", "id": "Arus Induksi Berputar Di Logam." },
  { "en": "Arus Eddy Menyebabkan Kerugian Apa?", "id": "Panas Berlebih Pada Inti Besi." },
  { "en": "Cara Mengurangi Arus Eddy Adalah?", "id": "Membuat Inti Berlapis Lapis Tipis." },
  { "en": "Lapisan Laminasi Inti Trafo Diisolasi Dengan?", "id": "Vernis Atau Lapisan Oksida Tipis." },
  { "en": "Pengereman Magnetik Memanfaatkan Prinsip Apa?", "id": "Hukum Lenz Dan Arus Eddy." },
  { "en": "Kwh Meter Analog Menggunakan Piringan Apa?", "id": "Piringan Aluminium Berputar Karena Eddy." },
  { "en": "Apa Itu Kompor Induksi?", "id": "Memasak Dengan Arus Eddy Di Panci." },
  { "en": "Panci Kompor Induksi Harus Bahan Apa?", "id": "Bahan Ferromagnetik Seperti Besi Baja." },
  { "en": "Mengapa Aluminium Tidak Bisa Di Kompor Induksi?", "id": "Resistansi Terlalu Rendah Dan Non Magnetik." },
  { "en": "Metal Detector Bekerja Dengan Mendeteksi?", "id": "Perubahan Medan Akibat Logam." },
  { "en": "Apa Itu Very Low Frequency (VLF) Detector?", "id": "Detektor Logam Menggunakan Dua Kumparan." },
  { "en": "Apa Itu Pulse Induction (PI) Detector?", "id": "Detektor Logam Menggunakan Pulsa Magnetik." },
  { "en": "Detektor Pulse Induction Lebih Baik Di?", "id": "Air Laut Atau Tanah Mineral." },
  { "en": "Apa Itu Geomagnetic Reversal?", "id": "Pembalikan Kutub Utara Selatan Bumi." },
  { "en": "Kapan Terakhir Kali Kutub Bumi Berbalik?", "id": "Tujuh Ratus Delapan Puluh Ribu Tahun." },
  { "en": "Peristiwa Pembalikan Kutub Terakhir Disebut?", "id": "Pembalikan Brunhes Matuyama." },
  { "en": "Saat Pembalikan Kutub Medan Bumi Menjadi?", "id": "Menjadi Sangat Lemah Dan Acak." },
  { "en": "Apa Bahaya Saat Medan Bumi Lemah?", "id": "Radiasi Matahari Masuk Ke Atmosfer." },
  { "en": "Apa Itu Paleomagnetisme?", "id": "Rekaman Magnetik Di Batuan Purba." },
  { "en": "Batuan Di Dasar Samudra Merekam Apa?", "id": "Sejarah Pembalikan Kutub Bumi." },
  { "en": "Pola Belang Zebra Di Dasar Laut Adalah?", "id": "Bukti Pemekaran Lantai Samudra." },
  { "en": "Lantai Samudra Bergerak Menjauhi Apa?", "id": "Pematang Tengah Samudra." },
  { "en": "Siapa Yang Mengajukan Teori Hanyutan Benua?", "id": "Alfred Wegener." },
  { "en": "Bukti Utama Hanyutan Benua Adalah?", "id": "Data Paleomagnetisme Batuan." },
  { "en": "Apa Itu Lensa Magnetik Pada Mikroskop Elektron?", "id": "Medan Magnet Pemfokus Berkas Elektron." },
  { "en": "Bagaimana Lensa Magnetik Membelokkan Elektron?", "id": "Menggunakan Gaya Lorentz Melingkar." },
  { "en": "Apa Itu Aberasi Pada Lensa Magnetik?", "id": "Cacat Fokus Bayangan Mikroskop." },
  { "en": "Apa Fungsi Stigmator Pada Mikroskop Elektron?", "id": "Mengoreksi Astigmatisme Lensa Magnetik." },
  { "en": "Apa Itu Magnetic Gear Atau Roda Gigi Magnet?", "id": "Transmisi Putaran Tanpa Kontak Fisik." },
  { "en": "Apa Keuntungan Roda Gigi Magnetik?", "id": "Tidak Ada Gesekan Dan Pelumasan." },
  { "en": "Jika Roda Gigi Magnet Macet Apa Terjadi?", "id": "Hanya Slip Tanpa Kerusakan Mekanis." },
  { "en": "Apa Itu Magnetic Coupling Pompa Kimia?", "id": "Penggerak Pompa Terpisah Dinding Isolasi." },
  { "en": "Mengapa Pompa Kimia Pakai Kopling Magnet?", "id": "Mencegah Kebocoran Cairan Berbahaya." },
  { "en": "Apa Itu Magnetic Seal Cairan?", "id": "Penyegel Poros Menggunakan Ferrofluid." },
  { "en": "Magnetic Seal Banyak Digunakan Pada Alat?", "id": "Hard Disk Dan Sistem Vakum." },
  { "en": "Apa Itu HAMR (Heat Assisted Magnetic Recording)?", "id": "Rekaman Hard Disk Bantuan Laser." },
  { "en": "Laser Pada HAMR Berfungsi Untuk Apa?", "id": "Memanaskan Titik Kecil Saat Menulis." },
  { "en": "Mengapa HAMR Perlu Memanaskan Piringan?", "id": "Menurunkan Koersivitas Bahan Keras." },
  { "en": "Apa Itu MAMR (Microwave Assisted Magnetic Recording)?", "id": "Rekaman Hard Disk Bantuan Gelombang Mikro." },
  { "en": "MAMR Menggunakan Osilator Apa Di Head?", "id": "Spin Torque Oscillator." },
  { "en": "Apa Itu Bit Patterned Media?", "id": "Piringan Dengan Pulau Magnet Terpisah." },
  { "en": "Tujuan Bit Patterned Media Adalah?", "id": "Meningkatkan Kerapatan Penyimpanan Data." },
  { "en": "Apa Itu Shingled Magnetic Recording (SMR)?", "id": "Trek Data Tumpang Tindih Sebagian." },
  { "en": "Kelemahan SMR (Shingled Magnetic Recording) Adalah?", "id": "Kecepatan Tulis Ulang Lebih Lambat." },
  { "en": "Apa Itu Helium Hard Drive?", "id": "Hard Disk Berisi Gas Helium." },
  { "en": "Mengapa Hard Disk Diisi Helium?", "id": "Mengurangi Gesekan Udara Dan Panas." },
  { "en": "Apa Itu TMR (Tunneling Magnetoresistance) Reader?", "id": "Sensor Baca Hard Disk Modern." },
  { "en": "Sensitivitas TMR Dibanding GMR Adalah?", "id": "Jauh Lebih Sensitif Sinyal TMR." },
  { "en": "Apa Itu Spintronika?", "id": "Elektronika Berbasis Spin Elektron." },
  { "en": "Transistor Spintronik Mengontrol Arus Dengan?", "id": "Arah Spin Elektron." },
  { "en": "Apa Itu Panjang Difusi Spin?", "id": "Jarak Spin Bertahan Sebelum Acak." },
  { "en": "Apa Itu Injeksi Spin?", "id": "Memasukkan Arus Terpolarisasi Ke Bahan." },
  { "en": "Masalah Utama Spintronika Adalah?", "id": "Efisiensi Injeksi Spin Yang Rendah." },
  { "en": "Apa Itu Efek Rashba?", "id": "Pemisahan Spin Akibat Medan Listrik." },
  { "en": "Apa Itu Motor Reluktansi Sinkron?", "id": "Motor Rotor Besi Tanpa Magnet." },
  { "en": "Rotor Motor Reluktansi Memiliki Bentuk?", "id": "Menonjol Atau Salient Pole." },
  { "en": "Torsi Reluktansi Muncul Karena Apa?", "id": "Rotor Ingin Reluktansi Paling Kecil." },
  { "en": "Apa Itu Torque Ripple?", "id": "Getaran Torsi Saat Motor Berputar." },
  { "en": "Cara Mengurangi Torque Ripple Adalah?", "id": "Memiringkan Slot Rotor Atau Skewing." },
  { "en": "Apa Itu Cogging Torque?", "id": "Gaya Tarik Magnet Saat Diam." },
  { "en": "Cogging Torque Terasa Saat?", "id": "Memutar Poros Motor Dengan Tangan." },
  { "en": "Motor Coreless Tidak Memiliki Apa?", "id": "Tidak Memiliki Inti Besi Stator." },
  { "en": "Keunggulan Motor Coreless Adalah?", "id": "Tidak Ada Cogging Torque." },
  { "en": "Apa Itu Motor Slotless?", "id": "Kumparan Di Celah Udara Polos." },
  { "en": "Apa Itu Konstanta Kv Motor?", "id": "Rpm Per Volt Tanpa Beban." },
  { "en": "Motor Kv Tinggi Punya Torsi?", "id": "Torsi Lebih Rendah Kecepatan Tinggi." },
  { "en": "Motor Kv Rendah Punya Torsi?", "id": "Torsi Lebih Tinggi Kecepatan Rendah." },
  { "en": "Apa Itu Konstanta Torsi Kt?", "id": "Torsi Yang Dihasilkan Per Ampere." },
  { "en": "Hubungan Kt Dan Kv Adalah?", "id": "Berbanding Terbalik." },
  { "en": "Apa Itu Field Oriented Control (FOC)?", "id": "Metode Kontrol Motor Vektor Halus." },
  { "en": "FOC (Field Oriented Control) Menjaga Sudut Fluks?", "id": "Tegak Lurus Terhadap Rotor." },
  { "en": "Apa Itu Transformasi Clarke Park?", "id": "Rumus Matematika Dalam Kontrol FOC." },
  { "en": "Apa Itu Space Vector Modulation (SVM)?", "id": "Teknik PWM Untuk Inverter Motor." },
  { "en": "Apa Itu Regenerative Braking?", "id": "Pengereman Mengembalikan Listrik Ke Baterai." },
  { "en": "Saat Regenerative Braking Motor Menjadi?", "id": "Menjadi Generator Listrik." },
  { "en": "Apa Itu Four Quadrant Operation?", "id": "Motor Bisa Maju Mundur Rem." },
  { "en": "Apa Itu Demagnetizing Factor?", "id": "Faktor Pengurang Medan Dalam Benda." },
  { "en": "Faktor Demagnetisasi Bola Adalah?", "id": "Sepertiga." },
  { "en": "Faktor Demagnetisasi Jarum Panjang Adalah?", "id": "Mendekati Nol." },
  { "en": "Faktor Demagnetisasi Pelat Tipis Adalah?", "id": "Satu Jika Tegak Lurus." },
  { "en": "Mengapa Magnet Panjang Lebih Awet?", "id": "Faktor Demagnetisasi Diri Kecil." },
  { "en": "Apa Itu Hukum Rayleigh Magnetisme?", "id": "Perilaku Histeresis Pada Medan Lemah." },
  { "en": "Daerah Rayleigh Adalah?", "id": "Awal Kurva Magnetisasi Yang Reversibel." },
  { "en": "Apa Itu Konstanta Verdet?", "id": "Kekuatan Rotasi Faraday Bahan Optik." },
  { "en": "Bahan TGG (Terbium Gallium Garnet) Punya?", "id": "Konstanta Verdet Sangat Tinggi." },
  { "en": "Isolator Optik Mencegah Apa?", "id": "Pantulan Cahaya Kembali Ke Laser." },
  { "en": "Apa Itu Magnetic Tweezers?", "id": "Alat Manipulasi Sel Pakai Magnet." },
  { "en": "Magnetic Tweezers Menarik Apa?", "id": "Manik Manik Magnetik Mikroskopis." },
  { "en": "Aplikasi Magnetic Tweezers Di Biologi?", "id": "Mengukur Kekuatan DNA Atau Protein." },
  { "en": "Apa Itu Targeted Drug Delivery?", "id": "Obat Diantar Magnet Ke Penyakit." },
  { "en": "Nanopartikel Magnetik Dilapisi Apa?", "id": "Obat Dan Zat Biokompatibel." },
  { "en": "Apa Itu Magnetic Hyperthermia?", "id": "Memanaskan Kanker Dengan Medan AC." },
  { "en": "Suhu Hipertermia Mematikan Sel Kanker?", "id": "Ya, Di Atas Empat Puluh Derajat." },
  { "en": "Apa Itu Specific Absorption Rate (SAR) Magnetik?", "id": "Daya Serap Panas Per Massa." },
  { "en": "Apa Itu Brownuan Relaxation?", "id": "Partikel Magnet Berputar Fisik Memanaskan." },
  { "en": "Apa Itu Neel Relaxation?", "id": "Momen Magnet Berputar Dalam Partikel." },
  { "en": "Apa Itu Superkonduktor Tipe Satu?", "id": "Menolak Medan Magnet Sampai Batas." },
  { "en": "Contoh Superkonduktor Tipe Satu?", "id": "Timbal Dan Raksa." },
  { "en": "Apa Itu Superkonduktor Tipe Dua?", "id": "Mengizinkan Medan Masuk Sebagai Vortex." },
  { "en": "Contoh Superkonduktor Tipe Dua?", "id": "Niobium Titanium Dan YBCO." },
  { "en": "Apa Itu Medan Kritis Hc1?", "id": "Batas Mulai Masuknya Fluks Vortex." },
  { "en": "Apa Itu Medan Kritis Hc2?", "id": "Batas Hilangnya Sifat Superkonduktor." },
  { "en": "Di Antara Hc1 Dan Hc2 Disebut?", "id": "Keadaan Campuran Atau Mixed State." },
  { "en": "Apa Itu Abrikosov Vortex Lattice?", "id": "Susunan Teratur Garis Fluks Superkonduktor." },
  { "en": "Setiap Vortex Membawa Berapa Fluks?", "id": "Satu Kuantum Fluks Magnetik." },
  { "en": "Nilai Kuantum Fluks Adalah?", "id": "Dua Kali Sepuluh Min Lima Belas." },
  { "en": "Simbol Kuantum Fluks Adalah?", "id": "Phi Nol." },
  { "en": "Apa Itu Panjang Koherensi Superkonduktor?", "id": "Ukuran Pasangan Elektron Cooper." },
  { "en": "Apa Itu Kedalaman Penetrasi London?", "id": "Tebal Medan Masuk Permukaan Superkonduktor." },
  { "en": "Parameter Ginzburg Landau Adalah?", "id": "Rasio Kedalaman Penetrasi Dan Koherensi." },
  { "en": "Apa Itu Quench Protection System?", "id": "Pengaman Magnet Superkonduktor Saat Rusak." },
  { "en": "Energi Magnet Saat Quench Dibuang Ke?", "id": "Resistor Pembuang Di Luar Cryostat." },
  { "en": "Heater Pemicu Quench Berfungsi Untuk?", "id": "Menyebarkan Quench Agar Kawat Aman." },
  { "en": "Apa Itu Cold Mass Pada Magnet?", "id": "Bagian Magnet Yang Didinginkan Helium." },
  { "en": "Apa Itu Current Lead?", "id": "Kabel Arus Dari Suhu Ruang." },
  { "en": "Current Lead Menggunakan Bahan HTS Untuk?", "id": "Mengurangi Panas Masuk Ke Tangki." },
  { "en": "Apa Itu Persistent Current Switch?", "id": "Sakelar Superkonduktor Penutup Arus." },
  { "en": "Mode Persistent Artinya?", "id": "Arus Berputar Selamanya Tanpa Sumber." },
  { "en": "Berapa Lama Arus Persistent Bertahan?", "id": "Bisa Bertahun Tahun Tanpa Berkurang." },
  { "en": "Kestabilan Medan Magnet MRI Adalah?", "id": "Sangat Stabil Berkat Mode Persistent." },
  { "en": "Apa Itu Shim Coil Besi?", "id": "Keping Besi Penyeragam Medan Pasif." },
  { "en": "Apa Itu Shim Coil Superkonduktor?", "id": "Kumparan Penyeragam Medan Aktif." },
  { "en": "Shimming Bertujuan Untuk?", "id": "Membuat Medan Magnet Sangat Homogen." },
  { "en": "Apa Definisi Dari Garis Gaya Magnet?", "id": "Garis Imajiner Arah Medan Magnet." },
  { "en": "Apakah Garis Gaya Magnet Bisa Berpotongan?", "id": "Tidak Pernah Saling Berpotongan." },
  { "en": "Garis Gaya Magnet Selalu Keluar Dari?", "id": "Kutub Utara Magnet." },
  { "en": "Garis Gaya Magnet Selalu Masuk Ke?", "id": "Kutub Selatan Magnet." },
  { "en": "Daerah Dengan Garis Gaya Rapat Artinya?", "id": "Medan Magnet Sangat Kuat." },
  { "en": "Daerah Dengan Garis Gaya Renggang Artinya?", "id": "Medan Magnet Bernilai Lemah." },
  { "en": "Bahan Apa Yang Sangat Kuat Ditarik?", "id": "Bahan Feromagnetik Seperti Besi." },
  { "en": "Bahan Apa Yang Ditolak Oleh Magnet?", "id": "Bahan Diamagnetik Seperti Bismuth." },
  { "en": "Bahan Apa Yang Ditarik Lemah Magnet?", "id": "Bahan Paramagnetik Seperti Aluminium." },
  { "en": "Apa Itu Domain Magnetik Dalam Besi?", "id": "Wilayah Atom Dengan Spin Searah." },
  { "en": "Bagaimana Arah Domain Pada Besi Biasa?", "id": "Arahnya Acak Saling Meniadakan." },
  { "en": "Bagaimana Arah Domain Pada Magnet Tetap?", "id": "Tersusun Teratur Ke Satu Arah." },
  { "en": "Apa Efek Memukul Magnet Dengan Palu?", "id": "Mengacak Domain Dan Melemahkan Magnet." },
  { "en": "Apa Efek Memanaskan Magnet Hingga Merah?", "id": "Menghilangkan Sifat Kemagnetan Permanen." },
  { "en": "Suhu Saat Magnet Kehilangan Sifat Disebut?", "id": "Suhu Curie Atau Titik Curie." },
  { "en": "Apa Itu Elektromagnet Sederhana?", "id": "Paku Dililit Kawat Berarus Listrik." },
  { "en": "Bagaimana Cara Memperkuat Elektromagnet Sederhana?", "id": "Tambah Lilitan Atau Besar Arus." },
  { "en": "Apa Fungsi Inti Besi Pada Elektromagnet?", "id": "Mengkonsentrasikan Garis Gaya Magnet." },
  { "en": "Hukum Oersted Menjelaskan Hubungan Apa?", "id": "Arus Listrik Dan Medan Magnet." },
  { "en": "Arah Medan Di Sekitar Kawat Lurus?", "id": "Melingkar Mengelilingi Kawat." },
  { "en": "Kaidah Tangan Kanan Oersted Menggunakan Apa?", "id": "Ibu Jari Arus, Jari Medan." },
  { "en": "Apa Itu Gaya Lorentz Pada Kawat?", "id": "Gaya Dorong Pada Kawat Berarus." },
  { "en": "Gaya Lorentz Terjadi Jika Kawat Berada?", "id": "Di Dalam Medan Magnet Luar." },
  { "en": "Arah Gaya Lorentz Selalu Tegak Lurus?", "id": "Terhadap Arus Dan Medan Magnet." },
  { "en": "Rumus Besar Gaya Lorentz Kawat Lurus?", "id": "B Kali I Kali L." },
  { "en": "Motor Listrik Mengubah Energi Apa?", "id": "Listrik Menjadi Energi Gerak." },
  { "en": "Komponen Utama Motor Listrik DC Adalah?", "id": "Stator Magnet Dan Rotor Kumparan." },
  { "en": "Fungsi Komutator Pada Motor DC Adalah?", "id": "Membalik Arah Arus Pada Rotor." },
  { "en": "Fungsi Sikat Karbon Pada Motor Adalah?", "id": "Mengalirkan Arus Ke Komutator Putar." },
  { "en": "Apa Itu Induksi Elektromagnetik Faraday?", "id": "Listrik Dari Perubahan Medan Magnet." },
  { "en": "Gerakan Magnet Keluar Masuk Kumparan Menghasilkan?", "id": "Gaya Gerak Listrik Induksi." },
  { "en": "Jika Magnet Diam Di Dalam Kumparan?", "id": "Tidak Ada Arus Yang Mengalir." },
  { "en": "Semakin Cepat Magnet Digerakkan Maka?", "id": "GGL Induksi Semakin Besar." },
  { "en": "Hukum Lenz Menjelaskan Arah Arus Induksi?", "id": "Melawan Penyebab Perubahan Fluks." },
  { "en": "Generator Listrik Mengubah Energi Apa?", "id": "Gerak Menjadi Energi Listrik." },
  { "en": "Generator AC Menggunakan Cincin Jenis Apa?", "id": "Dua Cincin Geser Atau Slip Ring." },
  { "en": "Generator DC Menggunakan Cincin Jenis Apa?", "id": "Cincin Belah Atau Komutator." },
  { "en": "Transformator Hanya Bekerja Pada Tegangan Apa?", "id": "Tegangan Bolak Balik Atau AC." },
  { "en": "Mengapa Trafo Tidak Bisa Pakai DC?", "id": "Tidak Ada Perubahan Fluks Magnet." },
  { "en": "Trafo Step Up Memiliki Lilitan Sekunder?", "id": "Lebih Banyak Dari Lilitan Primer." },
  { "en": "Trafo Step Down Memiliki Lilitan Sekunder?", "id": "Lebih Sedikit Dari Lilitan Primer." },
  { "en": "Efisiensi Trafo Tidak Pernah Seratus Persen?", "id": "Benar, Ada Rugi Panas." },
  { "en": "Rugi Eddy Current Diatasi Dengan Apa?", "id": "Inti Besi Dibuat Berlapis Lapis." },
  { "en": "Apa Itu Sudut Deklinasi Magnet Bumi?", "id": "Penyimpangan Kompas Dari Utara Sejati." },
  { "en": "Apa Itu Sudut Inklinasi Magnet Bumi?", "id": "Kemiringan Kompas Terhadap Bidang Datar." },
  { "en": "Kutub Utara Magnet Bumi Berada Di?", "id": "Dekat Kutub Selatan Geografis." },
  { "en": "Apa Itu Aurora Borealis Di Langit?", "id": "Cahaya Akibat Partikel Menabrak Atmosfer." },
  { "en": "Partikel Penyebab Aurora Berasal Dari Mana?", "id": "Angin Surya Dari Matahari." },
  { "en": "Mengapa Aurora Hanya Di Kutub?", "id": "Partikel Mengikuti Garis Medan Magnet." },
  { "en": "Apa Itu Pita Kaset Dan Video?", "id": "Pita Plastik Berlapis Serbuk Magnet." },
  { "en": "Head Tape Recorder Berisi Apa?", "id": "Elektromagnet Kecil Untuk Membaca." },
  { "en": "Hard Disk Komputer Menyimpan Data Sebagai?", "id": "Pola Magnetik Di Piringan Logam." },
  { "en": "Kartu Kredit Memiliki Pita Hitam Apa?", "id": "Pita Magnetik Berisi Data Nasabah." },
  { "en": "Apa Bahaya Magnet Kuat Bagi Elektronik?", "id": "Dapat Menghapus Data Memori Magnetik." },
  { "en": "Speaker Menggunakan Interaksi Magnet Apa?", "id": "Magnet Permanen Dan Kumparan Suara." },
  { "en": "Sinyal Listrik Di Speaker Mengubah Apa?", "id": "Menjadi Getaran Membran Bunyi." },
  { "en": "Mikrofon Dinamis Adalah Kebalikan Dari?", "id": "Speaker Dinamis." },
  { "en": "Apa Itu MRI Di Rumah Sakit?", "id": "Pencitraan Resonansi Magnetik Tubuh." },
  { "en": "MRI Menggunakan Magnet Jenis Apa?", "id": "Superkonduktor Yang Sangat Kuat." },
  { "en": "Pasien MRI Dilarang Membawa Apa?", "id": "Logam Ferromagnetik Dan Perhiasan." },
  { "en": "Kereta Maglev Melayang Karena Gaya?", "id": "Gaya Tolak Menolak Magnet." },
  { "en": "Apa Keuntungan Kereta Maglev?", "id": "Sangat Cepat Tanpa Gesekan Rel." },
  { "en": "Apa Itu Siklotron Dalam Fisika Inti?", "id": "Pemercepat Partikel Menggunakan Medan Magnet." },
  { "en": "Medan Magnet Di Siklotron Berfungsi Untuk?", "id": "Membelokkan Lintasan Partikel." },
  { "en": "Satuan Kuat Medan Magnet Adalah?", "id": "Tesla Atau Gauss." },
  { "en": "Satu Tesla Sama Dengan Berapa Gauss?", "id": "Sepuluh Ribu Gauss." },
  { "en": "Medan Magnet Bumi Besarnya Kira Kira?", "id": "Sekitar Setengah Gauss." },
  { "en": "Apa Itu Induktansi Diri Induktor?", "id": "Kemampuan Menentang Perubahan Arus." },
  { "en": "Satuan Induktansi Adalah Apa?", "id": "Henry." },
  { "en": "Energi Induktor Tersimpan Dalam Bentuk?", "id": "Medan Magnet." },
  { "en": "Bel Listrik Menggunakan Prinsip Apa?", "id": "Elektromagnet Putus Nyambung." },
  { "en": "Relay Adalah Sakelar Yang Digerakkan Oleh?", "id": "Elektromagnet." },
  { "en": "Fungsi Relay Dalam Rangkaian Mobil?", "id": "Mengontrol Arus Besar Pakai Arus Kecil." },
  { "en": "Apa Itu Kompas Gyro Di Kapal?", "id": "Kompas Mekanik Tanpa Magnet." },
  { "en": "Apakah Aluminium Bisa Ditarik Magnet?", "id": "Tidak Bisa Ditarik Magnet." },
  { "en": "Apakah Tembaga Bisa Ditarik Magnet?", "id": "Tidak Bisa Ditarik Magnet." },
  { "en": "Apa Itu Serbuk Besi Untuk Percobaan?", "id": "Partikel Kecil Melihat Garis Gaya." },
  { "en": "Percobaan Oersted Membuktikan Apa?", "id": "Listrik Menciptakan Magnet." },
  { "en": "Kutub Senama Jika Didekatkan Akan?", "id": "Saling Tolak Menolak." },
  { "en": "Kutub Tak Senama Jika Didekatkan Akan?", "id": "Saling Tarik Menarik." },
  { "en": "Magnet Jarum Kompas Selalu Menunjuk?", "id": "Utara Dan Selatan Bumi." },
  { "en": "Bumi Dianggap Sebagai Magnet Batang Raksasa?", "id": "Ya, Dengan Kutub Terbalik." },
  { "en": "Kutub Selatan Magnet Bumi Ada Di?", "id": "Dekat Kutub Utara Geografis." },
  { "en": "Burung Merpati Menggunakan Navigasi Apa?", "id": "Medan Magnet Bumi." },
  { "en": "Penyu Laut Bermigrasi Menggunakan Apa?", "id": "Jalur Medan Magnet Bumi." },
  { "en": "Bakteri Magnetotactic Memiliki Apa?", "id": "Kristal Magnet Dalam Tubuhnya." },
  { "en": "Apa Itu Biomagnetisme?", "id": "Pengaruh Magnet Pada Makhluk Hidup." },
  { "en": "Terapi Medan Magnet Menggunakan Apa?", "id": "Magnet Untuk Melancarkan Darah." },
  { "en": "Apakah Medan Magnet Mempengaruhi Tumbuhan?", "id": "Masih Dalam Penelitian Ilmiah." },
  { "en": "Apa Itu Cairan Ferrofluid?", "id": "Cairan Yang Bereaksi Terhadap Magnet." },
  { "en": "Bentuk Ferrofluid Saat Didekatkan Magnet?", "id": "Seperti Duri Duri Tajam." },
  { "en": "Mainan Pancing Ikan Menggunakan Apa?", "id": "Magnet Kecil Di Mulut Ikan." },
  { "en": "Pintu Kulkas Menutup Rapat Karena?", "id": "Karet Pintu Berisi Magnet." },
  { "en": "Obeng Bermagnet Berguna Untuk Apa?", "id": "Memegang Sekrup Agar Tidak Jatuh." },
  { "en": "Dinamo Sepeda Menyalakan Lampu Dengan?", "id": "Putaran Magnet Di Dalam Kumparan." },
  { "en": "Stop Kontak Tidak Memiliki Magnet?", "id": "Benar, Hanya Logam Konduktor." },
  { "en": "Apakah Emas Murni Bisa Jadi Magnet?", "id": "Tidak Bisa Sama Sekali." },
  { "en": "Stainless Steel Ada Yang Magnetik?", "id": "Ya, Tergantung Jenis Campurannya." }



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
