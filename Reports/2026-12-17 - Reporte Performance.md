---
date: 2026-12-17
report-type: Daily
period: 2026-12-17
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-17

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-17 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-18, datos finales (`time_range` explícito `2026-12-17`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 1 pausada a media mañana + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$5.06** | $6-7 | 🟢 Por debajo de meta — mejor CPL desde el escalón de presupuesto del 09-dic (anterior mejor: $5.52 del 12-dic), -49.8% vs. ayer ($10.09) |
| CTR | 1.84% | 3-4% | 🔴 Bajo meta — leve mejora, +0.08pp vs. ayer (1.76%), sigue lejos del piso de 3% |
| Leads Totales | 14 | 4-5/día | 🟢 Muy por encima de meta — mejor día de leads desde el escalón del 09-dic (anterior máximo: 13 del 15-dic), +133.3% vs. ayer (6) |
| Gasto Total | $70.85 | — | 🟡 +17.1% vs. ayer ($60.52) |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 9,931 | — | 🟢 +15.5% vs. ayer (8,601) |
| Clicks | 183 | — | 🟢 +21.2% vs. ayer (151) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **Fuerte recuperación general y, por primera vez en 9+ días, un cambio manual real en la cuenta: el equipo pausó la campaña PY a media mañana.** El CPL blendeado cae a **$5.06** (-49.8% vs. ayer), su mejor nivel desde el escalón de presupuesto del 09-dic, mientras los leads casi se triplican (6→14, +133.3%) con mejoras simultáneas en las 4 campañas que tuvieron actividad. El evento es la pausa manual de **PY | Odoo | CP | Servicios**, ejecutada por Sebas Tenjo a las 10:05 AM (hora de cuenta) vía Power Editor — rompe la racha de inactividad manual documentada en los reportes anteriores y llega justo después de que PY cerrara días previos en cero leads. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 PY \| Odoo \| CP \| Servicios | **PAUSADA hoy a las 10:05 AM** (por Sebas Tenjo, Power Editor) | $8 | $2.41 | 30.1%* | 351 | 8 | 2.28% | 1 | **$2.41** |
| 2 | 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $8.65 | 108.1% | 1,260 | 25 | 1.98% | 2 | **$4.33** |
| 3 | 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $10.32 | 129.0% | 994 | 14 | 1.41% | 2 | **$5.16** |
| 4 | 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $49.47 | 109.9% | 7,326 | 136 | 1.86% | 9 | **$5.50** |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (17º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (17º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (24º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (25º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

*\* PY se pausó a media mañana; su % de presupuesto (30.1%) corresponde solo a las horas en que estuvo activa, no es comparable directamente con el % de un día completo.*

**Primera vez en el período documentado que las 4 campañas con actividad del día (PY, SLV, COL, GT) cierran con CPL por debajo del rango meta de $6-7 al mismo tiempo**, y las 3 que corrieron el día completo (SLV, COL, GT) sobregastan presupuesto (108%-129%), revirtiendo el subgasto simultáneo documentado el día anterior (59.8%-94.9%).

**Resto de la cuenta:** 17 campañas adicionales PAUSED sin gasto ni actividad, confirmadas vía `ads_get_ad_entities` (COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales) más la campaña PY \| Odoo pausada hoy. Presupuestos diarios confirmados directamente vía API en esta consulta (campo `daily_budget`): $45 GT, $8 SLV/COL/PY — sin cambios.

---

## 💡 Insights Clave y Análisis

1. **Primer cambio manual real en la cuenta desde el escalón de presupuesto del 09-dic: el equipo pausó la campaña PY.** `ads_account_get_activity_logs` registra **1 entrada** en la ventana 2026-12-17 06:00 – 2026-12-18 06:00 UTC: **Sebas Tenjo** pausó `PY | Odoo | CP | Servicios` (`120257526128330211`) a las **10:05 AM** (hora de cuenta) vía Power Editor (Active → Inactive). Rompe la racha de inactividad manual documentada en los reportes de los días anteriores, y llega justo después de que la rutina del 16-dic señalara que PY había cerrado días consecutivos sin ningún lead — parece una respuesta directa a esa recomendación.
2. **PY generó su mejor CPL individual documentado ($2.41, 1 lead) justo antes de pausarse**, en apenas $2.41 de gasto (351 impresiones, 8 clicks, CTR 2.28% — el más alto de las 4 campañas con actividad hoy). Esto plantea la pregunta de si la pausa fue prematura o si el equipo ya contaba con esta información al decidir.
3. **El CPL blendeado cae con fuerza y marca el mejor resultado desde el escalón de presupuesto del 09-dic.** Baja de $10.09 (ayer, final) a **$5.06 (-49.8%)**, por debajo del rango meta $6-7 por primera vez desde el $5.98 del 15-dic, y mejor que cualquier día documentado desde el 09-dic (anterior mejor: $5.52 del 12-dic). Sigue por encima del mínimo histórico absoluto del período completo ($1.98, 04-dic).
4. **El salto de leads (6→14, +133.3%) es el mejor día desde el escalón del 09-dic** (anterior máximo: 13 del 15-dic) y, a diferencia de rebotes anteriores impulsados por una sola campaña, ocurre con mejora simultánea en las 4 campañas con actividad: SLV 1→2, GT 5→9, COL 0→2, PY 0→1 (parcial).
5. **Las 3 campañas que corrieron el día completo sobregastan presupuesto (108%-129%), revirtiendo el subgasto simultáneo de ayer (59.8%-94.9%).** COL lidera el sobregasto con 129.0% ($10.32 de $8), seguida de GT (109.9%) y SLV (108.1%) — señal de que la fuerza de subasta/disponibilidad de inventario se recuperó tras la caída del día anterior.
6. **CTR blendeado mejora levemente pero sigue muy por debajo de meta:** 1.76% (ayer) → **1.84% hoy** (+0.08pp), lejos del rango objetivo 3-4%. Mixto por campaña: SLV baja 1.47%→1.98% (mejora), COL 1.07%→1.41% (mejora), PY 1.01%→2.28% (mejora, parcial), pero **GT retrocede levemente** 2.03%→1.86% pese a generar más leads.
7. **`ads_insights_anomaly_signal` mantiene la alerta de fatiga de creativo únicamente en el ad set de GT** ("CP \| Advantage + Sugerencias \| OCT", ID `120257650564020211`) — el mismo ad set señalado en el reporte anterior, y el único cuyo CTR retrocede hoy pese al buen desempeño general de la cuenta. `ads_get_errors` sobre la cuenta devolvió lista limpia (`[]`), sin errores de entrega o publicación.
8. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 17º día; SLV desde el 25-nov, 24º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia — "Cotiza en segundos" lleva ya 25 días consecutivos en $0.00 de gasto.
9. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Confirmar con el equipo la razón y el resultado esperado de la pausa manual de PY** (10:05 AM, 17-dic, por Sebas Tenjo) — evaluar si conviene reactivarla con ajustes de creativo/targeting, dado que cerró el día con su mejor CPL individual documentado ($2.41) justo antes de desactivarse.
- [ ] **Actuar sobre la fatiga de creativo que persiste en el ad set de GT** ("CP \| Advantage + Sugerencias \| OCT", ID `120257650564020211`) — es la única campaña activa cuyo CTR retrocedió hoy; rotar creativo y variar formatos (estático/video/carrusel) siguiendo la recomendación de `ads_insights_anomaly_signal`.
- [ ] **Evaluar un ajuste de presupuesto al alza en SLV, COL y GT**, dado que las 3 sobregastan de forma simultánea (108%-129%) con el mejor CPL blendeado desde el 09-dic — podría haber margen para escalar sin perder eficiencia.

### Corto plazo
- [ ] Monitorear si la cuenta sostiene el CPL de $5.06 y los 14 leads con solo 3 campañas activas de leads (tras la pausa de PY), o si el resultado de hoy fue una fluctuación puntual de subasta.
- [ ] Dar seguimiento al retroceso de CTR en GT (2.03%→1.86%) para confirmar si está relacionado con la fatiga de creativo señalada.

### Mediano plazo
- [ ] Seguir trabajando el CTR general de la cuenta con pruebas A/B de creativo, priorizando CTR antes de CPL según los principios del proyecto.
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 17 campañas históricas pausadas (incluyendo ahora PY \| Odoo).
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad — "Cotiza en segundos" ya lleva 25 días consecutivos en $0.00.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`time_range={"since":"2026-12-17","until":"2026-12-17"}`, ejecutado a las ~13:05 UTC del 2026-12-18 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-17 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó el total a nivel cuenta (`level=ad_account`) contra la suma de las 4 ad sets con actividad (incluyendo PY parcial): coinciden exactamente (gasto $70.85, impresiones 9,931, clicks 183, 14 leads, CPL $5.06).
- PY quedó con `effective_status=CAMPAIGN_PAUSED` tras la pausa manual, por lo que no aparece al filtrar por `effective_status=ACTIVE`; sus datos se obtuvieron en una consulta adicional filtrando por `campaign.id`, confirmando que generó actividad únicamente antes de pausarse.
- Presupuestos diarios por campaña confirmados directamente vía API en esta consulta (campo `daily_budget`): $45 GT, $8 SLV/COL/PY. Respaldado además por **1 único cambio** registrado en `ads_account_get_activity_logs` para el período (la pausa de PY) — ningún cambio de presupuesto.
- **Dato preliminar ya publicado para este período:** [[Daily notes/2026-12-18 - Resumen del Dia]], generada por una rutina distinta ("Daily Summary", con su propio historial de commits y horario de ejecución, ~05:51 UTC) bajo el nombre de archivo de su propia fecha de ejecución. Sus cifras casi finales (gasto $70.04, impresiones 9,770, clicks 182, CTR 1.86%, 14 leads, CPL $5.00) coinciden de cerca con los datos finales de este reporte, con el drift al alza menor y esperado en gasto/impresiones/clicks (leads se mantuvo igual en 14).
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`, siempre un solo archivo en `Reports/`). El archivo de `Daily notes/` para este período ya existe bajo otro nombre (ver punto anterior), publicado por una rutina distinta con su propio calendario; esta rutina no lo sobrescribe para no destruir esa documentación histórica.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Se verificó `ads_account_get_activity_logs` (rango 2026-12-17 06:00 – 2026-12-18 06:00 UTC): **1 entrada** (pausa manual de PY, detallada arriba).
- Repositorio: al iniciar esta rutina, `HEAD` estaba detached en `82ef9dc` ("Add Daily Summary - 2026-12-18"), igual a `origin/main` pero 4 commits por delante de la rama local `main` (que apuntaba a `ba22713`). Se sincronizó con `git checkout main` + `merge --ff-only` contra `origin/main` (fast-forward limpio, sin pérdida de trabajo ni conflictos).

---

## 🔗 Enlaces

- [[Daily notes/2026-12-18 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), ahora confirmada con los datos finales de este reporte.
- [[Reports/2026-12-16 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-17
**Próxima revisión:** 2026-12-19

Tags: #daily-note #performance #meta-ads #octopus
