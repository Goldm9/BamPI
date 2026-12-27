<img src="screenshots/icon.png" alt="BamPI icon" width="96">

# BamPI

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Español** · [Italiano](README.it.md) · [Polski](README.pl.md) · [Русский](README.ru.md)

BamPI controla varias impresoras Bambu Lab desde un solo lugar, en su propia red. Un pequeño servidor funciona en un Raspberry Pi. Se utiliza desde un ordenador con Windows o un teléfono Android.

Las impresoras funcionan en modo LAN Only con Developer Mode activado. BamPI no utiliza la nube de Bambu Lab.

BamPI es un programa independiente. Bambu Lab no lo ha creado, no lo ha aprobado y no le da soporte.

**Descargar:** [Windows (BamPI-Setup.exe)](https://github.com/Goldm9/BamPI/releases/latest/download/BamPI-Setup.exe) · [Android (BamPI.apk)](https://github.com/Goldm9/BamPI/releases/latest/download/BamPI.apk)

![Printers page](screenshots/es/printers.png)

> Las capturas muestran la demo incluida. Las impresoras, los archivos, las memorias y las personas son inventados, y la cámara muestra una imagen de prueba.

## Contenido

- [Qué necesita](#qué-necesita)
- [Impresoras](#impresoras)
- [Cámara](#cámara)
- [Archivos](#archivos)
- [Iniciar una impresión](#iniciar-una-impresión)
- [Cola](#cola)
- [Pedidos y coste](#pedidos-y-coste)
- [Estadísticas](#estadísticas)
- [Historial](#historial)
- [Energía](#energía)
- [Mantenimiento](#mantenimiento)
- [Almacenamiento](#almacenamiento)
- [Añadir una impresora](#añadir-una-impresora)
- [Ajustes](#ajustes)
- [Aplicación para Android](#aplicación-para-android)
- [Instalación](#instalación)
- [Qué se ha probado](#qué-se-ha-probado)
- [Responsabilidad](#responsabilidad)
- [Límites](#límites)
- [Privacidad](#privacidad)
- [Apoyar](#apoyar)
- [Licencia](#licencia)

## Qué necesita

- Un Raspberry Pi 3, 4 o 5 y una tarjeta SD de 16 GB o más.
- Un ordenador con Windows de 64 bits, para preparar la tarjeta y usar el programa.
- Impresoras Bambu Lab en la misma red, con LAN Only y Developer Mode activados.
- Se recomienda una memoria USB en el Raspberry Pi para los archivos de impresión. Sin ella se usan 4 GB de la tarjeta SD.
- Archivos laminados en Bambu Studio y exportados como `.gcode.3mf`.

BamPI conoce estos modelos: X1, X1 Carbon, X1E, P1P, P1S, P2S, A1, A1 mini, H2D, H2D Pro, H2S, H2C y X2D. Consulte [Qué se ha probado](#qué-se-ha-probado).

## Impresoras

La primera página muestra una tarjeta por cada impresora. En ella se ve:

- el estado: imprimiendo, en pausa, libre o con un problema;
- el progreso en porcentaje, el tiempo restante y la capa actual;
- el nombre del archivo y quién inició la impresión;
- las temperaturas de la boquilla, la cama y la cámara de impresión, si la impresora las envía;
- el filamento de cada ranura del AMS o de la bobina externa, con su color;
- el consumo eléctrico estimado;
- una foto de la cámara de la impresora.

Desde la tarjeta puede pausar, reanudar y detener una impresión. Cuando termine, retire la pieza y pulse **Cama despejada**. Hasta entonces la cola no envía nada nuevo a esa impresora.

Los filtros sobre las tarjetas muestran solo las impresoras que imprimen, están libres, tienen un problema o tienen el AMS incompleto. Cada impresora tiene además un registro de lo que hizo el servidor y lo que respondió la impresora.

<img src="screenshots/es/printer-card.png" alt="Printer card" width="360">

## Cámara

La tarjeta muestra una foto de la cama, que puede actualizar. Pulse **En directo** para ver el vídeo en el mismo lugar.

Varias cámaras pueden estar en directo a la vez: de forma predeterminada, 2 en un Raspberry Pi 3 y 4 en modelos más nuevos. Puede cambiarlo en los ajustes. En las series X1, P2, H2 y X2, LAN liveview debe estar activado en la impresora.

<img src="screenshots/es/camera.png" alt="Live camera" width="360">

## Archivos

Los archivos de impresión se guardan en el Raspberry Pi. Puede:

- arrastrar archivos `.gcode.3mf` a la ventana o elegirlos;
- enviar archivos desde el Explorador de Windows: clic derecho, **Enviar a**, **BamPI**;
- crear carpetas, cambiarles el nombre y mover archivos entre ellas;
- ver la imagen, el modelo de impresora, la boquilla, el filamento, el tiempo y el peso de cada archivo.

![Files page](screenshots/es/files.png)

## Iniciar una impresión

Para cada archivo elige:

- una impresora concreta o cualquier impresora libre del modelo adecuado;
- el número de copias;
- si se usa el AMS;
- un pedido, si las piezas pertenecen a uno;
- cuándo empezar: a la cola, ahora o en una fecha y hora determinadas.

BamPI comprueba primero el archivo. Un archivo hecho para otro modelo u otra boquilla no se envía a la impresora. El tipo y el color del filamento del archivo se asignan a las ranuras del AMS.

![Setting a start time](screenshots/es/start-time.png)

## Cola

La cola da cada trabajo a la primera impresora libre que encaje: modelo y boquilla correctos, filamento cargado y cama despejada. Puede subir y bajar los trabajos, cancelarlos o cambiar la hora de inicio. Si un trabajo espera, la cola indica el motivo.

Si una impresión está programada para una hora y la impresora no está lista, el servidor espera 10 minutos más. Después el trabajo se marca como «No iniciado», con el motivo.

Para sacar una impresora de la cola, pulse **Quitar de la cola** en su tarjeta. La cola ya no le envía nada nuevo, pero una impresión en curso continúa. Los trabajos para cualquier impresora libre van a las demás, y los destinados solo a esta esperan. Aún puede iniciar en ella una impresión a mano. **Volver a la cola** la incluye de nuevo.

<img src="screenshots/es/out-of-queue.png" alt="Printer taken out of the queue" width="360">

![Queue page](screenshots/es/queue.png)

## Pedidos y coste

Un pedido agrupa impresiones que van juntas, por ejemplo 60 soportes de teléfono. BamPI cuenta las piezas terminadas, el tiempo, el filamento, la electricidad y el coste, de todo el pedido y por pieza. Las impresiones fallidas se incluyen en el coste.

Usted indica la moneda, el precio de la electricidad y el precio por kilogramo de cada tipo de filamento.

![Orders page](screenshots/es/orders.png)

## Estadísticas

Impresiones terminadas e interrumpidas, tiempo, filamento, electricidad y coste, en total y por impresora. Puede elegir 7 días, 30 días, un año o todo el tiempo.

![Statistics page](screenshots/es/stats.png)

## Historial

Una lista de todas las impresiones con archivo, impresora, inicio, fin, resultado, filamento, quién la inició, electricidad y coste. Puede buscar por nombre de archivo y filtrar por impresora, usuario y período.

Las impresiones iniciadas desde Bambu Studio también aparecen, pero sin el peso del filamento.

![Print history page](screenshots/es/history.png)

## Energía

Esta página ayuda cuando muchas impresoras comparten una línea eléctrica débil. Muestra la potencia y la corriente estimadas ahora, el máximo posible y la carga de cada una de las tres fases.

Elige la fase de cada impresora y una de dos reglas para cada fase:

- **Auto**: indique los amperios del interruptor automático. La cola inicia la siguiente impresora solo cuando cabe su calentamiento. Se reserva un 20 %.
- **Manual**: fije una pausa en minutos entre inicios.

Las impresoras no envían los vatios, por lo que las cifras son estimaciones según el estado de la impresora y la tabla publicada por Bambu Lab. BamPI no ve otros aparatos de la línea y no sustituye la protección eléctrica.

![Power page](screenshots/es/power.png)

## Mantenimiento

BamPI cuenta las horas de impresión de cada impresora y muestra cuándo hay que limpiar, lubricar o revisar algo. Después del trabajo pulse **Hecho** y la cuenta empieza de nuevo. Un administrador puede cambiar los intervalos e indicar las horas impresas antes de instalar BamPI.

![Maintenance page](screenshots/es/maintenance.png)

<img src="screenshots/es/maintenance-intervals.png" alt="Maintenance intervals" width="420">

## Almacenamiento

Aquí ve las memorias USB del Raspberry Pi y el espacio libre. Elige cuál guarda los archivos de impresión y cuál la base de datos, y puede retirar una memoria de forma segura.

Si se retira la memoria con la base de datos, las impresoras se pueden seguir controlando.

![Storage page](screenshots/es/storage.png)

## Añadir una impresora

BamPI busca impresoras en la red y muestra las que encuentra. Después solo hay que introducir el Access Code. También puede introducirlo todo a mano: nombre, modelo, dirección IP, número de serie y Access Code. Estos datos están en la pantalla de la impresora.

Si una impresora recibe otra dirección IP, el servidor la encuentra de nuevo por su número de serie.

![Add printer page](screenshots/es/add-printer.png)

## Ajustes

- **Idioma**: inglés, ucraniano, alemán, francés, español, italiano, polaco y ruso.
- **Usuarios**: un administrador puede hacerlo todo. Un operador trabaja con archivos, cola, pedidos e impresiones, pero no cambia impresoras, usuarios, precios ni almacenamiento.
- **Cámaras**: cuántas pueden estar en directo a la vez.
- **Copia de seguridad**: guardar impresoras, usuarios, cola, historial, pedidos y ajustes en un archivo y restaurarlos. Los archivos de impresión no se incluyen. La copia contiene los Access Codes de las impresoras, así que guárdela bien.
- **Red**: ver cómo está conectado el Raspberry Pi y añadir otra red Wi-Fi. Un cable de red funciona sin ajustes.
- **Acceso remoto**: conectarse desde fuera de casa con Tailscale. Necesita su propia cuenta de Tailscale.
- **Actualización del servidor**: el programa de Windows puede actualizar el servidor del Raspberry Pi. Si la versión nueva no arranca, el Pi vuelve a la anterior.

![Settings page](screenshots/es/settings.png)

![Backup, cameras and network](screenshots/es/settings-backup-network.png)

## Aplicación para Android

La aplicación tiene las mismas páginas que el programa de Windows, salvo la actualización del servidor. También puede compartir un archivo con BamPI desde otra aplicación. Cuando el servidor tiene una versión más nueva, la aplicación ofrece instalarla.

![Android app](screenshots/es/android.png)

## Instalación

1. Descargue `BamPI-Setup.exe` de la página [Releases](../../releases) y ábralo. El programa no está firmado, así que Windows puede mostrar una advertencia. Elija **Más información** y luego **Ejecutar de todas formas**.
2. Elija un idioma. Si quiere mirar primero, abra la demo. Funciona sin Raspberry Pi y sin impresoras.
3. Prepare la tarjeta SD. El instalador descarga Raspberry Pi OS del sitio oficial y lo escribe en la tarjeta con sus ajustes. **Se borra todo lo que haya en la tarjeta elegida.**
4. Ponga la tarjeta en el Raspberry Pi y enciéndalo. El primer arranque necesita Internet y tarda varios minutos.
5. Instale BamPI en el ordenador con el mismo instalador e inicie sesión con el nombre y la contraseña que eligió. Puede elegir la carpeta y si quiere un acceso directo en el escritorio.
6. Añada sus impresoras.
7. Para Android, abra la dirección del Raspberry Pi en el navegador del teléfono y descargue la aplicación, o tome `BamPI.apk` de la página Releases.

![Installer, first page](screenshots/es/installer.png)

![Installer, settings for the Raspberry Pi](screenshots/es/installer-settings.png)

![Installer, BamPI on the computer](screenshots/es/installer-app.png)

## Qué se ha probado

BamPI es un programa nuevo. Lea esto antes de confiar en él.

- La impresión desde el servidor, la asignación de colores del filamento y el estado final se comprobaron en una X2D real con un Raspberry Pi 3.
- Los demás modelos son compatibles según el protocolo documentado y conocido por la comunidad, pero no se comprobaron en impresoras reales.
- Los Raspberry Pi 4 y 5 aún no se han comprobado.

Si algo no funciona con su impresora, escriba en la página [Issues](../../issues).

## Responsabilidad

El autor ha probado BamPI en su propia impresora. Usted usa BamPI por su cuenta y riesgo: el autor no se hace responsable de los daños en sus impresoras.

## Límites

- Solo se aceptan archivos `.gcode.3mf`. BamPI no lamina modelos.
- Las impresoras sin LAN Only y Developer Mode no se pueden controlar.
- Un Raspberry Pi 3 Model B funciona solo con Wi-Fi de 2,4 GHz.
- No se admite una red Wi-Fi que solo permita WPA3. Use WPA2 o WPA2/WPA3.
- La conexión entre el programa y el servidor no está cifrada. No abra el servidor a Internet. Use Tailscale para el acceso desde fuera.

## Privacidad

BamPI no tiene publicidad y no recopila estadísticas sobre usted. Los datos de las impresoras, los Access Codes y el historial permanecen en su Raspberry Pi. Internet se usa para descargar el sistema y sus partes durante la instalación, para comprobar la hora y para Tailscale, si lo activa.

## Apoyar

BamPI es gratis. Si le resulta útil, puede apoyar al autor en [Ko-fi](https://ko-fi.com/bampi). La opción **Apoyar** del menú abre la misma página. Ninguna función depende de ello.

## Licencia

BamPI se puede descargar y usar gratis. El código fuente no está publicado. No se permite copiar, modificar ni vender BamPI sin el permiso del autor.

BamPI utiliza bibliotecas de otros proyectos, que conservan sus propias licencias. Consulte [la lista y los textos de las licencias](licenses/third-party-licenses.txt).

Bambu Lab, Bambu Studio y los nombres de las impresoras son marcas de sus propietarios. Aquí solo indican con qué impresoras funciona BamPI.
