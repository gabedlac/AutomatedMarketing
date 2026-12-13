---
date: 2026-12-13
aliases: [resumen-2026-12-13]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2026-12-13

> [!warning] Nota sobre la fecha y los datos (mismo desajuste de zona horaria de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:50 UTC del 13-dic** (≈ 23:50 del 2026-12-12 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta **todavía no cambiaba a 2026-12-13**: `date_preset=today` resolvió a **2026-12-12** (casi final, faltan ~10 minutos de cierre) y `date_preset=yesterday` resolvió a **2026-12-11** (final, ya publicado en [[Reports/2026-12-11 - Reporte Performance]]; drift mínimo entre ambos: $68.31/10,790 impr./210 clicks/11 leads/CPL $6.21 vía pull en vivo vs. $68.16/10,744/210/11/$6.20 publicado, consistente con el patrón de drift de cierre documentado en rutinas anteriores). Por lo tanto, los datos de "hoy" en esta nota corresponden en realidad al día **2026-12-12** (casi final) y la comparación es contra **2026-12-11** (final, usando las cifras ya publicadas). Se mantiene el nombre de archivo `2026-12-13` siguiendo el mismo patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse).
>
> **Higiene de repositorio:** al iniciar esta rutina, `HEAD` estaba **detached** en el commit `2dc6434` ("Add Daily Performance Report - 2026-12-11"); la rama local `main` apuntaba 3 commits por detrás de `origin/main` (caché de fetch obsoleta — tras `git fetch` ambas referencias coincidieron). Se hizo `git checkout main` + `git merge --ff-only origin/main` para sincronizar; fast-forward limpio, sin pérdida de trabajo ni conflictos.

---

## 🎯 Campañas Revisadas

**🟢 La cuenta firma su mejor día de leads y de CPL del período documentado, aunque con una rotación notable entre campañas.** `ads_account_get_activity_logs` para el rango 2026-12-12 06:00 – 2026-12-13 06:00 UTC (día completo de la cuenta) devolvió **0 entradas** — cuarto día consecutivo sin ningún cambio manual de presupuesto, targeting, copy o creativo por parte del equipo desde el escalón de presupuesto del 09-dic (confirmado también vía `ads_get_ad_entities`: los 4 presupuestos de ad set se mantienen iguales a los fijados ese día).

| Campaña (ad set) | Status | Presupuesto/día | Gasto | Impresiones | Clicks | CTR | Leads | CPL | Cambio hoy |
|---|---|---|---|---|---|---|---|---|---|
| 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 (sin cambio) | $47.98 | 7,036 | 117 | 1.66% | 5 | **$9.60** | Único ad set que empeora: leads bajan de 6 a 5 (-16.7%), CPL sube $7.17 → $9.60 (+33.9%), CTR baja a 1.66%; único que sobregasta su presupuesto (106.6% de $45), por primera vez en el período mientras SLV/PY/COL subgastan |
| 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $6.65 | 885 | 26 | 2.94% | 2 | **$3.33** | Mejor día del período: CPL $9.01 → $3.33 (-63.0%), leads suben de 1 a 2 (+100%); por primera vez en días opera por debajo de su presupuesto (83.1% de $8) |
| 🟢 PY \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $6.10 | 1,078 | 21 | 1.95% | 3 | **$2.03** | Mejor CPL absoluto del día y del período: $4.66 → $2.03 (-56.4%), leads suben de 2 a 3 (+50%); deja de sobregastar su presupuesto (76.3% de $8, vs. 116.5% ayer) |
| 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $5.02 | 415 | 13 | 3.13% | 2 | **$2.51** | CPL mejora $3.42 → $2.51 (-26.6%), mejor CTR de las 4 \| Odoo (3.13%); leads estables en 2; menor subgasto del grupo (62.8% de $8) |
| ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | 0 | 0 | — | 0 | — (11º día) | Sin cambios |
| ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | 0 | 0 | — | 0 | — (11º día) | Sin cambios |
| ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | 0 | 0 | — | 0 | — (18º día consecutivo) | Sin cambios |
| ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a | El servidor de Meta Ads repite la misma señal de fatiga de creativo (score 0.32) que en rutinas anteriores, ahora fechada al 2026-12-11 (un día más reciente que el 2026-12-10/08 de notas previas) — el score **no cambia** entre fechas distintas, lo que refuerza la sospecha, ya señalada en rutinas previas, de que es un valor estático sin relación con actividad real (el ad set sigue en $0.00 de gasto) |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a (sin actividad) | Sin cambios |

**Blendeado cuenta completa (casi final, ~10 min de cierre):** Gasto **$65.75**, Impresiones 9,414, Clicks 177, CTR 1.88%, Leads confirmados 12, CPL blendeado **$5.48**.

**Resto de la cuenta — todo PAUSED** (confirmado vía `ads_get_ad_entities` filtrando `effective_status=PAUSED`, límite 50, **17 campañas**, idéntica lista a rutinas anteriores, sin cambios hoy): PY \| Beco, COL \| Beco, COL \| Odoo versión de prueba anterior, SLV \| Beco, GT \| Beco, 2x "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme USA/GT, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Conversión Clientes Potenciales MX/PY, Pyme El Salvador, 🟡 Conversión - Clientes Potenciales.

---

## 📊 Análisis e Insights

1. **La cuenta firma su mejor CPL y su mejor día de leads del período documentado, pero el resultado esconde una rotación de desempeño entre campañas.** El **CPL blendeado cae de $6.20 (final, 11-dic) a $5.48 (-11.6%)**, por primera vez por debajo del rango meta ($6-7), y los **leads suben de 11 a 12 (+9.1%)**, el mejor día del período documentado. Sin embargo, esta mejora agregada ocurre **con menos gasto** ($68.16 → $65.75, -3.5%) y **menos impresiones/clicks** (-12.4% / -15.7%), es decir, la eficiencia por lead mejoró en lugar de la escala.
2. **GT \| Odoo es la única de las 4 campañas que empeora, y de forma marcada:** leads bajan de 6 a 5 (-16.7%), CPL sube $7.17 → $9.60 (+33.9%), CTR cae a 1.66%. Es también la primera vez en el período que sobregasta su presupuesto diario (106.6% de $45) — hasta ahora era la única que operaba consistentemente por debajo de su tope.
3. **SLV, PY y COL \| Odoo tienen, cada una, su mejor o uno de sus mejores días del período simultáneamente**, y las tres **invierten el patrón de sobregasto de días anteriores**: SLV y PY, que llevaban 2-3 días sobregastando su presupuesto de $8 (110-116%), hoy subgastan (83.1% y 76.3% respectivamente); COL profundiza su subgasto habitual (62.8%). El efecto neto es que estas tres compensan con creces el retroceso de GT, que concentra el 73.0% del gasto total pero ya no domina el resultado agregado como en días previos.
4. **El CTR blendeado vuelve a caer tras la única mejora de la rutina anterior:** 1.42% (10-dic) → 1.95% (11-dic) → **1.88% hoy** — retrocede ligeramente, manteniéndose bajo la meta (3-4%). La racha de 4 caídas consecutivas documentada antes del 11-dic no se repite, pero tampoco se consolida la mejora.
5. **`ads_insights_performance_trend` (histórico completo, no acotado a hoy) muestra un cambio relevante frente a la rutina anterior: PY \| Odoo pasa de GOOD a BAD en CTR y en "Results rate"**, uniéndose a GT y SLV (ambas también BAD en esas dos métricas). **COL \| Odoo es ahora la única de las 4 en GOOD** tanto en CTR como en "Results rate"; el costo por resultado (CPR) se mantiene GOOD en las 4. Es un análisis de ventana larga — no contradice las mejoras agudas de hoy en SLV/PY/COL, solo indica que, en la tendencia de fondo, su CTR viene deteriorándose igual que el de GT.
6. **`ads_account_get_activity_logs` no registró ninguna entrada** en las 24h de la cuenta (2026-12-12 06:00 – 2026-12-13 06:00 UTC) — cuarto día consecutivo sin ningún cambio manual del equipo desde el escalón de presupuesto del 09-dic. Ni el retroceso de GT ni la mejora de SLV/PY/COL tienen una causa de configuración identificable con las herramientas disponibles; son compatibles con variación normal de subasta entre ad sets que comparten el mismo pool de audiencia Advantage+.
7. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) a nivel cuenta y **`ads_get_errors` no devolvió errores** de entrega o publicación.
8. **La señal de fatiga de creativo del ad set del evento "Cotiza en segundos" (score 0.32) se repite sin cambio de valor, solo con una fecha un día más reciente (2026-12-11) que en la rutina anterior (2026-12-10).** Dado que el ad set sigue en $0.00 de gasto, esta repetición exacta del score bajo fechas distintas refuerza — más que en rutinas anteriores — la sospecha de que es un dato estático no recalculado, no una señal viva.
9. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 11º día; SLV desde el 25-nov, 18º día). El evento "El futuro de la gestión de nómina" continúa sin gasto ni actividad propia.
10. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno en las campañas — rutina de solo lectura/análisis (`ads_get_ad_entities` a nivel cuenta, ad set y campaña con `date_preset=today`/`yesterday`, `ads_account_get_activity_logs`, `ads_insights_anomaly_signal`, `ads_get_errors`, `ads_insights_performance_trend`); no se modificó presupuesto, targeting, copy ni creativo de ninguna campaña. El servidor Meta Ads volvió a devolver la misma sugerencia de seguimiento sobre la fatiga de creativo del ad set del evento "Cotiza en segundos" (score 0.32); no se actuó sobre ella, ya que esta rutina es de documentación automática sin confirmación humana disponible.

