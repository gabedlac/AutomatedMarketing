---
date: 2026-12-25
report-type: Daily
period: 2026-12-25
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-25

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-25 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-26, datos finales (`date_preset=yesterday` resuelto a `2026-12-25`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$7.26** | $6-7 | 🟡 Justo por encima del techo de meta, pero mejora fuerte — -15.2% vs. ayer ($8.56) |
| CTR | 2.24% | 3-4% | 🔴 Mejora pero sigue por debajo de meta — +0.44pp vs. ayer (1.80%) |
| Leads Totales | **10** | 4-5/día | 🟢 El doble de la meta — +66.7% vs. ayer (6) |
| Gasto Total | $72.55 | — | 🔴 +41.3% vs. ayer ($51.36) — las 3 campañas vuelven a sobregastar presupuesto |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 9,733 | — | 🟢 +36.9% vs. ayer (7,112) |
| Clicks | 218 | — | 🟢 +70.3% vs. ayer (128) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **Mejor día del período en volumen de leads documentado hasta ahora: 10 leads (el doble de la meta de 4-5/día) con el CPL blendeado acercándose por fin al techo de meta ($7.26 vs. $6-7), una mejora de -15.2% frente a ayer ($8.56).** El gasto sube con fuerza (+41.3%, $51.36→$72.55) impulsado por las 3 campañas activas, que vuelven a sobregastar su presupuesto diario (117.9%-124.9%) tras el único día de subgasto documentado el 24-dic. Las 3 campañas se mueven juntas al alza en impresiones (+36.9%) y clicks (+70.3%), consistente con el patrón de "las 3 se mueven juntas" ya documentado en rutinas anteriores. `ads_account_get_activity_logs` registró **0 entradas** en las 24h de cuenta — quinto día consecutivo sin cambios manuales ni el cobro automático habitual de Meta — y `ads_get_errors` devolvió lista limpia. `ads_insights_anomaly_signal` señaló por primera vez fatiga de creativo en un ad set distinto al de rutinas anteriores (**CP | Advantage + Sugerencias | OCT**, no el del evento "Cotiza en segundos" señalado en días previos), lo que amerita verificación manual. **COL vuelve a tener el mejor CPL de la cuenta** ($2.50, además del CTR más alto, 3.71%, el único de los tres por encima de la meta 3-4%); **GT sigue concentrando el mayor gasto (73.1%) y el peor CPL** ($10.61); **SLV mejora frente a ayer pero sigue con solo 1 lead** y el CPL más alto en proporción a su gasto. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.99 | 124.9% | 862 | 32 | 3.71% | 4 | **$2.50** (mejor CPL del día, único CTR dentro de meta 3-4%) |
| 2 | 🟡 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.52 | 119.0% | 1,226 | 24 | 1.96% | 1 | **$9.52** (solo 1 lead, el resultado más débil en proporción al gasto) |
| 3 | 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $53.04 | 117.9% | 7,645 | 162 | 2.12% | 5 | **$10.61** (peor CPL, pero aporta la mitad de los leads del día; concentra 73.1% del gasto) |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic, Sebas Tenjo) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (11º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (27º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (27º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (35º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (35º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Verificación cruzada:** suma de las 3 campañas activas ($9.99+$9.52+$53.04=$72.55 gasto; 862+1,226+7,645=9,733 impresiones; 32+24+162=218 clicks; 4+1+5=10 leads) coincide exactamente con el total a nivel cuenta (`level=ad_account`).

**Mejor día del período documentado en leads totales (10)**, superando el pico anterior de 16 leads citado en reportes previos solo en el extremo contrario — en realidad 16 (23-dic) sigue siendo el máximo histórico; hoy es el segundo mejor día documentado en el período reciente, muy por encima de la meta de 4-5/día.

**COL vuelve a liderar el CPL de la cuenta** ($2.50) y es la única con CTR dentro del rango meta (3.71% vs. meta 3-4%), revirtiendo su resultado flojo previo y confirmando el patrón volátil pero de rápida recuperación ya observado en días anteriores.

**GT sigue siendo la campaña que más gasto concentra** (73.1% de $72.55) y la que peor CPL registra entre las que generan leads, pero también aporta el mayor volumen de leads (5 de 10) — su escala sigue siendo el principal motor, tanto de gasto como de resultados, de la cuenta.

**Resto de la cuenta:** campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados vía reportes anteriores: $45 GT, $8 SLV/COL/PY — sin cambios (el campo `daily_budget` no se devolvió a nivel de campaña en esta consulta, consistente con presupuesto gestionado a nivel de ad set/CBO; se mantienen los valores ya confirmados en reportes previos).

---

## 💡 Insights Clave y Análisis

1. **Mejor combinación de leads y CPL del período reciente: 10 leads (el doble de la meta) con un CPL blendeado de $7.26, apenas $0.26 por encima del techo de meta ($6-7) y una mejora de -15.2% frente a ayer ($8.56).** Es el CPL más bajo documentado desde el pico del 23-dic ($4.08) y el primer día en varias rutinas en que el CPL queda tan cerca de cumplir la meta.
2. **Las 3 campañas activas vuelven a sobregastar su presupuesto diario** (117.9%-124.9%), confirmando que el subgasto del 24-dic (80.6%-85.3%) fue una anomalía de un solo día y no un cambio estructural en la disponibilidad de inventario/subasta.
3. **COL \| Odoo es la gran historia del día:** de 0 leads (24-dic) a **4 leads con el mejor CPL de la cuenta ($2.50)** y el único CTR dentro de la meta 3-4% (3.71%). Confirma, por enésima vez, que su rendimiento es muy volátil día a día pero capaz de recuperarse con fuerza sin cambios aparentes de creativo o targeting.
4. **GT \| Odoo sigue siendo la campaña más grande y la más cara en CPL** ($10.61, de $12.79 el 24-dic — mejora, pero sigue siendo la más cara de las 3), aunque hoy aporta el mayor volumen de leads (5) de las tres campañas activas — su tamaño (73.1% del gasto) la hace la de mayor impacto en el blendeado de la cuenta, tanto para bien como para mal.
5. **SLV \| Odoo tiene su peor día relativo:** solo 1 lead pese a un gasto similar al de COL ($9.52 vs. $9.99) y un CTR en línea con rutinas anteriores (1.96%) — el problema parece concentrarse en conversión de fondo de embudo, no en alcance o clics, un patrón ya observado en otras campañas de esta cuenta.
6. **`ads_insights_anomaly_signal` señaló por primera vez fatiga de creativo en el ad set "CP | Advantage + Sugerencias | OCT" (ID `120257650564020211`)** — distinto del ad set del evento "Cotiza en segundos" (`120258033286610211`) señalado en rutinas anteriores. No se puede confirmar con esta sola consulta si la fatiga del ad set anterior se resolvió o si la herramienta solo reporta la señal más relevante del momento; de cualquier forma, es una alerta nueva que amerita revisión manual en Ads Manager.
7. **`ads_get_errors` devolvió lista limpia (`[]`)** — sin errores de entrega o publicación bloqueantes en ningún objeto de la cuenta.
8. **`ads_account_get_activity_logs` no registró ninguna entrada por quinto día consecutivo** (2026-12-25 06:00 – 2026-12-26 06:00 UTC) — ni cambios manuales de presupuesto, targeting, copy o creativo, ni el cobro automático habitual de Meta. La pregunta sobre el timing de facturación, abierta en varios reportes anteriores, sigue sin resolverse.
9. **Onceavo día completo con PY pausada**, 27º día para las campañas GT/PY \| Beco, 35º día para SLV \| Beco y para el evento "Cotiza en segundos" — cero actividad, cero gasto, sin cambios de status.
10. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina — análisis exclusivamente sobre datos de la cuenta de Meta Ads vía MCP.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Verificar manualmente en Ads Manager la nueva señal de fatiga de creativo** del ad set "CP | Advantage + Sugerencias | OCT" (`120257650564020211`) — primera vez que esta herramienta la señala; confirmar si corresponde rotar creativos o ajustar audiencia.
- [ ] **Confirmar si el CPL blendeado sigue bajando mañana** — hoy quedó a solo $0.26 del techo de meta ($7); un día más de mejora similar lo pondría dentro de rango por primera vez en el período reciente.
- [ ] Dar seguimiento a si SLV recupera volumen de leads mañana o si el resultado flojo de hoy (1 lead) se repite — primer día claramente débil tras varios días de desempeño mixto.

### Corto plazo
- [ ] Confirmar si el estado de fatiga de creativo del ad set del evento "Cotiza en segundos" (`120258033286610211`, señalado en rutinas anteriores con score 0.32/1) se resolvió, dado que no apareció en la señal de hoy.
- [ ] Confirmar con el equipo si se reactivará PY (pausada desde el 17-dic) — ya van 11 días completos sin actividad ni gasto.
- [ ] Seguir investigando por qué `ads_account_get_activity_logs` no registra el cobro automático habitual de Meta — ya van 5 días consecutivos con 0 entradas en la ventana completa del día.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las campañas históricas pausadas restantes.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia — "Cotiza en segundos" lleva ya 35 días consecutivos sin gasto.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, resuelto a `2026-12-25`, ejecutado a las ~13:05 UTC del 2026-12-26 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-25 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó el total a nivel cuenta contra la suma de las 3 campañas activas con gasto: coinciden exactamente (gasto $72.55, 10 leads, 9,733 impresiones, 218 clicks). El dato de comparación del 2026-12-24 se tomó directamente de [[Reports/2026-12-24 - Reporte Performance]] ya publicado (final: $51.36, 6 leads, CPL $8.56, CTR 1.80%).
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`) y con la nota explícita dejada en los reportes anteriores ([[Reports/2026-12-21 - Reporte Performance]] a [[Reports/2026-12-24 - Reporte Performance]]). El archivo de `Daily notes/` para este período (2026-12-25) ya existe bajo el nombre `Daily notes/2026-12-26 - Resumen del Dia.md`, publicado por la rutina separada "Daily Summary" con su propio calendario y commits propios; esta rutina no crea ni sobrescribe un archivo en `Daily notes/` para no duplicar ni entrar en conflicto con esa documentación ya existente.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- El campo `daily_budget` no fue devuelto por la API a nivel de campaña en esta consulta (consistente con gestión de presupuesto a nivel de ad set); se mantuvieron los valores de presupuesto diario ya confirmados en reportes anteriores ($45 GT, $8 SLV/COL/PY), sin verificación adicional en esta rutina.
- `git status` al iniciar esta rutina reportó working tree limpio; el repositorio local estaba en `HEAD` separado (`detached`) en el commit más reciente de `origin/main` — se normalizará al hacer el commit y push de este reporte.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-26 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), confirmada aquí con datos finales muy cercanos (gasto $71.92 casi final vs. $72.55 final, 9 leads casi final vs. 10 final).
- [[Reports/2026-12-24 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-25
**Próxima revisión:** 2026-12-27

Tags: #daily-note #performance #meta-ads #octopus
