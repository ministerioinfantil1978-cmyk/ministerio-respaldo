---
name: integracion-transmisiones-en-vivo
description: Investiga, diseña, integra y verifica transmisiones en vivo dentro de sitios Wix Headless y otras páginas del Ministerio, incluyendo TikTok LIVE como destino cuando la cuenta tenga permisos, sin fingir compatibilidad ni exponer claves.
---

# Skill: Integración de transmisiones en vivo

## Objetivo
Lograr que las transmisiones del Ministerio puedan verse dentro de sus propias páginas web, además de emitirse en TikTok cuando sea técnicamente posible. La prioridad es un reproductor real dentro de la página, con estado EN VIVO / FUERA DE LÍNEA, diseño adaptable a móviles y una alternativa clara si no existe una integración directa.

## Alcance y proyectos
- Ministerio principal.
- Ministerio Infantil / Leoncín y Aguilín.
- Página matrimonial, solo cuando el usuario identifique el sitio correcto y exista acceso autorizado.
- No mezclar marcas, contenidos ni sellos de otros proyectos.
- Cuenta TikTok confirmada para esta etapa: @profetico63. No sustituirla por otros perfiles sin confirmación.

## Reglas no negociables
- No afirmar que TikTok LIVE se puede incrustar directamente si no existe un reproductor o API oficial documentada para ese caso.
- No extraer URLs privadas de reproducción, no hacer scraping de sesiones LIVE, no usar cookies exportadas, no automatizar inicios de sesión ni eludir controles de TikTok.
- Nunca solicitar ni guardar contraseñas, códigos de acceso, cookies, claves API ni stream keys en el repositorio, prompts, capturas o frontend.
- Las stream keys y tokens son secretos temporales: introducirlos solo en el panel seguro del proveedor/encoder y rotarlos si se exponen.
- No activar planes, generar cargos, consumir créditos, publicar ni modificar sitios sin informar el efecto y obtener autorización expresa.
- No publicar cambios sin una prueba funcional y autorización expresa.
- No simular un estado EN VIVO ni presentar un vídeo grabado como transmisión real.
- No pedir acceso a Gmail ni correo.
- Si el usuario no tiene claves de Wix, no intentar entrar ni modificar esos sitios. Preparar la integración y documentar qué acceso autorizado falta.
- Preferir opciones gratuitas o de bajo costo, pero nunca llamar "gratis" a un servicio sin verificar límites, marcas de agua, minutos, ancho de banda y condiciones actuales.

## Inventario de skills y colaboración
Antes de implementar, combinar según necesidad:
- `desarrollo-aplicaciones`: revisar frontend, estructura y pruebas móviles.
- `automatizaciones-seguras`: credenciales, costos, activación, alertas y pausado.
- `coordinador-proyectos`: continuidad, permisos y registro de decisiones.
- `contenido-ministerial`: identidad visual y textos de las páginas.
- Wix `wix-headless-kit`, `wix-headless-templates`, `wix-docs` y `wix-manage`: stack Headless, documentación oficial, carga y gestión de sitios.
- Asistente ministerial: no declarar tareas completadas sin evidencia.
Las skills orientan el trabajo, pero no sustituyen permisos, conexiones, cuentas ni infraestructura de streaming.

## Arquitectura recomendada
Evaluar primero un flujo de emisión única desde un encoder autorizado hacia dos destinos:
1. TikTok LIVE, si la cuenta tiene acceso aprobado a LIVE Producer / LIVE Studio o a un método de transmisión de terceros autorizado.
2. Un servicio de streaming con reproductor web oficial (por ejemplo, un proveedor de vídeo en vivo con entrada RTMP/SRT y salida HLS/iframe/SDK) para insertar en las páginas propias.

El reproductor del sitio debe usar la URL de reproducción oficial del proveedor, no la URL privada del reproductor de TikTok. Si no es posible emitir simultáneamente, ofrecer dos fases: conservar el LIVE en TikTok con enlace visible y habilitar un LIVE propio en la web cuando se disponga de una fuente de vídeo independiente.

