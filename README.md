<p align="center">
  <img src="imagenes/icono.png" width="112" alt="Icono de Nexo">
</p>

<h1 align="center">Nexo</h1>

<p align="center">
  Gestor de sesiones remotas para macOS, Windows y Linux.<br>
  SSH, RDP, VNC, SFTP, SCP, FTP/FTPS, SMB, Telnet y puerto serie en una única ventana.
</p>

<p align="center">
  <a href="#descargas"><b>Descargas</b></a> ·
  <a href="#funciones">Funciones</a> ·
  <a href="#historial-de-cambios">Historial de cambios</a> ·
  <a href="#capturas">Capturas</a> ·
  <a href="#instalación">Instalación</a> ·
  <a href="#licencia">Licencia</a> ·
  <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="imagenes/principal.png" alt="Ventana principal de Nexo con una sesión SSH abierta">
</p>

## Qué es Nexo

Nexo reúne en una sola aplicación los terminales, los escritorios remotos y la transferencia de archivos que un administrador de sistemas usa a diario. Las sesiones se organizan en carpetas, se abren en pestañas y se pueden ver varias a la vez en pantalla dividida.

Está pensado para redes reales, con equipos de distintas épocas: además de las versiones actuales de cada protocolo, admite las antiguas para routers, switches, NAS y servidores heredados, y avisa siempre cuando una conexión no es segura.

La aplicación es nativa y ligera (núcleo en Rust), con interfaz en español e inglés y tema claro u oscuro.

## Historial de cambios

