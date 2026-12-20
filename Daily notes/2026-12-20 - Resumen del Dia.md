---
date: 2026-12-20
aliases: [resumen-2026-12-20]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2026-12-20

> [!info] Nota sobre la fecha y los datos (mismo patrón horario de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:50 UTC del 20-dic** (≈ 23:50 del 2026-12-19 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta **todavía no cambiaba a 2026-12-20**: `date_preset=today` resolvió a **2026-12-19** (casi final, faltan ~10 minutos de cierre). Se usa como base de comparación el reporte **final** ya publicado de **2026-12-18** ([[Reports/2026-12-18 - Reporte Performance]]: CPL $7.73, 8 leads, $61.82 de gasto). Se mantiene el nombre de archivo `2026-12-20` siguiendo el patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse, no el período cubierto).
>
> **Higiene de repositorio:** al iniciar esta rutina, `main` local estaba 2 commits por detrás de `origin/main` (`1c56aa4` → `1f9ec22`, correspondientes a "Add Daily Summary - 2026-12-19" y "Add Daily Performance Report - 2026-12-18"). Se sincronizó con fast-forward antes de escribir este archivo.

---

## 🎯 Campañas Revisadas

**🟢 El CPL blendeado se recupera con fuerza y vuelve a quedar dentro del rango meta, revirtiendo el retroceso del día anterior — pero COL se desploma a 0 leads tras ser el mejor ad set del día previo.** `ads_account_get_activity_logs` para el rango 2026-12-19 06:00 – 2026-12-20 05:50 UTC (día completo de la cuenta) devolvió **0 entradas** — sin cambios manuales hoy. La campaña PY sigue pausada (confirmado vía `ads_get_ad_entities`: todas las variantes de PY — Odoo, Beco y la histórica "Conversión Clientes Potenciales" — en `effective_status: PAUSED`).

| Ad set (campaña) | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|
| 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $43.59 | 96.9% | 4,692 | 95 | 2.02% | 5 | **$8.72** |
| 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $7.02 | 87.75% | 1,044 | 26 | 2.49% | 3 | **$2.34** |
| 🔴 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $3.84 | 48.0% | 342 | 3 | 0.88% | 0 | — (0 leads, sin conversión) |
| ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic 10:05 AM, Sebas Tenjo) | — | $0.00 | — | 0 | 0 | — | 0 | — (3er día completo pausada) |
| ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (19º día) |
| ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (19º día) |
| ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (26º día) |
| ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (27º día sin gasto) |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Blendeado cuenta completa (casi final, ~10 min de cierre, verificado a nivel `ad_account` contra la suma de las 3 ad sets activas — coincide exactamente):** Gasto **$54.45**, Impresiones 6,078, Clicks 124, CTR **2.04%**, Leads **8**, CPL blendeado **$6.81**.

**Resto de la cuenta — todo PAUSED**, sin cambios adicionales de status hoy (ninguna entrada nueva en el activity log).

---

## 📊 Análisis e Insights

