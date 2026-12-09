# Recetario Fácil

PWA en español para descubrir recetas sencillas y organizar una lista de compras. Se publica desde GitHub Pages y utiliza un servidor Node independiente para las notificaciones push.

## Funciones incluidas

- Búsqueda de recetas, categorías, favoritos y lista de compras.
- Accesos rápidos para búsqueda, favoritos, compras y receta al azar.
- Temas lila, verde y durazno; modo oscuro; texto grande; vista compacta y pantalla completa.
- Compartir recetas como imagen cuando el navegador lo permite, mediante el menú del sistema, WhatsApp o copia de texto.
- Instalación como PWA y caché de recursos principales para uso sin conexión después de la primera visita.
- Avisos locales y distintivo de ingredientes pendientes, cuando el navegador y el sistema operativo admiten esas funciones.
- Notificaciones push remotas mediante el backend Node de `server/`.
- Panel de administrador en `admin.html`.
- Definición experimental de widget de Windows. Su disponibilidad depende de la versión de Edge y Windows; debe probarse en el equipo de destino.

## Publicación web

La PWA está configurada para GitHub Pages en:

https://leyliperea.github.io/recetario-facil/

En GitHub, la publicación se configura desde **Settings → Pages**, rama `main`, carpeta `/ (root)`.

Para probar localmente, desde la carpeta del proyecto ejecuta:

```bash
python -m http.server 8000
```

Después abre `http://localhost:8000`.

## Datos y privacidad

- Favoritos, lista de compras y preferencias se guardan localmente en el navegador actual.
- La lista de compras no se envía al backend.
- El backend conserva las suscripciones push para poder enviar avisos. No almacena contraseñas de administrador en el repositorio.
- No subas archivos `.env`, claves VAPID privadas, contraseñas ni el directorio de datos al repositorio.

## Notificaciones push

El servidor está en `server/` y se despliega por separado de GitHub Pages. El cliente usa la URL configurada en `push-config.js`.

Para que funcionen los avisos:

1. Mantén configuradas en el servicio de alojamiento las variables `ALLOWED_ORIGIN`, `VAPID_SUBJECT`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` y `ADMIN_PASSWORD`.
2. `ADMIN_PASSWORD` debe tener al menos 16 caracteres. Guárdala únicamente como variable secreta del servicio, nunca en GitHub.
3. La clave pública VAPID debe coincidir con la privada configurada en el servidor. No regeneres el par si ya hay usuarios suscritos.
4. Abre la PWA y pulsa **Activar push**; acepta el permiso del navegador.
5. El administrador puede usar `admin.html` o el script privado `enviar.py` para enviar avisos a las suscripciones activas.

El endpoint `/health` permite comprobar que el servidor responde. La entrega push depende también del navegador, el sistema operativo, la conexión y los permisos. Una respuesta aceptada por el proveedor no demuestra que el usuario haya visto el aviso.

**Persistencia:** si el alojamiento usa almacenamiento efímero, las suscripciones guardadas en archivos pueden perderse al reiniciar o desplegar. Para conservarlas, configura un disco persistente o una base de datos y ajusta `DATA_DIR`/el almacenamiento antes de depender de avisos a largo plazo. En un plan gratuito con suspensión o almacenamiento efímero, puede ser necesario volver a activar push después de un reinicio.

### Ejecutar el servidor localmente

Requiere Node.js 22 o posterior:

```bash
cd server
npm install
```

Configura las variables indicadas en `server/.env.example` en un archivo local `.env` y ejecuta:

```bash
npm start
```

No compartas el archivo `.env`.

## Preparar Microsoft Store

La PWA tiene HTTPS, manifiesto, iconos y service worker. Eso permite comenzar la evaluación en PWABuilder, pero no significa que ya exista un paquete MSIX ni que la aplicación esté publicada en Microsoft Store.

Proceso requerido:

1. En Microsoft Partner Center, una persona adulta responsable de la cuenta de desarrollador debe reservar el nombre **Recetario Fácil** y obtener el `Package ID`, `Publisher ID` y nombre visible del publicador.
2. Introducir la URL pública de la PWA en PWABuilder y revisar el informe de compatibilidad. Resolver los elementos obligatorios que aparezcan.
3. Generar el paquete de Windows con los datos exactos de identidad de Partner Center.
4. Completar la ficha con descripción, capturas reales, categoría y clasificación por edades.
5. Subir los paquetes generados (`.msixbundle` y, cuando PWABuilder lo incluya, `.classic.appxbundle`) al envío de Partner Center.
6. La persona titular de la cuenta debe revisar y aceptar las declaraciones y enviar la aplicación a certificación. Microsoft decide si se aprueba y publica.

No se deben inventar datos de publicador, capturas, clasificación ni declaraciones. La publicación no está confirmada hasta que Partner Center muestre el estado **In the Store**.

## Pendientes de validación

- Ejecutar el informe actual de PWABuilder y guardar sus resultados.
- Probar instalación, navegación, favoritos, compras, compartir y notificaciones en Windows.
- Probar el widget en un equipo compatible con la función de Widgets de Edge.
- Generar y validar el paquete de Windows con la identidad real reservada en Partner Center.
- Completar la ficha y la certificación desde la cuenta de desarrollador correspondiente.
