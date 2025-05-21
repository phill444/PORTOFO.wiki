<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Marc Dubois - Expert E-commerce & Trading</title>
    <style>
        :root {
    --primary: #2563eb;
    --primary-dark: #1e40af;
    --primary-light: #93c5fd;
    --secondary: #10b981;
    --dark: #1e293b;
    --gray: #64748b;
    --light: #f8fafc;
    --white: #ffffff;
    --danger: #ef4444;
    --warning: #f59e0b;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Open Sans', sans-serif;
    color: var(--dark);
    line-height: 1.6;
    background-color: var(--light);
}

h1, h2, h3, h4, h5, h6 {
    font-family: 'Montserrat', sans-serif;
    font-weight: 700;
}

.container {
    width: 100%;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Header Styles */
header {
    background-color: var(--white);
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    position: fixed;
    width: 100%;
    z-index: 1000;
    padding: 15px 0;
}

.header-container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--primary);
    letter-spacing: 1px;
}

nav ul {
    display: flex;
    list-style: none;
}

nav ul li {
    margin-left: 30px;
}

nav ul li a {
    text-decoration: none;
    color: var(--dark);
    font-weight: 600;
    font-size: 0.95rem;
    transition: color 0.3s;
}

nav ul li a:hover {
    color: var(--primary);
}

.mobile-menu {
    display: none;
    font-size: 1.5rem;
    cursor: pointer;
}

/* Hero Section */
.hero {
    padding: 150px 0 100px;
    background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
    color: var(--white);
}

.hero .container {
    display: flex;
    align-items: center;
    gap: 50px;
}

.hero-content {
    flex: 1;
}

.hero-image {
    flex: 1;
    position: relative;
}

.hero-image img {
    width: 100%;
    border-radius: 10px;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
}

.hero h1 {
    font-size: 2.8rem;
    margin-bottom: 20px;
    line-height: 1.2;
}

.hero .subtitle {
    font-size: 1.2rem;
    margin-bottom: 30px;
    opacity: 0.9;
}

.stats-overlay {
    position: absolute;
    bottom: -30px;
    left: 50%;
    transform: translateX(-50%);
    background: var(--white);
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
    display: flex;
    gap: 30px;
    width: 90%;
}

.stat-item {
    text-align: center;
    flex: 1;
}

.stat-number {
    display: block;
    font-size: 1.8rem;
    font-weight: 700;
    color: var(--primary);
    margin-bottom: 5px;
}

.stat-label {
    font-size: 0.9rem;
    color: var(--gray);
}

.cta-buttons {
    display: flex;
    gap: 15px;
    margin-top: 30px;
}

/* Button Styles */
.btn {
    display: inline-block;
    padding: 12px 25px;
    border-radius: 6px;
    font-weight: 600;
    text-decoration: none;
    transition: all 0.3s;
    font-size: 1rem;
    cursor: pointer;
}

.btn-primary {
    background-color: var(--white);
    color: var(--primary);
}

.btn-primary:hover {
    background-color: var(--primary-light);
    transform: translateY(-3px);
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

.btn-outline {
    background-color: transparent;
    color: var(--white);
    border: 2px solid var(--white);
}

.btn-outline:hover {
    background-color: rgba(255, 255, 255, 0.1);
    transform: translateY(-3px);
}

.btn-small {
    padding: 8px 15px;
    font-size: 0.9rem;
}

/* Expertise Section */
.expertise-section {
    padding: 100px 0;
    background-color: var(--white);
}

.section-subtitle {
    font-size: 1.1rem;
    color: var(--gray);
    margin-bottom: 50px;
    text-align: center;
    max-width: 700px;
    margin-left: auto;
    margin-right: auto;
}

.expertise-tabs {
    margin-top: 50px;
}

.tab-header {
    display: flex;
    justify-content: center;
    margin-bottom: 30px;
    border-bottom: 1px solid #689de2;
}

.tab-link {
    padding: 15px 30px;
    background: none;
    border: none;
    font-family: 'Montserrat', sans-serif;
    font-weight: 600;
    font-size: 1rem;
    color: var(--gray);
    cursor: pointer;
    position: relative;
    transition: color 0.3s;
}

.tab-link:hover {
    color: var(--primary);
}

.tab-link.active {
    color: var(--primary);
}

.tab-link.active::after {
    content: '';
    position: absolute;
    bottom: -1px;
    left: 0;
    width: 100%;
    height: 3px;
    background-color: var(--primary);
}

.tab-content {
    display: none;
}

.tab-content.active {
    display: block;
}

.tab-content-inner {
    display: flex;
    gap: 50px;
    align-items: center;
}

.tab-image {
    flex: 1;
}

.tab-image img {
    width: 100%;
    border-radius: 10px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.tab-text {
    flex: 1;
}

.tab-text h3 {
    font-size: 1.8rem;
    margin-bottom: 20px;
    color: var(--dark);
}

.tab-text ul {
    list-style: none;
    margin-bottom: 30px;
}

.tab-text ul li {
    margin-bottom: 10px;
    display: flex;
    align-items: flex-start;
}

.tab-text ul li i {
    color: var(--primary);
    margin-right: 10px;
    margin-top: 3px;
}

/* Results Section */
.results-section {
    padding: 100px 0;
    background-color: var(--light);
}

.results-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 30px;
    margin-top: 50px;
}

.result-card {
    background-color: var(--white);
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
    transition: transform 0.3s, box-shadow 0.3s;
}

.result-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
}

