---
date: 2026-12-20
report-type: Daily
period: 2026-12-20
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-20

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-20 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-21, datos finales (`time_range` explícito `2026-12-20`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 1 pausada todo el día + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$5.59** | $6-7 | 🟢 Mejor que el rango meta — por debajo del piso, -18.2% vs. ayer ($6.83) |
| CTR | 2.02% | 3-4% | 🔴 Bajo meta — prácticamente igual a ayer (2.05%), sigue lejos del piso de 3% |
| Leads Totales | 12 | 4-5/día | 🟢 Muy por encima de meta, +50.0% vs. ayer (8) |
| Gasto Total | $67.03 | — | 🟡 +22.6% vs. ayer ($54.67) — más gasto pero con un salto mayor en leads |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 8,548 | — | 🟡 +39.3% vs. ayer (6,137) |
| Clicks | 173 | — | 🟡 +37.3% vs. ayer (126) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **El mejor día del período reciente: el CPL blendeado cae por debajo del propio rango meta y los leads suben a 12, el nivel más alto documentado en varios días.** Baja a **$5.59** (-18.2% vs. ayer), con más gasto (+22.6%) pero un salto aún mayor en leads (+50.0%) — la eficiencia mejora en términos netos. **COL | Odoo | CP | Servicios**, que ayer se había desplomado a cero leads, se recupera con fuerza (CTR 0.88%→2.63%, 0→2 leads) y deja de ser el hallazgo preocupante del reporte anterior. **GT | Odoo | CP | Servicios** también mejora (CPL $8.72→$6.80, leads 5→7) y vuelve a quedar dentro del rango meta individual. Sin embargo, aparece un dato atípico que merece seguimiento: **SLV y COL gastaron por encima de su presupuesto diario de $8** (112.6% y 130.4% respectivamente), algo que no se había visto en los reportes recientes — ver Notas y Observaciones sobre la magnitud del drift frente a la nota preliminar de `Daily notes`. No hubo cambios manuales registrados hoy. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.01 | 112.6% | 1,409 | 29 | 2.06% | 3 | **$3.00** |
| 2 | 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $10.43 | 130.4% | 951 | 25 | 2.63% | 2 | **$5.22** |
| 3 | 🟡 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $47.59 | 105.8% | 6,188 | 119 | 1.92% | 7 | **$6.80** |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic 10:05 AM, Sebas Tenjo) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (4º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (20º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (20º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (27º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (28º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**GT concentra el 71.0% del gasto de la cuenta hoy ($47.59 de $67.03) y el 58.3% de los leads (7 de 12)** — su CPL individual sigue siendo el más alto de las 3 campañas activas, pero la concentración de gasto baja frente a ayer (ayer: 79.9% del gasto por 62.5% de los leads) a medida que SLV y COL ganan peso relativo.

**Resto de la cuenta:** 18 campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados vía API (campo `daily_budget`): $45 GT, $8 SLV/COL/PY — sin cambios.

---

## 💡 Insights Clave y Análisis

1. **El CPL blendeado tiene su mejor día del período reciente, cayendo por debajo del propio rango meta de $6-7.** Baja de $6.83 (final, 19-dic) a **$5.59 (-18.2%)**, con **más gasto** (+22.6%, $54.67→$67.03) pero un **salto mayor aún en leads** (+50.0%, 8→12) — el costo marginal de los leads adicionales fue favorable. CTR se mantiene prácticamente plano: 2.05%→**2.02% (-0.03pp)**, todavía lejos del piso meta de 3%.
2. **COL se recupera con fuerza de su desplome de ayer — deja de ser el hallazgo preocupante del reporte anterior.** Pasa de **0 leads** (CTR 0.83%, el peor del período) a **2 leads** con CTR **2.63% (+1.80pp)**, el salto de CTR más fuerte registrado entre ad sets en los últimos reportes. El gasto también se recupera: $10.43 (130.4% del presupuesto de $8, vs. 49.1% ayer) — el sistema de entrega volvió a exponer la campaña con normalidad, sin que se haya registrado ningún cambio manual que lo explique.
3. **GT, el mayor responsable de gasto de la cuenta, mejora y vuelve a quedar dentro del rango meta individual.** Pasa de $8.74 (5 leads) a **$6.80 (-22.2%, leads 5→7)**, con CTR cayendo ligeramente (2.05%→1.92%) pese a la mejora de CPL — el salto en leads explica la ganancia de eficiencia más que el CTR. Sigue concentrando la mayor parte del gasto (71.0%), aunque con menor concentración que ayer.
4. **`ads_insights_anomaly_signal` no marca ninguna anomalía en la cuenta hoy** (ni fatiga de creativo, ni solapamiento de subasta, ni audiencia estrecha) — segunda vez consecutiva sin alertas tras la racha de cuatro reportes señalando fatiga de creativo en el ad set de GT. La mejora de CPL/CTR de GT documentada en el punto anterior refuerza que la recuperación se sostiene; conviene seguir confirmando en los próximos días antes de dar el problema por resuelto de forma definitiva.
5. **Dato atípico: SLV y COL gastaron por encima de su presupuesto diario de $8 — algo no visto en los reportes recientes.** SLV llegó a 112.6% ($9.01) y COL a 130.4% ($10.43), mientras que en días anteriores ambos se habían mantenido por debajo del 100% (SLV: 87.75%-114.8%; COL: 48.0%-94.1%). Meta permite cierto sobregasto diario dentro de los límites de su sistema de entrega (pacing), pero la magnitud combinada de hoy (ambos ad sets por encima del 110%) es mayor a lo observado en el período documentado y vale la pena monitorear si se repite.
6. **SLV se mantiene como una de las campañas más eficientes de la cuenta, aunque su CPL sube levemente.** CPL $2.34→**$3.00 (+28.2%)**, leads estables en 3, CTR prácticamente plano (2.49%→2.06%) — sigue siendo, junto con COL, la campaña de mejor relación costo-resultado de la cuenta.
7. **Cuarto día completo con PY pausada** (desde la pausa manual de Sebas Tenjo el 17-dic a las 10:05 AM) — cero actividad, cero gasto. `ads_account_get_activity_logs` sobre el rango completo del día de cuenta (2026-12-20 06:00 – 2026-12-21 06:00 UTC) devolvió **0 entradas**: sin cambios manuales nuevos, la pausa sigue vigente sin reactivación ni ajuste.
8. **`ads_get_errors` sobre la cuenta devolvió lista limpia (`[]`)**, sin errores de entrega o publicación — ni la recuperación de COL ni el sobregasto de SLV/COL tienen una causa técnica visible; todo apunta a variación normal de subasta/entrega.
9. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 20º día; SLV desde el 25-nov, 27º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia — "Cotiza en segundos" lleva ya 28 días consecutivos en $0.00 de gasto.
10. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Confirmar si el sobregasto de SLV (112.6%) y COL (130.4%) sobre su presupuesto diario de $8 fue puntual o es el inicio de un patrón** — revisar en Ads Manager si Meta está reasignando pacing adicional a estos ad sets de bajo presupuesto, y si el resultado (CTR/leads) justifica subir formalmente su presupuesto diario.
- [ ] **Confirmar con el equipo si se reactivará PY** (pausada desde el 17-dic 10:05 AM) — ya van 4 días completos sin actividad ni gasto.
- [ ] Monitorear si la ausencia de alerta de fatiga de creativo en el ad set de GT se sostiene en el próximo reporte (segunda vez consecutiva sin alerta) antes de considerar resuelto el problema señalado durante cuatro días consecutivos previos.

### Corto plazo
- [ ] Dar seguimiento a si la recuperación de COL (CPL $5.22, CTR 2.63%, 2 leads) se sostiene o es variación puntual de subasta, dado lo abrupto de su caída el día anterior.
- [ ] Evaluar si el salto de leads de GT (5→7) con CTR casi igual indica una mejora real de calidad de audiencia o es ruido de un solo día.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 18 campañas históricas pausadas (incluyendo PY \| Odoo).
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`time_range={"since":"2026-12-20","until":"2026-12-20"}`, ejecutado a las ~13:05 UTC del 2026-12-21 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-20 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó el total a nivel cuenta (`level=ad_account`) contra la suma de las 3 ad sets activos: coinciden exactamente (gasto $67.03, impresiones 8,548, clicks 173, 12 leads, CPL $5.59).
- **Drift notablemente mayor al habitual frente al dato preliminar/casi final ya publicado:** [[Daily notes/2026-12-20 - Resumen del Dia]], generado por la rutina distinta "Daily Summary" (~05:50 UTC del 20-dic, ~10 minutos antes del cierre de cuenta). Sus cifras casi finales (gasto $54.45, impresiones 6,078, clicks 124, CTR 2.04%, 8 leads, CPL $6.81) difieren de los datos finales de este reporte en una magnitud mayor a la observada en reportes anteriores (normalmente solo gasto/impresiones/clicks suben levemente y los leads se mantienen iguales): aquí el gasto final es +23.1% más alto y los **leads finales son 4 más** (8→12) que los casi-finales, con COL pasando de 0 a 2 leads y GT de 5 a 7 en los últimos ~10 minutos de cierre. Es plausible por atribución de conversiones con cierto retraso frente al evento de clic/impresión, pero la magnitud amerita seguimiento si se repite en próximos reportes.
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`, siempre un solo archivo en `Reports/` desde que existe el historial del repositorio). El archivo de `Daily notes/` para este período ya existe bajo otro nombre (ver punto anterior), publicado por la rutina "Daily Summary" con su propio calendario y commits propios; esta rutina no lo sobrescribe para no destruir esa documentación histórica ni duplicar contenido con otra fuente de verdad.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Repositorio: `HEAD`/`main` local estaban sincronizados con `origin/main` al iniciar esta rutina, sin commits pendientes de push.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-20 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), ahora confirmada —con un drift mayor al habitual— por los datos finales de este reporte.
- [[Reports/2026-12-19 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-20
**Próxima revisión:** 2026-12-22

Tags: #daily-note #performance #meta-ads #octopus