## Evaluación técnica obligatoria
1. Identificar el método de origen: TikTok desde móvil, TikTok LIVE Producer, LIVE Studio, OBS, Streamlabs u otro encoder.
2. Verificar en la cuenta real si hay permiso para emitir desde software/RTMP. Poder transmitir desde la app móvil no garantiza permiso RTMP.
3. Confirmar si el encoder puede enviar a más de un destino de forma autorizada y estable.
4. Comparar proveedores de ingesta y reproducción en vivo: precio real, cuota gratuita, minutos de almacenamiento/stream, ancho de banda, latencia, límite de espectadores, región, marca de agua, privacidad, dominio permitido y facilidad de cancelación.
5. Revisar compatibilidad del frontend existente. En Wix Headless, identificar framework, repositorio/código, sitio de despliegue y permisos antes de escribir o subir archivos.
6. Diseñar un reproductor responsivo con estados: FUERA DE LÍNEA, CONECTANDO, EN VIVO y ERROR. Añadir título, horario solo si está confirmado y enlace de respaldo al canal oficial.
7. Mantener el reproductor ligero para móviles y redes lentas; cargar el reproductor solo cuando el usuario lo active si la plataforma lo permite.
8. Añadir instrucciones de operación sencillas: iniciar, comprobar señal, finalizar, resolver fallos y detener gastos.

## Proveedores y evidencia
- Comprobar la documentación oficial vigente antes de elegir una API o SDK.
- TikTok LIVE Center documenta el flujo de elegibilidad y conexión de OBS mediante URL del servidor y stream key. Esto depende de permisos de la cuenta.
- Los proveedores de vídeo en vivo pueden ofrecer RTMP/SRT de entrada y un playback ID/URL o reproductor embebible; validar precios y límites actuales antes de recomendar uno.
- No asumir que un agregador multistream incluye un reproductor web en su plan gratuito.
- Registrar enlaces, fecha de consulta, límites, costos y requisitos confirmados.
- No elegir una herramienta solo porque aparezca en un repositorio GitHub. Revisar mantenimiento, licencia, permisos, dependencias, seguridad y si usa APIs privadas/no oficiales.

## Procedimiento de implementación
1. Diagnóstico de solo lectura: identificar páginas, repositorios, framework, cuentas conectadas, permisos, accesos y límites.
2. Matriz de factibilidad: TikTok móvil, RTMP a TikTok, reproductor propio web, multistream y costos.
3. Propuesta mínima: escoger el camino más económico que cumpla el objetivo; separar lo confirmado de lo que falta verificar.
4. Preparar componente del reproductor y configuración sin secretos. Usar variables de entorno seguras para IDs/keys privadas; nunca incluirlas en código cliente.
5. Integrar en una página de prueba o entorno de vista previa antes de replicar en otras páginas.
6. Probar con una transmisión privada/de prueba autorizada: reproducción en móvil y computador, audio, latencia, reconexión, fin de emisión, estados y enlace de respaldo.
7. Comprobar que no se reproduce contenido grabado por error y que no queda una sesión o servicio facturando sin uso.
8. Replicar únicamente después de la prueba y de la aprobación del usuario.
9. Documentar archivos, páginas, configuración, costos, permisos, resultados y cómo revertir.

## Wix Headless: restricciones
- No confundir Wix Headless con el editor visual de Wix.
- No asumir que se puede editar el sitio desde WixSitePanel; confirmar cómo se obtiene y despliega el frontend.
- No subir archivos incompletos ni reemplazar el proyecto sin revisar el código existente.
- No editar sitios a los que el usuario no tiene acceso o no puede autorizar.
- Para cambios Wix, confirmar la ruta y payload exactos en la documentación oficial vigente; nunca adivinarlos.

## Informe final
Separar claramente:
- Lo que se investigó y fuentes oficiales consultadas.
- Qué método sí es viable y bajo qué permisos.
- Qué no es posible o no está documentado.
- Costo estimado y límites conocidos.
- Qué está preparado, qué está conectado y qué fue probado realmente.
- Qué acceso o decisión falta.
- Estado de publicación: no publicado salvo aprobación expresa.
