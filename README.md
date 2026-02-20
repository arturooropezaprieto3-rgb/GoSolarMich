# GoSolarMich
<!DOCTYPE html>
<html lang="en">
<head>
<!-- SEO & OpenGraph -->
<meta name="keywords" content="solar, solar panels, clean energy, renewable energy, installation, residential solar, commercial solar">
<meta property="og:title" content="ECOLOGICAL CONSCIOUSNESS SOLUTIONS">
<meta property="og:description" content="High-efficiency solar installations for homes and businesses.">
<meta property="og:image" content="assets/img/logo.png">
<meta property="og:type" content="website">
<!-- END SEO -->
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Professional Solar Panel Installation Services - Reduce Your Energy Costs">
<meta name="author" content="ECOLOGICAL CONSCIOUSNESS">
<title>Solar Panel Installation Services | ECOLOGICAL CONSCIOUSNESS Energy Solutions</title>

<link href="assets/css/bootstrap.css" rel="stylesheet">
<link href="assets/css/styles.css" rel="stylesheet">
<link href="assets/css/font-awesome.min.css" rel="stylesheet">
<link href="assets/css/animate-custom.css" rel="stylesheet">
<link href="assets/css/solar-custom.css" rel="stylesheet">

<script src="assets/js/jquery.min.js"></script>
<script type="text/javascript" src="assets/js/modernizr.custom.js"></script>

<!-- ADDED: Custom CSS for transparent logo fix and WhatsApp button -->
<style>
/* Make logo backgrounds transparent */
.navbar-brand img,
header img[alt="ECOLOGICAL CONSCIOUSNESS Logo"] {
    background-color: transparent !important;
    mix-blend-mode: multiply;
    filter: brightness(1.05) contrast(1.1);
}

/* Ensure navbar background doesn't affect logo */
.navbar-brand {
    background: transparent !important;
    padding: 0;
}

/* Fix for header logo on dark background */
header img[alt="ECOLOGICAL CONSCIOUSNESS Logo"] {
    filter: brightness(1.2) contrast(1.1) drop-shadow(0 2px 4px rgba(0,0,0,0.3));
    max-width: 180px;
    margin-bottom: 20px;
}

/* WhatsApp Button Styles */
.whatsapp-float {
    position: fixed;
    bottom: 30px;
    right: 30px;
    background-color: #25d366;
    color: white;
    width: 60px;
    height: 60px;
    border-radius: 50%;
    text-align: center;
    font-size: 30px;
    box-shadow: 2px 2px 10px rgba(0,0,0,0.3);
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: center;
    text-decoration: none;
    transition: all 0.3s ease;
}

.whatsapp-float:hover {
    background-color: #128C7E;
    color: white;
    transform: scale(1.1);
    box-shadow: 2px 2px 15px rgba(0,0,0,0.4);
}

.whatsapp-float i {
    font-size: 35px;
}

/* Portfolio Section Styling */
.portfolio-item {
    position: relative;
    overflow: hidden;
    border-radius: 10px;
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    transition: all 0.3s ease;
    aspect-ratio: 4/3;
}

.portfolio-item:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 25px rgba(0,0,0,0.2);
}

.portfolio-item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.5s ease;
}

.portfolio-item:hover img {
    transform: scale(1.1);
}

.portfolio-overlay {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
    color: white;
    padding: 20px;
    transform: translateY(100%);
    transition: transform 0.3s ease;
}

.portfolio-item:hover .portfolio-overlay {
    transform: translateY(0);
}

.portfolio-overlay h5 {
    margin: 0;
    font-size: 1rem;
    font-weight: 600;
}

.portfolio-overlay p {
    margin: 5px 0 0;
    font-size: 0.8rem;
    opacity: 0.9;
}

/* Responsive adjustments */
@media (max-width: 768px) {
    .whatsapp-float {
        width: 50px;
        height: 50px;
        font-size: 25px;
        bottom: 20px;
        right: 20px;
    }
    
    .whatsapp-float i {
        font-size: 28px;
    }
}
</style>
<!-- END Custom CSS -->
</head>
<body>

<!-- NAVBAR -->
<nav id="navbar-main" class="navbar navbar-expand-lg navbar-dark fixed-top" style="background: rgba(0,0,0,0.4); transition: 0.3s;">
  <div class="container">
    <a class="navbar-brand" href="#hero"><img src="assets/img/logo.png" style="height:45px;" alt="ECOLOGICAL CONSCIOUSNESS Logo"></a>
    <button class="navbar-toggle navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navMenu">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navMenu">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link" href="#services">Services</a></li>
        <li class="nav-item"><a class="nav-link" href="#why-us">Why Us</a></li>
        <li class="nav-item"><a class="nav-link" href="#about">About</a></li>
        <li class="nav-item"><a class="nav-link" href="#portfolio">Projects</a></li>
        <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
      </ul>
    </div>
  </div>
</nav>
<!-- END NAVBAR -->

