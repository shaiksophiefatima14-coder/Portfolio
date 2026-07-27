# Portfolio
# Ex01 Portfolio
## Date: 25.07.2026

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
index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <nav>
        <h2>My Portfolio</h2>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#Projects">Projects</a></li>

        </ul>
    </nav>

    <section id="home">
        <img src="image.jpeg" width="200">

        <h1> Hello! I'm Shaik Sophie fatima</h1>
        <p> A computer Science Engineering Student.</p>

    </section>
    <section id="about">
        <h1> About me</h1>
        <p>
            I am interested in Web Development, UI/UX Design and Programming. 
        </p>
        <h3>Skills</h3>
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>Python</li>
            <li>Java</li>
        </ul>
    </section>
    <section id="Projects">
        <h1>My Projects</h1>
        <div class="card">
            <h3>
                <a href="form/jobform.html">Job application form website</a>
            </h3>
            <p> Developed an online job application form using html</p>
        </div>
        <div class="card">
            <h3>
                <a href="index.html">food app</a>
            </h3>
            <p>Created a Food app using html and CSS.</p>
        </div>
        <div class="card">
            <h3>
                <a href="image.html">Image Gallary</a>
                <p>Image Gallary</p>
            </h3>
        </div>
    </section>
    <section id="contact">
        <h1>Contact Me</h1>
        <p>Phone: 1234678950</p>
    </section>
    <footer>
        <h3>Thank you for Visiting!</h3>
        <p>2026 My Portfolio</p>
    </footer>
</body>
</html>
```
style.css
```
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}
html{
    scroll-behavior:smooth;
}
body{
    margin:0;
    font-family:Arial, Helvetica, sans-serif;
}
nav{
    display:flex;
    justify-content:space-between;
    align-items:center;
    background-color:black;
    color:white;
    padding:15px;
}
nav ul{
    list-style-type:none;
    display:flex;
    gap: 20px;
}
nav ul li a{
    color:white;
    text-decoration:none;
}
nav ul li a:hover{
    color:yellow;
}
section{
    padding:50px;
    text-align:center;
}
#home{
    background-color:lightblue;
}
img{
    border-radius:50%;
}
#about{
    background-color:lightgreen;
}
#projects{
    background-color:#f4f4f4;
}
.card{
    background-color:white;
    padding:20px;
    margin:20px;
    box-shadow:0 0px 10px gray;
    border-radius:10px;
    transition:0.5s;
}
.card:hover{
    transform:scale(1.05);
    transition:0.5s;
}
#contact{
    background-color:lightgray;
}
footer{
    background-color:black;
    color:white;
    text-align:center;
    padding:20px;
}
```

## OUTPUT
<img width="1897" height="973" alt="image" src="https://github.com/user-attachments/assets/a0bc9bef-59ae-4fa8-bb12-85082b7c0f98" />


## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
