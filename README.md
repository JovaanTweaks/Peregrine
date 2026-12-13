# Peregrine

Navegador rápido y liviano para Windows, hecho en Rust. Interfaz oscura, bloqueador de anuncios integrado y un modo juego que pausa el dibujado de las páginas cuando estás en otra ventana.

**Versión 0.2.4 · Early Access** (versión de pruebas: puede tener errores)

## Qué trae
- Bloqueador de anuncios y rastreadores con tres intensidades. Intenta pasar desapercibido ante las páginas que detectan bloqueadores (no siempre lo logra).
- Modo juego: pausa el dibujado de las páginas cuando otra ventana está delante.
- Pestañas de incógnito, pestañas ancladas, modo cine (sin bordes) y buscador dentro de la página.
- Control de velocidad de video con atajos que podés cambiar, e imagen en imagen.
- Asistente de IA que usa tu propio modelo local (LM Studio u Ollama). No envía nada a internet.
- Traer favoritos y extensiones desde Brave, Chrome y Edge.

## Descargar
En la sección **Releases** de este repositorio, bajá `Peregrine-0.2.4.exe` (1.6M).

Necesita Windows 10 u 11 con Microsoft Edge WebView2 Runtime (ya viene con Windows 11 y con Edge).

SHA-256 del archivo, para comprobar que no se alteró:

```
8328dc00bf0734f752e00cd86b6bb67721f47544095eedca5f0abb0a5b60382f
```

## Qué hace y qué no (en serio)

Usa el motor de Microsoft Edge (WebView2). Eso significa que las actualizaciones de seguridad del motor llegan por Windows, no por Peregrine, y que el consumo de memoria es parecido al de otros navegadores con ese motor: no prometemos que sea el más liviano, y conviene medirlo en tu equipo.

No promete ser "más seguro" ni "más privado" que otros navegadores. Lo que sí hace: bloquea parte de los anuncios y rastreadores (no todos), limpia parámetros de seguimiento de los enlaces, no guarda historial en las ventanas de incógnito y guarda la clave de la API en la nube cifrada con la protección de Windows.

Las actualizaciones automáticas se verifican con un código SHA-256 publicado en GitHub; el programa todavía no está firmado digitalmente.

Es una versión de pruebas (Early Access): puede tener errores. No lo uses como único navegador para cosas críticas como la banca hasta que lo hayas probado a tu gusto.

## Privacidad: qué conexiones hace y cómo comprobarlo

No te pedimos que nos creas: te damos cómo verificarlo.

Peregrine no tiene servidor propio. No hay cuenta en la nube, ni telemetría propia, ni nada que reciba tus contraseñas, tu historial o tus favoritos. Todo se guarda en tu PC, en la carpeta `%APPDATA%\Peregrine`.

Las únicas conexiones que hace el programa por sí mismo son: GitHub, para buscar actualizaciones; Google, para las sugerencias de búsqueda al escribir en la barra (se apaga en Configuración, Privacidad); y tu propia API de IA, solo si tú la configuras. Además, el motor de Edge en el que se apoya puede conectarse a Microsoft, como cualquier navegador basado en él.

Cómo comprobarlo vos mismo:
- Abrí el Monitor de recursos de Windows, pestaña Red, y mirá a qué direcciones se conecta Peregrine mientras lo usás.
- O bloquealo en el firewall de Windows y comprobá que las páginas siguen cargando solo con lo que vos abrís.
- Comprobá el SHA-256 de lo que descargás contra el de esta página.

Lo que medimos nosotros: con la página de inicio abierta, durante 40 segundos, solo hubo dos destinos HTTPS (un rango de Cloudflare y un rango de Microsoft), sin contar las actualizaciones. Esto no reemplaza una auditoría: el código fuente todavía no es público, por eso preferimos darte formas de verificar y no promesas.

## Aviso
El programa **no está firmado digitalmente**, así que Windows SmartScreen o tu antivirus pueden mostrar una advertencia la primera vez. Si te preocupa, comprobá el SHA-256 de arriba.

## Licencia
Todos los derechos reservados. El código fuente no es público. Ver `LICENCIA.txt` y `AVISOS_TERCEROS.txt`.
