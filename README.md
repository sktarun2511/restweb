# EX 05 Restaurant Website

**Name:** TARUN K  
**Register Number:** 26015012

## Date:
02-12-2026

## AIM:
To develop a static restaurant website named **ZENORA – SIMPLY EXCEPTIONAL** to showcase its food items, services, administration, and contact information using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content with ZENORA restaurant details, menu items, administration information, and contact details.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:

**`./index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Zenora | Contemporary Fine Dining</title>
  <link rel="stylesheet" href="css/style.css">
  <link rel="stylesheet" href="css/footer.css">
</head>
<body>
  <div class="container">
    <header class="site-header">
      <a class="logo" href="index.html" aria-label="Zenora"><span class="logo-z">Z</span><span class="logo-rest">enora</span></a>
      <div class="logo-rule" aria-hidden="true"></div>
    </header>

    <nav class="site-nav" aria-label="Primary Navigation">
      <ul class="nav-list">
        <li><a href="index.html" class="nav-link active">Home</a></li>
        <li><a href="menu.html" class="nav-link">Menu</a></li>
        <li><a href="administration.html" class="nav-link">Administration</a></li>
        <li><a href="contact.html" class="nav-link">Contact Us</a></li>
      </ul>
    </nav>

    <main>
      <section class="banner" aria-label="Weekend Special">
        <img src="images/banner-steak.jpg" alt="Close-up of a plated fine-dining steak with seasonal garnish at Zenora" class="banner-image">
        <div class="banner-overlay" aria-hidden="true"></div>
        <div class="banner-content">
          <h1 class="banner-heading">30% Off This Weekend</h1>
          <p class="banner-text">
            Experience Zenora's contemporary multi-cuisine tasting menu, wood-fired prime cuts, and delicate coastal plates with thirty percent off all weekend dinner reservations.
          </p>
        </div>
      </section>

      <section class="cards" aria-label="Highlights">
        <div class="card-wrap">
          <article class="card">
            <h2 class="card-title">Our New Menu</h2>
            <div class="card-image-wrap">
              <img src="images/card-menu.jpg" alt="Seasonal multi-cuisine dish from Zenora's new menu" class="card-image">
            </div>
            <p class="card-text">
              Discover bold global flavours refined through classic technique, featuring hand-rolled pastas, charred seafood, and botanical desserts.
            </p>
            <a href="menu.html" class="card-link">See our new menu</a>
          </article>
        </div>

        <div class="card-wrap">
          <article class="card">
            <h2 class="card-title">Book a Table</h2>
            <div class="card-image-wrap">
              <img src="images/card-table.jpg" alt="Intimate candlelit dining table set with stoneware and glassware" class="card-image">
            </div>
            <p class="card-text">
              Reserve an intimate table in our obsidian-and-bronze dining room or request our private chef's counter for an unforgettable evening.
            </p>
            <a href="contact.html" class="card-link">Book your table now</a>
          </article>
        </div>

        <div class="card-wrap">
          <article class="card">
            <h2 class="card-title">Opening Hours</h2>
            <div class="card-image-wrap">
              <img src="images/card-hours.jpg" alt="Warm ambient interior of the Zenora dining room" class="card-image">
            </div>
            <p class="card-text">
              Join us for unhurried lunches, curated evening tastings, and late-night cellar pairings throughout the week.
            </p>
            <ul class="hours-list">
              <li>Mon - Fri: 12pm - 11pm</li>
              <li>Sat: 12pm - 12am</li>
              <li>Sun: 12pm - 10pm</li>
            </ul>
          </article>
        </div>
      </section>
    </main>

    <footer class="zen-footer">
  <div class="zf-top">

    <div class="zf-brand">
      <a class="zf-logo" href="index.html" aria-label="Zenora home"><span class="zf-z">Z</span><span class="zf-rest">enora</span><sup class="zf-reg" aria-label="registered trademark">®</sup></a>
      <p class="zf-tag">Four kitchens, one table.</p>
    </div>

    <div class="zf-follow">
      <h2>Follow us</h2>
      <ul class="zf-social">
        <li>
          <a href="#" aria-label="Zenora on Instagram">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on Facebook">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on X">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 4l16 16"/><path d="M20 4L4 20"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on YouTube">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22.54 6.42a2.78 2.78 0 0 0-1.94-2C18.88 4 12 4 12 4s-6.88 0-8.6.46a2.78 2.78 0 0 0-1.94 2A29 29 0 0 0 1 11.75a29 29 0 0 0 .46 5.33A2.78 2.78 0 0 0 3.4 19c1.72.46 8.6.46 8.6.46s6.88 0 8.6-.46a2.78 2.78 0 0 0 1.94-2 29 29 0 0 0 .46-5.25 29 29 0 0 0-.46-5.33z"/><polygon points="9.75 15.02 15.5 11.75 9.75 8.48 9.75 15.02"/></svg>
          </a>
        </li>
      </ul>
    </div>

  </div>

  <div class="zf-legal">
    <p>© 2026 Zenora. All rights reserved.</p>
    <p class="zf-marks">Zenora<sup>®</sup> and the Zenora logo<sup>™</sup> are trademarks of Zenora Hospitality Pvt. Ltd.</p>
    <p class="zf-credit">Designed and Developed by Tarun K</p>
  </div>
</footer>
  </div>
</body>
</html>
```

