<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Dhiraj Restaurant</title>
  <meta name="description" content="Dhiraj - स्वाद, सेवा और सौहार्द का घर" />
  <link href="https://fonts.googleapis.com/css2?family=Mukta:wght@400;600;700&family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --yellow: #FFD93D;
      --blue: #0B76FF;
      --blue-dark: #0956c9;
      --bg: #ffffff;
      --muted: #6b7280;
      --radius: 14px;
      --shadow: 0 8px 24px rgba(11,118,255,0.08);
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:'Mukta', 'Poppins', system-ui, sans-serif;color:#111}
    a{color:inherit;text-decoration:none}

    /* Header */
    .nav{display:flex;align-items:center;justify-content:space-between;padding:18px 28px;background:linear-gradient(90deg,var(--yellow),#fff 50%);position:sticky;top:0;z-index:40;border-bottom:1px solid rgba(0,0,0,0.04)}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,var(--blue),var(--yellow));display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700;font-size:18px;box-shadow:var(--shadow)}
    .brand h1{margin:0;font-size:20px}
    .brand p{margin:0;font-size:12px;color:var(--muted)}
    .nav-links{display:flex;gap:18px;align-items:center}
    .btn{background:var(--blue);color:#fff;padding:10px 14px;border-radius:10px;font-weight:600}
    .outline{border:2px solid rgba(0,0,0,0.06);padding:8px 12px;border-radius:10px}

    /* Hero */
    .hero{display:grid;grid-template-columns:1fr 420px;gap:28px;padding:44px 28px;align-items:center}
    .hero-left h2{font-size:36px;margin:0 0 12px}
    .hero-left p{color:var(--muted);margin:0 0 22px}
    .cta-row{display:flex;gap:12px}
    .cards{display:flex;gap:12px;margin-top:18px}
    .card{background:#fff;padding:12px;border-radius:12px;box-shadow:var(--shadow);display:flex;gap:10px;align-items:center}
    .card img{width:48px;height:48px;border-radius:8px;object-fit:cover}

    /* Menu */
    .section{padding:44px 28px}
    .section h3{margin:0 0 14px}
    .menu-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
    .dish{background:linear-gradient(180deg,#fff, #fbfbff);padding:14px;border-radius:12px;border:1px solid rgba(11,118,255,0.06)}
    .dish h4{margin:0 0 6px}
    .price{font-weight:700;color:var(--blue)}

    /* Gallery */
    .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
    .gallery img{width:100%;height:150px;object-fit:cover;border-radius:10px}

    /* Reservation */
    .reserve{background:linear-gradient(90deg,rgba(11,118,255,0.06),rgba(255,217,61,0.04));padding:18px;border-radius:12px;border:1px solid rgba(0,0,0,0.03)}
    .form-row{display:flex;gap:8px;margin-bottom:8px}
    input,textarea,select{padding:10px;border-radius:8px;border:1px solid rgba(0,0,0,0.07);width:100%;font-family:inherit}

    /* Footer */
    footer{padding:24px 28px;background:#fafafa;border-top:1px solid rgba(0,0,0,0.04);display:flex;justify-content:space-between;align-items:center}

    /* Responsive */
    @media(max-width:880px){
      .hero{grid-template-columns:1fr;}
      .gallery{grid-template-columns:repeat(2,1fr)}
      .nav-links{display:none}
      .mobile-toggle{display:block}
    }
    @media(max-width:480px){
      .gallery img{height:110px}
      .logo{width:48px;height:48px}
      .hero-left h2{font-size:28px}
    }

    .mobile-toggle{display:none;cursor:pointer}
    .mobile-nav{display:none;flex-direction:column;gap:8px;padding:12px}
    .mobile-nav a{padding:10px;border-radius:8px}
    .show{display:flex}
  </style>
</head>
<body>
  <header class="nav">
    <div class="brand">
      <div class="logo">D</div>
      <div>
        <h1>Dhiraj Restaurant</h1>
        <p>स्वाद • सेवा • स्वागत</p>
      </div>
    </div>

    <nav class="nav-links" aria-label="मुख्य नेविगेशन">
      <a href="#about">About</a>
      <a href="#menu">Menu</a>
      <a href="#gallery">Gallery</a>
      <a href="#contact">Contact</a>
      <a class="btn" href="#reserve">Reserve</a>
    </nav>

    <div style="display:flex;gap:10px;align-items:center">
      <div class="mobile-toggle" id="mobileToggle">☰</div>
    </div>
  </header>

  <div id="mobileNav" class="mobile-nav" style="display:none;padding:12px 28px;border-bottom:1px solid rgba(0,0,0,0.04);">
    <a href="#about">About</a>
    <a href="#menu">Menu</a>
    <a href="#gallery">Gallery</a>
    <a href="#contact">Contact</a>
    <a class="btn" href="#reserve">Reserve</a>
  </div>

  <main>
    <section class="hero">
      <div class="hero-left">
        <h2>स्वाद जो याद रह जाए — Dhiraj में आपका स्वागत है</h2>
        <p>हम ताज़ा सामग्री, पारंपरिक विधियाँ और आधुनिक स्वाद के संगम से हर प्लेट तैयार करते हैं। परिवार के साथ खाने के लिए बेहतरीन जगह।</p>

        <div class="cta-row">
          <a class="btn" href="#menu">मेन्यू देखें</a>
          <a class="outline" href="#contact">लोकेशन देखें</a>
        </div>

        <div class="cards">
          <div class="card">
            <img src="https://images.unsplash.com/photo-1604908176831-7a9e68a5d1d9?q=80&w=400&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="dish">
            <div>
              <strong>आज का स्पेशल</strong>
              <div style="font-size:13px;color:var(--muted)">मसाला पनीर टिक्का</div>
            </div>
          </div>
          <div class="card">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?q=80&w=400&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="dish2">
            <div>
              <strong>शेफ का पसंदीदा</strong>
              <div style="font-size:13px;color:var(--muted)">बटर चिकन</div>
            </div>
          </div>
        </div>
      </div>

      <aside style="padding:18px;background:linear-gradient(180deg,var(--blue),var(--yellow));border-radius:18px;color:#fff;box-shadow:var(--shadow);">
        <h3 style="margin-top:0">आज की खास डील</h3>
        <p style="margin:0 0 12px">2 पराठे + एक सब्ज़ी + रायता — सिर्फ ₹129</p>
        <div style="margin-top:12px"><a class="btn" href="#reserve">रिज़र्व करें</a></div>
      </aside>
    </section>

    <section class="section" id="about">
      <h3>हमारे बारे में</h3>
      <p style="color:var(--muted)">Dhiraj Restaurant में हम ताज़ा सामग्री, पारिवारिक रेसिपीज़ और इमानदार मेहमाननवाज़ी पर विश्वास करते हैं। चाहे लंच हो, डिनर या कॉफ़ी ब्रेक — हम हर पल को खास बनाते हैं।</p>
    </section>

    <section class="section" id="menu">
      <h3>मेन्यू</h3>
      <div class="menu-grid">
        <div class="dish">
          <h4>बटर चिकन <span class="price">₹249</span></h4>
          <p style="color:var(--muted);margin:6px 0">मसालेदार टमाटर-क्रिमी ग्रेवी में कोमल चिकन</p>
        </div>
        <div class="dish">
          <h4>नॉनवेज बिरयानी <span class="price">₹219</span></h4>
          <p style="color:var(--muted);margin:6px 0">खोया हुआ बासमती चावल और खुशबूदार मसाले</p>
        </div>
        <div class="dish">
          <h4>मसाला पनीर टिक्का <span class="price">₹179</span></h4>
          <p style="color:var(--muted);margin:6px 0">तंदूर-तैयार पनीर के टुकड़े</p>
        </div>
        <div class="dish">
          <h4>वेज थाली <span class="price">₹149</span></h4>
          <p style="color:var(--muted);margin:6px 0">2 रोटियाँ, चावल, सब्ज़ी, दाल और रायता</p>
        </div>
        <div class="dish">
          <h4>चाय (कप) <span class="price">₹29</span></h4>
          <p style="color:var(--muted);margin:6px 0">ताज़ी चाय, अदरक या मसाला विकल्प के साथ</p>
        </div>
      </div>
    </section>

    <section class="section" id="gallery">
      <h3>गैलरी</h3>
      <div class="gallery" role="list">
        <img src="https://images.unsplash.com/photo-1541542684-4b4b9e0f6f1c?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="gallery1">
        <img src="https://images.unsplash.com/photo-1528731708534-816fe59f90a5?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="gallery2">
        <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="gallery3">
        <img src="https://images.unsplash.com/photo-1476718406336-bb5a9690ee2a?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="gallery4">
        <img src="https://images.unsplash.com/photo-1604908176831-7a9e68a5d1d9?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="gallery5">
        <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="gallery6">
      </div>
    </section>

    <section class="section" id="reserve">
      <h3>रिज़र्वेशन</h3>
      <div class="reserve">
        <form id="reserveForm">
          <div class="form-row">
            <input type="text" id="name" placeholder="आपका नाम" required>
            <input type="tel" id="phone" placeholder="फ़ोन नंबर" required>
          </div>
          <div class="form-row">
            <input type="date" id="date" required>
            <input type="time" id="time" required>
          </div>
          <div style="margin-bottom:8px">
            <select id="people">
              <option value="1">1 व्यक्ति</option>
              <option value="2">2 व्यक्ति</option>
              <option value="3">3 व्यक्ति</option>
              <option value="4">4 व्यक्ति</option>
              <option value="5">5+ व्यक्ति</option>
            </select>
          </div>
          <div style="margin-bottom:8px">
            <textarea id="notes" rows="2" placeholder="विशेष अनुरोध (वैकल्पिक)"></textarea>
          </div>
          <div style="display:flex;gap:10px;align-items:center">
            <button class="btn" type="submit">रिज़र्व करें</button>
            <div style="color:var(--muted);font-size:13px">हम जल्द ही संपर्क करेंगे</div>
          </div>
        </form>
      </div>
    </section>

    <section class="section" id="contact">
      <h3>संपर्क और लोकेशन</h3>
      <p style="color:var(--muted)">Dhiraj Restaurant, Market Road, आपका शहर<br>फोन: +91 98765 43210</p>
      <div style="margin-top:12px;display:flex;gap:12px;align-items:center;flex-wrap:wrap">
        <a class="outline" href="#">Google Map खोलें</a>
        <a class="btn" href="tel:+919876543210">कॉल करें</a>
      </div>
    </section>

  </main>

  <footer>
    <div>© <strong>Dhiraj Restaurant</strong> — सभी अधिकार सुरक्षित</div>
    <div style="color:var(--muted)">Designed with ❤️ — Yellow & Blue Theme</div>
  </footer>

  <script>
    // Mobile nav toggle
    const toggle = document.getElementById('mobileToggle');
    const mobileNav = document.getElementById('mobileNav');
    if(toggle){
      toggle.addEventListener('click',()=>{
        if(mobileNav.style.display === 'none') mobileNav.style.display = 'flex';
        else mobileNav.style.display = 'none';
      })
    }

    // Simple reservation handler (demo)
    document.getElementById('reserveForm').addEventListener('submit', function(e){
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const phone = document.getElementById('phone').value.trim();
      const date = document.getElementById('date').value;
      const time = document.getElementById('time').value;
      if(!name || !phone || !date || !time){
        alert('कृपया सभी आवश्यक जानकारी भरें।');
        return;
      }
      alert('धन्यवाद, ' + name + '! आपकी मेज़ की रिक्वेस्ट मिली है। हम जल्द ही ' + phone + ' पर संपर्क करेंगे.');
      this.reset();
    });
  </script>
</body>
</html>
