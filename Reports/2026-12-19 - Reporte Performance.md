---
date: 2026-12-19
report-type: Daily
period: 2026-12-19
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-19

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-19 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-20, datos finales (`time_range` explícito `2026-12-19`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 1 pausada todo el día + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$6.83** | $6-7 | 🟢 Dentro del rango meta — mejor CPL desde el 17-dic, -11.6% vs. ayer ($7.73) |
| CTR | 2.05% | 3-4% | 🔴 Bajo meta — mejora +0.15pp vs. ayer (1.90%), sigue lejos del piso de 3% |
| Leads Totales | 8 | 4-5/día | 🟢 Por encima de meta, igual que ayer (8) |
| Gasto Total | $54.67 | — | 🟢 -11.6% vs. ayer ($61.82) — mismo número de leads con menos gasto |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 6,137 | — | 🔴 -27.1% vs. ayer (8,420) |
| Clicks | 126 | — | 🔴 -21.3% vs. ayer (160) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **El CPL blendeado se recupera con fuerza y vuelve a quedar dentro del rango meta, revirtiendo el retroceso del 18-dic.** Baja a **$6.83** (-11.6% vs. ayer), con menos gasto y el mismo número de leads (8) — una combinación favorable. **GT | Odoo | CP | Servicios**, responsable del retroceso de días anteriores, mejora con fuerza (CPL $11.28→$8.74, leads 4→5) y por primera vez en varios días `ads_insights_anomaly_signal` no marca fatiga de creativo en su ad set. Pero aparece un hallazgo nuevo y preocupante: **COL | Odoo | CP | Servicios** se desploma de ser el mejor ad set del día anterior a **cero leads** hoy, con la caída de CTR más fuerte del período reciente. SLV tiene su mejor día del período. PY sigue pausada (tercer día completo) y no hubo cambios manuales registrados hoy. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $7.06 | 88.3% | 1,055 | 26 | 2.46% | 3 | **$2.35** |
| 2 | 🟡 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $43.68 | 97.1% | 4,721 | 97 | 2.05% | 5 | **$8.74** |
| 3 | 🔴 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $3.93 | 49.1% | 361 | 3 | 0.83% | 0 | — (0 leads, sin conversión) |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic 10:05 AM, Sebas Tenjo) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (3er día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (19º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (19º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (26º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (27º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**GT concentra el 79.9% del gasto de la cuenta hoy ($43.68 de $54.67) y el 62.5% de los leads (5 de 8)** — sigue siendo el CPL individual más alto de las 3 campañas activas, pero el ratio gasto/lead mejora frente a ayer (ayer: 73.0% del gasto por solo 50% de los leads).

**Resto de la cuenta:** 17 campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados vía API (campo `daily_budget`): $45 GT, $8 SLV/COL/PY — sin cambios.

---

## 💡 Insights Clave y Análisis

1. **El CPL blendeado se recupera con fuerza y vuelve a entrar dentro del rango meta de $6-7.** Baja de $7.73 (final, 18-dic) a **$6.83 (-11.6%)**, con **menos gasto** (-11.6%, $61.82→$54.67) y el **mismo número de leads** (8) — se gastó menos para el mismo resultado. CTR también mejora: 1.90%→**2.05% (+0.15pp)**, aunque sigue lejos del piso meta de 3%.
2. **GT, responsable del retroceso de ayer, se recupera con fuerza.** Pasa de $11.28 (4 leads) a **$8.74 (-22.5%, leads 4→5)**, con CTR mejorando de 1.76% a 2.05%. Sigue siendo el CPL individual más alto de las 3 campañas activas, pero ya no duplica al resto como en el reporte anterior.
3. **Primera vez en varios días que `ads_insights_anomaly_signal` no marca ninguna anomalía en la cuenta** (ni fatiga de creativo, ni solapamiento de subasta, ni audiencia estrecha) — en particular, el ad set de GT (`120257650564020211`, "CP \| Advantage + Sugerencias \| OCT") venía siendo señalado por fatiga de creativo durante cuatro reportes consecutivos, incluyendo un score explícito de 0.32/1 en el reporte anterior. Esto coincide con la recuperación de CPL de GT descrita en el punto anterior; vale la pena confirmar en los próximos días si la mejora se sostiene antes de dar el problema por resuelto.
4. **Hallazgo nuevo y preocupante: COL se desploma de ser el mejor ad set del reporte anterior a cero leads hoy.** Pasa de CPL $3.77 (2 leads, CTR 2.70%) a **0 leads** con solo 3 clicks sobre 361 impresiones (**CTR 0.83%, -1.87pp**) — la caída de CTR más fuerte registrada en el período documentado reciente para cualquier ad set. El gasto también cae a $3.93 (49.1% del presupuesto de $8, vs. 94.1% ayer), señal de que el sistema de entrega está limitando la exposición ante la falta de respuesta. Sin cambios manuales registrados (activity log en 0 entradas) y sin anomalía detectada por la herramienta para este ad set específico, la causa no es operativa ni está aún capturada por las señales automáticas disponibles.
5. **SLV tiene su mejor día del período reciente.** CPL $4.59→**$2.35 (-48.8%)**, leads 2→3, CTR 2.14%→**2.46% (+0.32pp)**, con 88.3% de presupuesto consumido (vs. 114.8% ayer) — generó más leads gastando relativamente menos.
6. **Tercer día completo con PY pausada** (desde la pausa manual de Sebas Tenjo el 17-dic a las 10:05 AM) — cero actividad, cero gasto. `ads_account_get_activity_logs` sobre el rango completo del día de cuenta (2026-12-19 06:00 – 2026-12-20 06:00 UTC) devolvió **0 entradas**: sin cambios manuales nuevos, la pausa sigue vigente sin reactivación ni ajuste.
7. **`ads_get_errors` sobre la cuenta devolvió lista limpia (`[]`)**, sin errores de entrega o publicación — la caída de COL no tiene una causa técnica visible.
8. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 19º día; SLV desde el 25-nov, 26º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia — "Cotiza en segundos" lleva ya 27 días consecutivos en $0.00 de gasto.
9. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Investigar el desplome súbito de COL** (0 leads, CTR 0.83% vs. 2.70% ayer) — revisar el ad/creativo activo, posible fatiga no capturada aún por `ads_insights_anomaly_signal`, y si el sistema de entrega está limitando la exposición (gastó solo 49.1% del presupuesto vs. 94.1% ayer).
- [ ] **Confirmar con el equipo si se reactivará PY** (pausada desde el 17-dic 10:05 AM) — ya van 3 días completos sin actividad ni gasto.
- [ ] Monitorear si la ausencia de alerta de fatiga de creativo en el ad set de GT se sostiene en el próximo reporte antes de considerar resuelto el problema señalado durante cuatro días consecutivos.

### Corto plazo
- [ ] Dar seguimiento a si la mejora de SLV (CPL $2.35, CTR 2.46%) se sostiene o es variación puntual de subasta.
- [ ] Si COL no se recupera, evaluar redirigir parte de su presupuesto ($8/día) hacia SLV, que hoy es la campaña más eficiente de la cuenta.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 17 campañas históricas pausadas (incluyendo PY \| Odoo).
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`time_range={"since":"2026-12-19","until":"2026-12-19"}`, ejecutado a las ~13:05 UTC del 2026-12-20 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-19 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó el total a nivel cuenta (`level=ad_account`) contra la suma de las 3 ad sets activos: coinciden exactamente (gasto $54.67, impresiones 6,137, clicks 126, 8 leads, CPL $6.83).
- Presupuestos diarios por campaña confirmados directamente vía API en esta consulta (campo `daily_budget`): $45 GT, $8 SLV/COL/PY. Respaldado además por `ads_account_get_activity_logs`, que no registró ningún cambio de presupuesto, targeting ni status en el período.
- **Dato preliminar (casi final) ya publicado para este período:** [[Daily notes/2026-12-20 - Resumen del Dia]], generado por la rutina distinta "Daily Summary" (su propio historial de commits y horario de ejecución, ~05:50 UTC del 20-dic, bajo el nombre de archivo de su propia fecha de ejecución). Sus cifras casi finales (gasto $54.45, impresiones 6,078, clicks 124, CTR 2.04%, 8 leads, CPL $6.81) coinciden de cerca con los datos finales de este reporte; la diferencia es el drift al alza esperado en gasto/impresiones/clicks en los últimos ~10 minutos de cierre (leads se mantuvo igual en 8).
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`, siempre un solo archivo en `Reports/` desde que existe el historial del repositorio). El archivo de `Daily notes/` para este período ya existe bajo otro nombre (ver punto anterior), publicado por la rutina "Daily Summary" con su propio calendario y commits propios; esta rutina no lo sobrescribe para no destruir esa documentación histórica ni duplicar contenido con otra fuente de verdad.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Repositorio: `HEAD`/`main` local estaban 3 commits por detrás de `origin/main` al iniciar esta rutina ("Add Daily Summary - 2026-12-19", "Add Daily Performance Report - 2026-12-18", "Add Daily Summary - 2026-12-20"). Se sincronizó con `git checkout main` + fast-forward antes de escribir este archivo.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-20 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), ahora confirmada con los datos finales de este reporte.
- [[Reports/2026-12-18 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-19
**Próxima revisión:** 2026-12-21

Tags: #daily-note #performance #meta-ads #octopus