**`./menu.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Menu | Zenora</title>
  <link rel="stylesheet" href="css/menu.css">
  <link rel="stylesheet" href="css/footer.css">
</head>
<body>
  <div class="page">

    <header class="site-header">
      <a class="logo" href="index.html" aria-label="Zenora"><span class="logo-z">Z</span><span class="logo-rest">enora</span></a>
      <span class="ornament" aria-hidden="true"></span>
    </header>

    <nav class="main-nav" aria-label="Main navigation">
      <a href="index.html">Home</a>
      <a href="menu.html" class="active" aria-current="page">Menu</a>
      <a href="administration.html">Administration</a>
      <a href="contact.html">Contact Us</a>
    </nav>

    <main>
      <section class="menu-intro">
        <h1>Our Menu</h1>
        <p>Four kitchens, one table. Every dish is cooked to order and plated with care.</p>
        <span class="ornament" aria-hidden="true"></span>
        <nav class="cuisine-links" aria-label="Jump to a cuisine">
          <a href="#indian">Indian</a>
          <a href="#italian">Italian</a>
          <a href="#asian">Asian</a>
          <a href="#continental">Continental</a>
        </nav>
      </section>

      <section class="cuisine" id="indian">
        <h2>Indian</h2>
        <div class="dish-grid">
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/paneer-tikka-royale.jpg" alt="Charred paneer tikka skewers with mint chutney" width="600" height="400"></div>
            <span class="tag">Starter</span>
            <h3>Paneer Tikka Royale</h3>
            <p>Clay-oven paneer marinated in saffron yoghurt, served with mint chutney and pickled onions.</p>
            <span class="price">₹420</span>
          </article>
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/butter-chicken-garlic-naan.jpg" alt="Butter chicken curry with garlic naan" width="600" height="400"></div>
            <span class="tag">Main</span>
            <h3>Butter Chicken with Garlic Naan</h3>
            <p>Tandoor-roasted chicken in a silky tomato and butter gravy, with blistered garlic naan.</p>
            <span class="price">₹650</span>
          </article>
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/hyderabadi-dum-biryani.jpg" alt="Hyderabadi dum biryani in a sealed pot" width="600" height="400"></div>
            <span class="tag">Main</span>
            <h3>Hyderabadi Dum Biryani</h3>
            <p>Aged basmati and slow-cooked spiced lamb, sealed in the pot and opened at your table.</p>
            <span class="price">₹720</span>
          </article>
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/saffron-rasmalai.jpg" alt="Saffron rasmalai garnished with pistachios" width="600" height="400"></div>
            <span class="tag">Dessert</span>
            <h3>Saffron Rasmalai</h3>
            <p>Soft cottage cheese dumplings soaked in chilled saffron milk with crushed pistachios.</p>
            <span class="price">₹320</span>
          </article>
        </div>
      </section>

      <section class="cuisine" id="italian">
        <h2>Italian</h2>
        <div class="dish-grid">
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/burrata-caprese.jpg" alt="Burrata with heirloom tomatoes and basil" width="600" height="400"></div>
            <span class="tag">Starter</span>
            <h3>Burrata Caprese</h3>
            <p>Creamy burrata with heirloom tomatoes, basil oil and aged balsamic from Modena.</p>
            <span class="price">₹540</span>
          </article>
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/truffle-mushroom-risotto.jpg" alt="Truffle mushroom risotto in a shallow bowl" width="600" height="400"></div>
            <span class="tag">Main</span>
            <h3>Truffle Mushroom Risotto</h3>
            <p>Carnaroli rice stirred with wild mushrooms, parmesan and shaved black truffle.</p>
            <span class="price">₹780</span>
          </article>
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/handmade-pappardelle-ragu.jpg" alt="Handmade pappardelle with slow-cooked ragu" width="600" height="400"></div>
            <span class="tag">Main</span>
            <h3>Handmade Pappardelle Ragu</h3>
            <p>Fresh egg pappardelle tossed in a six-hour beef and red wine ragu.</p>
            <span class="price">₹820</span>
          </article>
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/tiramisu-classico.jpg" alt="Tiramisu dusted with cocoa" width="600" height="400"></div>
            <span class="tag">Dessert</span>
            <h3>Tiramisu Classico</h3>
            <p>Espresso-soaked savoiardi layered with mascarpone cream and finished with dark cocoa.</p>
            <span class="price">₹380</span>
          </article>
        </div>
      </section>

      <section class="cuisine" id="asian">
        <h2>Asian</h2>
        <div class="dish-grid">
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/crispy-prawn-gyoza.jpg" alt="Pan-fried prawn gyoza with dipping sauce" width="600" height="400"></div>
            <span class="tag">Starter</span>
            <h3>Crispy Prawn Gyoza</h3>
            <p>Pan-seared dumplings filled with prawn and chive, served with a smoked chilli ponzu.</p>
            <span class="price">₹480</span>
          </article>
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/thai-green-curry.jpg" alt="Thai green curry with jasmine rice" width="600" height="400"></div>
            <span class="tag">Main</span>
            <h3>Thai Green Curry</h3>
            <p>Fragrant coconut curry with Thai basil, baby aubergine and jasmine rice.</p>
            <span class="price">₹690</span>
          </article>
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/miso-glazed-black-cod.jpg" alt="Miso glazed black cod fillet" width="600" height="400"></div>
            <span class="tag">Main</span>
            <h3>Miso Glazed Black Cod</h3>
            <p>Black cod marinated for two days in sweet white miso, then caramelised under flame.</p>
            <span class="price">₹1,250</span>
          </article>
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/matcha-panna-cotta.jpg" alt="Matcha panna cotta with berries" width="600" height="400"></div>
            <span class="tag">Dessert</span>
            <h3>Matcha Panna Cotta</h3>
            <p>Silky Uji matcha cream set lightly and served with sesame crumble and red berries.</p>
            <span class="price">₹360</span>
          </article>
        </div>
      </section>

      <section class="cuisine" id="continental">
        <h2>Continental</h2>
        <div class="dish-grid">
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/seared-scallops.jpg" alt="Seared scallops with cauliflower puree" width="600" height="400"></div>
            <span class="tag">Starter</span>
            <h3>Seared Scallops</h3>
            <p>Golden hand-dived scallops over cauliflower purée with brown butter and capers.</p>
            <span class="price">₹890</span>
          </article>
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/herb-crusted-lamb-rack.jpg" alt="Herb-crusted rack of lamb" width="600" height="400"></div>
            <span class="tag">Main</span>
            <h3>Herb-Crusted Lamb Rack</h3>
            <p>Rosemary and mustard crusted lamb with rosemary jus and roasted baby vegetables.</p>
            <span class="price">₹1,480</span>
          </article>
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/grilled-ribeye-steak.jpg" alt="Grilled ribeye steak with garnish" width="600" height="400"></div>
            <span class="tag">Main</span>
            <h3>Grilled Ribeye Steak</h3>
            <p>Thick-cut ribeye grilled over charcoal, with peppercorn sauce and truffle fries.</p>
            <span class="price">₹1,650</span>
          </article>
          <article class="dish">
            <div class="dish-photo"><img src="images/menu/dark-chocolate-fondant.jpg" alt="Dark chocolate fondant with molten centre" width="600" height="400"></div>
            <span class="tag">Dessert</span>
            <h3>Dark Chocolate Fondant</h3>
            <p>Warm 70% chocolate cake with a molten centre, served with vanilla bean ice cream.</p>
            <span class="price">₹420</span>
          </article>
        </div>
      </section>
    </main>

    <footer class="zen-footer">
  <div class="zf-top">

    <div class="zf-brand">
      <a class="zf-logo" href="index.html" aria-label="Zenora home"><span class="zf-z">Z</span><span class="zf-rest">enora</span><sup class="zf-reg" aria-label="registered trademark">®</sup></a>
      <p class="zf-tag">Four kitchens, one table.</p>
    </div>

    <div class="zf-follow">
      <h2>Follow us</h2>
      <ul class="zf-social">
        <li>
          <a href="#" aria-label="Zenora on Instagram">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on Facebook">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on X">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 4l16 16"/><path d="M20 4L4 20"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on YouTube">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22.54 6.42a2.78 2.78 0 0 0-1.94-2C18.88 4 12 4 12 4s-6.88 0-8.6.46a2.78 2.78 0 0 0-1.94 2A29 29 0 0 0 1 11.75a29 29 0 0 0 .46 5.33A2.78 2.78 0 0 0 3.4 19c1.72.46 8.6.46 8.6.46s6.88 0 8.6-.46a2.78 2.78 0 0 0 1.94-2 29 29 0 0 0 .46-5.25 29 29 0 0 0-.46-5.33z"/><polygon points="9.75 15.02 15.5 11.75 9.75 8.48 9.75 15.02"/></svg>
          </a>
        </li>
      </ul>
    </div>

  </div>

  <div class="zf-legal">
    <p>© 2026 Zenora. All rights reserved.</p>
    <p class="zf-marks">Zenora<sup>®</sup> and the Zenora logo<sup>™</sup> are trademarks of Zenora Hospitality Pvt. Ltd.</p>
    <p class="zf-credit">Designed and Developed by Tarun K</p>
  </div>
</footer>

  </div>
</body>
</html>
```

