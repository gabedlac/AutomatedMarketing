---
date: 2026-12-08
aliases: [resumen-2026-12-08]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2026-12-08

> [!warning] Nota sobre la fecha y los datos (mismo desajuste de zona horaria de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:51 UTC del 08-dic** (≈ 23:51 del 2026-12-07 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta **todavía no cambiaba a 2026-12-08**: `date_preset=today` resolvió a **2026-12-07** (casi final, faltan ~9 minutos de cierre) y `date_preset=yesterday` resolvió a **2026-12-06** (final, ya publicado en [[Reports/2026-12-06 - Reporte Performance]]). Por lo tanto, los datos de "hoy" en esta nota corresponden en realidad al día **2026-12-07** (casi final) y la comparación es contra **2026-12-06** (final). Se mantiene el nombre de archivo `2026-12-08` siguiendo el mismo patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse). Aún no existe `Reports/2026-12-07 - Reporte Performance` porque ese día no ha cerrado formalmente.
>
> **Higiene de repositorio:** al iniciar esta rutina, `HEAD` estaba nuevamente **detached** (en el commit `2c7723c` "Add Daily Performance Report - 2026-12-06", ya presente en `origin/main`, mientras la referencia local `main` estaba 2 commits por detrás, sin el commit del reporte del 06-dic ni el resumen del 07-dic). Se corrigió con `git checkout main` + `git merge --ff-only origin/main` — fast-forward limpio, sin conflictos ni pérdida de trabajo. Este problema intermitente de `HEAD` detached ya se había documentado en el reporte del 06-dic; sigue reapareciendo de forma esporádica entre corridas.

---

## 🎯 Campañas Revisadas

**🔕 Sexto día consecutivo sin actividad manual del equipo:** `ads_account_get_activity_logs` para el rango 2026-12-07 06:00 – 2026-12-08 06:00 UTC (día completo de la cuenta) devolvió **0 entradas** — los presupuestos de $3.00/día en las 4 campañas \| Odoo, recortados el 02-dic por Sebas Tenjo, se mantienen sin cambios por sexto día consecutivo (confirmado también a nivel ad set: los 4 ad sets activos siguen en `daily_budget=$3`).

| Campaña | Status | Gasto | Impresiones | Clicks | CTR | Leads | CPL | Cambio hoy |
|---|---|---|---|---|---|---|---|---|
| 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $3.35 | 271 | 4 | 1.48% | 1 | **$3.35** | Recupera el lead perdido ayer (0 → 1); continúa el patrón de recuperaciones alternas de un solo día |
| 🟢 PY \| Odoo \| CP \| Servicios | ACTIVE | $2.17 | 550 | 5 | 0.91% | 1 | **$2.17** | Mejor CPL individual del día; 2º día consecutivo con al menos 1 lead (ayer 2, hoy 1) — primera racha de más de un día desde el recorte del 02-dic |
| 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $2.75 | 442 | 6 | 1.36% | 0 | — | 3er día consecutivo en cero tras su única recuperación (04-dic) |
| 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $3.12 | 404 | 5 | 1.24% | 0 | — | 2º día consecutivo en cero tras revertir el lead del 05-dic |
| ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (6º día) | Sin cambios |
| ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (6º día) | Sin cambios |
| ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | $0.00 | 0 | 0 | — | 0 | — (13º día consecutivo) | Sin cambios |
| ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (13º día consecutivo en $0.00) | Sin cambios |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (~29 días sin actividad) | Sin cambios |

**Blendeado cuenta completa (casi final, ~9 min de cierre):** Gasto $11.39, Impresiones 1,667, Clicks 20, CTR 1.20%, Leads confirmados 2, CPL blendeado **$5.70**.

**Resto de la cuenta — todo PAUSED** (confirmado vía `ads_get_ad_entities` sin filtro de fecha, 17 campañas, sin cambios hoy): COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales.

---

## 📊 Análisis e Insights

1. **Primera mejora de CPL en tres días, rompiendo la racha de deterioro:** el CPL blendeado baja a **$5.70** (-27.5% vs. los $7.86 finales de ayer), con los mismos **2 leads** pero un gasto -27.5% menor ($15.71 → $11.39) — el mejor CPL desde el $5.15 del 2026-12-05, aunque todavía por encima de ese piso.
2. **El gasto vuelve a quedar por debajo del tope teórico de $12/día** (4 campañas × $3/día) tras el único día de sobregasto registrado (06-dic, $15.71, +30.9% sobre el tope) — hoy cierra en $11.39, dentro del tope, sin ningún cambio manual de presupuesto (`ads_account_get_activity_logs` sin entradas; los 4 ad sets confirman `daily_budget=$3` sin modificar).
3. **El CTR blendeado empeora a pesar de la mejora de CPL:** cae a 1.20% (-0.79pp vs. 1.99% de ayer), con clicks -47.4% (38 → 20) e impresiones -12.7% (1,910 → 1,667) — la mejora de CPL de hoy viene de un gasto y volumen menores, no de una mejora de eficiencia por impresión.
4. **COL \| Odoo recupera el lead perdido ayer** (0 → 1, CPL $3.35, CTR 1.48%) — continúa el patrón ya observado de recuperaciones alternas de un solo día, sin mostrar aún una racha sostenida.
5. **PY \| Odoo encadena su 2º día consecutivo con al menos un lead** (2 leads el 06-dic, 1 lead hoy) — es la primera vez en el período documentado que esta campaña logra leads en dos días seguidos desde el recorte de presupuesto del 02-dic, aunque el CPL individual sube levemente ($2.06 → $2.17) y es, junto con COL, la única campaña con el mejor CPL del día.
6. **SLV \| Odoo encadena su 3er día consecutivo en cero leads** tras su única recuperación del período (04-dic) — sigue siendo, junto con GT, la campaña más rezagada entre las 4 \| Odoo.
7. **GT \| Odoo permanece en cero por segundo día consecutivo**, tras revertir el lead que había logrado el 05-dic — su CTR (1.24%) se mantiene similar al de ayer (1.98%) pero sin traducirse en conversión.
8. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) y **`ads_get_errors` no devolvió errores** de entrega o publicación — la mejora de CPL de hoy no tiene una causa técnica identificada; es consistente con la alta variabilidad día a día ya observada sobre presupuestos pequeños ($3/día).
9. **Sexto día consecutivo sin ninguna acción manual del equipo** (`ads_account_get_activity_logs`: 0 entradas) — los recortes del 02-dic siguen vigentes sin ajuste; aunque el CPL mejoró hoy, sigue pendiente sin respuesta registrada la recomendación de revisar el recorte con Sebas Tenjo, reforzada tras el peor CPL del período ($7.86) registrado apenas ayer.
10. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 6º día; SLV desde el 25-nov, 13º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad: "Cotiza en segundos" 13º día consecutivo en $0.00, "El futuro de la gestión de nómina" ~29 días sin reportar métricas.
11. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno en las campañas — rutina de solo lectura/análisis (`ads_get_ad_entities` a nivel cuenta, campaña y ad set con `date_preset=today`/`yesterday` filtrando `effective_status`, `ads_account_get_activity_logs`, `ads_insights_anomaly_signal`, `ads_get_errors`); no se modificó presupuesto, targeting, copy ni creativo de ninguna campaña.

