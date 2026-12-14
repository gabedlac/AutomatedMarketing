---
date: 2026-12-13
report-type: Daily
period: 2026-12-13
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-13

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-13 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-14, datos finales (`date_preset` vía `time_range` explícito `2026-12-13`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — ya resuelto como día cerrado, bien después del cierre local 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 4 campañas con gasto + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$7.95** | $6-7 | 🔴 Fuera de meta (por encima del techo) — rompe una racha de 2 días dentro/por debajo del rango, +44.0% vs. ayer ($5.52); el peor CPL desde el $12.46 del 10-dic |
| CTR | 1.84% | 3-4% | 🔴 Bajo meta — tercer día consecutivo sin acercarse al rango, -0.03pp vs. ayer (1.87%) |
| Leads Totales | 9 | 4-5/día | 🟢 Por encima de meta, aunque -25.0% vs. el mejor día del período (12, ayer) |
| Gasto Total | $71.54 | — | 🔴 +8.1% vs. ayer ($66.18) |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 9,357 | — | 🟡 -1.4% vs. ayer (9,490) |
| Clicks | 172 | — | 🟡 -2.8% vs. ayer (177) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🔴 **Rotación inversa a la de ayer: sube el gasto, bajan los leads, y el CPL sale del rango meta por primera vez en 3 días.** El gasto sube (+8.1%) mientras los leads caen (-25.0%), combinación que no se había dado desde el salto del 10-dic ($12.46). A diferencia de esa fecha, hoy **no hay ninguna herramienta de diagnóstico que marque algo anómalo** (`ads_insights_anomaly_signal` sin alertas, `ads_get_errors` limpio) — el deterioro es compatible con variación normal de subasta, concentrada en una reversión marcada entre campañas (ver sección de Performance por Campaña e Insights).

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟡 PY \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $10.93 | 1,888 | 35 | 1.85% | 2 | **$5.47** |
| 2 | 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 (sin cambio) | $43.17 | 5,698 | 105 | 1.84% | 6 | **$7.20** |
| 3 | 🔴 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $9.13 | 722 | 15 | 2.08% | 1 | **$9.13** |
| 4 | 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $8.31 | 1,049 | 17 | 1.62% | 0 | — (sin leads confirmados) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | — | $0.00 | 0 | 0 | — | 0 | — (12º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | — | $0.00 | 0 | 0 | — | 0 | — (12º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov, Sebas Tenjo) | — | $0.00 | 0 | 0 | — | 0 | — (19º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a (19º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a (sin actividad) |

**Resto de la cuenta:** 17 campañas PAUSED sin gasto ni actividad, confirmadas vía `ads_get_ad_entities` (lista idéntica a la de rutinas anteriores: COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales). Sin cambios vs. días anteriores.

---

## 💡 Insights Clave y Análisis

1. **El CPL blendeado rompe una racha de 2 días dentro/por debajo de meta y sale del rango por arriba, de la mano de una reversión casi total entre campañas frente a ayer.** El **CPL sube de $5.52 (final, 12-dic) a $7.95 (+44.0%)**, por encima del rango meta ($6-7) por primera vez desde el pico de $12.46 del 10-dic, y los **leads caen de 12 a 9 (-25.0%)** pese a que el **gasto sube** ($66.18 → $71.54, +8.1%) — la eficiencia por lead empeora mientras la escala crece, patrón inverso al de ayer.
2. **GT \| Odoo es la única de las 4 campañas que mejora, y de forma marcada, revirtiendo su retroceso de los dos días anteriores:** leads suben de 5 a 6 (+20.0%), CPL baja $9.67 → $7.20 (-25.5%), CTR sube a 1.84% (+0.19pp), y por primera vez en varios días **cierra por debajo de su presupuesto diario de $45** (95.9%, tras sobregastarlo dos días seguidos). Sigue concentrando el mayor gasto de la cuenta (60.3% del total, $43.17 de $71.54).
3. **SLV, PY y COL \| Odoo —las tres campañas que firmaron su mejor día del período ayer— retroceden simultáneamente hoy, y las tres vuelven a sobregastar su presupuesto de $8/día** (SLV 103.9%, PY 136.6%, COL 114.1%). SLV es el caso más marcado: pasa de 2 leads (CPL $3.35) a **0 leads confirmados** pese a gastar más (+24.2%) y con el peor CTR de las 4 (1.62%, -1.30pp vs. ayer). PY sube su CPL +169.5% ($2.03→$5.47) con 1 lead menos, y COL +263.7% ($2.51→$9.13) también con 1 lead menos — entre las tres, los leads combinados caen de 7 (ayer) a 3 (hoy).
4. **El CTR blendeado apenas se mueve y sigue muy por debajo de meta:** 1.88% (12-dic preliminar) / 1.87% (12-dic final) → **1.84% hoy** — tercer día sin acercarse al rango (3-4%), sin tendencia clara de mejora ni deterioro adicional a nivel cuenta.
5. **`ads_insights_performance_trend` (histórico completo, no acotado a hoy) suma a SLV a la tendencia BAD de "Cost per result"**, que hasta ahora se mantenía GOOD en las 4 \| Odoo — SLV pasa a ser BAD en CTR, "Results rate" y ahora también "Cost per result", el peor perfil de tendencia de las 4. GT y PY se mantienen BAD en CTR y "Results rate" pero GOOD en costo por resultado. **COL \| Odoo sigue siendo la única en GOOD de forma consistente en CTR.** Es una ventana larga — no contradice el retroceso puntual de hoy en SLV/PY/COL, pero sí refuerza que el deterioro de fondo de CTR no se ha revertido en ninguna de las 3 salvo COL.
6. **`ads_account_get_activity_logs` no registró ninguna entrada** en la ventana 2026-12-13 06:00 – 2026-12-14 06:00 UTC (día completo de la cuenta en su zona horaria) — la misma ventana ya confirmada vacía por la rutina anterior (nota preliminar [[Daily notes/2026-12-14 - Resumen del Dia]], que no pudo obtener métricas por una falla puntual de herramienta esa corrida). Se re-confirma aquí con los datos de métricas ya disponibles: sigue siendo el sexto día consecutivo sin ningún cambio manual de presupuesto, targeting, copy o creativo desde el escalón de presupuesto del 09-dic. Ni la mejora de GT ni el retroceso de SLV/PY/COL tienen una causa de configuración identificable con las herramientas disponibles; son compatibles con variación normal de subasta entre ad sets que comparten el mismo pool de audiencia Advantage+.
7. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) a nivel cuenta, y **`ads_get_errors` devolvió una lista limpia (`[]`)** — a diferencia de la corrida anterior ([[Daily notes/2026-12-14 - Resumen del Dia]]), donde esta misma herramienta devolvió una respuesta inconsistente (error interno junto con lista vacía). Esto confirma que la falla de `ads_get_ad_entities` de esa corrida fue puntual y transitoria: hoy las 4 herramientas de métricas/diagnóstico (`ads_get_ad_entities`, `ads_account_get_activity_logs`, `ads_insights_anomaly_signal`, `ads_get_errors`) respondieron con normalidad en el primer intento.
8. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 12º día; SLV desde el 25-nov, 19º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia — "Cotiza en segundos" lleva ya 19 días consecutivos en $0.00 de gasto.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Investigar con Sebas Tenjo la caída simultánea de SLV, PY y COL \| Odoo** (SLV sin leads confirmados pese a más gasto, PY y COL con CPL +169.5%/+263.7%, las tres sobregastando su presupuesto de $8) — priorizar SLV por ser la única con 0 leads del día.
- [ ] **Confirmar si la mejora de GT \| Odoo se sostiene un segundo día** (leads +20.0%, CPL -25.5%, primera vez en días que cierra bajo presupuesto) antes de decidir si fue variación puntual de subasta o un cambio real de eficiencia.

### Corto plazo
- [ ] Dar seguimiento al CTR blendeado (1.84%, tercer día sin acercarse a meta 3-4%) para distinguir tendencia sostenida de variación normal.
- [ ] Vigilar la nueva señal BAD de "Cost per result" en SLV (`ads_insights_performance_trend`), que hasta ayer era la única métrica GOOD de esa campaña junto con las otras 3 \| Odoo.

### Mediano plazo
- [ ] Seguir trabajando el CTR general de la cuenta (1.84% vs. meta 3-4%) con pruebas A/B de creativo, priorizando CTR antes de CPL según los principios del proyecto.
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 17 campañas históricas pausadas.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`time_range={"since":"2026-12-13","until":"2026-12-13"}`, ejecutado a las ~13:05 UTC del 2026-12-14 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-13 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala) sobre `act_2530001557366648`. Se verificó el total a nivel cuenta (`level=ad_account`) contra la suma de las 4 campañas con gasto: coinciden exactamente (gasto $71.54, impresiones 9,357, clicks 172, 9 leads).
- **Sin nota diaria preliminar válida que confirmar:** a diferencia de rutinas anteriores, la nota que debía servir de preliminar para este período ([[Daily notes/2026-12-14 - Resumen del Dia]], generada ~05:50 UTC del 14-dic) no pudo obtener ninguna métrica porque `ads_get_ad_entities` devolvió error en los 7 intentos de esa corrida. Las cifras de este reporte son, por tanto, la primera confirmación de datos de 2026-12-13, no una confirmación de un preliminar ya publicado.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Se verificó `ads_account_get_activity_logs` (rango 2026-12-13 06:00 – 2026-12-14 06:00 UTC): **0 entradas** — misma ventana ya verificada vacía por la rutina anterior, re-confirmada aquí junto con los datos de métricas. `ads_insights_anomaly_signal` no encontró anomalías sobre la cuenta, y `ads_get_errors` devolvió `[]` sin errores de entrega o publicación — resultado limpio, a diferencia de la respuesta inconsistente de la corrida anterior.
- **Nota sobre la nota diaria de este período (siguiendo la convención ya establecida, ver [[Reports/2026-12-12 - Reporte Performance]], sección de notas):** esta rutina **no crea un archivo "Daily notes/2026-12-13 - Resumen del Dia"**, porque ese nombre de archivo ya existe en el repositorio y documenta el período 2026-12-12 (confirmado en [[Reports/2026-12-12 - Reporte Performance]]) — sobrescribirlo destruiría esa documentación. La nota diaria (preliminar y fallida) correspondiente a este período es [[Daily notes/2026-12-14 - Resumen del Dia]], nombrada con la fecha de ejecución de esa rutina (no la del período) por el mismo desfase horario documentado en rutinas anteriores. Siguiendo el patrón histórico de este trigger ("Daily Meta Ads Performance Report - 7 AM Guatemala"), que en cada corrida anterior solo generó el archivo de `Reports/`, esta rutina hace lo mismo y no genera un segundo archivo en `Daily notes/`.
- Higiene de repositorio: al iniciar esta rutina, `HEAD` estaba detached en el commit `d633a5c` ("Add Daily Summary - 2026-12-14"), con la rama local `main` apuntando a `b8192ee` (1 commit por detrás de `origin/main` tras el `git fetch`, que sincronizó la caché local con el commit `d633a5c` ya empujado a `origin/main`). Working tree limpio, sin cambios sin confirmar.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-14 - Resumen del Dia]] — nota preliminar de este período (fallida por error puntual de herramienta, sin métricas), ahora confirmada y completada con los datos finales de este reporte.
- [[Reports/2026-12-12 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-13
**Próxima revisión:** 2026-12-15

Tags: #daily-note #performance #meta-ads #octopus
