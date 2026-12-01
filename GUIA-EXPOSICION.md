# SHINOBI 3D · Guía de prueba y exposición

## 1. Cómo abrirlo
1. Abre la carpeta `Shinobi3D` en VS Code.
2. Clic derecho sobre `index.html` → **Open with Live Server** (se abre `http://127.0.0.1:5500`).
3. Pulsa **Activar cámara** → Chrome pide permiso → **Permitir**.
4. La primera vez tarda unos segundos: descarga MediaPipe (~9 MB de wasm + ~8 MB del modelo).

> No abras el archivo con doble clic (`file://`): Chrome solo deja usar la webcam en `localhost`/`127.0.0.1` o HTTPS.

### Si la cámara no arranca (macOS)
| Mensaje en el panel | Solución |
|---|---|
| Permiso denegado | Icono de cámara en la barra de direcciones de Chrome → Permitir. Si sigue igual: **Ajustes del Sistema › Privacidad y seguridad › Cámara › Google Chrome** activado y reinicia Chrome. |
| La cámara está en uso por otra app | Cierra FaceTime, Zoom, Teams, Photo Booth… |
| No se pudo cargar MediaPipe | Falta conexión a internet (las librerías vienen de CDN). |

Aunque falle la cámara, todo lo demás funciona: ratón, teclas `1` `2` `3` y las tarjetas de gestos.

## 2. Controles
| Acción | Gesto con la mano | Alternativa |
|---|---|---|
| Invocar el Sharingan | ✋ Mano abierta | Tecla `1` / tarjeta |
| Invocar la katana | ✊ Puño cerrado | Tecla `2` / tarjeta |
| Aura de chakra rojo (5 s) | ✌️ Dos dedos (índice + corazón) | Tecla `3` / tarjeta |
| Mover el objeto | Mover la mano delante de la cámara | Arrastrar con el ratón |
| Sujetar la katana | Con la katana activa, mete **la otra mano** (izquierda): la katana la sigue y apunta hacia donde apuntan tus dedos (giro de 360°). Un giro rápido hace un "corte" con destello | — |
| Animación especial | — | **Clic sobre el objeto** (o `Espacio`) |
| Reiniciar | — | Botón Reiniciar / tecla `R` |
| Encender/apagar cámara | — | Botón / tecla `C` |

Consejo para la demo: mano a unos 40–60 cm de la cámara, palma de frente y buena luz.

## 3. Guion de demostración (2 minutos)
1. **Escena 3D:** "Todo está hecho con geometría procedural: no hay ningún modelo descargado". Señala la luna, el torii, las brasas, el sello del suelo y el texto 3D con tu nombre.
2. **Clic:** clic en el Sharingan (los tomoe se fusionan) → tecla `2` → clic en la katana (gira y cambia de estilo: Wadō → Kitetsu → Shūsui).
3. **NUI:** Activar cámara → ✋ aparece el Sharingan → ✊ aparece la katana → mete la mano izquierda y "empuña" la katana (muévela, gírala, haz un corte rápido) → con la derecha haz ✌️ y la katana se carga de chakra mientras la sujetas.
4. **Robustez:** cambia de gesto muy rápido o tiembla con los dedos: no se dispara nada por error. Explica la estabilización (punto 4.3).

## 4. Qué explicar al profesor

### 4.1 ¿Qué es A-Frame y para qué lo uso?
A-Frame es un framework web de Mozilla para crear escenas 3D/VR con **etiquetas HTML** (`<a-scene>`, `<a-sphere>`, `<a-text>`…) sobre three.js (WebGL). Sigue el patrón **entidad-componente**: cada `<a-entity>` es un objeto vacío y le damos comportamiento añadiéndole componentes (`geometry`, `material`, `animation` o los míos).
En el proyecto lo uso para la escena, la cámara, las luces, la niebla, las animaciones declarativas (`animation__in`, `startEvents`) y la interacción con el ratón (`cursor` + `raycaster`).

### 4.2 ¿Qué es MediaPipe Hands?
Es la solución de Google para **detectar manos en tiempo real** con aprendizaje automático, en el propio navegador (WebAssembly + GPU). Uso su versión actual, `HandLandmarker` de `@mediapipe/tasks-vision`. Por cada fotograma de la webcam devuelve **21 puntos (landmarks)** de la mano con coordenadas `x, y` (0–1) y profundidad `z`, más una puntuación de confianza. Ninguna imagen sale del ordenador.

Puntos clave: `0` muñeca · `5, 9, 13, 17` nudillos · `6, 10, 14, 18` articulaciones medias · `8, 12, 16, 20` puntas.

