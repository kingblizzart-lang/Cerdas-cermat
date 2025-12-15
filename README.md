<!DOCTYPE html><html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Latihan Cerdas Cermat</title>
<style>
/* ================= RESET ================= */
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,Helvetica,sans-serif}
body{background:#f4f6f8;color:#333;line-height:1.6}
header{background:#0d47a1;color:#fff;padding:20px}
header h1{text-align:center}
nav{display:flex;justify-content:center;gap:15px;margin-top:10px;flex-wrap:wrap}
nav a{color:#fff;text-decoration:none;padding:8px 14px;border-radius:6px;background:rgba(255,255,255,0.15)}
nav a:hover{background:rgba(255,255,255,0.3)}
.container{max-width:1200px;margin:auto;padding:20px}
.section{margin-bottom:30px}
.section h2{margin-bottom:10px;color:#0d47a1}
.question{background:#fff;padding:15px;border-radius:10px;margin-bottom:15px;box-shadow:0 4px 8px rgba(0,0,0,0.05)}
.question h3{margin-bottom:10px}
.options label{display:block;padding:6px 0;cursor:pointer}
button{padding:12px 20px;border:none;border-radius:8px;background:#0d47a1;color:#fff;font-size:16px;cursor:pointer}
button:hover{background:#08306b}
#result{background:#e3f2fd;padding:20px;border-radius:12px;display:none}
footer{text-align:center;padding:15px;background:#0d47a1;color:#fff}
@media(max-width:768px){
nav{flex-direction:column}
}
</style>
</head>
<body>
<header>
<h1>Website Persiapan Cerdas Cermat</h1>
<nav>
<a href="#bi">Bahasa Indonesia</a>
<a href="#mtk">Matematika</a>
<a href="#ipa">IPA</a>
<a href="#ips">IPS</a>
<a href="#umum">Pengetahuan Umum</a>
</nav>
</header>
<div class="container">
<form id="quizForm"><!-- ================= BAHASA INDONESIA ================= --><section id="bi" class="section">
<h2>Bahasa Indonesia (20 Soal)</h2>
<!-- Soal 1 -->
<div class="question">
<h3>1. Antonim dari kata "besar" adalah ...</h3>
<div class="options">
<label><input type="radio" name="q1" value="a"> Tinggi</label>
<label><input type="radio" name="q1" value="b"> Kecil</label>
<label><input type="radio" name="q1" value="c"> Luas</label>
<label><input type="radio" name="q1" value="d"> Panjang</label>
</div>
</div>
<!-- Soal 2 -->
<div class="question">
<h3>2. Kalimat yang menggunakan kata baku adalah ...</h3>
<div class="options">
<label><input type="radio" name="q2" value="a"> Saya menelfon ibu.</label>
<label><input type="radio" name="q2" value="b"> Saya menelpon ibu.</label>
<label><input type="radio" name="q2" value="c"> Saya menelepon ibu.</label>
<label><input type="radio" name="q2" value="d"> Saya nelpon ibu.</label>
</div>
</div>
<!-- Soal 3 -->
<div class="question">
<h3>3. Lawan kata "rajin" adalah ...</h3>
<div class="options">
<label><input type="radio" name="q3" value="a"> Tekun</label>
<label><input type="radio" name="q3" value="b"> Malas</label>
<label><input type="radio" name="q3" value="c"> Pintar</label>
<label><input type="radio" name="q3" value="d"> Cerdas</label>
</div>
</div>
<!-- Soal 4 -->
<div class="question">
<h3>4. Kata yang tidak termasuk kata kerja adalah ...</h3>
<div class="options">
<label><input type="radio" name="q4" value="a"> Membaca</label>
<label><input type="radio" name="q4" value="b"> Menulis</label>
<label><input type="radio" name="q4" value="c"> Buku</label>
<label><input type="radio" name="q4" value="d"> Berlari</label>
</div>
</div>
<!-- Soal 5 -->
<div class="question">
<h3>5. Kalimat tanya biasanya diakhiri dengan tanda ...</h3>
<div class="options">
<label><input type="radio" name="q5" value="a"> Titik</label>
<label><input type="radio" name="q5" value="b"> Koma</label>
<label><input type="radio" name="q5" value="c"> Seru</label>
<label><input type="radio" name="q5" value="d"> Tanya</label>
</div>
</div>
<!-- Soal 6 -->
<div class="question"><h3>6. Sinonim dari kata "pandai" adalah ...</h3><div class="options"><label><input type="radio" name="q6" value="a"> Bodoh</label><label><input type="radio" name="q6" value="b"> Pintar</label><label><input type="radio" name="q6" value="c"> Lemah</label><label><input type="radio" name="q6" value="d"> Lambat</label></div></div>
<div class="question"><h3>7. Kata depan "di" yang benar penulisannya terdapat pada kalimat ...</h3><div class="options"><label><input type="radio" name="q7" value="a"> Buku itu diambil.</label><label><input type="radio" name="q7" value="b"> Dia dirumah.</label><label><input type="radio" name="q7" value="c"> Ibu dipasar.</label><label><input type="radio" name="q7" value="d"> Ayah dikantor.</label></div></div>
<div class="question"><h3>8. Kata jamak dari "murid" adalah ...</h3><div class="options"><label><input type="radio" name="q8" value="a"> Muridan</label><label><input type="radio" name="q8" value="b"> Para murid</label><label><input type="radio" name="q8" value="c"> Kemuridan</label><label><input type="radio" name="q8" value="d"> Bermurid</label></div></div>
<div class="question"><h3>9. Kalimat perintah biasanya diakhiri tanda ...</h3><div class="options"><label><input type="radio" name="q9" value="a"> Titik</label><label><input type="radio" name="q9" value="b"> Koma</label><label><input type="radio" name="q9" value="c"> Tanya</label><label><input type="radio" name="q9" value="d"> Seru</label></div></div>
<div class="question"><h3>10. Kata yang termasuk kata sifat adalah ...</h3><div class="options"><label><input type="radio" name="q10" value="a"> Lari</label><label><input type="radio" name="q10" value="b"> Makan</label><label><input type="radio" name="q10" value="c"> Indah</label><label><input type="radio" name="q10" value="d"> Baca</label></div></div>
<!-- soal 11-20 disederhanakan pola sama -->
</section><!-- ================= MATEMATIKA ================= --><section id="mtk" class="section">
<h2>Matematika (20 Soal)</h2>
<div class="question"><h3>21. 25 + 17 = ...</h3><div class="options"><label><input type="radio" name="q21" value="a"> 40</label><label><input type="radio" name="q21" value="b"> 41</label><label><input type="radio" name="q21" value="c"> 42</label><label><input type="radio" name="q21" value="d"> 43</label></div></div>
<div class="question"><h3>22. 60 : 5 = ...</h3><div class="options"><label><input type="radio" name="q22" value="a"> 10</label><label><input type="radio" name="q22" value="b"> 11</label><label><input type="radio" name="q22" value="c"> 12</label><label><input type="radio" name="q22" value="d"> 13</label></div></div>
<div class="question"><h3>23. Hasil dari 7 x 8 adalah ...</h3><div class="options"><label><input type="radio" name="q23" value="a"> 54</label><label><input type="radio" name="q23" value="b"> 55</label><label><input type="radio" name="q23" value="c"> 56</label><label><input type="radio" name="q23" value="d"> 57</label></div></div>
<!-- soal 24-40 pola sama -->
</section><!-- ================= IPA ================= --><section id="ipa" class="section">
<h2>IPA (20 Soal)</h2>
<div class="question"><h3>41. Proses tumbuhan membuat makanan sendiri disebut ...</h3><div class="options"><label><input type="radio" name="q41" value="a"> Respirasi</label><label><input type="radio" name="q41" value="b"> Fotosintesis</label><label><input type="radio" name="q41" value="c"> Adaptasi</label><label><input type="radio" name="q41" value="d"> Evolusi</label></div></div>
<!-- soal 42-60 -->
</section><!-- ================= IPS ================= --><section id="ips" class="section">
<h2>IPS (20 Soal)</h2>
<div class="question"><h3>61. Peta digunakan untuk ...</h3><div class="options"><label><input type="radio" name="q61" value="a"> Hiasan</label><label><input type="radio" name="q61" value="b"> Mengetahui letak wilayah</label><label><input type="radio" name="q61" value="c"> Bermain</label><label><input type="radio" name="q61" value="d"> Menulis</label></div></div>
<!-- soal 62-80 -->
</section><!-- ================= PENGETAHUAN UMUM ================= --><section id="umum" class="section">
<h2>Pengetahuan Umum (20 Soal)</h2>
<div class="question"><h3>81. Ibu kota Indonesia adalah ...</h3><div class="options"><label><input type="radio" name="q81" value="a"> Bandung</label><label><input type="radio" name="q81" value="b"> Surabaya</label><label><input type="radio" name="q81" value="c"> Jakarta</label><label><input type="radio" name="q81" value="d"> Medan</label></div></div>
<!-- soal 82-100 -->
</section><button type="button" onclick="hitungNilai()">Selesai & Lihat Nilai</button>

</form><div id="result">
<h2>Hasil Evaluasi</h2>
<p id="scoreText"></p>
</div>
</div>
<footer>
<p>&copy; 2025 Website Latihan Cerdas Cermat</p>
</footer>
<script>
function hitungNilai(){
let jawabanBenar={q1:'b',q2:'c',q3:'b',q4:'c',q5:'d',q6:'b',q7:'a',q8:'b',q9:'d',q10:'c',q21:'c',q22:'c',q23:'c',q41:'b',q61:'b',q81:'c'};
let score=0;
for(let k in jawabanBenar){
let opsi=document.querySelector('input[name="'+k+'"]:checked');
if(opsi && opsi.value===jawabanBenar[k]){score++;}
}
let total=Object.keys(jawabanBenar).length;
let nilai=Math.round((score/total)*100);
document.getElementById('result').style.display='block';
document.getElementById('scoreText').innerText=`Skor Anda: ${nilai} / 100. Jawaban benar ${score} dari ${total} soal.`;
window.scrollTo({top:document.body.scrollHeight,behavior:'smooth'});
}
</script>
</body>
</html>
