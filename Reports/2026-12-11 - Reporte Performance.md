---
date: 2026-12-11
report-type: Daily
period: 2026-12-11
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-11

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-11 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-12, datos finales (`date_preset=yesterday`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — ya resuelto como día cerrado, bien después del cierre local 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 4 campañas con gasto + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$6.20** | $6-7 | 🟢 Dentro de meta — primer día dentro del rango objetivo desde el escalón de presupuesto del 02-dic, -50.2% vs. ayer ($12.46) |
| CTR | 1.95% | 3-4% | 🟡 Bajo meta, pero rompe la racha de 4 caídas consecutivas (2.60% → 1.78% → 1.42% → **1.95%**) |
| Leads Totales | 11 | 4-5/día | 🟢 Muy por encima de meta — el mejor día del período documentado desde el 09-dic, +120.0% vs. ayer (5) |
| Gasto Total | $68.16 | — | 🟡 +9.4% vs. ayer ($62.28) — 98.8% de utilización sobre el tope teórico de $69.00/día |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 10,744 | — | 🟢 +7.1% vs. ayer (10,035) |
| Clicks | 210 | — | 🟢 +47.9% vs. ayer (142) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **Sin atribución tardía — el cierre confirma el dato preliminar con drift mínimo:** la nota preliminar [[Daily notes/2026-12-12 - Resumen del Dia]] (generada ~10 minutos antes del cierre del día) ya reportaba 11 leads confirmados (CPL $6.09). Al cierre formal, los 11 leads se mantienen exactamente iguales — no hubo atribución tardía adicional en ninguna campaña. El gasto, las impresiones y los clicks finales ($68.16 / 10,744 / 210) muestran un drift al alza respecto al preliminar ($67.02 / 10,574 / 206, +1.7% / +1.6% / +1.9%), consistente con el patrón de drift habitual de minutos finales del día.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $6.84 | 568 | 15 | 2.64% | 2 | **$3.42** |
| 2 | 🟢 PY \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $9.32 | 1,653 | 33 | 2.00% | 2 | **$4.66** |
| 3 | 🟡 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 (sin cambio) | $42.99 | 7,171 | 132 | 1.84% | 6 | **$7.17** |
| 4 | 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $9.01 | 1,352 | 30 | 2.22% | 1 | **$9.01** |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | — | $0.00 | 0 | 0 | — | 0 | — (10º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | — | $0.00 | 0 | 0 | — | 0 | — (10º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov, Sebas Tenjo) | — | $0.00 | 0 | 0 | — | 0 | — (17º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a (17º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a (~33 días sin actividad) |

**Resto de la cuenta:** 17 campañas PAUSED sin gasto ni actividad, confirmadas vía `ads_get_ad_entities` filtrando `effective_status=PAUSED` (COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales). Sin cambios vs. días anteriores.

---

## 💡 Insights Clave y Análisis

1. **La cuenta se recupera con fuerza y por primera vez desde el escalón de presupuesto del 02-dic cierra el día dentro de la meta de CPL.** El CPL blendeado cae de $12.46 (final, 10-dic) a **$6.20 (-50.2%)**, dentro del rango meta ($6-7). Los leads suben de 5 a **11 (+120.0%)**, el mejor día del período documentado desde el 09-dic, muy por encima del rango meta (4-5/día). `ads_account_get_activity_logs` sobre el rango 2026-12-11 06:00 – 2026-12-12 06:00 UTC (día completo de la cuenta) devolvió **0 entradas** — ni siquiera el cargo automático de Meta que apareció en días anteriores; ningún cambio manual de presupuesto, targeting, copy o creativo por parte del equipo explica la mejora.
2. **El CTR blendeado rompe la racha de 4 caídas consecutivas:** 2.60% (07-dic) → 1.78% (09-dic) → 1.42% (10-dic) → **1.95% hoy** — primera mejora desde el recorte/escalón de presupuesto, aunque sigue por debajo de la meta (3-4%).
3. **Las 4 campañas \| Odoo generan leads simultáneamente**, revirtiendo exactamente el patrón del 10-dic (SLV y PY en cero). SLV vuelve a convertir (1 lead) y PY también (2 leads), tras haber caído a cero el día anterior.
4. **COL \| Odoo es la de mejor desempeño del día:** CPL $9.33 → $3.42 (-63.3%), mejor CTR de las 4 campañas (2.64%), leads suben de 1 a 2 — la única campaña que opera por debajo de su presupuesto diario (85.5% de $8).
5. **GT \| Odoo, la de mayor presupuesto, mejora pero sigue ligeramente por encima de la meta:** CPL $10.08 → $7.17 (-28.9%), leads suben de 4 a 6 (+50.0%). Sigue concentrando el 63.1% del gasto total de la cuenta ($42.99 de $68.16) — la campaña que más pesa en el blendeado.
6. **PY y SLV \| Odoo sobregastan levemente su presupuesto diario de $8** (116.5% y 112.6% respectivamente), por segundo y tercer día consecutivo — compatible con variación normal de subasta, pero a vigilar si se repite un cuarto día.
7. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) a nivel cuenta, y **`ads_get_errors` no devolvió errores** de entrega o publicación.
8. **El ad set del evento "Cotiza en segundos" sigue señalado con el mismo score de fatiga de creativo de rutinas anteriores (0.32, por encima del umbral de 0.25 de Ads Manager), con el dato fechado al 2026-12-10** según la propia herramienta — pendiente de confirmar en Ads Manager si sigue vigente, dado que el ad set lleva 17 días consecutivos en $0.00 de gasto.
9. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 10º día; SLV desde el 25-nov, 17º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia.
10. **Tercer día consecutivo sin ninguna acción manual del equipo** desde el escalón de presupuesto del 09-dic — la recuperación de hoy (tras 2 días de deterioro) tampoco tiene una decisión registrada de Sebas Tenjo; es compatible con que el deterioro previo fuera variación normal de subasta/aprendizaje de Advantage+, ya superada.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Confirmar con Sebas Tenjo si la recuperación de hoy (CPL dentro de meta, leads +120%) se sostiene un segundo día** antes de concluir que el deterioro del 09–10 dic fue variación normal de subasta/aprendizaje de Advantage+ ya superada, y decidir si se mantiene el presupuesto ampliado ($45 GT, $8 SLV/PY/COL).
- [ ] **Vigilar el sobregasto leve de PY y SLV \| Odoo** (116.5% y 112.6% de su presupuesto de $8/día) un segundo y tercer día consecutivo respectivamente — evaluar si amerita ajuste si se repite un cuarto día.

### Corto plazo
- [ ] Confirmar si **GT \| Odoo** sigue mejorando su CPL ($7.17, ya casi dentro de meta) — concentra casi dos tercios del gasto de la cuenta.
- [ ] Dar seguimiento a la mejora de CTR blendeado (1.95%, primera subida tras 4 caídas) para confirmar si continúa, se estabiliza, o revierte.
- [ ] Verificar en Ads Manager si la señal de fatiga de creativo del ad set del evento **"Cotiza en segundos"** (score 0.32, dato fechado al 10-dic) sigue vigente, dado que lleva 17 días consecutivos en $0.00 de gasto.

### Mediano plazo
- [ ] Seguir trabajando el CTR general de la cuenta (1.95% vs. meta 3-4%) con pruebas A/B de creativo, priorizando CTR antes de CPL según los principios del proyecto.
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 17 campañas históricas pausadas.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, ejecutado a las ~13:05 UTC del 2026-12-12 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-11 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala) sobre `act_2530001557366648`.
- Se confirma el dato preliminar de [[Daily notes/2026-12-12 - Resumen del Dia]] (gasto $67.02, 10,574 impresiones, 206 clicks, 11 leads confirmados, CPL $6.09) con drift hacia el cierre final (gasto $68.16, 10,744 impresiones, 210 clicks, 11 leads, CPL $6.20) — **sin atribución tardía** en ninguna campaña; los 11 leads son idénticos al preliminar.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Se verificó `ads_account_get_activity_logs` (rango 2026-12-11 06:00 – 2026-12-12 06:00 UTC): **0 entradas** — ningún cambio manual ni automático registrado en la cuenta. `ads_insights_anomaly_signal` no encontró anomalías sobre la cuenta, y `ads_get_errors` no devolvió errores de entrega o publicación.
- **Nota sobre la nota diaria de este período:** siguiendo la convención ya establecida en rutinas anteriores (ver [[Reports/2026-12-10 - Reporte Performance]], sección de notas), la nota diaria preliminar que describe los datos de este período (2026-12-11) ya se publicó como [[Daily notes/2026-12-12 - Resumen del Dia]] (nombrada con la fecha de ejecución de esa rutina, no con la fecha del período, por el desfase horario de la zona de la cuenta frente a UTC en esa corrida). Esta rutina **no crea un segundo archivo de "Daily notes" con nombre "2026-12-11"**: ese archivo ya existe en el repositorio y documenta en realidad el período 2026-12-10, no este — sobrescribirlo destruiría esa documentación. El enlace correcto a la nota preliminar de este período es [[Daily notes/2026-12-12 - Resumen del Dia]].
- Higiene de repositorio: al iniciar esta rutina, `HEAD` estaba detached en el commit `d752a0c` ("Add Daily Summary - 2026-12-12"), ya al día con `origin/main`. Se hizo `git checkout main` + `git merge --ff-only origin/main` para dejar la rama local apuntando a `main`; fast-forward limpio, sin pérdida de trabajo ni conflictos.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-12 - Resumen del Dia]] — nota preliminar de este período (publicada casi al cierre, bajo el nombre de archivo 2026-12-12 por el desfase horario de esa corrida), ahora confirmada con los datos finales de este reporte.
- [[Reports/2026-12-10 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-11
**Próxima revisión:** 2026-12-13

Tags: #daily-note #performance #meta-ads #octopus