**`./administration.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Administration | Zenora</title>
  <link rel="stylesheet" href="css/menu.css">
  <link rel="stylesheet" href="css/administration.css">
  <link rel="stylesheet" href="css/footer.css">
</head>
<body>
  <div class="page">

    <header class="site-header">
      <a class="logo" href="index.html" aria-label="Zenora"><span class="logo-z">Z</span><span class="logo-rest">enora</span></a>
      <span class="ornament" aria-hidden="true"></span>
    </header>

    <nav class="main-nav" aria-label="Main navigation">
      <a href="index.html">Home</a>
      <a href="menu.html">Menu</a>
      <a href="administration.html" class="active" aria-current="page">Administration</a>
      <a href="contact.html">Contact Us</a>
    </nav>

    <main>
      <section class="menu-intro">
        <h1>Meet the Team</h1>
        <p>Six people from four culinary traditions, one standard of hospitality.</p>
        <span class="ornament" aria-hidden="true"></span>
      </section>

      <section class="staff-grid" aria-label="Zenora leadership team">

        <article class="member">
          <div class="member-photo"><img src="images/staff/arjun-mehta.jpg" alt="Portrait of Arjun Mehta, Founder and CEO" width="400" height="500"></div>
          <h2>Arjun Mehta</h2>
          <span class="role">Founder and CEO</span>
          <p>Opened Zenora to bring four culinary traditions to a single table.</p>
        </article>

        <article class="member">
          <div class="member-photo"><img src="images/staff/marco-rossi.jpg" alt="Portrait of Marco Rossi, Executive Chef" width="400" height="500"></div>
          <h2>Marco Rossi</h2>
          <span class="role">Executive Chef</span>
          <p>Trained in Bologna, he leads every kitchen and designs each seasonal menu.</p>
        </article>

        <article class="member">
          <div class="member-photo"><img src="images/staff/kenji-tanaka.jpg" alt="Portrait of Kenji Tanaka, Sous Chef" width="400" height="500"></div>
          <h2>Kenji Tanaka</h2>
          <span class="role">Sous Chef</span>
          <p>Brings Japanese precision to our Asian line, from gyoza to miso cod.</p>
        </article>

        <article class="member">
          <div class="member-photo"><img src="images/staff/priya-nair.jpg" alt="Portrait of Priya Nair, General Manager" width="400" height="500"></div>
          <h2>Priya Nair</h2>
          <span class="role">General Manager</span>
          <p>Keeps service seamless, from the first reservation to the last course.</p>
        </article>

        <article class="member">
          <div class="member-photo"><img src="images/staff/etienne-laurent.jpg" alt="Portrait of Étienne Laurent, Sommelier" width="400" height="500"></div>
          <h2>Étienne Laurent</h2>
          <span class="role">Sommelier</span>
          <p>Curates a cellar of three hundred labels and pairs a glass to every dish.</p>
        </article>

        <article class="member">
          <div class="member-photo"><img src="images/staff/isabella-conti.jpg" alt="Portrait of Isabella Conti, Events Manager" width="400" height="500"></div>
          <h2>Isabella Conti</h2>
          <span class="role">Events Manager</span>
          <p>Plans private dinners, celebrations and tasting evenings down to the last detail.</p>
        </article>

      </section>
    </main>

    <footer class="zen-footer">
  <div class="zf-top">

    <div class="zf-brand">
      <a class="zf-logo" href="index.html" aria-label="Zenora home"><span class="zf-z">Z</span><span class="zf-rest">enora</span><sup class="zf-reg" aria-label="registered trademark">®</sup></a>
      <p class="zf-tag">Four kitchens, one table.</p>
    </div>

    <div class="zf-follow">
      <h2>Follow us</h2>
      <ul class="zf-social">
        <li>
          <a href="#" aria-label="Zenora on Instagram">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on Facebook">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on X">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 4l16 16"/><path d="M20 4L4 20"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on YouTube">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22.54 6.42a2.78 2.78 0 0 0-1.94-2C18.88 4 12 4 12 4s-6.88 0-8.6.46a2.78 2.78 0 0 0-1.94 2A29 29 0 0 0 1 11.75a29 29 0 0 0 .46 5.33A2.78 2.78 0 0 0 3.4 19c1.72.46 8.6.46 8.6.46s6.88 0 8.6-.46a2.78 2.78 0 0 0 1.94-2 29 29 0 0 0 .46-5.25 29 29 0 0 0-.46-5.33z"/><polygon points="9.75 15.02 15.5 11.75 9.75 8.48 9.75 15.02"/></svg>
          </a>
        </li>
      </ul>
    </div>

  </div>

  <div class="zf-legal">
    <p>© 2026 Zenora. All rights reserved.</p>
    <p class="zf-marks">Zenora<sup>®</sup> and the Zenora logo<sup>™</sup> are trademarks of Zenora Hospitality Pvt. Ltd.</p>
    <p class="zf-credit">Designed and Developed by Tarun K</p>
  </div>
</footer>

  </div>
</body>
</html>
```

**`./contact.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact Us | Zenora</title>
  <link rel="stylesheet" href="css/menu.css">
  <link rel="stylesheet" href="css/contact.css">
  <link rel="stylesheet" href="css/footer.css">
</head>
<body>
  <div class="page">

    <header class="site-header">
      <a class="logo" href="index.html" aria-label="Zenora"><span class="logo-z">Z</span><span class="logo-rest">enora</span></a>
      <span class="ornament" aria-hidden="true"></span>
    </header>

    <nav class="main-nav" aria-label="Main navigation">
      <a href="index.html">Home</a>
      <a href="menu.html">Menu</a>
      <a href="administration.html">Administration</a>
      <a href="contact.html" class="active" aria-current="page">Contact Us</a>
    </nav>

    <main>
      <section class="menu-intro">
        <h1>Get in Touch</h1>
        <p>Reserve a table, plan a private dinner, or simply say hello.</p>
        <span class="ornament" aria-hidden="true"></span>
      </section>

      <div class="contact-layout">

        <section class="contact-card details" aria-label="Contact details">
          <div class="detail">
            <h2>Visit us</h2>
            <address>
              42 Elysian Row, Nungambakkam<br>
              Chennai, Tamil Nadu 600034<br>
              India
            </address>
          </div>
          <div class="detail">
            <h2>Call us</h2>
            <p><a href="tel:+919876543210">+91 98765 43210</a></p>
          </div>
          <div class="detail">
            <h2>Write to us</h2>
            <p><a href="mailto:hello@zenora.example">hello@zenora.example</a></p>
          </div>
          <div class="detail">
            <h2>Opening hours</h2>
            <ul class="hours">
              <li><span>Mon - Fri</span><span>12pm - 11pm</span></li>
              <li><span>Sat</span><span>12pm - 12am</span></li>
              <li><span>Sun</span><span>12pm - 10pm</span></li>
            </ul>
          </div>
        </section>

        <section class="contact-card form-card" aria-label="Reservation form">
          <h2 class="form-title">Reserve a table</h2>
          <form action="#" method="get">
            <div class="field">
              <label for="name">Full name</label>
              <input type="text" id="name" name="name" placeholder="Your name">
            </div>
            <div class="row">
              <div class="field">
                <label for="email">Email</label>
                <input type="email" id="email" name="email" placeholder="you@example.com">
              </div>
              <div class="field">
                <label for="phone">Phone</label>
                <input type="tel" id="phone" name="phone" placeholder="+91 00000 00000">
              </div>
            </div>
            <div class="row three">
              <div class="field">
                <label for="date">Date</label>
                <input type="date" id="date" name="date">
              </div>
              <div class="field">
                <label for="time">Time</label>
                <input type="time" id="time" name="time">
              </div>
              <div class="field">
                <label for="guests">Guests</label>
                <select id="guests" name="guests">
                  <option>1</option><option>2</option><option>3</option><option>4</option>
                  <option>5</option><option>6</option><option>7</option><option>8+</option>
                </select>
              </div>
            </div>
            <div class="field">
              <label for="message">Message</label>
              <textarea id="message" name="message" rows="4" placeholder="Allergies, occasions, seating requests"></textarea>
            </div>
            <button type="submit">Request reservation</button>
          </form>
        </section>

      </div>
    </main>

    <footer class="zen-footer">
  <div class="zf-top">

    <div class="zf-brand">
      <a class="zf-logo" href="index.html" aria-label="Zenora home"><span class="zf-z">Z</span><span class="zf-rest">enora</span><sup class="zf-reg" aria-label="registered trademark">®</sup></a>
      <p class="zf-tag">Four kitchens, one table.</p>
    </div>

    <div class="zf-follow">
      <h2>Follow us</h2>
      <ul class="zf-social">
        <li>
          <a href="#" aria-label="Zenora on Instagram">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on Facebook">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on X">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 4l16 16"/><path d="M20 4L4 20"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on YouTube">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22.54 6.42a2.78 2.78 0 0 0-1.94-2C18.88 4 12 4 12 4s-6.88 0-8.6.46a2.78 2.78 0 0 0-1.94 2A29 29 0 0 0 1 11.75a29 29 0 0 0 .46 5.33A2.78 2.78 0 0 0 3.4 19c1.72.46 8.6.46 8.6.46s6.88 0 8.6-.46a2.78 2.78 0 0 0 1.94-2 29 29 0 0 0 .46-5.25 29 29 0 0 0-.46-5.33z"/><polygon points="9.75 15.02 15.5 11.75 9.75 8.48 9.75 15.02"/></svg>
          </a>
        </li>
      </ul>
    </div>

  </div>

  <div class="zf-legal">
    <p>© 2026 Zenora. All rights reserved.</p>
    <p class="zf-marks">Zenora<sup>®</sup> and the Zenora logo<sup>™</sup> are trademarks of Zenora Hospitality Pvt. Ltd.</p>
    <p class="zf-credit">Designed and Developed by Tarun K</p>
  </div>
</footer>

  </div>
</body>
</html>
```

