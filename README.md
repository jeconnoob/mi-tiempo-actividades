# Mi Tiempo — Registro de actividades

Aplicación web progresiva (PWA) en HTML, CSS y JavaScript para registrar las actividades del día, consultar el historial y las métricas, configurar recordatorios y exportar respaldos en CSV o JSON. Funciona sin conexión y los datos se guardan localmente en el navegador.

**Demo:** https://jeconnoob.github.io/mi-tiempo-actividades/

## Funcionalidades

- Registro rápido de actividades con categoría, duración opcional en minutos y nota; la fecha y la hora se guardan automáticamente. Incluye acceso a actividades frecuentes y un resumen de lo registrado hoy.
- Historial con búsqueda por texto y filtro por rango de fechas, con exportación a CSV.
- Métricas para los últimos 7, 30 o 90 días, o todo el historial: actividad más frecuente, categoría principal, tiempo registrado, actividad destacada, número de registros y gráficas por día y por categoría.
- Recordatorios configurables por intervalo en minutos, horario y días (todos los días, de lunes a viernes o fines de semana), con aviso emergente mientras la página está abierta.
- Respaldo de datos: descarga en JSON, importación de un respaldo JSON y opción para borrar el historial.
- Uso sin conexión después de la primera carga, gracias al service worker, y posibilidad de instalarla como PWA.

## Tecnologías

- HTML, CSS y JavaScript sin frameworks (`index.html`).
- `manifest.json` para la instalación como PWA.
- `service-worker.js` para el funcionamiento sin conexión (offline-first).
- `localStorage` para guardar actividades y la configuración de recordatorios en el dispositivo.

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

Las actividades y la configuración se guardan solo en el navegador del dispositivo (`localStorage`); no se envían a ningún servidor. Para conservar una copia, usa la exportación CSV/JSON de la propia app.
