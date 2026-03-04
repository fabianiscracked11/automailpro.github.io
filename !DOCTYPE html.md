<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>AutoMail Pro – Business Email Automation</title>  
  <style>  
    body {  
      font-family: Arial, sans-serif;  
      margin: 0;  
      background: #f4f6f8;  
      color: #333;  
    }  
    header {  
      background: #0d6efd;  
      color: white;  
      padding: 40px;  
      text-align: center;  
    }  
    section {  
      padding: 40px;  
      max-width: 1000px;  
      margin: auto;  
    }  
    .box {  
      background: white;  
      padding: 20px;  
      border-radius: 8px;  
      margin-bottom: 20px;  
      box-shadow: 0 0 10px rgba(0,0,0,0.1);  
    }  
    button {  
      background: #0d6efd;  
      color: white;  
      border: none;  
      padding: 12px 20px;  
      border-radius: 5px;  
      cursor: pointer;  
    }  
    input, textarea {  
      width: 100%;  
      padding: 10px;  
      margin-top: 10px;  
    }  
    footer {  
      background: #222;  
      color: white;  
      text-align: center;  
      padding: 15px;  
    }  
  </style>  
</head>  
<body>  
  
<header>  
  <h1>AutoMail Pro</h1>  
  <p>Automated Email Systems for Growing Businesses</p>  
  <button onclick="document.getElementById('contact').scrollIntoView()">Get Started</button>  
</header>  
  
<section>  
  <div class="box">  
    <h2>What We Do</h2>  
    <p>We help businesses save time and increase sales by automating their email communication. From welcome emails to follow-ups and promotions, we build systems that work 24/7.</p>  
  </div>  
  
  <div class="box">  
    <h2>Our Services</h2>  
    <ul>  
      <li>📧 Automated Email Campaigns</li>  
      <li>🤝 Customer Follow-Ups</li>  
      <li>🛒 Sales & Marketing Automation</li>  
      <li>📊 Email Analytics & Reports</li>  
      <li>⚙️ Custom Setup for Your Business</li>  
    </ul>  
  </div>  
  
  <div class="box">  
    <h2>Why Choose Us?</h2>  
    <ul>  
      <li>✔ Simple & affordable</li>  
      <li>✔ Built for small & medium businesses</li>  
      <li>✔ Easy to use</li>  
      <li>✔ Fast setup</li>  
    </ul>  
  </div>  
  
  <div class="box" id="contact">  
    <h2>Contact Us</h2>  
    <form action="https://formspree.io/f/yourformid" method="POST">  
      <input type="text" name="name" placeholder="Business Name" required>  
      <input type="email" name="_replyto" placeholder="Email Address" required>  
      <textarea name="message" placeholder="Tell us what you need..." rows="4"></textarea>  
      <br><br>  
      <button type="submit">Send Message</button>  
    </form>  
  </div>  
</section>  
  
<footer>  
  <p>© 2026 AutoMail Pro | Email Automation for Businesses</p>  
</footer>  
  
</body>  
</html>  
