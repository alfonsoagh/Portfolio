# Guía de Despliegue (Deployment Guide)

Esta guía te explicará paso a paso cómo subir tu portfolio a GitHub y desplegarlo gratis en Netlify.

## Paso 1: Subir a GitHub

Ya he inicializado el repositorio localmente por ti. Ahora necesitas subirlo a GitHub.

1.  Ve a [GitHub.com](https://github.com) e inicia sesión.
2.  Crea un **Nuevo Repositorio** (New Repository).
    *   Nombre: `portfolio` (o lo que prefieras).
    *   Público (Public).
    *   **No** marques "Initialize with README", .gitignore o license (ya tenemos los archivos).
3.  Copia los comandos que aparecen bajo el título **"…or push an existing repository from the command line"**. Se verán algo así:
    ```bash
    git remote add origin https://github.com/TU_USUARIO/portfolio.git
    git branch -M main
    git push -u origin main
    ```
4.  Abre una terminal en esta carpeta (`e:\Portfolio`) y ejecuta esos comandos uno por uno.

## Paso 2: Desplegar en Netlify

1.  Ve a [Netlify.com](https://www.netlify.com/) y regístrate (puedes usar tu cuenta de GitHub).
2.  Una vez dentro, busca el botón **"Add new site"** > **"Import an existing project"**.
3.  Elige **GitHub**.
4.  Autoriza a Netlify para acceder a tus repositorios.
5.  Busca y selecciona el repositorio `portfolio` que acabas de crear.
6.  En la configuración de despliegue (Deploy settings):
    *   **Build command**: (Déjalo vacío, es un sitio estático).
    *   **Publish directory**: (Déjalo vacío o pon `.`, Netlify detectará el `index.html`).
7.  Haz clic en **"Deploy site"**.

¡Listo! En unos segundos Netlify te dará una URL (ej. `tuporfolio.netlify.app`) donde tu sitio estará visible para todo el mundo.

## Opción Alternativa: Netlify Drop (Sin GitHub)

Si no quieres usar GitHub por ahora:
1.  Ve a [app.netlify.com/drop](https://app.netlify.com/drop).
2.  Arrastra la carpeta `e:\Portfolio` completa dentro del recuadro en la página.
3.  Se subirá y desplegará automáticamente.
