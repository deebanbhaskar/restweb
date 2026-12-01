# Ex.05: Restaurant Website

**Date:** 01/12/2026  
**Register Number:** 26005061  
**Name:** Santosh Kumaran S  
**Experiment:** 19AI414 – Ex.05: Complex Problem – Restaurant Website

## AIM

To design and develop a complete, responsive restaurant website using HTML5 and CSS3.

## ALGORITHM

1. Create a project folder containing the HTML pages, stylesheet and image assets.
2. Create `index.html` as the home page with navigation, introduction, featured dishes and opening hours.
3. Create `menu.html` to display the restaurant menu in separate categories.
4. Create `admin.html` to display the six-member administration team.
5. Create `contact.html` to display address, telephone, email, opening hours and an HTML enquiry form.
6. Create `style.css` with the shared restaurant theme, layout, grid, flexbox and responsive rules.
7. Store all photographs locally in the `images/` folder.
8. Test every page in a browser and verify navigation, layout and responsiveness.
9. Publish the completed website using GitHub Pages.

## DESIGN STEPS

### 1. Project Structure

The website uses one shared stylesheet and four HTML pages:

- `index.html` – Home page
- `menu.html` – Menu page
- `admin.html` – Administration page
- `contact.html` – Contact page
- `style.css` – Shared responsive stylesheet
- `images/` – Local image assets
- `screenshots/` – README output screenshots

### 2. Design Theme

The MADRAS LEAF visual theme uses deep green, antique gold, warm ivory and soft beige.

| Colour | Hex Code |
|---|---|
| Deep Forest Green | `#173D32` |
| Dark Green | `#102B24` |
| Antique Gold | `#C6A15B` |
| Warm Ivory | `#F8F4E9` |
| Soft Beige | `#E9E0CF` |
| Dark Text | `#252820` |

### 3. Layout and Navigation

Every page contains a header, restaurant brand, main navigation, page content and footer. CSS Grid and Flexbox are used for card layouts and responsive sections.

## PROGRAM

### Index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="MADRAS LEAF - Authentic South Indian cuisine in Tamil Nadu.">
  <title>MADRAS LEAF | Authentic South Indian Cuisine</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <a class="brand" href="index.html" aria-label="MADRAS LEAF home">
      <span class="brand-mark">ML</span>
      <span><strong>MADRAS LEAF</strong><small>Authentic South Indian Cuisine</small></span>
    </a>
  </header>
  <nav class="main-nav" aria-label="Main navigation">
    <a class="active" href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="admin.html">Administration</a>
    <a href="contact.html">Contact Us</a>
  </nav>

  <main>
    <section class="hero">
      <div class="hero-content">
        <p class="eyebrow">From Tamil Nadu, with love</p>
        <h1>A Taste of Tradition, Served with Love.</h1>
        <p>Discover generous South Indian flavours, timeless recipes and warm hospitality at MADRAS LEAF.</p>
        <a class="button" href="menu.html">Explore Our Menu</a>
      </div>
    </section>

    <section class="intro section" aria-labelledby="welcome-title">
      <div>
        <p class="eyebrow">Welcome to Madras Leaf</p>
        <h2 id="welcome-title">Rooted in tradition. Crafted for today.</h2>
      </div>
      <p>Our kitchen celebrates the honest flavours of Tamil Nadu - crisp dosas, fragrant biryani, comforting meals and freshly brewed filter coffee. Every plate is prepared with care, fresh ingredients and a generous spirit.</p>
    </section>

    <section class="feature-grid section" aria-label="Restaurant highlights">
      <article class="feature-card">
        <span class="feature-number">01</span>
        <h2>Our Signature Dishes</h2>
        <p>Beloved classics from ghee roast dosas to slow-cooked biryanis.</p>
        <a href="menu.html">View signatures</a>
      </article>
      <article class="feature-card">
        <span class="feature-number">02</span>
        <h2>Fresh Ingredients</h2>
        <p>Carefully selected produce, aromatic spices and wholesome batters.</p>
        <a href="menu.html">Discover our kitchen</a>
      </article>
      <article class="feature-card">
        <span class="feature-number">03</span>
        <h2>Traditional Hospitality</h2>
        <p>Thoughtful service that makes every guest feel right at home.</p>
        <a href="contact.html">Plan your visit</a>
      </article>
    </section>

    <section class="featured section" aria-labelledby="featured-title">
      <div class="section-heading">
        <div>
          <p class="eyebrow">Guest favourites</p>
          <h2 id="featured-title">Featured from our kitchen</h2>
        </div>
        <a class="text-link" href="menu.html">See the complete menu</a>
      </div>
      <div class="featured-grid">
        <article><img src="images/chicken-biryani.jpg" alt="Chicken biryani"><h3>Chicken Biryani</h3><p>Fragrant rice, tender chicken and house-ground spice.</p></article>
        <article><img src="images/masala-dosa.jpg" alt="Masala dosa"><h3>Masala Dosa</h3><p>Golden and crisp, served with sambar and chutney.</p></article>
        <article><img src="images/filter-coffee.jpg" alt="South Indian filter coffee"><h3>Filter Coffee</h3><p>A warm, rich finish to every meal.</p></article>
      </div>
    </section>

    <section class="experience section">
      <img src="images/restaurant-interior.jpg" alt="Warm restaurant dining experience">
      <div class="experience-copy">
        <p class="eyebrow">The Madras Leaf experience</p>
        <h2>Come for the flavour. Stay for the feeling.</h2>
        <p>Whether it is a family lunch or an evening with friends, our dining room pairs authentic recipes with attentive, relaxed service.</p>
        <div class="hours">
          <h3>Opening Hours</h3>
          <p><span>Monday - Friday</span><strong>11:00 AM - 10:30 PM</strong></p>
          <p><span>Saturday - Sunday</span><strong>8:00 AM - 11:00 PM</strong></p>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="footer-brand"><strong>MADRAS LEAF</strong><span>Authentic South Indian Cuisine</span></div>
    <p>Designed and Developed by <strong>Deeban B</strong></p>
  </footer>
