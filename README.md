# ARMH
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ARMH</title>

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#081427;
    color:white;
}

header{
    position:fixed;
    width:100%;
    top:0;
    background:rgba(0,0,0,0.4);
    backdrop-filter:blur(10px);
    padding:20px 8%;
    display:flex;
    justify-content:space-between;
    align-items:center;
    z-index:1000;
}

.logo{
    font-size:30px;
    font-weight:bold;
    color:#D4AF37;
}

nav a{
    color:white;
    text-decoration:none;
    margin-left:25px;
    transition:.3s;
}

nav a:hover{
    color:#D4AF37;
}

.hero{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    background:linear-gradient(rgba(0,0,0,.6),rgba(0,0,0,.6)),
    url('https://images.unsplash.com/photo-1511707171634-5f897ff02aa9');
    background-size:cover;
    background-position:center;
}

.hero-content h1{
    font-size:80px;
    color:#D4AF37;
}

.hero-content p{
    margin-top:15px;
    font-size:22px;
}

.btn{
    display:inline-block;
    margin-top:30px;
    padding:15px 35px;
    background:#D4AF37;
    color:black;
    text-decoration:none;
    border-radius:30px;
    font-weight:bold;
    transition:.3s;
}

.btn:hover{
    transform:scale(1.05);
}

section{
    padding:100px 8%;
}

.section-title{
    text-align:center;
    font-size:40px;
    color:#D4AF37;
    margin-bottom:50px;
}

.products{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}

.card{
    background:#102343;
    border-radius:20px;
    padding:25px;
    transition:.3s;
}

.card:hover{
    transform:translateY(-8px);
    box-shadow:0 0 20px rgba(212,175,55,.5);
}

.card h3{
    color:#D4AF37;
    margin-bottom:10px;
}

.price{
    margin-top:15px;
    font-size:20px;
    font-weight:bold;
}

footer{
    text-align:center;
    padding:40px;
    background:#050c18;
}

</style>
</head>

<body>

<header>
    <div class="logo">ARMH</div>

    <nav>
        <a href="#audio">Audio</a>
        <a href="#perfumes">Perfumes</a>
        <a href="#ropa">Ropa</a>
        <a href="#gorras">Gorras</a>
        <a href="#tenis">Tenis</a>
    </nav>
</header>

<section class="hero">
    <div class="hero-content">
        <h1>ARMH</h1>
        <p>Tecnología, moda y exclusividad.</p>
        <a href="#audio" class="btn">Explorar Colección</a>
    </div>
</section>

<section id="audio">
    <h2 class="section-title">Audio Premium</h2>

    <div class="products">

        <div class="card">
            <h3>AirPods Max</h3>
            <p>Calidad premium Apple.</p>
            <div class="price">$6,000</div>
        </div>

        <div class="card">
            <h3>XAIR Max Premium</h3>
            <p>Edición premium.</p>
            <div class="price">$9,000</div>
        </div>

        <div class="card">
            <h3>Beats Studio Pro</h3>
            <div class="price">$4,000</div>
        </div>

        <div class="card">
            <h3>Bose K50 Ultra</h3>
            <div class="price">$3,000</div>
        </div>

        <div class="card">
            <h3>AirPods 4G</h3>
            <div class="price">$3,000</div>
        </div>

        <div class="card">
            <h3>Galaxy Buds 3</h3>
            <div class="price">$1,500</div>
        </div>

    </div>
</section>

<section id="perfumes">
    <h2 class="section-title">Perfumes Exclusivos</h2>

    <div class="products">

        <div class="card">
            <h3>Creed Aventus</h3>
            <div class="price">Desde $3,000</div>
        </div>

        <div class="card">
            <h3>Xerjoff</h3>
            <div class="price">Desde $3,000</div>
        </div>

        <div class="card">
            <h3>Valentino</h3>
            <div class="price">Desde $3,000</div>
        </div>

        <div class="card">
            <h3>Jean Paul Gaultier</h3>
            <div class="price">Desde $3,000</div>
        </div>

        <div class="card">
            <h3>212</h3>
            <div class="price">Desde $3,000</div>
        </div>

    </div>
</section>

<section id="ropa">
    <h2 class="section-title">Streetwear</h2>

    <div class="products">

        <div class="card">
            <h3>ESSENTIALS Light Oatmeal</h3>
            <div class="price">$2,400</div>
        </div>

        <div class="card">
            <h3>Sudadera ALO</h3>
            <div class="price">$3,700</div>
        </div>

        <div class="card">
            <h3>ESSENTIALS Playera</h3>
            <div class="price">$1,400</div>
        </div>

    </div>
</section>

<section id="gorras">
    <h2 class="section-title">Gorras Premium</h2>

    <div class="products">

        <div class="card">
            <h3>Barbas Hats</h3>
            <div class="price">$2,500</div>
        </div>

        <div class="card">
            <h3>DANDY Hats</h3>
            <div class="price">$2,500</div>
        </div>

    </div>
</section>

<section id="tenis">
    <h2 class="section-title">Sneakers</h2>

    <div class="products">

        <div class="card">
            <h3>Modelos Seleccionados</h3>
            <div class="price">$1,750 - $2,350</div>
        </div>

    </div>
</section>

<footer>
    <h3>ARMH © 2026</h3>
    <p>Tecnología, moda y exclusividad.</p>
</footer>

</body>
</html>