<!-- HERO / HEADER SECTION -->
<header id="hero" class="text-white d-flex align-items-center" style="background: url('assets/img/header_bg.jpeg') center/cover no-repeat; height: 90vh;">
  <div class="container text-center">
    <img src="assets/img/logo.png" alt="ECOLOGICAL CONSCIOUSNESS Logo" style="max-width:180px; margin-bottom:20px;">
    <h1 class="display-4 fw-bold" style="color: orange;">Powering a Cleaner Tomorrow</h1>
    <p class="lead" style="color: orange;">High-efficiency Solar energy solutions for homes and businesses.</p>
    <a href="#services" class="btn btn-warning btn-lg mt-3">Explore Our Solutions</a>
  </div>
</header>

<!-- STICKY NAVBAR SCRIPT -->
<script>
window.addEventListener('scroll', function() {
  const nav = document.getElementById('navbar-main');
  if (!nav) return;
  if (window.scrollY > 50) {
    nav.classList.add('scrolled');
    nav.style.background = 'rgba(0,0,0,0.9)';
  } else {
    nav.classList.remove('scrolled');
    nav.style.background = 'rgba(0,0,0,0.4)';
  }
});
</script>
<!-- END STICKY NAVBAR SCRIPT -->

<!-- SERVICES SECTION -->
<section id="services" class="container mt-5">
  <div class="text-center mb-5">
    <h2>Our Services</h2>
    <p>Tailored clean-energy solutions designed for maximum performance.</p>
  </div>
  <div class="row text-center g-4">
    <div class="col-md-4">
      <div class="p-4 border rounded shadow-sm h-100">
        <i class="fa fa-sun-o fa-3x text-warning mb-3"></i>
        <h4>Residential Solar</h4>
        <p>Custom solar panel systems that reduce your electricity bill and increase long-term energy independence.</p>
      </div>
    </div>
    <div class="col-md-4">
      <div class="p-4 border rounded shadow-sm h-100">
        <i class="fa fa-industry fa-3x text-warning mb-3"></i>
        <h4>Commercial Solar</h4>
        <p>Large-scale solar installations engineered for industrial facilities and businesses seeking sustainable power.</p>
      </div>
    </div>
    <div class="col-md-4">
      <div class="p-4 border rounded shadow-sm h-100">
        <i class="fa fa-wrench fa-3x text-warning mb-3"></i>
        <h4>Maintenance & Monitoring</h4>
        <p>Professional system inspections, performance monitoring, and long-term maintenance support.</p>
      </div>
    </div>
  </div>
</section>
<!-- END SERVICES SECTION -->

<!-- WHY CHOOSE US SECTION -->
<section id="why-us" class="container mt-5">
  <div class="text-center mb-4">
    <h2>Why Choose ECOLOGICAL CONSCIOUSNESS?</h2>
    <p>Trusted by homeowners and businesses seeking reliable clean energy.</p>
  </div>
  <div class="row g-4 text-center">
    <div class="col-md-4">
      <div class="p-4 rounded shadow-sm h-100 bg-light">
        <i class="fa fa-check-circle fa-3x text-success mb-3"></i>
        <h4>Certified Experts</h4>
        <p>Our technicians are certified and trained to deliver top-tier solar installations according to industry standards.</p>
      </div>
    </div>
    <div class="col-md-4">
      <div class="p-4 rounded shadow-sm h-100 bg-light">
        <i class="fa fa-bolt fa-3x text-warning mb-3"></i>
        <h4>High Performance</h4>
        <p>We use premium solar panels engineered for maximum efficiency and long-term durability.</p>
      </div>
    </div>
    <div class="col-md-4">
      <div class="p-4 rounded shadow-sm h-100 bg-light">
        <i class="fa fa-leaf fa-3x text-success mb-3"></i>
        <h4>Sustainability Focused</h4>
        <p>We help you reduce carbon emissions and transition to a cleaner, renewable power source.</p>
      </div>
    </div>
  </div>
</section>
<!-- END WHY US SECTION -->

<!-- ABOUT SECTION -->
<section id="about" class="container mt-5">
  <div class="row">
    <div class="col-md-6">
      <img src="assets/img/about/about1.png" class="img-fluid rounded shadow-sm mb-4" alt="About ECOLOGICAL CONSCIOUSNESS 1">
      <img src="assets/img/about/about2.png" class="img-fluid rounded shadow-sm" alt="About ECOLOGICAL CONSCIOUSNESS 2">
    </div>
    <div class="col-md-6 d-flex flex-column justify-content-center">
      <h2>About Our Mission</h2>
      <p>We are committed to delivering high-performance solar energy systems designed to significantly reduce your energy costs while contributing to a more sustainable future.</p>
      <p>With years of experience and a passion for clean energy, we bring reliable solutions that help power a greener world.</p>
    </div>
  </div>
</section>
<!-- END ABOUT SECTION -->

