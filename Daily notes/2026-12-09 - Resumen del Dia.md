---
date: 2026-12-09
aliases: [resumen-2026-12-09]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2026-12-09

> [!warning] Nota sobre la fecha y los datos (mismo desajuste de zona horaria de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:51 UTC del 09-dic** (≈ 23:51 del 2026-12-08 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta **todavía no cambiaba a 2026-12-09**: `date_preset=today` resolvió a **2026-12-08** (casi final, faltan ~9 minutos de cierre) y `date_preset=yesterday` resolvió a **2026-12-07** (final, ya publicado en [[Reports/2026-12-07 - Reporte Performance]]). Por lo tanto, los datos de "hoy" en esta nota corresponden en realidad al día **2026-12-08** (casi final) y la comparación es contra **2026-12-07** (final). Se mantiene el nombre de archivo `2026-12-09` siguiendo el mismo patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse). Aún no existe `Reports/2026-12-08 - Reporte Performance` porque ese día no ha cerrado formalmente.
>
> **Higiene de repositorio:** a diferencia de las últimas corridas, `HEAD` **no** estaba detached al iniciar esta rutina — `main` ya estaba sincronizado con `origin/main` (`93c7e66`, "Add Daily Performance Report - 2026-12-07"), `git status` limpio. No fue necesario ningún fast-forward.

---

## 🎯 Campañas Revisadas

**🔕 Séptimo día consecutivo sin actividad manual del equipo:** `ads_account_get_activity_logs` para el rango 2026-12-08 06:00 – 2026-12-09 06:00 UTC (día completo de la cuenta) devolvió **0 entradas** — los presupuestos de $3.00/día en las 4 campañas \| Odoo, recortados el 02-dic por Sebas Tenjo, se mantienen sin cambios por séptimo día consecutivo (confirmado también a nivel ad set: los 4 ad sets activos "CP \| Advantage + Sugerencias \| OCT" siguen en `daily_budget=$3`).

| Campaña | Status | Gasto | Impresiones | Clicks | CTR | Leads | CPL | Cambio hoy |
|---|---|---|---|---|---|---|---|---|
| 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $2.52 | 445 | 15 | 3.37% | 1 | **$2.52** | Rompe su racha de 2 días consecutivos en cero (mejor CTR individual del día) |
| 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $3.10 | 367 | 8 | 2.18% | 1 | **$3.10** | 2º día consecutivo con al menos 1 lead — rompe el patrón de recuperaciones alternas de un solo día observado hasta ahora |
| 🟢 PY \| Odoo \| CP \| Servicios | ACTIVE | $3.99 | 698 | 17 | 2.44% | 1 | **$3.99** | 3er día consecutivo con al menos 1 lead — nueva racha más larga del período desde el recorte del 02-dic |
| 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $3.01 | 542 | 10 | 1.85% | 0 | — | 4º día consecutivo en cero tras su única recuperación (04-dic) |
| ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (7º día) | Sin cambios |
| ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (7º día) | Sin cambios |
| ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | $0.00 | 0 | 0 | — | 0 | — (14º día consecutivo) | Sin cambios |
| ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (14º día consecutivo en $0.00) | `ads_get_ad_entities` marcó este ad set con score de fatiga de creativo 0.32 (umbral de Ads Manager: 0.25) — ver Análisis e Insights |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (~30 días sin actividad) | Sin cambios |

**Blendeado cuenta completa (casi final, ~9 min de cierre):** Gasto $12.62, Impresiones 2,052, Clicks 50, CTR 2.44%, Leads confirmados 3, CPL blendeado **$4.21**.

**Resto de la cuenta — todo PAUSED** (confirmado vía `ads_get_ad_entities` sin filtro de fecha, 17 campañas, sin cambios hoy): COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales.

---

## 📊 Análisis e Insights

1. **Segundo mejor CPL desde el recorte de presupuesto del 02-dic, y mejor CTR del mismo período:** el CPL blendeado baja a **$4.21** (-27.2% vs. los $5.78 finales de ayer), solo por detrás del $1.98 del 2026-12-04. El CTR blendeado sube a **2.44%** (+1.26pp vs. 1.18% de ayer) — el mejor dato desde el recorte del 02-dic, superando incluso el 2.18% del 04-dic. A diferencia del 08-dic (donde el CPL mejoraba pese a un CTR en caída), hoy la mejora de CPL viene acompañada de una mejora real de eficiencia por impresión.
2. **El gasto vuelve a superar levemente el tope teórico de $12/día** (4 campañas × $3/día): cierra en $12.62 (+5.2% sobre el tope), el segundo día con sobregasto desde el recorte del 02-dic, aunque mucho más leve que el del 06-dic ($15.71, +30.9%). Ningún cambio manual de presupuesto lo explica (`ads_account_get_activity_logs` sin entradas; los 4 ad sets confirman `daily_budget=$3` sin modificar).
3. **GT \| Odoo rompe su racha de 2 días consecutivos en cero leads**, con 1 lead a **$2.52 de CPL** y el mejor CTR individual del día (3.37%) — señal positiva tras haber revertido el lead del 05-dic.
4. **COL \| Odoo logra su 2º día consecutivo con al menos 1 lead** (1 el 07-dic, 1 hoy) — rompe el patrón de recuperaciones alternas de un solo día que se venía observando desde el recorte del 02-dic, aunque todavía es pronto para llamarlo una racha sostenida.
5. **PY \| Odoo encadena su 3er día consecutivo con al menos 1 lead** (2 el 06-dic, 1 el 07-dic, 1 hoy) — la racha más larga documentada en el período desde el recorte del 02-dic, con un CPL individual ($3.99) más alto que los días anteriores ($2.06, $2.20) pero aún dentro de rango razonable.
6. **SLV \| Odoo encadena su 4º día consecutivo en cero leads** tras su única recuperación del período (04-dic) — sigue siendo la campaña más rezagada entre las 4 \| Odoo, a pesar de un CTR (1.85%) superior al de GT y PY.
7. **3 leads totales en la cuenta, el mejor dato desde el 06-dic (2 leads) pero todavía por debajo de los picos de 6 leads registrados el 02-dic y el 04-dic** — mejora de volumen moderada, no una vuelta a los niveles altos previos al recorte.
8. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) a nivel cuenta y **`ads_get_errors` no devolvió errores** de entrega o publicación. Sin embargo, la llamada de `ads_get_ad_entities` sí marcó puntualmente el ad set del evento "Cotiza en segundos" con un **score de fatiga de creativo de 0.32** (por encima del umbral de 0.25 de Ads Manager) a pesar de que ese ad set lleva 14 días consecutivos en $0.00 de gasto — señal a confirmar en Ads Manager, posiblemente resto de actividad orgánica o de un período previo con gasto.
9. **Séptimo día consecutivo sin ninguna acción manual del equipo** (`ads_account_get_activity_logs`: 0 entradas) — los recortes del 02-dic siguen vigentes sin ajuste; la mejora de CPL y CTR de hoy reduce la urgencia inmediata, pero sigue pendiente sin respuesta registrada la recomendación de revisar el recorte con Sebas Tenjo.
10. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 7º día; SLV desde el 25-nov, 14º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin gasto: "Cotiza en segundos" 14º día consecutivo en $0.00, "El futuro de la gestión de nómina" ~30 días sin reportar métricas.
11. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno en las campañas — rutina de solo lectura/análisis (`ads_get_ad_entities` a nivel cuenta, campaña y ad set con `date_preset=today`/`yesterday` filtrando `effective_status`, `ads_account_get_activity_logs`, `ads_insights_anomaly_signal`, `ads_get_errors`); no se modificó presupuesto, targeting, copy ni creativo de ninguna campaña.

