---
date: 2026-12-05
report-type: Daily
period: 2026-12-05
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-05

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-05 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-06, datos finales (`date_preset=yesterday`, ya resuelto como día cerrado)

### 🎯 Métricas Clave (blendeado, 4 campañas con gasto + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$5.15** | $6-7 | 🟡 Dentro del techo de meta, pero +160.1% vs. ayer ($1.98) — el peor CPL desde el 03-dic |
| CTR | 1.74% | 3-4% | 🔴 Bajo meta, -0.44pp vs. ayer |
| Leads Totales | 2 | 4-5/día | 🔴 Bajo meta, -66.7% vs. ayer (6) |
| Gasto Total | $10.29 | — | 🟡 -13.5% vs. ayer ($11.90), consistente con la variabilidad habitual bajo el tope de $3/día por campaña |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 1,437 | — | 🔴 -19.6% vs. ayer (1,787) |
| Clicks | 25 | — | 🔴 -35.9% vs. ayer (39) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **Sin atribución tardía relevante — el retroceso se confirma al cierre:** la nota preliminar [[Daily notes/2026-12-06 - Resumen del Dia]] (generada ~9 minutos antes del cierre del día) ya reportaba 2 leads confirmados (CPL $5.11) y la fuerte caída en GT y SLV \| Odoo. Al cierre formal, los 2 leads se mantienen exactamente iguales (1 en COL, 0 en PY, 0 en SLV, 1 en GT) — no hubo atribución tardía adicional en ninguna campaña. El gasto, las impresiones y los clicks finales ($10.29 / 1,437 / 25) muestran un drift ligero al alza respecto al preliminar ($10.22 / 1,431 / 24, +0.7% / +0.4% / +4.2%), consistente con el patrón de drift habitual de minutos finales del día.
>
> 🔕 **Cuarto día consecutivo sin actividad manual del equipo** (`ads_account_get_activity_logs`, rango 2026-12-05 06:00–2026-12-06 06:00 UTC: 0 entradas) — los recortes de presupuesto a $3.00/día en las 4 campañas \| Odoo, aplicados el 2026-12-02 por Sebas Tenjo, siguen vigentes sin ajuste. El retroceso de hoy (peor CPL y menos leads desde el colapso del 03-dic) reabre la urgencia de la recomendación, pendiente desde el reporte del 2026-12-03, de revisar el recorte con Sebas Tenjo.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Gasto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|
| 1 | 🟡 GT \| Odoo \| CP \| Servicios | ACTIVE | $2.19 | 342 | 3 | 0.88% | 1 | **$2.19** |
| 2 | 🟡 COL \| Odoo \| CP \| Servicios | ACTIVE | $2.54 | 180 | 5 | 2.78% | 1 | **$2.54** |
| — | 🔴 PY \| Odoo \| CP \| Servicios | ACTIVE | $2.53 | 438 | 10 | 2.28% | 0 | — (sin leads, 3er día consecutivo) |
| — | 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $3.03 | 477 | 7 | 1.47% | 0 | — (sin leads, revierte por completo la recuperación de ayer) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (11º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (11º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (~27 días sin actividad) |

**Resto de la cuenta:** ~17 campañas PAUSED sin gasto ni actividad (COL | Beco, COL | Odoo versión de prueba anterior, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales). Sin cambios vs. días anteriores (confirmado por `ads_account_get_activity_logs`: 0 entradas).

---

## 💡 Insights Clave y Análisis

1. **El retroceso se confirma al cierre, sin atribución tardía adicional:** los 2 leads (1 en COL, 1 en GT) que ya reportaba el preliminar [[Daily notes/2026-12-06 - Resumen del Dia]] se mantienen exactamente iguales al cierre formal. El CPL blendeado cierra en **$5.15**, el peor del período documentado desde el colapso del 2026-12-03 ($11.30), con un gasto -13.5% respecto a ayer ($11.90 → $10.29).
2. **GT \| Odoo es la gran caída del período:** tras ser la gran historia de ayer (4 leads a $0.75 de CPL, CTR 3.98%, el mejor CPL individual documentado), hoy cae a **1 lead a $2.19 de CPL** con un CTR de apenas **0.88%** — el CTR más bajo de las 4 campañas \| Odoo hoy, incluso por debajo de SLV (1.47%). Es la primera señal clara de que la recuperación del 04-dic pudo ser puntual y no una estabilización del presupuesto de $3/día.
3. **SLV \| Odoo revierte por completo su recuperación:** tras romper el 04-dic su racha de 2 días en cero leads con 2 leads a $1.27 de CPL, hoy vuelve a **cero leads**, con un CTR de 1.47% (segundo más bajo del día, solo por encima de GT).
4. **COL \| Odoo logra 1 lead tras un día en cero:** recupera 1 lead a $2.54 de CPL, con el mejor CTR del día entre las 4 \| Odoo (2.78%), aunque sobre un volumen todavía bajo (5 clicks) — consistente con variabilidad normal de bajo volumen más que con una tendencia clara.
5. **PY \| Odoo encadena su 3er día consecutivo sin ningún lead**, pese a tener el mayor volumen de impresiones (438) y clicks (10) de las 4 campañas \| Odoo hoy — sigue siendo la única de las cuatro sin ninguna recuperación desde el colapso del 03-dic.
6. **El gasto total cae -13.5% vs. ayer ($10.29 vs. $11.90)**, dentro de la variabilidad normal de operar bajo el tope de $3/día en las 4 campañas \| Odoo (~$12.00 teórico vs. $10.29 real) — no hay evidencia de gasto fuera de lo esperado.
7. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) y **`ads_get_errors` no devolvió errores** de entrega o publicación — el retroceso de hoy no tiene una causa técnica identificada; es consistente con la alta variabilidad día a día que ya se viene observando sobre presupuestos pequeños ($3/día).
8. **Cuarto día consecutivo sin ninguna actividad manual del equipo** (`ads_account_get_activity_logs`: 0 entradas) — los recortes de presupuesto siguen vigentes sin ajuste desde el 02-dic. El resultado de hoy (peor CPL y menos leads desde el colapso del 03-dic) reabre la urgencia de la recomendación de revisión con Sebas Tenjo, que sigue pendiente de respuesta.
9. **Se cumple el plazo de seguimiento propuesto en [[Reports/2026-12-02 - Reporte Performance]]** ("dar seguimiento 2-3 días más antes de evaluar si el ahorro de gasto compensa la caída de volumen") — con 4 días de datos ya disponibles tras el recorte, el resultado acumulado es volátil día a día: ninguna de las 4 campañas \| Odoo ha mostrado una recuperación sostenida de más de un día.
10. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, SLV desde el 25-nov, 11º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad: "Cotiza en segundos" 11º día consecutivo en $0.00, "El futuro de la gestión de nómina" ~27 días sin reportar métricas.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Escalar con Sebas Tenjo la revisión del presupuesto de $3/día** en las 4 campañas \| Odoo — tras 4 días de datos, ninguna campaña muestra una recuperación sostenida de más de un día; el resultado de hoy (peor CPL y leads desde el colapso del 03-dic) reabre la urgencia de la recomendación pendiente desde [[Reports/2026-12-03 - Reporte Performance]].
- [ ] Investigar la fuerte caída de **GT \| Odoo** (de 4 leads/$0.75 CPL/CTR 3.98% el 04-dic a 1 lead/$2.19 CPL/CTR 0.88% hoy) — confirmar si la recuperación del 04-dic fue puntual.

### Corto plazo
- [ ] Dar seguimiento a **SLV \| Odoo**, que revirtió por completo su recuperación del día anterior (2 leads → 0).
- [ ] Evaluar pausar temporalmente **PY \| Odoo** si no genera ningún lead un día más — ya lleva 3 días consecutivos en cero pese al mayor volumen de tráfico de las 4 campañas \| Odoo.
- [ ] Documentar la decisión final sobre los recortes de presupuesto una vez el equipo responda.

### Mediano plazo
- [ ] Seguir trabajando el CTR general de la cuenta (1.74% vs. meta 3-4%) con pruebas A/B de creativo, priorizando CTR antes de CPL según los principios del proyecto — usar el 2.78% de COL \| Odoo de hoy como referencia.
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las ~17 campañas históricas pausadas.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, ya resuelto como 2026-12-05 — día completo y cerrado en la zona horaria de la cuenta, America/Guatemala) sobre `act_2530001557366648`.
- Se confirma el dato preliminar de [[Daily notes/2026-12-06 - Resumen del Dia]] (gasto $10.22, 1,431 impresiones, 24 clicks, 2 leads confirmados) con drift mínimo hacia el cierre final (gasto $10.29, 1,437 impresiones, 25 clicks, 2 leads) — **sin atribución tardía** en ninguna campaña; los 2 leads (1 COL, 0 PY, 0 SLV, 1 GT) son idénticos al preliminar.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Se verificó `ads_account_get_activity_logs` (rango 2026-12-05 06:00 – 2026-12-06 06:00 UTC): **0 entradas**, cuarto día consecutivo sin cambios manuales desde la intervención del 02-dic. `ads_insights_anomaly_signal` tampoco encontró anomalías sobre la cuenta, y `ads_get_errors` no devolvió errores de entrega o publicación.
- **Nota sobre la nota diaria de este día:** siguiendo la convención ya establecida en rutinas anteriores (ver [[Reports/2026-12-04 - Reporte Performance]], sección de notas), la nota diaria preliminar que describe los datos de este período (2026-12-05) se publicó como [[Daily notes/2026-12-06 - Resumen del Dia]] (nombrada con la fecha de ejecución de esa rutina, no con la fecha del día que describe, por el desfase horario de la zona de la cuenta frente a UTC). Esta rutina **no crea un segundo archivo de "Daily notes"** para este período: la nota diaria correspondiente ya existe y queda enlazada directamente.
- Higiene de repositorio: al iniciar esta rutina, `HEAD` estaba nuevamente **detached** (en el commit `0bf67e2` "Add Daily Summary - 2026-12-06", 3 commits adelante de la referencia local `main`, pero ya presente en `origin/main`). Se corrigió con `git checkout main` + `git merge --ff-only origin/main` — fast-forward limpio, sin conflictos ni pérdida de trabajo. **Este es ya el tercer reporte consecutivo que documenta este mismo problema** (ver notas de [[Reports/2026-12-04 - Reporte Performance]] y de [[Daily notes/2026-12-06 - Resumen del Dia]]); vale la pena revisar la configuración de la tarea programada que ejecuta esta rutina para evitar que `HEAD` quede detached entre corridas.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-06 - Resumen del Dia]] — nota preliminar de este día (publicada la noche del 2026-12-05/06, casi al cierre), ahora confirmada con los datos finales de este reporte.
- [[Reports/2026-12-04 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-05
**Próxima revisión:** 2026-12-07

Tags: #daily-note #performance #meta-ads #octopus
