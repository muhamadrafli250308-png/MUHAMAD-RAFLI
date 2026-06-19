<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>RAFLI_CELL - Servis HP Profesional</title>

<style>
:root{
    --primary:#2563eb;
    --primary-dark:#1d4ed8;
    --secondary:#0f172a;
    --bg:#f8fafc;
    --card:#ffffff;
    --text:#334155;
    --muted:#64748b;
    --border:#e2e8f0;
    --shadow:0 10px 30px rgba(15,23,42,.08);
    --radius:18px;
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Inter, Arial, sans-serif;
}

html{
    scroll-behavior:smooth;
}

body{
    background:
        radial-gradient(circle at top, rgba(37,99,235,.10), transparent 35%),
        linear-gradient(180deg, #f8fbff 0%, #eef4ff 100%);
    color:var(--text);
    line-height:1.6;
}

header{
    padding:90px 20px 70px;
    text-align:center;
    color:#fff;
    background:
        linear-gradient(135deg, rgba(15,23,42,.88), rgba(37,99,235,.92)),
        url('https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1400&q=80');
    background-size:cover;
    background-position:center;
    position:relative;
    overflow:hidden;
}

header::after{
    content:"";
    position:absolute;
    inset:0;
    background:linear-gradient(180deg, transparent, rgba(15,23,42,.25));
}

.header-inner{
    position:relative;
    z-index:1;
    max-width:900px;
    margin:auto;
}

.badge{
    display:inline-block;
    padding:8px 14px;
    border:1px solid rgba(255,255,255,.25);
    border-radius:999px;
    background:rgba(255,255,255,.12);
    backdrop-filter:blur(10px);
    font-size:.9rem;
    margin-bottom:18px;
}

header h1{
    font-size:clamp(2.2rem, 5vw, 4.5rem);
    letter-spacing:.5px;
    margin-bottom:12px;
}

header p{
    color:rgba(255,255,255,.9);
    font-size:1.1rem;
    max-width:650px;
    margin:0 auto;
}

nav{
    position:sticky;
    top:0;
    z-index:10;
    background:rgba(255,255,255,.78);
    backdrop-filter:blur(14px);
    border-bottom:1px solid rgba(226,232,240,.8);
    text-align:center;
    padding:14px 18px;
}

nav a{
    text-decoration:none;
    color:var(--secondary);
    margin:0 14px;
    font-weight:700;
    font-size:.95rem;
    transition:.25s;
}

nav a:hover{
    color:var(--primary);
}

section{
    padding:72px 10%;
}

.section-title{
    text-align:center;
    color:var(--secondary);
    margin-bottom:14px;
    font-size:clamp(1.6rem, 3vw, 2.4rem);
}

.section-desc{
    text-align:center;
    color:var(--muted);
    max-width:760px;
    margin:0 auto 34px;
}

.services{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(230px,1fr));
    gap:20px;
}

.card{
    background:var(--card);
    padding:28px 24px;
    border:1px solid var(--border);
    border-radius:var(--radius);
    box-shadow:var(--shadow);
    text-align:left;
    transition:.3s ease;
}

.card:hover{
    transform:translateY(-6px);
    border-color:#cbd5e1;
}

.card h3{
    color:var(--primary);
    margin-bottom:10px;
    font-size:1.2rem;
}

.card p{
    color:var(--muted);
}

.form-container{
    background:rgba(255,255,255,.9);
    padding:30px;
    border-radius:var(--radius);
    border:1px solid rgba(226,232,240,.9);
    box-shadow:var(--shadow);
    max-width:760px;
    margin:auto;
}

.form-grid{
    display:grid;
    grid-template-columns:repeat(2,minmax(0,1fr));
    gap:16px;
}

.form-group{
    margin-bottom:2px;
}

.form-group.full{
    grid-column:1 / -1;
}

.form-group label{
    display:block;
    margin-bottom:8px;
    font-weight:700;
    color:var(--secondary);
}