1. **El CPL blendeado se recupera con fuerza y vuelve a entrar dentro del rango meta de $6-7.** Baja de $7.73 (final, 18-dic) a **$6.81 (-11.9%)**, con **menos gasto** (-11.9%, $61.82→$54.45) y el **mismo número de leads** (8), una combinación favorable: se gastó menos para el mismo resultado. CTR también mejora: 1.90%→**2.04% (+0.14pp)**, aunque sigue lejos del piso meta de 3%.
2. **GT, responsable del retroceso de ayer, se recupera: su CPL baja una quinta parte y gana un lead más.** Pasa de $11.28 (4 leads) a **$8.72 (-22.7%, leads 4→5)**, con CTR mejorando de 1.76% a 2.02%. Sigue siendo el peor CPL individual de las 3 campañas activas y, con $43.59 de $54.45, concentra el **80.1% del gasto de la cuenta** (vs. 73.0% ayer) — una concentración aún mayor que el día anterior, pese a la mejora.
3. **Hallazgo nuevo y preocupante: COL se desploma de ser el mejor ad set del día anterior a cero leads hoy.** Pasa de CPL $3.77 (2 leads, CTR 2.70%, mejor del período) a **0 leads** con solo 3 clicks sobre 342 impresiones (**CTR 0.88%, -1.82pp**) — la caída de CTR más fuerte registrada en el período documentado reciente para cualquier ad set. El gasto también cae a $3.84 (48.0% del presupuesto de $8, vs. 94.1% ayer), señal de que el sistema de entrega está limitando la exposición ante la falta de respuesta. Sin cambios manuales registrados (activity log en 0), por lo que no hay una causa operativa visible — podría ser variación puntual de subasta/audiencia o el inicio de fatiga de creativo no capturada aún por `ads_insights_anomaly_signal` en este ad set específico.
4. **SLV tiene su mejor día del período reciente.** CPL $4.59→**$2.34 (-49.0%)**, leads 2→3, CTR 2.14%→**2.49% (+0.35pp)**, aunque queda más lejos de agotar su presupuesto (87.75% vs. 114.8% ayer, es decir, generó más leads gastando relativamente menos).
5. **La fatiga de creativo en el ad set de GT (`120257650564020211`, "CP \| Advantage + Sugerencias \| OCT") se señala de nuevo, ya van varios días consecutivos.** `ads_insights_anomaly_signal` repite la alerta de `creative_fatigue` sobre el mismo objeto, sin score numérico explícito en esta consulta (a diferencia de la rutina anterior, que reportó 0.32/1). La recomendación de la herramienta no cambia: rotar creativo cada 2-3 semanas, variar formatos (estático/video/carrusel) y ampliar audiencia — pendiente de acción pese a la mejora de CPL de GT hoy.
6. **Tercer día completo con PY pausada** (desde la pausa manual de Sebas Tenjo el 17-dic a las 10:05 AM) — cero actividad, cero gasto. `ads_account_get_activity_logs` no registró ningún cambio manual nuevo hoy.
7. **`ads_get_errors` sobre la cuenta devolvió lista limpia (`[]`)**, sin errores de entrega o publicación — la caída de COL no tiene una causa técnica visible.
8. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 19º día; SLV desde el 25-nov, 26º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia — "Cotiza en segundos" lleva ya 27 días consecutivos en $0.00 de gasto.
9. No se realizó investigación externa de competencia ni de tendencias de mercado en esta rutina — fue una rutina de solo lectura/análisis sobre la cuenta de Meta Ads vía MCP.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno en Meta Ads — rutina de solo lectura/análisis. No se modificó presupuesto, targeting, copy ni creativo de ninguna campaña, pese a la fatiga de creativo persistente en el ad set de GT y al desplome inexplicado de COL.

**Cambios manuales en Meta:** ninguno hoy. `ads_account_get_activity_logs` sobre el rango completo del día de cuenta (2026-12-19 06:00 – 2026-12-20 05:50 UTC) devolvió **0 entradas**.

**Repositorio:** `main` local se sincronizó por fast-forward con `origin/main` (2 commits: "Add Daily Summary - 2026-12-19" y "Add Daily Performance Report - 2026-12-18") antes de escribir este archivo.

---

## 🔬 Investigación Realizada