.result-icon {
    width: 60px;
    height: 60px;
    background-color: var(--primary-light);
    color: var(--primary);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    margin-bottom: 20px;
}

.result-card h3 {
    font-size: 1.3rem;
    margin-bottom: 15px;
}

.result-card p {
    color: var(--gray);
    margin-bottom: 20px;
}

.result-metric {
    margin-top: 20px;
}

.metric-value {
    display: block;
    font-size: 1.8rem;
    font-weight: 700;
    color: var(--primary);
    margin-bottom: 5px;
}

.metric-label {
    font-size: 0.9rem;
    color: var(--gray);
}

/* Strategies Section */
.strategies-section {
    padding: 100px 0;
    background-color: var(--white);
}

.strategy-process {
    margin-top: 50px;
    max-width: 800px;
    margin-left: auto;
    margin-right: auto;
}

.process-step {
    display: flex;
    margin-bottom: 40px;
    align-items: flex-start;
}

.step-number {
    width: 50px;
    height: 50px;
    background-color: var(--primary);
    color: var(--white);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    font-weight: 700;
    margin-right: 20px;
    flex-shrink: 0;
}

.step-content h3 {
    font-size: 1.5rem;
    margin-bottom: 10px;
    color: var(--dark);
}

.step-content p {
    color: var(--gray);
}

.technology-stack {
    margin-top: 80px;
}

.technology-stack h3 {
    text-align: center;
    margin-bottom: 30px;
    font-size: 1.5rem;
}

.tech-grid {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 30px;
}

.tech-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 100px;
}

.tech-item img {
    width: 60px;
    height: 60px;
    object-fit: contain;
    margin-bottom: 10px;
}

.tech-item span {
    font-size: 0.9rem;
    color: var(--gray);
    text-align: center;
}

/* Contact Section */
.contact-section {
    padding: 100px 0;
    background-color: var(--light);
}

.contact-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    background-color: var(--white);
    padding: 50px;
    border-radius: 10px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
}

.contact-info h2 {
    font-size: 2rem;
    margin-bottom: 20px;
}

.contact-info p {
    color: var(--gray);
    margin-bottom: 30px;
}

.info-item {
    display: flex;
    align-items: center;
    margin-bottom: 20px;
}

.info-item i {
    width: 40px;
    height: 40px;
    background-color: var(--primary-light);
    color: var(--primary);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-right: 15px;
    font-size: 1rem;
}

.social-links {
    display: flex;
    gap: 15px;
    margin-top: 30px;
}

.social-links a {
    width: 40px;
    height: 40px;
    background-color: var(--light);
    color: var(--primary);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s;
}

.social-links a:hover {
    background-color: var(--primary);
    color: var(--white);
}

.contact-form h3 {
    font-size: 1.5rem;
    margin-bottom: 20px;
}

.form-group {
    margin-bottom: 20px;
}

.form-group input,
.form-group select,
.form-group textarea {
    width: 100%;
    padding: 12px 15px;
    border: 1px solid #e2e8f0;
    border-radius: 6px;
    font-family: 'Open Sans', sans-serif;
    font-size: 1rem;
    transition: border-color 0.3s;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
    outline: none;
    border-color: var(--primary);
}

.form-group textarea {
    resize: vertical;
    min-height: 120px;
}

/* Footer */
footer {
    background-color: var(--dark);
    color: var(--white);
    padding: 50px 0 20px;
}

.footer-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 30px;
}

.footer-logo {
    font-size: 1.3rem;
    font-weight: 700;
    color: var(--white);
}

.footer-links {
    display: flex;
    gap: 20px;
}

.footer-links a {
    color: var(--light);
    text-decoration: none;
    font-size: 0.9rem;
    transition: color 0.3s;
}

.footer-links a:hover {
    color: var(--primary-light);
}

.copyright {
    text-align: center;
    padding-top: 20px;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
    color: var(--gray);
    font-size: 0.9rem;
}

