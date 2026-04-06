<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Escola Brisa do Amanhã - Santa Luzia, Salvador/BA</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Poppins', sans-serif;
            line-height: 1.6;
            color: #333;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            font-size: 1.8rem;
            font-weight: 700;
        }
        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }
        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: opacity 0.3s;
        }
        .nav-links a:hover {
            opacity: 0.8;
        }
        .cta-button {
            background: #ff6b6b;
            padding: 10px 25px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: transform 0.3s;
        }
        .cta-button:hover {
            transform: translateY(-2px);
        }

        /* Hero */
        .hero {
            background: linear-gradient(rgba(79, 172, 254, 0.9), rgba(0, 242, 254, 0.9)), 
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%23e3f2fd" width="1200" height="600"/><circle fill="%234facfe" opacity="0.3" cx="200" cy="150" r="80"/><circle fill="%2300f2fe" opacity="0.2" cx="900" cy="300" r="120"/><path fill="%23fff" opacity="0.1" d="M0 400Q300 350 600 450T1200 400V600H0z"/></svg>');
            background-size: cover;
            height: 100vh;
            display: flex;
            align-items: center;
            text-align: center;
            color: white;
            margin-top: 70px;
        }
        .hero-content h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease;
        }
        .hero-content p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease 0.2s both;
        }
        .hero-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }
        .btn {
            padding: 15px 30px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 10px;
        }
        .btn-primary {
            background: #ff6b6b;
            color: white;
        }
        .btn-secondary {
            background: transparent;
            color: white;
            border: 2px solid white;
        }
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
        }

        /* Seções */
        section {
            padding: 80px 0;
        }
        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #2c3e50;
        }

        /* Sobre */
        #sobre {
            background: #f8f9fa;
        }
        .sobre-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }
        .sobre-text h3 {
            font-size: 1.8rem;
            margin-bottom: 1rem;
            color: #4facfe;
        }
        .sobre-text p {
            font-size: 1.1rem;
            margin-bottom: 1.5rem;
            color: #666;
        }

        /* Contato */
        #contato {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }
        .contato-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
        }
        .info-item {
            display: flex;
            align-items: center;
            margin-bottom: 2rem;
        }
        .info-item i {
            font-size: 2rem;
            margin-right: 1rem;
            color: #ff6b6b;
        }
        .form-group {
            margin-bottom: 1.5rem;
        }
        .form-group input, .form-group textarea {
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: 10px;
            font-family: inherit;
            font-size: 1rem;
        }
        .form-group textarea {
            height: 120px;
            resize: vertical;
        }

        /* Footer */
        footer {
            background: #2c3e50;
            color: white;
            text-align: center;
            padding: 2rem 0;
        }

        /* Responsivo */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            .hero-content h1 {
                font-size: 2.5rem;
            }
            .sobre-content, .contato-grid {
                grid-template-columns: 1fr;
                gap: 2rem;
            }
            .hero-buttons {
                flex-direction: column;
                align-items: center;
            }
        }

        /* Animações */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav class="container">
            <div class="logo">
                <i class="fas fa-school"></i> Brisa do Amanhã
            </div>
            <ul class="nav-links">
                <li><a href="#home">Início</a></li>
                <li><a href="#sobre">Sobre</a></li>
                <li><a href="#contato">Contato</a></li>
            </ul>
            <a href="#contato" class="cta-button">Matricule-se</a>
        </nav>
    </header>

    <!-- Hero -->
    <section id="home" class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>Escola Brisa do Amanhã</h1>
                <p>O futuro começa aqui! Ensino fundamental de qualidade em Santa Luzia, Salvador/BA</p>
                <div class="hero-buttons">
                    <a href="#contato" class="btn btn-primary">
                        <i class="fas fa-phone"></i> (71) 98436-0107
                    </a>
                    <a href="https://instagram.com/brisadoamanha_" target="_blank" class="btn btn-secondary">
                        <i class="fab fa-instagram"></i> Siga no Instagram
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Sobre -->
    <section id="sobre">
        <div class="container">
            <h2 class="section-title">Sobre Nossa Escola</h2>
            <div class="sobre-content">
                <div class="sobre-text">
                    <h3>🌅 Brisa do Amanhã</h3>
                    <p>Localizada na Av. Afrânio Peixoto, 508 - Santa Luzia, Salvador/BA (CEP 40470-630), nossa escola oferece ensino fundamental completo com foco no desenvolvimento integral das crianças.</p>
                    <p><strong>Horário:</strong> Segunda a sexta, das 07:00 às 17:00</p>
                    <ul style="color: #666; margin-top: 1rem;">
                        <li>✅ Metodologia inovadora</li>
                        <li>✅ Professores qualificados</li>
                        <li>✅ Infraestrutura completa</li>
                        <li>✅ Atividades extracurriculares</li>
                    </ul>
                </div>
                <div style="text-align: center;">
                    <i class="fas fa-graduation-cap" style="font-size: 15rem; color: #4facfe; opacity: 0.7;"></i>
                </div>
            </div>
        </div>
    </section>

    <!-- Contato -->
    <section id="contato">
        <div class="container">
            <h2 class="section-title" style="color: white;">Entre em Contato</h2>
            <div class="contato-grid">
                <div>
                    <h3 style="margin-bottom: 2rem; font-size: 1.8rem;">📍 Encontre-nos</h3>
                    <div class="info-item">
                        <i class="fas fa-map-marker-alt"></i>
                        <div>
                            <strong>Endereço</strong><br>
                            Av. Afrânio Peixoto, 508<br>
                            Santa Luzia, Salvador - BA<br>
                            40470-630
                        </div>
                    </div>
                    <div class="info-item">
                        <i class="fas fa-phone"></i>
                        <div>
                            <strong>Telefone</strong><br>
                            (71) 98436-0107
                        </div>
                    </div>
                    <div class="info-item">
                        <i class="fab fa-instagram"></i>
                        <div>
                            <strong>Instagram</strong><br>
                            <a href="https://instagram.com/brisadoamanha_" target="_blank" style="color: #ff6b6b;">@brisadoamanha_</a><br>
                            +2.3k seguidores
                        </div>
                    </div>
                </div>
                <form style="background: rgba(255,255,255,0.1); padding: 2rem; border-radius: 20px; backdrop-filter: blur(10px);">
                    <h3 style="margin-bottom: 1.5rem;">Envie uma mensagem</h3>
                    <div class="form-group">
                        <input type="text" placeholder="Seu nome" required>
                    </div>
                    <div class="form-group">
                        <input type="tel" placeholder="Seu telefone" required>
                    </div>
                    <div class="form-group">
                        <input type="email" placeholder="Seu email">
                    </div>
                    <div class="form-group">
                        <textarea placeholder="Sua mensagem..."></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%; justify-content: center;">
                        <i class="fas fa-paper-plane"></i> Enviar
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2024 Escola Brisa do Amanhã. Todos os direitos reservados. | Av. Afrânio Peixoto, 508 - Santa Luzia, Salvador/BA</p>
        </div>
    </footer>

    <script>
        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Form submit
        document.querySelector('form').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Mensagem enviada com sucesso! Entraremos em contato em breve. 📧');
        });
    </script>
</body>
</html>
