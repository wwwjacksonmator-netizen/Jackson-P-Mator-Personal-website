# Jackson-P-Mator-Personal-website
Autobiography,  Contact,  Connect  and more

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Personal Website</title>
<style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: Arial, sans-serif; color: white; }



<!-- My Picture -->
<img src="IMG-20261201-WA0069.jpg" alt="Jackson P. Mator" width="300">


<!-- My Video -->
<video width="320" controls>
  <source src="1edf8b0a77f6d8d4d77825341139ab29.mp4" type="1edf8b0a77f6d8d4d77825341139ab29/mp4">
</video>











  /* BACKGROUND PHOTO SECTION */
  .hero {
    min-height: 100vh;
    background: linear-gradient(rgba(0,0,0,0.45), rgba(0,0,0,0.65)), url('IMG-20261201-WA0069.jpg');
    background-size: cover;
    background-position: center top;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 20px;
  }
  .hero img {
    width: 150px; height: 150px;
    object-fit: cover;
    border-radius: 50%;
    border: 4px solid white;
    margin-bottom: 15px;
  }
  .hero h1 { font-size: 38px; margin-bottom: 8px; }
  .hero p { font-size: 18px; max-width: 600px; line-height: 1.5; }
  .btn {
    display: inline-block;
    margin-top: 20px;
    background: #00b96f;
    color: white;
    padding: 12px 25px;
    border-radius: 25px;
    text-decoration: none;
    font-weight: bold;
  }

  /* WHITE SECTIONS */
  .section {
    background: white; color: #222;
    max-width: 800px; margin: 25px auto;
    padding: 25px; border-radius: 12px;
    box-shadow: 0 3px 10px rgba(0,0,0,0.1);
  }
  .section h2 { color: #00b96f; margin-bottom: 10px; }
  .section p, .section li { line-height: 1.6; font-size: 16px; }
  .section ul { padding-left: 20px; }

  .cards { display: flex; gap: 15px; flex-wrap: wrap; }
  .card {
    flex: 1; min-width: 180px;
    background: #f2f7f4; padding: 15px;
    border-radius: 10px; text-align: center;
  }

  footer { text-align: center; padding: 20px; background: #111; color: #ccc; }
  footer a { color: #00b96f; text-decoration: none; }
</style>
</head>
<body>

<!-- TOP / BACKGROUND -->
<div class="hero">
  <img src="c:\Users\Seck Maladho\Desktop\jackson mator\1774280664447.jpg" alt="My Photo">
  <h1>Jackson P. Mator</h1>
  <p>Student at Bong County University (B.C.U) | Liberia</p>
  <p>I am a student, focused on learning, growing, and building a better future.</p>
  <a class="btn" href="#about">About Me</a>
  <a class="btn" href="#contact" style="background:white; color:#111; margin-left:10px;">Contact Me</a>
</div>

<!-- ABOUT -->
<div class="section" id="about">
  <h2>About Me</h2>
  <p>Hello! My name is <b>Jackson P. Mator</b>. I am a student at <b>Bong County University</b>. I love learning new things, meeting people, and working hard for my goals.</p>
  <p style="margin-top:10px;">My dream is to become successful and help my family and community.</p>
</div>

<!-- SKILLS / INTERESTS -->
<div class="section">
  <h2>My Interests</h2>
  <div class="cards">
    <div class="card"><h3>Study</h3><p>Information Technology</p></div>
    <div class="card"><h3>Technology</h3><p>Websites and Cyber Security</p></div>
    <div class="card"><h3>Sports</h3><p>Football & Fitness</p></div>
  </div>
</div>

<!-- EDUCATION -->
<div class="section">
  <h2>Education</h2>
  <ul>
    <li><b>Bong County University (B.C.U)</b> - Current Student</li>
    <li>Phebe Community Luthran High School - Graduated</li>
  </ul>
</div>

<!-- CONTACT -->
<div class="section" id="contact">
  <h2>Contact Me</h2>
  <p>Monrovia / Bong County, Liberia</p>
  <p>Phone: 0772484870</p>
  <p>Email:www.jacksonmator@gmail.com</p>
  <p>Facebook:Jackson P. Mator</p>
</div>

<footer>
  � 2026 Jackson P. Mator | Made with in Liberia
</footer>

</body>
</html>