**`./footer-snippet.html`**

```html
<footer class="zen-footer">
  <div class="zf-top">

    <div class="zf-brand">
      <a class="zf-logo" href="index.html" aria-label="Zenora home"><span class="zf-z">Z</span><span class="zf-rest">enora</span><sup class="zf-reg" aria-label="registered trademark">®</sup></a>
      <p class="zf-tag">Four kitchens, one table.</p>
    </div>

    <div class="zf-follow">
      <h2>Follow us</h2>
      <ul class="zf-social">
        <li>
          <a href="#" aria-label="Zenora on Instagram">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on Facebook">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on X">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 4l16 16"/><path d="M20 4L4 20"/></svg>
          </a>
        </li>
        <li>
          <a href="#" aria-label="Zenora on YouTube">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22.54 6.42a2.78 2.78 0 0 0-1.94-2C18.88 4 12 4 12 4s-6.88 0-8.6.46a2.78 2.78 0 0 0-1.94 2A29 29 0 0 0 1 11.75a29 29 0 0 0 .46 5.33A2.78 2.78 0 0 0 3.4 19c1.72.46 8.6.46 8.6.46s6.88 0 8.6-.46a2.78 2.78 0 0 0 1.94-2 29 29 0 0 0 .46-5.25 29 29 0 0 0-.46-5.33z"/><polygon points="9.75 15.02 15.5 11.75 9.75 8.48 9.75 15.02"/></svg>
          </a>
        </li>
      </ul>
    </div>

  </div>

  <div class="zf-legal">
    <p>© 2026 Zenora. All rights reserved.</p>
    <p class="zf-marks">Zenora<sup>®</sup> and the Zenora logo<sup>™</sup> are trademarks of Zenora Hospitality Pvt. Ltd.</p>
    <p class="zf-credit">Designed and Developed by Tarun K</p>
  </div>
</footer>
```

**`./css/style.css`**

