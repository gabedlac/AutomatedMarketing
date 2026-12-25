---
date: 2026-12-24
report-type: Daily
period: 2026-12-24
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-24

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-24 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-25, datos finales (`date_preset=yesterday` resuelto a `2026-12-24`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$8.56** | $6-7 | 🔴 Por encima del techo de meta — +109.8% vs. ayer ($4.08) |
| CTR | 1.80% | 3-4% | 🔴 Se aleja de la meta — -0.50pp vs. ayer (2.30%) |
| Leads Totales | 6 | 4-5/día | 🟢 Dentro/sobre meta, pero lejos del pico anterior — -62.5% vs. ayer (16) |
| Gasto Total | $51.36 | — | 🔴 -21.3% vs. ayer ($65.28) |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 7,112 | — | 🔴 -18.0% vs. ayer (8,671) |
| Clicks | 128 | — | 🔴 -35.7% vs. ayer (199) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🔴 **Reversión fuerte del mejor día documentado del período: los leads caen de 16 a 6 (-62.5%) y el CPL blendeado se dispara de $4.08 a $8.56 (+109.8%), volviendo a superar el techo de meta tras el único día que logró cumplirla.** El gasto también cae (-21.3%, $65.28→$51.36) y, por primera vez confirmada con datos finales, **las 3 campañas activas gastan por debajo de su presupuesto diario** (GT 85.3%, SLV 80.6%, COL 81.8%) en vez de sobregastar como en todos los días anteriores del período. Las 3 campañas se mueven juntas tanto en impresiones como en clicks y leads, apuntando a menor disponibilidad de inventario/competencia de subasta más que a un problema puntual de una sola campaña. `ads_insights_anomaly_signal` no detectó anomalías (sin solapamiento de subasta, fatiga de creativo a nivel cuenta ni audiencia estrecha) y `ads_get_errors` devolvió lista limpia; `ads_account_get_activity_logs` registró **0 entradas** en las 24h de cuenta — tercer día consecutivo sin cambios manuales ni el cobro automático habitual de Meta. **SLV vuelve a ser la única campaña que sostiene buen desempeño** (CPL $2.15, el mejor del día); **GT concentra el 74.7% del gasto y el peor CPL con leads** ($12.79, vuelve a romper el techo de meta); **COL cae a 0 leads**, revirtiendo la racha positiva de ayer. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $6.45 | 80.6% | 928 | 18 | 1.94% | 3 | **$2.15** (mejor CPL del día, dentro de meta) |
| 2 | 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $38.37 | 85.3% | 5,452 | 95 | 1.74% | 3 | **$12.79** (vuelve a romper el techo de meta tras el repunte del 23-dic) |
| 3 | 🔴 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $6.54 | 81.8% | 732 | 15 | 2.05% | 0 | — (0 leads, revierte la racha positiva de ayer) |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic 10:05 AM, Sebas Tenjo) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (9º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (25º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (25º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (33º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (33º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Verificación cruzada:** suma de las 3 campañas activas ($6.45+$38.37+$6.54=$51.36 gasto; 928+5,452+732=7,112 impresiones; 18+95+15=128 clicks; 3+3+0=6 leads) coincide exactamente con el total a nivel cuenta (`level=ad_account`).

**Primer día confirmado con datos finales en que las 3 campañas activas gastan por debajo de su presupuesto diario** (80.6%-85.3%), revirtiendo el patrón de sobregasto sostenido de días anteriores (102%-119%). Esto había sido señalado como "casi final" en [[Daily notes/2026-12-25 - Resumen del Dia]] (79.6%-84.6%) y se confirma aquí con cifras finales muy cercanas.

**GT sigue concentrando el mayor gasto de la cuenta (74.7% de $51.36) pero hoy con el peor CPL entre las campañas con leads** ($12.79) — a diferencia del 23-dic, cuando su CPL ($4.75-$5.19 según la fuente) era el más bajo junto con el de COL.

**COL vuelve a 0 leads** pese a un CTR (2.05%) similar al del 23-dic (2.07%-2.10% según la fuente), reforzando la hipótesis de que su problema de conversión es de volumen/timing en el fondo del embudo y no de CTR o creativo.

**Resto de la cuenta:** 18 campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados vía campañas y reportes anteriores: $45 GT, $8 SLV/COL/PY — sin cambios.

---

## 💡 Insights Clave y Análisis

1. **Reversión fuerte del mejor día documentado del período (23-dic): leads caen -62.5% y el CPL blendeado se dispara +109.8%, volviendo a superar el techo de meta tras un solo día dentro de rango.** Confirma con datos finales la duda que la propia nota del día anterior había dejado abierta sobre si la mejora del 23-dic era ruido de un solo día — la respuesta es sí.
2. **Primera vez confirmada con datos finales en que las 3 campañas activas gastan por debajo de su presupuesto diario** (80.6%-85.3%) en vez de sobregastar. Las 3 caen juntas en impresiones, clicks y leads el mismo día — el mismo patrón de "las 3 se mueven juntas" documentado el 23-dic en sentido positivo, hoy en sentido negativo, y apunta más a menor disponibilidad de inventario/subasta a nivel cuenta que a un cambio puntual de una campaña.
3. **GT \| Odoo vuelve a romper el techo de meta:** de $4.75-$5.19 (23-dic, según la fuente) a **$12.79 hoy**, con leads cayendo de 9-10 a 3. Sigue siendo la campaña que más gasto concentra (74.7% de $51.36) y la más volátil de las 3 activas.
4. **COL \| Odoo vuelve a 0 leads**, revirtiendo la racha positiva de ayer (2 leads, CPL $4.27-$4.40) pese a CTR prácticamente estable (2.05% vs. 2.01%-2.10% según la fuente) — refuerza que el problema no es de CTR/creativo sino de volumen o timing de conversión en el fondo del embudo, como ya se sospechaba en reportes anteriores.
5. **SLV \| Odoo es la única que sostiene buen desempeño** (CPL $2.15, el mejor del día, dentro de meta) — encadena varios días consecutivos de CPL bajo meta, el patrón más estable de las 3 campañas activas.
6. **`ads_insights_anomaly_signal` no detectó ninguna anomalía** (sin solapamiento de subasta, fatiga de creativo a nivel cuenta ni audiencia estrecha) y **`ads_get_errors` devolvió lista limpia (`[]`)** — no hay causa técnica identificable ni para la mejora del 23-dic ni para la reversión de hoy; se documenta como variación de conversión/subasta a seguir de cerca, no como conclusión causal.
7. **`ads_account_get_activity_logs` no registró ninguna entrada por tercer día consecutivo** (2026-12-24 06:00 – 2026-12-25 06:00 UTC) — ni cambios manuales de presupuesto, targeting, copy o creativo, ni el cobro automático habitual de Meta. Sigue sin resolverse si es solo timing de facturación.
8. **El ad set del evento "Cotiza en segundos..." (`120258033286610211`) sigue señalado por la herramienta con score de fatiga de creativo 0.32/1** (por encima del umbral 0.25 que Ads Manager usa para marcar fatiga), persistiendo sin verificación manual durante varias rutinas consecutivas.
9. **Noveno día completo con PY pausada**, 25º día para las campañas GT/PY \| Beco, 33º día para SLV \| Beco y para el evento "Cotiza en segundos" — cero actividad, cero gasto, sin cambios.
10. **Drift de cierre mínimo frente al dato "casi final" ya publicado:** [[Daily notes/2026-12-25 - Resumen del Dia]] reportó $50.86 / 6 leads / CPL $8.48 para este mismo período (generado ~10 min antes del cierre de cuenta); el dato final aquí ($51.36 / 6 leads / CPL $8.56) confirma un drift de +0.98% en gasto y CPL, con el conteo de leads sin cambios — consistente con el patrón de drift menor documentado en reportes anteriores.
11. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Confirmar si el subgasto de hoy (80.6%-85.3% de presupuesto en las 3 campañas) se repite mañana** — un segundo día seguido de subgasto apuntaría a una caída real de disponibilidad de inventario/subasta, no solo a ruido de un día.
- [ ] **Investigar por qué GT \| Odoo sigue oscilando con tanta amplitud** (CPL ~$5 → ~$13 en un día) pese a concentrar el 74.7%-75% del gasto de la cuenta — sigue siendo la campaña más sensible a vigilar y la de mayor impacto en el CPL blendeado.
- [ ] **Verificar manualmente en Ads Manager la señal de fatiga de creativo** del ad set del evento "Cotiza en segundos" (`120258033286610211`, score 0.32/1, reportado sin verificar durante múltiples rutinas consecutivas).

### Corto plazo
- [ ] Dar seguimiento a si COL recupera leads en los próximos días o si el problema de volumen/timing en el fondo del embudo persiste pese a un CTR estable.
- [ ] Confirmar con el equipo si se reactivará PY (pausada desde el 17-dic) — ya van 9 días completos sin actividad ni gasto.
- [ ] Seguir investigando por qué `ads_account_get_activity_logs` no registra el cobro automático habitual de Meta — ya van 3 días consecutivos con 0 entradas en la ventana completa del día.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 18 campañas históricas pausadas (incluyendo PY \| Odoo).
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia — "Cotiza en segundos" lleva ya 33 días consecutivos sin gasto.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, resuelto a `2026-12-24`, ejecutado a las ~13:05 UTC del 2026-12-25 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-24 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó el total a nivel cuenta (`level=ad_account`) contra la suma de las 3 campañas activas con gasto: coinciden exactamente (gasto $51.36, 6 leads, 7,112 impresiones, 128 clicks). El dato de comparación del 2026-12-23 (final) se confirmó directamente vía `time_range` ($65.28, 16 leads, 8,671 impresiones, 199 clicks, CTR 2.30%, CPL $4.08).
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`) y con la nota explícita dejada en los tres reportes anteriores ([[Reports/2026-12-21 - Reporte Performance]], [[Reports/2026-12-22 - Reporte Performance]], [[Reports/2026-12-23 - Reporte Performance]]). El archivo de `Daily notes/` para este período (2026-12-24) ya existe bajo el nombre `Daily notes/2026-12-25 - Resumen del Dia.md`, publicado por la rutina separada "Daily Summary" con su propio calendario y commits propios; esta rutina no crea un archivo adicional en `Daily notes/` para no duplicar ni entrar en conflicto con esa documentación ya existente.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- **Higiene de repositorio al iniciar esta rutina:** `git status` reportó nuevamente **HEAD en estado "detached"**, separado de `main` — el commit `2e184cf` (Daily Summary 2026-12-25) estaba 1 commit adelante del `main` local, pero ya presente en `origin/main` tras un `git fetch`. Se corrigió con `git checkout main && git merge --ff-only origin/main` (fast-forward limpio, sin necesidad de `git push` adicional). Cuarta vez documentada que una rutina automatizada termina en HEAD detached (21-dic, 23-dic, 24-dic, 25-dic) — sigue pendiente investigar la causa raíz en la configuración del contenedor/sesión.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-25 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), confirmada aquí con drift menor (+0.98%) por los datos finales de este reporte.
- [[Reports/2026-12-23 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-24
**Próxima revisión:** 2026-12-26

Tags: #daily-note #performance #meta-ads #octopus