<!-- PORTFOLIO SECTION - RESTYLED -->
<section id="portfolio" class="container mt-5">
  <div class="text-center mb-5">
    <h2>Our Solar Projects</h2>
    <p>Real installations showcasing efficiency, quality, and clean energy solutions.</p>
  </div>
  <div class="row g-4">
    <div class="col-md-4 col-sm-6">
      <div class="portfolio-item">
        <img src="assets/img/portfolio/folio01.jpg" alt="Residential Solar Installation">
        <div class="portfolio-overlay">
          <h5>Residential Solar</h5>
          <p>5.2kW System • California</p>
        </div>
      </div>
    </div>
    <div class="col-md-4 col-sm-6">
      <div class="portfolio-item">
        <img src="assets/img/portfolio/folio02.jpg" alt="Commercial Solar Project">
        <div class="portfolio-overlay">
          <h5>Commercial Solar</h5>
          <p>50kW System • Texas</p>
        </div>
      </div>
    </div>
    <div class="col-md-4 col-sm-6">
      <div class="portfolio-item">
        <img src="assets/img/portfolio/folio03.jpg" alt="Rooftop Installation">
        <div class="portfolio-overlay">
          <h5>Rooftop Installation</h5>
          <p>7.8kW System • Florida</p>
        </div>
      </div>
    </div>
    <div class="col-md-4 col-sm-6">
      <div class="portfolio-item">
        <img src="assets/img/portfolio/folio04.jpg" alt="Ground Mount System">
        <div class="portfolio-overlay">
          <h5>Ground Mount System</h5>
          <p>12kW System • Arizona</p>
        </div>
      </div>
    </div>
    <div class="col-md-4 col-sm-6">
      <div class="portfolio-item">
        <img src="assets/img/portfolio/folio05.jpg" alt="Solar Farm Project">
        <div class="portfolio-overlay">
          <h5>Solar Farm</h5>
          <p>250kW Installation • Nevada</p>
        </div>
      </div>
    </div>
    <div class="col-md-4 col-sm-6">
      <div class="portfolio-item">
        <img src="assets/img/portfolio/folio06.jpg" alt="Industrial Solar">
        <div class="portfolio-overlay">
          <h5>Industrial Solar</h5>
          <p>100kW System • Colorado</p>
        </div>
      </div>
    </div>
    <div class="col-md-4 col-sm-6">
      <div class="portfolio-item">
        <img src="assets/img/portfolio/folio7.jpeg" alt="Community Solar Project">
        <div class="portfolio-overlay">
          <h5>Community Solar</h5>
          <p>75kW Project • Oregon</p>
        </div>
      </div>
    </div>
    <div class="col-md-4 col-sm-6">
      <div class="portfolio-item">
        <img src="assets/img/portfolio/folio01.jpg" alt="Residential Plus Storage">
        <div class="portfolio-overlay">
          <h5>Solar + Storage</h5>
          <p>8kW with Battery • Washington</p>
        </div>
      </div>
    </div>
    <div class="col-md-4 col-sm-6">
      <div class="portfolio-item">
        <img src="assets/img/portfolio/folio02.jpg" alt="Agricultural Solar">
        <div class="portfolio-overlay">
          <h5>Agricultural Solar</h5>
          <p>30kW System • Idaho</p>
        </div>
      </div>
    </div>
  </div>
  
  <!-- View More Button -->
  <div class="text-center mt-5">
    <a href="https://wa.me/14436942217" class="btn btn-outline-warning btn-lg" target="_blank">
      <i class="fa fa-whatsapp"></i> Request Project Info
    </a>
  </div>
</section>
<!-- END PORTFOLIO SECTION -->

<!-- CONTACT SECTION -->
<section id="contact" class="container mt-5 mb-5">
  <div class="text-center mb-5">
    <h2>Contact Us</h2>
    <p>Ready to go solar? Get in touch with our team today.</p>
  </div>
  <div class="row">
    <div class="col-md-6 mx-auto">
      <form>
        <div class="mb-3">
          <input type="text" class="form-control" placeholder="Your Name">
        </div>
        <div class="mb-3">
          <input type="email" class="form-control" placeholder="Your Email">
        </div>
        <div class="mb-3">
          <textarea class="form-control" rows="5" placeholder="Your Message"></textarea>
        </div>
        <div class="d-grid gap-2">
          <button type="submit" class="btn btn-warning">Send Message</button>
          <a href="https://wa.me/14436942217" class="btn btn-success" target="_blank">
            <i class="fa fa-whatsapp"></i> Chat on WhatsApp
          </a>
        </div>
      </form>
    </div>
  </div>
</section>
<!-- END CONTACT SECTION -->

<!-- FLOATING WHATSAPP BUTTON -->
<a href="https://wa.me/14436942217" class="whatsapp-float" target="_blank" title="Chat with us on WhatsApp">
  <i class="fa fa-whatsapp"></i>
</a>
<!-- END FLOATING WHATSAPP BUTTON -->

<!-- FOOTER -->
<footer class="bg-dark text-white text-center py-4">
  <div class="container">
    <div class="row">
      <div class="col-md-12 mb-3">
        <a href="https://wa.me/14436942217" class="btn btn-outline-success btn-sm" target="_blank">
          <i class="fa fa-whatsapp"></i> +1 (443) 694-2217
        </a>
      </div>
    </div>
    <p>&copy; 2026 ECOLOGICAL CONSCIOUSNESS SOLUTIONS. All rights reserved.</p>
  </div>
</footer>

<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
