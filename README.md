# nla-mx-visor

Visor de las descripciones de la serie experimental `exp-c1` del estudio [nla-mx](https://github.com/Desiler1fro/nla-mx): inferencias latentes de identidad mexicana en Qwen2.5-7B-Instruct (capa 20) con autoencoders de lenguaje natural (NLA).

**Ábrelo en:** https://desiler1fro.github.io/nla-mx-visor/

## Qué muestra

- Para cada par (29 experimentales y sus centinelas): las dos frases, cue y neutro, y cómo el modelo parte el término en tokens.
- En cada posición leída, las 8 descripciones del verbalizador, cuántas nombran México u otro país y la palabra que el verbalizador cree estar leyendo.
- Conteos por par, una tabla ordenable de todos los pares y la fidelidad de cada descripción (coseno de la reconstrucción).

## Qué no es

Es una herramienta exploratoria. No sustituye la lectura fijada de antemano: la lectura oficial, sus reglas y sus huellas están en [`results/exp-c1/`](https://github.com/Desiler1fro/nla-mx/tree/main/results/exp-c1) y [`docs/preregistro/`](https://github.com/Desiler1fro/nla-mx/tree/main/docs/preregistro) del repositorio principal. Las notas marcadas como "Nota de César" son lecturas cualitativas del equipo, no resultados.

## Archivos

| Archivo | Qué es | sha256 |
|---|---|---|
| `index.html` | El visor: una sola página, sin dependencias externas | `52c8a48adda237a97994535701c97697efae3ffdaf9b581f78aeaea248451b3a` |
| `datos.js` | Las 7 072 descripciones de `exp-c1` con sus conteos | `fc8f7a0bf3c90939857c737ac3e0b7a36844e1d015c1a4d516ce89373ec606e2` |

## Uso sin conexión

Descarga los dos archivos en la misma carpeta y abre `index.html` en el navegador. No necesita servidor ni instalación.

Las notas que escribas en un par se guardan solo en tu navegador; el botón "Exportar notas" las descarga en un archivo `.md`.

## Licencia

Igual que nla-mx: el código, Apache-2.0 (`LICENSE`); los datos (`datos.js`), CC0 1.0 (`LICENSE-datos`), con las mismas salvedades que `data/LICENSE` de nla-mx.
