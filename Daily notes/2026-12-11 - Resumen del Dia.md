---
date: 2026-12-11
aliases: [resumen-2026-12-11]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2026-12-11

> [!warning] Nota sobre la fecha y los datos (mismo desajuste de zona horaria de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:53 UTC del 11-dic** (≈ 23:52 del 2026-12-10 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta **todavía no cambiaba a 2026-12-11**: `date_preset=today` resolvió a **2026-12-10** (casi final, faltan ~7 minutos de cierre) y `date_preset=yesterday` resolvió a **2026-12-09** (final, ya publicado en [[Reports/2026-12-09 - Reporte Performance]]). Por lo tanto, los datos de "hoy" en esta nota corresponden en realidad al día **2026-12-10** (casi final) y la comparación es contra **2026-12-09** (final, usando las cifras ya publicadas en el reporte como referencia, con el dato preliminar de esta rutina mostrando un drift mínimo esperado — ver más abajo). Se mantiene el nombre de archivo `2026-12-11` siguiendo el mismo patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse).
>
> **Higiene de repositorio:** al iniciar esta rutina, `HEAD` estaba **detached** en el commit `3e500a0` ("Add Daily Performance Report - 2026-12-09"), 2 commits por delante de la rama local `main` (que apuntaba a `93c7e66`), aunque `origin/main` ya tenía esos commits. Se hizo `git checkout main` + `git merge --ff-only origin/main` para sincronizar la rama local; sin pérdida de trabajo ni conflictos.

---

## 🎯 Campañas Revisadas

**📉 Evento del día: la cuenta se desploma en leads y CPL sin ningún cambio manual registrado — segundo día consecutivo de deterioro tras el escalón de presupuesto del 09-dic.** `ads_account_get_activity_logs` para el rango 2026-12-10 06:00 – 2026-12-11 06:00 UTC devolvió **1 sola entrada**, un evento automático de Meta ("Account billed", cargo de $448.21 a la cuenta) — **ningún cambio de presupuesto, targeting, copy o creativo por parte del equipo**. Los presupuestos se mantienen exactamente iguales a los fijados el 09-dic (confirmado vía `ads_get_ad_entities` a nivel ad set, campo `daily_budget`).

| Campaña (ad set) | Status | Presupuesto/día | Gasto | Impresiones | Clicks | CTR | Leads | CPL | Cambio hoy |
|---|---|---|---|---|---|---|---|---|---|
| 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 (sin cambio) | $39.86 | 6,932 | 109 | 1.57% | 4 | **$9.97** | CPL casi se duplica vs. ayer ($6.96 → $9.97, +43%); leads bajan de 5 a 4 — sigue siendo la que más gasta (64.7% del gasto total) y la única \| Odoo que mantiene leads en volumen |
| 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $6.08 | 867 | 11 | 1.27% | 0 | — | **Cae a cero leads**, rompiendo la racha de 2 leads de ayer (su mejor día del período); subutiliza presupuesto (76% del tope de $8) |
| 🔴 PY \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $6.50 | 1,350 | 11 | 0.81% | 0 | — | **Cae a cero leads** (tenía 1 ayer); peor CTR del día (0.81%, el único por debajo de 1%); subutiliza presupuesto (81% del tope) |
| 🟡 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $9.29 | 744 | 8 | 1.08% | 1 | **$9.29** | Baja de 2 a 1 lead; CPL más que se duplica ($4.39 → $9.29, +112%); único ad set que sobregasta su presupuesto diario (116% del tope de $8) |
| ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | 0 | 0 | — | 0 | — (9º día) | Sin cambios |
| ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | 0 | 0 | — | 0 | — (9º día) | Sin cambios |
| ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | 0 | 0 | — | 0 | — (16º día consecutivo) | Sin cambios |
| ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a (16º día consecutivo en $0.00) | Sigue marcado con score de fatiga de creativo 0.32 (umbral Ads Manager: 0.25) — mismo hallazgo de rutinas anteriores |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a (~32 días sin actividad) | Sin cambios |

**Blendeado cuenta completa (casi final, ~7 min de cierre):** Gasto **$61.62**, Impresiones 9,865, Clicks 139, CTR 1.41%, Leads confirmados 5, CPL blendeado **$12.32**.

**Resto de la cuenta — todo PAUSED** (confirmado vía `ads_get_ad_entities` sin filtro de fecha, **17 campañas**, igual que en rutinas anteriores, sin cambios hoy): COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales.

---

## 📊 Análisis e Insights

1. **La cuenta se desploma en leads y CPL el segundo día consecutivo tras el escalón de presupuesto del 09-dic, sin ningún cambio manual que lo explique.** `ads_account_get_activity_logs` (06:00 10-dic – 06:00 11-dic, día completo de la cuenta) solo registró 1 entrada: un cargo automático de Meta ("Account billed", $448.21). Los presupuestos se mantienen idénticos a los fijados el 09-dic (GT $45, SLV/PY/COL $8 cada una). Pese a eso: **leads caen de 10 a 5 (-50%)** y el **CPL blendeado más que se duplica: $6.05 (final, 09-dic) → $12.32 (+103.6%)**, muy por encima del techo de meta ($6-7).
2. **El CTR blendeado encadena su tercera caída consecutiva desde el recorte de presupuesto:** 2.60% (07-dic) → 1.78% (09-dic) → **1.41% hoy** — la tendencia más sostenida de deterioro del CTR documentada en el período, coincidiendo con el sostenimiento del presupuesto ampliado (antes $12/día, ahora $69/día de tope teórico).
3. **SLV y PY \| Odoo caen a cero leads simultáneamente**, revirtiendo exactamente la mejora que ambas habían mostrado el día anterior (2 y 1 lead respectivamente) — es la primera vez en el período documentado que 2 de las 4 campañas con gasto quedan en cero el mismo día tras haber generado leads el día previo.
4. **GT \| Odoo, la de mayor presupuesto, es la única que sostiene volumen de leads (4) pero a un CPL mucho peor:** $6.96 (ayer, final) → $9.97 (+43.2%), ya muy por encima del techo de meta. Sigue concentrando el 64.7% del gasto total de la cuenta.
5. **COL \| Odoo es la única con al menos 1 lead entre SLV/PY, pero también se deteriora fuerte:** CPL $4.39 → $9.29 (+111.6%), y es el único ad set que gastó por encima de su presupuesto diario (116% de $8.00) — posible señal de variación normal de subasta más que de un problema de configuración.
6. **`ads_insights_performance_trend` (histórico completo, no acotado a hoy) marca el CTR en tendencia BAD para los mismos 2 ad sets de rutinas anteriores — GT y SLV** (cambios de -11.20% y -9.38% respectivamente), con CVR también BAD en ambos (-62.12% GT, -91.74% SLV); PY y COL se mantienen en GOOD tanto en CTR como en CVR. El costo por resultado (CPR) aparece GOOD en los 4 ad sets — es decir, el tool de tendencia histórica (que no mide solo el día de hoy) todavía no refleja el deterioro agudo observado hoy a nivel diario.
7. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) a nivel cuenta y **`ads_get_errors` no devolvió errores** de entrega o publicación — el desplome de hoy no tiene una causa técnica bloqueante visible con las herramientas disponibles; es compatible con variación normal de subasta/aprendizaje de Advantage+ tras escalar presupuesto, pero amerita seguimiento si se repite un tercer día.
8. **El ad set del evento "Cotiza en segundos" sigue marcado con score de fatiga de creativo 0.32** (por encima del umbral de 0.25 de Ads Manager), el mismo hallazgo de rutinas anteriores, pese a llevar 16 días consecutivos en $0.00 de gasto — pendiente de confirmar en Ads Manager si es remanente de un período con gasto o actividad orgánica.
9. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 9º día; SLV desde el 25-nov, 16º día). Ambos eventos (`EVENT_RESPONSES`) continúan sin gasto propio.
10. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno en las campañas — rutina de solo lectura/análisis (`ads_get_ad_entities` a nivel cuenta, campaña y ad set con `date_preset=today`/`yesterday`, `ads_account_get_activity_logs`, `ads_insights_anomaly_signal`, `ads_get_errors`, `ads_insights_performance_trend`); no se modificó presupuesto, targeting, copy ni creativo de ninguna campaña. El servidor Meta Ads devolvió nuevamente la misma sugerencia de seguimiento sobre la fatiga de creativo del ad set del evento "Cotiza en segundos" (score 0.32); no se actuó sobre ella, ya que esta rutina es de documentación automática sin confirmación humana disponible.

