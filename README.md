<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Suazo Web | Especial de Navidad</title>
    <meta name="description" content="SUAZO WEB: diseño y desarrollo de páginas web para negocios y emprendedores.">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            background: #071b18;
            color: white;
        }

        header {
            background: #0b2923;
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 15px;
            border-bottom: 1px solid #f4c95d;
        }

        .logo {
            font-size: 25px;
            font-weight: bold;
            color: #f4c95d;
        }

        .logo::before {
            content: "✦ ";
            color: #b91c35;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 18px;
            font-size: 14px;
        }

        nav a:hover {
            color: #f4c95d;
        }

        .principal {
            text-align: center;
            padding: 100px 20px;
            background: radial-gradient(
                circle at top,
                #174b39 0%,
                #0b2923 48%,
                #071b18 100%
            );
        }

        .principal h1 {
            font-size: 45px;
            margin-bottom: 20px;
        }

        .principal h1 span {
            color: #f4c95d;
        }

        .principal p {
            color: #cbd5e1;
            max-width: 650px;
            margin: 0 auto 30px;
            line-height: 1.7;
        }

        .boton {
            display: inline-block;
            background: #b91c35;
            color: white;
            padding: 15px 25px;
            border-radius: 9px;
            text-decoration: none;
            font-weight: bold;
            border: none;
            cursor: pointer;
            transition: 0.3s;
        }

        .boton:hover {
            background: #991b2b;
            transform: translateY(-3px);
        }

        .boton-secundario {
            background: #176044;
        }

        .boton-secundario:hover {
            background: #124b35;
        }

        section {
            padding: 70px 8%;
            text-align: center;
        }

        .titulo {
            font-size: 32px;
            margin-bottom: 20px;
            color: #f4c95d;
        }

        .descripcion {
            color: #cbd5e1;
            max-width: 700px;
            margin: auto;
            line-height: 1.7;
        }

        .servicios {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 22px;
            margin-top: 40px;
        }

        .tarjeta {
            background: #10352b;
            padding: 30px 20px;
            border-radius: 15px;
            border: 1px solid #286047;
        }
<label for="detalles">Detalles adicionales:</label>
        .tarjeta h3 {
            color: #f4c95d;
            margin-bottom: 15px;
        }

        .tarjeta p {
            color: #cbd5e1;
            line-height: 1.6;
        }

        #solicitud {
            background: #0b2923;
        }

        form {
            max-width: 600px;
            margin: 35px auto 0;
            text-align: left;
            background: #10352b;
            padding: 30px;
            border-radius: 15px;
        }

        label {
            display: block;
            margin: 18px 0 8px;
            font-weight: bold;
        }

        input, select, textarea {
            width: 100%;
            padding: 13px;
            border-radius: 8px;
            border: 1px solid #47735d;
            background: #071b18;
            color: white;
            font-size: 15px;
        }

        textarea {
            min-height: 120px;
            resize: vertical;
        }

        input:focus, select:focus, textarea:focus {
            outline: 2px solid #f4c95d;
        }

        form .boton {
            width: 100%;
            margin-top: 25px;
            font-size: 16px;
        }

        .aviso {
            background: #183b2c;
            border: 1px solid #b91c35;
            padding: 18px;
            border-radius: 10px;
            margin: 25px auto;
            max-width: 650px;
            color: #fef3c7;
            line-height: 1.6;
        }

        .nota-form {
            color: #cbd5e1;
            line-height: 1.6;
            margin-top: 15px;
            font-size: 14px;
        }

        .soporte {
            background: #10352b;
            border: 1px solid #286047;
            border-radius: 14px;
            padding: 24px;
            max-width: 650px;
            margin: 28px auto 0;
        }

        .soporte p {
            color: #cbd5e1;
            line-height: 1.7;
            margin: 10px 0 18px;
        }

        footer {
            background: #04120f;
            text-align: center;
            padding: 30px 15px;
            color: #b8c9bd;
            line-height: 1.8;
        }

        @media(max-width: 600px) {
            .principal h1 {
                font-size: 32px;
            }

            header {
                justify-content: center;
            }

            nav {
                text-align: center;
                line-height: 2.5;
            }

            nav a {
                margin: 5px;
            }

            section {
                padding: 55px 18px;
            }

            form {
                padding: 20px;
            }
        }
    </style>
</head>

<body>

<header>
    <div class="logo">SUAZO WEB</div>

    <nav>
        <a href="#inicio">Inicio</a>
        <a href="#servicios">Servicios</a>
        <a href="#solicitud">Solicitar página</a>
        <a href="#contacto">Contacto</a>
    </nav>
