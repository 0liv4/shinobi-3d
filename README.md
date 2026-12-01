# SHINOBI 3D · Experiencia NUI interactiva

Escena 3D en el navegador inspirada en el universo ninja: invoca un **Sharingan** y una **katana** con gestos de la mano delante de la webcam.

Práctica de **Desarrollo de Interfaces** (UD2 · interfaces naturales de usuario).

**▶ Demo:** https://0liv4.github.io/shinobi-3d/ (Chrome, permite el acceso a la cámara)

## Qué hace

| Canal | Interacción |
|---|---|
| ✋ Mano abierta | Invoca el Sharingan |
| ✊ Puño cerrado | Invoca la katana |
| ✌️ Dos dedos | Aura de chakra rojo alrededor del objeto activo |
| Mover la mano | El objeto sigue a la mano |
| Segunda mano | Con la katana activa, la otra mano la empuña: la mueve y la gira 360° |
| Clic | Sharingan: los tomoe se fusionan · Katana: gira y cambia de estilo |
| Sin webcam | Arrastrar con el ratón y teclas `1` `2` `3`, `R` para reiniciar |

## Tecnología

- **[A-Frame 1.6](https://aframe.io/)** para la escena 3D. Todo es geometría y texturas procedurales: no se descarga ningún modelo.
- **[MediaPipe Hands](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)** (`HandLandmarker`, tasks-vision 0.10.14). Detecta 21 puntos por mano y se ejecuta en un **Web Worker** para no frenar el render.
- **Componente propio** `shinobi-clic` (`AFRAME.registerComponent`) con `cursor="rayOrigin: mouse"` y `raycaster="objects: .clicable"`.
- **Gestos estables:** histéresis por dedo, votación en ventana de 8 fotogramas, confianza mínima, tiempo de espera entre acciones y filtro One Euro para el movimiento.

Un único `index.html`, sin npm ni compilación.

## Ejecutar en local

1. Abre la carpeta en VS Code.
2. Clic derecho en `index.html` → **Open with Live Server**.
3. Pulsa **Activar cámara** y permite el acceso.

La webcam solo funciona en `localhost`/`127.0.0.1` o HTTPS, así que no abras el archivo con doble clic.

En [`GUIA-EXPOSICION.md`](GUIA-EXPOSICION.md) está la explicación técnica completa y el guion de la demo.

---
Marco Oliva Nieto · Proyecto académico. El Sharingan y las katanas son una recreación libre inspirada en *Naruto* y *One Piece*; no contiene material oficial.
