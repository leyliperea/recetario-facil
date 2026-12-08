# Recetario Fácil

PWA de recetas sencillas con buscador, categorías, favoritos y lista de compras.

## Funciones

- Accesos rápidos para búsqueda, favoritos, compras, receta al azar, apariencia, modo oscuro y una receta rápida tipo mini widget.
- Temas lila, verde y durazno, texto grande, vista compacta y pantalla completa. Las preferencias se guardan en el navegador.
- Compartir recetas como imagen con el menú del sistema (incluido Windows), abrir WhatsApp con un resumen y enlace, o copiar la receta.
- Seis recetas con ingredientes e instrucciones.
- Instalación como PWA y caché sin conexión después de la primera visita. Las imágenes externas requieren haber sido cargadas antes.
- Definición experimental de widget de Windows; necesita instalación y pruebas en un entorno compatible.

## Probar localmente

Ejecuta `python -m http.server 8000` desde esta carpeta y abre http://localhost:8000.

## GitHub Pages

En Settings → Pages selecciona Deploy from a branch, rama `main` y carpeta `/ (root)`, y guarda.

## Datos

Los favoritos, compras y preferencias se guardan solo en el navegador actual. No hay servidor, cuentas ni sincronización entre dispositivos.

## Microsoft Store

La app ya está publicada por HTTPS y tiene manifest, service worker, iconos y widget de Windows. Para enviarla a Microsoft Store:

1. En Partner Center, reserva el nombre **Recetario Fácil** y copia el `Package ID`, `Publisher ID` y nombre de publisher.
2. En [PWABuilder](https://www.pwabuilder.com/), analiza `https://leyliperea.github.io/recetario-facil/` y genera el paquete de Windows con esos datos.
3. En Partner Center, completa la ficha (descripción, capturas, clasificación por edad) y sube los paquetes `.msixbundle` y `.classic.appxbundle` para certificación.

La cuenta de Partner Center y la aprobación de Microsoft son necesarias para que aparezca en la tienda. No guardes credenciales ni documentos de identidad en este repositorio.

## Pendiente

- Verificar el widget de Windows en un equipo compatible.


## Notificaciones y push

La sección Avisos de compras permite notificaciones locales de prueba y el distintivo de ingredientes pendientes. Los controles de push reciben avisos enviados por un servidor, incluso sin tener abierta la ventana de la app cuando el sistema permite su entrega.

El backend Node y la guía están en [server/README.md](server/README.md). Para habilitar los controles push hay que desplegar ese servidor, configurar sus claves VAPID privadas y poner su URL en `push-config.js`. No hay un servidor push activo incluido en GitHub Pages. La solicitud de permiso ocurre únicamente al pulsar un botón.

## Avisos al guardar favoritos y panel de administrador

Al agregar una receta con el corazón se muestra una notificación local con su nombre si el usuario concede permiso; al quitarla de favoritos no se envía. El aviso abre esa receta. Si no hay permiso se conserva la confirmación dentro de la app.

Abre [admin.html](admin.html) para escribir y enviar avisos push a los suscritos. Antes, configura en Render la variable secreta ADMIN_PASSWORD con una contraseña de al menos 16 caracteres. No se guarda esa contraseña en el navegador ni en GitHub. El panel informa cuántos envíos aceptó el proveedor y elimina suscripciones caducadas. La clave VAPID privada permanece en Render.

Render Free pierde la lista local de suscriptores al reiniciar o desplegar. Es necesario pulsar Activar push de nuevo tras esos eventos; para difusión duradera utiliza una base de datos externa o almacenamiento persistente. Los favoritos siguen guardados localmente en cada navegador.