</body>
</html>
```

### Menu.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MADRAS LEAF | Menu</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <a class="brand" href="index.html"><span class="brand-mark">ML</span><span><strong>MADRAS LEAF</strong><small>Authentic South Indian Cuisine</small></span></a>
  </header>
  <nav class="main-nav" aria-label="Main navigation">
    <a href="index.html">Home</a><a class="active" href="menu.html">Menu</a><a href="admin.html">Administration</a><a href="contact.html">Contact Us</a>
  </nav>
  <main>
    <header class="page-header"><p class="eyebrow">Taste the tradition</p><h1>Our Menu</h1></header>

    <section class="menu-section" aria-labelledby="south-title">
      <h2 id="south-title" class="category-title">South Indian Specials</h2>
      <div class="menu-grid">
        <article class="menu-card"><img src="images/masala-dosa.jpg" alt="Masala dosa"><div class="menu-card-body"><h3>Masala Dosa</h3><p>Crisp rice and lentil dosa filled with spiced potato.</p><strong>₹90</strong></div></article>
        <article class="menu-card"><img src="images/ghee-roast-dosa.jpg" alt="Ghee roast dosa"><div class="menu-card-body"><h3>Ghee Roast Dosa</h3><p>Paper-crisp dosa enriched with fragrant ghee.</p><strong>₹120</strong></div></article>
        <article class="menu-card"><img src="images/idli-sambar.jpg" alt="Idli and sambar"><div class="menu-card-body"><h3>Idli and Sambar</h3><p>Soft steamed rice cakes with lentil sambar and chutney.</p><strong>₹60</strong></div></article>
        <article class="menu-card"><img src="images/pongal.jpg" alt="Ven pongal"><div class="menu-card-body"><h3>Pongal</h3><p>Comforting rice and lentils tempered with pepper and cashews.</p><strong>₹75</strong></div></article>
        <article class="menu-card"><img src="images/poori-masala.jpg" alt="Poori masala"><div class="menu-card-body"><h3>Poori Masala</h3><p>Puffy golden pooris with classic potato masala.</p><strong>₹85</strong></div></article>
      </div>
    </section>

    <section class="menu-section" aria-labelledby="main-title">
      <h2 id="main-title" class="category-title">Main Course</h2>
      <div class="menu-grid">
        <article class="menu-card"><img src="images/south-indian-meals.jpg" alt="South Indian meals"><div class="menu-card-body"><h3>South Indian Meals</h3><p>A complete platter of rice, sambar, poriyal and curd.</p><strong>₹180</strong></div></article>
        <article class="menu-card"><img src="images/chicken-biryani.jpg" alt="Chicken biryani"><div class="menu-card-body"><h3>Chicken Biryani</h3><p>Aromatic basmati rice layered with spiced chicken.</p><strong>₹220</strong></div></article>
        <article class="menu-card"><img src="images/mutton-biryani.jpg" alt="Mutton biryani"><div class="menu-card-body"><h3>Mutton Biryani</h3><p>Tender mutton and fragrant rice slow-cooked together.</p><strong>₹280</strong></div></article>
        <article class="menu-card"><img src="images/veg-biryani.jpg" alt="Vegetable biryani"><div class="menu-card-body"><h3>Veg Biryani</h3><p>Seasonal vegetables and basmati rice with herbs and spices.</p><strong>₹160</strong></div></article>
      </div>
    </section>

    <section class="menu-section" aria-labelledby="starter-title">
      <h2 id="starter-title" class="category-title">Starters</h2>
      <div class="menu-grid menu-grid-small">
        <article class="menu-card"><img src="images/gobi-65.jpg" alt="Gobi 65"><div class="menu-card-body"><h3>Gobi 65</h3><p>Crispy cauliflower tossed with curry leaves and chilli.</p><strong>₹150</strong></div></article>
        <article class="menu-card"><img src="images/paneer-65.jpg" alt="Paneer 65"><div class="menu-card-body"><h3>Paneer 65</h3><p>Spiced paneer fried crisp and finished with aromatic herbs.</p><strong>₹170</strong></div></article>
      </div>
    </section>

    <section class="menu-section" aria-labelledby="dessert-title">
      <h2 id="dessert-title" class="category-title">Desserts and Beverages</h2>
      <div class="menu-grid menu-grid-small">
        <article class="menu-card"><img src="images/gulab-jamun.jpg" alt="Gulab jamun"><div class="menu-card-body"><h3>Gulab Jamun</h3><p>Warm milk dumplings soaked in fragrant sugar syrup.</p><strong>₹70</strong></div></article>
        <article class="menu-card"><img src="images/filter-coffee.jpg" alt="Filter coffee"><div class="menu-card-body"><h3>Filter Coffee</h3><p>Traditional South Indian decoction topped with frothy milk.</p><strong>₹40</strong></div></article>
      </div>
    </section>
  </main>
  <footer class="site-footer"><div class="footer-brand"><strong>MADRAS LEAF</strong><span>Authentic South Indian Cuisine</span></div><p>Designed and Developed by <strong>Deeban B</strong></p></footer>
</body>
</html>
```