/* Responsive Styles */
@media (max-width: 992px) {
    .hero .container {
        flex-direction: column;
    }
    
    .hero-content {
        order: 2;
        text-align: center;
    }
    
    .hero-image {
        order: 1;
        margin-bottom: 50px;
    }
    
    .tab-content-inner {
        flex-direction: column;
    }
    
    .contact-grid {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 768px) {
    nav ul {
        display: none;
    }
    
    .mobile-menu {
        display: block;
    }
    
    .hero h1 {
        font-size: 2.2rem;
    }
    
    .stats-overlay {
        flex-direction: column;
        gap: 15px;
        width: 80%;
    }
    
    .cta-buttons {
        flex-direction: column;
    }
    
    .tab-header {
        flex-wrap: wrap;
    }
    
    .tab-link {
        padding: 10px 15px;
        font-size: 0.9rem;
    }
    
    .footer-content {
        flex-direction: column;
        gap: 20px;
    }
    
    .footer-links {
        flex-direction: column;
        align-items: center;
        gap: 10px;
    }
}

    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="logo">MBELLA ELOKA R.</div>
            <nav>
                <ul>
                    <li><a href="#accueil">Accueil</a></li>
                    <li><a href="#expertise">Expertise</a></li>
                    <li><a href="#projets">Projets</a></li>
                    <li><a href="#methodologie">Méthodologie</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <section id="accueil" class="hero">
        <div class="container">
            <h1>Optimisation E-commerce & Stratégies de Trading</h1>
            <p>Maximisez vos revenus en ligne grâce à des stratégies éprouvées</p>
            <div class="hero-buttons">
                <a href="#expertise" class="btn btn-primary">Découvrir mon expertise</a>
                <a href="#contact" class="btn btn-secondary">Contact rapide</a>
            </div>
        </div>
    </section>

    <section id="expertise" class="expertise">
        <div class="container">
            <h2>Mon Expertise</h2>
            <p class="subtitle">10 ans d'expérience au service de votre croissance digitale</p>
            
            <div class="expertise-grid">
                <div class="expertise-card">
                    <div class="expertise-icon">
                        <i class="fas fa-shopping-cart"></i>
                    </div>
                    <h3>E-commerce</h3>
                    <ul>
                        <li>Optimisation des tunnels de vente</li>
                        <li>Stratégies d'acquisition client</li>
                        <li>Augmentation du panier moyen</li>
                        <li>Gestion des marketplaces</li>
                    </ul>
                </div>
                
                <div class="expertise-card">
                    <div class="expertise-icon">
                        <i class="fas fa-chart-line"></i>
                    </div>
                    <h3>Trading</h3>
                    <ul>
                        <li>Analyse technique avancée</li>
                        <li>Stratégies algorithmiques</li>
                        <li>Gestion du risque</li>
                        <li>Formation personnalisée</li>
                    </ul>
                </div>
                
                <div class="expertise-card">
                    <div class="expertise-icon">
                        <i class="fas fa-lightbulb"></i>
                    </div>
                    <h3>Consulting</h3>
                    <ul>
                        <li>Audit de performance</li>
                        <li>Roadmap digitale</li>
                        <li>Automatisation des processus</li>
                        <li>Monétisation des actifs</li>
                    </ul>
                </div>
            </div>
            
            <div class="about-me">
                <div class="about-image">
                    <img src="WhatsApp Image 2025-05-21 à 17.17.06_9aab39cc.jpg" alt="Mbella Eloka">
                </div>
                <div class="about-text">
                    <h3>Mbella Eloka R.</h3>
                    <p>Après une formation en finance et une expérience dans le e-commerce chez plusieurs grands retailers, j'ai combiné ces deux expertises pour développer des stratégies uniques de monétisation digitale.</p>
                    <p>J'accompagne aujourd'hui entrepreneurs et investisseurs dans l'optimisation de leurs revenus en ligne, que ce soit via le commerce électronique ou les marchés financiers.</p>
                    <div class="stats">
                        <div class="stat-item">
                            <span class="stat-number">150+</span>
                            <span class="stat-label">Projets E-com</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-number">35K€</span>
                            <span class="stat-label">Portefeuille géré</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-number">98%</span>
                            <span class="stat-label">Clients satisfaits</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="projets" class="projects">
        <div class="container">
            <h2>Projets Récents</h2>
            <p class="subtitle">Des résultats concrets pour mes clients</p>
            
            <div class="projects-grid">
                <div class="project-card">
                    <div class="project-image">
                        <img src="https://images.unsplash.com/photo-1556740738-b6a63e27c4df?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60" alt="Projet E-commerce">
                    </div>
                    <div class="project-info">
                        <h3>Optimisation Boutique Shopify</h3>
                        <p>Augmentation du taux de conversion de 45% en 3 mois pour une marque de luxe.</p>
                        <div class="project-result">
                            <i class="fas fa-arrow-up"></i>
                            <span>ROI: 320%</span>
                        </div>
                    </div>
                </div>
                
                <div class="project-card">
                    <div class="project-image">
                        <img src="https://images.unsplash.com/photo-1611974789855-9c2a0a7236a3?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60" alt="Projet Trading">
                    </div>
                    <div class="project-info">
                        <h3>Stratégie Crypto</h3>
                        <p>Développement d'un algorithme de trading pour un fonds d'investissement.</p>
                        <div class="project-result">
                            <i class="fas fa-arrow-up"></i>
                            <span>+68% sur 12 mois</span>
                        </div>
                    </div>
                </div>
                
                <div class="project-card">
                    <div class="project-image">
                        <img src="https://images.unsplash.com/photo-1526947425960-945c6e72858f?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60" alt="Formation">
                    </div>
                    <div class="project-info">
                        <h3>Formation E-commerce</h3>
                        <p>Programme complet pour entrepreneurs avec mise en pratique immédiate.</p>
                        <div class="project-result">
                            <i class="fas fa-user-graduate"></i>
                            <span>250+ élèves</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="methodologie" class="methodology">
        <div class="container">
            <h2>Ma Méthodologie</h2>
            <div class="methodology-steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <div class="step-content">
                        <h3>Audit & Analyse</h3>
                        <p>Évaluation complète de votre situation actuelle et identification des leviers de croissance.</p>
                    </div>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <div class="step-content">
                        <h3>Stratégie Sur Mesure</h3>
                        <p>Développement d'un plan d'action personnalisé adapté à vos objectifs.</p>
                    </div>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <div class="step-content">
                        <h3>Mise en Œuvre</h3>
                        <p>Implémentation concrète avec suivi des indicateurs clés de performance.</p>
                    </div>
                </div>
                <div class="step">
                    <div class="step-number">4</div>
                    <div class="step-content">
                        <h3>Optimisation Continue</h3>
                        <p>Ajustements réguliers pour maximiser les résultats sur le long terme.</p>
                    </div>
                </div>
            </div>
            
            <div class="testimonials">
                <h3>Témoignages Clients</h3>
                <div class="testimonial-slider">
                    <div class="testimonial">
                        <div class="testimonial-content">
                            <p>"Mr MBELLA ELOKA a transformé notre boutique en ligne. En 6 mois, notre CA a augmenté de 150% grâce à ses stratégies d'optimisation."</p>
                            <div class="testimonial-author">
                                <strong>Sophie Matnada</strong>
                                <span>CEO, BelleMaison.com</span>
                            </div>
                        </div>
                    </div>
                    <div class="testimonial">
                        <div class="testimonial-content">
                            <p>"Sa compréhension des marchés et son approche disciplinée du trading ont considérablement amélioré nos performances."</p>
                            <div class="testimonial-author">
                                <strong>Thomas Abena</strong>
                                <span>Gérant, Alpha Capital</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="contact" class="contact">
        <div class="container">
            <h2>Travaillons Ensemble</h2>
            <div class="contact-container">
                <div class="contact-info">
                    <h3>Coordonnées</h3>
                    <p><i class="fas fa-map-marker-alt"></i> 15 Rue du Commerce, 75002 Paris</p>
                    <p><i class="fas fa-phone"></i> +237 6 92 34 56 78</p>
                    <p><i class="fas fa-envelope"></i> contact@mbellaeloka-pro.com</p>
                    
                    <h3>Disponibilité</h3>
                    <p>Lundi-Vendredi: 9h-18h</p>
                    <p>Consultations sur rendez-vous</p>
                    
                    <div class="social-links">
                        <a href="#"><i class="fab fa-linkedin-in"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
                
                <div class="contact-form">
                    <h3>Envoyez-moi un message</h3>
                    <form>
                        <div class="form-group">
                            <input type="text" placeholder="Votre nom" required>
                        </div>
                        <div class="form-group">
                            <input type="email" placeholder="Votre email" required>
                        </div>
                        <div class="form-group">
                            <select required>
                                <option value="">Sujet de votre message</option>
                                <option value="ecommerce">Consultation E-commerce</option>
                                <option value="trading">Consultation Trading</option>
                                <option value="formation">Demande de Formation</option>
                                <option value="autre">Autre demande</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <textarea placeholder="Votre message" rows="5" required></textarea>
                        </div>
                        <button type="submit" class="btn btn-primary">Envoyer le message</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-logo">MBELLA ELOKA R.</div>
                <div class="footer-links">
                    <a href="#">Mentions légales</a>
                    <a href="#">Politique de confidentialité</a>
                    <a href="#">CGV</a>
                </div>
            </div>
            <div class="copyright">
                &copy; 2023 Mbella Eloka Consulting. Tous droits réservés.
            </div>
        </div>
    </footer>
</body>
</html>````