**Cambios manuales en Meta:** ninguno hoy (`ads_account_get_activity_logs` sin entradas para el rango 2026-12-07 06:00 – 2026-12-08 06:00 UTC). Los cambios vigentes siguen siendo los del 02-dic (2 pausas de campaña + 4 recortes de presupuesto de ad set, ver [[Reports/2026-12-02 - Reporte Performance]]).

**Repositorio:** `HEAD` detached corregido al inicio de la rutina (`git checkout main` + `git merge --ff-only origin/main`, fast-forward limpio); al cierre, `git status` limpio y `main` sincronizado con `origin/main`.

---

## 🔬 Investigación Realizada

- Se confirmó la zona horaria de la cuenta (`timezone_name=America/Guatemala`) vía `ads_get_ad_entities` a nivel cuenta, confirmando que "hoy" de la cuenta = 2026-12-07 (casi final, ~9 min de cierre).
- Se consultó `ads_get_ad_entities` (nivel cuenta) con `date_preset=today` (→ 07-dic) y `date_preset=yesterday` (→ 06-dic), comparando esta última contra las cifras ya publicadas en [[Reports/2026-12-06 - Reporte Performance]] (gasto $15.71, 1,910 impresiones, 38 clicks, 2 leads, CPL $7.86) — coincidencia cercana ($15.78/1,916/38/2 leads vía `date_preset=yesterday`, drift mínimo de cierre ya documentado).
- Se consultó `ads_get_ad_entities` (nivel campaña) con `date_preset=today`, filtrando `effective_status=ACTIVE`, para las 4 campañas \| Odoo y los 2 eventos.
- Se consultó `ads_get_ad_entities` (nivel campaña, sin filtro de fecha) para listar la cuenta completa y confirmar las 17 campañas en `effective_status=PAUSED`, sin cambios vs. días anteriores.
- Se consultó `ads_get_ad_entities` a nivel ad set para los 4 ad sets activos de las campañas \| Odoo, confirmando `daily_budget=$3` sin cambios.
- Se consultó `ads_account_get_activity_logs` para el rango 2026-12-07 06:00 – 2026-12-08 06:00 UTC (día completo de la cuenta): **0 entradas** — sin actividad manual del equipo hoy.
- Se ejecutó `ads_insights_anomaly_signal` sobre la cuenta: sin anomalías de solapamiento de subasta, fatiga de creativo o audiencia estrecha.
- Se ejecutó `ads_get_errors` sobre la cuenta: sin errores bloqueantes de publicación o entrega.
- Se auditó `git status`/`git fetch`: `HEAD` estaba detached al iniciar la rutina (2 commits por detrás de `origin/main`); se corrigió con fast-forward antes de continuar.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica (blendeada, cuenta completa) | 2026-12-07 (casi final, ~9 min de cierre) | 2026-12-06 (final, publicado) | Meta | Status |
|---|---|---|---|---|
| CPL Promedio | **$5.70** | $7.86 | $6-7 | 🟢 Mejora -27.5% vs. ayer, dentro del rango de meta por primera vez en 3 días |
| Gasto Total | $11.39 | $15.71 | - | 🟢 -27.5%, vuelve a quedar por debajo del tope teórico de $12/día |
| Leads Totales | 2 | 2 | 4-5/día | 🔴 Bajo meta, sin cambio vs. ayer (plano) |
| CTR Promedio | 1.20% | 1.99% | 3-4% | 🔴 -0.79pp, empeora pese a la mejora de CPL |
| Impresiones | 1,667 | 1,910 | - | 🔴 -12.7% |
| Clicks | 20 | 38 | - | 🔴 -47.4% |
| Campañas activas sin ningún lead | 2 (SLV, GT \| Odoo) | 3 (COL, SLV, GT \| Odoo) | - | 🟢 Baja de 3 a 2 |
| Mejor campaña del día | PY \| Odoo ($2.17 CPL, 1 lead, CTR 0.91%) | PY \| Odoo ($2.06 CPL, 2 leads, CTR 2.46%) | - | — |
| Cambios de campaña ejecutados hoy | **0** | 0 | - | 🔕 Sexto día consecutivo sin actividad manual |

