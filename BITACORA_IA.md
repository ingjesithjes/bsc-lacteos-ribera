# Bitácora de uso de IA

**Borrador para completar por el equipo.** El caso pide máximo cuatro páginas con: herramientas usadas, prompts principales de cada etapa, errores encontrados en el código generado y cómo se corrigieron, y qué partes modificó el equipo. Las partes entre corchetes son del equipo.

## 1. Herramientas usadas

| Herramienta | Para qué se usó |
| --- | --- |
| Claude (Anthropic) | Generar el aplicativo HTML del BSC, los cálculos, el dashboard, el informe y la documentación |
| [Otra herramienta, si la usaron] | [Ej.: revisar textos, depurar errores] |
| GitHub y Vercel | Guardar el código y publicarlo en línea (no son IA) |

## 2. Prompts principales por etapa

**Etapa 1 – Planteamiento**
> «Claude ayúdame a desarrollar la parte 2 de este taller: Aplicativo web con IA. El equipo construye, con ayuda de una herramienta de inteligencia artificial, un aplicativo HTML que guarda la información del BSC y genera un informe con dashboard interactivo. Lo publica en GitHub y en Vercel para que quede en línea.» (se adjuntó el caso completo)

**Etapa 2 – Datos y cálculos**
> [Prompt del equipo. Ej.: «Verifica que el margen neto 2026 sea utilidad neta / ingresos operacionales y que el puntaje global coincida con nuestro Excel».]

**Etapa 3 – Ajuste de objetivos y pesos al Excel de la Parte 1**
> [Prompt del equipo.]

**Etapa 4 – Diseño, dashboard e informe**
> [Prompt del equipo. Ej.: «Cambia los colores, agrega el logo, revisa cómo se ve en el celular».]

**Etapa 5 – Publicación**
> [Prompt del equipo, si pidieron ayuda con GitHub o Vercel.]

## 3. Errores encontrados y cómo se corrigieron

Errores que aparecieron durante la generación y prueba del aplicativo:

| # | Error | Causa | Corrección |
| --- | --- | --- | --- |
| 1 | La librería de gráficas no cargaba en el entorno de prueba | El entorno bloqueaba el CDN | Se probó con una copia local de Chart.js; en Vercel el CDN carga normal |
| 2 | Los números escritos con coma (2,5) se leían mal | El navegador usa punto decimal | Se creó una función que acepta formato colombiano (1.750,5) e inglés (1750.5) |
| 3 | Las etiquetas del eje de la gráfica de perspectivas se montaban | Nombres largos como «Aprendizaje y crecimiento» | Se partieron en varias líneas |
| 4 | El botón de alertas se partía en el celular | Falta de espacio en el encabezado | Se evitó el salto de línea del botón |
| 5 | [Error que encuentre el equipo] | [Causa] | [Cómo lo corrigieron] |

## 4. Qué partes modificó el equipo

Marquen y describan lo que cambiaron ustedes mismos:

- ☐ Objetivos, metas, pesos y rangos de las perspectivas para que coincidan con el Excel de la Parte 1.
- ☐ Misión, visión, valores, metas y políticas (la versión precargada es una propuesta).
- ☐ Matriz DOFA y estrategias cruzadas.
- ☐ Fichas técnicas de los indicadores.
- ☐ Iniciativas y costos del plan de acción (los costos precargados son estimaciones).
- ☐ Series mensuales (las incluidas son de prueba).
- ☐ Diseño visual: [colores, logo, textos].
- ☐ [Otro cambio].

## 5. Verificación del equipo

- Puntaje global en el Excel: [__] · Puntaje global en el aplicativo: [__]
- Perspectiva revisada a mano: [__] → resultado [__]
- Revisión de la consola del navegador (F12): [sin errores / errores encontrados]

## 6. Reflexión

[2 o 3 párrafos: qué hizo bien la IA, en qué se equivocó o necesitó correcciones, y qué aprendió el equipo sobre verificar el trabajo generado.]