```css
/* Self-Hosted Fonts (from github.com/google/fonts) */
@font-face {
  font-family: "Italianno";
  src: url("../fonts/Italianno-Regular.ttf") format("truetype");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Cormorant Garamond";
  src: url("../fonts/CormorantGaramond-Italic[wght].ttf") format("truetype");
  font-weight: 300 700;
  font-style: italic;
  font-display: swap;
}

@font-face {
  font-family: "Jost";
  src: url("../fonts/Jost[wght].ttf") format("truetype");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Lora";
  src: url("../fonts/Lora[wght].ttf") format("truetype");
  font-weight: 400 700;
  font-style: normal;
  font-display: swap;
}

/* Obsidian and Bronze Palette & Three-Level Type Hierarchy */
:root {
  --obsidian: #1C1917;
  --bronze: #A9713B;
  --bronze-deep: #8F5B2B;
  --beige: #E6DDD1;
  --paper-stack: #D8CCBC;
  --offwhite: #F2EEE8;
  --white: #FFFFFF;

  --font-primary: "Cormorant Garamond", Georgia, serif;
  --font-secondary: "Jost", "Segoe UI", sans-serif;
  --font-tertiary: "Lora", Georgia, serif;
  --font-logo-z: "Italianno", cursive;
}

/* Base Reset and Typography */
html {
  scroll-behavior: smooth;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background-color: var(--offwhite);
  color: var(--obsidian);
  font-family: var(--font-tertiary);
  font-size: 16px;
  line-height: 1.7;
}

/* Fixed Desktop Container */
.container {
  width: 960px;
  margin: 0 auto;
  padding-bottom: 40px;
}

/* Header and Typographic Logo */
.site-header {
  text-align: center;
  padding: 28px 0 30px;
}

.logo {
  display: inline-flex;
  align-items: baseline;
  justify-content: center;
  text-decoration: none;
}

.logo-z {
  font-family: var(--font-logo-z);
  font-size: 84px;
  font-weight: 400;
  font-style: normal;
  color: var(--bronze);
  line-height: 1;
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
}

.logo-rest {
  font-family: var(--font-primary);
  font-style: italic;
  font-weight: 500;
  font-size: 44px;
  color: var(--obsidian);
  margin-left: -4px;
  letter-spacing: 1px;
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
}

.logo-rule {
  width: 80px;
  height: 1px;
  background-color: var(--bronze);
  margin: 10px auto 0;
}

/* Navigation Bar */
.site-nav {
  background-color: var(--obsidian);
  border-radius: 10px;
  padding: 16px 32px;
  margin-bottom: 24px;
}

.nav-list {
  list-style: none;
  display: flex;
  justify-content: space-evenly;
  align-items: center;
}

.nav-link,
.nav-link:link,
.nav-link:visited,
.nav-link:active {
  display: inline-block;
  font-family: var(--font-secondary);
  font-weight: 500;
  font-size: 20px;
  letter-spacing: 1px;
  color: #F2EEE8;
  text-decoration: none;
  white-space: nowrap;
  padding: 10px 26px;
  border-radius: 8px;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.45);
  transition: background-color 0.3s ease;
}

.nav-link:hover,
.nav-link.active {
  background-color: var(--bronze-deep);
  color: #F2EEE8;
}

/* Hero Banner */
@keyframes bannerZoom {
  from {
    transform: scale(1);
  }
  to {
    transform: scale(1.05);
  }
}

.banner {
  position: relative;
  width: 100%;
  height: 290px;
  border-radius: 12px;
  overflow: hidden;
  background-color: var(--bronze);
  margin-bottom: 28px;
}

.banner-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  color: var(--white);
  animation: bannerZoom 8s ease-out forwards;
}

.banner-overlay {
  position: absolute;
  inset: 0;
  background-color: var(--obsidian);
  opacity: 0.76;
}

.banner-content {
  position: absolute;
  left: 36px;
  top: 50%;
  transform: translateY(-50%);
  max-width: 600px;
  padding-left: 20px;
  border-left: 3px solid var(--bronze);
  color: var(--white);
  z-index: 1;
}

.banner-heading {
  font-family: var(--font-primary);
  font-style: italic;
  font-weight: 500;
  font-size: 56px;
  line-height: 1.1;
  margin-bottom: 10px;
  color: var(--white);
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.55);
}

.banner-text {
  font-family: var(--font-tertiary);
  font-size: 16px;
  line-height: 1.7;
  color: var(--white);
}

/* Three-Card Row with 3D Lift & Stacked-Paper Depth */
@keyframes cardFadeUp {
  from {
    opacity: 0;
    translate: 0 30px;
  }
  to {
    opacity: 1;
    translate: 0 0;
  }
}

.cards {
  display: flex;
  gap: 24px;
  align-items: stretch;
  margin-bottom: 52px;
}

.card-wrap {
  position: relative;
  flex: 1;
  display: flex;
  perspective: 1000px;
  animation: cardFadeUp 0.8s ease both;
}

.card-wrap:nth-child(1) {
  animation-delay: 0s;
}

.card-wrap:nth-child(2) {
  animation-delay: 0.15s;
}

.card-wrap:nth-child(3) {
  animation-delay: 0.3s;
}

/* Stacked-paper layer behind each card */
.card-wrap::before {
  content: "";
  position: absolute;
  top: 8px;
  bottom: -8px;
  left: 6px;
  right: 6px;
  background-color: var(--paper-stack);
  border-radius: 12px;
  box-shadow: 0 8px 18px rgba(28, 25, 23, 0.14);
  z-index: 0;
  transition: transform 0.4s ease, box-shadow 0.4s ease;
}

.card-wrap:hover::before {
  transform: translateY(4px);
  box-shadow: 0 12px 24px rgba(28, 25, 23, 0.18);
}

.card {
  position: relative;
  z-index: 1;
  width: 100%;
  background-color: var(--beige);
  border-radius: 12px;
  border: 1px solid rgba(169, 113, 59, 0.18);
  padding: 20px;
  display: flex;
  flex-direction: column;
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.7),
    0 1px 2px rgba(28, 25, 23, 0.12),
    0 6px 12px rgba(28, 25, 23, 0.12),
    0 18px 32px rgba(28, 25, 23, 0.14);
  transition: transform 0.4s ease, box-shadow 0.4s ease;
}

.card-wrap:hover .card {
  transform: translateY(-12px) rotateX(3deg);
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.7),
    0 28px 48px rgba(28, 25, 23, 0.28);
}

.card-title {
  font-family: var(--font-primary);
  font-style: italic;
  font-weight: 600;
  font-size: 32px;
  color: var(--obsidian);
  margin-bottom: 14px;
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
}

.card-title::after {
  content: "";
  display: block;
  width: 0;
  height: 3px;
  background-color: var(--bronze);
  margin-top: 6px;
  transition: width 0.4s ease;
}

.card-wrap:hover .card-title::after {
  width: 60px;
}

.card-image-wrap {
  position: relative;
  width: 100%;
  height: 170px;
  border-radius: 8px;
  overflow: hidden;
  background-color: var(--bronze);
  margin-bottom: 16px;
}

.card-image-wrap::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 8px;
  box-shadow: inset 0 0 18px rgba(0, 0, 0, 0.25);
  pointer-events: none;
}

.card-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  color: var(--white);
  transition: transform 0.6s ease;
}

.card-wrap:hover .card-image {
  transform: scale(1.08);
}

.card-text {
  font-family: var(--font-tertiary);
  font-size: 16px;
  line-height: 1.7;
  color: var(--obsidian);
  margin-bottom: 16px;
}

.card-link {
  margin-top: auto;
  align-self: flex-start;
  font-family: var(--font-secondary);
  font-weight: 500;
  font-size: 15px;
  transition: color 0.2s ease;
}

.card a {
  color: #7A4A1E;
  text-decoration: underline;
  text-shadow: 0 1px 1px rgba(28, 25, 23, 0.18);
}

.card a:hover {
  color: #A9713B;
}

.card a::after {
  content: "\00a0\2192";
  display: inline-block;
  transition: transform 0.3s ease;
}

.card a:hover::after {
  transform: translateX(6px);
}

.hours-list {
  list-style: none;
  margin-top: auto;
  font-family: var(--font-tertiary);
  font-size: 16px;
  line-height: 1.7;
  color: var(--obsidian);
}

/* Footer */
.site-footer {
  padding-top: 8px;
}

.footer-top {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 16px;
}

.footer-z {
  font-size: 48px;
  flex-shrink: 0;
}

.footer-line {
  flex: 1;
  height: 1px;
  background-color: var(--obsidian);
}

.footer-credit {
  text-align: center;
  font-family: var(--font-tertiary);
  font-size: 14px;
  color: var(--obsidian);
  letter-spacing: 0.04em;
}

/* Menu Page */
.menu-header {
  text-align: center;
  padding: 12px 0 24px;
}

.menu-title {
  font-family: var(--font-primary);
  font-style: italic;
  font-weight: 500;
  font-size: 56px;
  line-height: 1.1;
  color: var(--obsidian);
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
  margin-bottom: 10px;
}

.menu-intro {
  font-family: var(--font-tertiary);
  font-size: 16px;
  line-height: 1.7;
  color: var(--obsidian);
}

.menu-ornament {
  width: 80px;
  height: 1px;
  background-color: var(--bronze);
  margin: 16px auto 0;
}

.cuisine-jump {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  margin-bottom: 36px;
}

.cuisine-jump-sep {
  color: var(--bronze);
  font-family: var(--font-secondary);
  font-size: 18px;
  user-select: none;
}

.cuisine-jump-link {
  font-family: var(--font-secondary);
  font-weight: 500;
  font-size: 18px;
  letter-spacing: 0.5px;
  color: var(--obsidian);
  text-decoration: none;
  padding: 6px 16px;
  border-radius: 8px;
  text-shadow: 0 1px 1px rgba(28, 25, 23, 0.18);
  transition: background-color 0.3s ease, color 0.3s ease;
}

.cuisine-jump-link:hover {
  background-color: var(--bronze-deep);
  color: #F2EEE8;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.45);
}

.cuisine-section {
  margin-bottom: 52px;
  scroll-margin-top: 20px;
}

.cuisine-heading-row {
  display: flex;
  align-items: center;
  gap: 18px;
  margin-bottom: 22px;
}

.cuisine-heading {
  font-family: var(--font-primary);
  font-style: italic;
  font-weight: 600;
  font-size: 36px;
  line-height: 1.15;
  color: var(--obsidian);
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
  white-space: nowrap;
}

.cuisine-line {
  flex: 1;
  height: 1px;
  background-color: var(--bronze);
  opacity: 0.65;
}

.dish-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  align-items: stretch;
}

.dish-grid .card-wrap:nth-child(1) {
  animation-delay: 0s;
}

.dish-grid .card-wrap:nth-child(2) {
  animation-delay: 0.12s;
}

.dish-grid .card-wrap:nth-child(3) {
  animation-delay: 0.24s;
}

.dish-grid .card-wrap:nth-child(4) {
  animation-delay: 0.36s;
}

.dish-card {
  padding: 16px;
}

.dish-image-wrap {
  position: relative;
  width: 100%;
  height: 150px;
  border-radius: 8px;
  overflow: hidden;
  background-color: var(--bronze);
  margin-bottom: 12px;
}

.dish-image-wrap::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 8px;
  box-shadow: inset 0 0 18px rgba(0, 0, 0, 0.25);
  pointer-events: none;
}

.dish-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  color: var(--white);
  transition: transform 0.6s ease;
}

.card-wrap:hover .dish-image {
  transform: scale(1.08);
}

.dish-image-placeholder {
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #8F5B2B, #A9713B);
}

.dish-tag {
  align-self: flex-start;
  font-family: var(--font-secondary);
  font-weight: 500;
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 1px;
  background-color: var(--bronze-deep);
  color: #F2EEE8;
  padding: 3px 10px;
  border-radius: 999px;
  margin-bottom: 10px;
  text-shadow: 0 1px 1px rgba(0, 0, 0, 0.35);
}

.dish-name {
  font-family: var(--font-primary);
  font-style: italic;
  font-weight: 600;
  font-size: 24px;
  line-height: 1.2;
  color: var(--obsidian);
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
  margin-bottom: 8px;
}

.dish-desc {
  font-family: var(--font-tertiary);
  font-size: 14px;
  line-height: 1.6;
  color: var(--obsidian);
  margin-bottom: 14px;
}

.dish-price {
  margin-top: auto;
  font-family: var(--font-secondary);
  font-weight: 500;
  font-size: 18px;
  color: #7A4A1E;
  text-shadow: 0 1px 1px rgba(28, 25, 23, 0.18);
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.001ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.001ms !important;
  }

  .banner-image {
    animation: none !important;
    transform: none !important;
  }

  .card-wrap {
    animation: none !important;
    opacity: 1 !important;
    translate: none !important;
  }

  .card-wrap:hover::before,
  .card-wrap:hover .card,
  .card-wrap:hover .card-image,
  .card-wrap:hover .dish-image,
  .card a:hover::after {
    transform: none !important;
  }
}
```

