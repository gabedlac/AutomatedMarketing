---
date: 2026-12-18
report-type: Daily
period: 2026-12-18
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-18

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-18 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-19, datos finales (`time_range` explícito `2026-12-18`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 1 pausada todo el día + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$7.73** | $6-7 | 🔴 Por encima del rango meta — peor CPL desde el 09-dic, +52.8% vs. ayer ($5.06) |
| CTR | 1.90% | 3-4% | 🔴 Bajo meta — leve mejora, +0.06pp vs. ayer (1.84%), sigue lejos del piso de 3% |
| Leads Totales | 8 | 4-5/día | 🟢 Por encima de meta, pese a caer -42.9% vs. ayer (14) |
| Gasto Total | $61.82 | — | 🟡 -12.7% vs. ayer ($70.85) — una campaña activa menos (PY, pausada todo el día) |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 8,420 | — | 🔴 -15.2% vs. ayer (9,931) |
| Clicks | 160 | — | 🔴 -12.6% vs. ayer (183) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🔴 **El CPL blendeado retrocede con fuerza y vuelve a quedar por encima del rango meta, revirtiendo la recuperación del 17-dic.** Sube a **$7.73** (+52.8% vs. ayer), impulsado casi en su totalidad por **GT | Odoo | CP | Servicios**, cuyo CPL se duplica con creces ($5.50→$11.28) mientras sus leads caen a la mitad (9→4) con gasto casi plano. `ads_insights_anomaly_signal` sigue marcando fatiga de creativo en ese mismo ad set por **cuarto día consecutivo**. SLV se mantiene estable y COL mejora con fuerza, pero no alcanzan a compensar el desplome de GT, que concentra el 73% del gasto de la cuenta. PY sigue pausada (segundo día completo) y no hubo cambios manuales registrados hoy. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $7.53 | 94.1% | 703 | 19 | 2.70% | 2 | **$3.77** |
| 2 | 🟡 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.18 | 114.8% | 1,405 | 30 | 2.14% | 2 | **$4.59** |
| 3 | 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $45.11 | 100.2% | 6,312 | 111 | 1.76% | 4 | **$11.28** |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic 10:05 AM, Sebas Tenjo) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (2º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (18º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (18º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (25º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (26º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**GT concentra el 73.0% del gasto de la cuenta hoy ($45.11 de $61.82) pero solo el 50% de los leads (4 de 8)** — el peor ratio gasto/lead de las 3 campañas activas, y responsable por sí solo de que el blendeado de cuenta quede por encima del rango meta pese a que COL y SLV cierran ambas con CPL por debajo de $6-7.

**Resto de la cuenta:** 17 campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados vía API (campo `daily_budget`): $45 GT, $8 SLV/COL/PY — sin cambios.

---

## 💡 Insights Clave y Análisis

1. **El CPL blendeado retrocede con fuerza y vuelve a quedar por encima del rango meta, revirtiendo la recuperación de ayer.** Sube de $5.06 (final, 17-dic) a **$7.73 (+52.8%)**, por encima del rango meta $6-7 — el peor CPL diario documentado desde el escalón de presupuesto del 09-dic. La caída llega con **menos gasto** (-12.7%, $70.85→$61.82) y una **baja fuerte de leads** (-42.9%, 14→8), ahora con una campaña activa menos (PY, pausada todo el día).
2. **GT es el único responsable material del retroceso: su CPL más que se duplica mientras el gasto se mantiene prácticamente plano.** Pasa de $5.50 (9 leads, $49.47 de gasto) a **$11.28 (+105.1%, leads 9→4)** con solo -8.8% menos gasto ($45.11) — el peor CPL individual de GT en el período documentado reciente. Por primera vez en varios días, GT queda por debajo de su presupuesto diario (100.2% vs. 109.9% ayer), señal de que la calidad/competitividad del anuncio se debilitó y no solo que gastó distinto por el mismo resultado.
3. **`ads_insights_anomaly_signal` marca fatiga de creativo en el mismo ad set de GT (`120257650564020211`, "CP | Advantage + Sugerencias | OCT") por cuarto día consecutivo** — la misma alerta de los tres reportes anteriores, pero hoy coincide directamente con el desplome real de CPL/leads descrito en el punto anterior (antes solo afectaba al CTR). Recomendación de la herramienta sin cambios: rotar creativo cada 2-3 semanas, variar formatos (estático/video/carrusel) y ampliar audiencia.
4. **Hallazgo nuevo: el ad set del evento "Cotiza en segundos" (`120258033286610211`) registra un score de fatiga de creativo de 0.32/1 a la fecha 2026-12-17** (el umbral de Ads Manager para marcar fatiga es 0.25), el más alto entre los 5 ad sets evaluados — notable porque este ad set lleva 26 días consecutivos en $0.00 de gasto y no genera leads; la fatiga aquí probablemente refleja exposición orgánica/de evento, no inversión paga. No se confunda con el ad set de GT del punto 3, que es un objeto distinto.
5. **COL y SLV se mueven en sentido contrario a GT.** COL mejora con fuerza: CPL $5.16→**$3.77 (-26.9%)**, CTR 1.41%→**2.70% (+1.29pp, el mejor salto de CTR del día)**, y por primera vez en varios días queda por debajo de presupuesto (94.1% vs. 129.0% ayer). SLV se mantiene estable con leve subida de CPL: $4.33→$4.59 (+6.0%, leads igual en 2), CTR mejora 1.98%→2.14%, y sobregasta un poco más (114.8% vs. 108.1%).
6. **Segundo día completo con PY pausada** (desde la pausa manual de Sebas Tenjo el 17-dic a las 10:05 AM) — cero actividad, cero gasto. `ads_account_get_activity_logs` sobre el rango completo del día de cuenta (2026-12-18 06:00 – 2026-12-19 06:00 UTC) devolvió **0 entradas**: sin cambios manuales nuevos, la pausa sigue vigente sin reactivación ni ajuste.
7. **`ads_get_errors` sobre la cuenta devolvió lista limpia (`[]`)**, sin errores de entrega o publicación — no hay señal de bloqueo técnico detrás de la caída de GT; todo apunta a fatiga de creativo y/o variación normal de subasta.
8. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 18º día; SLV desde el 25-nov, 25º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia — "Cotiza en segundos" lleva ya 26 días consecutivos en $0.00 de gasto.
9. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Actuar ya sobre la fatiga de creativo en el ad set de GT** (`120257650564020211`) — es la cuarta alerta consecutiva y hoy coincide por primera vez con un desplome real de CPL/leads, no solo de CTR. Rotar creativo, variar formatos (estático/video/carrusel) y ampliar audiencia, siguiendo la recomendación de `ads_insights_anomaly_signal`.
- [ ] **Revisar el presupuesto de GT ($45/día, 73% del gasto total de la cuenta) mientras persista el CPL de $11.28** — evaluar reducir temporalmente o redirigir parte del presupuesto hacia COL y SLV, que hoy son más eficientes y tienen margen (ambas por debajo de presupuesto).
- [ ] **Confirmar con el equipo si se reactivará PY** (pausada desde el 17-dic 10:05 AM) — ya lleva 2 días completos sin actividad ni gasto.

### Corto plazo
- [ ] Dar seguimiento a si la mejora de COL (CPL $3.77, CTR 2.70%) se sostiene o es variación puntual de subasta.
- [ ] Monitorear si el CPL de GT sigue deteriorándose o se estabiliza una vez rotado el creativo.

### Mediano plazo
- [ ] Investigar el score de fatiga de creativo (0.32/1) detectado en el ad set del evento "Cotiza en segundos", pese a su $0 de gasto — entender si refleja exposición orgánica y si amerita acción.
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 17 campañas históricas pausadas (incluyendo PY \| Odoo).
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`time_range={"since":"2026-12-18","until":"2026-12-18"}`, ejecutado a las ~13:05 UTC del 2026-12-19 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-18 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó el total a nivel cuenta (`level=ad_account`) contra la suma de las 3 ad sets activos: coinciden exactamente (gasto $61.82, impresiones 8,420, clicks 160, 8 leads, CPL $7.73).
- Presupuestos diarios por campaña confirmados directamente vía API en esta consulta (campo `daily_budget`): $45 GT, $8 SLV/COL/PY. Respaldado además por `ads_account_get_activity_logs`, que no registró ningún cambio de presupuesto, targeting ni status en el período.
- **Dato preliminar (casi final) ya publicado para este período:** [[Daily notes/2026-12-19 - Resumen del Dia]], generado por la rutina distinta "Daily Summary" (su propio historial de commits y horario de ejecución, ~05:51 UTC del 19-dic, bajo el nombre de archivo de su propia fecha de ejecución). Sus cifras casi finales (gasto $61.22, impresiones 8,322, clicks 159, CTR 1.91%, 8 leads, CPL $7.65) coinciden de cerca con los datos finales de este reporte; la diferencia es el drift al alza esperado en gasto/impresiones/clicks en los últimos ~9 minutos de cierre (leads se mantuvo igual en 8).
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`, siempre un solo archivo en `Reports/` desde que existe el historial del repositorio). El archivo de `Daily notes/` para este período ya existe bajo otro nombre (ver punto anterior), publicado por la rutina "Daily Summary" ([[trigger: Daily Summary - 11:50 PM Guatemala]]) con su propio calendario y commits propios; esta rutina no lo sobrescribe para no destruir esa documentación histórica ni duplicar contenido con otra fuente de verdad.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Repositorio: `HEAD` estaba en `1c56aa4` ("Add Daily Performance Report - 2026-12-17"), igual a `origin/main`, 1 commit por detrás de `main` local (`952d64d`, "Add Daily Summary - 2026-12-19"). Se sincronizó con `git checkout main` antes de escribir este archivo.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-19 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), ahora confirmada con los datos finales de este reporte.
- [[Reports/2026-12-17 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-18
**Próxima revisión:** 2026-12-20

Tags: #daily-note #performance #meta-ads #octopus