### Administration.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MADRAS LEAF | Administration</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header"><a class="brand" href="index.html"><span class="brand-mark">ML</span><span><strong>MADRAS LEAF</strong><small>Authentic South Indian Cuisine</small></span></a></header>
  <nav class="main-nav" aria-label="Main navigation"><a href="index.html">Home</a><a href="menu.html">Menu</a><a class="active" href="admin.html">Administration</a><a href="contact.html">Contact Us</a></nav>
  <main>
    <header class="page-header"><p class="eyebrow">The people behind the plate</p><h1>Our Administration</h1></header>
    <section class="team-grid" aria-label="Administration team">
      <article class="person-card"><img src="images/staff-1.jpg" alt="Rajesh Kumar"><h2>Rajesh Kumar</h2><p class="designation">Founder and Managing Director</p><p>Guides MADRAS LEAF with a lifelong passion for Tamil Nadu cuisine.</p></article>
      <article class="person-card"><img src="images/staff-2.jpg" alt="Meenakshi"><h2>Meenakshi</h2><p class="designation">General Manager</p><p>Ensures every service is warm, seamless and memorable.</p></article>
      <article class="person-card"><img src="images/staff-3.jpg" alt="Arun Prakash"><h2>Arun Prakash</h2><p class="designation">Executive Chef</p><p>Leads the kitchen with respect for tradition and fresh ideas.</p></article>
      <article class="person-card"><img src="images/staff-4.jpg" alt="Priya Lakshmi"><h2>Priya Lakshmi</h2><p class="designation">Operations Manager</p><p>Coordinates quality, supply and daily restaurant operations.</p></article>
      <article class="person-card"><img src="images/staff-5.jpg" alt="Karthik Raja"><h2>Karthik Raja</h2><p class="designation">Restaurant Supervisor</p><p>Oversees dining service and keeps every guest experience on course.</p></article>
      <article class="person-card"><img src="images/staff-6.jpg" alt="Divya Bharathi"><h2>Divya Bharathi</h2><p class="designation">Customer Relations Manager</p><p>Builds lasting guest relationships with care and attention.</p></article>
    </section>
  </main>
  <footer class="site-footer"><div class="footer-brand"><strong>MADRAS LEAF</strong><span>Authentic South Indian Cuisine</span></div><p>Designed and Developed by <strong>Deeban B</strong></p></footer>
