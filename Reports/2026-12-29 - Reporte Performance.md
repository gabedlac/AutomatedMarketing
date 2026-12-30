---
date: 2026-12-29
report-type: Daily
period: 2026-12-29
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-29

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-29 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-30, datos finales (`date_preset=yesterday` resuelto a `2026-12-29`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$8.33** | $6-7 | 🔴 Por encima de meta — +142.2% vs. ayer ($3.44); el peor CPL documentado en la serie reciente |
| CTR | 1.94% | 3-4% | 🔴 Por debajo de meta — -0.15pp vs. ayer (2.09%) |
| Leads Totales | **7** | 4-5/día | 🟢 Por encima de meta, pese a desplomarse -63.2% vs. ayer (19) |
| Gasto Total | $58.32 | — | 🟡 -10.7% vs. ayer ($65.30) — el gasto baja mucho menos que los leads |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 10,064 | — | 🔴 -9.2% vs. ayer (11,079) |
| Clicks | 195 | — | 🔴 -16.0% vs. ayer (232) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🔴 **Primer día de la serie reciente con CPL blendeado por ENCIMA del techo de meta ($6-7): $8.33, +142.2% vs. el mejor CPL documentado (ayer, $3.44), rompiendo una racha de varios días consecutivos por debajo de meta.** Los leads se desploman -63.2% (19→7) mientras el gasto baja mucho menos (-10.7%, $65.30→$58.32) — a diferencia de días anteriores, la caída de hoy no se explica simplemente por menor inversión. **GT | Odoo, motor histórico de la cuenta (17 de 19 leads ayer), cae a solo 6 leads (-64.7%) y su propio CPL supera la meta por primera vez de forma individual ($2.82→$7.36).** **COL | Odoo registra 0 leads, primera vez sin ningún lead en la serie reciente**, pese a tener el mejor CTR del día (2.82%). **Por primera vez las 3 campañas activas gastan por debajo de su presupuesto diario** (88.1%-98.1%, frente al sobregasto sostenido de rutinas anteriores). `ads_account_get_activity_logs` registró **0 entradas** en las 24h de cuenta y `ads_get_errors` devolvió lista limpia — la caída no tiene una causa de cambio de configuración ni de error técnico conocida. `ads_insights_anomaly_signal` mantiene la alerta de fatiga de creativo en los mismos dos ad sets de siempre (GT y SLV), sin cubrir la caída de COL. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟡 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $7.05 | 88.1% | 1,150 | 23 | 2.00% | 1 | **$7.05** (único ad set que mejora vs. ayer, desde $9.02; mejor CPL relativo de la cuenta hoy pese a seguir por encima del techo de meta) |
| 2 | 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $44.15 | 98.1% | 7,993 | 146 | **1.83%** (peor CTR del día) | 6 | $7.36 (empeora con fuerza desde $2.82 ayer, su mejor CPL registrado; cae de 17 a 6 leads, -64.7%; supera la meta por primera vez de forma individual) |
| 3 | 🔴 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $7.12 | 89.0% | 921 | 26 | **2.82%** (mejor CTR del día) | 0 | — (0 leads hoy, primera vez sin ningún lead en la serie reciente, pese al mejor CTR de la cuenta; gasta 89% del presupuesto sin convertir ningún click) |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (14º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (30º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (30º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (38º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (38º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Verificación cruzada:** suma de las 3 campañas activas con gasto ($7.05+$44.15+$7.12=$58.32 gasto; 1,150+7,993+921=10,064 impresiones; 23+146+26=195 clicks; 1+6+0=7 leads) coincide exactamente con el total blendeado reportado arriba.

**GT sigue concentrando la mayor parte del gasto y del resultado** (75.7% del gasto, 85.7% de los leads) pero su eficiencia se deteriora con fuerza: de 17 leads/CPL $2.82 (ayer, su mejor marca) a solo 6 leads/CPL $7.36 hoy, la caída más abrupta de la campaña documentada hasta ahora. **SLV es la única campaña que mejora** (CPL $9.02→$7.05, se mantiene en 1 lead). **COL se desploma a 0 leads** por primera vez, pese a mejorar su CTR a 2.82% (el mejor de la cuenta) — el gasto no se tradujo en ninguna conversión.

**Resto de la cuenta:** campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados en esta consulta a nivel de ad set: $45 GT, $8 SLV/COL/PY.

---

## 💡 Insights Clave y Análisis

1. **Primer día de la serie reciente con CPL blendeado por ENCIMA del techo de meta ($6-7): $8.33, el peor CPL documentado hasta ahora, +142.2% vs. ayer ($3.44).** Rompe la racha de varios días consecutivos por debajo de meta.
2. **Los leads se desploman -63.2% (19→7), la caída más fuerte registrada en esta serie**, mientras el gasto baja proporcionalmente mucho menos (-10.7%, $65.30→$58.32) — a diferencia de días anteriores, la caída de hoy no se explica simplemente por menor gasto.
3. **GT \| Odoo, el motor histórico de la cuenta (17 de 19 leads ayer, 89.5%), cae a solo 6 leads hoy (-64.7%) y su CPL empeora de $2.82 (su mejor registrado) a $7.36 (+161.0%)** — es la primera vez que la propia GT supera el techo de meta de forma individual.
4. **COL \| Odoo registra 0 leads hoy, primera vez sin ningún lead en la serie reciente**, pese a tener el mejor CTR del día (2.82%, por encima del resto) — gasta el 89% de su presupuesto ($7.12/$8) sin convertir ningún click en lead.
5. **SLV \| Odoo es el único ad set que mejora hoy**: CPL baja de $9.02 (peor del día anterior) a $7.05, manteniéndose en 1 lead — sigue ligeramente por encima del techo de meta pero es el mejor resultado relativo de la cuenta hoy.
6. **Por primera vez las 3 campañas activas gastan por debajo de su presupuesto diario (88.1%-98.1%) en vez de sobregastar**, revirtiendo el patrón de sobregasto documentado en rutinas anteriores (104.8%-134.1%) — podría indicar menor intensidad de entrega/subasta, no solo peor conversión, y merece seguimiento en los próximos días.
7. **CTR blendeado baja levemente (2.09%→1.94%, -0.15pp)** y las impresiones y clicks caen también (-9.2% y -16.0% respectivamente) — hay menos tráfico bruto además de peor conversión, a diferencia de rutinas recientes donde la conversión era el factor dominante.
8. **`ads_insights_anomaly_signal` sigue señalando fatiga de creativo en los mismos dos ad sets de siempre, GT \| Odoo (`120257650564020211`) y SLV \| Odoo (`120257650592100211`)**, sin ad set nuevo marcado — la alerta persiste sin rotación de creativo hasta ahora; podría contribuir a la caída de GT, pero no cubre el desplome de COL a 0 leads.
9. **`ads_get_errors` devolvió lista limpia (`[]`)** — sin errores de entrega o publicación bloqueantes en ningún objeto de la cuenta.
10. **`ads_account_get_activity_logs` no registró ninguna entrada en la ventana completa del día de cuenta (2026-12-29 06:00 – 2026-12-30 06:00 UTC)** — ni cambios manuales de presupuesto, targeting, copy o creativo, ni el cobro automático habitual de Meta; la caída de hoy no tiene una causa de cambio de configuración conocida, extendiendo la pregunta abierta sobre el timing de facturación documentada en reportes anteriores.
11. **Decimocuarto día completo con PY pausada**, 30º día para GT/PY \| Beco, 38º día para SLV \| Beco y para el evento "Cotiza en segundos" — cero actividad, cero gasto, sin cambios de status.
12. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina — análisis exclusivamente sobre datos de la cuenta de Meta Ads vía MCP.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Investigar con prioridad la causa de la caída fuerte de hoy** (CPL $3.44→$8.33, leads 19→7) — sin cambio manual registrado y con las 3 campañas por debajo de presupuesto por primera vez; revisar en Ads Manager si hay un problema de entrega, subasta o audiencia no visible en estas herramientas.
- [ ] **Rotar con prioridad los creativos de GT \| Odoo (`120257650564020211`) y SLV \| Odoo (`120257650592100211`)** por la señal de fatiga de creativo que se mantiene por varias rutinas consecutivas en ambos ad sets.
- [ ] **Revisar manualmente por qué COL \| Odoo (`120257649525660211`) no generó ningún lead hoy** pese al mejor CTR de la cuenta (2.82%) — posible problema en el formulario de leads o en la página de destino, no solo de creativo.

### Corto plazo
- [ ] Dar seguimiento a si el gasto por debajo de presupuesto en las 3 campañas (88.1%-98.1%) se repite mañana o fue puntual — podría indicar menor intensidad de entrega de Meta, no solo menor conversión.
- [ ] Confirmar si el CPL blendeado vuelve a estar por debajo de meta ($6-7) mañana o si hoy marca un cambio de tendencia más sostenido.
- [ ] Confirmar con el equipo si se reactivará PY (pausada desde el 17-dic) — ya van 14 días completos sin actividad ni gasto.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las campañas históricas pausadas restantes.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia — "Cotiza en segundos" lleva ya 38 días consecutivos sin gasto.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, resuelto a `2026-12-29`, ejecutado a las ~13:05 UTC del 2026-12-30 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-29 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó la suma de las 3 campañas activas con gasto contra el blendeado reportado: coinciden exactamente (gasto $58.32, 7 leads, 10,064 impresiones, 195 clicks).
- Los datos finales de hoy muestran un drift menor habitual frente a los datos "casi finales" capturados por la rutina separada "Daily Summary" en [[Daily notes/2026-12-30 - Resumen del Dia]] (gasto $57.51→$58.32, impresiones 9,880→10,064, clicks 193→195; leads y CPL se mantienen iguales, 7 y ~$8.22-$8.33) — consistente con el patrón de cierre documentado en reportes anteriores.
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`) y con la nota explícita dejada en los reportes anteriores ([[Reports/2026-12-21 - Reporte Performance]] a [[Reports/2026-12-28 - Reporte Performance]]). El archivo de `Daily notes/` para este período (2026-12-29) ya existe bajo el nombre `Daily notes/2026-12-30 - Resumen del Dia.md`, publicado por la rutina separada "Daily Summary - 11:50 PM Guatemala" con su propio calendario y commits propios (datos casi finales a $57.51/7 leads/CPL $8.22, muy cercanos a los finales de este reporte); esta rutina no crea ni sobrescribe un archivo en `Daily notes/` para no duplicar ni entrar en conflicto con esa documentación ya existente.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Al iniciar esta rutina, el checkout local tenía `HEAD` separado en el commit más reciente de `origin/main` (`f4489b8`, "Add Daily Summary - 2026-12-30"), mientras la rama local `main` apuntaba a un commit anterior (`f9de984`). Se confirmó que `f9de984` es ancestro directo de `f4489b8` (fast-forward seguro, sin pérdida de historial) y se actualizó `main` local a `origin/main` antes de continuar — mismo tipo de corrección documentada en rutinas anteriores.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-30 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), confirmada aquí con datos finales muy cercanos (gasto $57.51 casi final vs. $58.32 final, 7 leads igual en ambos).
- [[Reports/2026-12-28 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-29
**Próxima revisión:** 2026-12-31

Tags: #daily-note #performance #meta-ads #octopus
