---
date: 2026-12-12
aliases: [resumen-2026-12-12]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2026-12-12

> [!warning] Nota sobre la fecha y los datos (mismo desajuste de zona horaria de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:50 UTC del 12-dic** (≈ 23:50 del 2026-12-11 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta **todavía no cambiaba a 2026-12-12**: `date_preset=today` resolvió a **2026-12-11** (casi final, faltan ~10 minutos de cierre) y `date_preset=yesterday` resolvió a **2026-12-10** (final, ya publicado en [[Reports/2026-12-10 - Reporte Performance]]). Por lo tanto, los datos de "hoy" en esta nota corresponden en realidad al día **2026-12-11** (casi final) y la comparación es contra **2026-12-10** (final, usando las cifras del reporte ya publicado). Se mantiene el nombre de archivo `2026-12-12` siguiendo el mismo patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse).
>
> **Higiene de repositorio:** al iniciar esta rutina, `HEAD` estaba **detached** en el commit `94134f2` ("Add Daily Performance Report - 2026-12-10"), 1 commit por detrás de `origin/main`. Se hizo `git fetch` + `git checkout main` + `git merge --ff-only origin/main` para sincronizar la rama local; sin pérdida de trabajo ni conflictos.

---

## 🎯 Campañas Revisadas

**🟢 Evento del día: la cuenta se recupera con fuerza — primera mejora tras dos días consecutivos de deterioro.** `ads_account_get_activity_logs` para el rango 2026-12-11 06:00 – 2026-12-12 06:00 UTC (día completo de la cuenta) devolvió **0 entradas** — ni siquiera el cargo automático de Meta que apareció en días anteriores. Ningún cambio de presupuesto, targeting, copy o creativo por parte del equipo; los presupuestos se mantienen iguales a los fijados el 09-dic (confirmado vía `ads_get_ad_entities` a nivel ad set).

| Campaña (ad set) | Status | Presupuesto/día | Gasto | Impresiones | Clicks | CTR | Leads | CPL | Cambio hoy |
|---|---|---|---|---|---|---|---|---|---|
| 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 (sin cambio) | $42.19 | 7,045 | 128 | 1.82% | 6 | **$7.03** | Leads suben de 4 a 6; CPL mejora fuerte ($10.12 → $7.03, -30.5%), ya casi dentro del techo de meta; sigue siendo la que más gasta (63.0% del gasto total) |
| 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $8.80 | 1,328 | 30 | 2.26% | 1 | **$8.80** | Vuelve a generar leads tras caer a cero ayer; mejor CTR relativo de las 4 \| Odoo; sobregasta ligeramente su presupuesto (110% del tope de $8) |
| 🟢 PY \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $9.28 | 1,640 | 33 | 2.01% | 2 | **$4.64** | Vuelve a generar leads tras caer a cero ayer (2 leads); mejor CPL del día; sobregasta su presupuesto (116% del tope) |
| 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $6.75 | 561 | 15 | 2.67% | 2 | **$3.38** | Leads suben de 1 a 2; CPL mejora fuerte ($9.34 → $3.38, -63.8%); mejor CTR de las 4 \| Odoo (2.67%); único ad set dentro de su presupuesto (84% del tope) |
| ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | 0 | 0 | — | 0 | — (10º día) | Sin cambios |
| ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | 0 | 0 | — | 0 | — (10º día) | Sin cambios |
| ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | 0 | 0 | — | 0 | — (17º día consecutivo) | Sin cambios |
| ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a (17º día consecutivo en $0.00) | El servidor de Meta Ads sigue devolviendo la misma señal de fatiga de creativo (score 0.32), pero fechada al 2026-12-10/08 — dato aparentemente estático, sin spend nuevo que lo sustente |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a (~33 días sin actividad) | Sin cambios |

**Blendeado cuenta completa (casi final, ~10 min de cierre):** Gasto **$67.02**, Impresiones 10,574, Clicks 206, CTR 1.95%, Leads confirmados 11, CPL blendeado **$6.09**.

**Resto de la cuenta — todo PAUSED** (confirmado vía `ads_get_ad_entities` sin filtro de fecha, **17 campañas**, igual que en rutinas anteriores, sin cambios hoy): COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales.

---

## 📊 Análisis e Insights

1. **La cuenta se recupera con fuerza el tercer día tras el escalón de presupuesto del 09-dic, revirtiendo los dos días de deterioro previos.** El **CPL blendeado cae de $12.46 (final, 10-dic) a $6.09 (-51.1%)**, quedando por primera vez desde el escalón **dentro de la meta** ($6-7). Los **leads suben de 5 a 11 (+120%)**, el mejor día del período documentado desde el 09-dic, y por encima del rango meta (4-5/día).
2. **El CTR blendeado rompe la racha de 4 caídas consecutivas:** 2.60% → 1.78% → 1.42% → **1.95% hoy**, la primera mejora desde el recorte de presupuesto del 02-dic. Sigue por debajo de la meta (3-4%), pero la tendencia de deterioro se detiene.
3. **Las 4 campañas \| Odoo generan leads simultáneamente por primera vez desde el 09-dic** — SLV y PY, que habían caído a cero leads el día anterior, vuelven a convertir (1 y 2 leads respectivamente), revirtiendo exactamente el patrón negativo documentado ayer.
4. **COL \| Odoo es la de mejor desempeño relativo del día:** CPL $9.34 → $3.38 (-63.8%), mejor CTR de las 4 campañas (2.67%) y el único ad set dentro de su presupuesto diario (84% de $8). PY \| Odoo tiene el mejor CPL absoluto ($4.64) pero sobregasta su presupuesto (116%), igual que SLV (110%) — tercer y segundo día respectivamente con sobregasto leve, compatible con variación normal de subasta.
5. **GT \| Odoo, la de mayor presupuesto, mejora pero sigue por encima de la meta:** CPL $10.12 → $7.03 (-30.5%), leads suben de 4 a 6. Sigue concentrando el 63.0% del gasto total de la cuenta — la campaña que más pesa en el blendeado de la cuenta.
6. **`ads_account_get_activity_logs` no registró ninguna entrada** en las 24h de la cuenta (2026-12-11 06:00 – 2026-12-12 06:00 UTC) — ni siquiera el cargo automático "Account billed" que apareció en días anteriores. Tercer día consecutivo sin ningún cambio manual del equipo desde el escalón de presupuesto del 09-dic; la recuperación de hoy no tiene una causa de configuración identificable con las herramientas disponibles, y es compatible con que el deterioro de los 2 días previos fuera variación normal de subasta/aprendizaje de Advantage+ tras el escalón de presupuesto, ya superada.
7. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) a nivel cuenta y **`ads_get_errors` no devolvió errores** de entrega o publicación.
8. **`ads_insights_performance_trend` (histórico completo, no acotado a hoy) sigue marcando CTR en tendencia BAD para los mismos 2 ad sets de rutinas anteriores — GT y SLV** (-13.97% y -15.78% respectivamente, con "Results rate" también BAD en ambos); PY y COL se mantienen en GOOD tanto en CTR como en "Results rate", y el costo por resultado (CPR) aparece GOOD en los 4 ad sets. Es un análisis de ventana larga: todavía no refleja la mejora aguda de hoy a nivel diario, igual que no reflejó el deterioro agudo de los 2 días anteriores.
9. El ad set del evento "Cotiza en segundos" sigue señalado con el mismo score de fatiga de creativo (0.32) de rutinas anteriores, pese a llevar 17 días consecutivos en $0.00 de gasto — el propio servidor de Meta Ads ya indicó en el reporte del 10-dic que ese dato está fechado (08/10-dic), reforzando la sospecha de que es un valor estático sin relación con actividad reciente.
10. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 10º día; SLV desde el 25-nov, 17º día). Ambos eventos (`EVENT_RESPONSES`) continúan sin gasto propio.
11. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno en las campañas — rutina de solo lectura/análisis (`ads_get_ad_entities` a nivel cuenta y ad set con `date_preset=today`/`yesterday`, `ads_account_get_activity_logs`, `ads_insights_anomaly_signal`, `ads_get_errors`, `ads_insights_performance_trend`); no se modificó presupuesto, targeting, copy ni creativo de ninguna campaña. El servidor Meta Ads volvió a devolver la misma sugerencia de seguimiento sobre la fatiga de creativo del ad set del evento "Cotiza en segundos" (score 0.32); no se actuó sobre ella, ya que esta rutina es de documentación automática sin confirmación humana disponible.

