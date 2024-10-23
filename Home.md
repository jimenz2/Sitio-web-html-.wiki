Welcome to the Sitio-web-html- wiki!
# Bienvenidos a Mi Primera Página Web

Este es un ejemplo básico de cómo crear tu primera página web en HTML. A continuación, te proporcionamos el código fuente para que puedas copiarlo y adaptarlo a tus necesidades.

## Estructura Básica

Aquí tienes el código básico de una página web en HTML que puedes utilizar como base:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Primera Página Web</title>
    <style>
        /* Estilos básicos para darle formato a la página */
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f0f0;
            margin: 0;
            padding: 0;
        }

        header {
            background-color: #333;
            color: white;
            padding: 1em;
            text-align: center;
        }

        nav {
            background-color: #444;
            padding: 1em;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 0 10px;
            text-decoration: none;
        }

        main {
            padding: 2em;
            background-color: white;
            margin: 20px;
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 1em;
            position: fixed;
            width: 100%;
            bottom: 0;
        }
    </style>
</head>
<body>

    <header>
        <h1>Bienvenidos a Mi Primera Página Web</h1>
    </header>

    <nav>
        <a href="#">Inicio</a>
        <a href="#">Acerca de</a>
        <a href="#">Contacto</a>
    </nav>

    <main>
        <h2>Sobre mí</h2>
        <p>Esta es una sección donde puedes escribir algo acerca de ti o del propósito de la página.</p>
    </main>

    <footer>
        <p>&copy; 2024 Mi Primera Página Web</p>
    </footer>

</body>
</html>