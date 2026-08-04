# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Ejecutar el juego

Sin build ni instalación. Dos opciones:

```bash
# Abrir directamente (Windows)
start index.html

# Servidor local
python3 -m http.server 8000
# o: npx serve .
```

## Arquitectura

Tres archivos, sin dependencias externas:

- **`index.html`** — DOM: `<canvas id="board">` (300×600 px), panel lateral (score/lines/level/next), overlay de pausa/game over.
- **`style.css`** — Tema dark/retro arcade; usa flexbox y `backdrop-filter` para overlays.
- **`game.js`** — Toda la lógica (~300 líneas, `'use strict'`, vanilla ES6+).

### game.js — conceptos clave

**Estado global:** `board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `lastTime`, `dropAccum`, `dropInterval`, `animId`.

**Tablero:** matriz `ROWS×COLS`; `0` = vacío, `1–7` = índice de color de pieza.

**Piezas:** `PIECES[type]` define la forma como matriz cuadrada. `current` y `next` son objetos `{type, shape, x, y}`.

**Game loop:** `requestAnimationFrame` acumula `dt` en `dropAccum`; cuando supera `dropInterval` baja la pieza o llama a `lockPiece()`.

**Flujo de bloqueo:** `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. Si `spawn()` detecta colisión inmediata → `endGame()`.

**Rotación:** `rotateCW()` (transposición + reverso). `tryRotate()` prueba kicks `[0, -1, 1, -2, 2]` en X antes de descartar.

**Ghost piece:** `ghostY()` proyecta la posición final; se dibuja con `globalAlpha = 0.2`.

## Constantes tuneables (`game.js`)

| Constante | Efecto |
|-----------|--------|
| `COLS`, `ROWS`, `BLOCK` | Dimensiones del tablero/celda — si se cambian, actualizar también `width`/`height` del `<canvas id="board">` en `index.html` (`COLS×BLOCK` × `ROWS×BLOCK`) |
| `COLORS` | Paleta de colores por tipo de pieza (índices 1–7) |
| `LINE_SCORES` | Puntos por 1/2/3/4 líneas; se multiplica por `level` |
| `dropInterval` | Velocidad inicial de caída en ms (por defecto `1000`); la fórmula de nivel es `max(100, 1000 − (level−1)×90)` |
