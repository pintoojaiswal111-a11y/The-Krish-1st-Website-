
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>THE KRISH</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #10172a, #243b55);
      color: white;
      text-align: center;
      min-height: 100vh;
    }

    header {
      padding: 35px 15px;
      background: #080d19;
    }

    header h1 {
      font-size: 38px;
      color: #00e5ff;
      letter-spacing: 3px;
    }

    header p {
      margin-top: 10px;
      color: #ddd;
    }

    nav {
      background: #17243b;
      padding: 15px;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin: 10px;
      font-weight: bold;
    }

    section {
      background: rgba(255,255,255,0.08);
      margin: 22px auto;
      padding: 25px;
      width: 90%;
      max-width: 700px;
      border-radius: 15px;
      box-shadow: 0 5px 20px rgba(0,0,0,0.2);
    }

    h2 {
      color: #00e5ff;
      margin-bottom: 15px;
    }

    button {
      background: #00e5ff;
      color: #10172a;
      border: none;
      padding: 13px 25px;
      border-radius: 25px;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
      margin-top: 15px;
    }

    footer {
      padding: 25px;
      background: #080d19;
      margin-top: 30px;
    }
  </style>
</head>

<body>

  <header>
    <h1>THE KRISH</h1>
    <p>Welcome to My Personal Website</p>
  </header>

  <nav>
    <a href="#about">About</a>
    <a href="#hobbies">Hobbies</a>
    <a href="#skills">Skills</a>
    <a href="#goals">Goals</a>
  </nav>

  <section id="about">
    <h2>About Me</h2>
    <p>Hello! Welcome to my website.
    This is my personal space on the internet.</p>
  </section>

  <section id="hobbies">
    <h2>My Hobbies</h2>
    <p>Learning new things, exploring technology
    and creating amazing projects.</p>
  </section>

  <section id="skills">
    <h2>My Skills</h2>
    <p>Creativity, learning, problem solving
    and technology.</p>
  </section>

  <section id="goals">
    <h2>My Goals</h2>
    <p>To learn more, build amazing websites
    and achieve great things.</p>
  </section>

  <section>
    <h2>Thanks for Visiting!</h2>
    <p>Keep Learning. Keep Growing.</p>
    <button onclick="alert('Welcome to THE KRISH!')">
      Click Me
    </button>
  </section>

  <footer>
    <p>© 2026 THE KRISH | All Rights Reserved</p>
  </footer>

</body>
</html>