</body>
</html>
```

### Contact.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MADRAS LEAF | Contact Us</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header"><a class="brand" href="index.html"><span class="brand-mark">ML</span><span><strong>MADRAS LEAF</strong><small>Authentic South Indian Cuisine</small></span></a></header>
  <nav class="main-nav" aria-label="Main navigation"><a href="index.html">Home</a><a href="menu.html">Menu</a><a href="admin.html">Administration</a><a class="active" href="contact.html">Contact Us</a></nav>
  <main>
    <header class="page-header"><p class="eyebrow">Visit MADRAS LEAF</p><h1>Contact Us</h1></header>
    <section class="contact-grid">
      <div class="contact-details">
        <article class="contact-card"><span>01</span><div><h2>Address</h2><p>24, Cathedral Road<br>Chennai, Tamil Nadu 600086<br>India</p></div></article>
        <article class="contact-card"><span>02</span><div><h2>Telephone</h2><p><a href="tel:+914423456789">+91 44 2345 6789</a></p></div></article>
        <article class="contact-card"><span>03</span><div><h2>Email</h2><p><a href="mailto:hello@madrasleaf.in">hello@madrasleaf.in</a></p></div></article>
        <article class="contact-card"><span>04</span><div><h2>Opening Hours</h2><p>Mon-Fri: 11:00 AM - 10:30 PM<br>Sat-Sun: 8:00 AM - 11:00 PM</p></div></article>
      </div>
      <form class="contact-form" action="#" method="post">
        <h2>Send an Enquiry</h2>
        <label for="name">Name</label>
        <input id="name" name="name" type="text" required>
        <label for="email">Email</label>
        <input id="email" name="email" type="email" required>
        <label for="phone">Phone</label>
        <input id="phone" name="phone" type="tel" required>
        <label for="message">Message</label>
        <textarea id="message" name="message" rows="5" required></textarea>
        <button type="submit">Send Enquiry</button>
        <p class="form-note">This is a static website. Enquiries cannot be submitted or delivered because no backend is connected.</p>
      </form>
    </section>
  </main>
  <footer class="site-footer"><div class="footer-brand"><strong>MADRAS LEAF</strong><span>Authentic South Indian Cuisine</span></div><p>Designed and Developed by <strong>Deeban B</strong></p></footer>
</body>
</html>
```

### Style.css

