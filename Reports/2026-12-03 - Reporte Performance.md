---
date: 2026-12-03
report-type: Daily
period: 2026-12-03
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-03

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-03 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-04, datos finales (`date_preset=yesterday`, ya resuelto como día cerrado)

### 🎯 Métricas Clave (blendeado, 4 campañas con gasto + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$11.30** | $6-7 | 🔴 Muy por encima de la meta (+61.4% sobre el techo), el peor CPL del período documentado; +107.7% vs. ayer ($5.44) |
| CTR | 1.97% | 3-4% | 🔴 Bajo meta, +0.13pp vs. ayer |
| Leads Totales | 1 | 4-5/día | 🔴 Muy por debajo de meta, -83.3% vs. ayer (6) |
| Gasto Total | $11.30 | — | 🔴 -65.4% vs. ayer ($32.65), consistente con operar bajo el tope de $3/día por campaña |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 1,521 | — | 🔴 -69.9% vs. ayer (5,055) |
| Clicks | 30 | — | 🔴 -67.7% vs. ayer (93) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🔴 **No hubo atribución tardía — el colapso de leads se confirma al cierre:** la nota preliminar [[Daily notes/2026-12-04 - Resumen del Dia]] (generada ~9 minutos antes del cierre del día) ya advertía que **PY, SLV y GT | Odoo** no mostraban leads confirmados y dejaba abierta la posibilidad de que la atribución pendiente de cierre de día lo corrigiera. Al cierre formal, el dato no cambia: esas tres campañas terminan el día en **cero leads**, y el único lead de la cuenta sigue siendo el de **COL | Odoo**. El gasto y las impresiones finales ($11.30 / 1,521) son prácticamente idénticos al preliminar ($11.28 / 1,516), sin drift relevante.
>
> 🔔 **Segundo día consecutivo sin actividad manual del equipo** (`ads_account_get_activity_logs`, rango 2026-12-03 06:00–2026-12-04 06:00 UTC: 0 entradas) — los recortes de presupuesto a $3.00/día en las 4 campañas \| Odoo, aplicados el 2026-12-02 por Sebas Tenjo, siguen vigentes sin ajuste, y hoy es el día en que su efecto negativo se hace más visible.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Gasto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $3.06 | 216 | 11 | 5.09% | 1 | **$3.06** |
| — | 🔴 PY \| Odoo \| CP \| Servicios | ACTIVE | $2.36 | 426 | 8 | 1.88% | 0 | — (sin leads) |
| — | 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $2.90 | 424 | 7 | 1.65% | 0 | — (sin leads, 2º día consecutivo) |
| — | 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $2.98 | 455 | 4 | 0.88% | 0 | — (sin leads, 2º día consecutivo) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (9º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (9º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (~25 días sin actividad) |

**Resto de la cuenta:** ~17 campañas PAUSED sin gasto ni actividad (COL | Beco, COL | Odoo versión de prueba anterior, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales). Sin cambios vs. días anteriores.

---

## 💡 Insights Clave y Análisis

1. **El colapso de leads se confirma al cierre, sin atribución tardía:** las tres campañas que cerraban el preliminar en cero (PY, SLV, GT | Odoo) terminan el día oficial en cero leads. El CPL blendeado cierra en **$11.30**, el peor del período documentado, muy por encima del techo de meta ($6-7) y +107.7% respecto al $5.44 (final) del 02-dic.
2. **Es el segundo día consecutivo bajo el recorte de presupuesto del 02-dic, y el primero en mostrar con claridad su costo real:** el 02-dic (día del recorte) el CPL blendeado aún cerró en $5.44 (dentro de meta) por el gasto residual a presupuesto previo antes del cambio a media mañana; hoy, con el día completo ya bajo el tope de $3/día por campaña, el resultado es un CPL **más del doble** de la meta superior.
3. **SLV | Odoo, la campaña más eficiente del período (CPL $1.68 el 02-dic), encadena su 2º día consecutivo en cero leads** — señal cada vez más fuerte de que $3/día ya no sostiene el volumen de conversión que la hacía destacar, y no solo ruido de atribución como se esperaba en la nota preliminar.
4. **GT | Odoo, que fue la campaña líder en volumen antes del recorte (6 leads, CPL $5.73 el 01-dic), encadena su 2º día consecutivo sin ningún lead** tras el recorte de presupuesto del -90% ($30→$3/día) aplicado el 02-dic — el recorte más agresivo de los cuatro sigue sin mostrar ninguna señal de recuperación.
5. **COL | Odoo es el único punto positivo del día y de la cuenta:** segundo lead consecutivo tras romper su racha negativa, con el mejor CTR de toda la cuenta (5.09%, muy por encima del resto) y el menor CPL ($3.06, dentro de meta).
6. **El gasto total cae -65.4% vs. ayer ($11.30 vs. $32.65)**, consistente con operar el día completo bajo el tope de $3/día en las 4 campañas \| Odoo (~$12.00 teórico vs. $11.30 real) — no hay evidencia de gasto fuera de lo esperado.
7. **El CTR blendeado mejora levemente a 1.97%** (vs. 1.84% final de ayer), la lectura más alta del período reciente, impulsada casi en su totalidad por el 5.09% de COL | Odoo — el resto de campañas \| Odoo sigue entre 0.88% y 1.88%, lejos de la meta (3-4%).
8. **Segundo día consecutivo sin ninguna actividad manual del equipo** (`ads_account_get_activity_logs`: 0 entradas) — los recortes de presupuesto siguen vigentes sin ajuste desde el 02-dic, y el equipo aún no ha reaccionado al impacto negativo que hoy se confirma con mayor claridad.
9. **No se detectó ninguna anomalía ni error técnico que explique el colapso de leads:** `ads_insights_anomaly_signal` no encontró anomalías (solapamiento de subasta, fatiga de creativo, audiencia estrecha) y `ads_get_errors` no devolvió errores de entrega/publicación sobre la cuenta — la caída es enteramente explicable por el presupuesto reducido de $3/día, no por un problema técnico o de calidad de entrega.
10. **Se cumple el plazo de seguimiento propuesto en [[Reports/2026-12-02 - Reporte Performance]]** ("dar seguimiento 2-3 días más antes de evaluar si el ahorro de gasto compensa la caída de volumen") — con 2 días de datos ya disponibles, el resultado es claramente negativo para 3 de las 4 campañas \| Odoo (PY, SLV, GT), y positivo solo para COL.
11. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, SLV desde el 25-nov, 9º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad: "Cotiza en segundos" 9º día consecutivo en $0.00, "El futuro de la gestión de nómina" ~25 días sin reportar métricas.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Revisar urgentemente el recorte de presupuesto a $3/día en las 4 campañas \| Odoo con Sebas Tenjo** — 2 días consecutivos de resultados muy por debajo de meta (CPL $11.30, 1 solo lead en toda la cuenta) indican que el recorte, especialmente el de **GT \| Odoo** (-90%) y el de **SLV \| Odoo** (antes la campaña más eficiente), fue demasiado agresivo.
- [ ] Confirmar si se revertirá parcialmente el presupuesto de **SLV** y **GT \| Odoo**, ambas en cero leads por 2 días consecutivos, antes de que el gasto acumulado sin retorno siga creciendo.

### Corto plazo
- [ ] Mantener (o considerar aumentar ligeramente) el presupuesto de **COL \| Odoo** — único punto positivo de la cuenta, con el mejor CTR (5.09%) y CPL ($3.06) dentro de meta.
- [ ] Evaluar pausar temporalmente **PY \| Odoo** si no genera ningún lead un día más, replicando el criterio ya usado con GT | Beco y PY | Beco el 02-dic.
- [ ] Documentar la decisión final sobre los recortes de presupuesto en el próximo reporte, una vez el equipo responda.

### Mediano plazo
- [ ] Seguir trabajando el CTR general de la cuenta (1.97% vs. meta 3-4%) con pruebas A/B de creativo, priorizando CTR antes de CPL según los principios del proyecto.
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las ~17 campañas históricas pausadas.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, ya resuelto como 2026-12-03 — día completo y cerrado en la zona horaria de la cuenta, America/Guatemala) sobre `act_2530001557366648`.
- Se confirma el dato preliminar de [[Daily notes/2026-12-04 - Resumen del Dia]] (gasto $11.28, 1,516 impresiones, 30 clicks, 1 lead confirmado) con drift mínimo hacia el cierre final (gasto $11.30, 1,521 impresiones, 30 clicks, 1 lead) — **sin atribución tardía** en PY, SLV o GT | Odoo, que cierran en cero leads tal como el preliminar advertía como riesgo.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Se verificó `ads_account_get_activity_logs` (rango 2026-12-03 06:00 – 2026-12-04 06:00 UTC): **0 entradas**, segundo día consecutivo sin cambios manuales desde la intervención del 02-dic. `ads_insights_anomaly_signal` y `ads_get_errors` tampoco encontraron anomalías ni errores de entrega sobre la cuenta.
- **Nota sobre la nota diaria preliminar de este día:** siguiendo la convención ya establecida en rutinas anteriores, la nota diaria preliminar de este período se publicó como [[Daily notes/2026-12-04 - Resumen del Dia]] (nombrada con la fecha de ejecución de esa rutina, no con la fecha del día que describe, por el desfase horario de la zona de la cuenta frente a UTC). Para evitar duplicar esa nota bajo un segundo nombre para el mismo día, esta rutina no crea un archivo adicional en `Daily notes/` y en su lugar enlaza directamente a la nota ya existente.
- Higiene de repositorio: al iniciar esta rutina, `HEAD` estaba nuevamente **detached** (tercera vez en el período), con contenido local idéntico a `origin/main` (ambos en `0e03ff2`). Se corrigió con `git checkout main` + `git pull --ff-only origin main` — fast-forward limpio, sin conflictos ni pérdida de trabajo.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-04 - Resumen del Dia]] — nota preliminar de este día (publicada la noche del 2026-12-03/04, casi al cierre), ahora confirmada con los datos finales de este reporte.
- [[Reports/2026-12-02 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-03
**Próxima revisión:** 2026-12-05

Tags: #daily-note #performance #meta-ads #octopus
