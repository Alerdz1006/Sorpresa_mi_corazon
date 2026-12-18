# Sorpresa para Laura

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub.
2. Sube `index.html`, `style.css` y `script.js` a la raíz del repositorio.
3. Abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona `main` y `/ (root)`, guarda y espera a que GitHub publique el sitio.
6. Abre la URL que GitHub Pages te indique. Funciona en Android y escritorio.

## Sobre el archivo Python
El archivo `lily_bouquet.py` original usa Pygame y NumPy. GitHub Pages es alojamiento estático y los navegadores no pueden ejecutar Python local arbitrariamente. Por eso `script.js` contiene una adaptación de la escena floral para navegador; el botón revela el mensaje y la animación ya se reproduce sin instalar nada.

Para ejecutar el `.py` original en una computadora, instala sus dependencias (`numpy` y `pygame`) y ejecútalo con Python. No se ejecuta desde el botón de la página.
