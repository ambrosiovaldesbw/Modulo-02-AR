# Robot AR

[Abrir proyecto](https://ambrosiovaldesbw.github.io/Modulo-02-AR/) · [Ficha en el portafolio](https://ambrosiovaldesbw.github.io/Miportafolio/proyectos/robot-ar.html)

Ejercicio del Taller de Diseño de Interfaces de la Universidad Adolfo Ibáñez. Un robot animado de A-Frame aparece sobre el marcador HIRO cuando AR.js lo detecta. La pantalla inicial incluye una vista previa 3D y mantiene la cámara apagada.

[Probar Robot AR en GitHub Pages](https://ambrosiovaldesbw.github.io/Modulo-02-AR/)

## Cómo usarlo

1. En el menú, elige **Abrir en otra pestaña**, **Descargar marcador** o **Imprimir marcador**. Puedes mostrar el [HIRO](./hiro.png) en tu celular y usar la cámara del computador para verlo. Conserva visible el margen blanco.
2. Pulsa **Iniciar realidad aumentada** y concede el permiso de cámara cuando lo pida el navegador.
3. Cuando aparezca «Apunta tu cámara hacia el marcador», encuadra el cuadrado completo con buena luz. El indicador cambia a verde cuando se detecta el HIRO y se muestra el robot animado.
4. Usa **Pantalla completa** para ampliar la experiencia. **Cerrar cámara** detiene la captura y regresa al menú. Puedes iniciar otra sesión desde allí.

El marcador es una imagen PNG de 2000 × 2000 píxeles. El patrón y la calibración se cargan desde la misma carpeta. La detección se procesa en el navegador y la experiencia solo solicita vídeo.

## Tecnologías y ejecución

El modelo usa cajas, esferas, cilindros y anillos de A-Frame 1.6.0. AR.js 3.4.7 detecta el marcador y suaviza su posición. Ambos cargan desde CDN y requieren una conexión a Internet.

Sirve la carpeta completa desde HTTPS o localhost para que el navegador pueda solicitar la cámara. Para una prueba local con Python, ejecuta `python -m http.server 8000` y abre `http://localhost:8000/`. GitHub Pages puede servir estos archivos estáticos desde la raíz de `main`.

- [Código fuente de AR.js 3.4.7](https://github.com/AR-js-org/AR.js/tree/3.4.7)
- [Licencia de los recursos de AR.js](./LICENSE-ARjs.txt)

## Concepto y objetivo

Convertir un patrón impreso o mostrado en otra pantalla en un punto de anclaje para explorar contenido aumentado.

Ejercicio de AR para una demostración breve con webcam y un marcador HIRO. La pantalla inicial permite preparar el marcador y explorar el modelo antes de solicitar cámara.

## Tecnologías y recursos

- HTML, CSS y JavaScript. A-Frame 1.6.0 para la escena y AR.js 3.4.7 para seguimiento del marcador.
- WebGL, cámara con permiso y ventanas embebidas. Se usan hiro.png, pattern-hiro.patt y camera_para.dat como recursos de impresión, patrón y calibración.

## Código y lógica

- robot.js comparte el modelo construido con cajas, esferas, cilindros y anillos. Las animaciones de brazos, cabeza y detalles se definen en A-Frame.
- index.html contiene las plantillas y aísla la vista previa en un iframe con acceso a cámara y micrófono deshabilitado. La escena de cámara se instancia solo al iniciar.
- ar-session.js escucha los eventos markerFound y markerLost y libera el video al salir. El marcador tiene suavizado activado para estabilizar poses cercanas.

## Flujo de funcionamiento

```mermaid
flowchart TD
  E0["Marcador HIRO completo"]
  E1["Cámara iniciada por la persona"]
  E2["Detección y suavizado AR.js"]
  E3["Robot A-Frame sobre el marcador"]
  E0 --> E1 --> E2 --> E3
```

## Proceso de desarrollo

1. El historial muestra la primera versión de AR, luego una bienvenida con control de cámara y finalmente el aislamiento de la vista previa para mantenerla independiente de la captura.
2. El modelo se reutiliza en la previsualización y en la escena de seguimiento. El marcador se conservó con opciones de impresión y descarga.

## Registro y evidencias

- [Marcador HIRO imprimible](hiro.png) · Recurso de seguimiento de 2000 × 2000 píxeles. Conserva visible el margen blanco.

- [Ver video demostrativo de Robot AR](https://ambrosiovaldesbw.github.io/Miportafolio/videos/demostracion-robot-ar.mp4) · Grabación con el marcador original en una entrada de cámara de prueba. AR.js detecta el HIRO y posiciona el robot durante la sesión.

Falta un registro formal de pruebas de usuario. El marcador y el historial del repositorio documentan la experiencia y sus cambios.

## Resultado y aprendizajes

Separar preparación y captura da tiempo para ubicar el marcador. El estado de detección ayuda a distinguir la falta de permiso de un problema de encuadre.
