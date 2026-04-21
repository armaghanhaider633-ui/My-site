# My-site<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>EDITING SERVICES</title>

<!-- Google Font -->
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;500;700&display=swap" rel="stylesheet">

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:'Montserrat', sans-serif;
}

body{
  overflow-x:hidden;
  color:white;
  background:#000;
}

/* 3D Canvas Background */
#bg{
  position:fixed;
  top:0;
  left:0;
  z-index:-1;
}

/* Navigation */
nav{
  position:fixed;
  top:0;
  width:100%;
  padding:20px 60px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  background:rgba(0,0,0,0.4);
  backdrop-filter:blur(10px);
}

nav h1{
  font-size:20px;
  letter-spacing:2px;
}

nav a{
  color:white;
  text-decoration:none;
  margin-left:20px;
  font-weight:300;
}

/* Hero Section */
.hero{
  height:100vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
}

.hero h2{
  font-size:60px;
  letter-spacing:4px;
  font-weight:700;
}

.hero p{
  margin-top:15px;
  font-size:18px;
  opacity:0.8;
}

.btn{
  margin-top:25px;
  padding:12px 25px;
  border:1px solid white;
  background:transparent;
  color:white;
  cursor:pointer;
  transition:0.3s;
}

.btn:hover{
  background:white;
  color:black;
}

/* Services */
.services{
  padding:100px 60px;
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:30px;
}

.card{
  padding:25px;
  background:rgba(255,255,255,0.05);
  border:1px solid rgba(255,255,255,0.1);
  backdrop-filter:blur(10px);
  border-radius:12px;
  transition:0.3s;
}

.card:hover{
  transform:translateY(-10px);
  background:rgba(255,255,255,0.1);
}

.card h3{
  margin-bottom:10px;
}

/* Footer */
footer{
  text-align:center;
  padding:30px;
  opacity:0.6;
}
</style>
</head>

<body>

<canvas id="bg"></canvas>

<!-- NAV -->
<nav>
  <h1>EDITING SERVICES</h1>
  <div>
    <a href="#">Home</a>
    <a href="#services">Services</a>
    <a href="#">Contact</a>
  </div>
</nav>

<!-- HERO -->
<section class="hero">
  <h2>PROFESSIONAL VIDEO & PHOTO EDITING</h2>
  <p>High quality editing services for creators, brands & businesses</p>
  <button class="btn">Get Started</button>
</section>

<!-- SERVICES -->
<section class="services" id="services">
  <div class="card">
    <h3>🎬 Video Editing</h3>
    <p>Cinematic cuts, reels, YouTube videos, and ads.</p>
  </div>

  <div class="card">
    <h3>📸 Photo Editing</h3>
    <p>Retouching, color grading, and professional enhancement.</p>
  </div>

  <div class="card">
    <h3>🎨 Motion Graphics</h3>
    <p>Animations, intros, and visual effects.</p>
  </div>

  <div class="card">
    <h3>⚡ Fast Delivery</h3>
    <p>Quick turnaround with premium quality results.</p>
  </div>
</section>

<footer>
  © 2026 EDITING SERVICES. All rights reserved.
</footer>

<!-- THREE.JS 3D BACKGROUND -->
<script src="https://cdn.jsdelivr.net/npm/three@0.157.0/build/three.min.js"></script>

<script>
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({
  canvas: document.querySelector("#bg"),
  alpha:true
});

renderer.setSize(window.innerWidth, window.innerHeight);
camera.position.z = 5;

// Particles
const particlesGeometry = new THREE.BufferGeometry();
const particlesCount = 1500;

const posArray = new Float32Array(particlesCount * 3);

for(let i=0;i<particlesCount*3;i++){
  posArray[i] = (Math.random() - 0.5) * 10;
}

particlesGeometry.setAttribute('position', new THREE.BufferAttribute(posArray, 3));

const particlesMaterial = new THREE.PointsMaterial({
  size:0.02,
  color:"#ffffff"
});

const particlesMesh = new THREE.Points(particlesGeometry, particlesMaterial);
scene.add(particlesMesh);

// Animation
function animate(){
  requestAnimationFrame(animate);
  particlesMesh.rotation.y += 0.001;
  particlesMesh.rotation.x += 0.0005;
  renderer.render(scene, camera);
}

animate();

// Responsive
window.addEventListener("resize", ()=>{
  renderer.setSize(window.innerWidth, window.innerHeight);
  camera.aspect = window.innerWidth/window.innerHeight;
  camera.updateProjectionMatrix();
});
</script>

</body>
</html>
