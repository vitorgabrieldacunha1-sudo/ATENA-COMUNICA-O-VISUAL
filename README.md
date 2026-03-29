# ATENA-COMUNICA-O-VISUAL
Uma empresa que trabalha tanto com fachada quanto com qualquer área da comunicação visual 
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Atena Comunicação Visual</title>

<style>
body {
    margin: 0;
    font-family: 'Arial', sans-serif;
    background: #0a0a0a;
    color: #fff;
}

/* HEADER */
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 50px;
    background: #000;
}

header img {
    height: 50px;
}

/* BANNER */
.banner {
    height: 90vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background: linear-gradient(to bottom, #000, #111);
    text-align: center;
}

.banner h1 {
    font-size: 50px;
    color: gold;
}

.banner p {
    font-size: 20px;
    max-width: 600px;
}

.btn {
    margin-top: 20px;
    background: gold;
    color: #000;
    padding: 15px 30px;
    text-decoration: none;
    font-weight: bold;
    border-radius: 5px;
}

/* SERVIÇOS */
.section {
    padding: 80px 20px;
    text-align: center;
}

.cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
}

.card {
    background: #1a1a1a;
    margin: 15px;
    padding: 25px;
    width: 260px;
    border-radius: 10px;
    transition: 0.3s;
}

.card:hover {
    transform: scale(1.05);
}

/* PORTFÓLIO */
.gallery {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
}

.gallery img {
    width: 300px;
    margin: 10px;
    border-radius: 10px;
}

/* FOOTER */
footer {
    background: #000;
    padding: 30px;
    text-align: center;
}

/* WHATSAPP */
.whatsapp {
    position: fixed;
    right: 20px;
    bottom: 20px;
    background: #25d366;
    color: white;
    padding: 18px;
    border-radius: 50%;
    font-size: 22px;
    text-decoration: none;
}
</style>
</head>

<body>

<header>
    <img src="logo.png" alt="Atena Comunicação Visual">
</header>

<section class="banner">
    <h1>Impacto Visual de Verdade</h1>
    <p>Fachadas, envelopamentos, ACM e soluções completas para destacar sua empresa</p>
    <a href="#contato" class="btn">Solicitar Orçamento</a>
</section>

<section class="section">
    <h2>Serviços</h2>
    <div class="cards">
        <div class="card">Fachadas Comerciais</div>
        <div class="card">Letreiros em ACM</div>
        <div class="card">Envelopamento de Veículos</div>
        <div class="card">Banners e Adesivos</div>
        <div class="card">Comunicação Interna</div>
    </div>
</section>

<section class="section">
    <h2>Portfólio</h2>
    <div class="gallery">
        <img src="trabalho1.jpg">
    </div>
</section>

<section class="section">
    <h2>Sobre a Atena</h2>
    <p>Somos especialistas em transformar marcas em presença forte no mercado. Trabalhamos com qualidade, agilidade e acabamento profissional.</p>
</section>

<section class="section" id="contato">
    <h2>Contato</h2>
    <p>Fale direto com a gente no WhatsApp</p>
    <a class="btn" href="https://wa.me/SEUNUMERO">Chamar Agora</a>
</section>

<footer>
    <p>© Atena Comunicação Visual - Todos os direitos reservados</p>
</footer>

<a class="whatsapp" href="https://wa.me/SEUNUMERO">💬</a>

</body>
</html>