**Cambios manuales en Meta:** ninguno hoy (`ads_account_get_activity_logs` sin entradas para el rango 2026-12-08 06:00 – 2026-12-09 06:00 UTC). Los cambios vigentes siguen siendo los del 02-dic (2 pausas de campaña + 4 recortes de presupuesto de ad set, ver [[Reports/2026-12-02 - Reporte Performance]]).

**Repositorio:** sin incidentes — `HEAD` ya estaba en `main`, sincronizado con `origin/main`, al iniciar la rutina; no fue necesario ningún fast-forward ni corrección.

---

## 🔬 Investigación Realizada

- Se confirmó la zona horaria de la cuenta (`timezone_name=America/Guatemala`) vía `ads_get_ad_entities` a nivel cuenta, confirmando que "hoy" de la cuenta = 2026-12-08 (casi final, ~9 min de cierre).
- Se consultó `ads_get_ad_entities` (nivel cuenta) con `date_preset=today` (→ 08-dic) y `date_preset=yesterday` (→ 07-dic), comparando esta última contra las cifras ya publicadas en [[Reports/2026-12-07 - Reporte Performance]] (gasto $11.55, 1,698 impresiones, 20 clicks, 2 leads, CPL $5.78) — coincidencia cercana ($11.57/1,710/20/2 leads vía `date_preset=yesterday`, drift mínimo de cierre ya documentado en rutinas anteriores).
- Se consultó `ads_get_ad_entities` (nivel campaña) con `date_preset=today`, filtrando `effective_status=ACTIVE`, para las 4 campañas \| Odoo y los 2 eventos.
- Se consultó `ads_get_ad_entities` (nivel campaña, sin filtro de fecha) para listar la cuenta completa y confirmar las 17 campañas en `effective_status=PAUSED`, sin cambios vs. días anteriores.
- Se consultó `ads_get_ad_entities` a nivel ad set para los 4 ad sets activos de las campañas \| Odoo, confirmando `daily_budget=$3` sin cambios.
- Se consultó `ads_account_get_activity_logs` para el rango 2026-12-08 06:00 – 2026-12-09 06:00 UTC (día completo de la cuenta): **0 entradas** — sin actividad manual del equipo hoy.
- Se ejecutó `ads_insights_anomaly_signal` sobre la cuenta: sin anomalías de solapamiento de subasta, fatiga de creativo o audiencia estrecha a nivel cuenta.
- Se ejecutó `ads_get_errors` sobre la cuenta: sin errores bloqueantes de publicación o entrega.
- Se auditó `git status`/`git log`: `HEAD` ya estaba en `main`, sincronizado con `origin/main`, sin necesidad de corrección.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica (blendeada, cuenta completa) | 2026-12-08 (casi final, ~9 min de cierre) | 2026-12-07 (final, publicado) | Meta | Status |
|---|---|---|---|---|
| CPL Promedio | **$4.21** | $5.78 | $6-7 | 🟢 Mejora -27.2% vs. ayer, 2º mejor del período desde el recorte del 02-dic (solo detrás del $1.98 del 04-dic) |
| Gasto Total | $12.62 | $11.55 | - | 🟡 +9.3%, segundo día con sobregasto leve sobre el tope teórico de $12/día (muy por debajo del +30.9% del 06-dic) |
| Leads Totales | 3 | 2 | 4-5/día | 🟡 Bajo meta, pero el mejor dato desde el 06-dic |
| CTR Promedio | 2.44% | 1.18% | 3-4% | 🟢 +1.26pp, mejor CTR del período desde el recorte del 02-dic (supera el 2.18% del 04-dic) |
| Impresiones | 2,052 | 1,698 | - | 🟢 +20.8% |
| Clicks | 50 | 20 | - | 🟢 +150.0% |
| Campañas activas sin ningún lead | 1 (SLV \| Odoo) | 2 (SLV, GT \| Odoo) | - | 🟢 Baja de 2 a 1 |
| Mejor campaña del día | GT \| Odoo ($2.52 CPL, 1 lead, CTR 3.37%) | PY \| Odoo ($2.20 CPL, 1 lead, CTR 0.89%) | - | — |
| Cambios de campaña ejecutados hoy | **0** | 0 | - | 🔕 Séptimo día consecutivo sin actividad manual |

