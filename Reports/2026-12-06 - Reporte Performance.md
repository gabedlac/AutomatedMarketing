---
date: 2026-12-06
report-type: Daily
period: 2026-12-06
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-06

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-06 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-07, datos finales (`date_preset=yesterday`, ya resuelto como día cerrado)

### 🎯 Métricas Clave (blendeado, 4 campañas con gasto + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$7.86** | $6-7 | 🔴 Supera el techo de meta por primera vez en el período documentado, +52.6% vs. ayer ($5.15) — el peor CPL desde el colapso del 03-dic ($11.30) |
| CTR | 1.99% | 3-4% | 🔴 Bajo meta, +0.25pp vs. ayer, mejora leve pero insuficiente |
| Leads Totales | 2 | 4-5/día | 🔴 Bajo meta, sin cambio vs. ayer (plano) |
| Gasto Total | $15.71 | — | 🔴 +52.7% vs. ayer ($10.29) — **supera el tope teórico de $12.00/día** (4 campañas × $3/día) en +30.9%, sin cambio manual de presupuesto registrado |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 1,910 | — | 🟢 +32.9% vs. ayer (1,437) |
| Clicks | 38 | — | 🟢 +52.0% vs. ayer (25) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **Sin atribución tardía — el cierre confirma el dato preliminar casi exacto:** la nota preliminar [[Daily notes/2026-12-07 - Resumen del Dia]] (generada ~9 minutos antes del cierre del día) ya reportaba 2 leads confirmados (CPL $7.71) y el mismo patrón de sobregasto. Al cierre formal, los 2 leads se mantienen exactamente iguales (0 en COL, 2 en PY, 0 en SLV, 0 en GT) — no hubo atribución tardía adicional en ninguna campaña. El gasto, las impresiones y los clicks finales ($15.71 / 1,910 / 38) muestran un drift ligero al alza respecto al preliminar ($15.42 / 1,880 / 37, +1.9% / +1.6% / +2.7%), consistente con el patrón de drift habitual de minutos finales del día.
>
> 🔴 **El gasto supera por primera vez el tope teórico de $12.00/día:** con los 4 ad sets \| Odoo confirmados en `daily_budget=$3` sin ningún cambio manual (`ads_account_get_activity_logs`: 0 entradas), el gasto real de hoy ($15.71) es +30.9% sobre el tope teórico — superior incluso al +28.5% ya observado en el dato preliminar. Es consistente con la flexibilidad de gasto diario de Meta (el sistema puede sobregastar un día y compensarlo en la semana), no con un error de configuración, pero es la primera vez que se observa en el período documentado y amerita vigilancia si se repite.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Gasto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 PY \| Odoo \| CP \| Servicios | ACTIVE | $4.12 | 569 | 14 | 2.46% | 2 | **$2.06** |
| — | 🔴 COL \| Odoo \| CP \| Servicios | ACTIVE | $4.19 | 307 | 5 | 1.63% | 0 | — (revierte el lead de ayer) |
| — | 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $3.61 | 479 | 8 | 1.67% | 0 | — (sin leads, 2º día consecutivo) |
| — | 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $3.79 | 555 | 11 | 1.98% | 0 | — (revierte el lead de ayer, 2ª vez en la semana) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (5º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (5º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (12º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (12º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (~28 días sin actividad) |

**Resto de la cuenta:** 17 campañas PAUSED sin gasto ni actividad, confirmadas vía `ads_get_ad_entities` filtrando `effective_status=PAUSED` (COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales). Sin cambios vs. días anteriores (confirmado por `ads_account_get_activity_logs`: 0 entradas).

---

## 💡 Insights Clave y Análisis

1. **Segundo día consecutivo de deterioro en CPL, con los mismos leads pero mucho más gasto:** la cuenta mantiene los **2 leads** de ayer, pero el gasto sube **+52.7%** ($10.29 → $15.71), llevando el CPL blendeado a **$7.86** (+52.6% vs. ayer) — el peor CPL del período documentado desde el colapso del 2026-12-03 ($11.30), y la primera vez que el CPL blendeado **supera el techo de meta de $7** en lugar de quedarse dentro de él.
2. **El gasto supera por primera vez el tope teórico de $12/día** (4 campañas × $3/día), cerrando en **$15.71** (+30.9% sobre el tope), sin que `ads_account_get_activity_logs` muestre ningún cambio manual de presupuesto — los 4 ad sets activos mantienen `daily_budget=$3` sin modificar. Es consistente con la flexibilidad de gasto diario de Meta, pero es la primera vez que se observa en el período y conviene vigilar si se repite en los próximos días.
3. **PY \| Odoo rompe su racha de 3 días consecutivos en cero leads**, logrando **2 leads a $2.06 de CPL** — el mejor CPL individual del día, con el mayor volumen (14 clicks, 569 impresiones) y el mejor CTR (2.46%) entre las 4 campañas \| Odoo. Es la primera señal positiva sostenida de esta campaña desde el colapso del 03-dic, aunque con solo un día de datos aún no se puede confirmar si es una recuperación duradera o puntual, como ya ocurrió con COL y GT en días anteriores.
4. **COL \| Odoo y GT \| Odoo revierten el lead que lograron ayer, ambas cayendo a cero:** COL pasa de 1 lead/$2.54 CPL/CTR 2.78% a 0 leads/CTR 1.63% (-1.15pp); GT pasa de 1 lead/$2.19 CPL/CTR 0.88% a 0 leads/CTR 1.98% (mejor CTR del día para esta campaña, pero sin conversión) — ambas confirman el patrón de recuperaciones de un solo día que se viene observando desde el recorte de presupuesto del 02-dic.
5. **SLV \| Odoo encadena su 2º día consecutivo en cero leads** tras su única recuperación del período (2 leads el 04-dic) — de las 4 campañas \| Odoo, ninguna ha mostrado todavía una recuperación sostenida de más de un día desde el recorte.
6. **El CTR blendeado mejora levemente** (1.99% vs. 1.74% ayer, +0.25pp) pero sigue muy por debajo de la meta de la cuenta (3-4%).
7. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) y **`ads_get_errors` no devolvió errores** de entrega o publicación — el deterioro de CPL y el sobregasto de hoy no tienen una causa técnica identificada.
8. **Quinto día consecutivo sin ninguna actividad manual del equipo** (`ads_account_get_activity_logs`, rango 2026-12-06 06:00–2026-12-07 06:00 UTC: 0 entradas) — los recortes de presupuesto a $3.00/día en las 4 campañas \| Odoo, aplicados el 2026-12-02 por Sebas Tenjo, siguen vigentes sin ajuste. Con dos días consecutivos de deterioro de CPL (el peor del período) y ahora un sobregasto sobre el tope teórico, se refuerza la urgencia de la recomendación —pendiente desde el reporte del 2026-12-03— de revisar el recorte con Sebas Tenjo.
9. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 5º día; SLV desde el 25-nov, 12º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad: "Cotiza en segundos" 12º día consecutivo en $0.00, "El futuro de la gestión de nómina" ~28 días sin reportar métricas.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Escalar con Sebas Tenjo la revisión del presupuesto de $3/día** en las 4 campañas \| Odoo — segundo día consecutivo de deterioro de CPL (el peor del período, $7.86, por primera vez sobre el techo de meta de $7) y primer día con sobregasto sobre el tope teórico de $12/día; la recomendación lleva pendiente desde [[Reports/2026-12-03 - Reporte Performance]] sin respuesta registrada.
- [ ] Vigilar si el sobregasto sobre el tope teórico de $12/día (hoy $15.71, +30.9%) se repite o se normaliza en los próximos días — de repetirse, confirmar con Meta/Sebas Tenjo si corresponde a la flexibilidad de gasto diario estándar o a un cambio de configuración no registrado en el activity log.

### Corto plazo
- [ ] Dar seguimiento a si la recuperación de **PY \| Odoo** (2 leads/$2.06 CPL tras 3 días en cero) es el inicio de una estabilización o un evento puntual, como ya ocurrió con COL y GT en días anteriores.
- [ ] Confirmar si **COL \| Odoo** y **GT \| Odoo**, que revirtieron ambas el lead del día anterior, logran romper el patrón de recuperaciones de un solo día.
- [ ] Seguir de cerca **SLV \| Odoo**, 2º día consecutivo en cero leads tras su única recuperación del período (04-dic).

### Mediano plazo
- [ ] Seguir trabajando el CTR general de la cuenta (1.99% vs. meta 3-4%) con pruebas A/B de creativo, priorizando CTR antes de CPL según los principios del proyecto.
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 17 campañas históricas pausadas.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, ya resuelto como 2026-12-06 — día completo y cerrado en la zona horaria de la cuenta, America/Guatemala) sobre `act_2530001557366648`.
- Se confirma el dato preliminar de [[Daily notes/2026-12-07 - Resumen del Dia]] (gasto $15.42, 1,880 impresiones, 37 clicks, 2 leads confirmados, CPL $7.71) con drift mínimo hacia el cierre final (gasto $15.71, 1,910 impresiones, 38 clicks, 2 leads, CPL $7.86) — **sin atribución tardía** en ninguna campaña; los 2 leads (0 COL, 2 PY, 0 SLV, 0 GT) son idénticos al preliminar.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Se verificó `ads_account_get_activity_logs` (rango 2026-12-06 06:00 – 2026-12-07 06:00 UTC): **0 entradas**, quinto día consecutivo sin cambios manuales desde la intervención del 02-dic. `ads_insights_anomaly_signal` tampoco encontró anomalías sobre la cuenta, y `ads_get_errors` no devolvió errores de entrega o publicación.
- **Nota sobre la nota diaria de este día:** siguiendo la convención ya establecida en rutinas anteriores (ver [[Reports/2026-12-05 - Reporte Performance]], sección de notas), la nota diaria preliminar que describe los datos de este período (2026-12-06) se publicó como [[Daily notes/2026-12-07 - Resumen del Dia]] (nombrada con la fecha de ejecución de esa rutina, no con la fecha del día que describe, por el desfase horario de la zona de la cuenta frente a UTC). Esta rutina **no crea un segundo archivo de "Daily notes"** para este período: la nota diaria correspondiente ya existe y queda enlazada directamente.
- Higiene de repositorio: al iniciar esta rutina, `HEAD` estaba nuevamente **detached** (en el commit `79c63a5` "Add Daily Summary - 2026-12-07", ya presente en `origin/main`, mientras la referencia local `main` estaba 1 commit por detrás). Se corrigió con `git checkout main` + `git merge --ff-only origin/main` — fast-forward limpio, sin conflictos ni pérdida de trabajo. Este problema ya se había resuelto en la rutina anterior (ver nota de [[Daily notes/2026-12-07 - Resumen del Dia]], que reportó `git status` limpio sin necesidad de corrección), por lo que no es persistente entre todas las corridas, pero sigue reapareciendo de forma intermitente — vale la pena seguir revisando la configuración de la tarea programada.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-07 - Resumen del Dia]] — nota preliminar de este día (publicada casi al cierre), ahora confirmada con los datos finales de este reporte.
- [[Reports/2026-12-05 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-06
**Próxima revisión:** 2026-12-08

Tags: #daily-note #performance #meta-ads #octopus