**Cambios manuales en Meta:** **ninguno.** `ads_account_get_activity_logs` solo registró 1 evento automático del sistema (cargo "Account billed" de $448.21) en las últimas 24h de la cuenta — ningún cambio de presupuesto, estado, targeting o creativo por parte del equipo. Segundo día consecutivo sin actividad manual desde el escalón de presupuesto del 09-dic.

**Repositorio:** `HEAD` estaba detached en `3e500a0`, 2 commits por delante de la referencia local obsoleta de `main` (`93c7e66`), aunque `origin/main` ya tenía esos commits al día. Se corrigió con `git checkout main` + `git merge --ff-only origin/main`. Sin pérdida de trabajo ni conflictos.

---

## 🔬 Investigación Realizada

- Se confirmó la zona horaria de la cuenta (`timezone_name=America/Guatemala`) vía `ads_get_ad_entities` a nivel cuenta, confirmando que "hoy" de la cuenta = 2026-12-10 (casi final, ~7 min de cierre) y "ayer" = 2026-12-09 (final, ya publicado).
- Se consultó `ads_get_ad_entities` (nivel cuenta) con `date_preset=today` (→ 10-dic) y `date_preset=yesterday` (→ 09-dic), comparando esta última contra las cifras ya publicadas en [[Reports/2026-12-09 - Reporte Performance]] (gasto $60.54, 10,153 impresiones, 181 clicks, 10 leads, CPL $6.05) — coincidencia cercana ($60.64/10,199/182/10 leads vía `date_preset=yesterday`, drift mínimo de cierre ya documentado en rutinas anteriores).
- Se consultó `ads_get_ad_entities` (nivel campaña, filtrando `effective_status=ACTIVE`) con `date_preset=today` y `yesterday`, para las 4 campañas \| Odoo y los 2 eventos.
- Se consultó `ads_get_ad_entities` (nivel ad set, filtrando `effective_status=ACTIVE`) con `date_preset=today`, incluyendo `daily_budget` y `campaign_name` — confirmó que los 4 presupuestos de ad set se mantienen sin cambios desde el 09-dic.
- Se consultó `ads_get_ad_entities` (nivel campaña, sin filtro de fecha, filtrando `effective_status=PAUSED`, límite 50) para confirmar las 17 campañas pausadas, sin cambios vs. días anteriores.
- Se consultó `ads_account_get_activity_logs` para el rango 2026-12-10 06:00 – 2026-12-11 06:00 UTC (día completo de la cuenta): **1 entrada**, un cargo automático de Meta ("Account billed"), sin cambios manuales.
- Se ejecutó `ads_insights_performance_trend` (nivel ad set, sobre los 4 ad sets \| Odoo): CTR en tendencia BAD para GT y SLV, GOOD para PY y COL; CPR GOOD en los 4; CVR BAD para GT y SLV, GOOD para PY y COL. Es un análisis de historial completo del tool, no acotado al día de hoy.
- Se ejecutó `ads_insights_anomaly_signal` sobre la cuenta: sin anomalías de solapamiento de subasta, fatiga de creativo o audiencia estrecha a nivel cuenta.
- Se ejecutó `ads_get_errors` sobre la cuenta: sin errores bloqueantes de publicación o entrega.
- Se auditó `git status`/`git log`/`git branch`/`git fetch`: `HEAD` estaba detached 2 commits por delante de la referencia local de `main`, ya sincronizada con `origin/main`; se corrigió con `git checkout main` + `git merge --ff-only origin/main`.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica (blendeada, cuenta completa) | 2026-12-10 (casi final, ~7 min de cierre) | 2026-12-09 (final, publicado) | Meta | Status |
|---|---|---|---|---|
| CPL Promedio | **$12.32** | $6.05 | $6-7 | 🔴 +103.6%, el peor CPL del período documentado desde el recorte del 02-dic, más del doble del techo de meta |
| Gasto Total | $61.62 | $60.54 | - | 🟢 +1.8%, prácticamente estable |
| Leads Totales | 5 | 10 | 4-5/día | 🟡 -50.0%, cae al borde inferior de la meta diaria tras superarla por primera vez ayer |
| CTR Promedio | 1.41% | 1.78% | 3-4% | 🔴 -0.37pp, tercera caída consecutiva desde el recorte de presupuesto (2.60% → 1.78% → 1.41%) |
| Impresiones | 9,865 | 10,153 | - | 🟡 -2.8% |
| Clicks | 139 | 181 | - | 🔴 -23.2% |
| Campañas activas sin ningún lead | 2 (SLV, PY \| Odoo) | 0 | - | 🔴 Primera vez que 2 de las 4 campañas con gasto caen a cero el mismo día tras tener leads el día anterior |
| Mejor campaña del día | GT \| Odoo (4 leads, CPL $9.97) | GT \| Odoo (5 leads, CPL $6.96) | - | — (mejor CPL individual: COL \| Odoo, $9.29) |
| Cambios de campaña ejecutados hoy | **0** | 4 (Sebas Tenjo, 09-dic) | - | 🟢 Segundo día sin actividad manual desde el escalón de presupuesto |