**`./css/menu.css`**

```css
/* Zenora Menu page. Self-contained: header, nav, footer and dish cards.
   Fonts are loaded from ../fonts/. If your filenames differ, edit the src lines below. */

@font-face { font-family: "Italianno"; src: url("../fonts/Italianno-Regular.ttf") format("truetype"); font-weight: 400; font-style: normal; font-display: swap; }
@font-face { font-family: "Cormorant Garamond"; src: url("../fonts/CormorantGaramond-MediumItalic.ttf") format("truetype"); font-weight: 500; font-style: italic; font-display: swap; }
@font-face { font-family: "Cormorant Garamond"; src: url("../fonts/CormorantGaramond-SemiBoldItalic.ttf") format("truetype"); font-weight: 600; font-style: italic; font-display: swap; }
@font-face { font-family: "Jost"; src: url("../fonts/Jost-Regular.ttf") format("truetype"); font-weight: 400; font-style: normal; font-display: swap; }
@font-face { font-family: "Jost"; src: url("../fonts/Jost-Medium.ttf") format("truetype"); font-weight: 500; font-style: normal; font-display: swap; }
@font-face { font-family: "Lora"; src: url("../fonts/Lora-Regular.ttf") format("truetype"); font-weight: 400; font-style: normal; font-display: swap; }

:root {
  --obsidian: #1C1917;
  --bronze: #A9713B;
  --bronze-deep: #8F5B2B;
  --bronze-text: #7A4A1E;
  --beige: #E6DDD1;
  --beige-dark: #D8CCBC;
  --offwhite: #F2EEE8;
  --white: #FFFFFF;

  --font-primary: "Cormorant Garamond", Georgia, serif;
  --font-secondary: "Jost", "Segoe UI", sans-serif;
  --font-tertiary: "Lora", Georgia, serif;
  --font-logo-z: "Italianno", cursive;
}

* { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; }

body {
  background: var(--offwhite);
  color: var(--obsidian);
  font-family: var(--font-tertiary);
  font-size: 16px;
  line-height: 1.7;
}

.page { width: 960px; margin: 0 auto; padding: 32px 0 40px; }

/* ---------- Logo and header ---------- */
.site-header { text-align: center; margin-bottom: 28px; }

.logo { display: inline-flex; align-items: baseline; text-decoration: none; }

.logo-z {
  font-family: var(--font-logo-z);
  font-size: 84px;
  line-height: 1;
  color: var(--bronze);
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
}

.logo-rest {
  font-family: var(--font-primary);
  font-style: italic;
  font-weight: 500;
  font-size: 44px;
  letter-spacing: 1px;
  margin-left: -4px;
  color: var(--obsidian);
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
}

.ornament { display: block; width: 80px; height: 1px; background: var(--bronze); margin: 6px auto 0; }

/* ---------- Navigation ---------- */
.main-nav {
  display: flex;
  justify-content: space-around;
  align-items: center;
  background: var(--obsidian);
  border-radius: 14px;
  padding: 14px 20px;
  margin-bottom: 36px;
}

.main-nav a {
  font-family: var(--font-secondary);
  font-size: 20px;
  font-weight: 500;
  letter-spacing: 1px;
  color: var(--offwhite);
  text-decoration: none;
  padding: 10px 26px;
  border-radius: 8px;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.45);
  transition: background-color 0.3s ease;
}

.main-nav a:link, .main-nav a:visited, .main-nav a:hover, .main-nav a:active { color: var(--offwhite); }
.main-nav a:hover, .main-nav a.active { background-color: var(--bronze-deep); }

/* ---------- Menu intro ---------- */
.menu-intro { text-align: center; margin-bottom: 40px; }

.menu-intro h1 {
  font-family: var(--font-primary);
  font-style: italic;
  font-weight: 500;
  font-size: 56px;
  line-height: 1.1;
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
}

.menu-intro p { max-width: 520px; margin: 10px auto 0; }

.cuisine-links { display: flex; justify-content: center; gap: 12px; margin-top: 24px; }

.cuisine-links a {
  font-family: var(--font-secondary);
  font-size: 18px;
  font-weight: 500;
  letter-spacing: 1px;
  color: var(--obsidian);
  text-decoration: none;
  padding: 8px 22px;
  border-radius: 8px;
  text-shadow: 0 1px 1px rgba(28, 25, 23, 0.18);
  transition: background-color 0.3s ease;
}

.cuisine-links a:hover { background-color: var(--bronze-deep); color: var(--offwhite); text-shadow: 0 1px 2px rgba(0, 0, 0, 0.45); }

/* ---------- Cuisine sections ---------- */
.cuisine { margin-bottom: 48px; scroll-margin-top: 20px; }

.cuisine h2 {
  font-family: var(--font-primary);
  font-style: italic;
  font-weight: 600;
  font-size: 36px;
  line-height: 1.2;
  margin-bottom: 18px;
  padding-bottom: 8px;
  border-bottom: 1px solid var(--bronze);
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
}

.dish-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; padding-bottom: 14px; }

/* ---------- Dish cards (layered depth) ---------- */
.dish {
  position: relative;
  isolation: isolate;
  display: flex;
  flex-direction: column;
  background: var(--beige);
  border: 1px solid rgba(169, 113, 59, 0.18);
  border-radius: 14px;
  padding: 14px;
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.7),
    0 1px 2px rgba(28, 25, 23, 0.12),
    0 6px 12px rgba(28, 25, 23, 0.12),
    0 18px 32px rgba(28, 25, 23, 0.14);
  transition: transform 0.4s ease, box-shadow 0.4s ease;
  animation: rise 0.8s ease both;
}

/* Second card peeking out underneath */
.dish::before {
  content: "";
  position: absolute;
  inset: 8px 8px -8px 8px;
  background: var(--beige-dark);
  border-radius: 14px;
  z-index: -1;
  box-shadow: 0 6px 12px rgba(28, 25, 23, 0.14);
  transition: inset 0.4s ease;
}

.dish:hover {
  transform: perspective(1000px) translateY(-12px) rotateX(3deg);
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.7),
    0 28px 48px rgba(28, 25, 23, 0.28);
}

.dish:hover::before { inset: 12px 8px -12px 8px; }

.dish-grid .dish:nth-child(2) { animation-delay: 0.12s; }
.dish-grid .dish:nth-child(3) { animation-delay: 0.24s; }
.dish-grid .dish:nth-child(4) { animation-delay: 0.36s; }

.dish-photo {
  position: relative;
  height: 150px;
  border-radius: 8px;
  overflow: hidden;
  background: #CDB79B;
  margin-bottom: 12px;
}

.dish-photo img { width: 100%; height: 100%; object-fit: cover; display: block; transition: transform 0.6s ease; }
.dish:hover .dish-photo img { transform: scale(1.08); }

/* Inset shadow over the photo */
.dish-photo::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 8px;
  box-shadow: inset 0 0 18px rgba(0, 0, 0, 0.25);
  pointer-events: none;
}

.tag {
  align-self: flex-start;
  font-family: var(--font-secondary);
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 1px;
  text-transform: uppercase;
  background: var(--bronze-deep);
  color: var(--offwhite);
  padding: 2px 10px;
  border-radius: 999px;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.45);
}

.dish h3 {
  font-family: var(--font-primary);
  font-style: italic;
  font-weight: 600;
  font-size: 24px;
  line-height: 1.15;
  margin: 10px 0 6px;
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
}

/* Tertiary text: no text-shadow */
.dish p { font-size: 14px; line-height: 1.6; margin-bottom: 12px; }

.price {
  margin-top: auto;
  font-family: var(--font-secondary);
  font-size: 18px;
  font-weight: 500;
  color: var(--bronze-text);
  text-shadow: 0 1px 1px rgba(28, 25, 23, 0.18);
}

/* ---------- Footer ---------- */
.site-footer { margin-top: 24px; }
.footer-line { display: flex; align-items: center; gap: 14px; }
.footer-z { font-size: 48px; }
.rule { flex: 1; height: 1px; background: var(--obsidian); }
.site-footer p { text-align: center; font-size: 14px; margin-top: 10px; }

/* ---------- Motion ---------- */
@keyframes rise {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  .dish, .dish::before, .dish-photo img, .main-nav a, .cuisine-links a { animation: none; transition: none; }
  .dish:hover, .dish:hover .dish-photo img { transform: none; }
}
/* Fix: hover lift, clipping and stacking */
.dish {
  animation-fill-mode: backwards;   /* lets the hover lift work after the fade-in */
  position: relative;
}
.dish:hover { z-index: 5; }          /* lifted card stays above its neighbours */
.dish-grid { padding: 14px 0 28px; } /* room for the top lift and the bottom layer */
.cuisine { margin-bottom: 56px; overflow: visible; }
.page { overflow: visible; }

/* Fix: draw the stacked-paper layers with shadows, not a pseudo-element */
.dish::before { content: none; }

.dish {
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.7),
    0 10px 0 -5px var(--beige-dark),
    0 18px 0 -10px #CBBDA9,
    0 24px 30px -8px rgba(28, 25, 23, 0.30);
}

.dish:hover {
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.7),
    0 12px 0 -5px var(--beige-dark),
    0 22px 0 -10px #CBBDA9,
    0 38px 46px -10px rgba(28, 25, 23, 0.38);
}
```