### 4.3 ¿Cómo se detectan los gestos?
1. **Dedo estirado o doblado:** para cada dedo calculo `distancia(muñeca, punta) / distancia(muñeca, articulación media)`. Si el dedo está estirado, la punta queda mucho más lejos (≈1,4); si está doblado, queda más cerca (≈0,7). Como es un cociente, no depende de lo lejos que esté la mano.
2. **Histéresis:** un dedo pasa a "estirado" por encima de 1,15, pero solo vuelve a "doblado" por debajo de 1,0. Así un valor que oscila cerca del umbral no cambia de estado continuamente.
3. **Clasificación:** 4 dedos estirados = ✋ · 0 = ✊ · solo índice y corazón = ✌️ · cualquier otra cosa = sin gesto.
4. **Estabilización:**
   - **Umbral de confianza:** si MediaPipe da menos del 70 % de confianza, el fotograma no cuenta.
   - **Votación:** se guardan los últimos 8 fotogramas y un gesto solo se acepta si gana con al menos el 75 % de los votos (6 de 8).
   - **Tiempo de espera:** deben pasar al menos 900 ms entre dos acciones.
   - **Sin repetición:** mantener el mismo gesto no lo repite; hay que cambiar de gesto o retirar la mano.
   La barra roja de cada tarjeta muestra en directo ese porcentaje de votos.

### 4.4 ¿Cómo se conectan los gestos con los objetos 3D?
- Cuando un gesto se confirma, se llama a `Shinobi.accionGesto(gesto)`. Esa misma función la usan las teclas y las tarjetas, así que la lógica es una sola para todos los canales.
- `invocar('sharingan')` emite el evento `retirar` en el objeto anterior y `invocar` en el nuevo. Sus componentes `animation` tienen `startEvents: invocar`, así que A-Frame reproduce la animación de escala elástica.
- **Movimiento:** calculo el centro de la palma (media de los puntos 0, 5, 9, 13, 17), invierto la X porque la webcam funciona como un espejo y paso la posición y el ángulo por un **filtro One Euro** (ver abajo). Después, el componente `ancla-suave` interpola en cada fotograma con `k = 1 − e^(−dt·6)`, que da el mismo movimiento suave a 30 o a 120 FPS.
- La inclinación de la mano (muñeca → nudillo del corazón) gira el objeto un poco.
- **Filtro One Euro** (Casiez et al., 2012): es un filtro paso bajo cuya frecuencia de corte **sube con la velocidad de la mano**. Con la mano quieta corta mucho y elimina el temblor de MediaPipe (en las pruebas quedan unos 0,5 cm y 0,2°). Con la mano rápida apenas filtra, así que no hay retraso. Es el filtro estándar en seguimiento de manos y punteros. Se ajusta con `CFG.euroMano` y `CFG.euroEspada` (`minCorte` = suavidad en reposo, `beta` = rapidez de respuesta).
- **Dos manos (katana):** MediaPipe detecta hasta 2 manos (`numHands: 2`). Cuando aparecen las dos, la de la derecha de la pantalla (tu mano derecha, por el espejo) hace los gestos y la otra sujeta la katana. Después, cada mano conserva su papel **por continuidad**: es la que queda más cerca de donde estaba esa mano en el fotograma anterior. Así puedes cruzar el brazo al dar un tajo sin que se intercambien. La katana se coge **por el mango**: el punto de giro pasa del centro de la katana a la empuñadura. La dirección muñeca → centro de los cuatro nudillos (`atan2`) da hacia dónde apuntan tus dedos, y la katana gira para alinearse con ella. Ese giro se interpola por el camino más corto, para que no dé una vuelta entera al pasar de 179° a −179°. Si la mano gira muy rápido, se considera un corte: destello en el filo y una pequeña sacudida de cámara. En la vista previa, la mano de los gestos se dibuja en rojo y la de la katana en dorado.

