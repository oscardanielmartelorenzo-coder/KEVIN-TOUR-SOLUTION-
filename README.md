# KEVIN-TOUR-SOLUTION-
Una experiencia inolvidable 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kevin Tour Solution | Punta Cana</title>
<style>
/* Reset y básicos */
body, html {
    margin: 0;
    padding: 0;
    font-family: 'Arial', sans-serif;
}
a {text-decoration:none;}

/* Header con video */
header {
    position: relative;
    width: 100%;
    height: 100vh;
    overflow: hidden;
    color: white;
    text-align: center;
}
header video {
    width: 100%;
    height: 100%;
    object-fit: cover;
    position: absolute;
    top:0;
    left:0;
    z-index: 0;
    opacity: 0.6;
}
header .content {
    position: relative;
    z-index: 2;
    top: 50%;
    transform: translateY(-50%);
}
header h1 {
    font-size: 60px;
    margin-bottom: 15px;
    text-shadow: 2px 2px 10px rgba(0,0,0,0.7);
}
header p {
    font-size: 22px;
    text-shadow: 1px 1px 8px rgba(0,0,0,0.7);
}

/* Secciones */
section {
    padding: 60px 20px;
    max-width: 1200px;
    margin: auto;
}
.section-title {
    text-align:center;
    font-size:36px;
    margin-bottom:40px;
    color:#007bff;
}

/* Excursiones */
.tours {
    display:grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap:25px;
}
.card {
    background:white;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 6px 20px rgba(0,0,0,0.1);
    transition: transform 0.3s;
}
.card:hover {transform:translateY(-5px);}
.card img, .card video {
    width:100%;
    height:200px;
    object-fit:cover;
}
.card-content {padding:20px;}
.card-content h3 {margin:0;font-size:24px;color:#007bff;}
.card-content p {margin:10px 0;color:#555;}
.card-content .price {font-weight:bold;color:#25d366;font-size:20px;}
.card-content .btn {
    display:inline-block;
    margin-top:10px;
    padding:12px 20px;
    background:#25d366;
    color:white;
    border-radius:5px;
    font-weight:bold;
}
.card-content .btn:hover {background:#1ebe5d;}

/* Galería */
.gallery {
    display:grid;
    grid-template-columns: repeat(auto-fit, minmax(250px,1fr));
    gap:15px;
}
.gallery img, .gallery video {width:100%; border-radius:10px; object-fit:cover;}

/* Formulario */
.form {
    background:white;
    padding:30px;
    border-radius:15px;
    box-shadow:0 6px 20px rgba(0,0,0,0.1);
    margin-top:40px;
}
.form input, .form select, .form textarea {
    width:100%;
    padding:12px;
    margin-bottom:15px;
    border-radius:5px;
    border:1px solid #ccc;
}
.form button {
    background:#007bff;
    color:white;
    padding:14px;
    width:100%;
    border:none;
    border-radius:5px;
    font-size:16px;
}

/* Footer */
footer {
    background:#222;
    color:white;
    text-align:center;
    padding:25px;
}

/* WhatsApp flotante */
.whatsapp-float {
    position:fixed;
    bottom:20px;
    right:20px;
    background:#25d366;
    color:white;
    padding:18px;
    border-radius:50%;
    font-size:26px;
    text-decoration:none;
    box-shadow:0 4px 15px rgba(0,0,0,0.3);
}

/* Responsive */
@media(max-width:768px){
    header h1{font-size:42px;}
    header p{font-size:18px;}
}
</style>
</head>
<body>

<header>
    <video src="https://www.w3schools.com/howto/rain.mp4" autoplay muted loop></video>
    <div class="content">
        <h1>🌴 Kevin Tour Solution 🌴</h1>
        <p>Excursiones inolvidables en Punta Cana</p>
    </div>
</header>

<section id="about">
    <h2 class="section-title">Sobre Nosotros</h2>
    <p>En Kevin Tour Solution ofrecemos experiencias únicas en Punta Cana. Aventura, relax, cultura y diversión en cada excursión. Contamos con transporte, guías profesionales y atención personalizada.</p>
</section>

<section id="excursions">
    <h2 class="section-title">Excursiones Destacadas</h2>
    <div class="tours">
        <div class="card">
            <video src="https://www.w3schools.com/howto/rain.mp4" autoplay muted loop></video>
            <div class="card-content">
                <h3>Isla Saona</h3>
                <p>Catamarán, piscina natural, almuerzo y bebidas incluidas.</p>
                <p class="price">💵 80 USD / persona</p>
                <a class="btn" href="https://wa.me/18000000000?text=Hola%20quiero%20reservar%20Isla%20Saona">Reservar</a>
            </div>
        </div>
        <div class="card">
            <img src="https://images.unsplash.com/photo-1600373078908-6e8f6b7a9a6b">
            <div class="card-content">
                <h3>Buggies en la Selva</h3>
                <p>Aventura recorriendo cuevas, playas vírgenes y caminos rurales.</p>
                <p class="price">💵 65 USD / persona</p>
                <a class="btn" href="https://wa.me/18000000000?text=Hola%20quiero%20reservar%20Buggies">Reservar</a>
            </div>
        </div>
        <div class="card">
            <img src="https://images.unsplash.com/photo-1518837695005-2083093ee35b">
            <div class="card-content">
                <h3>Snorkel & Catamarán</h3>
                <p>Snorkel en arrecifes, barra libre y diversión garantizada.</p>
                <p class="price">💵 70 USD / persona</p>
                <a class="btn" href="https://wa.me/18000000000?text=Hola%20quiero%20reservar%20Snorkel">Reservar</a>
            </div>
        </div>
    </div>
</section>

<section id="gallery">
    <h2 class="section-title">Galería de Fotos y Videos</h2>
    <div class="gallery">
        <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e">
        <img src="https://images.unsplash.com/photo-1526481280698-1b6aaf5b2d3e">
        <video src="https://www.w3schools.com/howto/rain.mp4" autoplay muted loop></video>
        <img src="https://images.unsplash.com/photo-1519125323398-675f0ddb6308">
    </div>
</section>

<section id="reservation">
    <h2 class="section-title">Reserva tu Excursión</h2>
    <div class="form">
        <input type="text" placeholder="Nombre completo" required>
        <input type="tel" placeholder="Teléfono / WhatsApp" required>
        <select>
            <option>Seleccione excursión</option>
            <option>Isla Saona</option>
            <option>Buggies en la Selva</option>
            <option>Snorkel & Catamarán</option>
        </select>
        <input type="date">
        <textarea placeholder="Mensaje adicional"></textarea>
        <button>Enviar solicitud</button>
    </div>
</section>

<footer>
    <p>📍 Punta Cana, República Dominicana</p>
    <p>© 2026 Kevin Tour Solution</p>
</footer>

<a class="whatsapp-float" href="https://wa.me/18000000000">💬</a>

</body>
</html>
