---
date: 2027-01-01
report-type: Daily
period: 2027-01-01
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2027-01-01

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2027-01-01 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2027-01-02, datos finales (`time_range` 2027-01-01 a 2027-01-01, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC del 2027-01-02)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$7.64** | $6-7 | 🔴 **Rompe por encima de la meta por primera vez en varios días** — +27.5% vs. ayer ($5.99) |
| CTR | 1.91% | 3-4% | 🔴 Por debajo de meta — +0.05pp vs. ayer (1.86%), brecha que persiste pese a la leve mejora |
| Leads Totales | **10** | 4-5/día | 🟢 Por encima de meta, +25.0% vs. ayer (8) — mejor día de leads de la semana |
| Gasto Total | $76.44 | — | 🔴 **+59.5% vs. ayer ($47.93)** — el mayor salto de gasto diario documentado en esta racha |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 14,218 | — | 🔴 +64.5% vs. ayer (8,641) |
| Clicks | 272 | — | 🔴 +69.0% vs. ayer (161) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🔴 **El gasto se dispara +59.5% ($47.93→$76.44) y las 3 campañas activas superan el 100% de su presupuesto diario por primera vez en la racha documentada (SLV 123.6%, GT 127.5%, COL 114.9%, vs. 76-93% los días anteriores), empujando el CPL blendeado ($7.64) por encima de la meta de $6-7 pese a que los leads suben a 10 (+25.0%, el mejor día de la semana).** El responsable principal es **GT \| Odoo**, que casi duplica su gasto ($34.19→$57.36, +67.8%) y ve su CPL subir a $9.56 (+39.8%, 36.6% por encima del techo de meta) aunque gana un lead más (5→6). En el otro extremo, **COL \| Odoo da un giro completo**: pasa de ser el peor CPL de ayer ($7.47) al mejor de hoy ($4.60, -38.4%), duplicando sus leads (1→2) con impresiones casi planas — su CTR (3.10%) es además el único dentro de la meta de 3-4%. **SLV \| Odoo** mantiene sus 2 leads pero su CPL sube a $4.95 (+57.6%) arrastrado por el mismo salto de gasto/impresiones que el resto de la cuenta. `ads_account_get_activity_logs` registró **0 entradas** y `ads_get_errors` devolvió lista limpia — el salto de gasto y CPL no tiene una causa de cambio de configuración o error técnico conocida; las 3 ad sets activas llevan la etiqueta "CP \| Advantage + Sugerencias \| OCT", lo que sugiere que el salto de entrega pudo originarse en la optimización automática de Advantage+ más que en un cambio manual. `ads_insights_anomaly_signal` mantiene la alerta de fatiga de creativo en los mismos dos ad sets de siempre (GT y SLV), sin cubrir la mejora de COL. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.19 | **114.9%** | 1,064 | 33 | **3.10%** (único dentro de meta de CTR hoy) | **2** | **$4.60** (mejor CPL de la cuenta hoy; gran mejora desde $7.47 ayer, leads se duplican 1→2) |
| 2 | 🟡 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.89 | 123.6% | 1,688 | 36 | 2.13% | 2 | $4.95 (sube desde $3.14 ayer, +57.6%; leads se mantienen en 2) |
| 3 | 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $57.36 | **127.5%** (el mayor % de presupuesto de la cuenta hoy) | 11,466 | 203 | 1.77% | 6 | **$9.56** (peor CPL de la cuenta; sube desde $6.84 ayer, +39.8%, 36.6% por encima del techo de meta pese a ganar 1 lead más) |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (17º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (33º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (33º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (41º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (41º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Verificación cruzada:** suma de las 3 campañas activas con gasto ($9.19+$9.89+$57.36=$76.44 gasto; 1,064+1,688+11,466=14,218 impresiones; 33+36+203=272 clicks; 2+2+6=10 leads) coincide exactamente con el total blendeado reportado arriba.

**GT sigue concentrando la mayor parte del gasto y del resultado** (75.0% del gasto, 60.0% de los leads), pero es hoy el motor principal del deterioro de CPL de la cuenta: pasa de $6.84 (ayer, dentro de meta) a $9.56 (+39.8%, muy por encima del techo), con el mayor % de presupuesto usado de la cuenta (127.5%). **COL es el gran ganador del día**, invirtiendo por completo su posición de ayer (peor CPL → mejor CPL) y siendo el único ad set con CTR dentro de meta. **SLV se mantiene estable en leads pero pierde eficiencia de costo** en línea con el salto de gasto generalizado de la cuenta.

**Resto de la cuenta:** campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados en esta consulta a nivel de ad set: $45 GT, $8 SLV/COL/PY.

---

## 💡 Insights Clave y Análisis

1. **🔴 Las 3 campañas activas superan el 100% de su presupuesto diario por primera vez en la racha documentada** (SLV 123.6%, GT 127.5%, COL 114.9%), frente al patrón de los días anteriores de gastar consistentemente por debajo del presupuesto (76%-94%). Esto coincide con que las 3 ad sets llevan la etiqueta "CP \| Advantage + Sugerencias \| OCT", lo que sugiere una posible intervención de la optimización automática Advantage+ más que un cambio manual (no hay entradas en el activity log).
2. **🔴 El CPL blendeado rompe por encima de la meta ($6-7) por primera vez en varios días: $7.64 hoy, +27.5% vs. ayer ($5.99).** El salto de gasto (+59.5%) supera proporcionalmente al salto de leads (+25.0%), lo que explica el deterioro del CPL pese a que el volumen de leads mejora.
3. **GT \| Odoo es el principal responsable del deterioro**: su CPL sube de $6.84 (ayer, dentro de meta) a $9.56 hoy (+39.8%, 36.6% por encima del techo de meta), con su gasto casi duplicándose ($34.19→$57.36, +67.8%) mientras sus leads solo suben de 5 a 6 (+20.0%) — la eficiencia cae más que proporcionalmente al volumen ganado.
4. **🟢 COL \| Odoo da un giro de 180°**: pasa de ser el peor CPL de la cuenta ayer ($7.47) al mejor hoy ($4.60, -38.4%), duplicando sus leads (1→2) con impresiones prácticamente planas (1,168→1,064) — su CTR (3.10%) es además el único de la cuenta dentro del rango meta (3-4%), revirtiendo por completo la fatiga de tráfico bruto observada en días anteriores.
5. **SLV \| Odoo mantiene sus leads en 2 pero pierde eficiencia de costo** (CPL $3.14→$4.95, +57.6%), arrastrado por el mismo salto de gasto e impresiones generalizado de la cuenta (gasto +57.7%, impresiones +55.1%, clicks +89.5%).
6. **CTR blendeado mejora levemente (1.86%→1.91%, +0.05pp)** pero sigue muy por debajo de la meta de 3-4% — la mejora está concentrada en COL (1.80%→3.10%), mientras GT retrocede (1.90%→1.77%) y SLV sube (1.75%→2.13%).
7. **`ads_insights_anomaly_signal` sigue señalando fatiga de creativo en los mismos dos ad sets de siempre, GT \| Odoo (`120257650564020211`) y SLV \| Odoo (`120257650592100211`)**, sin ad set nuevo marcado (no cubre la mejora de COL) — notablemente GT, el ad set más deteriorado hoy, vuelve a ser uno de los dos señalados, reforzando la sospecha de que la fatiga de creativo puede estar contribuyendo al peor CPM/CPC efectivo de ese ad set bajo el salto de entrega de hoy.
8. **`ads_get_errors` devolvió lista limpia (`[]`)** — sin errores de entrega o publicación bloqueantes en ningún objeto de la cuenta; el salto de gasto y CPL no es atribuible a un problema técnico.
9. **`ads_account_get_activity_logs` no registró ninguna entrada en la ventana completa del día de cuenta (2027-01-01 06:00 – 2027-01-02 06:00 UTC)** — ni cambios manuales de presupuesto, targeting, copy o creativo, ni el cobro automático habitual de Meta; el salto de presupuesto/gasto de hoy no tiene una causa de cambio de configuración conocida, reforzando la hipótesis de optimización automática (Advantage+) o dinámica de subasta/competencia.
10. **Décimo séptimo día completo con PY pausada**, 33º día para GT/PY \| Beco, 41º día para SLV \| Beco y para el evento "Cotiza en segundos" — cero actividad, cero gasto, sin cambios de status en ninguna de las ~30 campañas/ad sets históricos pausados confirmados.
11. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina — análisis exclusivamente sobre datos de la cuenta de Meta Ads vía MCP.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Revisar en Ads Manager por qué las 3 campañas activas superaron el 100% de su presupuesto diario hoy** (SLV 123.6%, GT 127.5%, COL 114.9%) — confirmar si es optimización automática de Advantage+ ("CP \| Advantage + Sugerencias \| OCT") o un cambio de configuración no capturado por el activity log, y decidir si limitar el sobregasto si se repite mañana.
- [ ] **Investigar el deterioro de CPL de GT \| Odoo (`120257650564020211`)** (+39.8%, 36.6% por encima del techo de meta) — revisar si coincide con la fatiga de creativo ya señalada en este ad set y si el salto de gasto/impresiones diluyó la calidad del tráfico.
- [ ] **Confirmar si la mejora de COL \| Odoo (`120257649525660211`) es sostenible** (CPL -38.4%, leads x2, único CTR dentro de meta) — dar seguimiento mañana antes de atribuirla a una tendencia real y no a variación puntual.
- [ ] **Rotar con prioridad los creativos de GT \| Odoo (`120257650564020211`) y SLV \| Odoo (`120257650592100211`)** por la señal de fatiga de creativo que se mantiene por varias rutinas consecutivas en ambos ad sets, ahora coincidiendo con el peor CPL del día en GT.

### Corto plazo
- [ ] Dar seguimiento a si el CPL blendeado vuelve al rango meta ($6-7) mañana o si el salto de hoy marca un cambio de tendencia sostenido.
- [ ] Investigar por qué el CTR blendeado se mantiene bien por debajo de la meta (3-4%) pese a la mejora puntual de hoy — sugiere que la brecha de CTR y la de CPL responden a causas distintas.
- [ ] Verificar manualmente en Ads Manager la señal de fatiga de creativo del ad set del evento "Cotiza en segundos" (`120258033286610211`), mencionada como pregunta de seguimiento sugerida por la herramienta en rutinas anteriores, y confirmar si aplica además de las de GT y SLV \| Odoo.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las campañas históricas pausadas restantes.
- [ ] Confirmar con el equipo si se reactivará PY (pausada desde el 17-dic) — ya van 17 días completos sin actividad ni gasto.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia — "Cotiza en segundos" lleva ya 41 días consecutivos sin gasto.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`time_range` explícito 2027-01-01 a 2027-01-01, ejecutado a las ~13:05 UTC del 2027-01-02 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2027-01-01 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó la suma de las 3 campañas activas con gasto contra el blendeado reportado: coinciden exactamente (gasto $76.44, 10 leads, 14,218 impresiones, 272 clicks).
- Los datos finales de hoy muestran un drift menor habitual frente a los datos "casi finales" capturados por la rutina separada "Daily Summary" en [[Daily notes/2027-01-02 - Resumen del Dia]] (gasto $47.99→$76.44 — nota: esa cifra "casi final" del Daily Summary corresponde al *date_preset=yesterday* con drift de cierre leve sobre el período 2026-12-31, no sobre 2027-01-01; los datos casi finales específicos de 2027-01-01 capturados por esa rutina como "today" no están disponibles en este reporte y deben consultarse directamente en esa nota).
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`) y con la nota explícita dejada en los reportes anteriores ([[Reports/2026-12-21 - Reporte Performance]] a [[Reports/2026-12-31 - Reporte Performance]]). El archivo de `Daily notes/` para este período (2027-01-01) ya existe bajo el nombre `Daily notes/2027-01-02 - Resumen del Dia.md`, publicado por la rutina separada "Daily Summary" con su propio calendario y commits propios; esta rutina no crea ni sobrescribe un archivo en `Daily notes/` para no duplicar ni entrar en conflicto con esa documentación ya existente.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Al iniciar esta rutina, el repositorio tenía la rama local `main` un commit detrás de `HEAD` (commit sin fusionar a la rama: "Add Daily Summary - 2027-01-02"). Se confirmó que era un fast-forward seguro (`HEAD` coincidía exactamente con `origin/main`), se actualizó `main` a ese commit y se verificó que ya coincidía con `origin/main` tras un `git fetch` — mismo tipo de corrección documentada en rutinas anteriores.

---

## 🔗 Enlaces

- [[Daily notes/2027-01-02 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary").
- [[Reports/2026-12-31 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2027-01-01
**Próxima revisión:** 2027-01-03

Tags: #daily-note #performance #meta-ads #octopus
