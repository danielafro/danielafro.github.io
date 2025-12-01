<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Daniela Bustamante Chávez</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="Página personal de Daniela Bustamante Chávez, estudiante de la UCSP.">
    <style>
        :root {
            --bg: #ffeef6;
            --bg-soft: #ffe3f0;
            --card: #ffffff;
            --border: #f5c2d6;
            --text-main: #402232;
            --text-muted: #7b4a60;
            --accent: #ff7eb3;
            --accent-soft: #ffd0e5;
        }

        * { box-sizing: border-box; }

        body {
            margin: 0;
            font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
            background: radial-gradient(circle at top, #ffe3f0 0, #ffeef6 45%, #ffffff 100%);
            color: var(--text-main);
        }

        a {
            color: var(--accent);
            text-decoration: none;
        }

        a:hover { text-decoration: underline; }

        header {
            position: sticky;
            top: 0;
            z-index: 10;
            backdrop-filter: blur(10px);
            background: rgba(255, 238, 246, 0.92);
            border-bottom: 1px solid #f7c9dd;
        }

        .nav-container {
            max-width: 980px;
            margin: 0 auto;
            padding: 0.6rem 1.2rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 1rem;
        }

        .brand {
            display: flex;
            flex-direction: column;
            line-height: 1.2;
        }

        .brand-title {
            font-weight: 700;
            font-size: 1.1rem;
        }

        .brand-sub {
            font-size: 0.85rem;
            color: var(--text-muted);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 0.9rem;
            padding: 0;
            margin: 0;
            font-size: 0.9rem;
        }

        nav a {
            padding: 0.25rem 0.5rem;
            border-radius: 999px;
        }

        nav a:hover {
            background: var(--accent-soft);
        }

        main {
            max-width: 980px;
            margin: 0 auto;
            padding: 1.5rem 1.2rem 3rem;
        }

        section { margin-bottom: 2rem; }

        h1, h2, h3 { margin-top: 0; }

        .hero {
            display: grid;
            gap: 1.3rem;
        }

        @media (min-width: 720px) {
            .hero {
                grid-template-columns: 2.3fr 1.5fr;
                align-items: center;
            }
        }

        .badge {
            display: inline-block;
            padding: 0.15rem 0.7rem;
            border-radius: 999px;
            font-size: 0.8rem;
            background: var(--accent-soft);
            color: var(--text-muted);
            margin-bottom: 0.5rem;
        }

        .hero-card {
            background: var(--card);
            border-radius: 1rem;
            padding: 1.2rem 1.4rem;
            border: 1px solid var(--border);
            box-shadow: 0 10px 25px rgba(255, 126, 179, 0.12);
        }

        .hero-title {
            font-size: 1.7rem;
            margin-bottom: 0.4rem;
        }

        .hero-text {
            font-size: 0.98rem;
            color: var(--text-muted);
        }

        .tag-list {
            display: flex;
            flex-wrap: wrap;
            gap: 0.4rem;
            margin-top: 0.7rem;
            font-size: 0.8rem;
        }

        .tag {
            padding: 0.2rem 0.6rem;
            border-radius: 999px;
            background: #fff6fa;
            border: 1px solid var(--border);
        }

        .info-card {
            background: linear-gradient(135deg, #ffe3f1, #ffeef9);
            border-radius: 1rem;
            padding: 1.1rem 1.3rem;
            border: 1px solid #f7cade;
            font-size: 0.9rem;
            color: var(--text-muted);
        }

        .pill {
            display: inline-block;
            padding: 0.15rem 0.6rem;
            border-radius: 999px;
            background: #fff6fa;
            font-size: 0.78rem;
            color: var(--text-muted);
            margin-bottom: 0.4rem;
        }

        .card {
            background: var(--card);
            border-radius: 0.9rem;
            padding: 1rem 1.2rem;
            border: 1px solid var(--border);
            margin-bottom: 0.7rem;
        }

        ul {
            padding-left: 1.1rem;
            margin: 0;
        }

        li { margin-bottom: 0.35rem; }

        .grid-2 {
            display: grid;
            gap: 0.8rem;
        }

        @media (min-width: 720px) {
            .grid-2 {
                grid-template-columns: repeat(2, minmax(0, 1fr));
            }
        }

        .strength-title {
            font-weight: 600;
            margin-bottom: 0.2rem;
        }

        .footer {
            margin-top: 2.2rem;
            font-size: 0.85rem;
            color: var(--text-muted);
            text-align: center;
            border-top: 1px solid #f5c2d6;
            padding-top: 1rem;
        }
    </style>
</head>
<body>
<header>
    <div class="nav-container">
        <div class="brand">
            <span class="brand-title">Daniela Bustamante Chávez</span>
            <span class="brand-sub">Estudiante de la UCSP — 4.º semestre</span>
        </div>
        <nav>
            <ul>
                <li><a href="#sobre-mi">Sobre mí</a></li>
                <li><a href="#cursos">Cursos</a></li>
                <li><a href="#fortalezas">Fortalezas</a></li>
                <li><a href="#companeros">Compañeros</a></li>
                <li><a href="#contacto">Contacto</a></li>
            </ul>
        </nav>
    </div>
</header>

<main>
    <!-- HERO -->
    <section id="sobre-mi" class="hero">
        <div class="hero-card">
            <span class="badge">Sobre mí</span>
            <h1 class="hero-title">Hola, soy Daniela ✨</h1>
            <p class="hero-text">
                Soy estudiante de la UCSP y actualmente curso el 4.º semestre. 
                Me gustan las humanidades, comprender distintas realidades y trabajar en equipo.
                Disfruto colaborar con personas, organizar proyectos y aprender cosas nuevas
                que me permitan aportar soluciones claras, responsables y humanas.
            </p>

            <div class="tag-list">
                <span class="tag">UCSP</span>
                <span class="tag">4.º semestre</span>
                <span class="tag">Humanidades</span>
                <span class="tag">Trabajo en equipo</span>
            </div>
        </div>

        <div class="info-card">
            <p><strong>Datos rápidos</strong></p>
            <p>
                ➤ Estudiante de la UCSP<br>
                ➤ Interés por las humanidades y proyectos colaborativos<br>
                ➤ Foco en trabajo en equipo, claridad y organización
            </p>
        </div>
    </section>

    <!-- CURSOS -->
    <section id="cursos">
        <span class="pill">Educación</span>
        <h2>Cursos del semestre</h2>
        <div class="card">
            <ul>
                <li><strong>Antropología</strong> – Prof. Patricia Vela Gómez</li>
                <li><strong>Cálculo en una variable</strong> – Prof. Maribel Quiroz Zegarra</li>
                <li><strong>Costos y Planeamiento Presupuestal</strong> – Prof. Raúl Valverde Quiroz</li>
                <li><strong>Matemáticas Financieras</strong> – Prof. María del Carmen Torres Delgado</li>
                <li><strong>Estadística y Probabilidades</strong> – Prof. Ronald Ticona Mendes</li>
                <li><strong>Historia de Occidente II</strong> – Prof. Rosmery Postigo de Bocchio</li>
            </ul>
        </div>
    </section>

    <!-- FORTALEZAS -->
    <section id="fortalezas">
        <span class="pill">Perfil personal</span>
        <h2>Mis fortalezas</h2>
        <div class="grid-2">
            <div class="card">
                <p class="strength-title">Responsabilidad</p>
                <p>Cumplo con mis tareas y compromisos de forma puntual y ordenada.</p>
            </div>
            <div class="card">
                <p class="strength-title">Comunicación</p>
                <p>Me expreso con claridad y respeto en distintos entornos.</p>
            </div>
            <div class="card">
                <p class="strength-title">Liderazgo</p>
                <p>Me gusta motivar a los demás para lograr objetivos en equipo.</p>
            </div>
        </div>
    </section>

    <!-- COMPAÑEROS -->
    <section id="companeros">
        <span class="pill">Trabajo en equipo</span>
        <h2>Mis compañeros</h2>
        <div class="grid-2">
            <div class="card">
                <h3>Marializ Cadenas Huillcapacco</h3>
                <p>
                    <a href="https://marializcadenashuillcapacco.github.io/pagina-web/" target="_blank">Página web</a><br>
                    <a href="https://www.linkedin.com/in/marializcadenashuillcapacco/" target="_blank">LinkedIn</a>
                </p>
            </div>

            <div class="card">
                <h3>Traicy Pacco Colque</h3>
                <p>
                    <a href="https://traicypaccocolque.github.io/" target="_blank">Página web</a><br>
                    <a href="https://www.linkedin.com/in/traicy-pacco-colque-01469b386/" target="_blank">LinkedIn</a>
                </p>
            </div>

            <div class="card">
                <h3>Santiago Velasco Rivera</h3>
                <p>
                    <a href="https://svr-glitch.github.io/SANTIAGO-VELASCO-RIVERA/" target="_blank">Página web</a><br>
                    <a href="https://www.linkedin.com/in/santiago-velasco-rivera/" target="_blank">LinkedIn</a>
                </p>
            </div>

            <div class="card">
                <h3>Chaska Candia Ochoa</h3>
                <p>
                    <a href="https://chaskacandia.github.io/chaskacandiaochoa.github.io/" target="_blank">Página web</a><br>
                    <a href="https://www.linkedin.com/in/chaska-candia-ochoa-277079386/" target="_blank">LinkedIn</a>
                </p>
            </div>
        </div>
    </section>

    <!-- CONTACTO -->
    <section id="contacto">
        <span class="pill">Contacto</span>
        <h2>Cómo contactarme</h2>
        <div class="card">
            <p>Puedes saber más sobre mis estudios y proyectos aquí:</p>

            <p><strong>GitHub:</strong>
                <a href="https://github.com/danielafro" target="_blank">github.com/danielafro</a>
            </p>

            <p><strong>LinkedIn:</strong>
                <a href="https://pe.linkedin.com/in/daniela-fernanda-bustamante-chavez-918975396" target="_blank">
                    Daniela Bustamante Chávez
                </a>
            </p>
        </div>

        <div class="footer">
            Página creada por Daniela Bustamante Chávez — UCSP — 4.º semestre — 2025.
        </div>
    </section>
</main>
</body>
</html>
