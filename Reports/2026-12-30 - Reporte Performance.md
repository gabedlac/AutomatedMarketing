---
date: 2026-12-30
report-type: Daily
period: 2026-12-30
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-30

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-30 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-31, datos finales (`date_preset=yesterday` resuelto a `2026-12-30`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$5.97** | $6-7 | 🟢 Dentro de meta, incluso por debajo del piso de $6 — -28.3% vs. ayer ($8.33), que había sido el único día de la serie reciente por encima del techo |
| CTR | 1.89% | 3-4% | 🔴 Por debajo de meta — -0.05pp vs. ayer (1.94%), brecha que persiste pese a la mejora de CPL |
| Leads Totales | **9** | 4-5/día | 🟢 Por encima de meta, +28.6% vs. ayer (7) — recupera terreno tras el desplome del día anterior |
| Gasto Total | $53.71 | — | 🟢 -7.9% vs. ayer ($58.32), con leads subiendo a la vez — mejora tanto por más leads como por menor gasto |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 9,329 | — | 🔴 -7.3% vs. ayer (10,064) |
| Clicks | 176 | — | 🔴 -9.7% vs. ayer (195) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **El CPL blendeado vuelve a estar dentro de la meta ($6-7) tras el único día de la serie reciente por encima del techo (ayer, $8.33): $5.97, -28.3%, con leads subiendo +28.6% (7→9) y gasto bajando -7.9% ($58.32→$53.71) al mismo tiempo — la recuperación viene tanto de más leads como de menor gasto, el patrón inverso al de la caída de ayer.** **GT | Odoo, el motor histórico de la cuenta, recupera su CPL dentro de meta de forma individual** (de $7.36, su primer día fuera de rango, a $5.64, +1 lead). **SLV | Odoo es el ad set más eficiente del día**, con el mejor CPL de toda la cuenta ($3.78, -46.4% vs. ayer) y leads duplicados (1→2). **COL | Odoo encadena un segundo día consecutivo sin ningún lead**, pese a seguir con el mejor CTR relativo de las 3 campañas activas (2.02%, aunque cae desde 2.82% ayer). **Por segundo día consecutivo las 3 campañas activas gastan por debajo de su presupuesto diario** (83.0%-94.5%), revirtiendo el sobregasto sostenido de rutinas anteriores a esta serie. `ads_account_get_activity_logs` registró **0 entradas** en las 24h de cuenta y `ads_get_errors` devolvió lista limpia — ni la mejora de hoy ni la caída de ayer tienen una causa de cambio de configuración o error técnico conocida. `ads_insights_anomaly_signal` mantiene la alerta de fatiga de creativo en los mismos dos ad sets de siempre (GT y SLV), sin cubrir la falta de leads de COL. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $7.56 | 94.5% | 1,150 | 18 | 1.57% (peor CTR del día) | 2 | **$3.78** (mejor CPL de la cuenta hoy; mejora con fuerza desde $7.05 ayer, leads 1→2) |
| 2 | 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $39.51 | 87.8% | 7,337 | 141 | 1.92% | 7 | $5.64 (mejora desde $7.36 ayer; leads 6→7, vuelve a estar dentro de la meta individualmente) |
| 3 | 🔴 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $6.64 | 83.0% | 842 | 17 | **2.02%** (mejor CTR del día, aunque cae desde 2.82% ayer) | 0 | — (**segundo día consecutivo sin ningún lead**, pese a seguir con el mejor CTR relativo de la cuenta) |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (15º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (31º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (31º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (39º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (39º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Verificación cruzada:** suma de las 3 campañas activas con gasto ($7.56+$39.51+$6.64=$53.71 gasto; 1,150+7,337+842=9,329 impresiones; 18+141+17=176 clicks; 2+7+0=9 leads) coincide exactamente con el total blendeado reportado arriba.

**GT sigue concentrando la mayor parte del gasto y del resultado** (73.6% del gasto, 77.8% de los leads) y recupera eficiencia con fuerza: de 6 leads/CPL $7.36 (ayer, su primer día fuera de meta) a 7 leads/CPL $5.64 hoy, volviendo dentro de rango. **SLV es el ad set más eficiente de la cuenta hoy** (CPL $7.05→$3.78, leads 1→2, el mejor resultado relativo). **COL se mantiene en 0 leads por segundo día consecutivo**, pese a seguir con el mejor CTR relativo de las 3 campañas (2.02%) — el gasto sigue sin traducirse en ninguna conversión.

**Resto de la cuenta:** campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados en esta consulta a nivel de ad set: $45 GT, $8 SLV/COL/PY.

---

## 💡 Insights Clave y Análisis

1. **🟢 El CPL blendeado vuelve a estar dentro de la meta ($6-7), incluso por debajo del piso de $6: $5.97, -28.3% vs. ayer ($8.33, el único día de la serie reciente por encima del techo).** Confirma que la caída de ayer fue puntual y no marca un cambio de tendencia sostenido.
2. **Los leads suben +28.6% (7→9), recuperando terreno tras el desplome de -63.2% del día anterior**, mientras el gasto baja -7.9% ($58.32→$53.71) al mismo tiempo — la mejora de hoy viene tanto de más leads como de menor gasto, el patrón inverso al del día anterior.
3. **GT \| Odoo, el motor histórico de la cuenta, recupera su CPL dentro de meta de forma individual**: de $7.36 (ayer, su primer día fuera de rango) a $5.64 hoy (-23.4%), con leads subiendo de 6 a 7 (+16.7%).
4. **SLV \| Odoo es el ad set más eficiente del día**: CPL baja de $7.05 (ayer) a $3.78 hoy (-46.4%), duplicando sus leads (1→2) — el mejor resultado relativo de toda la cuenta.
5. **COL \| Odoo encadena un segundo día consecutivo sin ningún lead** (0/0), pese a mantener el mejor CTR relativo de las 3 campañas activas (2.02% hoy, 2.82% ayer, aunque cae) — el patrón de clicks sin conversión a lead persiste y sigue mereciendo revisión manual del formulario o la página de destino, no solo del creativo.
6. **Las 3 campañas activas vuelven a gastar por debajo de su presupuesto diario (83.0%-94.5%)**, segundo día consecutivo tras el 88.1%-98.1% de ayer, confirmando que el sobregasto sostenido de rutinas previas a esta serie (104.8%-134.1%) no se ha repetido en dos días — podría indicar menor intensidad de entrega/subasta de Meta en este tramo, no solo variación de conversión.
7. **CTR blendeado baja levemente (1.94%→1.89%, -0.05pp)**, manteniéndose bien por debajo de la meta (3-4%) pese a la mejora de CPL — la brecha de CTR no se ha cerrado en ningún día reciente de la serie.
8. **`ads_insights_anomaly_signal` sigue señalando fatiga de creativo en los mismos dos ad sets de siempre, GT \| Odoo (`120257650564020211`) y SLV \| Odoo (`120257650592100211`)**, sin ad set nuevo marcado — la alerta persiste sin rotación de creativo hasta ahora, pese a que ambos ad sets mejoraron hoy en resultados; tampoco cubre la falta de leads de COL.
9. **`ads_get_errors` devolvió lista limpia (`[]`)** — sin errores de entrega o publicación bloqueantes en ningún objeto de la cuenta.
10. **`ads_account_get_activity_logs` no registró ninguna entrada en la ventana completa del día de cuenta (2026-12-30 06:00 – 2026-12-31 06:00 UTC)** — ni cambios manuales de presupuesto, targeting, copy o creativo, ni el cobro automático habitual de Meta; ni la mejora de hoy ni la caída de ayer tienen una causa de cambio de configuración conocida.
11. **Decimoquinto día completo con PY pausada**, 31º día para GT/PY \| Beco, 39º día para SLV \| Beco y para el evento "Cotiza en segundos" — cero actividad, cero gasto, sin cambios de status.
12. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina — análisis exclusivamente sobre datos de la cuenta de Meta Ads vía MCP.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Revisar manualmente por qué COL \| Odoo (`120257649525660211`) encadena dos días consecutivos sin ningún lead** pese a tener el mejor CTR relativo de la cuenta en ambos días (2.82%, 2.02%) — posible problema en el formulario de leads o en la página de destino, no solo de creativo.
- [ ] **Rotar con prioridad los creativos de GT \| Odoo (`120257650564020211`) y SLV \| Odoo (`120257650592100211`)** por la señal de fatiga de creativo que se mantiene por varias rutinas consecutivas en ambos ad sets, pese a que ambos mejoraron sus resultados hoy.

### Corto plazo
- [ ] Dar seguimiento a si el gasto por debajo de presupuesto en las 3 campañas (83.0%-94.5%, segundo día consecutivo) se repite mañana o revierte — podría indicar un cambio sostenido en la intensidad de entrega de Meta, no solo variación de conversión.
- [ ] Investigar por qué el CTR blendeado se mantiene bien por debajo de la meta (3-4%) incluso en días donde el CPL mejora — sugiere que la brecha de CTR y la de CPL responden a causas distintas.
- [ ] Confirmar si la recuperación de hoy en CPL y leads se sostiene mañana, dado que ni la mejora de hoy ni la caída de ayer tienen una causa de cambio de configuración conocida.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las campañas históricas pausadas restantes.
- [ ] Confirmar con el equipo si se reactivará PY (pausada desde el 17-dic) — ya van 15 días completos sin actividad ni gasto.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia — "Cotiza en segundos" lleva ya 39 días consecutivos sin gasto.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, resuelto a `2026-12-30`, ejecutado a las ~13:05 UTC del 2026-12-31 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-30 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó la suma de las 3 campañas activas con gasto contra el blendeado reportado: coinciden exactamente (gasto $53.71, 9 leads, 9,329 impresiones, 176 clicks).
- Los datos finales de hoy muestran un drift menor habitual frente a los datos "casi finales" capturados por la rutina separada "Daily Summary" en [[Daily notes/2026-12-31 - Resumen del Dia]] (gasto $52.89→$53.71, impresiones 9,150→9,329, clicks 171→176; leads y CPL quedan muy cercanos, 9 en ambos y CPL $5.88→$5.97) — consistente con el patrón de cierre documentado en reportes anteriores.
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`) y con la nota explícita dejada en los reportes anteriores ([[Reports/2026-12-21 - Reporte Performance]] a [[Reports/2026-12-29 - Reporte Performance]]). El archivo de `Daily notes/` para este período (2026-12-30) ya existe bajo el nombre `Daily notes/2026-12-31 - Resumen del Dia.md`, publicado por la rutina separada "Daily Summary - 11:50 PM Guatemala" con su propio calendario y commits propios (datos casi finales a $52.89/9 leads/CPL $5.88, muy cercanos a los finales de este reporte); esta rutina no crea ni sobrescribe un archivo en `Daily notes/` para no duplicar ni entrar en conflicto con esa documentación ya existente. Nótese además que el archivo `Daily notes/2026-12-30 - Resumen del Dia.md` ya existe con datos de un período distinto (2026-12-29, nombrado por fecha de generación y no por período cubierto, según la convención de esa rutina) — sobrescribirlo destruiría documentación ya publicada de otro día.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Al iniciar esta rutina, el repositorio estaba limpio y la rama local `main` ya coincidía con `origin/main` (sin necesidad de corrección de `HEAD` separado, a diferencia de varias rutinas anteriores).

---

## 🔗 Enlaces

- [[Daily notes/2026-12-31 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), confirmada aquí con datos finales muy cercanos (gasto $52.89 casi final vs. $53.71 final, 9 leads igual en ambos).
- [[Reports/2026-12-29 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-30
**Próxima revisión:** 2027-01-01

Tags: #daily-note #performance #meta-ads #octopus
