# thirumalesh-sys.github.io
My Professional Portfolio Website

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Thirumalesh | CSE Portfolio</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  background: #0f172a;
  color: white;
  line-height: 1.7;
}

header {
  padding: 20px;
  text-align: center;
  background: #111827;
}

header h2 { color: #38bdf8; }

nav { margin-top: 12px; }
nav a {
  color: white;
  text-decoration: none;
  margin: 10px;
}

section {
  padding: 55px 20px;
  max-width: 900px;
  margin: auto;
}

.hero {
  text-align: center;
  padding-top: 90px;
  padding-bottom: 90px;
}

.hero h1 {
  font-size: 38px;
  color: #38bdf8;
}

.hero p { margin: 15px 0; }

h2 {
  color: #38bdf8;
  margin-bottom: 18px;
}

.card {
  background: #1e293b;
  padding: 20px;
  margin: 15px 0;
  border-radius: 12px;
}

.skills {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.skills span {
  background: #1e293b;
  padding: 10px 18px;
  border-radius: 8px;
  border: 1px solid #38bdf8;
}

.button {
  display: inline-block;
  background: #0284c7;
  color: white;
  padding: 12px 22px;
  border-radius: 8px;
  text-decoration: none;
  margin-top: 15px;
}

footer {
  text-align: center;
  padding: 25px;
  background: #111827;
  color: #94a3b8;
}
</style>
</head>

<body>

<header>
  <h2>THIRUMALESH</h2>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#education">Education</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section class="hero" id="home">
  <h1>Hello, I'm Thirumalesh</h1>
  <h3>B.Tech Computer Science Student</h3>
  <p>Learning Technology | Building Skills | Exploring the IT World</p>
  <a href="#about" class="button">Explore My Portfolio</a>
</section>

<section id="about">
  <h2>About Me</h2>
  <div class="card">
    <p>
      I am a B.Tech Computer Science and Engineering student.
      I am passionate about programming, technology and software
      development. I am currently improving my coding skills
      and exploring opportunities in the IT industry.
    </p>
  </div>
</section>

<section id="education">
  <h2>Education</h2>
  <div class="card">
    <h3>B.Tech - Computer Science Engineering</h3>
    <p>Indur Institute of Engineering and Technology</p>
    <p>Currently studying 2nd Year</p>
  </div>
  <div class="card">
    <h3>Diploma</h3>
    <p>CGPA: 9.04</p>
  </div>
</section>

<section id="skills">
  <h2>Technical Skills</h2>
  <div class="skills">
    <span>C Programming</span>
    <span>Java</span>
    <span>Python Basics</span>
    <span>DBMS</span>
    <span>HTML</span>
    <span>CSS</span>
  </div>
</section>

<section id="projects">
  <h2>My Projects</h2>
  <div class="card">
    <h3>Personal Portfolio Website</h3>
    <p>A responsive personal website created using HTML and CSS.</p>
    <p>Status: First Portfolio Project</p>
  </div>
</section>

<section id="contact">
  <h2>Contact Me</h2>
  <div class="card">
    <p>Interested in learning, projects and internship opportunities.</p>
    <p>GitHub: github.com/Thirumalesh-sys</p>
  </div>
</section>

<footer>
  <p>© 2026 Thirumalesh | Personal Portfolio</p>
</footer>

</body>
</html>

