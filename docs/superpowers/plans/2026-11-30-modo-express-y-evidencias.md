# Modo Express y evidencias — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Tercer modo «🚀 Express» (20 s por publicación, sin espera) y captura automática de cada publicación como evidencia.

**Architecture:** `sesion.ejecutar_tira` aprende el modo `express` y guarda evidencias por medio de `fb.guardar_evidencia`; `facebook.Facebook` gana `rapido` y `guardar_evidencia`; `app.py` agrega el modo, el aviso y los botones.

**Tech Stack:** igual que el proyecto (Python 3.12, Tkinter, Playwright).

**Spec:** `docs/superpowers/specs/2026-11-30-modo-express-y-evidencias-design.md`

## Global Constraints
- Cadencia Express: `CADENCIA_EXPRESS_S = 20`.
- Express usa solo ubicaciones de foto (`.jpg .jpeg .png .webp`) si hay alguna; si no, las que haya.
- Express confirma la cuenta una vez por tira (y de nuevo tras `SesionCerrada`).
- Evidencias en `<datos>/evidencias/<AAAA-MM-DD>/<día> - <tira>/NN - <grupo> - HH-MM-SS.png`; caracteres inválidos en Windows (`<>:"/\|?*`) se cambian por `_`.
- Si la evidencia falla, la tira sigue.
- Modos «revision» y «automatico» sin cambios de comportamiento.

## Review Focus
1. Detener durante la espera de cadencia Express → se detiene de inmediato (Task 1).
2. Tira cuyas ubicaciones son solo video, en Express → usa el video, no truena (Task 1).
3. Nombre de grupo con `?`, `:`, `/` o emojis → archivo de evidencia válido (Task 1).
4. `guardar_evidencia` lanza excepción → la publicación queda registrada y la tira sigue (Task 1).
5. Publicación que tarda más de 20 s → la siguiente empieza sin espera (Task 1).

---

### Task 1: Secuencia (`sesion.py`)
**Files:** Modify `src/publicador/sesion.py`; Test `tests/test_sesion.py`
**Produces:** `Ritmo.modo` acepta `"express"`; propiedades `Ritmo.express` y `Ritmo.publica_solo` (automatico o express); `ejecutar_tira(..., evidencias: Path | None = None)`; `NavegadorProto.guardar_evidencia(ruta: Path) -> bool`; `ruta_evidencia(base: Path, momento: datetime, dia: str, tira: str, numero: int, grupo: str) -> Path`.

- [ ] Pruebas que fallen: `test_express_sin_esperas_largas` (3 pubs, suma de esperas ≤ 2×20 s, `fb.publicaciones_auto == 3`), `test_express_revisa_cuenta_una_vez`, `test_express_usa_solo_fotos`, `test_express_solo_video_usa_video`, `test_express_detener_en_cadencia`, `test_express_publicacion_lenta_no_espera`, `test_evidencia_por_publicacion` (ruta esperada con fecha, «1.lunes - TIRA 1», «01 - G…»), `test_evidencia_falla_no_detiene`, `test_ruta_evidencia_limpia_nombres`.
- [ ] Implementar. Correr `pytest tests/test_sesion.py tests/test_escenarios.py`. Commit.

### Task 2: Facebook (`facebook.py`)
**Files:** Modify `src/publicador/facebook.py`; Test `tests/test_facebook.py`
**Produces:** `Facebook.rapido: bool = False` (cierre 0.5 s y aviso 1.5 s en lugar de 1.5 s y 3.5 s); `Facebook.guardar_evidencia(ruta: Path) -> bool` (crea la carpeta, espera ~1 s, toma captura de la página).
- [ ] Prueba `test_guardar_evidencia` contra la página falsa (archivo PNG existe y no está vacío). Implementar. Commit.

### Task 3: Ventana (`app.py`)
**Files:** Modify `src/publicador/app.py`; Test `tests/test_app.py`, `tests/test_app_flujo.py`
- Radio «🚀 Express»; con Express los minutos de espera se desactivan y la franja dice en rojo «🚀 Express: una publicación cada 20 segundos. Riesgo muy alto de bloqueo.».
- `_empezar` en Express pide confirmación con ese riesgo.
- El hilo pone `fb.rapido = ritmo.express` y pasa `evidencias=<datos>/evidencias`.
- Botón «📸 Abrir evidencias» en ④ y en Ajustes → Archivos (crea la carpeta si no existe).
- [ ] Pruebas: aviso Express, spinboxes desactivados, flujo completo Express publica 12 y deja 12 capturas (Facebook falso con `guardar_evidencia`). Implementar. Commit.

### Task 4: Documentación y entrega
- LEEME y los tres manuales (Express + evidencias). Suite completa, CI en Windows, `main`, versión nueva.
