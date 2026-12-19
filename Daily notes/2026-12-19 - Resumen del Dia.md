---
date: 2026-12-19
aliases: [resumen-2026-12-19]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2026-12-19

> [!info] Nota sobre la fecha y los datos (mismo patrón horario de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:51 UTC del 19-dic** (≈ 23:51 del 2026-12-18 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta **todavía no cambiaba a 2026-12-19**: `date_preset=today` resolvió a **2026-12-18** (casi final, faltan ~9 minutos de cierre). Se usa como base de comparación el reporte final ya publicado de **2026-12-17** ([[Reports/2026-12-17 - Reporte Performance]]: CPL $5.06, 14 leads, $70.85 de gasto). Se mantiene el nombre de archivo `2026-12-19` siguiendo el patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse, no el período cubierto).
>
> **Higiene de repositorio:** al iniciar esta rutina, `main` estaba sincronizada con `origin/main` (`1c56aa4`), sin commits pendientes de push. Sin incidencias, a diferencia de la rutina del 18-dic.

---

## 🎯 Campañas Revisadas

**🔴 El CPL blendeado retrocede con fuerza tras el mejor día del período, impulsado principalmente por GT, cuya ad set con fatiga de creativo (señalada por tercer día consecutivo en rutinas anteriores) ahora muestra un score numérico de fatiga (0.32/1) y un CPL que se duplica.** `ads_account_get_activity_logs` para el rango 2026-12-18 06:00 – 2026-12-19 05:51 UTC (día completo de la cuenta) devolvió **0 entradas** — sin cambios manuales hoy, y la campaña PY sigue pausada (confirmado vía `ads_get_ad_entities` a nivel campaña: `effective_status: PAUSED`).

| Ad set (campaña) | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|
| 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $44.56 | 99.0% | 6,220 | 110 | 1.77% | 4 | **$11.14** |
| 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $7.49 | 93.6% | 699 | 19 | 2.72% | 2 | **$3.75** |
| 🟡 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.17 | 114.6% | 1,403 | 30 | 2.14% | 2 | **$4.59** |
| ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde ayer 10:05 AM, Sebas Tenjo) | — | $0.00 | — | 0 | 0 | — | 0 | — (1er día completo pausada) |
| ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (18º día) |
| ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (18º día) |
| ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (25º día) |
| ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (26º día sin gasto) |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Blendeado cuenta completa (casi final, ~9 min de cierre, verificado a nivel `ad_account` contra la suma de las 3 ad sets activas — coincide exactamente):** Gasto **$61.22**, Impresiones 8,322, Clicks 159, CTR **1.91%**, Leads **8**, CPL blendeado **$7.65**.

**Resto de la cuenta — todo PAUSED**, sin cambios adicionales de status hoy (ninguna entrada nueva en el activity log).

---

## 📊 Análisis e Insights

1. **El CPL blendeado retrocede con fuerza y vuelve a quedar por encima del rango meta, revirtiendo la recuperación del día anterior.** Sube de $5.06 (final, 17-dic) a **$7.65 (+51.2%)**, por encima del rango meta de $6-7. La caída llega con **menos gasto** (-13.6%, $70.85→$61.22) y una **baja fuerte de leads** (-42.9%, 14→8), ahora con una campaña activa menos (PY, pausada desde ayer).
2. **GT es el principal responsable del retroceso: su CPL se duplica con creces.** Pasa de $5.50 (9 leads) a **$11.14 (+102.5%, leads 9→4)** — el peor CPL individual de GT en el período documentado reciente. Por primera vez en varios días, GT queda **por debajo de su presupuesto diario** (99.0% vs. 109.9% ayer), señal de que la subasta/calidad del anuncio se debilitó y no solo que gastó más por el mismo resultado.
3. **La fatiga de creativo señalada por tercer día consecutivo en la rutina anterior ahora se acompaña de un score numérico explícito: 0.32 sobre 1** (Ads Manager marca fatiga por encima de 0.25) en el mismo ad set de GT (`120257650564020211`, "CP \| Advantage + Sugerencias \| OCT") — el score más alto entre los 5 ad sets evaluados por `ads_insights_anomaly_signal`. El momento coincide directamente con el desplome de CPL/leads de GT descrito en el punto anterior, reforzando que la fatiga de creativo es probablemente la causa principal, no solo una correlación.
4. **COL y SLV se mueven en direcciones opuestas y en sentido contrario a GT.** COL mejora: CPL $5.16→**$3.75 (-27.3%)**, CTR 1.41%→**2.72% (+1.31pp, el mejor salto de CTR del día)**, y por primera vez en varios días queda **por debajo de presupuesto** (93.6% vs. 129.0% ayer). SLV se mantiene estable con leve subida de CPL: $4.33→$4.59 (+6.0%, leads igual en 2), CTR mejora 1.98%→2.14%, y sobregasta un poco más (114.6% vs. 108.1%).
5. **Primer día completo con PY pausada (desde la pausa manual de ayer a las 10:05 AM) — cero actividad, cero gasto.** `ads_account_get_activity_logs` no registró ningún cambio manual nuevo hoy, por lo que la pausa sigue vigente sin reactivación ni ajuste.
6. **`ads_get_errors` sobre la cuenta devolvió lista limpia (`[]`)**, sin errores de entrega o publicación. No hay señales de bloqueo técnico detrás de la caída de CPL de GT — todo apunta a fatiga de creativo y/o variación normal de subasta.
7. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 18º día; SLV desde el 25-nov, 25º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia — "Cotiza en segundos" lleva ya 26 días consecutivos en $0.00 de gasto.
8. No se realizó investigación externa de competencia ni de tendencias de mercado en esta rutina — fue una rutina de solo lectura/análisis sobre la cuenta de Meta Ads vía MCP.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno en Meta Ads — rutina de solo lectura/análisis. No se modificó presupuesto, targeting, copy ni creativo de ninguna campaña, pese a que la fatiga de creativo en el ad set de GT ahora tiene un score numérico explícito (0.32) y coincide con un desplome real de CPL/leads. No se probaron copys nuevos ni se iniciaron tests.

