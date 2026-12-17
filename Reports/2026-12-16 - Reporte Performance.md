---
date: 2026-12-16
report-type: Daily
period: 2026-12-16
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-16

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-16 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-17, datos finales (`time_range` explícito `2026-12-16`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 4 campañas con gasto + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$10.09** | $6-7 | 🔴 Muy por encima de meta, +68.7% vs. ayer ($5.98) — peor CPL desde el $12.46 del 10-dic |
| CTR | 1.76% | 3-4% | 🔴 Bajo meta — retrocede vs. ayer, -0.17pp vs. ayer (1.93%) |
| Leads Totales | 6 | 4-5/día | 🟢 Dentro/por encima de meta en términos absolutos, pero -53.8% vs. ayer (13) |
| Gasto Total | $60.52 | — | 🟡 -22.1% vs. ayer ($77.70) |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 8,601 | — | 🔴 -25.2% vs. ayer (11,506) |
| Clicks | 151 | — | 🔴 -32.0% vs. ayer (222) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🔴 **El CPL blendeado se dispara y rompe la mejor racha del período, con dos de las cuatro campañas activas cerrando el día sin ningún lead al mismo tiempo por primera vez.** El CPL sube a **$10.09** (+68.7%), muy por encima del rango meta ($6-7), mientras el gasto cae -22.1% y los leads caen -53.8% (13→6) — un deterioro simultáneo de volumen y eficiencia, no solo una caída de escala. **COL** y **PY** cierran el día en cero leads confirmados pese a gastar 94.5% y 59.8% de su presupuesto respectivamente; **GT** y **SLV** retroceden con fuerza frente a su gran día anterior — ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟡 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $7.59 | 94.9% | 1,252 | 18 | 1.44% | 1 | **$7.59** |
| 2 | 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 (sin cambio) | $40.59 | 90.2% | 5,972 | 119 | 1.99% | 5 | **$8.12** |
| 3 | 🔴 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $7.56 | 94.5% | 571 | 6 | 1.05% | **0** | n/a (sin leads) |
| 4 | 🔴 PY \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $4.78 | 59.8% | 806 | 8 | 0.99% | **0** | n/a (sin leads) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (16º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (16º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (23º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (24º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Resto de la cuenta:** 13 campañas adicionales PAUSED sin gasto ni actividad, confirmadas vía `ads_get_ad_entities` (COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales). Sin cambios de status vs. días anteriores. Presupuestos reportados sin cambio: no se detectó ninguna edición de presupuesto en `ads_account_get_activity_logs` para el período, por lo que se mantienen los valores ya documentados en el reporte anterior ($45 GT, $8 SLV/COL/PY).

---

## 💡 Insights Clave y Análisis

1. **El CPL blendeado se dispara y rompe la mejor racha del período documentado.** Sube de $5.98 (final, 15-dic) a **$10.09 (+68.7%)** — vuelve a quedar muy por encima del rango meta de $6-7, el peor valor desde el $12.46 del 10-dic. A diferencia de la mejora del día anterior (impulsada por un salto de escala), hoy el deterioro llega con **menos gasto** (-22.1%, $77.70→$60.52) y un **colapso de leads** (-53.8%, 13→6).
2. **Por primera vez en el período documentado, dos de las cuatro campañas activas cierran el día sin ningún lead confirmado al mismo tiempo.** COL (0 leads, $7.56 gastados, 94.5% del presupuesto) y PY (0 leads, $4.78 gastados, 59.8% del presupuesto) — antes solo PY había cerrado en cero en un día individual.
3. **GT y SLV se mantienen con leads pero retroceden con fuerza frente a su gran día anterior.** GT pasa de ser la segunda mejor de ayer (CPL $5.81, 9 leads) a **$8.12 (+39.8%, leads 9→5)**. SLV, que llevaba varios días como la mejor campaña de la cuenta, pasa de $2.75 (3 leads) a **$7.59 (+176.0%, leads 3→1)** — su peor CPL documentado hasta ahora.
4. **Subgasto simultáneo e inusual en las 4 campañas activas, rompiendo el patrón reciente de sobregasto.** SLV 94.9%, COL 94.5%, GT 90.2%, PY **59.8%** — los días anteriores todas sobregastaban por encima del 100% (102%-116%); hoy ninguna llega al 100%, y PY se queda muy por debajo. Esto sugiere una caída en la fuerza de la subasta o en la disponibilidad de inventario, no solo peor conversión.
5. **CTR blendeado retrocede tras la mejora del día anterior:** 1.93% (ayer, final) → **1.76% hoy** (-0.17pp), sigue lejos del rango meta 3-4%. Caída en 3 de las 4 campañas activas: SLV 2.23%→1.44%, COL 2.27%→1.05%, PY 1.64%→0.99%; GT sube levemente (1.91%→1.99%).
6. **`ads_insights_anomaly_signal` vuelve a marcar fatiga de creativo, ahora solo en el ad set de GT** ("CP \| Advantage + Sugerencias \| OCT", ID `120257650564020211`) — el ad set de SLV (`120257650592100211`), flaggeado el día anterior, ya no aparece hoy en la alerta. La herramienta también señala de forma recurrente el ad set del evento "Cotiza en segundos" (`120258033286610211`, score de fatiga 0.32 "as of 2026-12-15") — ese ad set sigue en $0.00 de gasto desde hace 24 días, por lo que la señal no refleja actividad real reciente. `ads_get_errors` sobre la cuenta devolvió lista limpia (`[]`), sin errores de entrega o publicación — el deterioro no tiene una causa de configuración o bloqueo identificable con las herramientas disponibles.
7. **`ads_account_get_activity_logs` no registró ninguna entrada** en la ventana 2026-12-16 06:00 – 2026-12-17 06:00 UTC (día completo de la cuenta) — se re-confirma el noveno día consecutivo sin ningún cambio manual de presupuesto, targeting, copy o creativo desde el escalón de presupuesto del 09-dic. Ninguno de los retrocesos de campaña (SLV, GT, COL, PY) tiene una causa de configuración identificable con las herramientas disponibles.
8. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 16º día; SLV desde el 25-nov, 23º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia — "Cotiza en segundos" lleva ya 24 días consecutivos en $0.00 de gasto.
9. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Investigar con el equipo por qué COL y PY cerraron el día en cero leads simultáneamente** — primera vez que ocurre con dos campañas a la vez — revisar targeting y creativo de ambas antes de la próxima rutina.
- [ ] **Actuar sobre la fatiga de creativo detectada en el ad set de GT** ("CP \| Advantage + Sugerencias \| OCT", ID `120257650564020211`) — rotar creativo, variar formatos (estático/video/carrusel) y considerar ampliar audiencia, siguiendo la recomendación de `ads_insights_anomaly_signal`.
- [ ] **Confirmar si el subgasto simultáneo en las 4 campañas activas** (59.8%-94.9% del presupuesto, rompiendo el patrón de sobregasto reciente) refleja menor fuerza de subasta o un problema de entrega — revisar la pestaña de diagnóstico en Ads Manager.

### Corto plazo
- [ ] Dar seguimiento al retroceso de SLV (CPL $2.75→$7.59) y GT (CPL $5.81→$8.12) para distinguirlo de variación normal de subasta vs. una tendencia real a la baja.
- [ ] Dar seguimiento al CTR blendeado (1.76%, retrocede tras la mejora del 15-dic) para confirmar si la caída de hoy es puntual o el inicio de una nueva tendencia.

### Mediano plazo
- [ ] Seguir trabajando el CTR general de la cuenta con pruebas A/B de creativo, priorizando CTR antes de CPL según los principios del proyecto.
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 13 campañas históricas pausadas restantes.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad, y confirmar si la señal de fatiga de creativo en "Cotiza en segundos" sigue siendo relevante dado su gasto nulo.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`time_range={"since":"2026-12-16","until":"2026-12-16"}`, ejecutado a las ~13:05 UTC del 2026-12-17 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-16 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó el total a nivel cuenta (`level=ad_account`) contra la suma de las 4 campañas con gasto: coinciden exactamente (gasto $60.52, impresiones 8,601, clicks 151, 6 leads, CPL $10.09).
- Los presupuestos diarios por campaña no se devolvieron como campo en esta consulta (API); se mantienen los últimos valores confirmados en reportes anteriores ($45 GT, $8 SLV/COL/PY), respaldados por 0 cambios manuales registrados en `ads_account_get_activity_logs` durante el período.
- **Dato preliminar ya publicado para este período:** [[Daily notes/2026-12-17 - Resumen del Dia]], generada por una rutina distinta ("Daily Summary", con su propio historial de commits y horario de ejecución, ~05:51 UTC) bajo el nombre de archivo de su propia fecha de ejecución. Sus cifras casi finales (gasto $59.54, impresiones 8,405, clicks 150, CTR 1.78%, 6 leads, CPL $9.92) coinciden de cerca con los datos finales de este reporte, con el drift al alza menor y esperado en gasto/impresiones/clicks (leads se mantuvo igual en 6).
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`, siempre un solo archivo en `Reports/`). El archivo de `Daily notes/` para este período ya existe bajo otro nombre (ver punto anterior), publicado por una rutina distinta con su propio calendario; esta rutina no lo sobrescribe para no destruir esa documentación histórica.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Se verificó `ads_account_get_activity_logs` (rango 2026-12-16 06:00 – 2026-12-17 06:00 UTC): **0 entradas**.
- Repositorio: al iniciar esta rutina, `HEAD` estaba detached en `9a42367` ("Add Daily Summary - 2026-12-17"), 2 commits por delante de la rama local `main` (que apuntaba a `ba22713`). Se sincronizó con `git checkout main` + `merge --ff-only` contra `origin/main` (fast-forward limpio, sin pérdida de trabajo ni conflictos).

---

## 🔗 Enlaces

- [[Daily notes/2026-12-17 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), ahora confirmada con los datos finales de este reporte.
- [[Reports/2026-12-15 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-16
**Próxima revisión:** 2026-12-18

Tags: #daily-note #performance #meta-ads #octopus