```css
:root {
  --forest: #173D32;
  --dark-green: #102B24;
  --gold: #C6A15B;
  --ivory: #F8F4E9;
  --beige: #E9E0CF;
  --text: #252820;
  --white: #FFFFFF;
}

* { box-sizing: border-box; }
html { scroll-behavior: smooth; }

body {
  margin: 0;
  overflow-x: hidden;
  background: var(--ivory);
  color: var(--text);
  font-family: "Trebuchet MS", Arial, sans-serif;
  line-height: 1.6;
}

img { display: block; max-width: 100%; }
a { color: inherit; }

.site-header,
.main-nav,
main,
.site-footer {
  width: min(1180px, calc(100% - 48px));
  margin-inline: auto;
}

.site-header {
  display: flex;
  justify-content: center;
  padding: 26px 0 20px;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 14px;
  color: var(--forest);
  text-decoration: none;
  text-align: left;
}

.brand-mark {
  display: grid;
  width: 62px;
  height: 62px;
  place-items: center;
  border: 2px solid var(--gold);
  border-radius: 50%;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 22px;
  letter-spacing: 1px;
}

.brand strong {
  display: block;
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(22px, 3vw, 34px);
  line-height: 1;
  letter-spacing: 0.12em;
}

.brand small {
  display: block;
  margin-top: 7px;
  color: var(--gold);
  font-size: 10px;
  font-weight: bold;
  letter-spacing: 0.28em;
  text-transform: uppercase;
}

.main-nav {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-bottom: 28px;
  padding: 8px;
  border-radius: 999px;
  background: var(--dark-green);
}

.main-nav a {
  padding: 9px 22px;
  border-radius: 999px;
  color: var(--ivory);
  font-size: 14px;
  font-weight: bold;
  text-decoration: none;
  transition: background 180ms ease, color 180ms ease;
}

.main-nav a:hover,
.main-nav a.active {
  background: var(--gold);
  color: var(--dark-green);
}

.hero {
  min-height: 520px;
  display: flex;
  align-items: flex-end;
  overflow: hidden;
  border-radius: 28px;
  background:
    linear-gradient(90deg, rgba(16,43,36,0.94) 0%, rgba(16,43,36,0.72) 48%, rgba(16,43,36,0.12) 78%),
    url("images/hero-banner.jpg") center 58% / cover no-repeat;
}

.hero-content {
  max-width: 610px;
  padding: 64px;
  color: var(--white);
}

.eyebrow {
  margin: 0 0 10px;
  color: var(--gold);
  font-size: 12px;
  font-weight: bold;
  letter-spacing: 0.22em;
  text-transform: uppercase;
}

.hero h1,
.page-header h1,
.intro h2,
.featured h2,
.experience h2,
.contact-form h2 {
  font-family: Georgia, "Times New Roman", serif;
}

.hero h1 {
  max-width: 560px;
  margin: 0;
  font-size: clamp(44px, 6vw, 74px);
  line-height: 1.02;
}

.hero-content > p:not(.eyebrow) {
  max-width: 520px;
  margin: 18px 0 28px;
  color: rgba(255,255,255,0.86);
  font-size: 17px;
}

.button {
  display: inline-block;
  padding: 13px 22px;
  border-radius: 999px;
  background: var(--gold);
  color: var(--dark-green);
  font-size: 14px;
  font-weight: bold;
  text-decoration: none;
  transition: transform 180ms ease, background 180ms ease;
}

.button:hover { transform: translateY(-2px); background: #D9B96F; }
.section { padding: 70px 0; }

.intro {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 70px;
  align-items: end;
  border-bottom: 1px solid rgba(23,61,50,0.14);
}

.intro h2,
.featured h2,
.experience h2 {
  margin: 0;
  color: var(--forest);
  font-size: clamp(34px, 4vw, 52px);
  line-height: 1.08;
}

.intro > p {
  margin: 0 0 4px;
  color: #55594F;
  font-size: 17px;
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
}

.feature-card {
  min-height: 270px;
  padding: 30px;
  border-radius: 22px;
  background: var(--beige);
  transition: transform 180ms ease, background 180ms ease;
}

.feature-card:nth-child(2) { background: var(--forest); color: var(--white); }
.feature-card:hover { transform: translateY(-5px); }
.feature-number { color: var(--gold); font-family: Georgia, serif; font-size: 14px; }
.feature-card h2 { margin: 60px 0 8px; font-family: Georgia, serif; font-size: 24px; }
.feature-card p { min-height: 52px; margin: 0 0 18px; font-size: 14px; opacity: 0.82; }
.feature-card a { color: var(--gold); font-size: 13px; font-weight: bold; }
.featured { padding-top: 20px; }

.section-heading {
  display: flex;
  justify-content: space-between;
  align-items: end;
  margin-bottom: 28px;
}

.text-link { margin-bottom: 8px; color: var(--forest); font-weight: bold; }

.featured-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
}

.featured-grid article {
  overflow: hidden;
  border-radius: 20px;
  background: var(--white);
  box-shadow: 0 12px 35px rgba(16,43,36,0.08);
}

.featured-grid img { width: 100%; height: 260px; object-fit: cover; }
.featured-grid h3 { margin: 18px 20px 4px; color: var(--forest); font-family: Georgia, serif; }
.featured-grid p { margin: 0 20px 20px; font-size: 14px; }

.experience {
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  align-items: center;
  gap: 38px;
  margin: 20px 0 70px;
  padding: 26px;
  border-radius: 28px;
  background: var(--beige);
}

.experience > img { width: 100%; height: 480px; border-radius: 20px; object-fit: cover; }
.experience-copy { padding: 24px 38px 24px 20px; }
.experience-copy > p:not(.eyebrow) { color: #55594F; }
.hours { margin-top: 24px; padding-top: 18px; border-top: 1px solid rgba(23,61,50,0.18); }
.hours h3 { color: var(--forest); }
.hours p { display: flex; justify-content: space-between; gap: 20px; margin: 8px 0; font-size: 14px; }

.page-header { padding: 44px 20px 34px; text-align: center; }
.page-header h1 { margin: 0; color: var(--forest); font-size: clamp(42px, 6vw, 68px); line-height: 1; }
.menu-section { margin-bottom: 58px; }

.category-title {
  margin: 0 0 18px;
  padding-bottom: 12px;
  border-bottom: 1px solid rgba(23,61,50,0.16);
  color: var(--forest);
  font-family: Georgia, serif;
  font-size: 28px;
}

.menu-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px; }
.menu-grid-small { grid-template-columns: repeat(2, 1fr); max-width: 780px; }

.menu-card {
  overflow: hidden;
  border-radius: 18px;
  background: var(--white);
  box-shadow: 0 8px 24px rgba(16,43,36,0.07);
  transition: transform 180ms ease, box-shadow 180ms ease;
}

.menu-card:hover { transform: translateY(-4px); box-shadow: 0 14px 30px rgba(16,43,36,0.12); }
.menu-card img { width: 100%; height: 220px; object-fit: cover; }
.menu-card-body { min-height: 180px; padding: 20px; }
.menu-card h3 { margin: 0 0 6px; color: var(--forest); font-family: Georgia, serif; font-size: 21px; }
.menu-card p { min-height: 48px; margin: 0 0 14px; color: #62665B; font-size: 14px; }
.menu-card strong { display: inline-block; color: var(--dark-green); font-size: 18px; }

.team-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px; margin-bottom: 70px; }

.person-card {
  padding: 28px 22px 24px;
  border: 1px solid rgba(23,61,50,0.10);
  border-radius: 20px;
  background: var(--white);
  text-align: center;
}

.person-card img {
  width: 180px;
  height: 180px;
  margin: 0 auto 18px;
  border: 5px solid var(--beige);
  border-radius: 50%;
  object-fit: cover;
}

.person-card h2 { margin: 0; color: var(--forest); font-family: Georgia, serif; font-size: 22px; }
.person-card .designation { color: var(--gold); font-size: 13px; font-weight: bold; }
.person-card p:last-child { color: #62665B; font-size: 14px; }

.contact-grid { display: grid; grid-template-columns: 0.9fr 1.1fr; gap: 24px; margin-bottom: 70px; }
.contact-details { display: grid; gap: 12px; }

.contact-card {
  display: grid;
  grid-template-columns: 48px 1fr;
  gap: 16px;
  align-items: start;
  padding: 20px;
  border-radius: 16px;
  background: var(--beige);
}

.contact-card > span { color: var(--gold); font-family: Georgia, serif; }
.contact-card h2 { margin: 0 0 4px; color: var(--forest); font-family: Georgia, serif; font-size: 18px; }
.contact-card p { margin: 0; font-size: 14px; }
.contact-card a { color: var(--forest); font-weight: bold; }

.contact-form {
  padding: 32px;
  border-radius: 20px;
  background: var(--forest);
  color: var(--white);
}

.contact-form h2 { margin: 0 0 20px; color: var(--gold); font-size: 30px; }
.contact-form label { display: block; margin: 12px 0 6px; font-size: 13px; font-weight: bold; }

.contact-form input,
.contact-form textarea {
  width: 100%;
  padding: 12px 14px;
  border: 1px solid rgba(255,255,255,0.25);
  border-radius: 8px;
  background: rgba(255,255,255,0.95);
  color: var(--text);
  font: inherit;
}

.contact-form textarea { resize: vertical; }

.contact-form button {
  margin-top: 16px;
  padding: 12px 20px;
  border: 0;
  border-radius: 999px;
  background: var(--gold);
  color: var(--dark-green);
  font-weight: bold;
  cursor: pointer;
}

.form-note { margin: 14px 0 0; color: rgba(255,255,255,0.72); font-size: 12px; }

.site-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  min-height: 140px;
  margin-bottom: 24px;
  padding: 28px 36px;
  border-radius: 22px;
  background: var(--dark-green);
  color: var(--ivory);
}

.footer-brand strong { display: block; color: var(--gold); font-family: Georgia, serif; letter-spacing: 0.12em; }
.footer-brand span { font-size: 11px; letter-spacing: 0.12em; text-transform: uppercase; }
.site-footer p { font-size: 13px; }
.site-footer p strong { color: var(--gold); }

@media (max-width: 900px) {
  .intro,
  .experience,
  .contact-grid { grid-template-columns: 1fr; }
  .feature-grid,
  .featured-grid,
  .menu-grid,
  .team-grid { grid-template-columns: repeat(2, 1fr); }
  .hero { min-height: 500px; }
  .hero-content { padding: 44px; }
  .experience > img { height: 380px; }
}

@media (max-width: 600px) {
  .site-header,
  .main-nav,
  main,
  .site-footer { width: min(100% - 28px, 1180px); }
  .site-header { padding: 18px 0 14px; }
  .brand-mark { width: 52px; height: 52px; }
  .main-nav { overflow-x: auto; justify-content: flex-start; border-radius: 16px; }
  .main-nav a { flex: 0 0 auto; padding: 8px 14px; }
  .hero { min-height: 520px; border-radius: 18px; background-position: 62% center; }
  .hero-content { width: 100%; padding: 36px 24px; background: linear-gradient(0deg, rgba(16,43,36,0.96), rgba(16,43,36,0.4)); }
  .hero h1 { font-size: 42px; }
  .section { padding: 48px 0; }
  .intro { gap: 20px; }
  .feature-grid,
  .featured-grid,
  .menu-grid,
  .menu-grid-small,
  .team-grid { grid-template-columns: 1fr; }
  .featured-grid img { height: 230px; }
  .section-heading { align-items: start; flex-direction: column; gap: 10px; }
  .experience { margin-bottom: 48px; padding: 12px; }
  .experience > img { height: 300px; }
  .experience-copy { padding: 20px 14px; }
  .hours p { flex-direction: column; gap: 2px; }
  .menu-card img { height: 240px; }
  .contact-grid { margin-bottom: 48px; }
  .contact-form { padding: 24px 20px; }
  .site-footer { align-items: flex-start; flex-direction: column; justify-content: center; gap: 12px; padding: 24px; }
}
```

## OUTPUT

### GitHub Repository

https://github.com/deebanbhaskar/restweb

### GitHub Pages Output

https://deebanbhaskar.github.io/restweb/

### Home Page Output

![MADRAS LEAF home page](screenshots/home.png)

### Menu Page Output

![MADRAS LEAF menu page](screenshots/menu.png)

### Administration Page Output

![MADRAS LEAF administration page](screenshots/administration.png)

### Contact Page Output

![MADRAS LEAF contact page](screenshots/contact.png)

The website contains four responsive pages, thirteen menu items in four categories and six administration profiles. HTML5 is used for page structure and CSS3 is used for styling, Flexbox, CSS Grid and responsive media queries. The enquiry form uses native HTML validation only; no backend or database is connected.
