<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Adil Azizi Travel - Flight Tickets, Visa Services, Study Abroad, Umrah and Hajj.">
<title>ADIL AZIZI TRAVEL</title>

<style>
:root {
  --navy: #102b50;
  --orange: #f58220;
  --light: #f5f7fa;
  --white: #ffffff;
  --text: #263445;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, Tahoma, sans-serif;
  color: var(--text);
  background: var(--white);
  line-height: 1.7;
}

header {
  background: white;
  padding: 16px 7%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
  box-shadow: 0 2px 12px rgba(0,0,0,.07);
  position: sticky;
  top: 0;
  z-index: 10;
}

.brand-name {
  font-size: 23px;
  font-weight: 900;
  letter-spacing: .5px;
  color: var(--navy);
  line-height: 1.3;
}

.brand-name span {
  color: var(--orange);
}

nav {
  display: flex;
  align-items: center;
  gap: 20px;
  flex-wrap: wrap;
}

nav a {
  text-decoration: none;
  color: var(--navy);
  font-size: 14px;
  font-weight: bold;
}

nav a:hover {
  color: var(--orange);
}

select {
  padding: 9px 12px;
  border: 1px solid #ddd;
  border-radius: 7px;
  font-size: 14px;
  background: white;
}

.hero {
  min-height: 490px;
  padding: 90px 8%;
  display: flex;
  align-items: center;
  background:
    linear-gradient(90deg, rgba(10,31,58,.93), rgba(10,31,58,.68)),
    url("https://images.unsplash.com/photo-1436491865332-7a61a109cc05?auto=format&fit=crop&w=1800&q=85")
    center/cover;
  color: white;
}

.hero-content {
  max-width: 700px;
}

.hero h1 {
  font-size: clamp(34px, 5vw, 55px);
  line-height: 1.2;
  margin-bottom: 20px;
}

.hero h1 span {
  color: var(--orange);
}

.hero p {
  font-size: 18px;
  margin-bottom: 28px;
}

.btn {
  display: inline-block;
  background: var(--orange);
  color: white;
  padding: 13px 25px;
  border-radius: 6px;
  text-decoration: none;
  font-weight: bold;
}

.btn:hover {
  background: #df6d10;
}

section {
  padding: 70px 8%;
}

.section-title {
  text-align: center;
  color: var(--navy);
  font-size: 30px;
  margin-bottom: 12px;
}

.section-subtitle {
  text-align: center;
  color: #687586;
  margin-bottom: 38px;
}

.about {
  background: var(--light);
  text-align: center;
}

.about p {
  max-width: 850px;
  margin: auto;
  font-size: 17px;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 22px;
}

.service-card {
  padding: 28px 22px;
  background: white;
  border: 1px solid #e8edf2;
  border-radius: 12px;
  box-shadow: 0 5px 20px rgba(0,0,0,.05);
  transition: .25s;
}

.service-card:hover {
  transform: translateY(-5px);
  border-color: var(--orange);
}

.service-icon {
  font-size: 34px;
  margin-bottom: 12px;
}

.service-card h3 {
  color: var(--navy);
  margin-bottom: 9px;
}

.contact {
  background: var(--navy);
  color: white;
  text-align: center;
}

.contact .section-title {
  color: white;
}

.contact-details {
  max-width: 650px;
  margin: 25px auto 0;
  line-height: 2.2;
  font-size: 16px;
}

.contact a {
  color: #ffad62;
  text-decoration: none;
}

footer {
  background: #091b31;
  color: white;
  text-align: center;
  padding: 22px 10px;
  font-size: 14px;
}

[dir="rtl"] body {
  font-family: Tahoma, Arial, sans-serif;
}

[dir="rtl"] .hero {
  text-align: right;
  background-position: center;
}

@media(max-width: 700px) {
  header {
    justify-content: center;
    text-align: center;
  }

  nav {
    justify-content: center;
    gap: 12px;
  }

  nav a {
    font-size: 13px;
  }

  .hero {
    min-height: 420px;
    padding: 65px 7%;
  }

  section {
    padding: 55px 6%;
  }

  .brand-name {
    font-size: 21px;
  }
}
</style>
</head>

<body>

<header>
  <div class="brand-name" id="brandName">
    ADIL AZIZI <span>TRAVEL</span>
  </div>

  <nav>
    <a href="#home" data-t="home">Home</a>
    <a href="#about" data-t="about">About Us</a>
    <a href="#services" data-t="services">Services</a>
    <a href="#contact" data-t="contact">Contact</a>

    <select id="language" aria-label="Select language">
      <option value="en">English</option>
      <option value="ps">پښتو</option>
      <option value="fa">دری</option>
    </select>
  </nav>
</header>

