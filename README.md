
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tarachandra | Student Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: #0b1120;
    color: white;
}

header {
    background: #111c30;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
}

.logo {
    color: #38bdf8;
    font-size: 23px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

nav a:hover {
    color: #38bdf8;
}

section {
    padding: 70px 10%;
    min-height: 250px;
}

.home {
    min-height: 85vh;
    display: flex;
    align-items: center;
}

.home h1 {
    font-size: 45px;
    margin: 15px 0;
}

.home span {
    color: #38bdf8;
}

p {
    color: #cbd5e1;
    line-height: 1.8;
    margin-top: 15px;
}

h2 {
    color: #38bdf8;
    margin-bottom: 20px;
}

.btn {
    display: inline-block;
    background: #38bdf8;
    color: #07111f;
    padding: 12px 22px;
    border-radius: 6px;
    text-decoration: none;
    margin-top: 20px;
    font-weight: bold;
}

.skills, .projects {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 20px;
}

.card {
    background: #17243a;
    padding: 25px;
    border-radius: 10px;
    border: 1px solid #263b56;
}

.card h3 {
    color: #38bdf8;
    margin-bottom: 10px;
}

footer {
    text-align: center;
    background: #111c30;
    padding: 25px;
}

@media(max-width: 600px) {
    header {
        flex-direction: column;
        gap: 15px;
    }
    nav a {
        margin: 5px;
        font-size: 13px;
    }
    .home h1 {
        font-size: 32px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">My Portfolio</div>
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="home" id="home">
    <div>
        <h3>Hello, Welcome to My Portfolio!</h3>
        <h1>I'm <span>Tarachandra Kushwaha</span></h1>
        <h2>Computer Science Student</h2>
        <p>Passionate about programming, technology, innovation and building creative solutions.</p>
        <a href="#about" class="btn">Explore My Portfolio</a>
    </div>
</section>

<section id="about">
    <h2>About Me</h2>
    <p>I am a Computer Science and Engineering student at KPR Institute of Engineering and Technology, Tamil Nadu. I enjoy learning programming, developing websites and working on innovative technical projects. My goal is to improve my technical knowledge and become a skilled developer.</p>
</section>

<section id="skills">
    <h2>My Technical Skills</h2>
    <div class="skills">
        <div class="card"><h3>C</h3><p>Programming fundamentals</p></div>
        <div class="card"><h3>C++</h3><p>Object-oriented programming</p></div>
        <div class="card"><h3>Python</h3><p>Programming and problem solving</p></div>
        <div class="card"><h3>Java</h3><p>Core programming</p></div>
        <div class="card"><h3>HTML & CSS</h3><p>Web development</p></div>
        <div class="card"><h3>JavaScript</h3><p>Interactive websites</p></div>
    </div>
</section>

<section id="projects">
    <h2>My Projects</h2>
    <div class="projects">
        <div class="card">
            <h3>Waste to Wealth</h3>
            <p>A project focused on converting waste materials into useful resources.</p>
        </div>
        <div class="card">
            <h3>Footstep Power Generation</h3>
            <p>Generating electrical energy using footsteps and piezoelectric sensors.</p>
        </div>
        <div class="card">
            <h3>KPRIET Canteen Website</h3>
            <p>A website for food ordering and canteen billing management.</p>
        </div>
    </div>
</section>

<section id="contact">
    <h2>Contact Me</h2>
    <p>Let's connect and explore new opportunities!</p>
    <p>Email: Add your email address</p>
    <p>LinkedIn: Add your LinkedIn profile</p>
    <p>GitHub: Add your GitHub profile</p>
    <a href="https://github.com/" class="btn">Visit GitHub</a>
</section>

<footer>
    <p>© 2026 Tarachandra Kushwaha | Student Portfolio</p>
</footer>

</body>
</html>
