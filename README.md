# BSC Lácteos Ribera Caribe

Aplicativo web del **Balanced Scorecard 2027** de Lácteos Ribera Caribe S.A.S. (empresa ficticia con fines académicos). Guarda la información del BSC, calcula el cuadro de mando con semáforos y genera un informe ejecutivo con dashboard interactivo.

**Aplicativo en línea:** https://__________________.vercel.app

## Integrantes

- Mayerlis Barreto
- Valeria García
- Jesith Pabon
- Mileydis Salazar

## Qué hace

- **Portada y direccionamiento:** misión, visión, valores, metas corporativas, políticas y objetivos estratégicos.
- **DOFA:** fortalezas, debilidades, oportunidades y amenazas, con estrategias cruzadas FO, FA, DO y DA.
- **Información financiera 2024–2026:** balance y estado de resultados editables, con márgenes, ROE, ROA, costo por unidad, rotación de cartera, razón corriente y endeudamiento calculados.
- **Perspectivas:** 3 objetivos por perspectiva con meta, indicador, valor ideal, valor actual, sentido, peso y rangos del semáforo.
- **Cuadro de mando:** % de cumplimiento, factor homogéneo, resultado por perspectiva y puntaje global ponderado (35/30/20/15).
- **Fichas técnicas, tendencias y mapa causa-efecto** de los 12 indicadores.
- **Dashboard interactivo:** tarjetas por perspectiva, gráficas comparativas, tendencia mensual con selector de indicador, filtro por perspectiva y detalle al pasar el cursor.
- **Plan de acción:** iniciativas con responsable, costo, plazo y resultado, con validación del presupuesto de $450 millones.
- **Generar informe:** arma el informe ejecutivo (portada, direccionamiento, DOFA, cuadro con semáforos, gráficas, hallazgos y plan de acción) para imprimir o guardar en PDF.
- **Datos:** guardado automático en el navegador, exportar e importar JSON, cargar series mensuales desde CSV y exportar el BSC a Excel.

## Reglas de cálculo

| Concepto | Fórmula |
| --- | --- |
| % de cumplimiento (más es mejor) | actual / ideal, con tope de 100 % |
| % de cumplimiento (menos es mejor) | ideal / actual, con tope de 100 % |
| Factor homogéneo | % de cumplimiento × peso específico / 100 |
| Resultado de la perspectiva | suma de los factores homogéneos |
| Puntaje global | Σ resultado de la perspectiva × peso de la perspectiva / 100 |
| Semáforo global | verde 80–100, amarillo 60–79, rojo 0–59 |

## Cómo usarlo

1. Abre el enlace de Vercel (o el archivo `index.html` en el navegador).
2. Pulsa **Precargar datos del caso** para llenar todos los módulos.
3. Ajusta objetivos, metas, pesos y rangos en **Perspectivas**. Todo se recalcula solo.
4. Carga tus series mensuales en **Datos → Cargar CSV** (columnas `mes,F1,F2,…,A3`). El archivo `datos_mensuales_ejemplo.csv` sirve de modelo.
5. Pulsa **Generar informe** y luego **Imprimir o guardar en PDF**.
6. Usa **Exportar JSON** para pasar los datos a otro computador; los datos solo se guardan en el navegador donde se escribieron.

## Archivos

| Archivo | Contenido |
| --- | --- |
| `index.html` | El aplicativo completo (HTML, CSS y JavaScript en un solo archivo) |
| `datos_mensuales_ejemplo.csv` | Series mensuales 2027 de **prueba** (no son datos del caso) |
| `README.md` | Este documento |

## Tecnología

- HTML, CSS y JavaScript sin servidor ni compilación.
- [Chart.js 4](https://www.chartjs.org/) para las gráficas y [SheetJS](https://sheetjs.com/) para exportar a Excel, ambos por CDN.
- Publicado con GitHub y Vercel (plan Hobby, Framework Preset «Other»).

## Herramientas de IA usadas

- ______________________ (ej.: Claude, ChatGPT, Copilot) – para qué se usó: ______________________
- Ver la bitácora completa de uso de IA en el informe del equipo.

## Supuestos

- Todas las cifras 2024–2026 vienen del caso. Los textos de misión, visión, DOFA, fichas y plan de acción son una propuesta del equipo.
- Los costos del plan de acción son estimaciones del equipo, dentro del presupuesto de $450 millones.
- Las series mensuales 2027 que trae el aplicativo son **datos de prueba** para demostrar el dashboard.
