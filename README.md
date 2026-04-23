# amrit-site
my first website project hosted in github pages.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hexagon Cafe & Restro</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:'Poppins', sans-serif;
}

body{
  background:#0f0f0f;
  color:white;
  scroll-behavior:smooth;
}

/* NAVBAR */
nav{
  position:fixed;
  width:100%;
  display:flex;
  justify-content:space-between;
  padding:20px 50px;
  background:rgba(0,0,0,0.6);
  backdrop-filter:blur(10px);
  z-index:1000;
}

nav h1{
  color:#ff9800;
}

nav ul{
  display:flex;
  list-style:none;
}

nav ul li{
  margin-left:20px;
}

nav ul li a{
  color:white;
  text-decoration:none;
  transition:0.3s;
}

nav ul li a:hover{
  color:#ff9800;
}

/* MOBILE MENU */
.menu-toggle{
  display:none;
  font-size:25px;
  cursor:pointer;
}

/* HERO */
.hero{
  height:100vh;
  display:flex;
  align-items:center;
  justify-content:center;
  flex-direction:column;
  text-align:center;
  background:linear-gradient(rgba(0,0,0,0.7),rgba(0,0,0,0.8)),
  url('https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb');
  background-size:cover;
  background-position:center;
}

.hero h1{
  font-size:60px;
  color:#ff9800;
}

.hero p{
  margin-top:10px;
  font-size:20px;
}

.btn{
  margin-top:20px;
  padding:12px 30px;
  background:#ff9800;
  border:none;
  cursor:pointer;
  font-weight:bold;
}

section{
  padding:80px 50px;
  text-align:center;
}

/* GLASS CARD */
.glass{
  background:rgba(255,255,255,0.05);
  backdrop-filter:blur(10px);
  border-radius:15px;
  padding:20px;
  transition:0.4s;
}

.glass:hover{
  transform:scale(1.05);
}

/* GRID */
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:20px;
  margin-top:30px;
}

/* MENU */
.menu-item{
  display:flex;
  justify-content:space-between;
  margin:10px 0;
  border-bottom:1px solid #333;
}

/* GALLERY */
.gallery img{
  width:100%;
  border-radius:10px;
  transition:0.4s;
}

.gallery img:hover{
  transform:scale(1.1);
}

/* FORM */
form{
  max-width:500px;
  margin:auto;
}

input, textarea{
  width:100%;
  padding:10px;
  margin:10px 0;
  border:none;
  border-radius:5px;
}

/* FOOTER */
footer{
  background:#000;
  padding:20px;
  text-align:center;
}

/* SCROLL ANIMATION */
.hidden{
  opacity:0;
  transform:translateY(40px);
  transition:1s;
}

.show{
  opacity:1;
  transform:translateY(0);
}

/* RESPONSIVE */
@media(max-width:768px){
  nav ul{
    display:none;
    flex-direction:column;
    background:#000;
    position:absolute;
    top:60px;
    right:0;
    width:200px;
  }

  nav ul.active{
    display:flex;
  }

  .menu-toggle{
    display:block;
  }
}
</style>
</head>

<body>

<nav>
  <h1>Hexagon Cafe</h1>
  <div class="menu-toggle" onclick="toggleMenu()">☰</div>
  <ul id="menu">
    <li><a href="#about">About</a></li>
    <li><a href="#offer">Offer</a></li>
    <li><a href="#menuSec">Menu</a></li>
    <li><a href="#gallery">Gallery</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<div class="hero">
  <h1>Hexagon Cafe & Restro</h1>
  <p>Luxury Taste • Cozy Vibes</p>
  <button class="btn">Reserve Now</button>
</div>

<section id="about" class="hidden">
  <h2>About Us</h2>
  <p>Cozy modern cafe in Butwal offering comfort, style, and great food.</p>
</section>

<section id="offer" class="hidden">
  <h2>What We Offer</h2>
  <div class="grid">
    <div class="glass">☕ Coffee</div>
    <div class="glass">🍔 Fast Food</div>
    <div class="glass">🍜 Nepali Food</div>
    <div class="glass">💸 Affordable Meals</div>
  </div>
</section>

<section id="menuSec" class="hidden">
  <h2>Menu</h2>
  <div class="menu-item"><span>Chowmein</span><span>Rs.50</span></div>
  <div class="menu-item"><span>Momo</span><span>Rs.120</span></div>
  <div class="menu-item"><span>Burger</span><span>Rs.150</span></div>
  <div class="menu-item"><span>Coffee</span><span>Rs.100</span></div>
</section>

<section id="gallery" class="hidden">
  <h2>Gallery</h2>
  <div class="grid gallery">
    <img src="https://images.unsplash.com/photo-1555992336-03a23c7b20ee">
    <img src="https://images.unsplash.com/photo-1521017432531-fbd92d768814">
    <img src="https://images.unsplash.com/photo-1509042239860-f550ce710b93">
  </div>
</section>

<section id="contact" class="hidden">
  <h2>Book a Table</h2>
  <form>
    <input type="text" placeholder="Your Name">
    <input type="email" placeholder="Your Email">
    <textarea placeholder="Message"></textarea>
    <button class="btn">Send</button>
  </form>
</section>

<footer>
  <p>© 2026 Hexagon Cafe | Premium Experience</p>
</footer>

<script>
function toggleMenu(){
  document.getElementById("menu").classList.toggle("active");
}

/* SCROLL ANIMATION */
const observer = new IntersectionObserver(entries=>{
  entries.forEach(entry=>{
    if(entry.isIntersecting){
      entry.target.classList.add("show");
    }
  });
});

document.querySelectorAll(".hidden").forEach(el=>{
  observer.observe(el);
});
</script>

</body>
</html>
