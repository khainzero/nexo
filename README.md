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
  <a href="#capturas">Capturas</a> ·
  <a href="#instalación">Instalación</a> ·
  <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="imagenes/principal.png" alt="Ventana principal de Nexo con una sesión SSH abierta">
</p>

## Qué es Nexo

Nexo reúne en una sola aplicación los terminales, los escritorios remotos y la transferencia de archivos que un administrador de sistemas usa a diario. Las sesiones se organizan en carpetas, se abren en pestañas y se pueden ver varias a la vez en pantalla dividida.

Está pensado para redes reales, con equipos de distintas épocas: además de las versiones actuales de cada protocolo, admite las antiguas para routers, switches, NAS y servidores heredados, y avisa siempre cuando una conexión no es segura.

La aplicación es nativa y ligera (núcleo en Rust), con interfaz en español e inglés y tema claro u oscuro.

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

- Carpetas, favoritos y búsqueda por nombre, host, usuario o carpeta.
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
- Uso del servidor remoto (CPU, memoria y disco) en una franja dentro del propio terminal.
- Diagnóstico de conexión: comprueba resolución de nombre, ruta de red y puerto cuando algo falla.

### Archivos

- Panel de archivos de doble columna, equipo local y servidor, con arrastrar y soltar.
- El panel sigue el directorio actual del terminal.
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

Versión actual: **1.0.0-beta.2**. Todas las versiones están en [Releases](https://github.com/khainzero/nexo/releases).

| Sistema | Archivo |
| --- | --- |
| **macOS** (Intel y Apple Silicon) | [Nexo_1.0.0-beta.2_universal.dmg](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.2/Nexo_1.0.0-beta.2_universal.dmg) |
| **Windows** (instalador) | [Nexo_1.0.0-beta.2_x64-setup.exe](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.2/Nexo_1.0.0-beta.2_x64-setup.exe) |
| **Windows** (portable, sin instalación) | [Nexo_1.0.0-beta.2_x64-portable.exe](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.2/Nexo_1.0.0-beta.2_x64-portable.exe) |
| **Linux** Debian, Ubuntu y derivadas | [Nexo_1.0.0-beta.2_amd64.deb](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.2/Nexo_1.0.0-beta.2_amd64.deb) |
| **Linux** Fedora, RHEL, openSUSE | [Nexo-1.0.0-beta.2-1.x86_64.rpm](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.2/Nexo-1.0.0-beta.2-1.x86_64.rpm) |
| **Linux** cualquier distribución | [Nexo_1.0.0-beta.2_amd64.AppImage](https://github.com/khainzero/nexo/releases/download/v1.0.0-beta.2/Nexo_1.0.0-beta.2_amd64.AppImage) |

## Requisitos

- **macOS** 10.15 o posterior, Intel o Apple Silicon.
- **Windows** 10 u 11 de 64 bits. La versión portable necesita WebView2, incluido en Windows 11 y en Windows 10 actualizado; el instalador lo añade si falta.
- **Linux** de 64 bits con WebKitGTK 4.1 (Ubuntu 22.04, Debian 12, Fedora 38 o posteriores).

## Instalación

**macOS.** Abrir el `.dmg` y arrastrar Nexo a Aplicaciones. Esta versión no está notarizada por Apple, por lo que la primera vez macOS bloquea la apertura. Para permitirla: Ajustes del Sistema › Privacidad y seguridad › «Abrir igualmente». En macOS 15 o posterior, aceptar también el acceso a la red local cuando se solicite; sin él no es posible conectar con equipos de la red.

**Windows.** Ejecutar el instalador, o directamente el `.exe` portable. Si SmartScreen muestra un aviso: «Más información» › «Ejecutar de todos modos».

**Linux.** Instalar el paquete con el gestor de la distribución (`sudo apt install ./Nexo_*.deb` o `sudo dnf install ./Nexo-*.rpm`). El AppImage no necesita instalación: dar permiso de ejecución (`chmod +x Nexo_*.AppImage`) y abrirlo.

## Estado del proyecto

Nexo está en fase **beta**. Las funciones descritas están operativas y se prueban en cada versión contra servidores reales en macOS, Windows y Linux, pero puede haber errores. Las incidencias y sugerencias se pueden enviar en [Issues](https://github.com/khainzero/nexo/issues); Ayuda › Información del sistema muestra la versión exacta para incluirla.

Este repositorio publica las versiones de Nexo.
