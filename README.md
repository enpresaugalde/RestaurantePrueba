<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Asador La Brasa</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
scroll-behavior:smooth;
}

body{
background:#fafafa;
color:#333;
}

.hero{
height:100vh;
background:
linear-gradient(rgba(0,0,0,.55),rgba(0,0,0,.55)),
url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4');
background-size:cover;
background-position:center;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
color:white;
padding:20px;
}

.hero-content h1{
font-size:4rem;
margin-bottom:20px;
}

.hero-content p{
font-size:1.2rem;
margin-bottom:30px;
}

.btn{
background:#d35400;
padding:15px 35px;
border-radius:50px;
text-decoration:none;
color:white;
font-weight:600;
transition:.3s;
}

.btn:hover{
transform:translateY(-3px);
}

nav{
position:fixed;
top:0;
width:100%;
background:white;
padding:15px;
display:flex;
justify-content:center;
gap:30px;
box-shadow:0 2px 10px rgba(0,0,0,.1);
z-index:1000;
}

nav a{
text-decoration:none;
color:#333;
font-weight:600;
}

section{
padding:100px 10%;
}

.section-title{
text-align:center;
margin-bottom:50px;
font-size:2.5rem;
}

.about{
display:grid;
grid-template-columns:1fr 1fr;
gap:50px;
align-items:center;
}

.about img{
width:100%;
border-radius:15px;
}

.menu{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.card{
background:white;
padding:25px;
border-radius:15px;
box-shadow:0 5px 15px rgba(0,0,0,.08);
transition:.3s;
}

.card:hover{
transform:translateY(-5px);
}

.price{
color:#d35400;
font-size:1.2rem;
font-weight:bold;
margin-top:10px;
}

.contact{
text-align:center;
background:#222;
color:white;
}

.contact p{
margin:10px 0;
}

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
background:#25D366;
color:white;
padding:15px 20px;
border-radius:50px;
text-decoration:none;
font-weight:bold;
}

footer{
background:#111;
color:white;
text-align:center;
padding:20px;
}

@media(max-width:768px){

.hero-content h1{
font-size:2.5rem;
}

.about{
grid-template-columns:1fr;
}

}

</style>
</head>

<body>

<nav>
<a href="#inicio">Inicio</a>
<a href="#nosotros">Nosotros</a>
<a href="#menu">Menú</a>
<a href="#contacto">Contacto</a>
</nav>

<section class="hero" id="inicio">

<div class="hero-content">

<h1>Asador La Brasa</h1>

<p>Auténtica cocina tradicional y carnes a la brasa</p>

<a href="#menu" class="btn">Ver Menú</a>

</div>

</section>

<section id="nosotros">

<h2 class="section-title">Nuestra Historia</h2>

<div class="about">

<img src="https://images.unsplash.com/photo-1552566626-52f8b828add9?w=1200" alt="Restaurante">

<div>

<p>
Desde hace más de 20 años ofrecemos una experiencia gastronómica basada en ingredientes frescos, cocina tradicional y un ambiente familiar.
</p>

<br>

<p>
Especialistas en carnes a la brasa, pescados y productos locales.
</p>

</div>

</div>

</section>

<section id="menu">

<h2 class="section-title">Especialidades</h2>

<div class="menu">

<div class="card">
<h3>Chuletón Premium</h3>
<p>1kg de vacuno a la brasa.</p>
<div class="price">32€</div>
</div>

<div class="card">
<h3>Bacalao al Pil Pil</h3>
<p>Receta tradicional vasca.</p>
<div class="price">21€</div>
</div>

<div class="card">
<h3>Menú del Día</h3>
<p>Primer plato, segundo y postre.</p>
<div class="price">18€</div>
</div>

<div class="card">
<h3>Tarta de Queso</h3>
<p>Horneada diariamente.</p>
<div class="price">6€</div>
</div>

</div>

</section>

<section class="contact" id="contacto">

<h2 class="section-title">Contacto</h2>

<p>📍 Vitoria-Gasteiz</p>
<p>📞 945 000 000</p>
<p>✉️ info@asadorlabrasa.es</p>
<p>🕒 Martes a Domingo · 13:00 - 23:00</p>

</section>

<a class="whatsapp"
href="https://wa.me/34600000000"
target="_blank">
WhatsApp
</a>

<footer>

© 2026 Asador La Brasa

</footer>

</body>
</html>