---

## 📋 Proximas Acciones

- [ ] Confirmar al cierre formal del 2026-12-08 si el conteo de leads (3 confirmados hoy) se mantiene o sube por atribución tardía — generar `Reports/2026-12-08 - Reporte Performance.md` cuando cierre el día.
- [ ] Dar seguimiento a si la mejora de CTR (2.44%, la mejor desde el recorte del 02-dic) se sostiene otro día o es puntual, como ya ocurrió con el pico de CPL del 04-dic.
- [ ] Verificar en Ads Manager la señal de fatiga de creativo (score 0.32) marcada en el ad set del evento **"Cotiza en segundos"**, que lleva 14 días consecutivos en $0.00 de gasto — confirmar si el score refleja actividad orgánica o un remanente de un período anterior con gasto.
- [ ] Dar seguimiento a si la racha de 3 días consecutivos con leads de **PY \| Odoo** se sostiene un cuarto día o se corta.
- [ ] Confirmar si **COL \| Odoo** sostiene su 2º día consecutivo con leads un tercer día, o si vuelve al patrón de recuperaciones de un solo día.
- [ ] Confirmar si **GT \| Odoo** sostiene el lead recuperado hoy o vuelve a caer a cero.
- [ ] Seguir de cerca **SLV \| Odoo** (4º día consecutivo en cero) — es la única de las 4 \| Odoo sin ninguna señal de recuperación desde el 04-dic.
- [ ] Vigilar si el gasto vuelve a superar el tope teórico de $12/día un tercer día consecutivo distinto, o si se normaliza.
- [ ] **Escalar con Sebas Tenjo la revisión del presupuesto de $3/día** en las 4 campañas \| Odoo — pendiente sin respuesta registrada desde hace siete días; la mejora de hoy reduce la urgencia inmediata pero no resuelve la pregunta de fondo.
- [ ] Dar seguimiento a si **GT \| Beco** y **PY \| Beco**, pausadas desde el 02-dic, se reactivan o permanecen pausadas — con **SLV \| Beco** (pausada desde 25-nov), las 3 campañas \| Beco de la cuenta siguen inactivas.
- [ ] Verificar en Ads Manager por qué **"Evento: Cotiza en segundos"** sigue en $0.00 de gasto (14º día consecutivo).
- [ ] Verificar en Ads Manager por qué **"Evento: El futuro de la gestión de nómina"** sigue sin reportar gasto ni métricas (~30 días).
- [ ] Pendiente heredado: decidir el futuro de las 17 campañas históricas pausadas.

---

## 🔗 Enlaces

- [[Reports/2026-12-07 - Reporte Performance]] — reporte final y verificado del día de comparación, usado como base en esta nota.
- [[Daily notes/2026-12-08 - Resumen del Dia]] — nota del día anterior.
- Tags: #daily-note #summary #meta-ads #octopus
