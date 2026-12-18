# Ex-09- Event Registration using Figma

## AIM:

To design, develop and deploy a web application for event registration using the Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using the Anima plugin.

## CODE:
```
#index.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Event Registration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>EventHub</h1>

        <nav>
            <a href="#home">Home</a>
            <a href="#details">Event Details</a>
            <a href="#register">Register</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <section class="hero" id="home">
        <div class="hero-content">
            <h2>Tech Summit 2026</h2>
            <h3>Innovate • Connect • Grow</h3>

            <p>📅 December 20, 2026</p>
            <p>⏰ 9:00 AM - 5:00 PM</p>
            <p>📍 Saveetha Engineering College, Chennai</p>

            <a href="#register" class="btn">Register Now</a>
        </div>
    </section>

    <section class="about" id="details">
        <h2>About the Event</h2>

        <p>
            Join us for an exciting technology summit
            featuring expert speakers, hands-on workshops
            and networking opportunities.
        </p>

        <div class="features">
            <div>🎤 Expert Speakers</div>
            <div>💻 Workshops</div>
            <div>👥 Networking</div>
        </div>
    </section>

    <section class="registration" id="register">
        <h2>Event Registration</h2>

        <form action="#" method="get">

            <input type="text"
                   name="name"
                   placeholder="Full Name"
                   required>

            <input type="email"
                   name="email"
                   placeholder="Email Address"
                   required>

            <input type="tel"
                   name="phone"
                   placeholder="Phone Number"
                   required>

            <select name="event" required>
                <option value="">Select Event</option>
                <option>Web Development</option>
                <option>Artificial Intelligence</option>
                <option>Cyber Security</option>
            </select>

            <button type="submit">Register for Event</button>

        </form>
    </section>

    <footer id="contact">
        <p>Contact: eventhub@example.com</p>
        <p>Designed by Praveen Kumar M</p>
        <p>© 2026 EventHub. All rights reserved.</p>
    </footer>

</body>
</html>

#style.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f5fdf5;
}

header {
    background-color: #0b3d2e;
    color: white;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

header h1 {
    font-size: 30px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 12px;
}

nav a:hover {
    color: #42e878;
}

.hero {
    background: linear-gradient(
        rgba(0,0,0,0.65),
        rgba(0,0,0,0.65)
    ),
    url("https://images.unsplash.com/photo-1540575467063-178a50c2df87");

    background-size: cover;
    background-position: center;
    color: white;
    padding: 100px 8%;
}

.hero h2 {
    font-size: 50px;
    margin-bottom: 15px;
}

.hero h3 {
    font-size: 25px;
    margin-bottom: 25px;
}

.hero p {
    font-size: 18px;
    margin: 12px 0;
}

.btn {
    display: inline-block;
    background-color: #36d66b;
    color: #063b25;
    padding: 15px 30px;
    margin-top: 20px;
    text-decoration: none;
    border-radius: 8px;
    font-weight: bold;
}

.about {
    padding: 45px 8%;
    text-align: center;
}

.about h2,
.registration h2 {
    color: #0b573d;
    margin-bottom: 20px;
}

.about p {
    font-size: 18px;
    line-height: 1.6;
}

.features {
    display: flex;
    justify-content: center;
    gap: 40px;
    margin-top: 30px;
}

.features div {
    background-color: #d8f8e0;
    padding: 20px;
    border-radius: 10px;
}

.registration {
    background-color: white;
    padding: 40px;
    text-align: center;
}

form {
    max-width: 400px;
    margin: auto;
}

input, select {
    width: 100%;
    padding: 14px;
    margin: 10px 0;
    border: 1px solid #ccc;
    border-radius: 7px;
    font-size: 16px;
}

button {
    width: 100%;
    padding: 15px;
    background-color: #0b573d;
    color: white;
    border: none;
    border-radius: 7px;
    font-size: 17px;
    cursor: pointer;
}

button:hover {
    background-color: #36a86b;
}

footer {
    background-color: #0b3d2e;
    color: white;
    text-align: center;
    padding: 20px;
    line-height: 2;
}

@media (max-width: 700px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav a {
        display: inline-block;
        margin: 7px;
    }

    .hero h2 {
        font-size: 35px;
    }

    .features {
        flex-direction: column;
        gap: 12px;
    }
}
```


## OUTPUT:
<img width="1672" height="941" alt="EventHub Tech Summit Registration Page (1)" src="https://github.com/user-attachments/assets/68b95494-831b-48c5-b947-54336c52aaff" />

## RESULT:

The program to design, develop, and deploy a web application for event registration using the Figma UI tool is completed successfully.