.form-group input,
.form-group textarea,
.form-group select{
    width:100%;
    padding:13px 14px;
    border:1px solid var(--border);
    border-radius:12px;
    background:#fff;
    color:var(--text);
    outline:none;
    transition:.2s;
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus{
    border-color:var(--primary);
    box-shadow:0 0 0 4px rgba(37,99,235,.12);
}

.btn{
    background:linear-gradient(135deg,var(--primary),var(--primary-dark));
    color:white;
    border:none;
    padding:14px 24px;
    border-radius:12px;
    cursor:pointer;
    font-size:16px;
    font-weight:700;
    width:100%;
    margin-top:10px;
    box-shadow:0 10px 20px rgba(37,99,235,.25);
    transition:.25s;
}

.btn:hover{
    transform:translateY(-2px);
}

.contact{
    background:linear-gradient(135deg,#0f172a,#1d4ed8);
    color:white;
    padding:34px;
    border-radius:var(--radius);
    text-align:center;
    box-shadow:var(--shadow);
}

.contact p{
    color:rgba(255,255,255,.92);
}

footer{
    background:#081120;
    color:white;
    text-align:center;
    padding:20px;
    font-size:.95rem;
}

@media (max-width:768px){
    section{
        padding:56px 6%;
    }

    nav a{
        display:inline-block;
        margin:6px 10px;
    }

    .form-grid{
        grid-template-columns:1fr;
    }

    .form-group.full{
        grid-column:auto;
    }

    header{
        padding:72px 18px 56px;
    }
}
</style>
</head>
<body>

<header>
    <div class="header-inner">
        <div class="badge">Teknisi Handal • Cepat • Bergaransi</div>
        <h1>RAFLI_CELL</h1>
        <p>Servis HP modern untuk perbaikan LCD, baterai, software, dan hardware dengan pelayanan cepat, aman, dan terpercaya.</p>
    </div>
</header>

<nav>
    <a href="#tentang">Tentang</a>
    <a href="#layanan">Layanan</a>
    <a href="#pendaftaran">Daftar Servis</a>
    <a href="#kontak">Kontak</a>
</nav>

<section id="tentang">
    <h2 class="section-title">Tentang Kami</h2>
    <p class="section-desc">
        RAFLI_CELL melayani berbagai jenis perbaikan smartphone dengan teknisi berpengalaman.
        Kami mengutamakan hasil rapi, komunikasi yang jelas, dan harga yang tetap terjangkau.
    </p>
</section>

<section id="layanan">
    <h2 class="section-title">Layanan Kami</h2>
    <p class="section-desc">Solusi lengkap untuk kebutuhan servis HP Anda.</p>

    <div class="services">
        <div class="card">
            <h3>Ganti LCD</h3>
            <p>Perbaikan layar pecah, blank, bergaris, atau touch error.</p>
        </div>

        <div class="card">
            <h3>Ganti Baterai</h3>
            <p>Mengatasi baterai boros, kembung, dan tidak mengisi.</p>
        </div>

        <div class="card">
            <h3>Flash Software</h3>
            <p>Bootloop, lupa pola, update sistem, dan instal ulang.</p>
        </div>

        <div class="card">
            <h3>Servis Hardware</h3>
            <p>Perbaikan IC, speaker, mic, charging, dan komponen lainnya.</p>
        </div>
    </div>
</section>

<section id="pendaftaran">
    <h2 class="section-title">Form Pendaftaran Servis</h2>
    <p class="section-desc">Isi data berikut untuk mengirim pendaftaran langsung ke WhatsApp.</p>

    <div class="form-container">
        <div class="form-grid">
            <div class="form-group">
                <label>Nama Lengkap</label>
                <input type="text" id="nama" placeholder="Masukkan nama">
            </div>

            <div class="form-group">
                <label>Nomor WhatsApp</label>
                <input type="text" id="hp" placeholder="08xxxxxxxxxx">
            </div>

            <div class="form-group">
                <label>Merk HP</label>
                <input type="text" id="merk" placeholder="Contoh: Samsung">
            </div>

            <div class="form-group">
                <label>Tipe HP</label>
                <input type="text" id="tipe" placeholder="Contoh: A15">
            </div>

            <div class="form-group full">
                <label>Jenis Kerusakan</label>
                <select id="kerusakan">
                    <option>LCD Rusak</option>
                    <option>Baterai Bermasalah</option>
                    <option>Tidak Bisa Charging</option>
                    <option>Bootloop</option>
                    <option>Lupa Pola</option>
                    <option>Kerusakan Lainnya</option>
                </select>
            </div>

            <div class="form-group full">
                <label>Keluhan Detail</label>
                <textarea id="keluhan" rows="5" placeholder="Jelaskan keluhan HP Anda"></textarea>
            </div>

            <div class="form-group full">
                <button class="btn" onclick="kirimWA()">Daftar Servis via WhatsApp</button>
            </div>
        </div>
    </div>
</section>

<section id="kontak">
    <div class="contact">
        <h2>Kontak Kami</h2>
        <p><strong>RAFLI_CELL</strong></p>
        <p>📞 083807927452</p>
        <br />
        <p>
            KP KEMPLANG<br />
            DS KOSAMBI TIMUR<br />
            KEC KOSAMBI<br />
            KAB TANGERANG - BANTEN
        </p>
    </div>
</section>

<footer>
    <p>© 2026 RAFLI_CELL - Servis HP Profesional</p>
</footer>

<script>
function kirimWA(){
    let nama = document.getElementById("nama").value;
    let hp = document.getElementById("hp").value;
    let merk = document.getElementById("merk").value;
    let tipe = document.getElementById("tipe").value;
    let kerusakan = document.getElementById("kerusakan").value;
    let keluhan = document.getElementById("keluhan").value;

    let pesan =
`*PENDAFTARAN SERVIS HP RAFLI_CELL*%0A%0A` +
`Nama : ${nama}%0A` +
`No WA : ${hp}%0A` +
`Merk HP : ${merk}%0A` +
`Tipe HP : ${tipe}%0A` +
`Jenis Kerusakan : ${kerusakan}%0A` +
`Keluhan : ${keluhan}`;

    window.open(`https://wa.me/6283807927452?text=${pesan}`, '_blank');
}
</script>

</body>
</html><!DOCTYPE html>
<html>
  <body>
      <p>page1</p>
  </body>
</html>