<main>
  <section class="hero" id="home">
    <div class="hero-content">
      <h1 data-t="heroTitle">
        Your Journey, <span>Our Priority</span>
      </h1>
      <p data-t="heroText">
        Professional travel solutions for your international journey.
      </p>
      <a href="#contact" class="btn" data-t="contactUs">Contact Us</a>
    </div>
  </section>

  <section class="about" id="about">
    <h2 class="section-title" data-t="aboutTitle">About Us</h2>
    <p data-t="aboutText">
      Adil Azizi Travel provides professional travel services,
      including flight reservations, visa assistance, study abroad
      opportunities, and religious travel services.
      Our priority is customer satisfaction and reliable service.
    </p>
  </section>

  <section id="services">
    <h2 class="section-title" data-t="servicesTitle">Our Services</h2>
    <p class="section-subtitle" data-t="servicesSubtitle">
      Complete travel solutions in one place.
    </p>

    <div class="services-grid">
      <div class="service-card">
        <div class="service-icon">✈️</div>
        <h3 data-t="flightTitle">Flight Tickets</h3>
        <p data-t="flightText">
          Domestic and international flight reservations.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">🌍</div>
        <h3 data-t="visaTitle">Visa Services</h3>
        <p data-t="visaText">
          Tourist, business, medical and visit visa assistance.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">🎓</div>
        <h3 data-t="studyTitle">Study Abroad</h3>
        <p data-t="studyText">
          University admissions and international study guidance.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">🕋</div>
        <h3 data-t="umrahTitle">Umrah & Hajj</h3>
        <p data-t="umrahText">
          Travel arrangements and support for Umrah and Hajj.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">📄</div>
        <h3 data-t="permitTitle">Exit Permit Assistance</h3>
        <p data-t="permitText">
          Assistance with exit permit procedures.
        </p>
      </div>

      <div class="service-card">
        <div class="service-icon">🤝</div>
        <h3 data-t="supportTitle">Travel Support</h3>
        <p data-t="supportText">
          Professional assistance for your travel needs.
        </p>
      </div>
    </div>
  </section>

  <section class="contact" id="contact">
    <h2 class="section-title" data-t="contactTitle">Contact Us</h2>
    <p data-t="contactSubtitle">
      We are ready to assist you with your travel plans.
    </p>

    <div class="contact-details">
      <p>📧 <a href="mailto:info@azizitravel.com">info@azizitravel.com</a></p>
      <p>📧 <a href="mailto:adilazizitravels@gmail.com">adilazizitravels@gmail.com</a></p>
      <p>📍 <span data-t="address">Bicycle Street, Hassan Tower, 3rd Floor, Office D11, Jalalabad, Nangarhar, Afghanistan.</span></p>
    </div>
  </section>
</main>

<footer>
  <p>© <span id="year"></span> <span id="footerBrand">ADIL AZIZI TRAVEL</span>. <span data-t="rights">All Rights Reserved.</span></p>
</footer>

