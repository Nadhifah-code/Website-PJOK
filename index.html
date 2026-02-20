<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sistem Input Nilai PJOK</title>

<style>
/* ===============================
   GLOBAL STYLE
=================================*/
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: 'Segoe UI', sans-serif;
}

body{
    min-height:100vh;
    background: linear-gradient(135deg,#0f2027,#203a43,#2c5364);
    display:flex;
    justify-content:center;
    align-items:flex-start;
    padding:2vh 2vw;
    color:white;
    animation: fadePage 0.8s ease;
}

@keyframes fadePage{
    from{opacity:0; transform:translateY(20px);}
    to{opacity:1; transform:translateY(0);}
}

.container{
    width:100%;
    max-width:1200px;
}

/* ===============================
   TITLE
=================================*/
h1{
    text-align:center;
    margin-bottom:3vh;
    font-size:3vw;
    text-shadow:0 0 10px #00f7ff, 0 0 20px #8a2be2;
}

/* ===============================
   CARD STYLE (Glass + Neon)
=================================*/
.card{
    background: rgba(255,255,255,0.08);
    backdrop-filter: blur(15px);
    border-radius:20px;
    padding:2vh 2vw;
    box-shadow:0 0 15px rgba(0,255,255,0.4);
    margin-bottom:3vh;
    transition:0.4s ease;
}

.card:hover{
    box-shadow:0 0 25px rgba(138,43,226,0.8);
}

/* ===============================
   FORM
=================================*/
.form-grid{
    display:grid;
    grid-template-columns: repeat(auto-fit,minmax(200px,1fr));
    gap:1rem;
}

input{
    padding:1rem;
    border:none;
    border-radius:10px;
    outline:none;
    font-size:1rem;
}

input:focus{
    box-shadow:0 0 10px #00f7ff;
}

button{
    padding:1rem;
    border:none;
    border-radius:10px;
    cursor:pointer;
    font-size:1rem;
    font-weight:bold;
    transition:0.3s;
}

.btn-primary{
    background:linear-gradient(45deg,#00f7ff,#8a2be2);
    color:white;
}

.btn-primary:hover{
    transform:scale(1.05);
    box-shadow:0 0 15px #00f7ff;
}

.btn-danger{
    background:#ff4b5c;
    color:white;
}

.btn-warning{
    background:#f5a623;
    color:white;
}

/* ===============================
   TABLE
=================================*/
.table-container{
    overflow-x:auto;
}

table{
    width:100%;
    border-collapse:collapse;
    margin-top:1rem;
}

th,td{
    padding:1rem;
    text-align:center;
}

th{
    background:rgba(0,0,0,0.4);
}

tr{
    transition:0.3s;
}

tr:hover{
    background:rgba(255,255,255,0.1);
}

.fade-in{
    animation:fadeIn 0.5s ease;
}

@keyframes fadeIn{
    from{opacity:0; transform:translateY(10px);}
    to{opacity:1; transform:translateY(0);}
}

/* ===============================
   SEARCH
=================================*/
.search-box{
    margin-bottom:1rem;
}

/* ===============================
   NOTIFICATION
=================================*/
.notification{
    position:fixed;
    top:20px;
    right:20px;
    padding:1rem 1.5rem;
    border-radius:10px;
    color:white;
    font-weight:bold;
    opacity:0;
    pointer-events:none;
    transition:0.5s;
}

.notification.show{
    opacity:1;
}

.success{
    background:#00c851;
}

.error{
    background:#ff4444;
}

/* ===============================
   RESPONSIVE
=================================*/
@media(max-width:768px){
    h1{font-size:5vw;}
}

</style>
</head>

<body>

<div class="container">

<h1>📊 Sistem Input Nilai PJOK</h1>

<div class="card">
<div class="form-grid">
    <input type="text" id="nama" placeholder="Nama Siswa">
    <input type="text" id="kelas" placeholder="Kelas">
    <input type="number" id="sikap" placeholder="Nilai Sikap (0-100)">
    <input type="number" id="pengetahuan" placeholder="Nilai Pengetahuan (0-100)">
    <input type="number" id="keterampilan" placeholder="Nilai Keterampilan (0-100)">
    <button class="btn-primary" onclick="simpanData()">💾 Simpan Data</button>
</div>
</div>

<div class="card">
<div class="search-box">
    <input type="text" id="search" placeholder="🔍 Cari siswa..." onkeyup="cariData()">
</div>

<div class="table-container">
<table>
<thead>
<tr>
<th>Nama</th>
<th>Kelas</th>
<th>Sikap</th>
<th>Pengetahuan</th>
<th>Keterampilan</th>
<th>Rata-rata</th>
<th>Predikat</th>
<th>Aksi</th>
</tr>
</thead>
<tbody id="tabelData"></tbody>
</table>
</div>
</div>

</div>

<div id="notif" class="notification"></div>

<script>
let dataSiswa = JSON.parse(localStorage.getItem("dataPJOK")) || [];
let editIndex = -1;

/* ===============================
   SIMPAN DATA
=================================*/
function simpanData(){
    const nama = document.getElementById("nama").value.trim();
    const kelas = document.getElementById("kelas").value.trim();
    const sikap = parseInt(document.getElementById("sikap").value);
    const pengetahuan = parseInt(document.getElementById("pengetahuan").value);
    const keterampilan = parseInt(document.getElementById("keterampilan").value);

    if(!nama || !kelas || isNaN(sikap) || isNaN(pengetahuan) || isNaN(keterampilan)){
        showNotif("Semua field wajib diisi!", "error");
        return;
    }

    if(sikap<0 || sikap>100 || pengetahuan<0 || pengetahuan>100 || keterampilan<0 || keterampilan>100){
        showNotif("Nilai harus antara 0-100!", "error");
        return;
    }

    const rata = ((sikap+pengetahuan+keterampilan)/3).toFixed(2);
    const predikat = getPredikat(rata);

    const siswa = {nama,kelas,sikap,pengetahuan,keterampilan,rata,predikat};

    if(editIndex === -1){
        dataSiswa.push(siswa);
        showNotif("Data berhasil disimpan!","success");
    }else{
        dataSiswa[editIndex] = siswa;
        editIndex = -1;
        showNotif("Data berhasil diperbarui!","success");
    }

    localStorage.setItem("dataPJOK", JSON.stringify(dataSiswa));
    resetForm();
    renderTable();
}

/* ===============================
   PREDIKAT
=================================*/
function getPredikat(rata){
    rata = parseFloat(rata);
    if(rata>=90) return "A";
    if(rata>=75) return "B";
    if(rata>=60) return "C";
    return "D";
}

/* ===============================
   RENDER TABLE
=================================*/
function renderTable(){
    const tbody = document.getElementById("tabelData");
    tbody.innerHTML="";
    dataSiswa.forEach((siswa,index)=>{
        const row = document.createElement("tr");
        row.classList.add("fade-in");
        row.innerHTML=`
        <td>${siswa.nama}</td>
        <td>${siswa.kelas}</td>
        <td>${siswa.sikap}</td>
        <td>${siswa.pengetahuan}</td>
        <td>${siswa.keterampilan}</td>
        <td>${siswa.rata}</td>
        <td>${siswa.predikat}</td>
        <td>
            <button class="btn-warning" onclick="editData(${index})">✏ Edit</button>
            <button class="btn-danger" onclick="hapusData(${index})">🗑 Hapus</button>
        </td>`;
        tbody.appendChild(row);
    });
}

/* ===============================
   EDIT
=================================*/
function editData(index){
    const siswa = dataSiswa[index];
    document.getElementById("nama").value = siswa.nama;
    document.getElementById("kelas").value = siswa.kelas;
    document.getElementById("sikap").value = siswa.sikap;
    document.getElementById("pengetahuan").value = siswa.pengetahuan;
    document.getElementById("keterampilan").value = siswa.keterampilan;
    editIndex = index;
}

/* ===============================
   HAPUS
=================================*/
function hapusData(index){
    if(confirm("Yakin ingin menghapus data?")){
        dataSiswa.splice(index,1);
        localStorage.setItem("dataPJOK", JSON.stringify(dataSiswa));
        renderTable();
        showNotif("Data berhasil dihapus!","success");
    }
}

/* ===============================
   CARI
=================================*/
function cariData(){
    const keyword = document.getElementById("search").value.toLowerCase();
    const rows = document.querySelectorAll("#tabelData tr");
    rows.forEach(row=>{
        const nama = row.children[0].textContent.toLowerCase();
        row.style.display = nama.includes(keyword) ? "" : "none";
    });
}

/* ===============================
   RESET FORM
=================================*/
function resetForm(){
    document.getElementById("nama").value="";
    document.getElementById("kelas").value="";
    document.getElementById("sikap").value="";
    document.getElementById("pengetahuan").value="";
    document.getElementById("keterampilan").value="";
}

/* ===============================
   NOTIFICATION
=================================*/
function showNotif(message,type){
    const notif = document.getElementById("notif");
    notif.textContent = message;
    notif.className = `notification show ${type}`;
    setTimeout(()=>{notif.classList.remove("show");},3000);
}

renderTable();
</script>

</body>
</html>
