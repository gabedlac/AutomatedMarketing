---
date: 2026-12-22
report-type: Daily
period: 2026-12-22
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-22

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-22 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-23, datos finales (`date_preset=yesterday` resuelto a `2026-12-22`, ejecutado a las ~13:15 UTC / ~07:15 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$16.27** | $6-7 | 🔴 Muy por encima de meta (+132.4% sobre el techo) — -8.1% vs. ayer ($17.71) |
| CTR | 1.76% | 3-4% | 🔴 Bajo meta — -0.15pp vs. ayer (1.91%), sigue lejos del piso de 3% |
| Leads Totales | 4 | 4-5/día | 🟢 Toca el piso de la meta por primera vez en varios días — +33.3% vs. ayer (3) |
| Gasto Total | $65.09 | — | 🔴 +22.5% vs. ayer ($53.12) — más gasto y algo más de leads, pero el CPL sigue disparado |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 8,585 | — | 🟢 +15.6% vs. ayer (7,428) |
| Clicks | 151 | — | 🟢 +6.3% vs. ayer (142) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟡 **Recuperación parcial confirmada con datos finales: los leads vuelven a tocar el piso de la meta (4) y el CPL mejora levemente, pero la cuenta vuelve a sobregastar presupuesto en las 3 campañas activas y el CPL sigue más del doble del techo de meta.** El CPL blendeado baja de $17.71 (final, 21-dic) a **$16.27 (-8.1%)** y los leads suben de 3 a **4 (+33.3%)**, aunque el gasto también sube con fuerza (+22.5%, $53.12→$65.09). **SLV vuelve a convertir (2 leads, mejor CPL del día: $4.77, dentro de meta)** tras el día en cero; **GT sostiene sus 2 leads pero con el peor CPL registrado en el período ($23.26)**, tercer día consecutivo de deterioro; **COL acumula su 2º día consecutivo sin ningún lead**, pese a seguir con el mejor CTR de las 3 campañas activas (2.09%) — el mismo desacople entre calidad de clic y conversión señalado en el reporte anterior. `ads_insights_anomaly_signal` no marcó ninguna anomalía y `ads_get_errors` no devolvió errores de entrega. `ads_account_get_activity_logs` registró una sola entrada: un cobro automático de Meta ("Account billed", $900.00 USD) — ningún cambio manual de presupuesto, targeting, copy o creativo. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.54 | 119.3% | 1,316 | 21 | 1.60% | 2 | **$4.77** (dentro de meta $6-7) |
| 2 | 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $46.52 | 103.4% | 6,312 | 110 | 1.74% | 2 | **$23.26** (peor CPL del período, 3er día consecutivo empeorando) |
| 3 | 🟡 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.03 | 112.9% | 957 | 20 | **2.09%** (mejor CTR del día) | 0 | **n/a (sin leads, 2º día consecutivo)** |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic 10:05 AM, Sebas Tenjo) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (7º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (23º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (23º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (31º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (31º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**GT concentra el 71.5% del gasto de la cuenta hoy ($46.52 de $65.09) pero solo el 50% de los leads (2 de 4)** — es la campaña con el presupuesto más alto y el peor CPL, mientras que SLV, con menos de la quinta parte del gasto de GT, iguala su volumen de leads a una fracción del costo.

**Las 3 campañas activas vuelven a sobregastar su presupuesto diario (103.4%-119.3%)**, revirtiendo por completo el subgasto simultáneo atípico documentado en el reporte del día anterior (63.4%-92.2%) — la cuenta regresa a su patrón histórico habitual.

**Resto de la cuenta:** 18 campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados vía campañas y reportes anteriores: $45 GT, $8 SLV/COL/PY — sin cambios.

---

## 💡 Insights Clave y Análisis

1. **Recuperación parcial confirmada con datos finales: los leads vuelven a tocar el piso de la meta (4/día) y el CPL mejora, pero el gasto sube con fuerza y el CPL sigue muy por encima de meta.** El CPL blendeado baja de $17.71 (final, 21-dic) a **$16.27 (-8.1%)**, los leads suben de 3 a **4 (+33.3%)**, impresiones +15.6% (7,428→8,585), clicks +6.3% (142→151), pero el gasto sube **+22.5%** (53.12→65.09) — la cuenta gasta más para apenas recuperar el piso de la meta de leads, y el CPL final es incluso un poco peor que la estimación casi-final publicada ayer en [[Daily notes/2026-12-23 - Resumen del Dia]] ($16.06 estimado vs. **$16.27 final**, +1.3% de drift de cierre).
2. **Las 3 campañas activas vuelven a sobregastar su presupuesto diario (103.4%-119.3%)**, revirtiendo el subgasto simultáneo atípico documentado en el reporte anterior (63.4%-92.2%, primera vez que ocurría) — el regreso al patrón histórico de sobregasto coincide con la recuperación parcial de leads, reforzando la hipótesis de que la caída previa fue un evento de subasta/audiencia puntual.
3. **SLV \| Odoo es la gran sorpresa positiva, confirmada con datos finales:** pasa de 0 leads (21-dic) a 2 leads con el mejor CPL de las 3 campañas (**$4.77**, dentro del rango de meta $6-7) — la única campaña activa que hoy cumple la meta de CPL, pese a representar solo el 14.7% del gasto de la cuenta.
4. **COL \| Odoo acumula su 2º día consecutivo sin generar ningún lead** (21-dic: 0 leads, CTR 3.61%; 22-dic: 0 leads, CTR 2.09%, de nuevo el mejor CTR de las 3 campañas activas). Dos días seguidos de buen CTR relativo sin ninguna conversión deja de ser un dato aislado — sugiere revisar el formulario de leads o la calidad de audiencia de COL específicamente, no solo tratarlo como ruido de un día.
5. **GT \| Odoo, que concentra el mayor gasto de la cuenta (71.5% de $65.09), registra su peor CPL del período documentado por tercer día consecutivo de deterioro:** ~$6.69 (20-dic) → $13.84 (21-dic) → **$23.26 (22-dic, hoy)**, mientras sostiene el mismo volumen de leads (2-3/día) y presupuesto ($45/día). Es la única de las 3 que convierte todos los días, pero a un costo cada vez mayor — amerita revisión prioritaria de creativo/targeting dado el peso que representa en el gasto total.
6. **`ads_insights_anomaly_signal` no detectó ninguna anomalía a nivel cuenta** (sin solapamiento de subasta, fatiga de creativo ni audiencia estrecha) y **`ads_get_errors` devolvió lista limpia (`[]`)**, sin errores de entrega o publicación bloqueantes. El deterioro sostenido de GT **no tiene una causa técnica identificable** con las herramientas disponibles.
7. **`ads_account_get_activity_logs` registró una sola entrada en las 24h de cuenta (2026-12-22 06:00 – 2026-12-23 06:00 UTC): un cobro automático de Meta ("Account billed", $900.00 USD, 22-dic ~22:43 hora de cuenta)** — el mismo evento ya documentado en [[Daily notes/2026-12-23 - Resumen del Dia]]. Ningún cambio manual de presupuesto, targeting, copy o creativo por parte del equipo.
8. **Séptimo día completo con PY pausada** (desde la pausa manual de Sebas Tenjo el 17-dic a las 10:05 AM) — cero actividad, cero gasto. Sin cambios manuales nuevos registrados.
9. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 23º día; SLV desde el 25-nov, 31º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia — "Cotiza en segundos" lleva ya 31 días consecutivos en $0.00 de gasto.
10. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Revisar prioritariamente el deterioro sostenido de CPL en GT \| Odoo** — tercer día consecutivo empeorando ($6.69 → $13.84 → $23.26) pese a mantener leads estables; es la campaña de mayor presupuesto de la cuenta (71.5% del gasto de hoy) y amerita revisión de creativo/targeting antes que las demás.
- [ ] **Investigar por qué COL \| Odoo lleva ya 2 días consecutivos sin generar ningún lead**, pese a tener el mejor CTR de las 3 campañas ambos días — posible problema en el formulario de leads, la landing o la calidad del tráfico entrante, ya no parece un evento aislado de un solo día.
- [ ] **Dar seguimiento a si SLV sostiene su buen desempeño de hoy** (CPL $4.77, 2 leads, única que cumple meta) o si fue un repunte puntual tras el día en cero.

### Corto plazo
- [ ] Confirmar si el regreso al sobregasto de presupuesto (103.4%-119.3% en las 3 campañas) se mantiene en el próximo reporte o si vuelve a aparecer el subgasto atípico documentado ayer.
- [ ] Verificar manualmente en Ads Manager la señal de fatiga de creativo (score 0.32/1, fecha "as of" sin actualizar en varias rutinas) sobre el ad set del evento "Cotiza en segundos" (`120258033286610211`) — descartar si es un valor estático no recalculado.
- [ ] Confirmar con el equipo si se reactivará PY (pausada desde el 17-dic 10:05 AM) — ya van 7 días completos sin actividad ni gasto.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 18 campañas históricas pausadas (incluyendo PY \| Odoo).
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia — "Cotiza en segundos" lleva ya 31 días consecutivos sin gasto.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, resuelto a `2026-12-22`, ejecutado a las ~13:15 UTC del 2026-12-23 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-22 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó el total a nivel cuenta (`level=ad_account`) contra la suma de las 3 campañas activas con gasto: coinciden exactamente (gasto $65.09, 4 leads, 8,585 impresiones, 151 clicks).
- **Drift menor frente al dato preliminar/casi final ya publicado:** [[Daily notes/2026-12-23 - Resumen del Dia]], generado por la rutina distinta "Daily Summary" (~05:50-05:52 UTC del 23-dic, ~8-10 minutos antes del cierre de cuenta). Sus cifras casi finales (gasto $64.22, impresiones 8,456, clicks 148, CTR 1.75%, 4 leads, CPL $16.06) difieren levemente de los datos finales de este reporte (gasto final +1.4% más alto, impresiones +1.5%, clicks +2.0%, CPL final +1.3% peor aún) — drift normal y menor, en la dirección habitual (las cifras finales suelen ser levemente más altas que las casi-finales).
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`, siempre un solo archivo en `Reports/`) y con la nota explícita dejada en [[Reports/2026-12-21 - Reporte Performance]]. El archivo de `Daily notes/` para este período (2026-12-22) ya existe bajo el nombre `Daily notes/2026-12-23 - Resumen del Dia.md`, publicado por la rutina separada "Daily Summary" con su propio calendario y commits propios; esta rutina no crea un archivo adicional en `Daily notes/` para no duplicar ni entrar en conflicto con esa documentación ya existente.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- **Higiene de repositorio al iniciar esta rutina:** el checkout local estaba en HEAD detached, 3 commits por delante de `main` local (incluyendo `Add Daily Summary - 2026-12-23`, `Add Daily Performance Report - 2026-12-21` y `Add Daily Summary - 2026-12-22`). Se corrigió haciendo fast-forward de `main` a esos commits (`git checkout main && git merge --ff-only`); al hacer `git push`, el remoto ya tenía esos commits (`Everything up-to-date`), confirmando que solo el checkout local de este contenedor estaba desactualizado y que `origin/main` ya estaba correcto. Sin pérdida de historial.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-23 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), ahora confirmada —con drift menor— por los datos finales de este reporte.
- [[Reports/2026-12-21 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-22
**Próxima revisión:** 2026-12-24

Tags: #daily-note #performance #meta-ads #octopus