**Cambios manuales en Meta:** **ninguno.** `ads_account_get_activity_logs` no registró ninguna entrada en las últimas 24h de la cuenta (ni siquiera el cargo automático habitual) — ningún cambio de presupuesto, estado, targeting o creativo por parte del equipo. Tercer día consecutivo sin actividad manual desde el escalón de presupuesto del 09-dic.

**Repositorio:** `HEAD` estaba detached en `94134f2`, 1 commit por detrás de `origin/main`. Se corrigió con `git fetch` + `git checkout main` + `git merge --ff-only origin/main`. Sin pérdida de trabajo ni conflictos.

---

## 🔬 Investigación Realizada

- Se confirmó la zona horaria de la cuenta (`timezone_name=America/Guatemala`) vía `ads_get_ad_entities` a nivel cuenta, confirmando que "hoy" de la cuenta = 2026-12-11 (casi final, ~10 min de cierre) y "ayer" = 2026-12-10 (final, ya publicado).
- Se consultó `ads_get_ad_entities` (nivel cuenta) con `date_preset=today` (→ 11-dic: $67.02, 10,574 impr., 206 clicks, CTR 1.95%, 11 leads, CPL $6.09) y `date_preset=yesterday` (→ 10-dic: $62.53, 10,060 impr., 142 clicks, CTR 1.41%, 5 leads, CPL $12.51), comparando esta última contra las cifras ya publicadas en [[Reports/2026-12-10 - Reporte Performance]] (gasto $62.28, CPL $12.46) — coincidencia cercana, drift mínimo de cierre ya documentado en rutinas anteriores.
- Se consultó `ads_get_ad_entities` (nivel ad set, filtrando `effective_status=ACTIVE`) con `date_preset=today` y `yesterday`, incluyendo `daily_budget` y `campaign_name`, para las 4 ad sets \| Odoo y los 2 eventos — confirmó que los 4 presupuestos se mantienen sin cambios desde el 09-dic.
- Se consultó `ads_get_ad_entities` (nivel campaña, sin filtro de fecha, filtrando `effective_status=PAUSED`, límite 50) para confirmar las 17 campañas pausadas, sin cambios vs. días anteriores.
- Se consultó `ads_account_get_activity_logs` para el rango 2026-12-11 06:00 – 2026-12-12 06:00 UTC (día completo de la cuenta): **0 entradas**, sin cambios manuales ni automáticos registrados.
- Se ejecutó `ads_insights_performance_trend` (nivel ad set, sobre los 4 ad sets \| Odoo, histórico completo): CTR en tendencia BAD para GT y SLV, GOOD para PY y COL; costo por resultado GOOD en los 4; "Results rate" BAD para GT y SLV, GOOD para PY y COL.
- Se ejecutó `ads_insights_anomaly_signal` sobre la cuenta: sin anomalías de solapamiento de subasta, fatiga de creativo o audiencia estrecha a nivel cuenta.
- Se ejecutó `ads_get_errors` sobre la cuenta: sin errores bloqueantes de publicación o entrega.
- Se auditó `git status`/`git log`/`git branch`/`git fetch`: `HEAD` estaba detached 1 commit por detrás de `origin/main`; se corrigió con `git checkout main` + `git merge --ff-only origin/main`.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica (blendeada, cuenta completa) | 2026-12-11 (casi final, ~10 min de cierre) | 2026-12-10 (final, publicado) | Meta | Status |
|---|---|---|---|---|
| CPL Promedio | **$6.09** | $12.46 | $6-7 | 🟢 -51.1%, primera vez dentro de meta desde el escalón de presupuesto del 09-dic |
| Gasto Total | $67.02 | $62.28 | - | 🟡 +7.6% |
| Leads Totales | 11 | 5 | 4-5/día | 🟢 +120.0%, el mejor día del período documentado desde el 09-dic |
| CTR Promedio | 1.95% | 1.42% | 3-4% | 🟢 +0.53pp, primera mejora tras 4 caídas consecutivas (2.60% → 1.78% → 1.42% → 1.95%), aún bajo meta |
| Impresiones | 10,574 | 10,035 | - | 🟢 +5.4% |
| Clicks | 206 | 142 | - | 🟢 +45.1% |
| Campañas activas sin ningún lead | 0 (todas las \| Odoo con al menos 1 lead) | 2 (SLV, PY \| Odoo) | - | 🟢 Las 4 campañas con gasto generan leads simultáneamente |
| Mejor campaña del día | GT \| Odoo (6 leads) / COL \| Odoo (mejor CPL relativo, $3.38) | GT \| Odoo (4 leads, CPL $10.08) | - | — (mejor CPL individual: PY \| Odoo, $4.64) |
| Cambios de campaña ejecutados hoy | **0** | 0 (09-dic) | - | 🟢 Tercer día sin actividad manual desde el escalón de presupuesto |