**`./css/administration.css`**

```css
/* Zenora Administration page. Loads after menu.css, which provides fonts,
   colors, header, nav, footer and the intro block. */

.staff-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 28px 24px;
  padding-bottom: 20px;
}

/* ---------- Staff cards (same layered depth as the dish cards) ---------- */
.member {
  position: relative;
  isolation: isolate;
  display: flex;
  flex-direction: column;
  background: var(--beige);
  border: 1px solid rgba(169, 113, 59, 0.18);
  border-radius: 14px;
  padding: 14px 14px 20px;
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.7),
    0 1px 2px rgba(28, 25, 23, 0.12),
    0 6px 12px rgba(28, 25, 23, 0.12),
    0 18px 32px rgba(28, 25, 23, 0.14);
  transition: transform 0.4s ease, box-shadow 0.4s ease;
  animation: rise 0.8s ease both;
}

/* Second card peeking out underneath */
.member::before {
  content: "";
  position: absolute;
  inset: 8px 8px -8px 8px;
  background: var(--beige-dark);
  border-radius: 14px;
  z-index: -1;
  box-shadow: 0 6px 12px rgba(28, 25, 23, 0.14);
  transition: inset 0.4s ease;
}

.member:hover {
  transform: perspective(1000px) translateY(-12px) rotateX(3deg);
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.7),
    0 28px 48px rgba(28, 25, 23, 0.28);
}

.member:hover::before { inset: 12px 8px -12px 8px; }

.staff-grid .member:nth-child(2) { animation-delay: 0.12s; }
.staff-grid .member:nth-child(3) { animation-delay: 0.24s; }
.staff-grid .member:nth-child(4) { animation-delay: 0.36s; }
.staff-grid .member:nth-child(5) { animation-delay: 0.48s; }
.staff-grid .member:nth-child(6) { animation-delay: 0.60s; }

/* Portrait with inset shadow */
.member-photo {
  position: relative;
  height: 280px;
  border-radius: 8px;
  overflow: hidden;
  background: #CDB79B;
  margin-bottom: 16px;
}

.member-photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center top;
  display: block;
  transition: transform 0.6s ease;
}

.member:hover .member-photo img { transform: scale(1.06); }

.member-photo::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 8px;
  box-shadow: inset 0 0 18px rgba(0, 0, 0, 0.25);
  pointer-events: none;
}

/* Primary font: name */
.member h2 {
  font-family: var(--font-primary);
  font-style: italic;
  font-weight: 600;
  font-size: 30px;
  line-height: 1.15;
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
}

/* Secondary font: designation, with a short bronze line above the text */
.role {
  display: inline-block;
  align-self: flex-start;
  font-family: var(--font-secondary);
  font-size: 17px;
  font-weight: 500;
  letter-spacing: 1px;
  color: var(--bronze-text);
  margin: 6px 0 10px;
  padding-top: 8px;
  border-top: 1px solid var(--bronze);
  text-shadow: 0 1px 1px rgba(28, 25, 23, 0.18);
}

/* Tertiary font: bio, no text-shadow */
.member p { font-size: 14px; line-height: 1.6; }

@media (prefers-reduced-motion: reduce) {
  .member, .member::before, .member-photo img { animation: none; transition: none; }
  .member:hover, .member:hover .member-photo img { transform: none; }
}
.member { animation-fill-mode: backwards; }
.member:hover { z-index: 5; }
.staff-grid { padding: 14px 0 32px; }

/* Fix: same stacked-paper shadows for the team cards */
.member::before { content: none; }

.member {
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.7),
    0 10px 0 -5px var(--beige-dark),
    0 18px 0 -10px #CBBDA9,
    0 24px 30px -8px rgba(28, 25, 23, 0.30);
}

.member:hover {
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.7),
    0 12px 0 -5px var(--beige-dark),
    0 22px 0 -10px #CBBDA9,
    0 38px 46px -10px rgba(28, 25, 23, 0.38);
}
```

