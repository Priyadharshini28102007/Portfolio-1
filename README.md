# Ex01 Portfolio
## Date: 12/11/26

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
# index.html
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Priyadharshini | Portfolio</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Navigation -->
    <header>
        <div class="logo">P<span>.</span></div>
        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Home -->
    <section id="home" class="home">
        <div class="home-content">
            <p class="welcome">WELCOME TO MY PORTFOLIO</p>
            <h1>Hi, I'm <span>Priyadharshini E</span></h1>
            <h2>Computer Science Engineering Student</h2>
            <p>
                I am passionate about technology, programming
                and creating new things. I love learning new
                skills and turning ideas into reality.
            </p>
            <a href="#about" class="btn">Discover More</a>
        </div>

        <div class="profile">
            <div class="circle">
                <span>P</span>
            </div>
        </div>
    </section>

    <!-- About -->
    <section id="about">
        <h2 class="heading">About <span>Me</span></h2>
        <div class="about-card">
            <h3>Who Am I?</h3>
            <p>
                My name is Priyadharshini E. I am pursuing
                Computer Science and Engineering at
                Saveetha Engineering College, Chennai.
                I am interested in software development,
                web technologies and problem solving.
                My goal is to become a successful software
                engineer and continuously improve my knowledge.
            </p>
            <div class="details">
                <p><b>Name:</b> Priyadharshini E</p>
                <p><b>Department:</b> CSE</p>
                <p><b>College:</b> Saveetha Engineering College</p>
                <p><b>Interest:</b> Software Development</p>
            </div>
        </div>
    </section>

    <!-- Skills -->
    <section id="skills">
        <h2 class="heading">My <span>Skills</span></h2>
        <p class="section-text">Technologies I am learning and exploring</p>

        <div class="skills-container">
            <div class="skill-card">
                <h3>HTML</h3>
                <p>Web Page Structure</p>
            </div>

            <div class="skill-card">
                <h3>CSS</h3>
                <p>Web Page Styling</p>
            </div>

            <div class="skill-card">
                <h3>JavaScript</h3>
                <p>Web Interactivity</p>
            </div>

            <div class="skill-card">
                <h3>Python</h3>
                <p>Programming Basics</p>
            </div>

            <div class="skill-card">
                <h3>C</h3>
                <p>Programming Logic</p>
            </div>
        </div>
    </section>

    <!-- Projects -->
    <section id="projects">
        <h2 class="heading">My <span>Projects</span></h2>

        <div class="projects-container">
            <div class="project-card">
                <h3>Personal Portfolio</h3>
                <p>A personal portfolio website created using HTML and CSS.</p>
                <span>HTML | CSS</span>
            </div>

            <div class="project-card">
                <h3>To-Do List</h3>
                <p>A simple application to add and manage daily tasks.</p>
                <span>HTML | CSS | JavaScript</span>
            </div>

            <div class="project-card">
                <h3>Student Management</h3>
                <p>A basic project to organize and manage student information.</p>
                <span>Programming</span>
            </div>
        </div>
    </section>

    <!-- Contact -->
    <section id="contact">
        <h2 class="heading">Contact <span>Me</span></h2>
        <div class="contact-card">
            <p>Let's connect and learn together!</p>
            <p><b>Name:</b> Priyadharshini E</p>
            <p><b>Department:</b> Computer Science and Engineering</p>
            <p><b>Location:</b> Tamil Nadu, India</p>
            <p><b>Email:</b> Add your email address here</p>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>Designed with ♥ by Priyadharshini E</p>
        <p>© 2026 All Rights Reserved</p>
    </footer>

</body>
</html>
```
# style.css
```

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Arial, sans-serif;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #100d1c;
    color: white;
}

/* Header */
header {
    background: #19142b;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 100;
}

.logo {
    font-size: 32px;
    font-weight: bold;
    color: #b48aff;
}

.logo span {
    color: white;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 15px;
    transition: 0.3s;
}

nav a:hover {
    color: #b48aff;
}

