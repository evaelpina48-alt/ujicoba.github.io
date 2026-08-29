<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SIMBA</title>
<style>
    *{margin:0; padding:0; box-sizing:border-box; font-family:'Segoe UI',sans-serif;}
    body{background:#f4f6f9;}
    .sidebar{width:240px; background:#1e3a8a; color:white; position:fixed; height:100%; padding:20px 0; overflow-y:auto; z-index: 100;}
    .sidebar h2{padding:0 20px 20px; border-bottom:1px solid #2563eb;}
    .sidebar a{display:block; padding:12px 20px; color:white; text-decoration:none; font-size:14px;}
    .sidebar a:hover,.sidebar a.active{background:#2563eb;}
    .main{margin-left:240px; padding:20px;}
    .header{display:flex; justify-content:space-between; align-items:center; margin-bottom:20px;}
    .card{background:white; padding:20px; border-radius:12px; box-shadow:0 2px 8px rgba(0,0,0,0.08); margin-bottom:20px;}
    .grid{display:grid; grid-template-columns:repeat(auto-fit, minmax(220px, 1fr)); gap:15px;}
    .grid-3{display:grid; grid-template-columns:repeat(3, 1fr); gap:10px;}
    .aksi-btn{padding:20px; border-radius:10px; color:white; text-align:center; cursor:pointer; font-weight:bold;}
    .btn-biru{background:#3b82f6;}.btn-hijau{background:#10b981;}.btn-ungu{background:#8b5cf6;}.btn-navy{background:#1e3a8a;}.btn-oranye{background:#f59e0b;}
    .stat{font-size:28px; font-weight:bold; color:#1e3a8a;}
    input, select, textarea{width:100%; padding:10px; margin:6px 0; border:1px solid #ddd; border-radius:6px; font-size:13px;}
    label{font-size:11px; font-weight:bold; color:#555; text-transform:uppercase;}
    button{background:#2563eb; color:white; border:none; padding:10px 16px; border-radius:6px; cursor:pointer; font-size:13px;}
    button.danger{background:#ef4444;} button.success{background:#10b981;} button.warning{background:#f59e0b;}
    table{width:100%; border-collapse:collapse; font-size:12px;}
    table th{background:#eff6ff; padding:10px; border-bottom:2px solid #2563eb; text-align:left;}
    table td{padding:8px; border-bottom:1px solid #eee;}
    .filter-bar{display:flex; gap:10px; margin-bottom:15px; flex-wrap:wrap;}
    .badge{padding:4px 8px; border-radius:12px; font-size:10px; color:white; font-weight:bold;}
    .badge-hadir{background:#10b981;}.badge-izin{background:#f59e0b;}.badge-sakit{background:#3b82f6;}.badge-alpha{background:#ef4444;}
    .badge-proses{background:#f59e0b;}.badge-sukses{background:#10b981;}.badge-tolak{background:#ef4444;}
    .qr-box{border:2px dashed #2563eb;border-radius:12px;padding:20px;text-align:center;background:#eff6ff;}
    .qr-preview{width:180px;height:180px;margin:15px auto;display:flex;align-items:center;justify-content:center;background:white;border-radius:8px;}
    #qrReader{width:100%;max-width:520px;margin:auto;}
    .scan-status{padding:12px;border-radius:8px;background:#f8fafc;margin-top:12px;text-align:center;font-weight:bold;}
    .checklist{display:flex; justify-content:space-between; padding:8px; border-bottom:1px solid #eee;}
    .grafik{height:220px; background:#eff6ff; border-radius:8px; display:flex; align-items:end; padding:10px; gap:8px;}
    .bar{flex:1; background:#2563eb; border-radius:4px 4px 0 0; text-align:center; color:white; font-size:10px; padding-top:5px;}
    img.bukti{width:60px; height:60px; object-fit:cover; border-radius:6px; cursor:pointer; border:1px solid #ddd;}

    /* STYLES KHUSUS TKA */
    .tka-container {
        --bg-gradient: linear-gradient(135deg, #0f2b46 0%, #1a3b5c 100%);
        --card-bg: #132e4a;
        --card-border: #2d5580;
        --text-yellow: #facc15;
        --btn-green: #10b981;
        --btn-green-hover: #059669;
        --btn-gray: #6b7280;
        --btn-gray-hover: #4b5563;
        --btn-red: #ef4444;
        --btn-red-hover: #dc2626;

        width: 100%;
        max-width: 950px;
        margin: 0 auto;
        background: #0f243b;
        border-radius: 12px;
        box-shadow: 0 10px 25px rgba(0,0,0,0.3);
        border: 1px solid var(--card-border);
        overflow: hidden;
        color: #ffffff;
    }

    .tka-header {
        position: relative;
        text-align: center;
        padding: 24px 20px 15px;
        border-bottom: 2px solid var(--card-border);
    }

    .tka-header h1 {
        font-size: 1.8rem;
        font-weight: 800;
        letter-spacing: 1px;
        color: #ffffff;
    }

    .tka-header h2 {
        font-size: 1.3rem;
        font-weight: 700;
        color: #38bdf8;
        margin-top: 4px;
    }

    .tka-header h3 {
        font-size: 1rem;
        font-weight: 600;
        color: #94a3b8;
        margin-top: 2px;
    }

    .tka-header-tools {
        position: absolute;
        top: 15px;
        right: 15px;
        display: flex;
        gap: 8px;
    }

    .btn-tool {
        background: rgba(255, 255, 255, 0.1);
        border: 1px solid rgba(255, 255, 255, 0.3);
        color: #fff;
        padding: 6px 12px;
        border-radius: 6px;
        cursor: pointer;
        font-size: 0.8rem;
        transition: all 0.2s ease;
    }

    .btn-tool:hover {
        background: rgba(255, 255, 255, 0.25);
    }

    .tka-content-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 20px;
        padding: 25px;
    }

    @media (max-width: 768px) {
        .tka-content-grid { grid-template-columns: 1fr; }
    }

    .tka-card {
        background: var(--card-bg);
        border: 2px solid var(--card-border);
        border-radius: 12px;
        padding: 20px;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: space-between;
        min-height: 320px;
    }

    .tka-card-title {
        font-size: 1.1rem;
        font-weight: 700;
        letter-spacing: 0.5px;
        text-transform: uppercase;
        margin-bottom: 15px;
        text-align: center;
    }

    .tka-token-input {
        width: 100%;
        padding: 10px 14px;
        border-radius: 6px;
        border: none;
        background: #e2e8f0;
        color: #0f172a;
        font-size: 1rem;
        font-weight: 600;
        outline: none;
        margin-bottom: 25px;
        text-transform: uppercase;
        text-align: center;
    }

    .tka-token-display {
        font-family: 'Courier New', Courier, monospace;
        font-size: 2.2rem;
        font-weight: 900;
        color: var(--text-yellow);
        letter-spacing: 12px;
        text-align: center;
        word-break: break-all;
        margin-top: auto;
        margin-bottom: auto;
    }

    .tka-date-display {
        font-size: 1.1rem;
        font-weight: 700;
        color: #ffffff;
        margin-bottom: 15px;
    }

    .tka-info-row {
        display: flex;
        justify-content: space-around;
        width: 100%;
        border-top: 1px solid rgba(255, 255, 255, 0.1);
        padding-top: 10px;
        margin-bottom: 15px;
    }

    .tka-info-box { text-align: center; }

    .tka-info-box .label {
        font-size: 0.75rem;
        font-weight: 700;
        color: #94a3b8;
        text-transform: uppercase;
    }

    .tka-info-box .value {
        font-size: 2rem;
        font-weight: 800;
        color: var(--text-yellow);
        line-height: 1.1;
    }

    .tka-timer-label {
        font-size: 0.8rem;
        font-weight: 700;
        letter-spacing: 1px;
        color: #94a3b8;
        text-transform: uppercase;
        margin-top: 5px;
    }

    .tka-timer-display {
        font-family: 'Courier New', Courier, monospace;
        font-size: 2.8rem;
        font-weight: 900;
        color: var(--text-yellow);
        margin: 5px 0 15px 0;
        text-shadow: 0 0 10px rgba(250, 204, 21, 0.3);
    }

    .tka-action-buttons {
        display: flex;
        gap: 10px;
        width: 100%;
    }

    .btn-action {
        flex: 1;
        padding: 10px 0;
        border: none;
        border-radius: 6px;
        color: #ffffff;
        font-weight: 800;
        font-size: 0.95rem;
        cursor: pointer;
        text-transform: uppercase;
        transition: background 0.2s ease;
    }

    .btn-mulai { background: var(--btn-green); }
    .btn-mulai:hover { background: var(--btn-green-hover); }
    .btn-pause { background: var(--btn-gray); }
    .btn-pause:hover { background: var(--btn-gray-hover); }
    .btn-reset { background: var(--btn-red); }
    .btn-reset:hover { background: var(--btn-red-hover); }

    /* Modal Pengaturan TKA */
    .modal {
        display: none;
        position: fixed;
        top: 0; left: 0;
        width: 100%; height: 100%;
        background: rgba(0, 0, 0, 0.75);
        justify-content: center;
        align-items: center;
        z-index: 1000;
    }

    .modal-content {
        background: #1e293b;
        padding: 25px;
        border-radius: 10px;
        width: 90%;
        max-width: 420px;
        border: 1px solid #2d5580;
        color: white;
    }

    .modal-content h3 { margin-bottom: 15px; color: #fff; border-bottom: 1px solid #334155; padding-bottom: 8px;}
    .modal .form-group { margin-bottom: 12px; }
    .modal .form-group label { display: block; font-size: 0.85rem; color: #94a3b8; margin-bottom: 4px; }
    .modal .form-group input {
        width: 100%;
        padding: 8px 12px;
        border-radius: 6px;
        border: 1px solid #334155;
        background: #0f172a;
        color: #fff;
    }
    .modal-actions { display: flex; justify-content: flex-end; gap: 10px; margin-top: 18px; }

    /* LOGIN & PENGGUNA */
    .login-screen{position:fixed;inset:0;background:linear-gradient(135deg,#0f2b46,#1e3a8a);display:flex;align-items:center;justify-content:center;z-index:5000;padding:20px;}
    .login-card{width:100%;max-width:420px;background:white;border-radius:18px;padding:32px;box-shadow:0 20px 50px rgba(0,0,0,.28);text-align:center;}
    .login-logo{width:72px;height:72px;border-radius:18px;background:#1e3a8a;color:white;display:flex;align-items:center;justify-content:center;margin:0 auto 15px;font-size:34px;}
    .login-card h1{color:#1e3a8a;margin-bottom:5px}.login-card p{color:#64748b;font-size:13px;margin-bottom:22px}.login-card label{text-align:left;display:block;margin-top:10px}.login-card input{height:44px;margin-top:5px}.login-btn{width:100%;height:44px;margin-top:15px;font-weight:700}.login-error{display:none;color:#dc2626;background:#fef2f2;border:1px solid #fecaca;padding:9px;border-radius:7px;font-size:12px;margin-top:12px}.login-help{font-size:11px;color:#94a3b8;margin-top:15px}.user-chip{display:flex;align-items:center;gap:10px}.user-chip small{color:#64748b}.logout-btn{background:#ef4444;padding:7px 12px;font-size:12px}.readonly-badge{display:none;background:#fef3c7;color:#92400e;border:1px solid #fcd34d;padding:5px 9px;border-radius:999px;font-size:11px;font-weight:700}.readonly-mode .readonly-badge{display:inline-block}.readonly-mode .edit-only{display:none!important}.readonly-mode .readonly-disabled{opacity:.55;cursor:not-allowed}.user-modal-list{max-height:240px;overflow:auto;margin-top:10px}.user-row{display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #eee;padding:9px 0;font-size:13px}.role-badge{background:#eff6ff;color:#1e3a8a;padding:3px 7px;border-radius:10px;font-size:10px;font-weight:bold}

</style>
</head>
<body>

<div id="loginScreen" class="login-screen">
  <div class="login-card">
    <div class="login-logo">🔐</div>
    <h1>APLIKASI SIMBA</h1>
    <p>Silakan masuk menggunakan username dan password</p>
    <form onsubmit="loginUser(event)">
      <label>Username</label>
      <input id="loginUsername" autocomplete="username" placeholder="Masukkan username" required>
      <label>Password</label>
      <input id="loginPassword" type="password" autocomplete="current-password" placeholder="Masukkan password" required>
      <button type="submit" class="login-btn">🔓 MASUK</button>
      <div id="loginError" class="login-error">Username atau password salah.</div>
    </form>
   </div>
</div>

<div id="userModal" class="modal">
  <div class="modal-content">
    <h3>👥 Kelola Pengguna</h3>
    <div class="form-group"><label>Username Baru</label><input id="newUsername" placeholder="contoh: guru01"></div>
    <div class="form-group"><label>Password</label><input id="newPassword" type="password" placeholder="Minimal 4 karakter"></div>
    <div class="form-group"><label>Hak Akses</label><select id="newRole"><option value="Pengguna">Pengguna (Lihat Saja)</option><option value="Admin">Admin</option></select></div>
    <button class="success" onclick="addUser()">Tambah Pengguna</button>
    <div id="userList" class="user-modal-list"></div>
    <div class="modal-actions"><button class="danger" onclick="closeUserModal()">Tutup</button></div>
  </div>
</div>

<div class="sidebar" id="appSidebar" style="display:none;">
    <h2>APLIKASI SIMBA</h2>
    <a href="#" class="active" onclick="showTab('dashboard')">📊 Dashboard</a>
    <a href="#" onclick="showTab('siswa')">👨‍🎓 Data Siswa</a>
    <a href="#" onclick="showTab('guru')">👨‍🏫 Data Guru</a>
    <a href="#" onclick="showTab('jurnal')">📝 Jurnal Guru 34JP</a>
    <a href="#" onclick="showTab('presensi')">📅 Statistik Presensi</a>
    <a href="#" onclick="showTab('absenqr')">📱 Absen QR Code</a>
    <a href="#" onclick="showTab('ibadah')">🕌 Pencatat Ibadah</a>
    <a href="#" onclick="showTab('pengumuman')">📢 Pengumuman</a>
    <a href="#" onclick="showTab('tka')">💻 Tes Ujian (TKA)</a>
</div>

<div class="main" id="appMain" style="display:none;">
    <div class="header"><h1 id="judul">Dashboard</h1><div class="user-chip"><span class="readonly-badge">👁️ MODE LIHAT SAJA</span><div><b id="currentUsername">Admin</b><br><small id="currentRole">Admin</small></div><button class="logout-btn" onclick="logoutUser()">Keluar</button></div></div>

    <!-- 1. DASHBOARD -->
    <div id="dashboard" class="tab">
        <div class="card"><h3>Aksi Cepat</h3>
            <div class="grid">
                <div class="aksi-btn btn-biru" onclick="showTab('siswa')">Data Siswa</div>
                <div class="aksi-btn btn-hijau" onclick="showTab('guru')">Data Guru</div>
                <div class="aksi-btn btn-ungu" onclick="showTab('jurnal')">Isi Jurnal</div>
                <div class="aksi-btn btn-oranye" onclick="showTab('tka')">Ujian TKA</div>
                <div class="aksi-btn btn-navy" onclick="showTab('pengumuman')">Buat Pengumuman</div>
                <div id="manageUserAction" class="aksi-btn btn-navy" onclick="openUserModal()">Kelola Pengguna</div>
            </div>
        </div>
        <div class="card"><h3>Statistik Sekolah</h3>
            <div class="grid">
                <div><div class="stat" id="totalSiswa">0</div>Total Siswa</div>
                <div><div class="stat" id="totalGuru">0</div>Total Guru</div>
                <div><div class="stat" id="totalJurnal">0</div>Jurnal Bulan Ini</div>
                <div><div class="stat" id="totalPresensi">0</div>Presensi Hari Ini</div>
            </div>
        </div>
    </div>

    <!-- 2. DATA SISWA DAPODIK -->
    <div id="siswa" class="tab" style="display:none;">
        <div class="card"><h3>Tambah / Edit Data Siswa - Format Dapodik</h3>
            <div class="grid-3">
                <div><label>NISN</label><input id="nisn"></div><div><label>NIK</label><input id="nik"></div><div><label>Nama Lengkap</label><input id="namaSiswa"></div>
                <div><label>JK</label><select id="jk"><option>Laki-laki</option><option>Perempuan</option></select></div>
                <div><label>Tempat Lahir</label><input id="tmpLahir"></div><div><label>Tgl Lahir</label><input id="tglLahir" type="date"></div>
                <div><label>Agama</label><select id="agama"><option>Islam</option><option>Kristen</option><option>Katolik</option><option>Hindu</option><option>Budha</option></select></div>
                <div><label>Kelas</label><input id="kelasSiswa" placeholder="1A"></div><div><label>Alamat</label><input id="alamat"></div>
                <div><label>Nama Ayah</label><input id="namaAyah"></div><div><label>Nama Ibu</label><input id="namaIbu"></div><div><label>No HP Ortu</label><input id="noHp"></div>
            </div>
            <button class="success" onclick="tambahSiswa()">Simpan Data</button><button class="danger" onclick="resetFormSiswa()">Reset</button>
        </div>
        <div class="card"><h3>Daftar Siswa</h3>
            <div class="filter-bar">
    <select id="filterKelas" onchange="filterSiswaPerKelas()"><option value="semua">Semua Kelas</option></select>
    <input id="cariSiswa" placeholder="Cari Nama/NISN" onkeyup="filterSiswaPerKelas()">
    <button onclick="downloadTemplateSiswa()">Template Excel</button>
    <button class="success" onclick="document.getElementById('importSiswaFile').click()">Import Excel</button>
    <input id="importSiswaFile" type="file" accept=".xlsx,.xls,.csv" style="display:none" onchange="importSiswaExcel(event)">
    <button onclick="exportSiswaExcel()">Export Excel</button>
</div>
            <div id="panelDaftarPerKelas" style="margin:12px 0;">
                <div style="font-weight:700;margin-bottom:8px;">🏫 Daftar Siswa Per Kelas</div>
                <div id="tombolDaftarKelas" class="filter-bar"></div>
                <div id="infoDaftarSiswaKelas" style="padding:10px 12px;background:#eff6ff;border-left:4px solid #2563eb;border-radius:6px;color:#1e3a8a;font-size:14px;">Menampilkan semua siswa.</div>
            </div>
            <div style="overflow-x:auto;"><table id="tabelSiswa"></table></div>
        </div>
    </div>

    <!-- 3. DATA GURU DAPODIK -->
    <div id="guru" class="tab" style="display:none;">
        <div class="card"><h3>Tambah / Edit Data Guru - Format Dapodik</h3>
            <div class="grid-3">
                <div><label>NUPTK</label><input id="nuptk"></div><div><label>NIP</label><input id="nip"></div><div><label>NIK</label><input id="nikGuru"></div>
                <div><label>Nama Lengkap</label><input id="namaGuru"></div><div><label>JK</label><select id="jkGuru"><option>Laki-laki</option><option>Perempuan</option></select></div><div><label>TTL</label><input id="ttlGuru"></div>
                <div><label>Status</label><select id="statusGuru"><option>PNS</option><option>PPPK</option><option>GTT</option><option>PTT</option></select></div>
                <div><label>Golongan</label><input id="golongan"></div><div><label>Jabatan</label><input id="jabatan"></div>
                <div><label>Mapel</label><input id="mapelGuru"></div><div><label>Pendidikan</label><select id="pendidikan"><option>S1</option><option>S2</option><option>S3</option></select></div><div><label>Sertifikasi</label><select id="sertifikasi"><option>Sudah</option><option>Belum</option></select></div>
            </div>
            <button class="success" onclick="tambahGuru()">Simpan Guru</button><button class="danger" onclick="resetFormGuru()">Reset</button>
        </div>
        <div class="card"><h3>Daftar Guru</h3>
            <div class="filter-bar">
    <input id="cariGuru" placeholder="Cari Nama/NUPTK" onkeyup="renderAll()">
    <button onclick="downloadTemplateGuru()">Template Excel</button>
    <button class="success" onclick="document.getElementById('importGuruFile').click()">Import Excel</button>
    <input id="importGuruFile" type="file" accept=".xlsx,.xls,.csv" style="display:none" onchange="importGuruExcel(event)">
    <button onclick="exportGuruExcel()">Export Excel</button>
</div>
            <div style="overflow-x:auto;"><table id="tabelGuru"></table></div>
        </div>
    </div>

    <!-- 4. JURNAL GURU 34JP SIMPATIK -->
    <div id="jurnal" class="tab" style="display:none;">
        <div class="card"><h3>📝 Isi Jurnal Mengajar 34JP</h3>
            <div class="grid-3">
                <div><label>Tanggal</label><input id="tglJurnal" type="date"></div><div><label>Nama Guru</label><select id="jurnalGuru" onchange="autoMapel()"></select></div><div><label>Mapel</label><input id="jurnalMapel" readonly></div>
                <div><label>Kelas</label><input id="jurnalKelas"></div><div><label>Jam ke-</label><input id="jurnalJam"></div><div><label>Materi Pokok</label><input id="jurnalMateri"></div>
                <div><label>Tujuan Pembelajaran</label><textarea id="jurnalTujuan" rows="2"></textarea></div><div><label>Metode</label><select id="jurnalMetode"><option>Ceramah</option><option>Diskusi</option><option>PBL</option><option>PjBL</option></select></div><div><label>Media</label><input id="jurnalMedia"></div>
                <div><label>Upload Bukti Foto</label><input id="jurnalFoto" type="file" accept="image/*"></div>
            </div>
            <button class="success" onclick="tambahJurnal()">Simpan Jurnal</button>
        </div>
        <div class="card"><h3>📊 Rekap Jurnal Guru</h3>
            <div class="filter-bar"><select id="filterBulanJurnal" onchange="renderAll()"><option value="">Semua Bulan</option><option value="8">Agustus</option></select><select id="filterGuruJurnal" onchange="renderAll()"><option value="">Semua Guru</option></select><button onclick="exportJurnalExcel()">Export Excel</button></div>
            <div style="overflow-x:auto;"><table id="tabelJurnal"></table></div>
        </div>
    </div>

    <!-- 5. STATISTIK PRESENSI SIMPATIK -->
    <div id="presensi" class="tab" style="display:none;">
        <div class="card"><h3>📅 Input Presensi Guru</h3>
            <div class="grid-3"><div><label>Tanggal</label><input id="tglPresensi" type="date"></div><div><label>Nama Guru</label><select id="presGuru"></select></div><div><label>Status</label><select id="presStatus"><option>Hadir</option><option>Sakit</option><option>Izin</option><option>Alpha</option><option>Tugas</option></select></div></div>
            <button class="success" onclick="tambahPresensi()">Simpan Presensi</button>
        </div>
        <div class="card"><h3>📊 Statistik Presensi</h3>
            <div class="filter-bar"><select id="filterBulanPres" onchange="renderAll()"><option value="8">Agustus 2026</option></select></div>
            <div class="grafik" id="grafikPresensi"></div><h4 style="margin-top:15px;">Rekap per Guru</h4><table id="tabelPresensi"></table>
        </div>
    </div>

    <!-- 6. ABSEN QR CODE -->
    <div id="absenqr" class="tab" style="display:none;">
        <div class="card"><h3>📱 Absen QR Code</h3>
            <p style="margin:8px 0 15px;color:#666;font-size:13px;">Kelola kelas, buat QR siswa, scan QR untuk absensi, dan lihat rekap kehadiran.</p>
            <div class="filter-bar">
                <button class="success" onclick="showQRSubTab('qrkelas')">🏫 Data Kelas</button>
                <button onclick="showQRSubTab('qrsiswa')">👨‍🎓 Data Siswa</button>
                <button class="warning" onclick="showQRSubTab('qrscan')">📷 Scan QR Code</button>
                <button onclick="showQRSubTab('qrrekap')">📊 Rekap</button>
            </div>
        </div>

        <div id="qrkelas" class="qr-subtab">
            <div class="card"><h3>🏫 Data Kelas</h3>
                <div class="grid-3"><div><label>Nama Kelas</label><input id="qrNamaKelas" placeholder="Contoh: 5A"></div><div><label>Wali Kelas</label><input id="qrWaliKelas" placeholder="Nama wali kelas"></div><div style="display:flex;align-items:end;"><button class="success" onclick="tambahQRKelas()">Simpan Kelas</button></div></div>
                <div style="overflow-x:auto;"><table id="tabelQRKelas"></table></div>
            </div>
        </div>

        <div id="qrsiswa" class="qr-subtab" style="display:none;">
            <div class="card"><h3>👨‍🎓 Daftar Siswa & QR Code</h3>
                <div class="filter-bar">
                    <select id="qrFilterKelas" onchange="renderQR()"><option value="semua">Semua Kelas</option></select>
                    <input id="qrCariSiswa" placeholder="Cari nama/NISN" onkeyup="renderQR()">
                    <button onclick="pilihSemuaKelasQR()">Semua Kelas</button>
                    <button class="success" onclick="cetakQRKelasTerpilih()">🖨️ Cetak QR Kelas</button>
                </div>
                <div id="qrKelasButtons" style="display:flex;flex-wrap:wrap;gap:8px;margin:10px 0 15px;"></div>
                <div id="qrSiswaInfo" style="margin:8px 0;color:#666;font-size:13px;"></div>
                <div style="overflow-x:auto;"><table id="tabelQRSiswa"></table></div>
            </div>
        </div>

        <div id="qrscan" class="qr-subtab" style="display:none;">
            <div class="card"><h3>📷 Scan QR Code Siswa</h3>
                <div class="grid-3"><div><label>Tanggal</label><input id="qrTanggal" type="date"></div><div><label>Kelas</label><select id="qrScanKelas"></select></div><div><label>Status</label><select id="qrScanStatus"><option>Hadir</option><option>Terlambat</option></select></div></div>
                <div class="qr-box"><div id="qrReader"></div><div class="scan-status" id="qrScanStatusText">Kamera siap digunakan. Izinkan akses kamera untuk mulai scan.</div><button class="success" onclick="startQRScanner()">▶ Mulai Scan</button><button class="danger" onclick="stopQRScanner()">■ Hentikan</button></div>
                <div style="margin-top:15px;"><label>Input kode QR manual (opsional)</label><div class="filter-bar"><input id="qrManualCode" placeholder="Masukkan kode QR siswa"><button onclick="prosesQRManual()">Proses</button></div></div>
            </div>
        </div>

        <div id="qrrekap" class="qr-subtab" style="display:none;">
            <div class="card"><h3>📊 Rekap Absensi QR Code</h3>
                <div class="filter-bar"><input id="qrRekapTanggal" type="date" onchange="renderQR()"><select id="qrRekapKelas" onchange="renderQR()"><option value="semua">Semua Kelas</option></select><button onclick="exportQRRekap()">Export CSV</button></div>
                <div class="grid"><div><div class="stat" id="qrTotalHadir">0</div>Hadir</div><div><div class="stat" id="qrTotalTerlambat">0</div>Terlambat</div><div><div class="stat" id="qrTotalBelum">0</div>Belum Absen</div></div>
                <div style="overflow-x:auto;margin-top:15px;"><table id="tabelQRRekap"></table></div>
            </div>
        </div>
    </div>

    <!-- 6. PENCAT IBADAH SIMPATIK -->
    <div id="ibadah" class="tab" style="display:none;">
        <div class="card"><h3>🕌 Pencatat Ibadah Siswa</h3>
            <div class="grid-3"><div><label>Tanggal</label><input id="tglIbadah" type="date"></div><div><label>Pilih Kelas</label><select id="kelasIbadah" onchange="loadSiswaIbadah()"></select></div><div><label>Jenis Ibadah</label><select id="jenisIbadah"><option>Sholat Dzuhur</option><option>Sholat Ashar</option><option>Dhuha</option><option>Mengaji</option></select></div></div>
            <div id="listSiswaIbadah"></div><button class="success" onclick="simpanIbadah()">Simpan Semua</button>
        </div>
        <div class="card"><h3>⚠️ Rekap Siswa Yang Bolos Ibadah</h3><table id="tabelIbadah"></table></div>
    </div>

    <!-- 7. PENGUMUMAN SIMPATIK -->
    <div id="pengumuman" class="tab" style="display:none;">
        <div class="card"><h3>📢 Buat Pengumuman</h3>
            <input id="judulUmum" placeholder="Judul Pengumuman"><textarea id="isiUmum" placeholder="Isi Pengumuman"></textarea>
            <div class="grid-3"><div><label>Target</label><select id="targetUmum"><option>Semua</option><option>Guru</option><option>Siswa</option></select></div><div><label>Tgl Mulai</label><input id="tglMulai" type="date"></div><div><label>Tgl Akhir</label><input id="tglAkhir" type="date"></div></div>
            <button class="success" onclick="tambahPengumuman()">Kirim Pengumuman</button>
        </div>
        <div class="card"><h3>Daftar Pengumuman Aktif</h3><div id="listPengumuman"></div></div>
    </div>

    <!-- 8. TES KEMAMPUAN AKADEMIK (TKA) -->
    <div id="tka" class="tab" style="display:none;">
        <div class="tka-container" id="tkaApp">
            <!-- Header TKA -->
            <header class="tka-header">
                <div class="tka-header-tools">
                    <button class="btn-tool" onclick="toggleFullscreen()">⛶ Fullscreen</button>
                    <button class="btn-tool" onclick="openSettings()">⚙ Pengaturan</button>
                </div>
                <h1 id="text-title">TES KEMAMPUAN AKADEMIK (TKA)</h1>
                <h2 id="text-school">SD AN NAMIROH PEKANBARU</h2>
                <h3 id="text-year">TAHUN 2026</h3>
            </header>

            <!-- Content Grid TKA -->
            <main class="tka-content-grid">
                <!-- Left Card: Token -->
                <section class="tka-card">
                    <div class="tka-card-title">Kode Token Ujian</div>
                    <input type="text" id="tokenInput" class="tka-token-input" placeholder="Ketik Token..." maxlength="6" oninput="updateTokenDisplay()">
                    <div id="tokenDisplay" class="tka-token-display">------</div>
                </section>

                <!-- Right Card: Timer & Exam Controls -->
                <section class="tka-card">
                    <div id="text-date" class="tka-date-display">Senin, 20 April 2026</div>
                    
                    <div class="tka-info-row">
                        <div class="tka-info-box">
                            <div class="label">Gelombang</div>
                            <div id="text-gelombang" class="value">1</div>
                        </div>
                        <div class="tka-info-box">
                            <div class="label">Sesi</div>
                            <div id="text-sesi" class="value">3</div>
                        </div>
                    </div>

                    <div class="tka-timer-label">Sisa Waktu Pelaksanaan</div>
                    <div id="timerDisplay" class="tka-timer-display">01:45:00</div>

                    <div class="tka-action-buttons">
                        <button class="btn-action btn-mulai" onclick="startTimer()">Mulai</button>
                        <button class="btn-action btn-pause" onclick="pauseTimer()">Pause</button>
                        <button class="btn-action btn-reset" onclick="resetTimer()">Reset</button>
                    </div>
                </section>
            </main>
        </div>
    </div>

</div>

<!-- Modal Settings TKA -->
<div class="modal" id="settingsModal">
    <div class="modal-content">
        <h3>Pengaturan Ujian TKA</h3>
        <div class="form-group">
            <label>Judul Ujian</label>
            <input type="text" id="inputTitle" value="TES KEMAMPUAN AKADEMIK (TKA)">
        </div>
        <div class="form-group">
            <label>Nama Sekolah</label>
            <input type="text" id="inputSchool" value="SD AN NAMIROH PEKANBARU">
        </div>
        <div class="form-group">
            <label>Tahun</label>
            <input type="text" id="inputYear" value="TAHUN 2026">
        </div>
        <div class="form-group">
            <label>Tanggal Pelaksanaan</label>
            <input type="text" id="inputDate" value="Senin, 20 April 2026">
        </div>
        <div class="form-group">
            <label>Gelombang</label>
            <input type="text" id="inputGelombang" value="1">
        </div>
        <div class="form-group">
            <label>Sesi</label>
            <input type="text" id="inputSesi" value="3">
        </div>
        <div class="form-group">
            <label>Durasi Ujian (Menit)</label>
            <input type="number" id="inputDuration" value="105">
        </div>
        <div class="modal-actions">
            <button class="danger" onclick="closeSettings()">Batal</button>
            <button class="success" onclick="saveSettings()">Simpan</button>
        </div>
    </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
<script src="https://unpkg.com/html5-qrcode" type="text/javascript"></script>
<script>
let data = JSON.parse(localStorage.getItem('simpatik')) || {siswa:[], guru:[], jurnal:[], presensi:[], ibadah:[], pengumuman:[], qrKelas:[], qrAbsensi:[]};
data.qrKelas = data.qrKelas || []; data.qrAbsensi = data.qrAbsensi || [];
pastikanIdQR();
let qrScanner = null;

// SISTEM LOGIN SIMBA
function getUsers(){
    let users=JSON.parse(localStorage.getItem('simba_users')||'null');
    if(!Array.isArray(users)||!users.length){
        users=[{username:'admin',password:'admin123',role:'Admin'}];
        localStorage.setItem('simba_users',JSON.stringify(users));
    }
    return users;
}
function initLogin(){
    getUsers();
    const session=JSON.parse(sessionStorage.getItem('simba_session')||'null');
    if(session) showLoggedIn(session);
    else showLoggedOut();
}
function loginUser(e){
    e.preventDefault();
    const u=document.getElementById('loginUsername').value.trim();
    const p=document.getElementById('loginPassword').value;
    const user=getUsers().find(x=>x.username.toLowerCase()===u.toLowerCase() && x.password===p);
    const err=document.getElementById('loginError');
    if(!user){err.style.display='block';return;}
    err.style.display='none';
    const session={username:user.username,role:user.role};
    sessionStorage.setItem('simba_session',JSON.stringify(session));
    showLoggedIn(session);
    document.getElementById('loginPassword').value='';
}
function getSession(){ return JSON.parse(sessionStorage.getItem('simba_session')||'null'); }
function isAdmin(){ const s=getSession(); return !!s && s.role==='Admin'; }
function requireAdmin(){ if(!isAdmin()){ alert('Akses ditolak. Akun Pengguna hanya dapat melihat data. Silakan login sebagai Admin untuk melakukan perubahan.'); return false; } return true; }
function canManageTKA(){ const s=getSession(); return !!s && (s.role==='Admin' || s.role==='Pengguna'); }
function requireTKA(){ if(!canManageTKA()){ alert('Silakan login terlebih dahulu.'); return false; } return true; }
function applyPermissions(){
    const main=document.getElementById('appMain');
    if(!main) return;
    const ro=!isAdmin();
    main.classList.toggle('readonly-mode',ro);
    const mutating=['tambahSiswa','hapusSiswa','tambahGuru','hapusGuru','tambahJurnal','validasiJurnal','tambahPresensi','simpanIbadah','tambahPengumuman','tambahQRKelas','hapusQRKelas','startQRScanner','prosesQRManual','importSiswaExcel','importGuruExcel','addUser','deleteUser'];
    // Pengguna (Lihat Saja) tetap memiliki hak penuh untuk mengatur menu TKA.
    const tkaActionNames=['openSettings','saveSettings','startTimer','pauseTimer','resetTimer'];
    main.querySelectorAll('button,[onclick]').forEach(el=>{
        const oc=el.getAttribute('onclick')||'';
        const isMut=mutating.some(fn=>oc.includes(fn));
        const isTkaAction=tkaActionNames.some(fn=>oc.includes(fn));
        if(ro && isMut && !isTkaAction){ el.classList.add('edit-only'); }
    });
    // Semua input data dibuat tidak aktif pada akun Pengguna, tetapi pencarian/filter tetap bisa digunakan.
    const viewIds=['cariSiswa','cariGuru','filterKelas','filterBulanJurnal','filterGuruJurnal','filterBulanPres','qrFilterKelas','qrCariSiswa','qrScanKelas','qrRekapTanggal','qrRekapKelas'];
    const tkaEditableIds=['tokenInput'];
    main.querySelectorAll('input,select,textarea').forEach(el=>{
        if(viewIds.includes(el.id) || tkaEditableIds.includes(el.id) || el.type==='file') return;
        if(ro) el.disabled=true; else el.disabled=false;
    });
    // Sembunyikan tombol edit/hapus pada tabel dan kontrol yang jelas bersifat perubahan.
    if(ro){
        main.querySelectorAll('table button').forEach(b=>{
            const txt=(b.innerText||'').toLowerCase();
            if(/edit|hapus|setuju|tolak|proses|mulai scan|simpan|reset/.test(txt)) b.classList.add('edit-only');
        });
    }
}

function showLoggedIn(session){
    document.getElementById('loginScreen').style.display='none';
    document.getElementById('appSidebar').style.display='block';
    document.getElementById('appMain').style.display='block';
    document.getElementById('currentUsername').innerText=session.username;
    document.getElementById('currentRole').innerText=session.role;
    document.getElementById('manageUserAction').style.display=session.role==='Admin'?'block':'none';
    applyPermissions();
    renderAll();
}
function showLoggedOut(){
    document.getElementById('loginScreen').style.display='flex';
    document.getElementById('appSidebar').style.display='none';
    document.getElementById('appMain').style.display='none';
    setTimeout(()=>document.getElementById('loginUsername').focus(),100);
}
function logoutUser(){
    if(confirm('Yakin ingin keluar dari aplikasi?')){sessionStorage.removeItem('simba_session');closeUserModal();showLoggedOut();}
}
function openUserModal(){
    const session=JSON.parse(sessionStorage.getItem('simba_session')||'null');
    if(!session || session.role!=='Admin'){alert('Hanya Admin yang dapat mengelola pengguna.');return;}
    renderUserList();document.getElementById('userModal').style.display='flex';
}
function closeUserModal(){document.getElementById('userModal').style.display='none';}
function addUser(){ if(!requireAdmin()) return;
    const username=document.getElementById('newUsername').value.trim();
    const password=document.getElementById('newPassword').value;
    const role=document.getElementById('newRole').value;
    if(username.length<3){alert('Username minimal 3 karakter.');return;}
    if(password.length<4){alert('Password minimal 4 karakter.');return;}
    let users=getUsers();
    if(users.some(u=>u.username.toLowerCase()===username.toLowerCase())){alert('Username sudah digunakan.');return;}
    users.push({username,password,role});localStorage.setItem('simba_users',JSON.stringify(users));
    document.getElementById('newUsername').value='';document.getElementById('newPassword').value='';
    renderUserList();alert('Pengguna berhasil ditambahkan.');
}
function deleteUser(username){ if(!requireAdmin()) return;
    let users=getUsers();
    if(username==='admin'){alert('Akun admin utama tidak dapat dihapus.');return;}
    if(confirm('Hapus pengguna '+username+'?')){users=users.filter(u=>u.username!==username);localStorage.setItem('simba_users',JSON.stringify(users));renderUserList();}
}
function renderUserList(){
    const users=getUsers();
    document.getElementById('userList').innerHTML='<b>Daftar Pengguna</b>'+users.map(u=>`<div class="user-row"><span><b>${u.username}</b> <span class="role-badge">${u.role}</span></span>${u.username!=='admin'?`<button class="danger" style="padding:5px 9px" onclick="deleteUser('${u.username.replace(/'/g,"\\'")}')">Hapus</button>`:'<small>Utama</small>'}</div>`).join('');
}

let editIndexSiswa = -1; let editIndexGuru = -1;

function showTab(id){
    document.querySelectorAll('.tab').forEach(t=>t.style.display='none');
    document.getElementById(id).style.display='block';
    document.querySelectorAll('.sidebar a').forEach(a=>a.classList.remove('active'));
    
    // Aktifkan link sidebar yang diklik
    if(event && event.target && event.target.tagName === 'A') {
        event.target.classList.add('active');
        document.getElementById('judul').innerText = event.target.innerText;
    } else {
        // Fallback jika dipanggil via fungsi eksternal
        let links = Array.from(document.querySelectorAll('.sidebar a'));
        let targetLink = links.find(a => a.getAttribute('onclick') && a.getAttribute('onclick').includes(id));
        if(targetLink) {
            targetLink.classList.add('active');
            document.getElementById('judul').innerText = targetLink.innerText;
        }
    }
    renderAll();
}

function save(){ localStorage.setItem('simpatik', JSON.stringify(data)); renderAll(); }

// SISWA DAPODIK
function tambahSiswa(){ if(!requireAdmin()) return; 
    let s={
        nisn: nisn.value, 
        nik: nik.value, 
        nama: namaSiswa.value, 
        jk: jk.value, 
        tmpLahir: tmpLahir.value, 
        tglLahir: tglLahir.value, 
        agama: agama.value, 
        kelas: kelasSiswa.value.toUpperCase(), 
        alamat: alamat.value, 
        ayah: namaAyah.value, 
        ibu: namaIbu.value, 
        noHp: noHp.value
    };
    if(editIndexSiswa>=0){
        data.siswa[editIndexSiswa]=s; 
        editIndexSiswa=-1;
    } else {
        data.siswa.push(s);
    }
    data.siswa.sort((a,b)=>a.nama.localeCompare(b.nama)); 
    resetFormSiswa(); 
    save();
}

function resetFormSiswa(){ 
    document.querySelectorAll('#siswa input').forEach(i=>i.value=''); 
    editIndexSiswa=-1; 
}

function editSiswa(i){ if(!requireAdmin()) return;
    let s = data.siswa[i]; 
    if(!s) return;

    nisn.value = s.nisn || '';
    nik.value = s.nik || '';
    namaSiswa.value = s.nama || '';
    jk.value = s.jk || 'Laki-laki';
    tmpLahir.value = s.tmpLahir || '';
    tglLahir.value = s.tglLahir || '';
    agama.value = s.agama || 'Islam';
    kelasSiswa.value = s.kelas || '';
    alamat.value = s.alamat || '';
    namaAyah.value = s.ayah || '';
    namaIbu.value = s.ibu || '';
    noHp.value = s.noHp || '';

    editIndexSiswa = i; 
    window.scrollTo({ top: 0, behavior: 'smooth' });
}

function hapusSiswa(i){ if(!requireAdmin()) return; if(confirm('Hapus data siswa ini?')){data.siswa.splice(i,1); save();} }

// GURU DAPODIK
function tambahGuru(){ if(!requireAdmin()) return; let g={nuptk:nuptk.value, nip:nip.value, nik:nikGuru.value, nama:namaGuru.value, jk:jkGuru.value, ttl:ttlGuru.value, status:statusGuru.value, gol:golongan.value, jabatan:jabatan.value, mapel:mapelGuru.value, pendidikan:pendidikan.value, sertifikasi:sertifikasi.value};
    if(editIndexGuru>=0){data.guru[editIndexGuru]=g; editIndexGuru=-1;} else{data.guru.push(g);}
    data.guru.sort((a,b)=>a.nama.localeCompare(b.nama)); resetFormGuru(); save();
}
function resetFormGuru(){ document.querySelectorAll('#guru input, #guru select').forEach(i=>i.value=''); editIndexGuru=-1; }
function editGuru(i){ if(!requireAdmin()) return;
    let g=data.guru[i]; 
    nuptk.value=g.nuptk; nip.value=g.nip; nikGuru.value=g.nik; namaGuru.value=g.nama; jkGuru.value=g.jk; ttlGuru.value=g.ttl; statusGuru.value=g.status; golongan.value=g.gol; jabatan.value=g.jabatan; mapelGuru.value=g.mapel; pendidikan.value=g.pendidikan; sertifikasi.value=g.sertifikasi; 
    editIndexGuru=i; 
    window.scrollTo({ top: 0, behavior: 'smooth' });
}
function hapusGuru(i){ if(!requireAdmin()) return; if(confirm('Hapus data guru ini?')){data.guru.splice(i,1); save();} }

// JURNAL SIMPATIK
function autoMapel(){ let guru=data.guru.find(g=>g.nama==jurnalGuru.value); if(guru) jurnalMapel.value=guru.mapel; }
async function tambahJurnal(){ if(!requireAdmin()) return; let foto=''; if(jurnalFoto.files[0]) foto=await new Promise(r=>{let rd=new FileReader(); rd.onload=e=>r(e.target.result); rd.readAsDataURL(jurnalFoto.files[0])});
    data.jurnal.push({tgl:tglJurnal.value, guru:jurnalGuru.value, mapel:jurnalMapel.value, kelas:jurnalKelas.value, jam:jurnalJam.value, materi:jurnalMateri.value, tujuan:jurnalTujuan.value, metode:jurnalMetode.value, media:jurnalMedia.value, foto:foto, status:'Menunggu Validasi'});
    document.querySelectorAll('#jurnal input[type=text], #jurnal textarea').forEach(i=>i.value=''); jurnalFoto.value=''; save();
}
function validasiJurnal(i,status){ if(!requireAdmin()) return; data.jurnal[i].status=status; save(); }

// PRESENSI SIMPATIK
function tambahPresensi(){ if(!requireAdmin()) return; data.presensi.push({tgl:tglPresensi.value, guru:presGuru.value, status:presStatus.value}); save(); }

// IBADAH SIMPATIK
function loadSiswaIbadah(){ let kelas=kelasIbadah.value; let siswaKelas=data.siswa.filter(s=>s.kelas==kelas).sort((a,b)=>a.nama.localeCompare(b.nama));
    listSiswaIbadah.innerHTML=siswaKelas.map(s=>`<div class="checklist">${s.nama}<select id="ibad_${s.nama}"><option>Ikut</option><option>Tidak Ikut</option></select></div>`).join('');
}
function simpanIbadah(){ if(!requireAdmin()) return; data.siswa.filter(s=>s.kelas==kelasIbadah.value).forEach(s=>{data.ibadah.push({tgl:tglIbadah.value, kelas:kelasIbadah.value, jenis:jenisIbadah.value, nama:s.nama, status:document.getElementById('ibad_'+s.nama).value});}); alert('Tersimpan'); save(); }

// PENGUMUMAN SIMPATIK
function tambahPengumuman(){ if(!requireAdmin()) return; data.pengumuman.push({judul:judulUmum.value, isi:isiUmum.value, target:targetUmum.value, mulai:tglMulai.value, akhir:tglAkhir.value}); save(); }

// DAFTAR SISWA PER KELAS
function getDaftarKelasSiswa(){
    return [...new Set(data.siswa.map(s=>(s.kelas||'').trim().toUpperCase()).filter(Boolean))]
      .sort((a,b)=>a.localeCompare(b,undefined,{numeric:true,sensitivity:'base'}));
}
function filterSiswaPerKelas(){ renderDaftarSiswaPerKelas(); }
function pilihKelasSiswa(kelas){
    const el=document.getElementById('filterKelas');
    if(el) el.value=kelas||'semua';
    renderDaftarSiswaPerKelas();
}
function renderDaftarSiswaPerKelas(){
    const el=document.getElementById('filterKelas');
    const previous=el?.value||'semua';
    const classes=getDaftarKelasSiswa();
    if(el){
        el.innerHTML='<option value="semua">Semua Kelas</option>'+
          classes.map(k=>`<option value="${escapeHtml(k)}">${escapeHtml(k)}</option>`).join('');
        el.value=classes.includes(previous)?previous:'semua';
    }
    const buttons=document.getElementById('tombolDaftarKelas');
    if(buttons){
        buttons.innerHTML=`<button class="${(el?.value||'semua')==='semua'?'success':''}" onclick="pilihKelasSiswa('semua')">Semua (${data.siswa.length})</button>`+
          classes.map(k=>{
            const n=data.siswa.filter(s=>(s.kelas||'').trim().toUpperCase()===k).length;
            return `<button class="${el?.value===k?'success':''}" onclick="pilihKelasSiswa('${escapeJs(k)}')">${escapeHtml(k)} (${n})</button>`;
          }).join('');
    }
    let list=data.siswa.slice();
    const kelas=el?.value||'semua';
    if(kelas!=='semua') list=list.filter(s=>(s.kelas||'').trim().toUpperCase()===kelas);
    const q=(document.getElementById('cariSiswa')?.value||'').trim().toLowerCase();
    if(q) list=list.filter(s=>(s.nama||'').toLowerCase().includes(q)||String(s.nisn||'').toLowerCase().includes(q));
    list.sort((a,b)=>(a.nama||'').localeCompare(b.nama||''));
    const info=document.getElementById('infoDaftarSiswaKelas');
    if(info){
        const total=kelas==='semua'?data.siswa.length:data.siswa.filter(s=>(s.kelas||'').trim().toUpperCase()===kelas).length;
        info.innerHTML=kelas==='semua'
          ? `📋 Menampilkan <b>${list.length}</b> dari <b>${data.siswa.length}</b> siswa (semua kelas).`
          : `🏫 Kelas <b>${escapeHtml(kelas)}</b>: <b>${total}</b> siswa. Menampilkan <b>${list.length}</b>${q?' sesuai pencarian':''}.`;
    }
    const table=document.getElementById('tabelSiswa');
    if(!table)return;
    const session=getSession();
    const readOnly=session && session.role!=='Admin';
    table.innerHTML='<tr><th>No</th><th>NISN</th><th>Nama</th><th>Kelas</th><th>JK</th><th>Aksi</th></tr>'+
      list.map((s,i)=>{
        const ix=data.siswa.indexOf(s);
        const action=readOnly?'—':`<button onclick="editSiswa(${ix})">Edit</button><button class="danger" onclick="hapusSiswa(${ix})">Hapus</button>`;
        return `<tr><td>${i+1}</td><td>${escapeHtml(s.nisn||'-')}</td><td>${escapeHtml(s.nama||'-')}</td><td>${escapeHtml(s.kelas||'-')}</td><td>${escapeHtml(s.jk||'-')}</td><td>${action}</td></tr>`;
      }).join('');
}
function escapeHtml(v){
    return String(v??'').replace(/[&<>"']/g,m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]));
}
function escapeJs(v){ return String(v??'').replace(/\\/g,'\\\\').replace(/'/g,"\\'"); }

// RENDER SEMUA
function renderAll(){
    totalSiswa.innerText=data.siswa.length; totalGuru.innerText=data.guru.length; totalJurnal.innerText=data.jurnal.length;
    totalPresensi.innerText=data.presensi.filter(p=>p.tgl==new Date().toISOString().split('T')[0]).length;

    // Render Siswa
    renderDaftarSiswaPerKelas();

    // Render Guru
    let gFilter=data.guru; if(cariGuru.value!='')gFilter=gFilter.filter(g=>g.nama.toLowerCase().includes(cariGuru.value.toLowerCase()));
    tabelGuru.innerHTML=`<tr><th>No</th><th>NUPTK</th><th>Nama</th><th>Status</th><th>Mapel</th><th>Aksi</th></tr>`+gFilter.map(g=>`<tr><td>${gFilter.indexOf(g)+1}</td><td>${g.nuptk}</td><td>${g.nama}</td><td>${g.status}</td><td>${g.mapel}</td><td><button onclick="editGuru(${data.guru.indexOf(g)})">Edit</button><button class="danger" onclick="hapusGuru(${data.guru.indexOf(g)})">Hapus</button></td></tr>`).join('');

    // Render Jurnal
    jurnalGuru.innerHTML='<option value="">Pilih Guru</option>'+data.guru.map(g=>`<option>${g.nama}</option>`).join('');
    filterGuruJurnal.innerHTML='<option value="">Semua Guru</option>'+data.guru.map(g=>`<option>${g.nama}</option>`).join('');
    let jFilter=data.jurnal; if(filterBulanJurnal.value!='')jFilter=jFilter.filter(j=>new Date(j.tgl).getMonth()+1==filterBulanJurnal.value);
    if(filterGuruJurnal.value!='')jFilter=jFilter.filter(j=>j.guru==filterGuruJurnal.value);
    tabelJurnal.innerHTML=`<tr><th>Tgl</th><th>Guru</th><th>Kelas</th><th>Materi</th><th>Bukti</th><th>Status</th><th>Aksi</th></tr>`+jFilter.map(j=>`<tr><td>${j.tgl}</td><td>${j.guru}</td><td>${j.kelas}</td><td>${j.materi}</td><td>${j.foto?`<img src="${j.foto}" class="bukti">`:'-'}</td><td><span class="badge ${j.status=='Disetujui'?'badge-sukses':j.status=='Ditolak'?'badge-tolak':'badge-proses'}">${j.status}</span></td><td><button class="success" onclick="validasiJurnal(${data.jurnal.indexOf(j)},'Disetujui')">Setuju</button><button class="danger" onclick="validasiJurnal(${data.jurnal.indexOf(j)},'Ditolak')">Tolak</button></td></tr>`).join('');

    // Render Presensi
    presGuru.innerHTML=data.guru.map(g=>`<option>${g.nama}</option>`).join('');
    let pFilter=data.presensi.filter(p=>new Date(p.tgl).getMonth()+1==filterBulanPres.value);
    let rekap={Hadir:0,Sakit:0,Izin:0,Alpha:0,Tugas:0}; pFilter.forEach(p=>rekap[p.status]++);
    grafikPresensi.innerHTML=Object.keys(rekap).map(k=>`<div class="bar" style="height:${rekap[k]*20+20}px">${rekap[k]}<br>${k}</div>`).join('');
    tabelPresensi.innerHTML=`<tr><th>Nama Guru</th><th>Hadir</th><th>Sakit</th><th>Izin</th><th>Alpha</th></tr>`+data.guru.map(g=>{let gp=pFilter.filter(p=>p.guru==g.nama); return `<tr><td>${g.nama}</td><td>${gp.filter(x=>x.status=='Hadir').length}</td><td>${gp.filter(x=>x.status=='Sakit').length}</td><td>${gp.filter(x=>x.status=='Izin').length}</td><td>${gp.filter(x=>x.status=='Alpha').length}</td></tr>`}).join('');

    // Render Ibadah
    kelasIbadah.innerHTML='<option value="">Pilih Kelas</option>'+kelasList.map(k=>`<option>${k}</option>`).join('');
    tabelIbadah.innerHTML=`<tr><th>Tgl</th><th>Kelas</th><th>Nama</th><th>Jenis</th></tr>`+data.ibadah.filter(i=>i.status=='Tidak Ikut').map(i=>`<tr style="color:red"><td>${i.tgl}</td><td>${i.kelas}</td><td>${i.nama}</td><td>${i.jenis}</td></tr>`).join('');

    // Render Pengumuman
    let hariIni=new Date().toISOString().split('T')[0]; let aktif=data.pengumuman.filter(p=>p.akhir>=hariIni);
    listPengumuman.innerHTML=aktif.map(p=>`<div style="border-left:4px solid #2563eb; padding:10px; margin-bottom:10px; background:#eff6ff;"><b>${p.judul}</b> <span class="badge badge-hadir">${p.target}</span><br>${p.isi}<br><small>Berlaku: ${p.mulai} s/d ${p.akhir}</small></div>`).join('');

    renderQR();

    // Set default tanggal
    [tglJurnal,tglPresensi,tglIbadah,tglMulai,qrTanggal,qrRekapTanggal].forEach(t=>{ if(t && !t.value) t.value=new Date().toISOString().split('T')[0]; });
}

// IMPORT / EXPORT DATA SISWA
function importSiswaExcel(event){ if(!requireAdmin()) return;
    const file = event.target.files[0];
    if(!file) return;

    const reader = new FileReader();
    reader.onload = function(e){
        try {
            const dataArray = new Uint8Array(e.target.result);
            const workbook = XLSX.read(dataArray, {type:'array'});
            const sheet = workbook.Sheets[workbook.SheetNames[0]];
            const rows = XLSX.utils.sheet_to_json(sheet, {defval:''});

            if(!rows.length){
                alert('File Excel tidak berisi data.');
                return;
            }

            const normalize = key => String(key || '').toLowerCase().replace(/[\s_\-]/g,'');
            const getVal = (row, keys) => {
                const found = Object.keys(row).find(k => keys.includes(normalize(k)));
                return found !== undefined ? String(row[found] ?? '').trim() : '';
            };

            let imported = 0;
            let skipped = 0;

            rows.forEach(row => {
                const siswa = {
                    nisn: getVal(row, ['nisn']),
                    nik: getVal(row, ['nik']),
                    nama: getVal(row, ['nama','namalengkap']),
                    jk: getVal(row, ['jk','jeniskelamin']) || 'Laki-laki',
                    tmpLahir: getVal(row, ['ttl','tempatlahir']),
                    tglLahir: getVal(row, ['tgllahir','tanggal lahir','tanggallahir']),
                    agama: getVal(row, ['agama']) || 'Islam',
                    kelas: getVal(row, ['kelas']).toUpperCase(),
                    alamat: getVal(row, ['alamat']),
                    ayah: getVal(row, ['ayah','namaayah']),
                    ibu: getVal(row, ['ibu','namaibu']),
                    noHp: getVal(row, ['nohp','nohportu','nomorhp'])
                };

                if(!siswa.nama){
                    skipped++;
                    return;
                }

                // Cegah duplikasi berdasarkan NISN jika NISN tersedia.
                const existing = siswa.nisn
                    ? data.siswa.findIndex(x => x.nisn && x.nisn === siswa.nisn)
                    : -1;

                if(existing >= 0){
                    data.siswa[existing] = siswa;
                } else {
                    data.siswa.push(siswa);
                }
                imported++;
            });

            data.siswa.sort((a,b)=>(a.nama||'').localeCompare(b.nama||''));
            save();

            alert(`Import selesai. ${imported} data siswa berhasil diproses${skipped ? `, ${skipped} baris dilewati karena Nama Lengkap kosong` : ''}.`);
        } catch(err){
            console.error(err);
            alert('Gagal membaca file Excel. Pastikan format file benar (.xlsx, .xls, atau .csv).');
        } finally {
            event.target.value = '';
        }
    };
    reader.readAsArrayBuffer(file);
}

function downloadTemplateSiswa(){
    const headers = ['NISN','NIK','Nama Lengkap','JK','Tempat Lahir','Tgl Lahir','Agama','Kelas','Alamat','Nama Ayah','Nama Ibu','No HP Ortu'];
    const ws = XLSX.utils.aoa_to_sheet([
        headers,
        ['0012345678','1471000000000001','Contoh Nama','Laki-laki','Pekanbaru','2015-01-15','Islam','1A','Alamat siswa','Nama Ayah','Nama Ibu','081234567890']
    ]);
    const wb = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(wb, ws, 'Data Siswa');
    XLSX.writeFile(wb, 'Template_Import_Data_Siswa.xlsx');
}

// IMPORT / EXPORT DATA GURU
function importGuruExcel(event){ if(!requireAdmin()) return;
    const file = event.target.files[0];
    if(!file) return;

    const reader = new FileReader();
    reader.onload = function(e){
        try {
            const dataArray = new Uint8Array(e.target.result);
            const workbook = XLSX.read(dataArray, {type:'array'});
            const sheet = workbook.Sheets[workbook.SheetNames[0]];
            const rows = XLSX.utils.sheet_to_json(sheet, {defval:''});

            if(!rows.length){
                alert('File Excel tidak berisi data.');
                return;
            }

            const normalize = key => String(key || '').toLowerCase().replace(/[\s_\-]/g,'');
            const getVal = (row, keys) => {
                const found = Object.keys(row).find(k => keys.includes(normalize(k)));
                return found !== undefined ? String(row[found] ?? '').trim() : '';
            };

            let imported = 0;
            let skipped = 0;

            rows.forEach(row => {
                const guru = {
                    nuptk: getVal(row, ['nuptk']),
                    nip: getVal(row, ['nip']),
                    nik: getVal(row, ['nik']),
                    nama: getVal(row, ['nama','namalengkap']),
                    jk: getVal(row, ['jk','jeniskelamin']) || 'Laki-laki',
                    ttl: getVal(row, ['ttl','tempatlahirtanggallahir','tempatlahir']),
                    status: getVal(row, ['status','statuskepegawaian']) || 'GTT',
                    gol: getVal(row, ['gol','golongan']),
                    jabatan: getVal(row, ['jabatan']),
                    mapel: getVal(row, ['mapel','matapelajaran']),
                    pendidikan: getVal(row, ['pendidikan']) || 'S1',
                    sertifikasi: getVal(row, ['sertifikasi']) || 'Belum'
                };

                if(!guru.nama){
                    skipped++;
                    return;
                }

                // Update data jika NUPTK/NIP sudah ada, agar tidak terjadi duplikasi.
                let existing = -1;
                if(guru.nuptk){
                    existing = data.guru.findIndex(x => x.nuptk && x.nuptk === guru.nuptk);
                }
                if(existing < 0 && guru.nip){
                    existing = data.guru.findIndex(x => x.nip && x.nip === guru.nip);
                }

                if(existing >= 0){
                    data.guru[existing] = guru;
                } else {
                    data.guru.push(guru);
                }
                imported++;
            });

            data.guru.sort((a,b)=>(a.nama||'').localeCompare(b.nama||''));
            save();

            alert(`Import selesai. ${imported} data guru berhasil diproses${skipped ? `, ${skipped} baris dilewati karena Nama Lengkap kosong` : ''}.`);
        } catch(err){
            console.error(err);
            alert('Gagal membaca file Excel. Pastikan format file benar (.xlsx, .xls, atau .csv).');
        } finally {
            event.target.value = '';
        }
    };
    reader.readAsArrayBuffer(file);
}

function downloadTemplateGuru(){
    const headers = ['NUPTK','NIP','NIK','Nama Lengkap','JK','TTL','Status','Golongan','Jabatan','Mapel','Pendidikan','Sertifikasi'];
    const ws = XLSX.utils.aoa_to_sheet([
        headers,
        ['1234567890123456','198001012005011001','1471000000000001','Contoh Nama Guru','Laki-laki','Pekanbaru, 01 Januari 1980','GTT','-','Guru Kelas','PAI','S1','Belum']
    ]);
    const wb = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(wb, ws, 'Data Guru');
    XLSX.writeFile(wb, 'Template_Import_Data_Guru.xlsx');
}

// EXPORT
function exportSiswaExcel(){ let h='No,NISN,NIK,Nama,JK,TTL,Agama,Kelas,Alamat,Ayah,Ibu,NoHP\n'; let r=data.siswa.map((s,i)=>`${i+1},${s.nisn},${s.nik},${s.nama},${s.jk},${s.tmpLahir} ${s.tglLahir},${s.agama},${s.kelas},${s.alamat},${s.ayah},${s.ibu},${s.noHp}`).join('\n'); download(h+r,'Data_Siswa.csv'); }
function exportGuruExcel(){ let h='No,NUPTK,NIP,NIK,Nama,JK,TTL,Status,Gol,Jabatan,Mapel,Pendidikan,Sertifikasi\n'; let r=data.guru.map((g,i)=>`${i+1},${g.nuptk},${g.nip},${g.nik},${g.nama},${g.jk},${g.ttl},${g.status},${g.gol},${g.jabatan},${g.mapel},${g.pendidikan},${g.sertifikasi}`).join('\n'); download(h+r,'Data_Guru.csv'); }
function exportJurnalExcel(){ let h='Tanggal,Guru,Mapel,Kelas,Materi,Metode,Status\n'; let r=data.jurnal.map(j=>`${j.tgl},${j.guru},${j.mapel},${j.kelas},${j.materi},${j.metode},${j.status}`).join('\n'); download(h+r,'Jurnal_34JP.csv'); }
function download(content, fileName){ let a=document.createElement('a'); a.href=URL.createObjectURL(new Blob([content],{type:'text/csv'})); a.download=fileName; a.click(); }

// ABSEN QR CODE
function buatIdQR(){
    return 'S'+Date.now().toString(36).toUpperCase()+Math.random().toString(36).slice(2,8).toUpperCase();
}
function pastikanIdQR(){
    let berubah=false;
    data.siswa.forEach(s=>{ if(!s.qrId){ s.qrId=buatIdQR(); berubah=true; } });
    if(berubah) localStorage.setItem('simpatik',JSON.stringify(data));
}
function qrCodeForSiswa(s){
    if(!s.qrId) { s.qrId=buatIdQR(); localStorage.setItem('simpatik',JSON.stringify(data)); }
    // QR baru menggunakan ID unik, bukan NISN. NISN hanya disimpan sebagai informasi tambahan.
    return 'SIMBA-QR|' + s.qrId + '|' + (s.nisn || '') + '|' + (s.kelas || '');
}
function showQRSubTab(id){ document.querySelectorAll('.qr-subtab').forEach(x=>x.style.display='none'); document.getElementById(id).style.display='block'; renderQR(); }
function tambahQRKelas(){ if(!requireAdmin()) return; let nama=(qrNamaKelas.value||'').trim().toUpperCase(); if(!nama){alert('Nama kelas wajib diisi.');return;} let exists=data.qrKelas.find(k=>k.nama==nama); if(exists){exists.wali=qrWaliKelas.value.trim();} else data.qrKelas.push({nama,wali:qrWaliKelas.value.trim()}); qrNamaKelas.value='';qrWaliKelas.value='';save(); }
function generateStudentQR(s){ let code=qrCodeForSiswa(s); let url='https://api.qrserver.com/v1/create-qr-code/?size=180x180&data='+encodeURIComponent(code); let w=window.open('','_blank','width=400,height=500'); if(w) w.document.write('<html><body style="font-family:Arial;text-align:center;padding:20px"><h3>QR ABSENSI</h3><p>'+s.nama+'</p><p>'+s.kelas+'</p><img src="'+url+'"><p>'+code+'</p><script>window.onload=function(){window.print()}<\/script></body></html>'); }
function startQRScanner(){ if(!requireAdmin()) return; if(typeof Html5Qrcode==='undefined'){alert('Scanner QR belum tersedia. Pastikan internet aktif agar library scanner dapat dimuat.');return;} if(qrScanner)return; qrScanner=new Html5Qrcode('qrReader'); qrScanner.start({facingMode:'environment'},{fps:10,qrbox:{width:250,height:250}},text=>{prosesQRCode(text);},()=>{}).then(()=>{qrScanStatusText.innerText='Scanner aktif — arahkan kamera ke QR siswa.';}).catch(e=>{qrScanner=null;qrScanStatusText.innerText='Kamera tidak dapat digunakan: '+e;}); }
function stopQRScanner(){ if(qrScanner){qrScanner.stop().then(()=>{qrScanner.clear();qrScanner=null;qrScanStatusText.innerText='Scanner dihentikan.';}).catch(()=>{qrScanner=null;});} }
function prosesQRManual(){if(!requireAdmin()) return;let c=qrManualCode.value.trim();if(c)prosesQRCode(c);}
function normalisasiNISN(v){
    const raw=String(v??'').trim();
    const digits=raw.replace(/\D/g,'');
    if(!digits) return '';
    // Cocokkan juga bentuk angka tanpa nol di depan (berguna jika NISN dari Excel berubah menjadi Number).
    return digits.replace(/^0+(?=\d)/,'');
}
function decodeNamaQR(v){
    try{return decodeURIComponent(escape(atob(v)));}catch(e){
        try{return atob(v);}catch(e2){return '';}
    }
}
function normalisasiNama(v){
    return String(v??'').normalize('NFKC').trim().toLowerCase().replace(/[^a-z0-9]+/g,'');
}
function prosesQRCode(code){if(!requireAdmin()) return;
    let raw=String(code??'').trim();
    // Dukungan jika scanner membaca URL yang membawa data QR.
    if(raw.startsWith('http://') || raw.startsWith('https://')){
        try{
            const u=new URL(raw);
            const q=u.searchParams.get('qr') || u.searchParams.get('code') || u.hash.replace(/^#/,'');
            if(q) raw=q;
        }catch(e){}
    }

    // QR baru: SIMBA-QR|ID-UNIK|NISN|KELAS
    // QR lama: SIMBA-QR|NISN|KELAS
    // QR lama tanpa NISN: SIMBA-QR|BASE64-NAMA|KELAS
    const parts=raw.split('|');
    if(parts[0]!=='SIMBA-QR'){
        alert('QR Code bukan QR absensi SIMBA.');
        return;
    }
    const ident=String(parts[1]||'').trim();
    const nisnQR=String(parts[2]||'').trim();
    if(!ident){alert('QR Code tidak memiliki identitas siswa.');return;}

    // 1) QR baru: cocokkan ID unik.
    let s=data.siswa.find(x=>x.qrId && String(x.qrId).trim()===ident);

    // 2) QR lama: cocokkan NISN.
    if(!s){
        const kandidatNisn = (parts.length>=4 ? nisnQR : ident);
        if(kandidatNisn) s=data.siswa.find(x=>normalisasiNISN(x.nisn)===normalisasiNISN(kandidatNisn));
    }

    // 3) QR lama tanpa NISN: coba Base64 nama.
    if(!s){
        const namaQR=decodeNamaQR(ident).trim();
        if(namaQR) s=data.siswa.find(x=>normalisasiNama(x.nama)===normalisasiNama(namaQR));
    }

    // 4) Jika isi QR ternyata nama biasa, tetap coba cocokkan nama.
    if(!s && ident && !/^S[0-9A-Z]+$/i.test(ident)){
        s=data.siswa.find(x=>normalisasiNama(x.nama)===normalisasiNama(ident));
    }

    if(!s){
        alert('Siswa tidak ditemukan.\n\nSolusi: buka Absen QR Code → Data Siswa → Cetak QR, lalu scan QR yang baru dibuat.\n\nKode terbaca: '+ident);
        return;
    }

    // Pastikan siswa yang ditemukan mempunyai ID QR untuk penggunaan berikutnya.
    if(!s.qrId){s.qrId=buatIdQR();}
    let t=qrTanggal.value||new Date().toISOString().split('T')[0];
    let status=qrScanStatus.value||'Hadir';
    let kunci=s.qrId || normalisasiNISN(s.nisn) || normalisasiNama(s.nama);
    let dup=data.qrAbsensi.find(a=>(a.qrId===kunci || normalisasiNISN(a.nisn)===normalisasiNISN(s.nisn))&&a.tgl===t);
    if(dup){dup.jam=new Date().toLocaleTimeString('id-ID');dup.status=status;dup.qrId=kunci;}
    else data.qrAbsensi.push({tgl:t,jam:new Date().toLocaleTimeString('id-ID'),qrId:kunci,nisn:String(s.nisn||'').trim(),nama:s.nama,kelas:s.kelas,status});
    qrScanStatusText.innerText='✅ Berhasil: '+s.nama+' — '+status+' — '+(s.kelas||'Tanpa kelas');
    save();
}
function normalisasiKelasQR(v){
    return String(v??'').trim().toUpperCase();
}
function pilihSemuaKelasQR(){
    const el=document.getElementById('qrFilterKelas');
    if(el){el.value='semua'; renderQR();}
}
function pilihKelasQR(kelas){
    const el=document.getElementById('qrFilterKelas');
    if(el){el.value=normalisasiKelasQR(kelas); renderQR();}
}
function cetakQRKelasTerpilih(){
    const f=document.getElementById('qrFilterKelas')?.value||'semua';
    if(f==='semua'){ alert('Silakan pilih kelas terlebih dahulu untuk mencetak QR satu kelas.'); return; }
    const siswa=data.siswa.filter(s=>normalisasiKelasQR(s.kelas)===normalisasiKelasQR(f));
    if(!siswa.length){alert('Tidak ada siswa pada kelas '+f+'.');return;}
    siswa.forEach(s=>{if(!s.qrId)s.qrId=buatIdQR();});
    save();
    const cards=siswa.map(s=>{
        const code=qrCodeForSiswa(s);
        const url='https://api.qrserver.com/v1/create-qr-code/?size=180x180&data='+encodeURIComponent(code);
        return '<div style="width:220px;min-height:270px;border:1px solid #ddd;border-radius:10px;padding:12px;text-align:center;box-sizing:border-box;page-break-inside:avoid"><img src="'+url+'" style="width:180px;height:180px"><b style="display:block;margin-top:5px">'+(s.nama||'-')+'</b><div>'+f+' • '+(s.nisn||'-')+'</div></div>';
    }).join('');
    const w=window.open('','_blank','width=900,height=700');
    if(!w){alert('Popup diblokir browser. Izinkan popup untuk mencetak QR.');return;}
    w.document.write('<html><head><title>QR Absen Kelas '+f+'</title><style>body{font-family:Arial;margin:20px}.head{text-align:center;margin-bottom:20px}.grid{display:flex;flex-wrap:wrap;gap:12px}</style></head><body><div class="head"><h2>QR ABSENSI SISWA</h2><h3>Kelas '+f+'</h3><p>'+siswa.length+' siswa</p></div><div class="grid">'+cards+'</div><script>window.onload=function(){setTimeout(function(){window.print()},500)}<\/script></body></html>');
    w.document.close();
}
function renderQR(){
    // Simpan pilihan sebelum option diganti agar filter per kelas tidak kembali ke Semua Kelas.
    const selectedFilter=document.getElementById('qrFilterKelas')?.value||'semua';
    const selectedScan=document.getElementById('qrScanKelas')?.value||'';
    const selectedRekap=document.getElementById('qrRekapKelas')?.value||'semua';
    const kelasList=[...new Set(data.siswa.map(s=>normalisasiKelasQR(s.kelas)).filter(Boolean))].sort((a,b)=>a.localeCompare(b,undefined,{numeric:true,sensitivity:'base'}));
    const opts='<option value="semua">Semua Kelas</option>'+kelasList.map(k=>'<option value="'+k+'">'+k+'</option>').join('');
    if(document.getElementById('qrFilterKelas')){
        qrFilterKelas.innerHTML=opts;
        qrFilterKelas.value=kelasList.includes(normalisasiKelasQR(selectedFilter))?normalisasiKelasQR(selectedFilter):'semua';
    }
    if(document.getElementById('qrScanKelas')){
        qrScanKelas.innerHTML='<option value="">Semua Kelas</option>'+kelasList.map(k=>'<option value="'+k+'">'+k+'</option>').join('');
        qrScanKelas.value=kelasList.includes(normalisasiKelasQR(selectedScan))?normalisasiKelasQR(selectedScan):'';
    }
    if(document.getElementById('qrRekapKelas')){
        qrRekapKelas.innerHTML=opts;
        qrRekapKelas.value=kelasList.includes(normalisasiKelasQR(selectedRekap))?normalisasiKelasQR(selectedRekap):'semua';
    }

    // Tombol cepat per kelas.
    const kb=document.getElementById('qrKelasButtons');
    if(kb){
        kb.innerHTML='<button type="button" onclick="pilihSemuaKelasQR()">📋 Semua ('+data.siswa.length+')</button>'+kelasList.map(k=>{
            const n=data.siswa.filter(s=>normalisasiKelasQR(s.kelas)===k).length;
            const active=normalisasiKelasQR(selectedFilter)===k;
            return '<button type="button" '+(active?'class="success"':'')+' onclick="pilihKelasQR(\''+k.replace(/'/g,"\\'")+'\')">'+k+' ('+n+')</button>';
        }).join('');
    }

    if(document.getElementById('tabelQRKelas'))tabelQRKelas.innerHTML='<tr><th>No</th><th>Kelas</th><th>Wali Kelas</th><th>Jumlah Siswa</th><th>Aksi</th></tr>'+data.qrKelas.map((k,i)=>'<tr><td>'+(i+1)+'</td><td>'+k.nama+'</td><td>'+k.wali+'</td><td>'+data.siswa.filter(s=>normalisasiKelasQR(s.kelas)===normalisasiKelasQR(k.nama)).length+'</td><td><button class="danger" onclick="hapusQRKelas('+i+')">Hapus</button></td></tr>').join('');

    let sf=data.siswa.slice();
    const f=normalisasiKelasQR(document.getElementById('qrFilterKelas')?.value||'semua');
    const q=(document.getElementById('qrCariSiswa')?.value||'').trim().toLowerCase();
    if(f!=='SEMUA')sf=sf.filter(s=>normalisasiKelasQR(s.kelas)===f);
    if(q)sf=sf.filter(s=>(s.nama||'').toLowerCase().includes(q)||(s.nisn||'').toLowerCase().includes(q));
    sf.sort((a,b)=>(a.nama||'').localeCompare(b.nama||''));
    const info=document.getElementById('qrSiswaInfo');
    if(info)info.innerHTML=f==='SEMUA'?`Menampilkan <b>${sf.length}</b> dari <b>${data.siswa.length}</b> siswa (semua kelas).`:`Kelas <b>${f}</b>: <b>${data.siswa.filter(s=>normalisasiKelasQR(s.kelas)===f).length}</b> siswa. Menampilkan <b>${sf.length}</b> sesuai pencarian.`;
    if(document.getElementById('tabelQRSiswa'))tabelQRSiswa.innerHTML='<tr><th>No</th><th>NISN</th><th>Nama</th><th>Kelas</th><th>QR Code</th></tr>'+sf.map((s,i)=>'<tr><td>'+(i+1)+'</td><td>'+(s.nisn||'-')+'</td><td>'+(s.nama||'-')+'</td><td>'+(s.kelas||'-')+'</td><td><button onclick="generateStudentQR('+data.siswa.indexOf(s)+')">Cetak QR</button></td></tr>').join('');

    let rt=document.getElementById('qrRekapTanggal')?.value||new Date().toISOString().split('T')[0];
    let rk=normalisasiKelasQR(document.getElementById('qrRekapKelas')?.value||'semua');
    let ab=data.qrAbsensi.filter(a=>a.tgl===rt&&(rk==='SEMUA'||normalisasiKelasQR(a.kelas)===rk));
    let siswaRekap=data.siswa.filter(s=>rk==='SEMUA'||normalisasiKelasQR(s.kelas)===rk);
    if(document.getElementById('qrTotalHadir')){qrTotalHadir.innerText=ab.filter(a=>a.status==='Hadir').length;qrTotalTerlambat.innerText=ab.filter(a=>a.status==='Terlambat').length;qrTotalBelum.innerText=Math.max(0,siswaRekap.length-new Set(ab.map(a=>a.qrId||a.nisn)).size);}
    if(document.getElementById('tabelQRRekap'))tabelQRRekap.innerHTML='<tr><th>No</th><th>Nama</th><th>Kelas</th><th>Tanggal</th><th>Jam</th><th>Status</th></tr>'+ab.map((a,i)=>'<tr><td>'+(i+1)+'</td><td>'+a.nama+'</td><td>'+a.kelas+'</td><td>'+a.tgl+'</td><td>'+a.jam+'</td><td><span class="badge '+(a.status==='Hadir'?'badge-hadir':'badge-izin')+'">'+a.status+'</span></td></tr>').join('');
}
function hapusQRKelas(i){if(!requireAdmin()) return;if(confirm('Hapus kelas ini dari daftar QR?')){data.qrKelas.splice(i,1);save();}}
function exportQRRekap(){let rows=data.qrAbsensi.map((a,i)=>[i+1,a.tgl,a.jam,a.nisn,a.nama,a.kelas,a.status].join(','));download('No,Tanggal,Jam,NISN,Nama,Kelas,Status\n'+rows.join('\n'),'Rekap_Absen_QR.csv');}

// ================= LOGIKA KHUSUS TKA =================
let totalSeconds = 105 * 60; // Default 105 Menit (01:45:00)
let timerInterval = null;

function updateTokenDisplay() {
    let input = document.getElementById('tokenInput');
    let display = document.getElementById('tokenDisplay');
    input.value = input.value.toUpperCase();
    let val = input.value;
    display.innerText = val ? val.padEnd(6, '-').substring(0,6) : '------';
}

function updateTimerDisplay() {
    let hours = Math.floor(totalSeconds / 3600);
    let minutes = Math.floor((totalSeconds % 3600) / 60);
    let seconds = totalSeconds % 60;

    let hh = String(hours).padStart(2, '0');
    let mm = String(minutes).padStart(2, '0');
    let ss = String(seconds).padStart(2, '0');

    document.getElementById('timerDisplay').innerText = `${hh}:${mm}:${ss}`;
}

function startTimer() { if(!requireTKA()) return;
    if (timerInterval) return;
    timerInterval = setInterval(() => {
        if (totalSeconds > 0) {
            totalSeconds--;
            updateTimerDisplay();
        } else {
            clearInterval(timerInterval);
            timerInterval = null;
            alert('Waktu Pelaksanaan Ujian Telah Selesai!');
        }
    }, 1000);
}

function pauseTimer() { if(!requireTKA()) return;
    clearInterval(timerInterval);
    timerInterval = null;
}

function resetTimer() { if(!requireTKA()) return;
    pauseTimer();
    let dur = parseInt(document.getElementById('inputDuration').value) || 105;
    totalSeconds = dur * 60;
    updateTimerDisplay();
}

function toggleFullscreen() {
    let elem = document.getElementById('tkaApp');
    if (!document.fullscreenElement) {
        if (elem.requestFullscreen) {
            elem.requestFullscreen();
        } else if (elem.webkitRequestFullscreen) {
            elem.webkitRequestFullscreen();
        } else if (elem.msRequestFullscreen) {
            elem.msRequestFullscreen();
        }
    } else {
        if (document.exitFullscreen) {
            document.exitFullscreen();
        }
    }
}

function openSettings() { if(!requireTKA()) return;
    document.getElementById('settingsModal').style.display = 'flex';
}

function closeSettings() {
    document.getElementById('settingsModal').style.display = 'none';
}

function saveSettings() { if(!requireTKA()) return;
    document.getElementById('text-title').innerText = document.getElementById('inputTitle').value;
    document.getElementById('text-school').innerText = document.getElementById('inputSchool').value;
    document.getElementById('text-year').innerText = document.getElementById('inputYear').value;
    document.getElementById('text-date').innerText = document.getElementById('inputDate').value;
    document.getElementById('text-gelombang').innerText = document.getElementById('inputGelombang').value;
    document.getElementById('text-sesi').innerText = document.getElementById('inputSesi').value;
    
    resetTimer();
    closeSettings();
}

initLogin();
updateTimerDisplay();
</script>
</body>
</html>
