---
date: 2026-12-28
report-type: Daily
period: 2026-12-28
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-28

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-28 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-29, datos finales (`date_preset=yesterday` resuelto a `2026-12-28`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$3.44** | $6-7 | 🟢 Muy por debajo de meta — -42.9% vs. ayer ($6.03); mejor CPL blendeado documentado hasta ahora |
| CTR | 2.09% | 3-4% | 🔴 Por debajo de meta — +0.12pp vs. ayer (1.97%), mejora leve pero insuficiente |
| Leads Totales | **19** | 4-5/día | 🟢 Muy por encima de meta — +58.3% vs. ayer (12) |
| Gasto Total | $65.30 | — | 🟡 -9.7% vs. ayer ($72.32) — baja el gasto y aun así suben los leads con fuerza |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 11,079 | — | 🟢 +8.7% vs. ayer (10,196) |
| Clicks | 232 | — | 🟢 +15.4% vs. ayer (201) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **Mejor día de CPL documentado hasta ahora: $3.44 blendeado, muy por debajo del techo de meta ($6-7), con leads subiendo con fuerza (+58.3%, 12→19) mientras el gasto en realidad baja (-9.7%, $72.32→$65.30).** Patrón inverso al del día anterior, donde el salto de leads vino acompañado de un salto de gasto — hoy la eficiencia mejora en ambos sentidos. **GT | Odoo concentra el resultado** (17 de 19 leads, 89.5%; CPL $2.82, su mejor CPL registrado en los reportes revisados) y modera su sobregasto de presupuesto (106.4% vs. 115.6% el día anterior). **SLV se revierte con fuerza** (de 3 leads/CPL $3.19 el día anterior a solo 1 lead/CPL $9.02 hoy, el peor CPL de la cuenta) — confirma la alta volatilidad ya documentada en esta campaña pequeña. **COL se mantiene en 1 lead** pero mejora su CPL a $8.38 (desde $10.73). `ads_account_get_activity_logs` registró **0 entradas** en las 24h de cuenta y `ads_get_errors` devolvió lista limpia. `ads_insights_anomaly_signal` **amplía la alerta de fatiga de creativo a un segundo ad set: SLV | Odoo** (además del persistente GT | Odoo) — primera vez que se señalan dos ad sets a la vez. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $47.90 | 106.4% | 8,544 | 185 | 2.17% | 17 | **$2.82** (mejor CPL de la cuenta hoy y de los reportes revisados; concentra 73.3% del gasto y 17 de 19 leads) |
| 2 | 🟡 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $8.38 | 104.8% | 1,150 | 23 | 2.00% | 1 | $8.38 (se mantiene en 1 lead; mejora desde $10.73 el día anterior) |
| 3 | 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.02 | 112.8% | 1,385 | 24 | **1.73%** (peor CTR del día) | 1 | $9.02 (peor CPL de la cuenta hoy; cae de 3 leads a 1 tras ser el mejor CPL el día anterior) |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (13º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (29º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (29º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (37º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (37º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Verificación cruzada:** suma de las 3 campañas activas con gasto ($47.90+$8.38+$9.02=$65.30 gasto; 8,544+1,150+1,385=11,079 impresiones; 185+23+24=232 clicks; 17+1+1=19 leads) coincide exactamente con el total blendeado reportado arriba.

**GT es el motor absoluto del día** (17 de 19 leads, 89.5% del volumen; CPL $2.82, menos de la mitad del techo de meta) y además reduce su gasto (-7.9% vs. ayer, $52.03→$47.90) mientras sube los leads (+112.5%, 8→17) — la combinación más eficiente documentada para esta campaña hasta ahora. **SLV se desploma en volumen** (3→1 lead) pese a gasto casi idéntico al día anterior ($9.56→$9.02), empujando su CPL de $3.19 (mejor del día anterior) a $9.02 (peor de hoy) — la campaña más volátil de la cuenta. **COL se mantiene estable en volumen** (1 lead, igual que ayer) con mejora de eficiencia (CPL -21.9%).

**Resto de la cuenta:** campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados en esta consulta a nivel de ad set: $45 GT, $8 SLV/COL/PY.

---

## 💡 Insights Clave y Análisis

1. **Mejor CPL blendeado documentado hasta ahora: $3.44, muy por debajo del techo de meta ($6-7), -42.9% vs. ayer ($6.03).** A diferencia del día anterior (donde más gasto producía más leads), hoy el gasto baja (-9.7%, $72.32→$65.30) y aun así los leads suben con fuerza (+58.3%, 12→19) — mejora de eficiencia en ambos sentidos, no solo de volumen.
2. **GT \| Odoo concentra casi todo el resultado del día: 17 de 19 leads (89.5%) con CPL $2.82**, su mejor CPL registrado en los reportes revisados — mejora desde $6.50 el día anterior, reduciendo gasto (-7.9%) y moderando su sobregasto de presupuesto (106.4% vs. 115.6%).
3. **SLV \| Odoo se desploma de 3 leads (su mejor CPL, $3.19, el día anterior) a solo 1 lead (CPL $9.02, el peor de la cuenta hoy)** pese a gasto prácticamente idéntico — confirma otra vez la altísima volatilidad día a día de esta campaña pequeña, sin cambio de presupuesto ni targeting que lo explique (`ads_account_get_activity_logs` sin entradas).
4. **COL \| Odoo se mantiene en 1 lead por segundo día consecutivo**, con mejora de CPL ($10.73→$8.38), aunque sigue por encima de la meta.
5. **CTR blendeado mejora solo levemente (1.97%→2.09%)** y sigue por debajo de la meta (3-4%) pese al salto en leads y la baja de gasto — la mejora de hoy viene sobre todo de conversión, concentrada en GT.
6. **`ads_insights_anomaly_signal` amplía la alerta de fatiga de creativo a un segundo ad set: SLV | Odoo (ID `120257650592100211`)**, sumándose a la alerta persistente en GT | Odoo (ID `120257650564020211`) — primera vez que se señalan dos ad sets simultáneamente en los reportes revisados; coincide con la caída brusca de leads de SLV hoy, lo que sugiere revisar el creativo de esta campaña con prioridad similar a GT pese a su menor volumen.
7. **`ads_get_errors` devolvió lista limpia (`[]`)** — sin errores de entrega o publicación bloqueantes en ningún objeto de la cuenta.
8. **`ads_account_get_activity_logs` no registró ninguna entrada en la ventana completa del día de cuenta (2026-12-28 06:00 – 2026-12-29 06:00 UTC)** — ni cambios manuales de presupuesto, targeting, copy o creativo, ni el cobro automático habitual de Meta, extendiendo la racha documentada en reportes anteriores (séptimo día consecutivo reportado el 2026-12-27). La pregunta sobre el timing de facturación sigue sin resolverse.
9. **El sobregasto de presupuesto se modera por segundo día consecutivo en las 3 campañas activas** (104.8%-112.8% hoy vs. 115.6%-134.1% ayer) — posible normalización tras el pico del 2026-12-27, a confirmar en las próximas rutinas.
10. **Decimotercer día completo con PY pausada**, 29º día para GT/PY \| Beco, 37º día para SLV \| Beco y para el evento "Cotiza en segundos" — cero actividad, cero gasto, sin cambios de status.
11. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina — análisis exclusivamente sobre datos de la cuenta de Meta Ads vía MCP.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Revisar los creativos de SLV \| Odoo (`120257650592100211`) además de GT \| Odoo (`120257650564020211`)** — es la primera vez que `ads_insights_anomaly_signal` marca fatiga de creativo en dos ad sets a la vez, y coincide con la caída de SLV de 3 a 1 lead hoy.
- [ ] **Confirmar si el salto de eficiencia de hoy en GT (CPL $2.82, -56.6% vs. ayer) se sostiene mañana** o fue puntual — es una mejora inusualmente grande para una sola campaña sin cambios registrados.
- [ ] Dar seguimiento a si la moderación del sobregasto (104.8%-112.8%, segundo día consecutivo a la baja) se mantiene o fue transición puntual.

### Corto plazo
- [ ] Confirmar si el CPL blendeado se mantiene por debajo de meta ($6-7) mañana o si la mejora de hoy ($3.44) fue puntual, como ya ocurrió con el pico del 25-dic que no se sostuvo.
- [ ] Confirmar con el equipo si se reactivará PY (pausada desde el 17-dic) — ya van 13 días completos sin actividad ni gasto.
- [ ] Seguir investigando por qué `ads_account_get_activity_logs` no registra el cobro automático habitual de Meta.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las campañas históricas pausadas restantes.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia — "Cotiza en segundos" lleva ya 37 días consecutivos sin gasto.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, resuelto a `2026-12-28`, ejecutado a las ~13:05 UTC del 2026-12-29 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-28 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó la suma de las 3 campañas activas con gasto contra el blendeado reportado: coinciden exactamente (gasto $65.30, 19 leads, 11,079 impresiones, 232 clicks). El dato de comparación del 2026-12-27 se tomó directamente de [[Reports/2026-12-27 - Reporte Performance]] ya publicado (final: $72.32, 12 leads, CPL $6.03, CTR 1.97%).
- Los datos finales de hoy muestran un drift menor habitual frente a los datos "casi finales" capturados por la rutina separada "Daily Summary" en [[Daily notes/2026-12-29 - Resumen del Dia]] (gasto $64.48→$65.30, leads 16→19, principalmente por 3 leads adicionales atribuidos a GT tras el cierre completo del día) — consistente con el patrón de cierre documentado en reportes anteriores.
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`) y con la nota explícita dejada en los reportes anteriores ([[Reports/2026-12-21 - Reporte Performance]] a [[Reports/2026-12-27 - Reporte Performance]]). El archivo de `Daily notes/` para este período (2026-12-28) ya existe bajo el nombre `Daily notes/2026-12-29 - Resumen del Dia.md`, publicado por la rutina separada "Daily Summary - 11:50 PM Guatemala" con su propio calendario y commits propios (datos casi finales a $64.48/16 leads/CPL $4.03, cercanos a los finales de este reporte); esta rutina no crea ni sobrescribe un archivo en `Daily notes/` para no duplicar ni entrar en conflicto con esa documentación ya existente.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Al iniciar esta rutina, el checkout local tenía `HEAD` separado en el commit más reciente de `origin/main` (`390bc1d`, "Add Daily Summary - 2026-12-29"), mientras la rama local `main` apuntaba a un commit anterior (`f9de984`). Se confirmó que `f9de984` es ancestro directo de `390bc1d` (fast-forward seguro, sin pérdida de historial) y se actualizó `main` local a `origin/main` antes de continuar.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-29 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), confirmada aquí con datos finales muy cercanos (gasto $64.48 casi final vs. $65.30 final, 16 leads casi final vs. 19 final).
- [[Reports/2026-12-27 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-28
**Próxima revisión:** 2026-12-30

Tags: #daily-note #performance #meta-ads #octopus