---

## 📋 Proximas Acciones

- [ ] Confirmar al cierre formal del 2026-12-07 si el conteo de leads (2 confirmados hoy) se mantiene o sube por atribución tardía — generar `Reports/2026-12-07 - Reporte Performance.md` cuando cierre el día.
- [ ] **Escalar con Sebas Tenjo la revisión del presupuesto de $3/día** en las 4 campañas \| Odoo — aunque el CPL mejoró hoy, el peor CPL del período ($7.86) se registró apenas ayer; sigue sin respuesta registrada tras seis días sin ajuste.
- [ ] Dar seguimiento a si la racha de 2 días consecutivos con leads de **PY \| Odoo** se sostiene un tercer día o se corta, como ya ocurrió con COL y GT en semanas anteriores.
- [ ] Confirmar si **COL \| Odoo** rompe el patrón de recuperaciones de un solo día o vuelve a caer a cero mañana.
- [ ] Seguir de cerca **SLV \| Odoo** (3er día consecutivo en cero) y **GT \| Odoo** (2º día consecutivo en cero) — ninguna de las 4 \| Odoo ha mostrado todavía una racha sostenida de más de 2 días con leads desde el recorte del 02-dic.
- [ ] Vigilar si el gasto vuelve a superar el tope teórico de $12/día (como ocurrió el 06-dic) o si hoy marca el regreso a la normalidad.
- [ ] Dar seguimiento a si **GT \| Beco** y **PY \| Beco**, pausadas desde el 02-dic, se reactivan o permanecen pausadas — con **SLV \| Beco** (pausada desde 25-nov), las 3 campañas \| Beco de la cuenta siguen inactivas.
- [ ] Verificar en Ads Manager por qué **"Evento: Cotiza en segundos"** sigue en $0.00 de gasto (13º día consecutivo).
- [ ] Verificar en Ads Manager por qué **"Evento: El futuro de la gestión de nómina"** sigue sin reportar gasto ni métricas (~29 días).
- [ ] Seguir trabajando el CTR blendeado (1.20% hoy vs. meta 3-4%, empeoró vs. ayer) con pruebas A/B de creativo, evaluando primero por CTR y luego por CPL.
- [ ] Pendiente heredado: decidir el futuro de las 17 campañas históricas pausadas.
- [ ] Seguir revisando la configuración de la tarea programada — el `HEAD` detached/desincronizado con `origin/main` sigue reapareciendo de forma intermitente entre corridas.

---

## 🔗 Enlaces

- [[Reports/2026-12-06 - Reporte Performance]] — reporte final y verificado del día de comparación, usado como base en esta nota.
- [[Daily notes/2026-12-07 - Resumen del Dia]] — nota del día anterior.
- Tags: #daily-note #summary #meta-ads #octopus