---

## 📋 Proximas Acciones

- [ ] Confirmar al cierre formal del 2026-12-10 las cifras finales (5 leads, $61.62, CPL $12.32) y generar `Reports/2026-12-10 - Reporte Performance.md` cuando cierre el día.
- [ ] **Investigar con prioridad la causa del desplome de leads/CPL de hoy** en SLV y PY \| Odoo (ambas a cero leads) sin ningún cambio manual registrado — confirmar si es variación normal de subasta/aprendizaje de Advantage+ o si amerita ajuste de targeting/creativo si se repite un tercer día.
- [ ] **Vigilar de cerca GT \| Odoo**: sostiene volumen de leads (4) pero su CPL ($9.97) ya duplica el techo de meta — evaluar con Sebas Tenjo si el nuevo nivel de presupuesto ($45/día) sigue siendo rentable.
- [ ] Dar seguimiento a la caída sostenida de CTR blendeado (tercera caída consecutiva: 2.60% → 1.78% → 1.41%) para confirmar si se estabiliza, se recupera, o sigue cayendo.
- [ ] Confirmar con Sebas Tenjo si, dado el deterioro de 2 días consecutivos, vale la pena mantener los presupuestos ampliados del 09-dic ($45 GT, $8 SLV/PY/COL) o ajustarlos a la baja.
- [ ] Verificar en Ads Manager la señal de fatiga de creativo (score 0.32) marcada en el ad set del evento **"Cotiza en segundos"**, que lleva 16 días consecutivos en $0.00 de gasto.
- [ ] Confirmar si **COL \| Odoo** sostiene al menos 1 lead/día bajo el presupuesto de $8/día, pese a su CPL deteriorado ($9.29).
- [ ] Dar seguimiento a si **GT \| Beco** y **PY \| Beco**, pausadas desde el 02-dic, se reactivan o permanecen pausadas — con **SLV \| Beco** (pausada desde 25-nov), las 3 campañas \| Beco de la cuenta siguen inactivas.
- [ ] Verificar en Ads Manager por qué **"Evento: Cotiza en segundos"** sigue en $0.00 de gasto (16º día consecutivo).
- [ ] Verificar en Ads Manager por qué **"Evento: El futuro de la gestión de nómina"** sigue sin reportar gasto ni métricas (~32 días).
- [ ] Pendiente heredado: decidir el futuro de las 17 campañas históricas pausadas.

---

## 🔗 Enlaces

- [[Reports/2026-12-09 - Reporte Performance]] — reporte final y verificado del día de comparación, usado como base en esta nota.
- [[Daily notes/2026-12-10 - Resumen del Dia]] — nota del día anterior.
- Tags: #daily-note #summary #meta-ads #octopus
