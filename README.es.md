# Guía de Armario Cápsula · ARA 4883

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4883/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4883/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Armario Cápsula logo">

**Guía interactiva de armario cápsula con orientación educativa, mitos y verdades y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de armario cápsula con orientación educativa, mitos y verdades y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Enseña el primer paso cosible, no toda la prenda: quien llega aprende terminando una costura bien hecha, con la guía abierta junto a la máquina.
- Una cápsula es paleta más proporciones: elige dos neutros, un acento, y verifica que cada parte superior funcione con al menos tres inferiores antes de quedarse.
- El progreso es información, no presión: una semana de costura más lenta es un dato para el plan, y el descanso de manos y ojos va antes que la prisa por la prueba.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu armario, tus medidas corporales o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:48830> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Temas por aprender (piezas del armario cápsula)** = `24.0`
- **Temas ya cubiertos** = `6.0`
- **Temas por semana** = `1.0`
- **Semanas de estudio** = `7.0`

Salidas:

- **Temas restantes**: `18.0`
- **Necesario por semana**: `2.57`
- **Proyección de cubiertos**: `13.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4883 demo
Capsule Wardrobe Guide
{"agent": "ara4883", "name": "Capsule Wardrobe Guide", "inputs": [24.0, 6.0, 1.0, 7.0], "result": [18.0, 2.57, 13.0, 25.0]}
$ ./bin/ara4883 calculate 24.0 6.0 1.0 7.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4883","port":48830}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu armario y tus medidas corporales nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo, y las medidas corporales quedan solo en este dispositivo. Respeta los derechos de patrones y diseños; usa patrones comerciales bajo su licencia. Una cápsula es paleta más proporciones: elige dos neutros, un acento, y verifica que cada parte superior funcione con al menos tres inferiores antes de quedarse.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (48xx · Moda, Textil y Vestuario).
