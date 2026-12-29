# Stickman Stories

**Stickman Stories** es un editor y generador de animaciones 2D con personajes tipo *stickman*. Funciona directamente en el navegador: permite crear una historia, convertir el guion en escenas, personalizar personajes y reproducir la animación en un lienzo.

## ¿Qué incluye?

- **Generador de historias:** escribe una idea, selecciona un género y una duración para crear una historia en el dispositivo.
- **Guion a escenas:** convierte líneas de acciones y diálogos en escenas. Una línea vacía separa escenas y los diálogos pueden escribirse como `Lucas: ¡Hola!`.
- **Editor de escenas:** agrega, duplica, elimina y reordena escenas; ajusta su duración, el escenario y el movimiento de cámara.
- **Acciones animadas:** caminar, correr, saltar, sentarse, dormir, saludar, hablar, atacar, caer y otras acciones.
- **Personajes personalizables:** biblioteca para crear, duplicar, editar y reutilizar personajes; incluye estilos visuales como caricatura, garabato y azul.
- **Voz y sonido:** narración del navegador, selección de voz disponible, efectos de sonido y posibilidad de cargar o grabar una pista de audio.
- **Exportación:** graba la animación desde el navegador y prepara el archivo de video cuando el navegador y los códecs lo permiten.
- **Proyectos:** guarda y carga proyectos en archivos JSON.

## Cómo usarlo

1. Abre `index.html` en un navegador moderno, preferiblemente Google Chrome actualizado.
2. En **Historia**, escribe una idea o edita el guion de ejemplo.
3. Pulsa **Crear escenas desde el guion** para generar la secuencia.
4. En **Escenas**, ajusta escenarios, cámara, personajes, acciones y duración.
5. En **Personajes**, personaliza y guarda los personajes que quieras reutilizar.
6. En **Voz**, configura narración, audio y efectos.
7. Pulsa **Reproducir** para revisar y **EXPORTAR VIDEO** para intentar generar el video.
8. Usa **Guardar archivo** para guardar el proyecto editable en formato JSON.

## Publicar con GitHub Pages

Este proyecto es una página web estática y su entrada es `index.html`.

1. En **Settings → Pages**, elige **Deploy from a branch**.
2. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
3. GitHub Pages publicará la aplicación en `https://TU-USUARIO.github.io/TU-REPOSITORIO/`.

## Compatibilidad y notas

- Se recomienda Chrome actualizado para la grabación de video, audio y exportación.
- Algunas voces del navegador dependen de las voces instaladas en el dispositivo.
- Las voces de IA y la conversión de video cargan bibliotecas desde jsDelivr cuando se utilizan; por eso esas funciones necesitan conexión a Internet.
- El generador de historias funciona localmente si no se configura una URL de servidor de IA.
- La exportación depende de los formatos de grabación que admita el navegador. No todos los navegadores ofrecen MP4 de forma nativa; el proyecto incluye una etapa de conversión para los casos compatibles.
- No hay backend ni base de datos: los proyectos se guardan como archivos JSON en el dispositivo.

## Tecnologías

- HTML5 y CSS
- JavaScript sin framework
- Canvas 2D para dibujar y animar
- Web Speech API / SpeechSynthesis y MediaRecorder cuando están disponibles
- Bibliotecas cargadas desde jsDelivr para voz de IA y conversión de video

## Estado del proyecto

Prototipo funcional en desarrollo. El repositorio contiene la versión entregada como `index.html`, acompañada de esta documentación. Las funciones que dependen del navegador o de servicios externos pueden variar según el dispositivo.
