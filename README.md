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
