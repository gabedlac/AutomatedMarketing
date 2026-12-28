---
date: 2026-12-28
aliases: [resumen-2026-12-28]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2026-12-28

> [!warning] Nota sobre la fecha y los datos (mismo patrón horario de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:50 UTC del 28-dic** (≈ 23:50 del 2026-12-27 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta todavía no cambiaba a 2026-12-28: `date_preset=today` resolvió a **2026-12-27** (casi final, faltan ~10 min de cierre) y `date_preset=yesterday` resolvió a **2026-12-26** (final, coincide casi exacto con [[Reports/2026-12-26 - Reporte Performance]] ya publicado: $50.60/7,806 impr./151 clicks/5 leads/$10.12 CPL aquí vs $50.60/7,793/151/5/$10.12 de ese reporte — drift mínimo de cierre habitual, igual que en rutinas anteriores). Por lo tanto los datos de "hoy" en esta nota corresponden al día de cuenta **2026-12-27** y la comparación es contra **2026-12-26** (final). Se mantiene el nombre de archivo `2026-12-28` siguiendo el patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse, no el período cubierto).
>
> **Higiene de repositorio:** al iniciar, el checkout local estaba con `HEAD` separado 1 commit por delante de `main` local (`da59c0c`, "Add Daily Performance Report - 2026-12-26"), que aparentaba no estar en `origin/main` según el fetch cacheado al inicio de la rutina. Se hizo `git checkout main` y, por precaución, `git cherry-pick` de ese commit para no perder el reporte; un `git fetch` posterior reveló que el commit **ya estaba pusheado** a `origin/main` (simple desfase de caché local, no pérdida real de trabajo), así que se resolvió con `git reset --hard origin/main` para evitar un duplicado — sin pérdida ni cambio de contenido. Mismo tipo de normalización de checkout documentada en rutinas anteriores.

---

## 🎯 Campañas Revisadas

**🟢 Mejor día de la cuenta en bastante tiempo: leads casi se triplican y el CPL blendeado cae por primera vez dentro de la meta ($6-7), ahora con las 3 campañas activas sobregastando presupuesto en vez de subejecutar.** `ads_account_get_activity_logs` para el rango 2026-12-27 06:00 – 2026-12-28 05:50 UTC (día completo de cuenta) devolvió **0 entradas** — continúa la racha sin cambios manuales ni cobro automático de Meta registrado en esta ventana.

| Ad set (campaña) | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|
| 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.45 | 118.1% | 1,340 | 27 | 2.01% | 3 | **$3.15** (mejor CPL de la cuenta hoy, vuelve a tener leads tras 2 días en 0) |
| 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $51.32 | 114.0% | 7,615 | 149 | 1.96% | 8 | **$6.42** (dentro de la meta $6-7; concentra el 71.8% del gasto y 8 de 12 leads) |
| 🟡 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $10.68 | 133.5% | 1,096 | 25 | 2.28% | 1 | $10.68 (vuelve a tener 1 lead tras un día en 0) |
| ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (12º día completo pausada) |
| ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (28º día) |
| ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (28º día) |
| ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (36º día consecutivo) |
| ⚪ Evento: Cotiza en segundos... (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (36º día consecutivo sin gasto) |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Blendeado cuenta completa (casi final, verificado contra la suma de las 3 ad sets activas — coincide exacto: $9.45+$51.32+$10.68=$71.45 vs $71.45 reportado a nivel cuenta; 3+8+1=12 leads, coincide exacto):** Gasto **$71.45**, Impresiones 10,051, Clicks 201, CTR **2.00%**, Leads **12**, CPL blendeado **$5.95**.

**Resto de la cuenta — todo PAUSED**, sin novedad.

---

## 📊 Análisis e Insights

1. **Reversión completa del patrón de los dos días anteriores: hoy las 3 campañas activas sobregastan su presupuesto diario (114.0%-133.5%) en vez de subejecutarlo (72.5%-86.1% ayer).** El gasto total sube +41.2% ($50.60→$71.45) y, a diferencia de los días recientes donde más gasto no se traducía en más leads, hoy sí: leads **+140%** (5→12), muy por encima del techo de meta (4-5/día).
2. **CPL blendeado cae a $5.95, entrando por primera vez en varias rutinas dentro (e incluso por debajo) de la meta $6-7** — mejora de -41.2% vs. ayer ($10.12). CTR también mejora levemente a 2.00% (vs. 1.93%), aunque sigue lejos de la meta 3-4%.
3. **SLV \| Odoo tiene su mejor CPL registrado en las últimas rutinas ($3.15, 3 leads)**, revirtiendo los dos días consecutivos en 0 leads documentados en la nota de ayer — confirma otra vez la alta volatilidad día a día de esta campaña pequeña, sin cambio de presupuesto ni targeting que lo explique.
4. **COL \| Odoo vuelve a generar 1 lead** (CPL $10.68) tras quedarse en 0 ayer, aunque sigue siendo el ad set con peor CPL de la cuenta hoy.
5. **GT \| Odoo mantiene el liderazgo de la cuenta** (8 de 12 leads, 71.8% del gasto) y por primera vez en varias rutinas cae **dentro** de la meta de CPL ($6.42 vs. techo $6-7), mejorando desde $7.75 de ayer.
6. **`ads_insights_anomaly_signal` continúa señalando fatiga de creativo en el mismo ad set, GT \| Odoo (`120257650564020211`)** — misma alerta que la rutina anterior (score ~0.32/1), sin cambios; sigue siendo la campaña con más gasto y más leads de la cuenta, por lo que la rotación de creativo sigue siendo prioritaria pese a la mejora de hoy.
7. **`ads_get_errors` devolvió lista limpia (`[]`)** — no hay bloqueo técnico de entrega ni de publicación; ninguna de las 3 campañas activas tiene impedimentos de delivery.
8. **`ads_account_get_activity_logs` no registró ninguna entrada en el rango del día** — ni cambios manuales ni cobro automático de Meta visible en esta ventana, continuando el patrón de rutinas recientes sobre el timing de facturación (pregunta abierta, sin resolver).
9. **Impresiones y clicks suben en línea con el gasto** (+28.8% y +33.1% respectivamente), pero los leads suben proporcionalmente mucho más (+140%) — a diferencia del patrón del día anterior, hoy la mejora parece venir de una mejor tasa de conversión, no solo de más tráfico.
10. **Duodécimo día completo con PY pausada**, 28º día para GT/PY \| Beco, 36º día para SLV \| Beco y para el evento "Cotiza en segundos" — cero actividad, cero gasto, sin cambios de status en ninguna de las ~30 campañas/ad sets históricos pausados confirmados.
11. No se realizó investigación externa de competencia ni de tendencias de mercado en esta rutina — fue una rutina de solo lectura/análisis sobre la cuenta de Meta Ads vía MCP.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno a nivel de campañas. El único ajuste fue técnico de repositorio: el checkout local tenía `HEAD` separado con un commit (`da59c0c`, reporte del 26-dic) que el fetch cacheado al inicio mostraba como no pusheado; se hizo `git checkout main`, un cherry-pick preventivo de ese commit para no perder trabajo, y tras un `git fetch` que reveló que ya estaba en `origin/main`, se corrigió con `git reset --hard origin/main` para evitar duplicarlo. Sin pérdida ni cambio de contenido.

**Meta Ads:** ninguno — rutina de solo lectura/análisis (`ads_get_ad_accounts`, `ads_get_ad_entities` a nivel cuenta y ad set con `date_preset=today`/`yesterday`, `ads_account_get_activity_logs`, `ads_insights_anomaly_signal`, `ads_get_errors`). No se modificó presupuesto, targeting, copy ni creativo de ninguna campaña — esta rutina es de documentación automática sin confirmación humana disponible, no de ejecución de cambios.

**Cambios manuales en Meta:** ninguno hoy — `ads_account_get_activity_logs` sobre el rango completo del día de cuenta (2026-12-27 06:00 – 2026-12-28 05:50 UTC) devolvió 0 entradas.

**Tests de copy/creativo:** ninguno iniciado hoy.

---

## 🔬 Investigación Realizada

- `ads_get_ad_accounts`: confirmó la cuenta activa y consultable `act_2530001557366648` ("GT \| Octopus Innovations") entre las 10 cuentas visibles para este usuario; el resto siguen cerradas, deshabilitadas o no habilitadas para MCP, sin cambios frente a rutinas anteriores.
- `ads_get_ad_entities` nivel `ad_account` (`date_preset=today` → 27-dic, casi final: $71.45, 10,051 impr., 201 clicks, CTR 2.00%, 12 leads, CPL $5.95) y (`date_preset=yesterday` → 26-dic, final: $50.60, 7,806 impr., 151 clicks, CTR 1.93%, 5 leads, CPL $10.12) — comparado contra [[Reports/2026-12-26 - Reporte Performance]] ya publicado, drift mínimo de cierre consistente con rutinas anteriores.
- `ads_get_ad_entities` nivel `adset` (`date_preset=today`, filtrando `effective_status=ACTIVE`), incluyendo `daily_budget` y `campaign_name`: confirmó el detalle por campaña de las 3 ad sets \| Odoo activos (SLV, GT, COL) y los 2 ad sets de evento sin gasto.
- `ads_account_get_activity_logs` (rango 2026-12-27 06:00 – 2026-12-28 05:50 UTC, día completo de cuenta): **0 entradas** — ni cambios manuales ni cobro automático en esta ventana.
- `ads_insights_anomaly_signal` sobre la cuenta completa: señaló fatiga de creativo en el mismo ad set GT \| Odoo (`120257650564020211`) que la rutina anterior, sin ad set nuevo marcado; recomienda rotar creativos cada 2-3 semanas, diversificar formatos y ampliar audiencia.
- `ads_get_errors` sobre la cuenta: `[]`, sin errores de entrega o publicación.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica | 2026-12-27 (hoy, casi final) | 2026-12-26 (ayer, final) | Variación |
|---|---|---|---|
| CPL (blendeado) | **$5.95** | $10.12 | 🟢 -41.2% (mejora, primera vez dentro/bajo la meta $6-7 en varias rutinas) |
| CTR (blendeado) | 2.00% | 1.93% | 🟢 +0.07pp (mejora leve, aún lejos de la meta 3-4%) |
| Leads totales | **12** | 5 | 🟢 +140% (muy por encima de la meta de 4-5/día) |
| Gasto total | $71.45 | $50.60 | 🔴 +41.2% (las 3 campañas sobregastan presupuesto, 114.0%-133.5%) |
| Impresiones | 10,051 | 7,806 | 🟢 +28.8% |
| Clicks | 201 | 151 | 🟢 +33.1% |
| % Presupuesto (3 campañas activas) | 114.0%-133.5% | 72.5%-86.1% | 🔴 Sobregasto, revierte la subejecución de ayer |
| Cambios manuales ejecutados | 0 | 0 | ⚪ Continúa sin incidentes manuales |
| Anomalías detectadas | 🟡 Fatiga de creativo en GT \| Odoo (`120257650564020211`) | 🟡 Misma alerta, mismo ad set | ⚪ Sin cambios en la señal |

**Mejor/peor ad set del día (por leads/CPL):** 🟢 SLV ($3.15 CPL, mejor de la cuenta hoy) es el mejor relativo; 🟡 COL es el más débil (1 lead, CPL $10.68, el único sobre el techo de meta hoy).

---

## 📋 Proximas Acciones

- [ ] **Confirmar al cierre formal del 2026-12-27 las cifras finales** (12 leads, $71.45, CPL $5.95) y generar `Reports/2026-12-27 - Reporte Performance.md` cuando cierre el día.
- [ ] **Revisar/rotar los creativos del ad set GT \| Odoo (`120257650564020211`)** por la señal de fatiga de creativo que se mantiene por segunda rutina consecutiva — sigue siendo la campaña con más gasto y más leads de la cuenta.
- [ ] Dar seguimiento a si el sobregasto de hoy (114.0%-133.5%) en las 3 campañas activas es puntual o el inicio de un patrón distinto a la subejecución documentada ayer — vigilar si se mantiene el ritmo de leads al mismo nivel de gasto.
- [ ] Investigar por qué SLV \| Odoo y COL \| Odoo son tan volátiles día a día (0 leads un día, 1-3 al siguiente) pese a gasto y CTR relativamente estables — sin causa técnica identificada hasta ahora.
- [ ] Verificar manualmente en Ads Manager la señal de fatiga de creativo del ad set del evento "Cotiza en segundos" (`120258033286610211`), mencionada como pregunta de seguimiento sugerida por la herramienta en esta rutina, y confirmar si aplica además de la de GT \| Odoo.