---

## 📋 Proximas Acciones

- [ ] Confirmar al cierre formal del 2026-12-11 las cifras finales (11 leads, $67.02, CPL $6.09) y generar `Reports/2026-12-11 - Reporte Performance.md` cuando cierre el día.
- [ ] **Confirmar con Sebas Tenjo si la recuperación de hoy (CPL dentro de meta, leads +120%) se sostiene un segundo día** antes de concluir que el deterioro de 2 días anteriores fue variación normal de subasta/aprendizaje de Advantage+ ya superada.
- [ ] Vigilar si **SLV** y **PY \| Odoo** mantienen el sobregasto leve sobre su presupuesto diario (110% y 116% respectivamente) un tercer día — si se repite, evaluar si amerita ajuste.
- [ ] Dar seguimiento al CTR blendeado (1.95%, aún bajo el techo de meta de 3-4%) para confirmar si la mejora de hoy continúa.
- [ ] Verificar en Ads Manager la señal de fatiga de creativo (score 0.32, dato fechado al 08/10-dic) marcada en el ad set del evento **"Cotiza en segundos"**, que lleva 17 días consecutivos en $0.00 de gasto — sospecha creciente de que es un valor estático no actualizado.
- [ ] Dar seguimiento a si **GT \| Beco** y **PY \| Beco**, pausadas desde el 02-dic, se reactivan o permanecen pausadas — con **SLV \| Beco** (pausada desde 25-nov), las 3 campañas \| Beco de la cuenta siguen inactivas.
- [ ] Verificar en Ads Manager por qué **"Evento: El futuro de la gestión de nómina"** sigue sin reportar gasto ni métricas (~33 días).
- [ ] Pendiente heredado: decidir el futuro de las 17 campañas históricas pausadas.

---

## 🔗 Enlaces

- [[Reports/2026-12-10 - Reporte Performance]] — reporte final y verificado del día de comparación, usado como base en esta nota.
- [[Daily notes/2026-12-11 - Resumen del Dia]] — nota del día anterior.
- Tags: #daily-note #summary #meta-ads #octopus
