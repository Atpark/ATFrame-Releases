# ATFrame 1.0.1 · Manual de uso

[Descargar ATFrame 1.0.1 para Mac](https://github.com/Atpark/ATFrame-Releases/releases/download/v1.0.1/ATFrame-1.0.1-macOS.zip) · [Manual en español (PDF)](https://github.com/Atpark/ATFrame-Releases/releases/download/v1.0.1/ATFrame-1.0.1-Manual-ES.pdf) · [Manual en inglés (PDF)](https://github.com/Atpark/ATFrame-Releases/releases/download/v1.0.1/ATFrame-1.0.1-Manual-EN.pdf)

## Conecta la consola

ATFrame muestra la señal de una capturadora HDMI en un Mac con chip de Apple y macOS 26 o posterior.

### Prepara el equipo

Hemos probado ATFrame con PS5 Pro, Elgato 4K S y MacBook Pro M4 Pro. Conecta la salida de la consola a HDMI IN y el USB de la capturadora directamente al Mac con un cable de datos adecuado.

### Elige la pantalla

HDMI OUT de la capturadora muestra la señal original. Para ver los efectos en una TV, conecta la TV al Mac como pantalla ampliada y mueve allí la ventana de ATFrame.

### Configura la señal

Empieza a 60 Hz. Puedes mantener la consola en 4K y elegir 1440p60 en ATFrame si la capturadora lo admite. El formato de sesión indica lo que recibe el Mac.

### Comprueba la conexión

Usa una señal de juego sin protección de contenido. Si no ves la capturadora, cierra otras apps de captura, comprueba los cables y pulsa Actualizar dispositivos.

## Instala y abre ATFrame

La app tiene firma local ad hoc, sin Developer ID ni notarización de Apple. macOS puede bloquear su apertura.

### Descarga el archivo correcto

Usa el enlace de atpark-dev a GitHub Releases. Descarga ATFrame-1.0.1-macOS.zip. Los archivos automáticos de código fuente contienen documentación pública.

### Verifica la descarga

En Terminal escribe shasum -a 256 seguido de un espacio, arrastra el ZIP a la ventana y pulsa Intro. Compara los 64 caracteres con la suma de la web. Si difieren, detente. La guía web también explica cómo verificar la firma independiente.

### Abre la aplicación

Descomprime el ZIP, mueve ATFrame a Aplicaciones e intenta abrirla. Si macOS no identifica al desarrollador y confías en el archivo verificado, consulta Ajustes del Sistema → Privacidad y seguridad → Abrir igualmente. Mantén Gatekeeper activo. Si hay un aviso de daños o malware, detente.

### Idioma y permisos

Elige Español o English en el panel o en Visualización. Cámara permite recibir vídeo HDMI. Micrófono solo se solicita al elegir una entrada de sonido. Los avisos del sistema siguen el idioma de macOS.

## Tu primera partida

Selecciona la capturadora, 1440p60 y Metal. Elige el audio HDMI de la Elgato o Sin audio. Pulsa Iniciar.

### Juegos a 60 FPS

Elige Competitivo para priorizar la respuesta del mando. Equilibrado añade escalado 4K y ajustes suaves de color. Ambos mantienen la interpolación desactivada.

### Juegos a 30 FPS

Respuesta genera intermedios a 720p. Calidad usa 1080p y Lanczos. Cine combina 1080p, MetalFX si está disponible y EDR. Generar imágenes suaviza el movimiento, pero añade espera y el juego sigue funcionando a 30 FPS.

### Cambia de perfil

Puedes cambiar de perfil mientras juegas. Guarda tu combinación en Guardar como Mi perfil y vuelve con Recuperar Mi perfil. La app recuerda los ajustes. Detén la sesión antes de cambiar de entrada, formato o vista.

### Pantalla completa

Pulsa Solo vídeo y usa el botón verde de la ventana. Haz doble clic en la imagen para volver. La pantalla se mantiene despierta mientras el vídeo se recibe y está visible.

## Texto y nitidez

La resolución de los fotogramas intermedios afecta a la nitidez de todo el texto del juego, incluidos los menús, los diálogos y los marcadores.

### Respuesta o detalle

Elige 720p para priorizar la respuesta. Las letras pequeñas pueden verse más suaves en movimiento. Si prefieres texto más nítido, prueba 1080p. Puede aumentar la latencia. Los originales mantienen la resolución de captura.

### Cuándo usar 720p+

En equipos compatibles, 720p+ intenta ampliar los intermedios a 1080p mediante superresolución. Si falta tiempo, usa 720p. Compara los tres modos en la misma escena con el contador de latencia visible.

### Escalado y brillo

MetalFX y Lanczos amplían a 4K. Los originales 4K conservan su resolución. EDR realza luces SDR si la pantalla lo permite. No recupera el HDR de la consola.

### Color y nitidez

Ajusta exposición, saturación, contraste, calidez y nitidez adaptativa. Pulsa Sin ajustes para comparar y Ver ajustes para volver. La nitidez adaptativa sustituye al enfoque fijo. Estos controles se omiten en señales PQ o HLG.

## Latencia y exportación

Activa «ver info de latencia en pantalla completa» y entra en Solo vídeo. Opción + Comando + L alterna el contador en el margen.

### Interpreta el contador

Los milisegundos miden desde la recepción del original hasta su presentación por Metal. Excluyen el mando, la consola, la capturadora y la respuesta física del panel. Una raya indica que falta una medida válida.

### Comprueba la fluidez

Con movimiento a 30 FPS busca unos 30 originales y 30 generados. Una imagen fija o un cambio de escena puede reducir la generación. Mantén VSync para evitar cortes horizontales. Si hay tirones, prueba 720p sin escalado.

### Guarda una imagen o un vídeo

Usa Mayús + Comando + S para PNG o Mayús + Comando + R para iniciar y finalizar MOV en HEVC. Elige el destino y marca el audio si lo deseas. Se guarda la entrada original, sin controles ni efectos. Si se omiten imágenes en 4K, prueba 1440p60.

### Privacidad

ATFrame procesa el vídeo en el Mac, sin red ni telemetría. Solo guarda archivos a petición. Para resolver problemas de permisos revisa Cámara y Micrófono en Privacidad y seguridad.

## Verificación independiente

SHA-256 del ZIP

```
2303df42b8b3e07ff8189d918a3dbd665953af307bdd1dcc186221db7e7534bb
```

Para verificar la firma, guarda el ZIP, ambos manuales y los tres archivos siguientes en una carpeta nueva. Abre Terminal en esa carpeta y ejecuta los comandos.

[Clave pública](https://atpark-dev.pages.dev/atframe/ATFrame-public.pem) · [Sumas SHA-256](https://github.com/Atpark/ATFrame-Releases/releases/download/v1.0.1/SHA256SUMS.txt) · [Firma independiente](https://github.com/Atpark/ATFrame-Releases/releases/download/v1.0.1/SHA256SUMS.txt.sig)

```sh
/usr/bin/openssl dgst -sha256 -verify ATFrame-public.pem -signature SHA256SUMS.txt.sig SHA256SUMS.txt && shasum -a 256 -c SHA256SUMS.txt
```

La firma debe indicar Verified OK y los tres archivos deben mostrar OK. Si alguna comprobación falla, detente. Esta firma de atpark-dev no sustituye la notarización de Apple.

[Seguridad en macOS](https://support.apple.com/es-es/102445)
