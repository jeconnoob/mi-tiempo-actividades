# Mi Tiempo — Registro de actividades

Aplicación web progresiva (PWA) en HTML, CSS y JavaScript para registrar las actividades del día, consultar el historial y las métricas, configurar recordatorios y exportar respaldos en CSV o JSON. Funciona sin conexión y los datos se guardan localmente en el navegador.

**Demo:** https://jeconnoob.github.io/mi-tiempo-actividades/

## Funcionalidades

- Registro de actividades con nombre, fecha, hora de inicio y fin o duración en minutos, categoría (Estudio, Trabajo, Salud, Ocio, Hogar, Familia u Otra), notas y estado (completada o pendiente).
- Historial de actividades con filtros por fecha, categoría y estado.
- Métricas de tiempo: total registrado, promedio diario, racha de días con registro y categoría con más tiempo.
- Recordatorios con hora, días de la semana y repetición (sin repetir, diario, semanal o mensual), con aviso mediante notificaciones del navegador.
- Exportación de respaldos en formato CSV y JSON, importación de un respaldo JSON y opción para borrar todos los datos.
- Uso sin conexión después de la primera carga, gracias al service worker, y posibilidad de instalarla como PWA.

## Tecnologías

- HTML, CSS y JavaScript sin frameworks (`index.html`).
- `manifest.json` para la instalación como PWA.
- `service-worker.js` para el funcionamiento sin conexión (offline-first).
- `localStorage` para guardar actividades y recordatorios en el dispositivo.
- API de notificaciones del navegador para los recordatorios.

## Cómo ejecutarlo

La forma más simple es abrir la demo publicada en GitHub Pages: https://jeconnoob.github.io/mi-tiempo-actividades/

Para ejecutarlo en local:

1. Clona el repositorio:

   ```bash
   git clone https://github.com/jeconnoob/mi-tiempo-actividades.git
   ```

2. Abre `index.html` en el navegador, o sírvelo con un servidor local (por ejemplo, la extensión Live Server de VS Code) para que el service worker y la instalación como PWA funcionen correctamente.

## Publicación en GitHub Pages

Según el archivo `LEEME.txt` del repositorio: se suben a la raíz `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png` e `icon-512.png`; en **Settings → Pages** se elige la rama principal (`main`) y la carpeta raíz (`/ (root)`), y GitHub publica el sitio unos minutos después.

## Datos y privacidad

Las actividades y los recordatorios se guardan solo en el navegador del dispositivo (`localStorage`); no se envían a ningún servidor. Para conservar una copia, usa la exportación CSV/JSON de la propia app.