/* Home */
.home {
    min-height: 550px;
    padding: 100px 10%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 40px;
    background: linear-gradient(120deg, #100d1c, #21143c);
}

.home-content {
    max-width: 600px;
}

.welcome {
    color: #b48aff;
    letter-spacing: 3px;
    margin-bottom: 20px;
}

.home h1 {
    font-size: 42px;
    margin-bottom: 15px;
}

.home h1 span,
.heading span {
    color: #b48aff;
}

.home h2 {
    font-size: 22px;
    margin-bottom: 20px;
}

.home-content p {
    line-height: 1.8;
    color: #c9c3d5;
}

.btn {
    display: inline-block;
    margin-top: 25px;
    padding: 13px 25px;
    background: #8c55df;
    color: white;
    border-radius: 30px;
    text-decoration: none;
    transition: 0.3s;
}

.btn:hover {
    background: #b48aff;
    transform: scale(1.05);
}

/* Profile Circle */
.profile {
    display: flex;
    justify-content: center;
    align-items: center;
}

.circle {
    width: 230px;
    height: 230px;
    border: 5px solid #b48aff;
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    background: #291c43;
    box-shadow: 0 0 35px #8c55df;
}

.circle span {
    font-size: 100px;
    font-weight: bold;
    color: #b48aff;
}

/* Common Sections */
section:not(.home) {
    padding: 75px 10%;
    text-align: center;
}

.heading {
    font-size: 32px;
    margin-bottom: 35px;
}

/* About */
.about-card {
    max-width: 750px;
    margin: auto;
    background: #211a32;
    padding: 35px;
    border-radius: 15px;
    border: 1px solid #44325f;
    line-height: 1.9;
}

.about-card h3 {
    color: #b48aff;
    margin-bottom: 15px;
}

.about-card p {
    color: #d0c9dd;
}

.details {
    margin-top: 20px;
    text-align: left;
}

/* Skills */
#skills {
    background: #19142b;
}

.section-text {
    color: #c9c3d5;
    margin-bottom: 30px;
}

.skills-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
}

.skill-card {
    background: #291e40;
    padding: 30px;
    width: 180px;
    border-radius: 12px;
    border-bottom: 4px solid #a879ef;
    transition: 0.3s;
}

.skill-card h3 {
    color: #b48aff;
    margin-bottom: 12px;
}

.skill-card p {
    color: #d0c9dd;
    font-size: 14px;
}

.skill-card:hover {
    transform: translateY(-10px);
    background: #382650;
}

/* Projects */
.projects-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
}

.project-card {
    background: #211a32;
    padding: 30px;
    width: 270px;
    border-radius: 12px;
    border: 1px solid #44325f;
    transition: 0.3s;
}

.project-card h3 {
    color: #b48aff;
    margin-bottom: 15px;
}

.project-card p {
    color: #d0c9dd;
    line-height: 1.7;
}

.project-card span {
    display: inline-block;
    margin-top: 18px;
    color: #b48aff;
    font-size: 13px;
}

.project-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 5px 20px #382650;
}

/* Contact */
#contact {
    background: #19142b;
}

.contact-card {
    background: #291e40;
    max-width: 600px;
    margin: auto;
    padding: 30px;
    border-radius: 15px;
    line-height: 2.3;
    border: 1px solid #44325f;
}

.contact-card p:first-child {
    color: #b48aff;
    margin-bottom: 15px;
}

/* Footer */
footer {
    background: #0a0812;
    text-align: center;
    padding: 25px;
    color: #c9c3d5;
    line-height: 2;
}

/* Mobile Responsive */
@media (max-width: 700px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 12px;
    }

    nav a {
        margin: 0;
    }

    .home {
        flex-direction: column-reverse;
        text-align: center;
        padding: 65px 7%;
    }

    .home h1 {
        font-size: 30px;
    }

    .circle {
        width: 160px;
        height: 160px;
    }

    .circle span {
        font-size: 70px;
    }

    section:not(.home) {
        padding: 55px 7%;
    }
}
```


## OUTPUT
<img width="1505" height="822" alt="Screenshot 2026-12-02 090526" src="https://github.com/user-attachments/assets/9ebfa0ff-57e7-4346-b8cd-d37176db00d5" />
<img width="1467" height="868" alt="Screenshot 2026-12-02 090624" src="https://github.com/user-attachments/assets/5beeeb9f-1840-4790-a0e8-854384565fac" />
<img width="1468" height="907" alt="Screenshot 2026-12-02 090705" src="https://github.com/user-attachments/assets/cdffe537-9946-48a1-b7ee-68db1b1eaf38" />



## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
