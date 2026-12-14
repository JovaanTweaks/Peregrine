# Peregrine

[English](README.en.md)

Navegador rápido y liviano para Windows, hecho en Rust. Interfaz oscura, bloqueador de anuncios integrado y un modo juego que pausa el dibujado de las páginas cuando estás en otra ventana.

**Versión 0.2.19 · Early Access** (versión de pruebas: puede tener errores)

## Qué trae
- Bloqueador de anuncios y rastreadores con tres intensidades. Intenta pasar desapercibido ante las páginas que detectan bloqueadores (no siempre lo logra).
- El bloqueador usa listas públicas (EasyList y otras), que Peregrine baja de sus autores y renueva cada pocos días.
- Apenas cambiás de pestaña, la anterior se congela: deja de gastar procesador y sigue donde estaba cuando volvés.
- Música: buscá canciones de YouTube, armá listas y seguí escuchando mientras navegás. Con «Tu uso» ves tus estadísticas (guardadas solo en tu PC) y podés importar tu historial de Spotify desde el archivo que te da Spotify.
- Extensiones desde la Chrome Web Store (muchas funcionan; las que dependen de funciones propias de Chrome pueden fallar).
- Página de inicio con tarjetas para elegir y ordenar.
- Resolución automática: si jugás con una resolución estirada, la sube al navegar y te devuelve la tuya al volver al juego (apagado de fábrica).
- Tutorial completo dentro del navegador, que se puede saltar.
- Presencia en Discord (apagada de fábrica): muestra en tu perfil qué estás viendo o escuchando, con el título y los minutos. Necesita Discord de escritorio y el Client ID de una aplicación tuya. No se muestra en incógnito.
- Registrador de reproducciones (apagado de fábrica): un icono en la bandeja anota lo que suena en Windows (Spotify, navegadores, reproductores) y lo muestra en Música, «Tu uso». Se guarda solo en tu PC.
- Modo juego: pausa el dibujado de las páginas cuando otra ventana está delante.
- Ventana de incógnito sin tu foto, nombre ni favoritos (las extensiones ahí son opcionales), pestañas ancladas, modo cine (sin bordes) y buscador dentro de la página.
- Accesos directos en el inicio: elegís entre sitios populares o agregás los tuyos, con su logo o una foto propia.
- Pantalla dividida: dos páginas a la vez en la misma ventana.
- Espacios: cada uno con sus pestañas y sus propias cuentas (por ejemplo, dos Gmail al mismo tiempo).
- Modo lectura y lectura en voz alta con las voces instaladas en Windows.
- Permisos por sitio: elegís qué página puede usar la cámara, el micrófono, la ubicación o las notificaciones.
- Atajos de teclado que podés cambiar.
- En español y en inglés.
- Al abrirlo, vuelven las pestañas que tenías.
- Grupos de pestañas con nombre y color, y pestañas arriba o al costado.
- Captura de la parte visible o de la página entera.
- Panel de rendimiento: cuánta memoria y procesador usa cada pestaña, con un botón para liberarla.
- Control de velocidad de video con atajos que podés cambiar, e imagen en imagen.
- Asistente de IA con tu propio modelo local (LM Studio u Ollama): así, lo que le escribís no sale de tu PC. También podés configurar una API en la nube con tu clave; en ese caso lo que le escribas va a ese proveedor.
- Traer favoritos y extensiones desde Brave, Chrome y Edge.

## Descargar
En la sección **Releases** de este repositorio, bajá `Peregrine-0.2.19.exe` (2.2 MB).

Necesita Windows 10 u 11 con Microsoft Edge WebView2 Runtime (ya viene con Windows 11 y con Edge).

SHA-256 del archivo, para comprobar que no se alteró:

```
f9caf2a2c7b64001e859aa065a817e2bc1592c95856a47b68319ed41daee77ff
```

## Qué hace y qué no (en serio)

Usa el motor de Microsoft Edge (WebView2). Eso significa que las actualizaciones de seguridad del motor llegan por Windows, no por Peregrine, y que el consumo de memoria es parecido al de otros navegadores con ese motor: no prometemos que sea el más liviano, y conviene medirlo en tu equipo.

