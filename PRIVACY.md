# Política de privacidad de ClearStream

**Entrada en vigor: 29 de diciembre de 2026**

El desarrollador de ClearStream ([mateodd1](https://github.com/mateodd1)) es el responsable de la aplicación. Esta política cubre el reproductor IPTV para móviles y tabletas Android (`com.clearstream`) y Android TV (`com.clearstream.tv`).

**ClearStream no envía datos a servidores del desarrollador.** No necesitas una cuenta de ClearStream. La aplicación no incorpora publicidad, analítica, telemetría ni mecanismos de rastreo. Para reproducir contenido en línea, sí necesita comunicarse con los proveedores de ese contenido.

## Qué se guarda en tu dispositivo

- Las listas y canales, sus direcciones (URL), las cabeceras de las solicitudes y las credenciales de tus proveedores IPTV, para acceder al contenido.
- Las fuentes y los datos de la guía de programación (EPG), para mostrar horarios y actualizar la guía.
- Tus favoritos, canales recientes, recordatorios, ajustes, configuración de proxies y datos de reproducción, para recordar tus preferencias y facilitar el acceso a los canales.

ClearStream lee los archivos locales que seleccionas para importar listas o restaurar copias. También puede guardar temporalmente datos de reproducción y almacenar logos en memoria y en disco.

## Conexiones y servicios de terceros

Las solicitudes de listas, guías, emisiones, logos y, cuando corresponda, claves o licencias DRM van a los servidores que configuras o que indica tu proveedor, sin pasar por servidores del desarrollador. Algunas solicitudes pueden producirse en segundo plano al actualizar listas o guías, o al cargar logos antes de que selecciones un canal.

Los servidores pueden recibir tu dirección IP, la hora, el recurso solicitado y las cabeceras o credenciales necesarias. Si configuras un proxy, este puede intervenir en la conexión y ver parte de esos datos. El desarrollador no controla estos servicios ni sus prácticas de conservación. Consulta las políticas de cada proveedor.

ClearStream utiliza Media3/ExoPlayer para reproducir contenido, Coil para cargar imágenes y componentes de AndroidX, Room, DataStore, WorkManager y Hilt para el almacenamiento local, las tareas programadas y el funcionamiento interno. Estas bibliotecas no se utilizan para enviar información al desarrollador.

Si abres un enlace o eliges un reproductor externo, la aplicación seleccionada recibe la dirección y los datos necesarios para abrir el contenido. La dirección puede incluir credenciales. En dispositivos compatibles, Android gestiona la reproducción en ventana flotante (PiP). Google Play y la pantalla de inicio del dispositivo pueden tratar información sobre la instalación o el uso según sus propias políticas.

## Permisos de Android

| Permiso | Para qué se utiliza |
| --- | --- |
| Internet (`INTERNET`) | Descargar listas, guías y logos, acceder a emisiones y solicitar licencias. |
| Estado de red (`ACCESS_NETWORK_STATE`) | Comprobar la conectividad para las tareas de red. |
| Estado de Wi-Fi (`ACCESS_WIFI_STATE`) | Consultar el estado de la conexión inalámbrica para la reproducción en red local. |
| Multidifusión Wi-Fi (`CHANGE_WIFI_MULTICAST_STATE`) | Permitir la recepción de emisiones UDP/RTP multicast. |
| Notificaciones (`POST_NOTIFICATIONS`) | Avisarte de los programas para los que creaste recordatorios. Puedes desactivarlas en Android. |

## Seguridad, conservación y eliminación

ClearStream guarda los datos en el espacio privado de la aplicación mediante Room y DataStore. Cifra determinados campos sensibles con AES-GCM y protege la clave de cifrado mediante Android Keystore. Esto no significa que toda la base de datos o las copias exportadas estén cifradas. Utiliza fuentes de confianza y prefiere HTTPS: las conexiones HTTP sin cifrar pueden exponer datos en tránsito.

Puedes eliminar listas y recordatorios o cambiar los ajustes desde la aplicación. Para eliminar todos los datos privados de ClearStream, borra su almacenamiento desde los ajustes de Android o desinstala la aplicación. Estas acciones no eliminan los registros que puedan conservar tus proveedores.

La copia de seguridad automática de Android está desactivada. Solo se crea una copia JSON si decides exportarla. Puede contener direcciones y credenciales de listas, fuentes EPG o proxies. Guárdala en un lugar seguro. Los archivos originales y las copias exportadas fuera de la aplicación permanecen donde los guardaste hasta que los elimines.

## Menores

ClearStream no está dirigida específicamente a menores. El desarrollador no recopila datos personales de menores a través de la aplicación. Las familias deben revisar las fuentes configuradas y supervisar el contenido al que acceden los menores.

## Cambios y contacto

Publicaremos los cambios en esta página y actualizaremos la fecha de entrada en vigor.

Para consultas sobre privacidad, [abre una incidencia en ClearStreamDocs](https://github.com/mateodd1/ClearStreamDocs/issues/new). **Las incidencias son públicas.** No incluyas datos personales, listas, direcciones privadas, credenciales ni archivos de copia de seguridad.
