# Ex.05 Complex Problem: Restaurant Website
## Date:09-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:

~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MAHE MEALS</title>
    <style>
        html { scroll-behavior: smooth; }
        body {
            margin: 0;
            font-family: "Segoe UI", Arial, sans-serif;
            background-color: #f3f7f8;
            color: #17313a;
            line-height: 1.5;
        }
        section { padding: 80px 20px 30px; max-width: 960px; margin: 0 auto; }
        h1, h2 { margin: 0 0 16px; }

        .head {
            background-color: #0b3c49;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 24px;
            box-sizing: border-box;
            z-index: 10;
        }
        .logo { margin: 0; font-size: 24px; color: #ffffff; }
        .nav a {
            color: #cfe3e8;
            text-decoration: none;
            margin-left: 18px;
        }
        .nav a:hover { color: #ffb347; }

        #home {
            text-align: center;
            padding-top: 140px;
            padding-bottom: 80px;
        }
        #home h1 { font-size: 52px; color: #0b3c49; }
        #home p { font-size: 20px; color: #4b6872; margin: 0; }

        h2.title { color: #0b3c49; border-bottom: 3px solid #ffb347; display: inline-block; padding-bottom: 4px; }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 12px;
            margin-top: 12px;
        }
        .item {
            background: #ffffff;
            border: 1px solid #d6e2e5;
            border-radius: 8px;
            padding: 14px 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
        }
        .item span { font-weight: 600; }
        .item b { color: #c2410c; white-space: nowrap; }

        .reviews { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 16px; margin-top: 12px; }
        .review {
            background: #ffffff;
            border-left: 5px solid #0f7c8f;
            border-radius: 8px;
            padding: 16px 18px;
        }
        .review p { margin: 0 0 10px; }
        .review .who { font-weight: 700; color: #0b3c49; }

        .contact {
            background: #0b3c49;
            color: #ffffff;
            border-radius: 10px;
            padding: 24px;
            margin-top: 12px;
        }
        .contact ul { list-style: none; margin: 0; padding: 0; }
        .contact li { padding: 8px 0; border-bottom: 1px solid #25596a; }
        .contact li:last-child { border-bottom: none; }

        footer { text-align: center; padding: 30px; color: #5d7680; font-size: 14px; }
    </style>
</head>
<body>
    <header class="head">
        <h1 class="logo">MAHE MEALS</h1>
        <nav class="nav">
            <a href="#home">Home</a>
            <a href="#menu">Menu</a>
            <a href="#reviews">Reviews</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <section id="home">
        <h1>MAHE MEALS</h1>
        <p>South Indian cooking, served on a banana leaf.</p>
    </section>

    <section id="menu">
        <h2 class="title">Menu</h2>
        <div class="menu-grid">
            <div class="item"><span>Idiyappam with stew</span><b>₹90</b></div>
            <div class="item"><span>Puttu with kadala curry</span><b>₹85</b></div>
            <div class="item"><span>Neer dosa</span><b>₹70</b></div>
            <div class="item"><span>Malabar parotta</span><b>₹40</b></div>
            <div class="item"><span>Egg roast</span><b>₹120</b></div>
            <div class="item"><span>Chicken chettinad</span><b>₹240</b></div>
            <div class="item"><span>Fish curry meals</span><b>₹220</b></div>
            <div class="item"><span>Karimeen fry</span><b>₹280</b></div>
            <div class="item"><span>Prawn masala</span><b>₹260</b></div>
            <div class="item"><span>MAHE MEALS thali</span><b>₹180</b></div>
            <div class="item"><span>Elaneer payasam</span><b>₹110</b></div>
            <div class="item"><span>Banana halwa</span><b>₹90</b></div>
            <div class="item"><span>Tender coconut</span><b>₹60</b></div>
            <div class="item"><span>Masala chai</span><b>₹30</b></div>
        </div>
    </section>

    <section id="reviews">
        <h2 class="title">Customer Reviews</h2>
        <div class="reviews">
            <div class="review">
                <p>The karimeen fry was crisp outside and juicy inside, and the fish curry meals came with perfectly cooked rice. Lovely coastal flavours.</p>
                <div class="who">Anjali P.</div>
            </div>
            <div class="review">
                <p>Soft idiyappam with a rich stew, plus the best masala chai I have had in months. Staff were warm and quick.</p>
                <div class="who">Rohan T.</div>
            </div>
            <div class="review">
                <p>The MAHE MEALS thali is huge and well balanced. Everything tasted freshly made, and the banana halwa was a nice surprise.</p>
                <div class="who">Meena K.</div>
            </div>
        </div>
    </section>

    <section id="contact">
        <h2 class="title">Contact MAHE MEALS</h2>
        <div class="contact">
            <ul>
                <li><b>Address:</b> 18, Beach Road, Puducherry 605001</li>
                <li><b>Hours:</b> Daily, 8:00 AM to 10:00 PM</li>
                <li><b>Email:</b> contact@mahemeals.example</li>
                <li><b>Phone:</b> +91 94430 18725</li>
            </ul>
        </div>
    </section>


</body>
</html>

~~~

## OUTPUT:

<img width="1883" height="915" alt="image" src="https://github.com/user-attachments/assets/f7abc9b8-6e9c-4cb2-99b8-d57f0ee28d9b" />


<img width="1892" height="927" alt="image" src="https://github.com/user-attachments/assets/a48cc40e-ffda-47c0-81ca-756b26bf93f8" />


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
