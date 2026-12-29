<p align="center">
  <img src="assets/icon.jpg" width="112" alt="Icono de ClearStream">
</p>
<h1 align="center">ClearStream</h1>
<p align="center">
  Reproductor IPTV sencillo y rápido para móviles y tabletas Android y Android TV.<br>
  Interfaz moderna y minimalista. Sin cuenta de ClearStream, publicidad ni rastreo.
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Android-móvil%20y%20tableta-3DDC84" alt="Android móvil y tableta">
  <img src="https://img.shields.io/badge/Android-TV-4285F4" alt="Android TV">
  <img src="https://img.shields.io/badge/versión-1.3.5-6454CF" alt="Versión 1.3.5">
  <img src="https://img.shields.io/badge/privacidad-sin%20rastreo-008577" alt="Sin rastreo">
</p>
<p align="center">
  <strong><a href="PRIVACY.md">Política de privacidad</a></strong> ·
  <a href="#capturas">Capturas</a> ·
  <a href="#descarga-y-proyecto">Descarga y proyecto</a>
</p>

> **Tú eliges las fuentes.** ClearStream no incluye listas, canales ni contenidos de terceros. Añade tus propias fuentes o abre archivos de vídeo y música del dispositivo.

## Características

- **Fuentes IPTV.** Importa listas M3U/M3U8 por enlace o archivo local, abre XSPF por enlace o conecta un servidor Xtream Codes para directos. También puedes configurar proxies UDP.
- **Biblioteca.** Busca y ordena canales, cambia la posición de las categorías y ajusta la densidad de la vista. Vuelve a tus favoritos y canales recientes o añade accesos directos a tus listas en la pantalla de inicio de Android.
- **Guía de programación (EPG).** Consulta qué se emite ahora, programa recordatorios y configura el control parental con PIN.
- **Reproducción.** Media3/ExoPlayer admite HLS y DASH. Consulta la información de la señal, abre un reproductor externo o sigue viendo el vídeo en una ventana flotante (PiP) en dispositivos compatibles.
- **Directo y diferido.** Si tu proveedor lo permite, retrocede en el directo (DVR), vuelve al inicio del programa (*start-over*) o recupera emisiones anteriores (*catch-up*). En emisiones compatibles, `ThumbnailEngine` muestra miniaturas al recorrer la barra de tiempo.
- **Móvil y tableta.** Con los gestos activados, toca dos veces a la izquierda o a la derecha del vídeo para retroceder o avanzar diez segundos.
- **Android TV.** Navega con el mando por una interfaz nativa. En la guía, pulsa **OK** para ver una vista previa y otra vez para ampliarla. **Atrás** te devuelve a la guía.

## Capturas

Las listas, los canales y los programas de estas capturas son ficticios. Pulsa una imagen para ampliarla.

### Móvil

| Listas | Canales | Guía | Reproductor |
| :---: | :---: | :---: | :---: |
| ![Listas en móvil](assets/screenshots/phone/01-listas.png) | ![Canales en móvil](assets/screenshots/phone/02-canales.png) | ![Guía en móvil](assets/screenshots/phone/03-guia.png) | ![Reproductor en móvil](assets/screenshots/phone/04-reproductor.png) |

### Tabletas

| 7 pulgadas | 10 pulgadas |
| :---: | :---: |
| ![Listas en 7 pulgadas](assets/screenshots/tablet-7/01-listas.png) | ![Listas en 10 pulgadas](assets/screenshots/tablet-10/01-listas.png) |
| ![Canales en 7 pulgadas](assets/screenshots/tablet-7/02-canales.png) | ![Canales en 10 pulgadas](assets/screenshots/tablet-10/02-canales.png) |
| ![Guía en 7 pulgadas](assets/screenshots/tablet-7/03-guia.png) | ![Guía en 10 pulgadas](assets/screenshots/tablet-10/03-guia.png) |
| ![Reproductor en 7 pulgadas](assets/screenshots/tablet-7/04-reproductor.png) | ![Reproductor en 10 pulgadas](assets/screenshots/tablet-10/04-reproductor.png) |

## Privacidad

ClearStream guarda tus listas, credenciales, favoritos y ajustes en el dispositivo. **No envía datos a servidores del desarrollador** ni incorpora analítica, publicidad o rastreo.

La aplicación solicita las listas, guías, logos y emisiones directamente a los servidores que configuras o que indica tu proveedor. Esos servicios pueden recibir tu dirección IP y las credenciales necesarias. Si configuras un proxy, también puede intervenir en la conexión.

**[Leer la política de privacidad completa](PRIVACY.md)** para móvil y tableta (`com.clearstream`) y Android TV (`com.clearstream.tv`).

## Descarga y proyecto

El [repositorio de ClearStream](https://github.com/mateodd1/ClearStream) es privado. Si tienes acceso, encontrarás en [dist/](https://github.com/mateodd1/ClearStream/tree/main/dist) los paquetes de la **versión 1.3.5 (40)** y sus sumas SHA-256:

- **Móvil y tableta:** `ClearStream-1.3.5.apk`.
- **Android TV:** `ClearStream-TV-1.3.5.apk`.
- **Distribución móvil en Google Play:** `ClearStream-1.3.5.aab`. Este formato no se instala directamente.

## Documentación y contacto

Este repositorio público contiene [la presentación y la galería](README.md), [la política de privacidad](PRIVACY.md) y [el icono y las capturas de demostración](assets/).

Para consultas sobre la documentación o la privacidad, [abre una incidencia en ClearStreamDocs](https://github.com/mateodd1/ClearStreamDocs/issues/new). Las incidencias son públicas: no compartas datos personales, enlaces privados, credenciales ni copias de seguridad.
