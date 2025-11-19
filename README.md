<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Free Learning Course</title>

<!-- FontAwesome for social icons -->
<script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>

<style>
/* RESET */
* {margin:0; padding:0; box-sizing:border-box; font-family: Arial, sans-serif;}

/* BODY & THEME */
body {line-height:1.6; transition: background 0.3s, color 0.3s;}
body.light-mode {background:#f9f9f9; color:#333;}
body.dark-mode {background:#121212; color:#f0f0f0;}

/* NAVIGATION */
nav {
    background:#4CAF50; 
    padding:15px 20px; 
    display:flex; 
    justify-content:space-between; 
    align-items:center;
    position:sticky;
    top:0;
    z-index:100;
}
nav .logo {color:white; font-size:24px; font-weight:bold;}
nav ul {
    list-style:none; 
    display:flex;
}
nav ul li {margin:0 15px;}
nav ul li a {color:white; text-decoration:none; font-weight:bold; transition:0.3s;}
nav ul li a:hover {text-decoration:underline;}

/* HAMBURGER MENU */
.hamburger {display:none; font-size:28px; color:white; cursor:pointer;}
@media (max-width:768px){
    nav ul {display:none; flex-direction:column; background:#4CAF50; position:absolute; top:60px; right:0; width:200px;}
    nav ul.show {display:flex;}
    .hamburger {display:block;}
}

/* HERO */
.hero {
    background: url('images/course1.jpg') center/cover no-repeat;
    height:80vh; display:flex; flex-direction:column; justify-content:center; align-items:center;
    text-align:center; color:white; text-shadow:2px 2px 6px black;
}
.hero h1 {font-size:48px; animation:fadeIn 2s ease-in;}
.hero p {font-size:22px; margin-top:15px; animation:fadeIn 3s ease-in;}
@keyframes fadeIn {0%{opacity:0;}100%{opacity:1;}}


/* DARK MODE BUTTON */
#theme-toggle {padding:10px 20px; background:white; border:none; border-radius:5px; cursor:pointer; color:#4CAF50; font-weight:bold; margin-top:15px;}
body.dark-mode #theme-toggle {background:#333; color:#4CAF50;}



/* CONTAINER */
.container {max-width:1200px; margin:auto; padding:40px 20px;}

/* COURSES */
.courses-grid {display:grid; grid-template-columns:repeat(auto-fit, minmax(280px,1fr)); gap:25px;}
.course-card {background:white; border-radius:10px; overflow:hidden; box-shadow:0 4px 8px rgba(0,0,0,0.2); transition:0.3s;}
.course-card:hover {transform:translateY(-5px);}
.course-card img {width:100%; height:180px; object-fit:cover;}
.course-card h3 {padding:15px;}
body.dark-mode .course-card {background:#1e1e1e; box-shadow:0 4px 8px rgba(255,255,255,0.1);}


/* ABOUT */
.about p {margin-bottom:15px; font-size:18px; line-height:1.8;}


/* CONTACT FORM */
form {display:flex; flex-direction:column;}
input, textarea {margin-bottom:15px; padding:12px; border:1px solid #bbb; border-radius:5px;}
button {padding:12px; background:#4CAF50; color:white; border:none; cursor:pointer; border-radius:5px;}
button:hover {background:#45a049;}
body.dark-mode input, body.dark-mode textarea {background:#333; color:white; border:1px solid #555;}

/* FOOTER */
footer {background:#333; color:white; text-align:center; padding:25px 20px; margin-top:40px;}
footer a {color:white; margin:0 10px; font-size:20px;}
footer a:hover {color:#4CAF50;}
</style>
</head>
<body class="light-mode">

<!-- NAVIGATION -->
<nav>
    <div class="logo">Free Learning Course</div>
    <div class="hamburger" onclick="toggleMenu()">&#9776;</div>
    <ul id="nav-menu">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#courses">Courses</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</nav>


<!-- HERO -->

<!-- HERO SECTION -->
<div class="hero" id="home">
    <h1>Learn Anything For Free</h1>
    <p>High-quality courses to help you grow your skills.</p>
    <button id="theme-toggle" onclick="toggleTheme()">Toggle Dark/Light Mode</button>
</div>

<style>
.hero {
    background: url('https://ebz-static.s3.ap-south-1.amazonaws.com/easebuzz-static/online-courses.png') center/cover no-repeat;
    height: 80vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    color: white;
    text-shadow: 2px 2px 6px black;
}

.hero h1 {
    font-size: 48px;
    animation: fadeIn 2s ease-in;
}

.hero p {
    font-size: 22px;
    margin-top: 15px;
    animation: fadeIn 3s ease-in;
}

@keyframes fadeIn {
    0% { opacity: 0; }
    100% { opacity: 1; }
}

#theme-toggle {
    padding: 10px 20px;
    background: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    color: #4CAF50;
    font-weight: bold;
    margin-top: 15px;
}

/* Dark mode button colors */
body.dark-mode #theme-toggle {
    background: #333;
    color: #4CAF50;
}
</style>


<!-- ABOUT SECTION -->
<div class="container about" id="about">
    <h2>About Us</h2>
    <p>Free Learning Course is dedicated to providing high-quality, accessible education for everyone. Our platform offers courses in web development, data science, graphic design.</p>
    <p>We believe education should be free, interactive, and practical. Our team creates tutorials, guides, and resources to help you succeed in your learning journey.</p>
</div>

<!-- COURSES SECTION -->
<div class="container" id="courses">
    <h2>Our Courses</h2>
    <div class="courses-grid">
        <div class="course-card">
            <img src="https://techbuzz.com.pk/wp-content/uploads/2024/08/what-is-website-development.jpeg">
            <h3><a href="https://youtube.com/playlist?list=PLu0W_9lII9agiCUZYRsvtGTXdxkzPyItg&si=mll8LNq24S5Hq5F9">Web Development</a></h3>
        </div>
        <div class="course-card">
            <img src="data:image/jpeg;base64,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">
            <h3><a href="https://youtu.be/e_dv7GBHka8?si=eLd1105VMdJ0jQ3Z">Graphic Design</a></h3>
        </div>
        <div class="course-card">
            <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSs_MkmdkmV9owVJpnLXR8PIbi9NKmw9qTPng&s">
            <h3><a href="https://youtu.be/N2UPlYHmvmk?si=Oh2ePTNNBUHLpBXR">Data Science</a></h3>
        </div>
    
          <div class="course-card">
            <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ8Qlj41g6izqRswJQHNsjArkwhN24V9Say9zKBLSzgH_Dk19qLddZXSwqN9kb-n3uPhEk&usqp=CAU">
            <h3><a href="https://youtu.be/ie4oGI85SAE?si=Cqz_0J1pQKQMHPkU">Machine Learning</a></h3>
        </div>
        
        <div class="course-card">
            <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQA58mH1EAjc2uEChw2pMg-Lkm9iUhR1U6Fbw&s">
            <h3><a href="https://youtube.com/playlist?list=PLdOKnrf8EcP384Ilxra4UlK9BDJGwawg9&si=TRWsnsqN-kCsajuf">Complete Python course</a></h3>
        </div>


        <div class="course-card">
            <img src="https://media.licdn.com/dms/image/v2/D5612AQERw7-m6vjS8g/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1690116406938?e=2147483647&v=beta&t=Y_oqs8ABuAedX_oPD142q2HEbcNcbBadoYiDCUboP2o">
            <h3><a href="https://youtu.be/gVDdOucyZrk?si=8fKmz1h0kMUlkkPQ">Game Development</a></h3>
        </div>












<!-- CONTACT SECTION -->
<div class="container" id="contact">
    <h2>Contact Us</h2>
    <form>
        <input type="text" placeholder="Your Name" required>
        <input type="email" placeholder="Your Email" required>
        <textarea rows="5" placeholder="Your Message"></textarea>
        <button type="submit">Send Message</button>
    </form>
</div>

<!-- FOOTER -->
<footer>
    <p>© 2025 Free Learning Course. All Rights Reserved.</p>
    <div>
        <a href="#"><i class="fab fa-facebook-f"></i></a>
        <a href="#"><i class="fab fa-twitter"></i></a>
        <a href="#"><i class="fab fa-instagram"></i></a>
    </div>
</footer>

<script>
/* HAMBURGER MENU */
function toggleMenu(){
    document.getElementById('nav-menu').classList.toggle('show');
}

/* DARK/LIGHT MODE */
function toggleTheme(){
    document.body.classList.toggle('dark-mode');
    document.body.classList.toggle('light-mode');
}
</script>

</body>
</html>
