<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Us - Anna Home</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <nav class="navbar">
        <div class="nav-container">
            <div class="logo">Anna Home</div>
            <div class="nav-links">
                <a href="index.html">Home</a>
                <a href="about.html">About</a>
                <a href="products.html">Products</a>
                <a href="contact.html" class="active">Contact</a>
            </div>
            <div class="language-switcher">
                <button class="lang-btn active" data-lang="en">EN</button>
                <button class="lang-btn" data-lang="vi">VI</button>
            </div>
        </div>
    </nav>

    <section class="contact-section">
        <div class="container">
            <h1 data-i18n="contact.title">Get in Touch</h1>
            <p class="section-subtitle" data-i18n="contact.subtitle">We'd love to hear from you. Reach out to us anytime!</p>

            <div class="contact-content">
                <div class="contact-info">
                    <div class="info-card">
                        <h3 data-i18n="contact.address_title">Address</h3>
                        <p>Anna Home Design Studio<br>123 Cozy Lane<br>Seoul, South Korea 12345</p>
                    </div>
                    <div class="info-card">
                        <h3 data-i18n="contact.phone_title">Phone</h3>
                        <p><a href="tel:+821012345678">+82 10 1234 5678</a></p>
                    </div>
                    <div class="info-card">
                        <h3 data-i18n="contact.email_title">Email</h3>
                        <p><a href="mailto:hello@annahome.com">hello@annahome.com</a></p>
                    </div>
                    <div class="info-card">
                        <h3 data-i18n="contact.hours_title">Hours</h3>
                        <p data-i18n="contact.hours_text">Monday - Friday: 9:00 AM - 6:00 PM<br>Saturday - Sunday: Closed</p>
                    </div>
                </div>

                <form class="contact-form" id="contactForm">
                    <div class="form-group">
                        <label for="name" data-i18n="contact.form_name">Name</label>
                        <input type="text" id="name" name="name" required>
                    </div>
                    <div class="form-group">
                        <label for="email" data-i18n="contact.form_email">Email</label>
                        <input type="email" id="email" name="email" required>
                    </div>
                    <div class="form-group">
                        <label for="subject" data-i18n="contact.form_subject">Subject</label>
                        <input type="text" id="subject" name="subject" required>
                    </div>
                    <div class="form-group">
                        <label for="message" data-i18n="contact.form_message">Message</label>
                        <textarea id="message" name="message" rows="5" required></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary" data-i18n="contact.form_submit">Send Message</button>
                    <p class="form-feedback" id="formFeedback"></p>
                </form>
            </div>
        </div>
    </section>

    <footer class="footer">
        <div class="container">
            <p>&copy; 2024 Anna Home. All rights reserved.</p>
            <p data-i18n="footer.text">Bringing cozy Korean style to your home</p>
        </div>
    </footer>

    <script src="i18n.js"></script>
    <script src="script.js"></script>
</body>
</html>
