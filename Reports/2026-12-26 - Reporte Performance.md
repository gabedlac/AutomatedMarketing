---
date: 2026-12-26
report-type: Daily
period: 2026-12-26
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-26

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-26 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-27, datos finales (`date_preset=yesterday` resuelto a `2026-12-26`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$10.12** | $6-7 | 🔴 Muy por encima del techo de meta — +39.4% vs. ayer ($7.26) |
| CTR | 1.94% | 3-4% | 🔴 Se aleja de la meta — -0.30pp vs. ayer (2.24%) |
| Leads Totales | **5** | 4-5/día | 🟢 Dentro de meta (límite superior) — -50% vs. ayer (10) |
| Gasto Total | $50.60 | — | 🟢 -30.3% vs. ayer ($72.55) — las 3 campañas subejecutan presupuesto |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 7,793 | — | 🔴 -19.9% vs. ayer (9,733) |
| Clicks | 151 | — | 🔴 -30.7% vs. ayer (218) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🔴 **El rebote del 25-dic no se sostuvo: la cuenta cae con fuerza en casi todas las métricas.** Leads bajan de 10 a 5 (-50%, queda justo en el límite superior de la meta de 4-5/día), el CPL blendeado empeora de $7.26 a $10.12 (+39.4%, se aleja del techo de meta $6-7) y CTR cae de 2.24% a 1.94%. El gasto también baja (-30.3%, $72.55→$50.60), esta vez por **subejecución** del presupuesto diario (72.9%-86.2%) en las 3 campañas activas, revirtiendo el patrón de sobregasto documentado en rutinas anteriores. **COL y SLV se quedan en 0 leads** pese a gasto y CTR normales, revirtiendo el buen día de COL del 25-dic (4 leads, mejor CPL de la cuenta). **GT vuelve a ser la única campaña con leads** (5 de 5, CPL $7.76, el mejor relativo del día solo porque es el único con conversiones) y concentra el 76.7% del gasto de la cuenta. `ads_account_get_activity_logs` registró **0 entradas** en las 24h de cuenta — sexto día consecutivo sin cambios manuales ni el cobro automático habitual de Meta — y `ads_get_errors` devolvió lista limpia. `ads_insights_anomaly_signal` volvió a señalar fatiga de creativo en el ad set **CP | Advantage + Sugerencias | OCT** (dentro de la campaña GT | Odoo, ID `120257650564020211`), la misma alerta reportada ayer sobre esta campaña. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟡 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $38.80 | 86.2% | 6,043 | 113 | 1.87% | 5 | **$7.76** (única con leads hoy, apenas sobre el techo de meta; concentra 76.7% del gasto) |
| — | 🔴 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $5.97 | 74.6% | 691 | 17 | **2.46%** (mejor CTR del día) | 0 | — (sin leads hoy, cae desde los 4 de ayer) |
| — | 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $5.83 | 72.9% | 1,059 | 21 | 1.98% | 0 | — (sin leads hoy, segundo día flojo consecutivo) |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic, Sebas Tenjo) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (11º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (27º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (27º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (35º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (35º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Verificación cruzada:** suma de las 3 campañas activas ($38.80+$5.97+$5.83=$50.60 gasto; 6,043+691+1,059=7,793 impresiones; 113+17+21=151 clicks; 5+0+0=5 leads) coincide exactamente con el total a nivel cuenta (`level=ad_account`).

**GT es la única campaña que genera leads hoy** (5 de 5, el 100% del día) con CPL $7.76 — el mejor de las tres solo porque es la única con conversiones; sigue apenas sobre el techo de meta ($6-7), pero mucho mejor que su propio historial reciente ($10.61-$13.15 en días anteriores).

**COL y SLV se quedan en cero leads** pese a gasto y CTR dentro de rango normal para cada una (COL con el mejor CTR del día, 2.46%, por encima incluso de GT) — confirma el patrón ya documentado de alta volatilidad día a día en estas dos campañas pequeñas, sin relación aparente con cambios de presupuesto o targeting (ninguno registrado en `ads_account_get_activity_logs`).

**Resto de la cuenta:** campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados vía reportes anteriores: $45 GT, $8 SLV/COL/PY — sin cambios (el campo `daily_budget` no se devolvió a nivel de campaña en esta consulta, consistente con presupuesto gestionado a nivel de ad set/CBO; se mantienen los valores ya confirmados en reportes previos).

---

## 💡 Insights Clave y Análisis

1. **El rebote del 25-dic no se sostuvo: leads caen de 10 a 5 (-50%) y el CPL blendeado empeora de $7.26 a $10.12 (+39.4%), alejándose de nuevo del techo de meta ($6-7).** El gasto cae con fuerza (-30.3%, $72.55→$50.60), esta vez por **subejecución** de presupuesto (72.9%-86.2%) en vez del sobregasto habitual documentado en rutinas anteriores.
2. **COL y SLV \| Odoo se quedan en 0 leads hoy**, revirtiendo por completo el buen desempeño de COL del día anterior (4 leads, mejor CPL de la cuenta) — segundo día flojo consecutivo para SLV. Ambas mantienen CTR normal (COL incluso el más alto del día, 2.46%), lo que apunta a un problema de conversión de fondo de embudo más que de alcance o clics.
3. **GT \| Odoo vuelve a ser la única campaña con leads** (5 de 5 de la cuenta), con CPL $7.76 — mejor que su propio historial reciente ($10.61-$13.15) aunque sigue apenas sobre el techo de meta; concentra el 76.7% del gasto total de la cuenta ($38.80 de $50.60).
4. **Las 3 campañas activas subejecutan su presupuesto diario por primera vez en varias rutinas** (72.9%-86.2%, vs. sobregasto de 116.9%-124.9% en los días previos), revirtiendo el patrón habitual — a confirmar si es puntual o el inicio de un cambio estructural en disponibilidad de inventario/subasta.
5. **`ads_insights_anomaly_signal` vuelve a señalar fatiga de creativo en el ad set "CP | Advantage + Sugerencias | OCT" (ID `120257650564020211`, dentro de la campaña GT | Odoo)** — la misma alerta reportada en la rutina anterior sobre esta campaña, ahora persistente por segundo día consecutivo; recomienda rotar creativos cada 2-3 semanas, diversificar formatos y ampliar audiencia. Dado que GT | Odoo es la única campaña generando leads, esta señal merece seguimiento prioritario.
6. **`ads_get_errors` devolvió lista limpia (`[]`)** — sin errores de entrega o publicación bloqueantes en ningún objeto de la cuenta; la caída de leads no tiene causa técnica identificable y se documenta como variación de conversión/subasta.
7. **`ads_account_get_activity_logs` no registró ninguna entrada por sexto día consecutivo** (2026-12-26 06:00 – 2026-12-27 06:00 UTC) — ni cambios manuales de presupuesto, targeting, copy o creativo, ni el cobro automático habitual de Meta. La pregunta sobre el timing de facturación, abierta en varios reportes anteriores, sigue sin resolverse.
8. **Onceavo día completo con PY pausada**, 27º día para las campañas GT/PY \| Beco, 35º día para SLV \| Beco y para el evento "Cotiza en segundos" — cero actividad, cero gasto, sin cambios de status.
9. **Leads totales (5) quedan justo en el límite superior de la meta diaria (4-5/día)**, pero a la mitad del pico del día anterior (10) — segundo mejor resultado documentado en volumen de leads de la semana, aunque muy por debajo del máximo histórico (16, el 23-dic).
10. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina — análisis exclusivamente sobre datos de la cuenta de Meta Ads vía MCP.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Revisar los creativos del ad set "CP | Advantage + Sugerencias | OCT" (`120257650564020211`, dentro de GT | Odoo)** por la fatiga de creativo señalada por segundo día consecutivo — considerar rotación de creativo en las próximas 1-2 semanas, dado que es la única campaña generando leads.
- [ ] **Investigar por qué COL y SLV \| Odoo cayeron a 0 leads hoy** pese a gasto y CTR normales (COL con el mejor CTR del día) — sin causa técnica identificable vía `ads_get_errors` ni cambios registrados en `ads_account_get_activity_logs`.
- [ ] Dar seguimiento a si la subejecución de presupuesto de hoy (72.9%-86.2%) en las 3 campañas activas es puntual o el inicio de un patrón distinto al sobregasto habitual documentado en rutinas anteriores.

### Corto plazo
- [ ] Confirmar si el CPL blendeado vuelve a bajar mañana o si la mejora del 25-dic ($7.26) fue un pico puntual — hoy volvió a $10.12, +39.4% por encima.
- [ ] Confirmar con el equipo si se reactivará PY (pausada desde el 17-dic) — ya van 11 días completos sin actividad ni gasto.
- [ ] Seguir investigando por qué `ads_account_get_activity_logs` no registra el cobro automático habitual de Meta — ya van 6 días consecutivos con 0 entradas en la ventana completa del día.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las campañas históricas pausadas restantes.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia — "Cotiza en segundos" lleva ya 35 días consecutivos sin gasto.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, resuelto a `2026-12-26`, ejecutado a las ~13:05 UTC del 2026-12-27 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-26 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó el total a nivel cuenta contra la suma de las 3 campañas activas con gasto: coinciden exactamente (gasto $50.60, 5 leads, 7,793 impresiones, 151 clicks). El dato de comparación del 2026-12-25 se tomó directamente de [[Reports/2026-12-25 - Reporte Performance]] ya publicado (final: $72.55, 10 leads, CPL $7.26, CTR 2.24%).
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`) y con la nota explícita dejada en los reportes anteriores ([[Reports/2026-12-21 - Reporte Performance]] a [[Reports/2026-12-25 - Reporte Performance]]). El archivo de `Daily notes/` para este período (2026-12-26) ya existe bajo el nombre `Daily notes/2026-12-27 - Resumen del Dia.md`, publicado por la rutina separada "Daily Summary" con su propio calendario y commits propios (datos casi finales, muy cercanos a los finales de este reporte); esta rutina no crea ni sobrescribe un archivo en `Daily notes/` para no duplicar ni entrar en conflicto con esa documentación ya existente.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- El campo `daily_budget` no fue devuelto por la API a nivel de campaña en esta consulta (consistente con gestión de presupuesto a nivel de ad set); se mantuvieron los valores de presupuesto diario ya confirmados en reportes previos ($45 GT, $8 SLV/COL/PY), sin verificación adicional en esta rutina.
- `git status` al iniciar esta rutina reportó working tree limpio en la rama `main`, sincronizada con `origin/main`, sin incidentes de checkout a normalizar.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-27 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), confirmada aquí con datos finales muy cercanos (gasto $50.46 casi final vs. $50.60 final, 5 leads en ambos).
- [[Reports/2026-12-25 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-26
**Próxima revisión:** 2026-12-28

Tags: #daily-note #performance #meta-ads #octopus