Lo más importante de cada versión. Para descargar está solo la versión actual, en [Releases](https://github.com/khainzero/nexo/releases).

### 1.0.0-beta.8.1 · 30 de diciembre de 2026

Revisión de la beta 8, con una corrección en FTP y SMB: al cerrar una pestaña que aún se está conectando, la conexión se corta siempre al momento.

### 1.0.0-beta.8 · 30 de diciembre de 2026
- **Conexión rápida**: el botón del rayo conecta sin guardar nada; la sesión se puede guardar después desde la pestaña, sin cortar la conexión.
- **Lista de sesiones nueva**: carpetas dentro de carpetas, que pueden estar vacías; las sesiones con una conexión iniciada se marcan con el color de su protocolo, y se puede filtrar por tipo, abiertas o favoritos.
- **Barra de título integrada** en los tres sistemas, con el menú ☰ y el botón «Más» en ventanas estrechas. 23 temas más para el terminal.
- **Escritorio remoto más ágil** al escribir, desplazarse y mover ventanas. Menos consumo, casi nulo con la ventana minimizada.
- Uso de un Windows remoto: funciona con más equipos e indica el motivo si no puede leerse.
- Linux: los paquetes funcionan también en Ubuntu 22.04, Debian 12 y Linux Mint 21.
- Correcciones: ratón que se quedaba pulsado en el escritorio remoto, Bloq Mayús en Mac, conexiones que seguían abiertas al cerrar la pestaña, puertos de equipos lentos en «Equipos de la red», icono repetido en el Dock al actualizar y otras.
- Limitación conocida: en RDP y VNC el portapapeles aún no se comparte con el equipo remoto. Está previsto para la próxima versión.

### 1.0.0-beta.7 · 17 de diciembre de 2026
- **Campana de avisos** junto a Ajustes: versiones nuevas, conexiones que se cortan o no se pueden abrir (con «Reintentar»), copias entre servidores terminadas, equipos nuevos en la red y discos de servidores casi llenos. Se guardan 30 días en el equipo.
- **Aviso de versión nueva al abrir Nexo**, con sus novedades; nunca se instala nada sin pulsar «Actualizar y reiniciar». La búsqueda se hace solo al arrancar y se configura únicamente en Ajustes › Actualizaciones.
- Al exportar la lista de equipos, el nombre del archivo incluye el rango de red.
- Correcciones: la portable de Windows guardada en «Archivos de programa» pide permiso para actualizarse en vez de fallar; uso de un Mac remoto; rutas de disco largas; enlaces de la licencia en tema oscuro; la barra inferior se ajusta mejor al ancho de la ventana.

### 1.0.0-beta.6 · 15 de diciembre de 2026
- **Software libre**: Nexo pasa a la licencia GPL-3.0-or-later. Cada release incluye su código fuente (`Nexo_<versión>_source.zip`) y la app muestra la licencia y las de los componentes de terceros.
- **Barra inferior** con el uso del equipo remoto (CPU, memoria, disco) y la calidad de la conexión (latencia, imágenes por segundo, tráfico) para todos los protocolos; RDP a Windows muestra el uso por WinRM con las mismas credenciales.
- **RDP y VNC en pantalla completa**: barra de botones al acercar el ratón al borde superior.
- Equipos de la red: **MAC** visible y copiable, y **exportar** la lista a JSON, CSV, TXT o PDF. Puertos de un equipo revisa todos los puertos por defecto.
- Carpetas con menú de clic derecho (renombrar, eliminar, nueva sesión dentro); contraseñas más visibles al escribir; icono de Nexo en el disco del `.dmg`.
- La versión portable de Windows se descarga y se actualiza como `.zip`.

### 1.0.0-beta.5 · 15 de diciembre de 2026
- **SSH sin red**: si se corta la conexión, la pestaña no se pierde y Nexo vuelve a conectar solo; con tmux o screen en el servidor se recupera la misma sesión. Lo tecleado sin red se descarta.
- **Copia directa entre servidores**: arrastrar archivos de un panel a otro, con cualquier combinación de SFTP, SCP, SMB, FTP y FTPS.
- **Historial del portapapeles** cifrado, desactivado de serie. No guarda lo que parezca una contraseña.
- **Linux**: paquete para Arch (`.pkg.tar.zst`); cada formato (deb, rpm, Arch, AppImage) se actualiza con su mismo formato.
- Correcciones: FTPS con dos servidores en el mismo equipo, `exit` cierra la sesión sin reconectar, arrastrar ya no selecciona texto.
- Primera versión que llega por actualización automática desde la beta 4.

### 1.0.0-beta.4 · 13 de diciembre de 2026
- **Actualizaciones automáticas**: Nexo busca versiones nuevas al abrirse y avisa desde la campana; nunca instala sin preguntar; la versión portable de Windows se actualiza en su propia carpeta.
- Escritorio remoto y VNC se reconectan solos si se pierde la conexión.
- Equipos de la red: encuentra siempre todos los equipos y sus puertos (/24 en unos 11 s); webs de routers y switches antiguos con su enlace.

### 1.0.0-beta.2 · 11 de diciembre de 2026
- **Tutorial** guiado de 10 pasos.
- Equipos de la red: resultados según se descubren, webs con protocolo y puerto, y servicios que abren «Nueva sesión» ya rellena.
- Búsqueda de equipos más rápida; RDP estable al maximizar y restaurar; peticiones de contraseña centradas.

### 1.0.0-beta.1 · 7 de diciembre de 2026
- Primera beta. Equipos de la red encuentra también equipos con cortafuegos o dormidos, con su web comprobada.
- Ventanas flotantes movibles, botones desactivados que explican el motivo e iconos nítidos en Windows.

## Funciones

### Protocolos

| Protocolo | Uso | Versiones admitidas |
| --- | --- | --- |
| **SSH** | Terminal remoto | Algoritmos actuales y heredados (SHA-1, CBC, 3DES, claves DSA y `ssh-rsa`) para equipos antiguos. Contraseña, clave o teclado interactivo. |
| **SFTP / SCP** | Transferencia de archivos sobre SSH | Reutilizan la sesión SSH abierta. SCP para servidores sin SFTP. |
| **FTP / FTPS** | Transferencia de archivos | FTPS explícito e implícito, modo pasivo y activo, TLS 1.0 a 1.3. |
| **RDP** | Escritorio remoto de Windows | NLA/TLS y seguridad RDP clásica. Recursos locales: audio, impresoras y una unidad o carpeta. |
| **VNC** | Escritorio remoto de macOS, Linux y Raspberry Pi | RFB 3.3 a 3.8, autenticación VNC, Compartir pantalla de macOS y VeNCrypt. |
| **SMB** | Carpetas compartidas de Windows, Samba y NAS | SMB 1, 2 y 3. |
| **Telnet** | Equipos de red y sistemas heredados | — |
| **Serie** | Consola por puerto serie (USB-serie, RS-232) | Velocidad, formato y control de flujo configurables. |

Cuando una conexión usa una versión insegura del protocolo, la pestaña muestra un candado abierto y explica el motivo.

### Sesiones y organización

- Carpetas y subcarpetas, favoritos, filtros y búsqueda por nombre, host, usuario o carpeta.
- Conexión rápida, sin guardar la sesión.
- Indicador de disponibilidad junto a cada sesión: verde si el host responde, rojo si no.
- Importación desde MobaXterm, PuTTY, KiTTY, mRemoteNG, SecureCRT, Remmina, archivos `.rdp`, `~/.ssh/config` y CSV (Royal TS, Termius y otros). Conserva las carpetas y nunca sobrescribe sesiones existentes.
- Copia de seguridad y exportación de sesiones, sin contraseñas.

### Terminal

- Pestañas, duplicado de pestaña y pantalla completa.
- Pantalla dividida en 2 (vertical u horizontal) o 4 paneles.
- Escritura simultánea: lo que se teclea en un terminal se replica en las sesiones elegidas.
- Comandos guardados, por sesión o para todas, que se ejecutan con un clic.
- Grabación de sesiones a archivo, manual o automática.
- Acciones al conectar: comandos que se ejecutan al abrir la sesión.
- Uso del equipo remoto (CPU, memoria y disco) y calidad de la conexión en la barra inferior, para todos los protocolos.
- Sin red: si se corta la conexión SSH, Nexo vuelve a conectar solo y, con tmux o screen en el servidor, recupera la misma sesión.
- Historial del portapapeles cifrado (desactivado de serie) para pegar en otra sesión lo copiado antes.
- Diagnóstico de conexión: comprueba resolución de nombre, ruta de red y puerto cuando algo falla.

### Archivos

- Panel de archivos de doble columna, equipo local y servidor, con arrastrar y soltar.
- El panel sigue el directorio actual del terminal.
- Copia directa entre dos servidores arrastrando de un panel a otro (SFTP, SCP, SMB, FTP y FTPS, en cualquier combinación).
- Edición remota: doble clic en un archivo para abrirlo con el editor local; al guardar, se sube al servidor.

### SSH avanzado

- Túneles: reenvío de puerto local, remoto y dinámico (SOCKS), con indicador de túneles activos.
- Servidor de salto para llegar a equipos que solo son accesibles desde una red interna.
- Claves SSH: generación (Ed25519, RSA 4096, ECDSA), importación e instalación en el servidor desde Ajustes.

### Herramientas de red

- Equipos en la red: descubrimiento de los equipos encendidos de una red y de sus servicios, con creación directa de la sesión.
- Puertos de un equipo, ping continuo con gráfica, traceroute, consultas DNS, certificados TLS, calculadora de subredes y fabricante por dirección MAC.
- Wake on LAN: encendido remoto de equipos de la red local, también desde la propia sesión.

### Credenciales y seguridad

- Las contraseñas se guardan en el llavero del sistema: Llavero de macOS, Administrador de credenciales de Windows, GNOME Keyring o KWallet. Nunca en el archivo de sesiones.
- No se guarda ninguna contraseña salvo que se marque expresamente.
- El acceso al llavero se autoriza una sola vez por inicio de Nexo.
- Ajustes › Contraseñas permite revisar y eliminar las contraseñas guardadas.
- Las huellas de los servidores SSH se registran y se avisa si cambian.

## Capturas

**Pantalla dividida con escritura simultánea en cuatro servidores**

![Cuatro sesiones SSH en pantalla dividida con escritura simultánea](imagenes/dividida.png)

**Transferencia de archivos: equipo local y servidor**

![Panel de archivos con el equipo local a la izquierda y el servidor a la derecha](imagenes/archivos.png)

**Nueva sesión: todos los protocolos en el mismo formulario**

![Formulario de nueva sesión](imagenes/nueva-sesion.png)

**Túneles y servidor de salto en la propia sesión**

![Pestaña Túneles y salto de una sesión SSH](imagenes/tuneles.png)

**Herramientas de red**

![Herramientas de red, calculadora de subredes](imagenes/red-subredes.png)

**Tema claro y comandos guardados**

![Nexo con el tema claro](imagenes/claro.png)

## Descargas

Versión actual: **1.0.0-beta.8.1**. También está en [Releases](https://github.com/khainzero/nexo/releases).

| Sistema | Archivo |
| --- | --- |
| **macOS** (Intel y Apple Silicon) | [Nexo_1.0.0-beta.8.1_universal.dmg](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo_1.0.0-beta.8.1_universal.dmg) |
| **Windows** (instalador) | [Nexo_1.0.0-beta.8.1_x64-setup.exe](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo_1.0.0-beta.8.1_x64-setup.exe) |
| **Windows** (portable, sin instalación) | [Nexo_1.0.0-beta.8.1_x64-portable.zip](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo_1.0.0-beta.8.1_x64-portable.zip) |
| **Linux** Debian, Ubuntu y derivadas | [Nexo_1.0.0-beta.8.1_amd64.deb](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo_1.0.0-beta.8.1_amd64.deb) |
| **Linux** Fedora, RHEL, openSUSE | [Nexo-1.0.0-beta.8.1-1.x86_64.rpm](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo-1.0.0-beta.8.1-1.x86_64.rpm) |
| **Linux** Arch, Manjaro, EndeavourOS | [nexo-1.0.0beta.8.1-1-x86_64.pkg.tar.zst](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/nexo-1.0.0beta.8.1-1-x86_64.pkg.tar.zst) |
| **Linux** cualquier distribución | [Nexo_1.0.0-beta.8.1_amd64.AppImage](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo_1.0.0-beta.8.1_amd64.AppImage) |
| **Código fuente** (GPL-3.0-or-later) | [Nexo_1.0.0-beta.8.1_source.zip](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.8.1/Nexo_1.0.0-beta.8.1_source.zip) |

## Requisitos

- **macOS** 13 o posterior, Intel o Apple Silicon. En macOS 11 y 12 se puede instalar, pero no está probado.
- **Windows** 10 u 11 de 64 bits. La versión portable necesita WebView2, incluido en Windows 11 y en Windows 10 actualizado; el instalador lo añade si falta.
- **Linux** de 64 bits con WebKitGTK 4.1 (Ubuntu 22.04, Debian 12, Linux Mint 21, Fedora 43 o posteriores, y Arch).

## Instalación

**macOS.** Abrir el `.dmg` y arrastrar Nexo a Aplicaciones. Esta versión no está notarizada por Apple, por lo que la primera vez macOS bloquea la apertura. Para permitirla: Ajustes del Sistema › Privacidad y seguridad › «Abrir igualmente». En macOS 15 o posterior, aceptar también el acceso a la red local cuando se solicite; sin él no es posible conectar con equipos de la red.

**Windows.** Ejecutar el instalador, o descomprimir el `.zip` portable y abrir `Nexo-portable.exe` (se actualiza en su carpeta sin cambiar de nombre). Si SmartScreen muestra un aviso: «Más información» › «Ejecutar de todos modos».

**Linux.** Instalar el paquete con el gestor de la distribución (`sudo apt install ./Nexo_*.deb` o `sudo dnf install ./Nexo-*.rpm` o `sudo pacman -U nexo-*.pkg.tar.zst`). El AppImage no necesita instalación: dar permiso de ejecución (`chmod +x Nexo_*.AppImage`) y abrirlo.

## Estado del proyecto

Nexo está en fase **beta**. Las funciones descritas están operativas y se prueban en cada versión contra servidores reales en macOS, Windows y Linux, pero puede haber errores. Las incidencias y sugerencias se pueden enviar en [Issues](https://github.com/khainzero/nexo/issues); Ayuda › Información del sistema muestra la versión exacta para incluirla.

Este repositorio publica las versiones de Nexo.

## Licencia

Nexo es software libre, publicado bajo la [GNU General Public License v3.0 o posterior](LICENSE) (`GPL-3.0-or-later`). Copyright © 2026 Khain Zero.

El código fuente de la versión publicada se adjunta como archivo `Nexo_<versión>_source.zip` en su release. Las licencias de los componentes de terceros se incluyen en la app (Ayuda › Información del sistema) y en [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
