# JARVIS

### Asistente personal de voz con IA para Windows, macOS y Linux

[![Descargar](https://img.shields.io/github/v/release/pablo29855/Jarvis-releases?label=descargar&style=for-the-badge)](https://github.com/pablo29855/Jarvis-releases/releases/latest)
[![Licencia](https://img.shields.io/badge/licencia-CC%20BY--NC%204.0-lightgrey?style=for-the-badge)](https://creativecommons.org/licenses/by-nc/4.0/)

JARVIS es un asistente que se maneja con la voz o con el teclado. Abre aplicaciones, busca en la web, lee tu correo, trabaja con archivos y resuelve tareas de varios pasos en segundo plano, contándote en todo momento qué está haciendo.

![Ventana principal de JARVIS, tema oscuro](docs/screenshots/main-dark.png)

---

---

## Descargar

Los instaladores traen todo lo necesario: Python, las librerías y el modelo de la palabra de activación. Las páginas web se abren en tu navegador predeterminado.

| Sistema | Archivo | Instalación |
|---|---|---|
| **Windows 10/11** (64 bits) | [Jarvis-Setup.exe](https://github.com/pablo29855/Jarvis-releases/releases/latest/download/Jarvis-Setup.exe) | [Guía para Windows](#windows) |
| **macOS** (Apple Silicon) | [Jarvis.dmg](https://github.com/pablo29855/Jarvis-releases/releases/latest/download/Jarvis.dmg) | [Guía para macOS](#macos) |
| **Linux** (x64) | [Jarvis-linux.tar.gz](https://github.com/pablo29855/Jarvis-releases/releases/latest/download/Jarvis-linux.tar.gz) | [Guía para Linux](#linux) |

Cada versión publica los instaladores que se lograron compilar. Si un enlace no funciona, revisa la lista de archivos en [Releases](https://github.com/pablo29855/Jarvis-releases/releases).

Los instaladores no están firmados, así que Windows y macOS muestran un aviso la primera vez. La [guía de instalación](#windows) explica cómo continuar, cómo actualizar y cómo resolver los problemas más comunes.

---

## Qué hace

- **Conversación por voz en tiempo real.** Te responde en el idioma en que le hablas. También puedes escribirle, incluso mientras está hablando.
- **Palabra de activación sin internet.** Di "Jarvis" para despertarlo. La detección corre en tu equipo con [Vosk](https://alphacephei.com/vosk/): el audio no sale mientras está en espera. Después de responder sigue escuchando 8 segundos, así puedes seguir la charla sin repetir "Jarvis".
- **Atajo para hablar.** Pulsa **Alt+J** en cualquier aplicación y te escucha sin decir "Jarvis". Si estaba silenciado, escucha esa orden y vuelve a silenciarse. Un tono corto avisa que empezó a escuchar (hay cuatro para escoger, o se apaga). El atajo se cambia en *Ajustes > Audio y voz*.
- **Sabe dónde estás.** Toma la ubicación del PC (o la ciudad que le dijiste, o tu conexión) para el clima y lo cercano, y solo pregunta si no la consigue.
- **Varios motores de IA.** Gemini Live (por defecto), Claude (API o suscripción), OpenAI, OpenRouter, Groq, DeepSeek u Ollama en local.
- **Control del equipo.** Abre aplicaciones y maneja ventanas, archivos, volumen, brillo, teclado y ratón.
- **Tareas autónomas.** Un agente ReAct resuelve tareas de varios pasos en segundo plano: decide cada paso viendo el resultado del anterior y corrige el rumbo si algo falla. El panel OPERACIONES muestra cada tarea y el paso en que va.
- **Habilidades aprendidas.** Si no tiene una herramienta para algo, escribe un script, lo prueba y lo guarda solo si funciona. Antes de una acción de riesgo pide confirmación.
- **Visión y archivos.** Analiza tu pantalla, la cámara y los archivos que arrastras a la ventana (PDF, Word, Excel, código, imágenes).
- **Correo.** Lee, busca, redacta y responde en Outlook / Microsoft 365, Gmail, Yahoo, iCloud o IMAP. Añades tus cuentas en *Ajustes > Conexiones* y pruebas la conexión ahí mismo. Solo envía cuando le dices que sí.
- **Mensajes y música.** Telegram, WhatsApp, YouTube y Apple Music.
- **JARVIS en Telegram.** Escríbele o mándale notas de voz a tu bot desde el móvil: lo hace en tu PC en silencio, con la misma memoria y conversación, y te responde por texto o con una nota de voz. Ver [Telegram](#telegram).
- **Luces Bluetooth.** Controla el controlador LED SP621E (BanlanX). Solo confirma un cambio cuando el controlador responde.
- **Emociones y personalidad.** Tiene un ánimo que cambia con lo que pasa (le agradeces, bromeas, algo falla o sale bien) y vuelve poco a poco a su forma de ser; pregúntale cómo se siente y te dice por qué. Su personalidad son ocho rasgos (humor, ironía, calidez, energía, formalidad, detalle, curiosidad y franqueza) que ajustas en *Ajustes > Inteligencia* o pidiéndoselo ("sé más formal", "menos sarcasmo"), y que se adaptan poco a poco a ti después de cada charla.
- **Memoria.** Recuerda tus preferencias y lo que vivieron juntos entre conversaciones, y no te repite historias.
- **JARVIS ID (opcional).** Inicia sesión con Google para sincronizar tu memoria entre tus equipos. Las claves de API y las contraseñas nunca se sincronizan.
- **Mini-orbe.** Al minimizar JARVIS queda un orbe flotante en una esquina de la pantalla. Cambia de color según escucha, piensa o habla. Con un clic abres un chat pequeño a su lado, y con doble clic la ventana completa. Arrástralo a un borde y se guarda como pestaña. **Ctrl+Alt+J** lo muestra u oculta. Se esconde solo cuando juegas o ves algo a pantalla completa.
- **Modo ambiente.** Con **F11** JARVIS ocupa toda la pantalla con el reactor, el reloj, la fecha, el clima, las tareas en curso y lo que dice. Sal con Esc, F11 o doble clic.
- **Hazlo tuyo.** Tema claro, oscuro o igual que Windows, cinco estilos de color o los tuyos propios, transparencia, brillo, rejilla y esquinas. Todo se ve al instante. Puedes exportar tu tema e importarlo en otro equipo.
- **Tu voz.** Elige voz, velocidad y volumen. Todos los ajustes se aplican al guardar, sin reiniciar.
- **Sabe lo que puede hacer.** Comprueba qué herramientas funcionan en tu equipo antes de prometer algo.
- **Recorrido de bienvenida.** La primera vez te muestra cada parte de la ventana y de los ajustes, paso a paso. Puedes omitirlo y volver a verlo en *Ajustes > Acerca de*.

---

## Ajustes

El botón de ajustes (arriba a la derecha) o **Ctrl+,** abre los ajustes a pantalla completa. La primera vez se abren solos en *Inteligencia*. El buscador de arriba (**Ctrl+F**) encuentra cualquier ajuste. Tienen siete secciones:

| Sección | Qué contiene |
|---|---|
| **General** | Mini-orbe, ventana e inicio automático con el sistema. |
| **Personalización** | Tema, estilos de color, colores propios y efectos (transparencia, brillo, rejilla y esquinas), con vista previa. |
| **Audio y voz** | Micrófono, altavoz, la voz de JARVIS, las voces de quienes le hablan, el atajo para hablar (Alt+J) y el sonido al escuchar. |
| **Inteligencia** | Motor de IA, modelo, esfuerzo, motor de respaldo y personalidad y emociones. |
| **Conexiones** | Todas las claves de API, tus cuentas de correo y Telegram. |
| **Cuenta** | JARVIS ID: inicio de sesión, sincronización de memoria y tus equipos. |
| **Acerca de** | Versión, buscar actualizaciones, el recorrido guiado y créditos. |

Los colores y el tema se ven al momento. **GUARDAR CAMBIOS** guarda y aplica el resto sin reiniciar JARVIS; **Descartar** deshace lo que no guardaste.

| General | Personalización | Inteligencia |
|---|---|---|
| ![Sección General](docs/screenshots/settings-general.png) | ![Sección Personalización](docs/screenshots/settings-look.png) | ![Sección Inteligencia](docs/screenshots/settings-ai.png) |

| Mini-orbe con su chat | Modo ambiente (F11) |
|---|---|
| ![Mini-orbe y su chat](docs/screenshots/mini-orb.png) | ![Modo ambiente](docs/screenshots/ambient.png) |

### Motores y claves

| Motor | Qué necesitas |
|---|---|
| **Gemini Live** (por defecto) | Una clave gratuita de [Google AI Studio](https://aistudio.google.com/apikey). Voz nativa. |
| **Claude (suscripción)** | Tu cuenta de Claude Pro o Max. Inicia sesión con *INICIAR SESIÓN CON CLAUDE*. |
| **Claude, OpenAI, Groq, DeepSeek, OpenRouter** | La clave de API del servicio. |
| **Ollama** | [Ollama](https://ollama.com) en tu equipo. Sin claves. |

Con un motor distinto de Gemini Live, la voz se reconoce con OpenAI `gpt-4o-mini-transcribe` (si pusiste una clave de OpenAI) o con Google STT gratuito, y se habla con la voz de Gemini o con Edge TTS. Visión, búsqueda web y memoria usan las claves de Gemini y OpenRouter.

Las claves se guardan solo en tu equipo, en `config/api_keys.json`.

<details>
<summary><b>Configurar correo</b></summary>

En *Ajustes > Conexiones > Correo* eliges el tipo de cuenta, escribes los datos, pulsas **Probar conexión** y **AÑADIR**. También puedes añadirlas a mano en `config/api_keys.json`:

```json
"email_accounts": [
  {"name": "trabajo", "type": "graph", "client_id": "<id de la app en Entra ID>", "tenant": "organizations"},
  {"name": "personal", "type": "imap", "address": "yo@gmail.com", "password": "<contraseña de aplicación>"}
]
```

- `graph`: Microsoft 365 u Outlook.com (usa `"tenant": "consumers"` para cuentas personales). Registra una app de cliente público en Entra ID con los permisos delegados `Mail.ReadWrite` y `Mail.Send`. La primera vez muestra un código para microsoft.com/devicelogin.
- `imap`: Gmail, Yahoo, iCloud o cualquier servidor con `imap`, `smtp` y `smtp_port`. Gmail necesita una contraseña de aplicación.

Detalles en `actions/email_client.py`.
</details>

<details>
<summary><b>Palabra de activación</b></summary>

En `config/api_keys.json`:

```json
"wake_word": "auto"
```

- `auto`: se activa si Vosk y el modelo están instalados (los instaladores los incluyen).
- `true`: siempre activa.
- `false`: escucha todo el tiempo, sin palabra de activación.

El botón del micrófono (o **F4**) silencia el micrófono. También puedes pedírselo a JARVIS.
</details>

![Ventana principal de JARVIS, tema claro](docs/screenshots/main-light.png)

---

## Windows

### Requisitos previos

- Windows 10 u 11 de 64 bits.
- Unos 2 GB libres.
- Micrófono y altavoces (opcional: también se puede escribir).
- No hace falta instalar Python. Para instalarlo para todos los usuarios (en Archivos de programa) Windows pide permiso de administrador; solo para ti, no.

### Pasos

1. Descarga [Jarvis-Setup.exe](https://github.com/pablo29855/Jarvis-releases/releases/latest/download/Jarvis-Setup.exe).
2. Haz doble clic en el archivo.
3. Si aparece **"Windows protegió su PC"** (SmartScreen), pulsa **Más información** y luego **Ejecutar de todas formas**. Sale porque el instalador no está firmado.
4. Elige **Instalar para todos los usuarios** (recomendado) o **Instalar solo para mí**.
5. Sigue el asistente: puedes cambiar la carpeta con **Examinar** y marcar **Crear un acceso directo en el escritorio**.
6. Al final, deja marcado **Abrir JARVIS ahora** y pulsa **Finalizar**. La primera vez te guía con un recorrido corto.

Por defecto JARVIS va a `C:\Program Files\JARVIS` (para todos) o a `%LOCALAPPDATA%\Programs\JARVIS` (solo para ti). Si ya tenías una versión instalada en otra carpeta, la primera vez que abras la nueva trae tus claves y tu memoria. En Archivos de programa solo quien lo instaló puede escribir en su carpeta (claves, memoria, registro): si otra persona de este PC quiere usar JARVIS con lo suyo, que lo instale **solo para ella**.

### Cómo abrirlo

- Menú Inicio: busca **JARVIS**.
- O el acceso directo del escritorio, si lo creaste.
- Para que arranque al iniciar sesión: Ajustes > General > **Iniciar con Windows**.

### Actualizar

Desde la 2.9.1, JARVIS se actualiza solo: al arrancar, una vez al día o cuando pulsas **Buscar actualizaciones**, avisa que se va a actualizar, descarga la versión nueva, se cierra, la instala mostrando el progreso y vuelve a abrirse. Borra los archivos que la versión nueva ya no usa y el instalador descargado. Conserva tus claves y tu memoria. Antes de usar una versión nueva por primera vez, JARVIS hace una copia de seguridad de tus datos en la carpeta `backups`. Para que solo avise sin instalar, pon `"auto_update": false` en `config/api_keys.json`.

Con versiones anteriores a la 2.9.1, descarga el instalador nuevo y ejecútalo.

### Desinstalar

Configuración de Windows > Aplicaciones > **JARVIS** > Desinstalar. El desinstalador pregunta si también quieres borrar tus datos (claves, memoria y copias de seguridad). Si no marcas la casilla, se conservan.

### Problemas frecuentes

| Problema | Solución |
|---|---|
| No aparece "Ejecutar de todas formas" | Pulsa primero **Más información**. Si tu antivirus bloquea el archivo, revisa su cuarentena y permite `Jarvis-Setup.exe`. |
| JARVIS no te oye | Configuración de Windows > Privacidad y seguridad > **Micrófono**: activa el acceso para aplicaciones de escritorio. Revisa también el micrófono elegido en Ajustes > Audio y voz. |
| Se abre y se cierra | Abre `app\jarvis.log`, dentro de la carpeta donde instalaste JARVIS, con el Bloc de notas. La última línea suele decir qué falló. |
| Dice que falta una clave | Ajustes > Conexiones > Claves de API: pon la clave del motor elegido. |

---

## macOS

### Requisitos previos

- Mac con chip Apple (M1 o posterior). El instalador se compila para Apple Silicon; en Mac con Intel no se ha comprobado.
- Unos 2 GB libres.
- Micrófono (opcional: también se puede escribir).

### Pasos

1. Descarga [Jarvis.dmg](https://github.com/pablo29855/Jarvis-releases/releases/latest/download/Jarvis.dmg).
2. Abre el `.dmg` y arrastra **JARVIS** a la carpeta **Aplicaciones**.
3. La primera vez, macOS lo bloquea porque la app no está firmada:
   - Abre **Aplicaciones**, haz clic derecho sobre **JARVIS** y elige **Abrir**. Confirma con **Abrir**.
   - Si no aparece esa opción, ve a **Ajustes del Sistema > Privacidad y seguridad**, baja hasta el aviso sobre JARVIS y pulsa **Abrir igualmente**.
4. Cuando macOS pregunte por el **micrófono**, pulsa **Permitir**.

### Cómo abrirlo

- Desde **Aplicaciones** o con Spotlight (Cmd + Espacio, escribe "JARVIS").
- Para que arranque al iniciar sesión: Ajustes > General > **Iniciar al iniciar sesión**.

Tus claves, tu memoria y el registro se guardan en `~/Library/Application Support/Jarvis`.

### Actualizar

Desde la 2.9.1, JARVIS se actualiza solo, igual que en [Windows](#actualizar). Con versiones anteriores, descarga el `.dmg` nuevo y arrastra JARVIS a Aplicaciones otra vez, reemplazando la anterior. Tus datos en `Application Support` se conservan.

### Desinstalar

Arrastra **JARVIS** desde Aplicaciones a la Papelera. Para borrar también tus datos, elimina la carpeta `~/Library/Application Support/Jarvis` (en Finder: menú Ir > Ir a la carpeta).

### Problemas frecuentes

| Problema | Solución |
|---|---|
| "No se puede abrir porque es de un desarrollador no identificado" | Sigue el paso 3. |
| JARVIS no te oye | Ajustes del Sistema > Privacidad y seguridad > **Micrófono**: activa JARVIS. |
| No puede mover el ratón, escribir o ver la pantalla | Ajustes del Sistema > Privacidad y seguridad: añade JARVIS en **Accesibilidad** y en **Grabación de pantalla**. Luego ciérralo y vuelve a abrirlo. |
| Se abre y se cierra | Abre `~/Library/Application Support/Jarvis/jarvis.log` con TextEdit. La última línea suele decir qué falló. |

---

## Linux

### Requisitos previos

- Distribución de 64 bits (x64) reciente con escritorio gráfico. El paquete se compila en Ubuntu; otras distribuciones con una versión de glibc igual o más nueva deberían funcionar, pero no se han comprobado.
- Unos 2 GB libres.
- Dos librerías del sistema. En Ubuntu o Debian, abre una terminal y ejecuta:

```bash
sudo apt install libportaudio2 libxcb-cursor0
```

- Opcional: `wmctrl` o `xdotool` para que JARVIS pueda enfocar y mover ventanas, y BlueZ (Bluetooth) para las luces LED.

```bash
sudo apt install wmctrl xdotool
```

### Pasos

1. Descarga [Jarvis-linux.tar.gz](https://github.com/pablo29855/Jarvis-releases/releases/latest/download/Jarvis-linux.tar.gz).
2. Abre una terminal en la carpeta de descargas y descomprime el archivo:

```bash
tar -xzf Jarvis-linux.tar.gz
```

3. Ejecuta el instalador (no necesita `sudo`):

```bash
./Jarvis/install.sh
```

JARVIS se copia en `~/.local/share/jarvis` y aparece en el menú de aplicaciones. Después puedes borrar el `.tar.gz` y la carpeta `Jarvis` descomprimida.

### Cómo abrirlo

- Desde el menú de aplicaciones: busca **JARVIS**.
- Para que arranque al iniciar sesión: Ajustes > General > **Iniciar al iniciar sesión**.

### Actualizar

Desde la 2.9.1, JARVIS se actualiza solo, igual que en [Windows](#actualizar). Con versiones anteriores, descarga el `.tar.gz` nuevo y repite los pasos 2 y 3. Tus claves y tu memoria se conservan.

### Desinstalar

```bash
rm -rf ~/.local/share/jarvis ~/.local/share/applications/jarvis.desktop
```

Esto borra también tus claves y tu memoria.

### Problemas frecuentes

| Problema | Solución |
|---|---|
| No aparece en el menú | Cierra sesión y vuelve a entrar. |
| Se abre y se cierra | Lee `~/.local/share/jarvis/app/jarvis.log`. Si menciona `PortAudio` o `xcb`, instala las librerías de los requisitos previos. |
| Ver los errores en directo | `cd ~/.local/share/jarvis/app && ../python/bin/python3 main.py` |
| No controla el ratón ni el teclado | En sesiones Wayland, el control de teclado y ratón solo llega a ventanas X11/XWayland. Elige una sesión "Xorg" en la pantalla de inicio de sesión. |
| No enfoca ventanas | Instala `wmctrl` o `xdotool`. |

---

## Después de instalar

1. La primera vez se abren los ajustes en **Inteligencia**. Elige el motor:
   - **Gemini Live** (recomendado para empezar): crea una clave gratuita en [Google AI Studio](https://aistudio.google.com/apikey) y pégala en **Conexiones > Claves de API**.
   - **Claude (suscripción)**: pulsa **INICIAR SESIÓN CON CLAUDE** e inicia sesión con tu cuenta Pro o Max.
   - Otros motores: pega la clave del servicio en **Conexiones > Claves de API**. Ollama no necesita clave.
2. En **Audio y voz** elige el micrófono, el altavoz y la voz. En **Personalización**, el tema y los colores.
3. Pulsa **EMPEZAR**.
4. Di "Jarvis" y habla, o escribe en la barra de órdenes.

**JARVIS ID** (Ajustes > Cuenta) es opcional. Sirve para sincronizar tu memoria entre equipos; JARVIS funciona igual sin iniciar sesión. En macOS y Linux la sesión no se guarda: hay que iniciarla de nuevo cada vez que abres JARVIS.

Tus claves se guardan solo en tu equipo y nunca se sincronizan.

---

## Telegram

Opcional. Conecta JARVIS con Telegram para usarlo desde el móvil. Todo se hace en Ajustes > **Conexiones** > Telegram.

### Bot: habla con JARVIS desde el móvil

1. En Telegram, abre **@BotFather**, envíale `/newbot` y sigue los pasos. Al final te da un **token** (algo como `123456789:AA...`).
2. En Ajustes > Conexiones > Telegram, pega el token en **Token del bot**.
3. En Telegram, abre tu bot nuevo y envíale `/start`.
4. Pulsa **Probar conexión**. JARVIS se enlaza con tu chat y te envía un mensaje de prueba.
5. Pulsa **GUARDAR CAMBIOS**. Listo.

Desde entonces:

- Lo que le escribas al bot se hace en tu PC, con la misma memoria y la misma conversación que en el ordenador.
- En el PC no habla ni comenta nada: el registro solo muestra el mensaje que llegó de Telegram y si se respondió.
- Habla en el PC solo si se lo pides, por ejemplo: «di en voz alta en el PC que la cena está lista».
- Puedes mandarle **notas de voz**: las entiende y te contesta también con una nota de voz. Si escribes «respóndeme con un audio», te contesta con audio.
- Si una tarea tarda, te avisa por Telegram cuando termina.
- Solo obedece a tu chat. Los mensajes de otras personas se ignoran.
- Si JARVIS estaba cerrado cuando escribiste, no ejecuta los mensajes de hace más de 5 minutos: te avisa para que los reenvíes.

Para entender notas de voz hace falta la clave de Gemini o la de OpenAI en Conexiones > Claves de API. Para pausar el bot sin borrar nada, desactiva **Bot de JARVIS**.

### Enviar mensajes como tú

Opcional. Permite pedirle «dile a Ana por Telegram que llego tarde» y que el mensaje salga desde tu cuenta.

1. Entra en [my.telegram.org](https://my.telegram.org) con tu teléfono y abre **API development tools**.
2. Crea una app (el nombre da igual) y copia **api_id** y **api_hash** en Ajustes > Conexiones > Telegram.
3. Escribe tu teléfono con prefijo (por ejemplo `+34 600 000 000`) y pulsa **ENVIAR CÓDIGO**.
4. Escribe el código que te llega a la app de Telegram. Si tu cuenta tiene verificación en dos pasos, escribe también esa contraseña.
5. Pulsa **INICIAR SESIÓN** y luego **GUARDAR**.

La sesión se guarda solo en tu equipo (`config/telegram.session`). Ni el código ni la contraseña se guardan.

---

## Requisitos

| | |
|---|---|
| **Sistema** | Windows 10/11 de 64 bits, macOS en Apple Silicon o Linux x64 |
| **Micrófono** | Para hablarle. Por texto funciona sin él. |
| **Claves** | Al menos una: Gemini (gratuita) o la del motor que elijas |
| **Espacio** | Unos 2 GB instalado |
| **Internet** | Necesario para los motores en la nube. Ollama funciona en local. |
| **Bluetooth** | Opcional, para las luces LED (Bluetooth LE) |

---

## Créditos

Desarrollado por **[Pablo Romero](https://github.com/pablo29855)**. Parte de [MARK XXXIX-OR](https://github.com/FatihMakes/Mark-XXXIX-OR) de FatihMakes, bajo la misma licencia.

El protocolo de las luces SP621E proviene de [UniLED](https://github.com/monty68/uniled) (MIT).

---

## Licencia

Uso personal y no comercial. Se distribuye bajo **[Creative Commons BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)**: puedes compartirlo y modificarlo dando crédito, pero no usarlo con fines comerciales.