**Cambios manuales en Meta:** **ninguno.** `ads_account_get_activity_logs` no registró ninguna entrada en las últimas 24h de la cuenta — ningún cambio de presupuesto, estado, targeting o creativo por parte del equipo. Cuarto día consecutivo sin actividad manual desde el escalón de presupuesto del 09-dic.

**Repositorio:** `HEAD` estaba detached en `2dc6434`, con la rama local `main` mostrando 3 commits de rezago frente a `origin/main` por caché de fetch desactualizada (se resolvió al día tras `git fetch`). Se corrigió con `git checkout main` + `git merge --ff-only origin/main`. Sin pérdida de trabajo ni conflictos.

---

## 🔬 Investigación Realizada

- Se consultó `ads_get_ad_entities` (nivel cuenta) con `date_preset=today` (→ 12-dic, casi final: $65.75, 9,414 impr., 177 clicks, CTR 1.88%, 12 leads, CPL $5.48) y `date_preset=yesterday` (→ 11-dic: $68.31, 10,790 impr., 210 clicks, CTR 1.95%, 11 leads, CPL $6.21), comparando esta última contra las cifras ya publicadas en [[Reports/2026-12-11 - Reporte Performance]] (gasto $68.16, CPL $6.20) — coincidencia cercana, drift mínimo de cierre ya documentado en rutinas anteriores.
- Se consultó `ads_get_ad_entities` (nivel ad set, filtrando `effective_status=ACTIVE`) con `date_preset=today` y `yesterday`, incluyendo `daily_budget` y `campaign_name`, para las 4 ad sets \| Odoo y los 2 eventos — confirmó que los 4 presupuestos se mantienen sin cambios desde el 09-dic.
- Se consultó `ads_get_ad_entities` (nivel campaña, sin filtro de fecha, filtrando `effective_status=PAUSED`, límite 50): **17 campañas pausadas**, lista idéntica a rutinas anteriores, sin cambios.
- Se consultó `ads_account_get_activity_logs` para el rango 2026-12-12 06:00 – 2026-12-13 06:00 UTC (día completo de la cuenta): **0 entradas**, sin cambios manuales ni automáticos registrados.
- Se ejecutó `ads_insights_performance_trend` (nivel ad set, sobre los 4 ad sets \| Odoo, histórico completo): CTR y "Results rate" en tendencia BAD para GT, SLV **y PY** (cambio frente a rutinas anteriores, donde PY estaba en GOOD); COL se mantiene en GOOD en ambas métricas; costo por resultado GOOD en los 4.
- Se ejecutó `ads_insights_anomaly_signal` sobre la cuenta: sin anomalías de solapamiento de subasta, fatiga de creativo o audiencia estrecha a nivel cuenta.
- Se ejecutó `ads_get_errors` sobre la cuenta: sin errores bloqueantes de publicación o entrega.
- Se auditó `git status`/`git branch`/`git fetch`/`git log`: `HEAD` estaba detached, 3 commits de rezago en la referencia local de `main` por caché de fetch desactualizada; se corrigió con `git checkout main` + `git merge --ff-only origin/main`.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica (blendeada, cuenta completa) | 2026-12-12 (casi final, ~10 min de cierre) | 2026-12-11 (final, publicado) | Meta | Status |
|---|---|---|---|---|
| CPL Promedio | **$5.48** | $6.20 | $6-7 | 🟢 -11.6%, primera vez por debajo del rango meta en el período documentado |
| Gasto Total | $65.75 | $68.16 | - | 🟡 -3.5% |
| Leads Totales | 12 | 11 | 4-5/día | 🟢 +9.1%, el mejor día del período documentado |
| CTR Promedio | 1.88% | 1.95% | 3-4% | 🟡 -0.07pp, retrocede tras la única mejora de la rutina anterior, aún bajo meta |
| Impresiones | 9,414 | 10,744 | - | 🔴 -12.4% |
| Clicks | 177 | 210 | - | 🔴 -15.7% |
| Campañas activas sin ningún lead | 0 (todas las \| Odoo con al menos 2 leads) | 0 | - | 🟢 Segundo día consecutivo con las 4 campañas generando leads |
| Mejor campaña del día | PY \| Odoo (mejor CPL, $2.03) / SLV \| Odoo (mayor mejora relativa, -63.0%) | GT \| Odoo (6 leads) | - | — (GT retrocede: único ad set que empeora hoy) |
| Cambios de campaña ejecutados hoy | **0** | 0 (11-dic) | - | 🟢 Cuarto día sin actividad manual desde el escalón de presupuesto |