**Cambios manuales en Meta:** ninguno hoy. `ads_account_get_activity_logs` sobre el rango completo del día de cuenta (2026-12-18 06:00 – 2026-12-19 05:51 UTC) devolvió **0 entradas** — la pausa de PY del día anterior sigue vigente sin cambios adicionales.

**Repositorio:** `main` estaba sincronizada con `origin/main` al iniciar esta rutina; sin acciones de higiene necesarias.

---

## 🔬 Investigación Realizada

- `ads_get_ad_entities` nivel `adset` (`date_preset=today`, filtrando `effective_status=ACTIVE`) y nivel `ad_account` (`date_preset=today`): datos de gasto, impresiones, clicks, CTR, leads y CPL para los 3 ad sets \| Odoo activos (GT, SLV, COL), con verificación exacta contra el total de cuenta (gasto, impresiones, clicks y leads cuadran al dólar/unidad).
- `ads_get_ad_entities` nivel `campaign` filtrando por nombre "PY \| Odoo": confirmó `effective_status: PAUSED` — la pausa manual del 17-dic sigue vigente, sin reactivación.
- `ads_account_get_activity_logs` (rango 2026-12-18 06:00 – 2026-12-19 05:51 UTC, día completo de cuenta): **0 entradas** — sin cambios manuales hoy.
- `ads_insights_anomaly_signal` sobre la cuenta completa: **fatiga de creativo** detectada de nuevo únicamente en el ad set de GT (`120257650564020211`), ahora con **score numérico 0.32/1** (el más alto de los 5 ad sets evaluados) — el umbral de Ads Manager para marcar fatiga es 0.25.
- `ads_get_errors` sobre la cuenta: `[]`, sin errores de entrega o publicación.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica | 2026-12-18 (hoy, casi final) | 2026-12-17 (ayer, final) | Variación |
|---|---|---|---|
| CPL (blendeado) | **$7.65** | $5.06 | 🔴 +51.2% (por encima del rango meta $6-7) |
| CTR (blendeado) | 1.91% | 1.84% | 🟢 +0.07pp (sigue bajo meta 3-4%) |
| Leads totales | 8 | 14 | 🔴 -42.9% |
| Gasto total | $61.22 | $70.85 | 🟡 -13.6% (dato casi final, faltan ~9 min de cierre; una campaña activa menos, PY) |
| Impresiones | 8,322 | 9,931 | 🔴 -16.2% |
| Clicks | 159 | 183 | 🔴 -13.1% |
| Cambios manuales ejecutados | 0 | 1 (pausa de PY, Sebas Tenjo) | 🟢 día sin incidentes manuales |
| Anomalías detectadas | 🔴 Fatiga de creativo en ad set de GT (score 0.32/1) | 🔴 Fatiga de creativo en el mismo ad set de GT | 🔴 Cuarta alerta consecutiva, ahora con score numérico y coincidiendo con el peor CPL de GT del período |

**Mejor/peor ad set del día (por CPL):** 🟢 COL ($3.75, 2 leads, mejora fuerte vs. ayer) es el mejor del día — 🔴 GT ($11.14, el peor CPL individual reciente, 4 leads) es el peor, arrastrando el blendeado de toda la cuenta pese a ser la campaña de mayor presupuesto.

---

## 📋 Proximas Acciones

- [ ] **Actuar sobre la fatiga de creativo en el ad set de GT** (ID `120257650564020211`), ahora con score numérico 0.32/1 (por encima del umbral de 0.25) y coincidiendo con el peor CPL individual reciente de la campaña ($11.14) — rotar creativo, variar formatos (estático/video/carrusel) y considerar ampliar audiencia, siguiendo la recomendación de `ads_insights_anomaly_signal`. Esta es ya la cuarta alerta consecutiva sin acción tomada.
- [ ] Confirmar en Ads Manager el cierre final de 2026-12-18 (esta nota usa datos casi finales, ~9 min antes del cierre local) y contrastarlo en el próximo reporte de performance.
- [ ] Dar seguimiento a si la mejora de COL (CPL $3.75, CTR 2.72%) se sostiene o es variación puntual de subasta.
- [ ] Confirmar con el equipo si se reactivará la campaña PY (pausada desde el 17-dic 10:05 AM) — primer día completo sin actividad ni gasto.
- [ ] Pendiente heredado: decidir el futuro de las 3 campañas \| Beco pausadas (GT/PY desde 02-dic, 18º día; SLV desde 25-nov, 25º día) y de las campañas históricas pausadas restantes.
- [ ] Pendiente heredado: evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin gasto — "Cotiza en segundos" lleva ya 26 días consecutivos en $0.00.

---

## 🔗 Enlaces

- [[Reports/2026-12-17 - Reporte Performance]] — último reporte final y verificado disponible (período 2026-12-17), usado como base de comparación numérica.
- [[Daily notes/2026-12-18 - Resumen del Dia]] — nota del día anterior.
- Tags: #daily-note #summary #meta-ads #octopus