- `ads_get_ad_entities` nivel `adset` (`date_preset=today`, filtrando `effective_status=ACTIVE`) y nivel `ad_account` (`date_preset=today`): datos de gasto, impresiones, clicks, CTR, leads y CPL para los 3 ad sets \| Odoo activos (GT, SLV, COL), con verificación exacta contra el total de cuenta (gasto, impresiones, clicks y leads cuadran al dólar/unidad).
- `ads_get_ad_entities` nivel `campaign` filtrando por nombre "PY": confirmó `effective_status: PAUSED` en las 3 variantes de PY (Odoo, Beco, y la histórica "Conversión Clientes Potenciales") — la pausa manual del 17-dic sigue vigente, sin reactivación.
- `ads_account_get_activity_logs` (rango 2026-12-19 06:00 – 2026-12-20 05:50 UTC, día completo de cuenta): **0 entradas** — sin cambios manuales hoy.
- `ads_insights_anomaly_signal` sobre la cuenta completa: **fatiga de creativo** detectada de nuevo únicamente en el ad set de GT (`120257650564020211`), sin score numérico explícito en esta consulta.
- `ads_get_errors` sobre la cuenta: `[]`, sin errores de entrega o publicación.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica | 2026-12-19 (hoy, casi final) | 2026-12-18 (ayer, final) | Variación |
|---|---|---|---|
| CPL (blendeado) | **$6.81** | $7.73 | 🟢 -11.9% (dentro del rango meta $6-7) |
| CTR (blendeado) | 2.04% | 1.90% | 🟢 +0.14pp (sigue bajo meta 3-4%) |
| Leads totales | 8 | 8 | ⚪ sin cambio |
| Gasto total | $54.45 | $61.82 | 🟢 -11.9% (dato casi final, faltan ~10 min de cierre; mismo número de leads con menos gasto) |
| Impresiones | 6,078 | 8,420 | 🔴 -27.8% |
| Clicks | 124 | 160 | 🔴 -22.5% |
| Cambios manuales ejecutados | 0 | 0 | ⚪ otro día sin incidentes manuales |
| Anomalías detectadas | 🔴 Fatiga de creativo en ad set de GT (sin score numérico esta vez) | 🔴 Fatiga de creativo en el mismo ad set de GT (score 0.32/1) | 🔴 Alerta recurrente, misma causa raíz señalada desde hace varios días |

**Mejor/peor ad set del día (por CPL):** 🟢 SLV ($2.34, 3 leads, mejor día del período reciente) es el mejor del día — 🔴 COL (0 leads, CTR 0.88%, desplome súbito desde ser el mejor ad set de ayer) es el peor, aunque GT sigue siendo el que más gasto concentra (80.1% del total) con el CPL individual más alto ($8.72).

---

## 📋 Proximas Acciones

- [ ] **Investigar el desplome súbito de COL** (CPL n/a, 0 leads, CTR 0.88% vs. 2.70% ayer) — revisar el ad/creativo activo, posible fatiga no capturada aún por `ads_insights_anomaly_signal`, y si el sistema de entrega está limitando la exposición (gastó solo 48.0% del presupuesto vs. 94.1% ayer).
- [ ] **Actuar sobre la fatiga de creativo en el ad set de GT** (ID `120257650564020211`) — rotar creativo, variar formatos (estático/video/carrusel) y considerar ampliar audiencia, siguiendo la recomendación de `ads_insights_anomaly_signal`. Pendiente de acción desde hace varios días consecutivos pese a la mejora de CPL de GT hoy.
- [ ] Confirmar en Ads Manager el cierre final de 2026-12-19 (esta nota usa datos casi finales, ~10 min antes del cierre local) y contrastarlo en el próximo reporte de performance.
- [ ] Dar seguimiento a si la mejora de SLV (CPL $2.34, CTR 2.49%) se sostiene o es variación puntual de subasta.
- [ ] Confirmar con el equipo si se reactivará la campaña PY (pausada desde el 17-dic 10:05 AM) — ya van 3 días completos sin actividad ni gasto.
- [ ] Pendiente heredado: decidir el futuro de las 3 campañas \| Beco pausadas (GT/PY desde 02-dic, 19º día; SLV desde 25-nov, 26º día) y de las campañas históricas pausadas restantes.
- [ ] Pendiente heredado: evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin gasto — "Cotiza en segundos" lleva ya 27 días consecutivos en $0.00.

---

## 🔗 Enlaces

- [[Reports/2026-12-18 - Reporte Performance]] — último reporte final y verificado disponible (período 2026-12-18), usado como base de comparación numérica.
- [[Daily notes/2026-12-19 - Resumen del Dia]] — nota del día anterior.
- Tags: #daily-note #summary #meta-ads #octopus