</header>

<div class="principal" id="inicio">

    <h1>Tu negocio merece una <span>página web</span></h1>

    <p>
        Creamos páginas web para emprendedores,
        negocios y empresas de cualquier parte del mundo.
        Cuéntanos tu idea y nosotros te ayudaremos
        a convertirla en una página web.
    </p>

    <a href="#solicitud" class="boton">
        Solicitar página web
    </a>

</div>

<section id="servicios">

    <h2 class="titulo">¿Qué podemos ofrecerte?</h2>

    <p class="descripcion">
        Diseñamos páginas web adaptadas a las necesidades
        de cada cliente y proyecto.
    </p>

    <div class="servicios">

        <div class="tarjeta">
            <h3>🌐 Páginas empresariales</h3>
            <p>
                Presenta tu empresa, tus servicios,
                información y formas de contacto.
            </p>
        </div>

        <div class="tarjeta">
            <h3>🛍️ Tiendas online</h3>
            <p>
                Catálogos de productos y páginas
                para presentar tus artículos.
            </p>
        </div>

        <div class="tarjeta">
            <h3>👤 Páginas personales</h3>
            <p>
                Crea tu portafolio, currículum
                o presentación profesional.
            </p>
        </div>

        <div class="tarjeta">
            <h3>🍔 Páginas para negocios</h3>
            <p>
                Sitios web para restaurantes,
                tiendas, emprendimientos y más.
            </p>
        </div>

    </div>

</section>

<section>

    <h2 class="titulo">¿Cómo funciona?</h2>

    <div class="servicios">

        <div class="tarjeta">
            <h3>01. Solicita</h3>
            <p>Completa nuestro formulario con tu idea.</p>
        </div>

        <div class="tarjeta">
            <h3>02. Conversamos</h3>
            <p>
                Recibimos tu solicitud por correo
                y te respondemos directamente.
            </p>
        </div>

        <div class="tarjeta">
            <h3>03. Cotizamos</h3>
            <p>
                Revisamos tus necesidades y te
                presentamos una cotización.
            </p>
        </div>

        <div class="tarjeta">
            <h3>04. Creamos</h3>
            <p>
                Desarrollamos tu página según lo acordado.
            </p>
        </div>

    </div>

</section>

<section id="solicitud">

    <h2 class="titulo">Solicitar página web</h2>

    <p class="descripcion">
        Cuéntanos qué tipo de página necesitas.
        Completa los siguientes datos para recibir
        atención personalizada.
    </p>

    <div class="aviso">
        📩 <strong>Tu proyecto comienza aquí:</strong>
        completa el formulario y envía tu solicitud.
        Te responderemos al correo que escribas
        en el formulario.
        La cotización se realizará después
        de revisar tus necesidades.
    </div>

    <!-- FORMULARIO FORMSUBMIT -->

    <form
        action="https://formsubmit.co/brayansuazo456@gmail.com"
        method="POST"
    >

        <input
            type="hidden"
            name="_subject"
            value="Nueva solicitud de SUAZO WEB"
        >

        <input
            type="hidden"
            name="_template"
            value="table"
        >

        <input
            type="text"
            name="_honey"
            style="display:none"
            tabindex="-1"
            autocomplete="off"
        >

        <label for="nombre">Nombre completo:</label>

        <input
            type="text"
            id="nombre"
            name="nombre"
            placeholder="Escribe tu nombre"
            required
        >

        <label for="pais">País:</label>

        <input
            type="text"
            id="pais"
            name="pais"
            placeholder="¿Desde qué país nos contactas?"
            required
        >

        <label for="correo">Correo electrónico:</label>

        <input
            type="email"
            id="correo"
            name="email"
            placeholder="tucorreo@ejemplo.com"
            required
        >

        <label for="tipo">
            ¿Qué tipo de página necesitas?
        </label>

        <select id="tipo" name="tipo_pagina" required>
            <option value="">Selecciona una opción</option>
            <option>Página para empresa</option>
            <option>Tienda online</option>
            <option>Página personal</option>
            <option>Página para restaurante</option>
            <option>Página para negocio</option>
            <option>Portafolio profesional</option>
            <option>Otro tipo de página</option>
        </select>

        <label for="objetivo">
            ¿Para qué utilizarás tu página web?
        </label>

        <textarea
            id="objetivo"
            name="objetivo"
            placeholder="Describe qué quieres conseguir con tu página..."
            required
        ></textarea>

        <label for="funciones">
            ¿Qué funciones necesitas?
        </label>

        <select id="funciones" name="funciones" required>
            <option value="">Selecciona una opción</option>
            <option>Información y contacto</option>
            <option>Catálogo de productos</option>
            <option>Tienda con compras online</option>
            <option>Reservaciones o citas</option>
            <option>Varias funciones</option>
            <option>Todavía no lo sé</option>
        </select>

        <label for="presupuesto">
            ¿Tienes algún presupuesto aproximado?
        </label>

        <select id="presupuesto" name="presupuesto" required>
            <option value="">Selecciona tu presupuesto</option>
            <option>Menos de $50 USD</option>
            <option>$50 - $100 USD</option>
            <option>$100 - $300 USD</option>
            <option>$300 - $500 USD</option>
            <option>Más de $500 USD</option>
            <option>Quiero recibir una cotización</option>
        </select>

        <label for="detalles">Detalles adicionales:</label>

        <textarea
            id="detalles"
            name="detalles"
            placeholder="Colores, diseños, ejemplos de páginas que te gustan..."
        ></textarea>
