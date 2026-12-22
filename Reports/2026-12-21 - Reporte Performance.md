---
date: 2026-12-21
report-type: Daily
period: 2026-12-21
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-21

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-21 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-22, datos finales (`time_range` explícito `2026-12-21`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$17.71** | $6-7 | 🔴 Muy por encima de meta (+153% sobre el techo) — +216.8% vs. ayer ($5.59) |
| CTR | 1.91% | 3-4% | 🔴 Bajo meta — -0.11pp vs. ayer (2.02%), sigue lejos del piso de 3% |
| Leads Totales | 3 | 4-5/día | 🔴 Bajo meta — -75.0% vs. ayer (12), peor día del período reciente documentado |
| Gasto Total | $53.12 | — | 🟡 -20.7% vs. ayer ($67.03) — menos gasto, pero los leads caen mucho más rápido |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 7,428 | — | 🔴 -13.1% vs. ayer (8,548) |
| Clicks | 142 | — | 🔴 -17.9% vs. ayer (173) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🔴 **Caída fuerte y generalizada en toda la cuenta: el peor día de leads y de CPL del período reciente documentado — confirmado ahora con datos finales, incluso algo peor que la estimación casi-final.** El CPL blendeado se dispara de $5.59 (final, 20-dic) a **$17.71 (+216.8%)** y los leads caen de 12 a **3 (-75.0%)**, pese a **menos gasto** (-20.7%). **SLV y COL caen a cero leads cada una** (venían de 3 y 2 respectivamente), mientras que **GT sigue siendo la única campaña que genera leads (las 3)**, pero duplicando su CPL habitual ($6.69→$13.84). Caso particular: **COL tuvo el mejor CTR de las 3 campañas activas (3.61%) sin convertir ningún lead** — un desacople entre calidad de clic y calidad de conversión que amerita revisión de landing/formulario, no solo de exposición del anuncio. `ads_insights_anomaly_signal` no marcó ninguna anomalía y `ads_get_errors` no devolvió errores de entrega: la caída no tiene causa técnica identificable con las herramientas disponibles. No hubo cambios manuales registrados (`ads_account_get_activity_logs`: 0 entradas). Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $41.51 | 92.2% | 5,767 | 102 | 1.77% | 3 | **$13.84** |
| 2 | 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $6.54 | 81.75% | 1,079 | 19 | 1.76% | 0 | **n/a (sin leads)** |
| 3 | 🟡 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $5.07 | 63.4% | 582 | 21 | **3.61%** | 0 | **n/a (sin leads, pese al mejor CTR del día)** |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic 10:05 AM, Sebas Tenjo) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (6º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (22º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (22º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (30º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (30º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**GT concentra el 78.2% del gasto de la cuenta hoy ($41.51 de $53.12) y el 100% de los leads (3 de 3)** — es la única campaña que convirtió, mientras que SLV y COL sumaron $11.61 de gasto combinado (21.9% del total) sin generar ningún lead.

**Primera vez en el período documentado que las 3 campañas activas subgastan su presupuesto diario simultáneamente** (GT 92.2%, SLV 81.75%, COL 63.4%) — en los días anteriores, al menos una (normalmente las 3) sobregastaba su tope (104-130%). El cambio de patrón de pacing coincide con el peor día de leads del período.

**Resto de la cuenta:** 18 campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados vía campañas y reportes anteriores: $45 GT, $8 SLV/COL/PY — sin cambios.

---

## 💡 Insights Clave y Análisis

1. **Caída marcada y generalizada en toda la cuenta: el peor día de leads y de CPL del período reciente documentado — ahora confirmado con datos finales.** El CPL blendeado se dispara de $5.59 (final, 20-dic) a **$17.71 (+216.8%)** y los leads caen de 12 a **3 (-75.0%)**, pese a **menos gasto** (-20.7%, $67.03→$53.12): impresiones -13.1% (8,548→7,428), clicks -17.9% (173→142), CTR -0.11pp (2.02%→1.91%). El dato final es incluso levemente peor que la estimación casi-final publicada ayer en [[Daily notes/2026-12-22 - Resumen del Dia]] (+210.4% estimado vs. **+216.8% final**).
2. **Primera vez en el período que las 3 campañas activas subgastan su presupuesto diario simultáneamente** (GT 92.2%, SLV 81.75%, COL 63.4%) — en los días anteriores documentados, al menos una (y normalmente las 3) sobregastaba su tope (104-130%). El patrón de pacing se invirtió el mismo día en que colapsaron los leads.
3. **SLV y COL \| Odoo caen a cero leads cada una**, viniendo de 3 y 2 leads respectivamente el día anterior (final, 20-dic). Para COL es particularmente llamativo: su CTR de hoy (**3.61%**) es el mejor de las 3 campañas activas, pero no generó ningún lead — los clicks no se tradujeron en conversión, a diferencia de rutinas anteriores donde buen CTR y buen CPL iban de la mano. Esto apunta a revisar la calidad del formulario/landing, no solo la exposición del anuncio.
4. **GT, que concentra el mayor gasto de la cuenta (78.2% de $53.12), también empeora con fuerza:** leads se mantienen en 3 (igual que ayer), pero CPL sube de $6.69 a **$13.84 (+106.9%)**, CTR retrocede de 1.91% a 1.77% (comparado contra el dato final de ayer). Es la única de las 3 que sigue generando leads, pero a más del doble de costo.
5. **`ads_insights_anomaly_signal` no detectó ninguna anomalía a nivel cuenta** (sin solapamiento de subasta, fatiga de creativo ni audiencia estrecha) y **`ads_get_errors` devolvió lista limpia (`[]`)**, sin errores de entrega o publicación bloqueantes. La caída **no tiene una causa técnica identificable** con las herramientas disponibles — ni error, ni anomalía marcada por el sistema, ni cambio manual (`ads_account_get_activity_logs`: 0 entradas en el rango completo del día de cuenta, 2026-12-21 06:00 – 2026-12-22 06:00 UTC).
6. **Persiste la señal aislada de fatiga de creativo (score 0.32/1, "as of 2026-12-20") sobre el ad set del evento "Cotiza en segundos..."** (`120258033286610211`, sin gasto ni leads propios, 30º día consecutivo sin actividad) — mismo valor numérico reportado en rutinas anteriores con fechas "as of" distintas, lo que refuerza la sospecha de que es un dato estático no recalculado. Relevancia práctica dudosa dado que el ad set no tiene actividad propia, pero sigue pendiente de descartar manualmente.
7. **Sexto día completo con PY pausada** (desde la pausa manual de Sebas Tenjo el 17-dic a las 10:05 AM) — cero actividad, cero gasto. Sin cambios manuales nuevos registrados.
8. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 22º día; SLV desde el 25-nov, 30º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia — "Cotiza en segundos" lleva ya 30 días consecutivos en $0.00 de gasto.
9. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Escalar la caída de -75% en leads y +216.8% en CPL** — sin causa de configuración, error o anomalía detectada; si persiste un segundo día consecutivo, avisar a Sebas Tenjo y considerar pausa táctica o ajuste de presupuesto mientras se investiga.
- [ ] **Revisar manualmente por qué COL tuvo el mejor CTR del día (3.61%) sin generar ningún lead** — posible problema en el formulario de leads, en la landing o en la calidad del tráfico entrante, no solo en la exposición del anuncio. Mismo patrón a confirmar en SLV (0 leads, CTR 1.76%).
- [ ] **Dar seguimiento a si el subgasto simultáneo de las 3 campañas activas (63-92% de presupuesto) se repite** — primera vez documentada que las 3 subgastan a la vez, coincidiendo con el peor día de leads del período.

### Corto plazo
- [ ] Confirmar si GT sostiene su rol como única fuente de leads de la cuenta o si también cae en el próximo reporte.
- [ ] Verificar manualmente en Ads Manager la señal de fatiga de creativo (score 0.32/1) sobre el ad set del evento "Cotiza en segundos" (`120258033286610211`) — descartar si es un valor estático no recalculado.
- [ ] Confirmar con el equipo si se reactivará PY (pausada desde el 17-dic 10:05 AM) — ya van 6 días completos sin actividad ni gasto.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 18 campañas históricas pausadas (incluyendo PY \| Odoo).
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`time_range={"since":"2026-12-21","until":"2026-12-21"}`, ejecutado a las ~13:05 UTC del 2026-12-22 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-21 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó el total a nivel cuenta (`level=ad_account`) contra la suma de las 3 campañas activas con gasto: coinciden exactamente (gasto $53.12, 3 leads).
- **Drift menor frente al dato preliminar/casi final ya publicado:** [[Daily notes/2026-12-22 - Resumen del Dia]], generado por la rutina distinta "Daily Summary" (~05:52 UTC del 22-dic, ~8-9 minutos antes del cierre de cuenta). Sus cifras casi finales (gasto $52.05, impresiones 7,288, clicks 137, CTR 1.88%, 3 leads, CPL $17.35) difieren levemente de los datos finales de este reporte (gasto final +2.1% más alto, impresiones +1.9%, clicks +3.6%, CPL final +2.1% peor aún) — drift normal y menor al de reportes anteriores, en la dirección habitual (las cifras finales suelen ser levemente más altas que las casi-finales).
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`, siempre un solo archivo en `Reports/` desde que existe el historial del repositorio) y con la nota explícita dejada en [[Reports/2026-12-20 - Reporte Performance]]. El archivo de `Daily notes/` para este período (2026-12-21) ya existe bajo el nombre `Daily notes/2026-12-22 - Resumen del Dia.md`, publicado por la rutina separada "Daily Summary" con su propio calendario y commits propios; esta rutina no crea un archivo adicional en `Daily notes/` para no duplicar ni entrar en conflicto con esa documentación ya existente (que además usa el nombre de archivo sin tilde, "Dia", mientras que la instrucción de esta rutina pedía "Día" con tilde — otra razón para no generar un archivo paralelo con nombre ligeramente distinto sobre el mismo período).
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Repositorio: `HEAD`/`main` local estaban sincronizados con `origin/main` al iniciar esta rutina, sin commits pendientes de push.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-22 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), ahora confirmada —con drift menor— por los datos finales de este reporte.
- [[Reports/2026-12-20 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-21
**Próxima revisión:** 2026-12-23

Tags: #daily-note #performance #meta-ads #octopus
