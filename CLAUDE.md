# CLAUDE.md

Este archivo sirve de guía a Claude Code (claude.ai/code) al trabajar con el código de este repositorio.

## Proyecto

Asteroids sobre un canvas HTML5 puro: `index.html` carga `game.js`, que contiene toda la lógica del juego. Sin dependencias, bundler ni `package.json`. Mantenerlo así salvo que se pida lo contrario.

Los comentarios del código, los textos del juego y el README están en español.

## Comandos

Para ejecutarlo, abre `index.html` directamente o sírvelo en `http://localhost:3000`:

```bash
npx serve .
```

No hay paso de build, linter ni suite de tests. `node --check game.js` detecta errores de sintaxis; el comportamiento se verifica jugando en el navegador.

## Arquitectura

`game.js` es un script clásico (no un módulo), organizado en secciones: entrada, utilidades, clases de entidades (`Bullet`, `Asteroid`, `Ship`, `Particle`), estado global del juego, `update(dt)`, `draw()` y el bucle con `requestAnimationFrame`.

- **Entidades**: comparten una interfaz informal: `update(dt)`, `draw()` y, las que se pueden eliminar, una bandera `dead`. Se marcan como muertas durante el frame y después se filtran de sus arrays; los fragmentos de asteroides se acumulan aparte y se añaden tras la pasada de colisiones.
- **Máquina de estados**: `state` es `'playing' | 'dead' | 'gameover'`, y `update()` se ramifica según su valor con retornos tempranos. Cada rama actualiza solo algunos tipos de entidad (en `'dead'`, las balas se congelan pero se siguen dibujando), así que un tipo de entidad nuevo hay que añadirlo a cada rama que corresponda, a `draw()` y a `initGame()` / `nextLevel()`.
- **Entrada**: `keys` es para las teclas mantenidas; `pressed(code)` consume una pulsación única de `justPressed`. Una pulsación que nadie consume queda pendiente, así que pulsar Espacio mientras la nave está muerta puede disparar al reaparecer.
- **Unidades**: las velocidades están en px/s y `dt` en segundos, con un máximo de 0.05. La excepción es el `DRAG` de la nave, que se aplica una vez por frame, por lo que su manejo varía con la tasa de refresco.
- **Mundo**: tamaño fijo de 800×600, duplicado en las constantes `W`/`H` y en los atributos del `<canvas>`. La nave, las balas y los asteroides reaparecen por el borde opuesto, pero `dist()` no lo tiene en cuenta, así que no se detectan colisiones a través de un borde. Las partículas no dan la vuelta.
- **Tamaños de asteroide**: del 1 al 3, son el índice de los arrays paralelos `RADII`, `SPEEDS` y `POINTS` (el índice 0 no se usa).

## README

La descripción del juego en el README todavía menciona los power-ups y la estrella fugaz. Ambos se eliminaron del código (commit `13e713f`).

La tabla de puntuación y los controles del README duplican valores de `game.js`; actualízalos a la vez.