<h3 style="color:#f4c95d; margin-top:30px;">
    🌐 Conexiones para tu página web
</h3>

<p class="nota-form">
    Si tienes redes sociales o un negocio con ubicación física,
    comparte los enlaces para poder integrarlos en tu página.
</p>

<label for="facebook">Enlace de Facebook:</label>
<input
    type="url"
    id="facebook"
    name="facebook"
    placeholder="https://facebook.com/tunegocio"
>

<label for="instagram">Enlace de Instagram:</label>
<input
    type="url"
    id="instagram"
    name="instagram"
    placeholder="https://instagram.com/tunegocio"
>

<label for="maps">Enlace de Google Maps:</label>
<input
    type="url"
    id="maps"
    name="google_maps"
    placeholder="Pega aquí el enlace de ubicación de Google Maps"
>

<label for="ubicacion">Dirección del negocio:</label>
<input
    type="text"
    id="ubicacion"
    name="ubicacion"
    placeholder="Ciudad, barrio, calle o dirección del negocio"
>
        <label for="estilo">
            ¿Qué estilo visual te gustaría?
        </label>

        <input
            type="text"
            id="estilo"
            name="estilo"
            placeholder="Ej. moderno, elegante, minimalista..."
        >

        <label for="colores">¿Qué colores prefieres?</label>

        <input
            type="text"
            id="colores"
            name="colores"
            placeholder="Ej. azul y blanco, negro y dorado..."
        >

        <p class="nota-form">
            Al enviar, tu solicitud será recibida
            para que podamos revisarla y responderte
            por correo.
        </p>

        <button type="submit" class="boton">
            📩 Enviar solicitud
        </button>

    </form>

</section>

<section id="contacto">

    <h2 class="titulo">¿Necesitas soporte?</h2>

    <p class="descripcion">
        ¿Ya tienes una página creada por SUAZO WEB
        y necesitas ayuda?
        Escríbenos por WhatsApp para recibir soporte técnico.
        Para solicitar una página nueva,
        utiliza nuestro formulario.
    </p>

    <div class="soporte">

        <h3>💬 WhatsApp de soporte técnico</h3>

        <p>
            Este número se utiliza únicamente para consultas
            de soporte relacionadas con páginas web
            y servicios ya contratados.
        </p>

        <a
            class="boton boton-secundario"
            href="https://wa.me/50492406147?text=Hola%2C%20necesito%20soporte%20para%20mi%20pagina%20web."
            target="_blank"
            rel="noopener noreferrer"
        >
            Contactar soporte por WhatsApp
        </a>

    </div>
<div class="tarjeta">
    <h3>📍 Conexión con redes y Google Maps</h3>
    <p>
        Conectamos tu página web con Facebook e Instagram
        e integramos Google Maps para que tus clientes
        puedan encontrar tu negocio fácilmente.
    </p>
</div>

</section>

<footer>

    <h3>SUAZO WEB</h3>

    <p>Creando oportunidades en el mundo digital.</p>

    <p>Atención a clientes de cualquier parte del mundo.</p>

    <p>WhatsApp de soporte técnico: +504 9240-6147</p>

    <p>Solicitudes de proyectos: por el formulario de esta página.</p>

    <p>© 2026 Suazo Web. Todos los derechos reservados.</p>

</footer>

</body>
</html>
