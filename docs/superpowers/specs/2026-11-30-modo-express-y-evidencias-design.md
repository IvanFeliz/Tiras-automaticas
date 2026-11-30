# Modo Express y evidencias — diseño corto

Fecha: 2026-11-30

## Para qué
- **Express:** sacar una tira de 12 en unos 4 minutos (20 s por publicación, sin espera entre ellas).
- **Evidencias:** el jefe pide prueba de lo que se sube; el programa guarda solo una captura de cada publicación.

## Enfoques
- **A) Tercer modo «🚀 Express» (elegido):** junto a «Con revisión» y «Automático». No toca los otros modos ni el mínimo de 2 min del Automático.
- B) Dejar bajar la espera del Automático a 0: descartado, seguiría tardando 15–30 s por las pausas y revisiones, y quitaría el mínimo de seguridad del modo normal.

## Express
- Sin espera entre publicaciones ni pausa antes del clic.
- Ritmo parejo de **20 s por publicación**: si una sale antes, espera lo que falte; si tarda más, sigue de inmediato.
- La cuenta se confirma **una vez al empezar** la tira (y otra vez si Facebook pide iniciar sesión), no en cada publicación.
- Confirmaciones más cortas (cierre del compositor y aviso de error).
- Archivo de ubicación: solo **fotos** (`.jpg`, `.jpeg`, `.png`, `.webp`), no video, porque el video tarda en subir. Si la tira solo tiene video, se usa el video.
- Igual que el Automático: detección de bloqueo (se detiene), grupos sin permiso, errores seguidos (aviso a los 3, pausa a los 5), Detener funciona en cualquier momento.
- Antes de empezar: aviso en rojo de riesgo alto de bloqueo, con confirmación.

## Evidencias (todos los modos)
- Al confirmar cada publicación, se guarda una captura de la página del grupo.
- Carpeta: `%APPDATA%\PublicadorTiras\evidencias\<fecha>\<día> - <tira>\NN - <grupo> - HH-MM-SS.png`.
- Botón **📸 Abrir evidencias** en la pestaña Publicar (paso ④) y en Ajustes → Archivos.
- Si la captura falla, no se detiene la tira (solo se anota en el estado).

## Fuera de alcance
- Reporte en PDF o Excel para el jefe (se puede agregar después).

## Lo que decide quien lo programa
- Nombres internos, cómo se pasa el modo a la secuencia, cómo se limpian los nombres de archivo.
