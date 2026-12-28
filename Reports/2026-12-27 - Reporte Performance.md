---
date: 2026-12-27
report-type: Daily
period: 2026-12-27
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-27

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-27 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-28, datos finales (`date_preset=yesterday` resuelto a `2026-12-27`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$6.03** | $6-7 | 🟢 Dentro de meta — -40.4% vs. ayer ($10.12) |
| CTR | 1.97% | 3-4% | 🔴 Por debajo de meta — +0.04pp vs. ayer (1.93%), mejora leve pero insuficiente |
| Leads Totales | **12** | 4-5/día | 🟢 Muy por encima de meta — +140% vs. ayer (5) |
| Gasto Total | $72.32 | — | 🔴 +42.9% vs. ayer ($50.60) — las 3 campañas sobregastan presupuesto |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 10,196 | — | 🟢 +30.6% vs. ayer (7,806) |
| Clicks | 201 | — | 🟢 +33.1% vs. ayer (151) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **Mejor día de la cuenta en bastante tiempo: los leads casi se triplican (5→12, +140%) y el CPL blendeado entra en meta por primera vez en varias rutinas ($10.12→$6.03, -40.4%).** El gasto sube con fuerza (+42.9%, $50.60→$72.32) porque las 3 campañas activas sobregastan su presupuesto diario (115.6%-134.1%), revirtiendo la subejecución documentada el día anterior — pero a diferencia de días recientes donde más gasto no se traducía en más leads, hoy sí lo hace. **GT sigue liderando la cuenta** (8 de 12 leads, 71.9% del gasto) con CPL $6.50, dentro de meta. **SLV tiene el mejor CPL del día ($3.19, 3 leads)**, revirtiendo dos días consecutivos en cero. **COL vuelve a tener 1 lead** tras un día en cero, aunque con el peor CPL de la cuenta ($10.73). `ads_account_get_activity_logs` registró **0 entradas** en las 24h de cuenta — séptimo día consecutivo sin cambios manuales ni el cobro automático habitual de Meta — y `ads_get_errors` devolvió lista limpia. `ads_insights_anomaly_signal` volvió a señalar fatiga de creativo en el ad set **CP | Advantage + Sugerencias | OCT** (dentro de la campaña GT | Odoo, ID `120257650564020211`), la misma alerta reportada en rutinas anteriores. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.56 | 119.5% | 1,356 | 27 | 1.99% | 3 | **$3.19** (mejor CPL de la cuenta hoy, vuelve a tener leads tras 2 días en 0) |
| 2 | 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $52.03 | 115.6% | 7,740 | 149 | 1.93% | 8 | **$6.50** (dentro de meta $6-7; concentra 71.9% del gasto y 8 de 12 leads) |
| 3 | 🟡 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $10.73 | 134.1% | 1,100 | 25 | **2.27%** (mejor CTR del día) | 1 | $10.73 (vuelve a tener 1 lead tras un día en 0; peor CPL de la cuenta) |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (12º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (28º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (28º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (36º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (36º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Verificación cruzada:** suma de las 3 campañas activas con gasto ($9.56+$52.03+$10.73=$72.32 gasto; 1,356+7,740+1,100=10,196 impresiones; 27+149+25=201 clicks; 3+8+1=12 leads) coincide exactamente con el total blendeado reportado arriba.

**SLV lidera en eficiencia** (CPL $3.19, el mejor de la cuenta) tras dos días consecutivos en cero leads — confirma la alta volatilidad día a día ya documentada en esta campaña pequeña. **GT sigue siendo el motor de volumen** de la cuenta (8 leads, 71.9% del gasto) y por segundo día consecutivo cae dentro de la meta de CPL. **COL vuelve a convertir** (1 lead) pero con el CTR más alto del día (2.27%) y, aun así, el CPL más caro — señal de embudo de conversión débil más que de alcance.

**Resto de la cuenta:** campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados vía reportes anteriores: $45 GT, $8 SLV/COL/PY — el campo `daily_budget` no se devolvió a nivel de campaña en esta consulta (consistente con gestión a nivel de ad set/CBO), por lo que se mantienen los valores ya confirmados en reportes previos.

---

## 💡 Insights Clave y Análisis

1. **Mejor día de la cuenta en bastante tiempo: los leads casi se triplican (5→12, +140%) y el CPL blendeado entra en meta por primera vez en varias rutinas ($10.12→$6.03, -40.4%).** El gasto sube con fuerza (+42.9%, $50.60→$72.32) porque las 3 campañas activas sobregastan presupuesto (115.6%-134.1%), revirtiendo la subejecución del día anterior (72.9%-86.2%) — a diferencia de días recientes, hoy el mayor gasto sí se traduce en más leads.
2. **SLV \| Odoo tiene su mejor CPL registrado en varias rutinas ($3.19, 3 leads)**, revirtiendo dos días consecutivos en cero — confirma otra vez la alta volatilidad día a día de esta campaña pequeña, sin cambio de presupuesto ni targeting que lo explique (`ads_account_get_activity_logs` sin entradas).
3. **GT \| Odoo mantiene el liderazgo de volumen de la cuenta** (8 de 12 leads, 71.9% del gasto) y cae por segundo día consecutivo dentro de la meta de CPL ($6.50 vs. techo $6-7).
4. **COL \| Odoo vuelve a generar 1 lead** (CPL $10.73) tras un día en cero, con el mejor CTR del día (2.27%) pero el peor CPL de la cuenta — apunta a un problema de conversión de fondo de embudo más que de alcance o clics, mismo patrón documentado en días anteriores para esta campaña.
5. **CTR blendeado mejora solo levemente (1.93%→1.97%)** y sigue muy por debajo de la meta (3-4%) pese al salto en leads y gasto — la mejora de hoy viene de conversión, no de calidad de clic.
6. **`ads_insights_anomaly_signal` vuelve a señalar fatiga de creativo en el ad set "CP | Advantage + Sugerencias | OCT" (ID `120257650564020211`, dentro de la campaña GT | Odoo)** — misma alerta persistente por varios días consecutivos; dado que GT | Odoo sigue siendo la campaña con más gasto y más leads, la rotación de creativo sigue siendo prioritaria pese a la mejora de CPL de hoy.
7. **`ads_get_errors` devolvió lista limpia (`[]`)** — sin errores de entrega o publicación bloqueantes en ningún objeto de la cuenta.
8. **`ads_account_get_activity_logs` no registró ninguna entrada por séptimo día consecutivo** (2026-12-27 06:00 – 2026-12-28 06:00 UTC) — ni cambios manuales de presupuesto, targeting, copy o creativo, ni el cobro automático habitual de Meta. La pregunta sobre el timing de facturación, abierta en varios reportes anteriores, sigue sin resolverse.
9. **Duodécimo día completo con PY pausada**, 28º día para GT/PY \| Beco, 36º día para SLV \| Beco y para el evento "Cotiza en segundos" — cero actividad, cero gasto, sin cambios de status.
10. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina — análisis exclusivamente sobre datos de la cuenta de Meta Ads vía MCP.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Revisar los creativos del ad set "CP | Advantage + Sugerencias | OCT" (`120257650564020211`, dentro de GT | Odoo)** por la fatiga de creativo señalada de forma persistente — considerar rotación de creativo en las próximas 1-2 semanas, dado que es la campaña con más volumen de leads.
- [ ] **Investigar el embudo de conversión de COL \| Odoo**: tiene el mejor CTR del día (2.27%) pero el peor CPL ($10.73) — sugiere que el problema está en la calidad del lead o en la landing/formulario, no en el alcance.
- [ ] Dar seguimiento a si el sobregasto de hoy (115.6%-134.1%) en las 3 campañas activas se mantiene mañana o fue puntual, y si se sostiene el ritmo de leads al mismo nivel de gasto.

### Corto plazo
- [ ] Confirmar si el CPL blendeado se mantiene dentro de meta ($6-7) mañana o si la mejora de hoy ($6.03) fue puntual, como ya ocurrió con el pico del 25-dic que no se sostuvo.
- [ ] Confirmar con el equipo si se reactivará PY (pausada desde el 17-dic) — ya van 12 días completos sin actividad ni gasto.
- [ ] Seguir investigando por qué `ads_account_get_activity_logs` no registra el cobro automático habitual de Meta — ya van 7 días consecutivos con 0 entradas en la ventana completa del día.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las campañas históricas pausadas restantes.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia — "Cotiza en segundos" lleva ya 36 días consecutivos sin gasto.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, resuelto a `2026-12-27`, ejecutado a las ~13:05 UTC del 2026-12-28 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-27 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó la suma de las 3 campañas activas con gasto contra el blendeado reportado: coinciden exactamente (gasto $72.32, 12 leads, 10,196 impresiones, 201 clicks). El dato de comparación del 2026-12-26 se tomó directamente de [[Reports/2026-12-26 - Reporte Performance]] ya publicado (final: $50.60, 5 leads, CPL $10.12, CTR 1.93%).
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`) y con la nota explícita dejada en los reportes anteriores ([[Reports/2026-12-21 - Reporte Performance]] a [[Reports/2026-12-26 - Reporte Performance]]). El archivo de `Daily notes/` para este período (2026-12-27) ya existe bajo el nombre `Daily notes/2026-12-28 - Resumen del Dia.md`, publicado por la rutina separada "Daily Summary - 11:50 PM Guatemala" (trigger `trig_01DMJfrsQXaTY5KJntXisDPQ`, confirmado vía `list_triggers`) con su propio calendario y commits propios (datos casi finales a $71.45/12 leads/CPL $5.95, muy cercanos a los finales de este reporte); esta rutina no crea ni sobrescribe un archivo en `Daily notes/` para no duplicar ni entrar en conflicto con esa documentación ya existente.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- El campo `daily_budget` no fue devuelto por la API a nivel de campaña en esta consulta (consistente con gestión de presupuesto a nivel de ad set); se mantuvieron los valores de presupuesto diario ya confirmados en reportes previos ($45 GT, $8 SLV/COL/PY), sin verificación adicional en esta rutina.
- `git status` al iniciar esta rutina reportó working tree limpio (HEAD detached, sincronizado con el commit más reciente de `main`), sin incidentes de checkout a normalizar.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-28 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), confirmada aquí con datos finales muy cercanos (gasto $71.45 casi final vs. $72.32 final, 12 leads en ambos).
- [[Reports/2026-12-26 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-27
**Próxima revisión:** 2026-12-29

Tags: #daily-note #performance #meta-ads #octopus