**`./css/contact.css`**

```css
/* Zenora Contact page. Loads after menu.css (fonts, colors, header, nav, footer). */

.contact-layout {
  display: grid;
  grid-template-columns: 1fr 1.25fr;
  gap: 32px;
  align-items: stretch;
  padding: 14px 0 40px;
}

/* ---------- Cards with stacked-paper depth (shadows only, so nothing covers the card) ---------- */
.contact-card {
  background: var(--beige);
  border: 1px solid rgba(169, 113, 59, 0.18);
  border-radius: 14px;
  padding: 28px 28px 32px;
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.7),
    0 10px 0 -5px var(--beige-dark),
    0 18px 0 -10px #CBBDA9,
    0 24px 30px -8px rgba(28, 25, 23, 0.30);
  animation: rise 0.8s ease backwards;
}

.form-card { animation-delay: 0.15s; }

/* ---------- Details column ---------- */
.detail { padding-bottom: 18px; margin-bottom: 18px; border-bottom: 1px solid rgba(169, 113, 59, 0.35); }
.detail:last-child { border-bottom: 0; margin-bottom: 0; padding-bottom: 0; }

/* Primary font headings */
.detail h2,
.form-title {
  font-family: var(--font-primary);
  font-style: italic;
  font-weight: 600;
  font-size: 28px;
  line-height: 1.2;
  margin-bottom: 6px;
  text-shadow: 0 1px 2px rgba(28, 25, 23, 0.22);
}

.form-title { font-size: 32px; margin-bottom: 18px; }

/* Tertiary font values: no text-shadow */
.detail address { font-style: normal; font-size: 16px; line-height: 1.7; }
.detail p { font-size: 16px; }

.detail a {
  color: var(--bronze-text);
  text-decoration: underline;
  text-underline-offset: 3px;
}
.detail a:hover { color: var(--bronze); }

.hours { list-style: none; }
.hours li { display: flex; justify-content: space-between; padding: 2px 0; font-size: 16px; }

/* ---------- Form ---------- */
.field { display: flex; flex-direction: column; margin-bottom: 14px; }
.row { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.row.three { grid-template-columns: 1.3fr 1fr 0.8fr; }

/* Secondary font labels */
label {
  font-family: var(--font-secondary);
  font-size: 15px;
  font-weight: 500;
  letter-spacing: 0.5px;
  margin-bottom: 4px;
  text-shadow: 0 1px 1px rgba(28, 25, 23, 0.18);
}

input, select, textarea {
  font-family: var(--font-tertiary);
  font-size: 15px;
  color: var(--obsidian);
  background: var(--offwhite);
  border: 1px solid rgba(169, 113, 59, 0.55);
  border-radius: 8px;
  padding: 10px 12px;
  width: 100%;
  box-shadow: inset 0 1px 3px rgba(28, 25, 23, 0.12);
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
}

textarea { resize: vertical; min-height: 96px; }

input:focus, select:focus, textarea:focus {
  outline: none;
  border-color: var(--bronze-deep);
  box-shadow: inset 0 1px 3px rgba(28, 25, 23, 0.12), 0 0 0 3px rgba(169, 113, 59, 0.25);
}

button {
  font-family: var(--font-secondary);
  font-size: 18px;
  font-weight: 500;
  letter-spacing: 1px;
  color: var(--offwhite);
  background: var(--obsidian);
  border: 0;
  border-radius: 8px;
  padding: 12px 28px;
  cursor: pointer;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.45);
  transition: background-color 0.3s ease;
}

button:hover { background-color: var(--bronze-deep); }

@media (prefers-reduced-motion: reduce) {
  .contact-card { animation: none; }
  input, select, textarea, button { transition: none; }
}
```

**`./css/footer.css`**

```css
/* Zenora footer. Self-contained so it works on every page.
   Fonts (Italianno, Cormorant Garamond, Jost, Lora) are already declared by each page's own CSS. */

.zen-footer {
  margin-top: 32px;
  background: #1C1917;
  color: #F2EEE8;
  border-radius: 14px;
  padding: 36px 40px 22px;
  font-family: "Lora", Georgia, serif;
  box-shadow: 0 18px 30px -12px rgba(28, 25, 23, 0.45);
}

.zf-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 32px;
  padding-bottom: 26px;
  border-bottom: 1px solid #A9713B;
}

/* ---------- Brand ---------- */
.zf-logo {
  display: inline-flex;
  align-items: baseline;
  text-decoration: none;
}

.zf-z {
  font-family: "Italianno", cursive;
  font-size: 72px;
  line-height: 1;
  color: #C48A4E;
  text-shadow: 0 2px 6px rgba(0, 0, 0, 0.55);
}

.zf-rest {
  font-family: "Cormorant Garamond", Georgia, serif;
  font-style: italic;
  font-weight: 500;
  font-size: 40px;
  letter-spacing: 1px;
  margin-left: -4px;
  color: #F2EEE8;
  text-shadow: 0 2px 6px rgba(0, 0, 0, 0.55);
}

.zf-reg {
  font-family: "Jost", "Segoe UI", sans-serif;
  font-size: 14px;
  color: #C48A4E;
  margin-left: 3px;
  align-self: flex-start;
  margin-top: 14px;
}

.zf-tag {
  font-family: "Cormorant Garamond", Georgia, serif;
  font-style: italic;
  font-weight: 500;
  font-size: 20px;
  color: #D8CCBC;
  margin-top: 2px;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
}

/* ---------- Follow us ---------- */
.zf-follow { text-align: right; }

.zf-follow h2 {
  font-family: "Cormorant Garamond", Georgia, serif;
  font-style: italic;
  font-weight: 600;
  font-size: 28px;
  line-height: 1.2;
  margin-bottom: 12px;
  color: #F2EEE8;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
}

.zf-social { list-style: none; display: flex; gap: 12px; justify-content: flex-end; }

.zf-social a {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  border: 1px solid #A9713B;
  border-radius: 50%;
  color: #F2EEE8;
  transition: background-color 0.3s ease, transform 0.3s ease, box-shadow 0.3s ease;
}

.zf-social a:hover,
.zf-social a:focus-visible {
  background-color: #8F5B2B;
  transform: translateY(-4px);
  box-shadow: 0 10px 16px -6px rgba(0, 0, 0, 0.6);
  outline: none;
}

/* ---------- Legal lines (body font, no text-shadow) ---------- */
.zf-legal { text-align: center; padding-top: 18px; }
.zf-legal p { font-size: 14px; line-height: 1.7; color: #D8CCBC; }
.zf-legal sup { font-size: 10px; line-height: 0; }
.zf-marks { font-size: 13px; opacity: 0.85; }
.zf-credit { margin-top: 6px; color: #F2EEE8; }

@media (prefers-reduced-motion: reduce) {
  .zf-social a { transition: none; }
  .zf-social a:hover { transform: none; }
}
```

## OUTPUT:

**Home Page**

![Home Page](screenshots/Home.png)

**Menu Page**

![Menu Page](screenshots/Menu.png)

**Administration Page**

![Administration Page](screenshots/Admin.png)

**Contact Page**

![Contact Page](screenshots/Contact.png)

## RESULT:
The program for designing the ZENORA restaurant website using HTML and CSS is completed successfully.