No promete ser "más seguro" ni "más privado" que otros navegadores. Lo que sí hace: bloquea parte de los anuncios y rastreadores (no todos), limpia parámetros de seguimiento de los enlaces, no guarda historial en las ventanas de incógnito y guarda la clave de la API en la nube cifrada con la protección de Windows.

Las actualizaciones automáticas se verifican con un código SHA-256 publicado en GitHub; el programa todavía no está firmado digitalmente.

Es una versión de pruebas (Early Access): puede tener errores. No lo uses como único navegador para cosas críticas como la banca hasta que lo hayas probado a tu gusto.

## Privacidad: qué conexiones hace y cómo comprobarlo

No te pedimos que nos creas: te damos cómo verificarlo.

Peregrine no tiene servidor propio. No hay cuenta en la nube, ni telemetría propia, ni nada que reciba tus contraseñas, tu historial o tus favoritos. Todo se guarda en tu PC, en la carpeta `%APPDATA%\Peregrine`.

Conexiones que hace el programa por sí mismo:

| A dónde | Para qué | Cuándo |
|---|---|---|
| `api.github.com`, `github.com` | Buscar y bajar actualizaciones | Al abrir y cada 10 minutos |
| `suggestqueries.google.com` | Sugerencias de búsqueda | Al escribir en la barra o en el buscador del inicio, también en incógnito (se apaga en Configuración, Privacidad) |
| `easylist.to`, `easylist-downloads.adblockplus.org` | Bajar las listas del bloqueador | Solo con el bloqueador activado, cada pocos días |
| `youtube.com`, `i.ytimg.com` | Buscar y reproducir canciones | Solo si usás Música |
| `clients2.google.com` | Bajar una extensión | Solo cuando agregás una de la Chrome Web Store |
| Los sitios que tenés abiertos, en favoritos o en los accesos del inicio | Pedir su logo | Al mostrar sus pestañas o accesos (los sitios más conocidos ya traen el logo incluido) |
| `open-meteo.com` | El clima de la página de inicio | Solo si elegís una ciudad |
| `ipwho.is` | Adivinar tu ciudad por la IP | Solo si tocás «Detectar mi ubicación» y lo permitís |
| La API de IA que configures | El asistente | Solo si la configurás |

Además, el motor de Edge en el que se apoya puede conectarse a Microsoft por su cuenta, como cualquier navegador basado en él. Y las páginas que abrís, claro, hacen sus propias conexiones.

Cómo comprobarlo vos mismo:
- Abrí el Monitor de recursos de Windows, pestaña Red, y mirá a qué direcciones se conecta Peregrine mientras lo usás.
- O bloquealo en el firewall de Windows y comprobá que las páginas siguen cargando solo con lo que vos abrís.
- Comprobá el SHA-256 de lo que descargaste. En PowerShell, en la carpeta de la descarga: `Get-FileHash .\Peregrine-0.2.19.exe`
- Subilo a un analizador independiente, como VirusTotal, antes de abrirlo. Al ser un programa nuevo y sin firma, algún antivirus puede marcarlo por precaución.
- Probalo primero en Windows Sandbox o en una máquina virtual, si no querés confiar de entrada.

Lo que medimos nosotros, con una versión anterior: con la página de inicio abierta, durante 40 segundos, solo hubo dos destinos HTTPS (un rango de Cloudflare y un rango de Microsoft), sin contar las actualizaciones.

## Lo que hoy no podés comprobar

- **El código fuente no es público.** Nadie de afuera puede revisar qué hace por dentro ni recompilarlo para comparar. Las pruebas de arriba muestran cómo se comporta, no reemplazan una auditoría.
- **El programa no está firmado digitalmente.** Windows SmartScreen o tu antivirus pueden avisarte la primera vez.
- **El SHA-256 tiene un límite.** Sirve para saber que la descarga llegó igual a como se publicó en GitHub. No demuestra quién la hizo ni que sea segura, porque el código y el archivo están en el mismo lugar.

Si alguna de estas cosas es importante para vos, es una razón válida para esperar.

## Licencia
Todos los derechos reservados. El código fuente no es público. Ver `LICENCIA.txt` y `AVISOS_TERCEROS.txt`.