---

## 📋 Proximas Acciones

- [ ] Confirmar al cierre formal del 2026-12-12 las cifras finales (12 leads, $65.75, CPL $5.48) y generar `Reports/2026-12-12 - Reporte Performance.md` cuando cierre el día.
- [ ] **Investigar por qué GT \| Odoo retrocedió hoy** (leads -16.7%, CPL +33.9%, primer sobregasto del período) mientras SLV/PY/COL mejoraron simultáneamente — confirmar con Sebas Tenjo si amerita algún ajuste de presupuesto o si se trata de variación normal de subasta dentro del mismo pool Advantage+.
- [ ] Dar seguimiento a si **PY \| Odoo** se mantiene en tendencia BAD de CTR/"Results rate" (`ads_insights_performance_trend`, ventana larga) un segundo día, igual que GT y SLV, a pesar de su buen resultado puntual de hoy.
- [ ] Vigilar si el patrón de subgasto de **SLV** y **PY \| Odoo** (83.1% y 76.3% de su presupuesto hoy, tras 2-3 días de sobregasto leve) se mantiene o revierte un segundo día.
- [ ] Verificar en Ads Manager la señal de fatiga de creativo (score 0.32, idéntico bajo dos fechas distintas: 2026-12-10 y 2026-12-11) del ad set del evento **"Cotiza en segundos"**, que sigue en $0.00 de gasto — sospecha creciente, ya reforzada hoy, de que es un valor estático no recalculado.
- [ ] Dar seguimiento a si **GT \| Beco** y **PY \| Beco**, pausadas desde el 02-dic (11º día), se reactivan o permanecen pausadas — con **SLV \| Beco** (pausada desde 25-nov, 18º día), las 3 campañas \| Beco de la cuenta siguen inactivas.
- [ ] Verificar en Ads Manager por qué **"Evento: El futuro de la gestión de nómina"** sigue sin reportar gasto ni métricas.
- [ ] Pendiente heredado: decidir el futuro de las 17 campañas históricas pausadas.

---

## 🔗 Enlaces

- [[Reports/2026-12-11 - Reporte Performance]] — reporte final y verificado del día de comparación, usado como base en esta nota.
- [[Daily notes/2026-12-12 - Resumen del Dia]] — nota del día anterior.
- Tags: #daily-note #summary #meta-ads #octopus
