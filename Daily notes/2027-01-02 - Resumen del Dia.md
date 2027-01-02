---
date: 2027-01-02
aliases: [resumen-2027-01-02]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2027-01-02

> [!warning] Nota sobre la fecha y los datos (mismo patrón horario de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:50 UTC del 02-ene-2027** (≈ 23:50 del 2027-01-01 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta todavía no cambiaba a 2027-01-02: `date_preset=today` resolvió a **2027-01-01** (casi final, faltan ~10 min de cierre) y `date_preset=yesterday` resolvió a **2026-12-31** (con drift de cierre leve, $47.99 vs. los $47.93 finales publicados en [[Reports/2026-12-31 - Reporte Performance]]). Por lo tanto los datos de "hoy" en esta nota corresponden al día de cuenta **2027-01-01** y la comparación usa como base **2026-12-31 final** (según el reporte ya publicado, no el pull con drift de `yesterday`). Se mantiene el nombre de archivo `2027-01-02` siguiendo el patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse, no el período cubierto).

---

## 🎯 Campañas Revisadas

**🔴 Cambio de régimen: el CPL blendeado rompe por primera vez en varios días la meta ($6-7) por arriba, y las 3 campañas activas superan su presupuesto diario por primera vez en todo el período registrado — sin ningún cambio manual ni entrada de activity log que lo explique.** `ads_account_get_activity_logs` para el rango 2027-01-01 06:00 – 2027-01-02 05:50 UTC (día completo de cuenta) devolvió **0 entradas**.

| Ad set (campaña) | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|
| 🟡 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.78 | **122.3%** (sobre presupuesto) | 1,664 | 36 | **2.16%** (mejor CTR individual tras COL) | 2 | $4.89 (mejor CPL del día; empeora desde $3.14 ayer pero sigue dentro de meta) |
| 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $56.60 | **125.8%** (mayor sobregasto, motor histórico) | 11,325 | 201 | 1.77% | 6 | **$9.43** (peor CPL del día; rompe la meta por arriba, sube desde $6.84 ayer) |
| 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $9.10 | 113.8% (sobre presupuesto) | 1,052 | 33 | **3.14%** (mejor CTR del día) | 2 | $4.55 (mejora fuerte desde $7.47 ayer; segundo día consecutivo con leads tras romper su racha en cero) |
| ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (17º día completo pausada) |
| ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (33º día) |
| ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (33º día) |
| ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (41º día consecutivo) |
| ⚪ Evento: Cotiza en segundos... (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (41º día consecutivo sin gasto) |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Blendeado cuenta completa (casi final, verificado contra la suma de las 3 ad sets activas — coincide exacto: $9.78+$56.60+$9.10=$75.48 vs $75.48 reportado a nivel cuenta; 2+6+2=10 leads, coincide exacto):** Gasto **$75.48**, Impresiones 14,041, Clicks 270, CTR **1.92%**, Leads **10**, CPL blendeado **$7.55**.

**Resto de la cuenta — todo PAUSED**, sin novedad.

---

## 📊 Análisis e Insights

1. **🔴 El CPL blendeado rompe la meta ($6-7) por arriba por primera vez en el período registrado: $7.55 hoy vs. $5.99 ayer final (+26.0%).** Los tres días anteriores habían mostrado el CPL dentro o por debajo de la meta; hoy se revierte con el mayor salto relativo observado hasta ahora.
2. **🔴 Las 3 campañas activas superan su presupuesto diario por primera vez en todo el historial de estas rutinas** (SLV 122.3%, GT 125.8%, COL 113.8%) — contrasta fuertemente con los días previos, donde las 3 siempre gastaban por debajo del 100%. Esto, sumado al CPL peor, sugiere un cambio en la dinámica de subasta (mayor competencia o menor eficiencia de puja) más que un ajuste manual.
3. **Gasto, impresiones, clicks y leads suben todos simultáneamente y de forma marcada** (+57.5%, +62.5%, +67.7% y +25.0% respectivamente vs. ayer final) — a diferencia de días anteriores donde las métricas se movían en direcciones opuestas o de forma más moderada, hoy todo el volumen crece a la vez, pero el gasto crece mucho más rápido que los leads, lo que explica el deterioro del CPL pese al aumento de leads.
4. **🔴 GT \| Odoo, el motor histórico de la cuenta, es el principal responsable del deterioro**: su CPL sube de $6.84 (ayer, ya en la parte alta de la meta) a $9.43 hoy (+37.9%), saliéndose de la meta por primera vez en el período, y es además el mayor sobregasto en términos absolutos ($11.60 por encima de su presupuesto de $45).
5. **🟢 COL \| Odoo es la excepción positiva**: segundo día consecutivo con leads (tras 2 días en cero antes de ayer), con el mejor CTR del día (3.14%) y un CPL que mejora fuertemente (-39.1%, de $7.47 a $4.55) — posible señal de que la recuperación iniciada ayer se consolida.
6. **SLV \| Odoo pierde su racha de "mejor CPL de la cuenta" frente a COL hoy** (aunque sigue siendo competitivo, $4.89), y su CPL empeora un 55.7% vs. ayer ($3.14→$4.89) pese a mantenerse dentro de meta — el único de los 3 ad sets activos cuyo deterioro de CPL no lo saca de la meta individual.
7. **CTR blendeado mejora levemente (1.86%→1.92%, +0.06pp)**, rompiendo tres días consecutivos de contracción, pero sigue lejos de la meta de 3-4%.
8. **`ads_insights_anomaly_signal` sigue señalando fatiga de creativo en los mismos dos ad sets de siempre, GT \| Odoo (`120257650564020211`) y SLV \| Odoo (`120257650592100211`)**, sin ad set nuevo marcado (no cubre a COL) — la señal persiste sin rotación de creativo hasta ahora, y GT, el ad set con mayor deterioro hoy, sigue siendo uno de los dos señalados, reforzando la sospecha de que la fatiga de creativo contribuye al alza de CPL.
9. **`ads_get_errors` devolvió lista limpia (`[]`)** — no hay bloqueo técnico de entrega ni de publicación en ninguna de las 3 campañas activas; el sobregasto y el deterioro de CPL no están asociados a ningún error técnico.
10. **`ads_account_get_activity_logs` no registró ninguna entrada en el rango del día** — ni cambios manuales ni cobro automático de Meta visible en esta ventana. El sobregasto de presupuesto en las 3 campañas activas y el salto de CPL ocurrieron **sin ningún cambio de configuración conocido**, lo cual es la señal más llamativa del día: apunta a una dinámica de subasta (mayor competencia, CPMs más altos) más que a una acción del equipo.
11. **Decimoséptimo día completo con PY pausada**, 33º día para GT/PY \| Beco, 41º día para SLV \| Beco y para el evento "Cotiza en segundos" — cero actividad, cero gasto, sin cambios de status en ninguna de las ~30 campañas/ad sets históricos pausados confirmados (consistente con las 0 entradas del activity log).
12. No se realizó investigación externa de competencia ni de tendencias de mercado en esta rutina — fue una rutina de solo lectura/análisis sobre la cuenta de Meta Ads vía MCP.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno a nivel de campañas. Se requirió una corrección de repositorio al iniciar: `HEAD` estaba separado (detached, en el commit "Add Daily Performance Report - 2026-12-31") y la rama local `main` estaba un commit detrás. Se verificó con `git fetch` que `origin/main` coincidía con `HEAD`, se confirmó que era un fast-forward seguro (`main` es ancestro de `HEAD`), se actualizó `main` a ese commit con `git branch -f` y se hizo `git checkout main` — mismo tipo de corrección documentada en rutinas anteriores.

**Meta Ads:** ninguno — rutina de solo lectura/análisis (`ads_get_ad_entities` a nivel cuenta y ad set con `date_preset=today`/`yesterday`, `ads_account_get_activity_logs`, `ads_insights_anomaly_signal`, `ads_get_errors`). No se modificó presupuesto, targeting, copy ni creativo de ninguna campaña — esta rutina es de documentación automática sin confirmación humana disponible, no de ejecución de cambios. Dado el salto de CPL y el sobregasto de presupuesto sin causa conocida, **se recomienda revisión manual prioritaria** (ver Próximas Acciones), pero no se ejecutó ningún ajuste aquí.

**Cambios manuales en Meta:** ninguno hoy — `ads_account_get_activity_logs` sobre el rango completo del día de cuenta (2027-01-01 06:00 – 2027-01-02 05:50 UTC) devolvió 0 entradas.

**Tests de copy/creativo:** ninguno iniciado hoy.

---

## 🔬 Investigación Realizada

- `ads_get_ad_entities` nivel `ad_account` (`date_preset=today` → 01-ene, casi final: $75.48, 14,041 impr., 270 clicks, CTR 1.92%, 10 leads, CPL $7.55) y (`date_preset=yesterday` → 31-dic, con drift de cierre leve: $47.99, 8,658 impr., 161 clicks, CTR 1.86%, 8 leads, CPL $6.00) — comparado contra [[Reports/2026-12-31 - Reporte Performance]] ya publicado y usado como base de comparación ($47.93/8,641/161/8/$5.99), drift mínimo de cierre consistente con rutinas anteriores.
- `ads_get_ad_entities` nivel `adset` (`date_preset=today`, filtrando `effective_status=ACTIVE`), incluyendo `daily_budget` y `campaign_name`: confirmó el detalle por campaña de las 3 ad sets \| Odoo activos (SLV, GT, COL), todos por encima del 100% de su presupuesto diario, y los 2 ad sets de evento sin gasto.
- `ads_account_get_activity_logs` (rango 2027-01-01 06:00 – 2027-01-02 05:50 UTC, día completo de cuenta): **0 entradas** — ni cambios manuales ni cobro automático en esta ventana, pese al sobregasto observado.
- `ads_insights_anomaly_signal` sobre la cuenta completa: señaló fatiga de creativo en los mismos dos ad sets que rutinas anteriores, GT \| Odoo (`120257650564020211`) y SLV \| Odoo (`120257650592100211`), sin ad set nuevo marcado; recomienda rotar creativos cada 2-3 semanas, diversificar formatos y ampliar audiencia.
- `ads_get_errors` sobre la cuenta: `[]`, sin errores de entrega o publicación.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica | 2027-01-01 (hoy, casi final) | 2026-12-31 (ayer, final) | Variación |
|---|---|---|---|
| CPL (blendeado) | **$7.55** | $5.99 | 🔴 +26.0% (rompe la meta $6-7 por arriba por primera vez en el período) |
| CTR (blendeado) | 1.92% | 1.86% | 🟢 +0.06pp (mejora, pero sigue lejos de la meta 3-4%) |
| Leads totales | **10** | 8 | 🟢 +25.0% (muy por encima de la meta 4-5/día) |
| Gasto total | $75.48 | $47.93 | 🔴 +57.5% (el gasto sube mucho más rápido que los leads) |
| Impresiones | 14,041 | 8,641 | 🔴 +62.5% |
| Clicks | 270 | 161 | 🔴 +67.7% |
| % Presupuesto (3 campañas activas) | **113.8%-125.8%** | 76.0%-93.4% | 🔴 Primera vez que las 3 campañas superan el 100% de su presupuesto diario |
| Cambios manuales ejecutados | 0 | 0 | ⚪ Continúa sin incidentes manuales |
| Anomalías detectadas | 🟡 Fatiga de creativo en GT \| Odoo y SLV \| Odoo | 🟡 Misma alerta, mismos 2 ad sets | ⚪ Sin cambios en la señal (no cubre el sobregasto ni el salto de CPL) |

**Mejor/peor ad set del día (por leads/CPL):** 🟢 COL ($4.55 CPL, mejor mejora relativa, 2 leads, mejor CTR) es el mejor relativo hoy; 🔴 GT \| Odoo es el más débil (CPL +37.9%, sale de la meta, mayor sobregasto absoluto).

---

## 📋 Proximas Acciones

- [ ] **Revisar con prioridad por qué las 3 campañas activas superaron su presupuesto diario hoy** (SLV 122.3%, GT 125.8%, COL 113.8%) sin ningún cambio manual registrado — confirmar si es un patrón de subasta más competitiva o requiere ajuste de presupuesto/puja.
- [ ] **Investigar a fondo el deterioro de GT \| Odoo** (CPL $6.84→$9.43, +37.9%, sale de la meta por primera vez) — priorizar la rotación de creativo señalada por `ads_insights_anomaly_signal`, dado que este ad set sigue marcado por fatiga.
- [ ] **Confirmar al cierre formal del 2027-01-01 las cifras finales** (10 leads, $75.48, CPL $7.55) y generar `Reports/2027-01-01 - Reporte Performance.md` cuando cierre el día.
- [ ] **Dar seguimiento a si la mejora de COL \| Odoo (`120257649525660211`) se consolida** — segundo día consecutivo con leads y mejor CTR del día; confirmar mañana si la tendencia se mantiene.
- [ ] **Rotar con prioridad los creativos de GT \| Odoo y SLV \| Odoo**, señal de fatiga de creativo que se mantiene por varias rutinas consecutivas en ambos ad sets y que coincide con el ad set de peor desempeño hoy.
- [ ] Verificar manualmente en Ads Manager la señal de fatiga de creativo del ad set del evento "Cotiza en segundos" (`120258033286610211`), mencionada como pregunta de seguimiento sugerida por la herramienta en rutinas anteriores.

---

## 🔗 Enlaces

- [[Reports/2026-12-31 - Reporte Performance]] (día anterior, final)
- Tags: #daily-note #summary #meta-ads #octopus