<script>
const translations = {
  en: {
    brandName: "ADIL AZIZI TRAVEL",
    home: "Home",
    about: "About Us",
    services: "Services",
    contact: "Contact",
    heroTitle: 'Your Journey, <span>Our Priority</span>',
    heroText: "Professional travel solutions for your international journey.",
    contactUs: "Contact Us",
    aboutTitle: "About Us",
    aboutText: "Adil Azizi Travel provides professional travel services, including flight reservations, visa assistance, study abroad opportunities, and religious travel services. Our priority is customer satisfaction and reliable service.",
    servicesTitle: "Our Services",
    servicesSubtitle: "Complete travel solutions in one place.",
    flightTitle: "Flight Tickets",
    flightText: "Domestic and international flight reservations.",
    visaTitle: "Visa Services",
    visaText: "Tourist, business, medical and visit visa assistance.",
    studyTitle: "Study Abroad",
    studyText: "University admissions and international study guidance.",
    umrahTitle: "Umrah & Hajj",
    umrahText: "Travel arrangements and support for Umrah and Hajj.",
    permitTitle: "Exit Permit Assistance",
    permitText: "Assistance with exit permit procedures.",
    supportTitle: "Travel Support",
    supportText: "Professional assistance for your travel needs.",
    contactTitle: "Contact Us",
    contactSubtitle: "We are ready to assist you with your travel plans.",
    address: "Bicycle Street, Hassan Tower, 3rd Floor, Office D11, Jalalabad, Nangarhar, Afghanistan.",
    rights: "All Rights Reserved."
  },

  ps: {
    brandName: "عادل عزیزي سیاحتي شرکت",
    home: "کور",
    about: "زموږ په اړه",
    services: "زموږ خدمات",
    contact: "اړیکه",
    heroTitle: 'ستاسو سفر، <span>زموږ لومړیتوب</span>',
    heroText: "ستاسو د نړیوالو سفرونو لپاره مسلکي سیاحتي خدمات.",
    contactUs: "اړیکه ونیسئ",
    aboutTitle: "زموږ په اړه",
    aboutText: "عادل عزیزي سیاحتي شرکت د الوتنو د ټکټونو، ویزو، تحصیلي فرصتونو او مذهبي سفرونو په برخه کې مسلکي خدمات وړاندې کوي. زموږ لومړیتوب د مشتریانو رضایت او باوري خدمتونه دي.",
    servicesTitle: "زموږ خدمات",
    servicesSubtitle: "ستاسو ټول سیاحتي خدمات په یوه ځای کې.",
    flightTitle: "د الوتنې ټکټونه",
    flightText: "د کورنیو او نړیوالو الوتنو د ټکټونو ریزرف او صادرول.",
    visaTitle: "د ویزې خدمات",
    visaText: "د سیاحتي، سوداګریزو، طبي او لیدنې ویزو خدمات.",
    studyTitle: "بهر کې زده کړې",
    studyText: "د پوهنتونونو داخلې او د بهرنیو زده کړو لارښوونه.",
    umrahTitle: "عمره او حج",
    umrahText: "د عمرې او حج د سفرونو تنظیم او اړوند خدمات.",
    permitTitle: "د خروجۍ خدمات",
    permitText: "د خروجۍ اجازې د چارو په برخه کې مرسته.",
    supportTitle: "د سفرونو ملاتړ",
    supportText: "ستاسو د سفر اړتیاوو لپاره مسلکي مرسته.",
    contactTitle: "اړیکه ونیسئ",
    contactSubtitle: "ستاسو د سفرونو په چارو کې مرستې ته چمتو یو.",
    address: "بایسکل کوڅه، حسن ټاور، درېیم پوړ، D11 دفتر، جلال‌آباد، ننګرهار، افغانستان.",
    rights: "ټول حقوق خوندي دي."
  },

  fa: {
    brandName: "شرکت سیاحتی عادل عزیزی",
    home: "صفحه اصلی",
    about: "درباره ما",
    services: "خدمات ما",
    contact: "تماس",
    heroTitle: 'سفر شما، <span>اولویت ما</span>',
    heroText: "خدمات مسلکی سفر برای سفرهای داخلی و بین‌المللی شما.",
    contactUs: "با ما تماس بگیرید",
    aboutTitle: "درباره ما",
    aboutText: "شرکت سیاحتی عادل عزیزی خدمات مسلکی سفر، از جمله رزرواسیون تکت‌های پرواز، خدمات ویزه، فرصت‌های تحصیلی و سفرهای مذهبی را ارائه می‌کند. رضایت مشتریان و خدمات قابل اعتماد اولویت ما است.",
    servicesTitle: "خدمات ما",
    servicesSubtitle: "تمام خدمات سفر در یک مکان.",
    flightTitle: "تکت‌های پرواز",
    flightText: "رزرواسیون پروازهای داخلی و بین‌المللی.",
    visaTitle: "خدمات ویزه",
    visaText: "خدمات ویزه سیاحتی، تجارتی، صحی و دیدار.",
    studyTitle: "تحصیل در خارج",
    studyText: "اخذ پذیرش پوهنتون‌ها و راهنمایی تحصیلات بین‌المللی.",
    umrahTitle: "عمره و حج",
    umrahText: "تنظیم سفر و خدمات مربوط به عمره و حج.",
    permitTitle: "خدمات اجازه خروج",
    permitText: "کمک در مراحل اخذ اجازه خروج.",
    supportTitle: "پشتیبانی سفر",
    supportText: "کمک مسلکی برای نیازمندی‌های سفر شما.",
    contactTitle: "با ما تماس بگیرید",
    contactSubtitle: "برای تنظیم سفرهای شما آماده همکاری هستیم.",
    address: "سرک بایسکل، حسن تاور، منزل سوم، دفتر D11، جلال‌آباد، ننگرهار، افغانستان.",
    rights: "تمام حقوق محفوظ است."
  }
};

function changeLanguage(lang) {
  const words = translations[lang];
  document.documentElement.lang = lang;
  document.documentElement.dir = lang === "en" ? "ltr" : "rtl";

  document.querySelectorAll("[data-t]").forEach(element => {
    const key = element.getAttribute("data-t");
    if (words[key] !== undefined) {
      element.innerHTML = words[key];
    }
  });

  document.getElementById("brandName").textContent = words.brandName;
  document.getElementById("footerBrand").textContent = words.brandName;
}

document.getElementById("language").addEventListener("change", function() {
  changeLanguage(this.value);
});

document.getElementById("year").textContent = new Date().getFullYear();

changeLanguage("en");
</script>

</body>
</html>
