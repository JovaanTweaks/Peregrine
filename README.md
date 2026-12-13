# Peregrine

Navegador rápido y liviano para Windows, hecho en Rust. Interfaz oscura, bloqueador de anuncios integrado y un modo juego que pausa el dibujado de las páginas cuando estás en otra ventana.

**Versión 0.2.3 · Early Access** (versión de pruebas: puede tener errores)

## Qué trae

Bloqueador de anuncios y rastreadores con tres intensidades. Intenta pasar desapercibido ante las páginas que detectan bloqueadores (no siempre lo logra).

Modo juego: pausa el dibujado de las páginas cuando otra ventana está delante.

Pestañas de incógnito en ventana aparte, pestañas ancladas, modo cine (sin bordes) y buscador dentro de la página.

Control de velocidad de video con atajos que podés cambiar, e imagen en imagen.

Mucha personalización: paletas, estilos predefinidos, colores propios, tipo de letra, imagen de fondo, animaciones y pantalla de inicio.

Asistente de IA que usa tu propio modelo local (LM Studio u Ollama) sin enviar nada a internet. Opcionalmente podés conectar una API en la nube; en ese caso el texto que le pidas procesar se envía a ese servicio.

Traer favoritos y extensiones desde Brave, Chrome y Edge.

## Descargar

En la sección **Releases** de este repositorio, bajá Peregrine-0.2.3.exe (1.6 MB) o el instalador Peregrine-Setup.exe.

Necesita Windows 10 u 11 con Microsoft Edge WebView2 Runtime (ya viene con Windows 11 y con Edge).

SHA-256 del archivo, para comprobar que no se alteró:

8deaf12bd6fb96e1a5bf1146edb91b2df46fde47b897e4e5d459643790c83f23

## Qué hace y qué no (en serio)

Usa el motor de Microsoft Edge (WebView2). Eso significa que las actualizaciones de seguridad del motor llegan por Windows, no por Peregrine, y que el consumo de memoria es parecido al de otros navegadores con ese motor: no prometemos que sea el más liviano, y conviene medirlo en tu equipo.

No promete ser más seguro ni más privado que otros navegadores. Lo que sí hace: bloquea parte de los anuncios y rastreadores (no todos), limpia parámetros de seguimiento de los enlaces, no guarda historial en las ventanas de incógnito y guarda la clave de la API en la nube cifrada con la protección de Windows.

Las actualizaciones automáticas se verifican con un código SHA-256 publicado en GitHub; el programa todavía no está firmado digitalmente.

Es una versión de pruebas (Early Access): puede tener errores. No lo uses como único navegador para cosas críticas como la banca hasta que lo hayas probado a tu gusto.

## Aviso

El programa **no está firmado digitalmente**, así que Windows SmartScreen o tu antivirus pueden mostrar una advertencia la primera vez. Si te preocupa, comprobá el SHA-256 de arriba.

## Licencia

Todos los derechos reservados. El código fuente no es público. Ver LICENCIA.txt y AVISOS_TERCEROS.txt.