### 4.5 ¿Cómo funciona el componente personalizado de clic?
```html
<a-scene cursor="rayOrigin: mouse" raycaster="objects: .clicable">
<a-entity id="katana" class="clicable" shinobi-clic="tipo: katana" ...>
```
- `cursor="rayOrigin: mouse"` lanza un rayo desde el ratón hacia la escena y `raycaster` solo comprueba las entidades con la clase `.clicable`. Solo el objeto visible tiene esa clase.
- Cada objeto tiene una **zona de impacto invisible** (`material="visible: false"`) para que sea fácil acertarle.
- `AFRAME.registerComponent('shinobi-clic', …)`:
  - `init()` registra los eventos `click`, `mouseenter` y `mouseleave`.
  - Al hacer **clic**, emite el evento `especial` a sus hijos con `data-especial`, que tienen animaciones con `startEvents: especial`:
    - **Sharingan:** los tomoe se juntan en la pupila, giran a toda velocidad y el iris destella.
    - **Katana:** da dos vueltas y a mitad del giro cambia de estilo con `setAttribute('katana-procedural', 'estilo', n)`. El método `update()` del componente de la katana aplica los nuevos colores.
  - Al pasar el ratón por encima, el objeto se amplía un 8 % y el cursor cambia a una mano.
  - `remove()` quita los eventos (buena práctica).

### 4.6 Cómo están hechos los objetos (sin modelos externos)
- **Sharingan:** el iris es una esfera aplanada (`scale z = 0.28`) con material emisivo. Los tomoe usan el componente `tomoe-3d`: una "coma" dibujada con `THREE.Shape` (la mitad de un yin-yang: tres arcos) y extruida en 3D con bisel. Además lleva un anillo, la pupila, brillos y un halo.
- **Katana:** el componente `katana-procedural` dibuja el perfil 2D de la hoja con curvatura (*sori*) y punta (*kissaki*), lo extruye y afila el grosor hacia el filo. El *hamon* es una franja ondulada que brilla con el chakra. La tsuba tiene cuatro lóbulos según `r(θ) = 0,15 + 0,03·cos 4θ`. La empuñadura lleva rombos.
- **Ambiente:** el cielo, la luna, el sello con los kanji del kuji-in y el mapa de reflejos son texturas dibujadas en `<canvas>`. Las brasas y el aura son sistemas de partículas (`THREE.Points`) con mezcla aditiva.

### 4.7 Rendimiento (por si lo pregunta)
- **MediaPipe en un hilo aparte (Web Worker):** es la mejora más importante. Detectar dos manos tarda unos 8–9 ms por fotograma en GPU. En el hilo principal, el render 3D tendría que esperar en cada fotograma. Por eso la detección corre en un worker: el hilo principal solo copia el fotograma de la webcam con `createImageBitmap` y se lo pasa, y sigue dibujando la escena mientras tanto. Solo se envía un fotograma nuevo cuando el worker ha terminado el anterior, así que no se acumula retraso. Si el navegador no permite el worker, se usa automáticamente el modo clásico en el hilo principal. (Detalle técnico: es un worker clásico, no de tipo módulo, porque MediaPipe carga su wasm con `importScripts`.)
- **Predicción del movimiento de la katana:** entre dos detecciones pasan unos 33 ms. Con la velocidad estimada de la mano, la katana se adelanta hasta 50 ms a dónde va a estar la mano, lo que compensa parte del retraso de la cámara. Al parar la mano, la velocidad cae casi a cero en pocas muestras y la katana no se pasa de largo.
- **Calidad adaptativa:** en pantallas Retina el navegador dibujaría a 2× (cuatro veces más píxeles). Lo limito a 1,25× y, si los FPS bajan de 52 de forma sostenida, el componente `calidad-adaptativa` lo reduce por pasos hasta 1×.
- **Escena simplificada sin que se note:** el suelo usa un material sin iluminación con el brillo rojo pintado en la textura (ocupa media pantalla, y así es mucho más barato que un material PBR). Además hay una luz menos y menos partículas.
- **Shaders precompilados al cargar:** así no hay tirones la primera vez que aparecen la katana o el aura. Además, la luz del aura siempre está en la escena (solo cambia su intensidad), porque cambiar el número de luces obliga a recompilar todos los materiales.
- **Vídeo a 480×360**, suficiente para MediaPipe y más barato de copiar. En el modo de reserva (sin worker) se analizan como mucho 25 fotogramas por segundo.
- **El HUD solo se actualiza cuando cambia algo**, y los paneles no usan `backdrop-filter`: el desenfoque recalculado cada fotograma sobre un canvas 3D es muy caro.

## 5. Rúbrica
| Requisito | Dónde se ve |
|---|---|
| 1. Escena 3D personalizada | Escena con iluminación, niebla, partículas, objetos procedurales y `<a-text>` con el nombre |
| 2. Interacción 3D por clic con componente propio | `shinobi-clic` + `cursor` + `raycaster="objects: .clicable"` |
| 3. Canal NUI | Gestos con webcam (MediaPipe Hands) y, sin webcam, gestos de puntero (arrastrar) |
| 4. Demostrable | Abre con Live Server; si la webcam falla, todo sigue funcionando con ratón y teclas |
