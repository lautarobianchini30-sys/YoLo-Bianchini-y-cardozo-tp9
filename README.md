# YoLo · Panel de control (plantilla)

Plantilla del TP8 de Software II: una app web súper básica para controlar el robot YoLo. Por ahora el robot está simulado: cada botón muestra el comando en la página y lo suma a la lista de últimos comandos.

## Archivos

- `index.html`: la estructura de la página.
- `styles.css`: los estilos. Está casi vacío: el diseño lo hacés vos.
- `app.js`: el comportamiento de los botones.

## Cómo verla

Abrí la carpeta en VS Code, clic derecho sobre `index.html` → **Open with Live Server**.

## Qué podés cambiar y qué no

- **Sí:** todo el HTML (textos, etiquetas, orden, imágenes, enlaces) y todo el CSS. El recuadro `camara` es el lugar del video del robot en el TP final: podés moverlo y darle estilo.
- **No:** los `id` (`estado`, `historial`, `controles`), los atributos `data-comando` de los botones ni la línea `<script src="app.js">`. El JavaScript los usa: si los borrás o los cambiás, los botones dejan de funcionar.
- `app.js` no se modifica en este TP.

# YoLo 

## Qué es
Aplicación web base para controlar y monitorear el robot **YoLo** en el marco de la materia **Software II** (TP10). Por el momento el robot funciona de manera simulada: cada botón de control actualiza el estado en pantalla y registra el comando en el historial de últimos comandos enviados.

## Integrantes y roles
- **Lautaro Joaquin Bianchini** (`@lautarobianchini30-sys`): Coordinación y Repositorio *(trabajo individual)*.

## Estructura de archivos
- `index.html`: estructura principal de la interfaz web (paneles de estado, cámara, controles e historial).
- `styles.css`: hoja de estilos y diseño visual del panel de control.
- `app.js`: lógica de interacción de los botones, actualización de estado y registro en el historial.
- `README.md`: documentación general del proyecto.
- `BITACORA.md`: registro de avances, problemas resueltos y decisiones tomadas por clase.



## Esquema de red
Pendiente.

## Requisitos e instalación
live server extencion que permite ver en tiempo real y modifcaciones la pagina 

## Cómo ejecutarlo / manual de uso
1. Abrí la carpeta del proyecto en **Visual Studio Code**.
2. Hacé clic derecho sobre `index.html` y seleccioná **Open with Live Server** para abrir la interfaz en el navegador.
3. Usá los botones de control para probar la simulación: cada acción actualiza el estado en pantalla y suma el comando al historial de últimos comandos. *(La conexión real y el video en el recuadro de cámara corresponden a etapas posteriores del TP final).*

## Captura
Pendiente.
## Clase del 04/12/2026 — Proyecto Integrador YoLo (TP10)
## BITACORA.md
### Qué hicimos
- Revisamos la consigna de [TP 10 - Proyecto Integrador](https://classroom.google.com/h) y el mapa del sistema en [TP N°10 — Proyecto integrador YoLo · Redes I](https://prof-nkocussi.github.io/App-Web-Redes-1/unidades/tp10.html) (app web, servidor Node.js/Express en puerto 3000, broker MQTT Mosquitto en puerto 1883 y robot YoLo v1 con comandos HTTP/MQTT y video  directo por HTTP).
- Actualizamos y subimos el `README.md` al repositorio [YoLo-Bianchini-y-cardozo-tp9](https://github.com/lautarobianchini30-sys/YoLo-Bianchini-y-cardozo-tp9), dejando marcadas como `"Pendiente."` las secciones futuras del proyecto.
- Revisamos el avance y la organización de tareas en [Mi tablero de Trello](https://trello.com/b/gT7TzCzb/mi-tablero-de-trello#trello-board-root).

### Problemas que tuvimos
- En la consola de Git (`C:\Users\User\Downloads\plantilla-tp8`), al intentar hacer `git commit` sin haber corrido antes `git add`, el comando no registró cambios (`no changes added to commit`).
- En la vista de comparación de ramas (`main` vs `principal`) en GitHub apareció que ambas ramas tienen historiales distintos, y en el *diff* del `README.md` quedaron líneas previas junto con las nuevas sin limpiar del todo el formato.

### Qué decidimos
- Usar `git add` antes de cada `git commit` y hacer `git push` para mantener actualizado el repositorio.
- Continuar avanzando en las siguientes etapas del TP10 (red/IP, código de la app y documentación) y registrar cada nueva sesión en `BITACORA.md`.