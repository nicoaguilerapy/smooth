# Plan: barra amplia para dos pantallas

## Objetivo

| # | Pedido | Solución |
|---|---|---|
| 1 | Quitar la isla de límites de IA | Ya existe: sacar `ai` de `bar.order` en la configuración del usuario |
| 2 | Quitar la isla con el video en reproducción | Nueva opción `bar.quiet_pill`: la píldora no muestra música ni saludo, y desaparece mientras no tenga nada que avisar |
| 3 | Más espacio para las aplicaciones | Nueva opción `bar.wide`: la fila ocupa todo el ancho y la isla de aplicaciones toma lo que sobra |
| 4 | Botón de inicio en la esquina izquierda | `apps` va primero en `bar.order` y el botón encabeza esa isla. La opción nueva `bar.start_right` permite ponerlo al final |
| 5 | Cada icono en la pantalla de su ventana | Ya existe: `bar.apps_on = "own"`. Las aplicaciones ancladas sin ventana quedan en la pantalla principal |

Las opciones nuevas están apagadas por defecto y se cambian en *Settings → Bar*. Se activa también
`bar.floating_panels`, para que Inicio se abra sobre su botón y no desde la píldora oculta.

## Etapas

1. `core/config.rs`: los tres campos nuevos.
2. `shell/state.rs`: cuándo descansa la píldora. Avisos, volumen, capturas, códigos, temporizador y eventos se siguen mostrando.
3. `shell/layout.rs`: ocultar la píldora en reposo y repartir el ancho.
4. `shell/views/bar.rs`: botón de inicio a la derecha, opcional.
5. `shell/app.rs`, `shell/input.rs`: sin píldora, el panel Home y el arrastre de archivos usan la isla del reloj.
6. `shell/views/settings.rs`, `core/pl.txt`: interruptores y traducción.
7. Pruebas, `clippy`, compilación, copia de seguridad del ejecutable y la configuración, instalación y revisión en pantalla.

## Volver atrás

Apagar los interruptores en *Settings → Bar*, o restaurar `smooth.exe.bak` y `config.toml.bak`,
que quedan junto a los archivos originales.
