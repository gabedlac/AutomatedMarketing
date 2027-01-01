---
date: 2026-12-31
report-type: Daily
period: 2026-12-31
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-31

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-31 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2027-01-01, datos finales (`date_preset=yesterday` resuelto a `2026-12-31`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$5.99** | $6-7 | 🟢 Dentro de meta, justo por debajo del piso de $6 (igual que ayer) — +0.3% vs. ayer ($5.97), prácticamente plano |
| CTR | 1.86% | 3-4% | 🔴 Por debajo de meta — -0.03pp vs. ayer (1.89%), brecha que persiste |
| Leads Totales | **8** | 4-5/día | 🟢 Por encima de meta, -11.1% vs. ayer (9) — baja pero se mantiene bien arriba del rango objetivo |
| Gasto Total | $47.93 | — | 🟢 -10.8% vs. ayer ($53.71), con leads bajando menos que proporcionalmente — el CPL casi no se mueve |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 8,641 | — | 🔴 -7.4% vs. ayer (9,329) |
| Clicks | 161 | — | 🔴 -8.5% vs. ayer (176) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **El CPL blendeado encadena un segundo día dentro/por debajo de la meta ($6-7): $5.99, prácticamente plano vs. ayer ($5.97, +0.3%), pese a que leads (-11.1%, 9→8) y gasto (-10.8%, $53.71→$47.93) bajan casi en la misma proporción.** **COL \| Odoo rompe su racha de 2 días consecutivos sin ningún lead**, consiguiendo 1 lead hoy a un CPL de $7.47 (justo por encima del techo de meta, el peor CPL individual del día). **GT \| Odoo, el motor histórico de la cuenta, pierde eficiencia individual por primera vez en varios días**: su CPL sube de $5.64 (ayer, dentro de meta por el lado bajo) a $6.84 hoy (+21.3%), con leads cayendo de 7 a 5 (-28.6%) — sigue dentro de meta pero ahora en la parte alta del rango, no por debajo. **SLV \| Odoo sigue siendo el ad set más eficiente de la cuenta**, con el mejor CPL del día ($3.14, -16.9% vs. ayer) pese a mantener sus leads planos (2→2). Las 3 campañas activas vuelven a gastar por debajo de su presupuesto diario (76.0%-93.4%), con COL como la única que sube su % de presupuesto. `ads_account_get_activity_logs` registró **0 entradas** en las 24h de cuenta y `ads_get_errors` devolvió lista limpia — ni la mejora de COL ni el retroceso de GT tienen una causa de cambio de configuración o error técnico conocida. `ads_insights_anomaly_signal` mantiene la alerta de fatiga de creativo en los mismos dos ad sets de siempre (GT y SLV), sin cubrir la recuperación de COL. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $6.27 | 78.4% | 1,088 | 19 | 1.75% | 2 | **$3.14** (mejor CPL de la cuenta hoy; mejora desde $3.78 ayer, leads se mantienen en 2) |
| 2 | 🟡 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $34.19 | 76.0% | 6,385 | 121 | 1.90% | 5 | $6.84 (dentro de meta pero sube desde $5.64 ayer; leads bajan 7→5, mayor retroceso individual del día) |
| 3 | 🔴 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $7.47 | **93.4%** (único ad set que sube % de presupuesto hoy) | 1,168 | 21 | 1.80% | **1** | $7.47 (justo por encima del techo de meta; **rompe la racha de 2 días consecutivos sin ningún lead**) |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (16º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (32º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (32º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (40º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (40º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Verificación cruzada:** suma de las 3 campañas activas con gasto ($6.27+$34.19+$7.47=$47.93 gasto; 1,088+6,385+1,168=8,641 impresiones; 19+121+21=161 clicks; 2+5+1=8 leads) coincide exactamente con el total blendeado reportado arriba.

**GT sigue concentrando la mayor parte del gasto y del resultado** (71.3% del gasto, 62.5% de los leads) pero pierde eficiencia: de 7 leads/CPL $5.64 (ayer, dentro de meta por el lado bajo) a 5 leads/CPL $6.84 hoy (+21.3%), pasando a la parte alta del rango meta. **SLV es el ad set más eficiente de la cuenta hoy** (CPL $3.78→$3.14, -16.9%, leads planos en 2) — tercer día consecutivo como mejor resultado relativo. **COL rompe su racha de 2 días en 0 leads**, sumando 1 lead a $7.47 — justo por encima del techo de meta, aunque sigue siendo el ad set con mayor % de presupuesto usado (93.4%).

**Resto de la cuenta:** campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados en esta consulta a nivel de ad set: $45 GT, $8 SLV/COL/PY.

---

## 💡 Insights Clave y Análisis

1. **🟢 El CPL blendeado encadena un segundo día dentro/por debajo de la meta ($6-7): $5.99 hoy, prácticamente plano vs. ayer ($5.97, +0.3%).** Confirma que la recuperación iniciada hace dos días se sostiene, con una ligera pérdida de volumen.
2. **Leads bajan -11.1% (9→8) y el gasto baja -10.8% ($53.71→$47.93)** — ambos bajan en proporción muy similar, lo que explica por qué el CPL blendeado apenas se mueve pese a la caída de volumen en ambas direcciones.
3. **🟢 COL \| Odoo rompe su racha de 2 días consecutivos sin ningún lead**, consiguiendo 1 lead hoy — su CPL ($7.47) queda justo por encima del techo de meta ($6-7) y es el peor CPL individual del día, pero corta la racha de ceros.
4. **GT \| Odoo, el motor histórico de la cuenta, pierde eficiencia por primera vez en varios días**: CPL sube de $5.64 (ayer) a $6.84 hoy (+21.3%), con leads bajando de 7 a 5 (-28.6%) — se mantiene dentro de meta pero es el mayor retroceso individual del día, y pasa de estar por debajo del piso a la parte alta del rango.
5. **SLV \| Odoo sigue siendo el ad set más eficiente de la cuenta**: CPL baja de $3.78 (ayer) a $3.14 hoy (-16.9%), manteniendo 2 leads — tercer día consecutivo como el mejor resultado relativo de la cuenta.
6. **Patrón de presupuesto: GT y SLV profundizan la tendencia de gastar por debajo de presupuesto (GT 87.8%→76.0%, SLV 94.5%→78.4%), mientras COL vuelve a ser el único ad set que sube su % de presupuesto (83.0%→93.4%)** — segundo día consecutivo con esta divergencia, coincidiendo con el ad set que recupera lead.
7. **CTR blendeado baja levemente (1.89%→1.86%, -0.03pp)** y las impresiones y clicks también caen (-7.4% y -8.5% respectivamente) frente a ayer — cuarto día consecutivo de contracción de tráfico bruto, lejos de la meta de 3-4% de CTR.
8. **`ads_insights_anomaly_signal` sigue señalando fatiga de creativo en los mismos dos ad sets de siempre, GT \| Odoo (`120257650564020211`) y SLV \| Odoo (`120257650592100211`)**, sin ad set nuevo marcado (no cubre a COL) — la alerta persiste sin rotación de creativo hasta ahora; notablemente GT, el ad set que más retrocedió hoy, es uno de los dos señalados.
9. **`ads_get_errors` devolvió lista limpia (`[]`)** — sin errores de entrega o publicación bloqueantes en ningún objeto de la cuenta.
10. **`ads_account_get_activity_logs` no registró ninguna entrada en la ventana completa del día de cuenta (2026-12-31 06:00 – 2027-01-01 06:00 UTC)** — ni cambios manuales de presupuesto, targeting, copy o creativo, ni el cobro automático habitual de Meta; ni la mejora de COL ni el retroceso de GT tienen una causa de cambio de configuración conocida.
11. **Decimosexto día completo con PY pausada**, 32º día para GT/PY \| Beco, 40º día para SLV \| Beco y para el evento "Cotiza en segundos" — cero actividad, cero gasto, sin cambios de status en ninguna de las ~30 campañas/ad sets históricos pausados confirmados.
12. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina — análisis exclusivamente sobre datos de la cuenta de Meta Ads vía MCP.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Confirmar si el lead de COL \| Odoo (`120257649525660211`) de hoy marca el inicio de una recuperación sostenida o fue puntual** — tras dos días en 0, dar seguimiento mañana antes de descartar el problema de formulario/landing page sospechado en rutinas anteriores.
- [ ] **Investigar por qué GT \| Odoo (`120257650564020211`) retrocedió hoy** (CPL +21.3%, leads -28.6%) tras varios días de mejora — revisar si coincide con la fatiga de creativo que `ads_insights_anomaly_signal` señala en este mismo ad set.
- [ ] **Rotar con prioridad los creativos de GT \| Odoo (`120257650564020211`) y SLV \| Odoo (`120257650592100211`)** por la señal de fatiga de creativo que se mantiene por varias rutinas consecutivas en ambos ad sets.

### Corto plazo
- [ ] Dar seguimiento al patrón divergente de presupuesto (GT y SLV bajan más su % de gasto mientras COL lo sube, segundo día consecutivo) — confirmar si se repite mañana o fue puntual.
- [ ] Investigar por qué el CTR blendeado se mantiene bien por debajo de la meta (3-4%) incluso en días donde el CPL mejora o se mantiene estable — sugiere que la brecha de CTR y la de CPL responden a causas distintas.
- [ ] Verificar manualmente en Ads Manager la señal de fatiga de creativo del ad set del evento "Cotiza en segundos" (`120258033286610211`), mencionada como pregunta de seguimiento sugerida por la herramienta en rutinas anteriores, y confirmar si aplica además de las de GT y SLV \| Odoo.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las campañas históricas pausadas restantes.
- [ ] Confirmar con el equipo si se reactivará PY (pausada desde el 17-dic) — ya van 16 días completos sin actividad ni gasto.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia — "Cotiza en segundos" lleva ya 40 días consecutivos sin gasto.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, resuelto a `2026-12-31`, ejecutado a las ~13:05 UTC del 2027-01-01 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-31 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó la suma de las 3 campañas activas con gasto contra el blendeado reportado: coinciden exactamente (gasto $47.93, 8 leads, 8,641 impresiones, 161 clicks).
- Los datos finales de hoy muestran un drift menor habitual frente a los datos "casi finales" capturados por la rutina separada "Daily Summary" en [[Daily notes/2027-01-01 - Resumen del Dia]] (gasto $46.68→$47.93, impresiones 8,407→8,641, clicks 153→161; leads y CPL quedan muy cercanos, 8 en ambos y CPL $5.84→$5.99) — consistente con el patrón de cierre documentado en reportes anteriores.
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`) y con la nota explícita dejada en los reportes anteriores ([[Reports/2026-12-21 - Reporte Performance]] a [[Reports/2026-12-30 - Reporte Performance]]). El archivo de `Daily notes/` para este período (2026-12-31) ya existe bajo el nombre `Daily notes/2027-01-01 - Resumen del Dia.md`, publicado por la rutina separada "Daily Summary - 11:50 PM Guatemala" con su propio calendario y commits propios (datos casi finales a $46.68/8 leads/CPL $5.84, muy cercanos a los finales de este reporte); esta rutina no crea ni sobrescribe un archivo en `Daily notes/` para no duplicar ni entrar en conflicto con esa documentación ya existente.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Al iniciar esta rutina, el repositorio estaba limpio y la rama local `main` ya coincidía con `origin/main` (sin necesidad de corrección de `HEAD` separado).

---

## 🔗 Enlaces

- [[Daily notes/2027-01-01 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), confirmada aquí con datos finales muy cercanos (gasto $46.68 casi final vs. $47.93 final, 8 leads igual en ambos).
- [[Reports/2026-12-30 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-31
**Próxima revisión:** 2027-01-02

Tags: #daily-note #performance #meta-ads #octopus
