<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>48-Maktab | Nurafshon</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: #f5f7fb;
}

/* HEADER */
header {
    background: linear-gradient(135deg, #6a11cb, #2575fc);
    color: white;
    padding: 100px 20px;
    text-align: center;
    animation: fadeIn 2s ease;
}

header h1 {
    font-size: 45px;
    margin: 0;
}

/* SECTION */
section {
    max-width: 1000px;
    margin: auto;
    padding: 20px;
}

/* CARD */
.card {
    background: white;
    margin: 20px 0;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.1);
    transform: translateY(50px);
    opacity: 0;
    animation: slideUp 1s forwards;
}

/* IMAGE */
.school-img {
    width: 100%;
    border-radius: 10px;
    margin-top: 15px;
}

/* BUTTON */
.btn {
    padding: 12px 18px;
    margin: 8px;
    border: none;
    border-radius: 8px;
    background: #6a11cb;
    color: white;
    cursor: pointer;
}

.btn:hover {
    background: #4e0fa3;
}

/* INFO */
.info {
    display: none;
    margin-top: 10px;
    padding: 12px;
    background: #eef1ff;
    border-radius: 6px;
}

/* FORM */
input, textarea {
    width: 100%;
    padding: 10px;
    margin-top: 10px;
    border-radius: 6px;
    border: 1px solid #ccc;
}

/* ANIMATIONS */
@keyframes fadeIn {
    from {opacity:0;}
    to {opacity:1;}
}

@keyframes slideUp {
    to {
        transform: translateY(0);
        opacity: 1;
    }
}

/* FOOTER */
footer {
    background: #111;
    color: white;
    text-align: center;
    padding: 15px;
}
</style>

</head>
<body>

<header>
    <h1>🏫 48-Maktab</h1>
    <p>Nurafshon shahridagi zamonaviy ta’lim maskani</p>
</header>

<section>

<div class="card">
    <h2>Maktab haqida</h2>
    <p>
        48-sonli umumiy o‘rta ta’lim maktabi Toshkent viloyati Nurafshon shahrida joylashgan.
        Maktab 2007-yilda tashkil etilgan bo‘lib, 1300+ o‘quvchilar tahsil oladi.
        Direktor: Xasanova Muhabbat Omonovna.
    </p>

    <!-- REAL SCHOOL IMAGE -->
    <img class="school-img" src="https://images.unsplash.com/photo-1580587771525-78b9dba3b914" alt="School">
</div>

<div class="card">
    <h2>Faoliyat</h2>
    <p>
        Maktabda “Kelajak soati”, sport musobaqalari va turli tadbirlar muntazam o‘tkaziladi.
        O‘quvchilar turli tanlovlarda faol qatnashadi va yuqori natijalarga erishmoqda.
    </p>

    <img class="school-img" src="https://images.unsplash.com/photo-1600195077075-7c815f540a3c" alt="Students">
</div>

<div class="card">
    <h2>Bog‘lanish</h2>

    <button class="btn" onclick="showPhone()">📞 Telefon</button>
    <button class="btn" onclick="showAddress()">📍 Manzil</button>

    <div id="phone" class="info">
        📞 993370424
    </div>

    <div id="address" class="info">
        📍 Toshkent viloyati, Nurafshon shahri
    </div>
</div>

<div class="card">
    <h2>Biz bilan bog‘laning</h2>

    <form onsubmit="sendMessage(event)">
        <input type="text" placeholder="Ismingiz" required>
        <input type="email" placeholder="Email" required>
        <textarea placeholder="Xabaringiz..." rows="4" required></textarea>
        <button class="btn">Yuborish</button>
    </form>

    <p id="msg" style="color: green;"></p>
</div>

<div class="card">
    <h2>Joylashuv</h2>

    <iframe 
        src="https://maps.google.com/maps?q=Nurafshon&t=&z=13&output=embed"
        width="100%" height="300" style="border:0;">
    </iframe>
</div>

</section>

<footer>
    <p>© 2026 48-Maktab | Nurafshon</p>
</footer>

<script>
function showPhone() {
    document.getElementById("phone").style.display = "block";
    document.getElementById("address").style.display = "none";
}

function showAddress() {
    document.getElementById("address").style.display = "block";
    document.getElementById("phone").style.display = "none";
}

function sendMessage(e) {
    e.preventDefault();
    document.getElementById("msg").innerText = "Xabar yuborildi ✅";
}
</script>

</body>
</html>
