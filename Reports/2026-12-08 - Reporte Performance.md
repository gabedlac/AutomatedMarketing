---
date: 2026-12-08
report-type: Daily
period: 2026-12-08
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-08

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-08 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-09, datos finales (`date_preset=yesterday`, ejecutado a las ~13:06 UTC — ya resuelto como día cerrado)

### 🎯 Métricas Clave (blendeado, 4 campañas con gasto + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$4.30** | $6-7 | 🟢 Mejor que el techo de meta, -25.6% vs. ayer ($5.78) — segundo mejor CPL del período documentado desde el recorte del 02-dic, solo detrás del $1.98 del 04-dic |
| CTR | 2.62% | 3-4% | 🔴 Bajo meta, pero +1.44pp vs. ayer (1.18%) — el mejor CTR del período documentado desde el recorte del 02-dic, supera el 2.44% preliminar de esta misma nota y el 2.18% del 04-dic |
| Leads Totales | 3 | 4-5/día | 🟡 Bajo meta, pero el mejor dato desde el 06-dic (2 leads), +50% vs. ayer |
| Gasto Total | $12.91 | — | 🟡 +11.8% vs. ayer ($11.55) — tercer día con sobregasto leve sobre el tope teórico de $12.00/día (4 campañas × $3/día), +7.6% sobre el tope, mucho menor que el +30.9% del 06-dic |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 2,099 | — | 🟢 +23.6% vs. ayer (1,698) |
| Clicks | 55 | — | 🟢 +175.0% vs. ayer (20) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **Sin atribución tardía — el cierre confirma el dato preliminar con drift mínimo:** la nota preliminar [[Daily notes/2026-12-09 - Resumen del Dia]] (generada ~9 minutos antes del cierre del día) ya reportaba 3 leads confirmados (CPL $4.21) y la misma mejora de CPL y CTR. Al cierre formal, los 3 leads se mantienen exactamente iguales (1 en GT, 1 en COL, 1 en PY, 0 en SLV) — no hubo atribución tardía adicional en ninguna campaña. El gasto, las impresiones y los clicks finales ($12.91 / 2,099 / 55) muestran un drift al alza respecto al preliminar ($12.62 / 2,052 / 50, +2.3% / +2.3% / +10.0%), consistente con el patrón de drift habitual de minutos finales del día.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Gasto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $2.72 | 470 | 15 | 3.19% | 1 | **$2.72** |
| 2 | 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $3.10 | 368 | 8 | 2.17% | 1 | **$3.10** |
| 3 | 🟢 PY \| Odoo \| CP \| Servicios | ACTIVE | $4.02 | 706 | 18 | 2.55% | 1 | **$4.02** |
| — | 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $3.07 | 555 | 14 | 2.52% | 0 | — (4º día consecutivo sin leads) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (7º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (7º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (14º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (14º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (~30 días sin actividad) |

**Resto de la cuenta:** 17 campañas PAUSED sin gasto ni actividad, confirmadas vía `ads_get_ad_entities` filtrando `effective_status=PAUSED` (COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales). Sin cambios vs. días anteriores (confirmado por `ads_account_get_activity_logs`: 0 entradas).

---

## 💡 Insights Clave y Análisis

1. **Mejora conjunta de CPL y CTR confirmada en cierre formal — el mejor CTR del período desde el recorte del 02-dic:** el CPL blendeado baja a **$4.30** (-25.6% vs. los $5.78 finales de ayer), el segundo mejor del período documentado (solo detrás del $1.98 del 2026-12-04), con **3 leads** (+50% vs. los 2 de ayer) y un CTR de **2.62%** (+1.44pp vs. 1.18%), el mejor dato desde el recorte del 02-dic — supera el 2.44% preliminar de esta misma nota y el 2.18% del 04-dic. A diferencia del 08-dic anterior (donde el CPL mejoraba pese a un CTR en caída), hoy la mejora de CPL viene acompañada de una mejora real de eficiencia por impresión, segundo día consecutivo con esa combinación.
2. **El gasto supera levemente el tope teórico de $12/día por tercera vez desde el recorte del 02-dic:** cierra en $12.91 (+7.6% sobre el tope de 4 campañas × $3/día), por debajo del +30.9% del 06-dic pero por encima del +5.2% preliminar de hoy mismo. Ningún cambio manual de presupuesto lo explica (`ads_account_get_activity_logs` sin entradas; los 4 ad sets confirman `daily_budget=$3` sin modificar).
3. **GT \| Odoo rompe su racha de 2 días consecutivos en cero leads**, con 1 lead a **$2.72 de CPL** y el mejor CTR individual del día (3.19%) — mejor CPL de la cuenta hoy, señal positiva tras haber revertido el lead del 05-dic.
4. **COL \| Odoo logra su 2º día consecutivo con al menos 1 lead** (1 el 07-dic, 1 hoy, CPL $3.10) — rompe el patrón de recuperaciones alternas de un solo día que se venía observando desde el recorte del 02-dic, aunque todavía es pronto para llamarlo una racha sostenida.
5. **PY \| Odoo encadena su 3er día consecutivo con al menos 1 lead** (2 el 06-dic, 1 el 07-dic, 1 hoy, CPL $4.02) — la racha más larga documentada en el período desde el recorte del 02-dic, con el CPL individual más alto de las 3 campañas con lead hoy pero aún dentro de rango razonable.
6. **SLV \| Odoo encadena su 4º día consecutivo en cero leads** tras su única recuperación del período (04-dic) — sigue siendo la campaña más rezagada entre las 4 \| Odoo, a pesar de un CTR (2.52%) superior al de COL.
7. **3 leads totales en la cuenta, el mejor dato desde el 06-dic (2 leads) pero todavía por debajo de los picos de 6 leads registrados el 02-dic y el 04-dic** — mejora de volumen moderada, no una vuelta a los niveles altos previos al recorte.
8. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) a nivel cuenta y **`ads_get_errors` no devolvió errores** de entrega o publicación. La señal puntual de fatiga de creativo (score 0.32) marcada en la nota preliminar sobre el ad set del evento "Cotiza en segundos" (14 días consecutivos en $0.00 de gasto) sigue sin una causa técnica identificada — pendiente de verificar en Ads Manager.
9. **Octavo día consecutivo sin ninguna acción manual del equipo** (`ads_account_get_activity_logs`, rango 2026-12-08 06:00–2026-12-09 06:00 UTC: 0 entradas) — los recortes de presupuesto a $3.00/día en las 4 campañas \| Odoo, aplicados el 2026-12-02 por Sebas Tenjo, siguen vigentes sin ajuste. Con dos días consecutivos de mejora conjunta en CPL y CTR, se mantiene la recomendación pendiente —desde el reporte del 2026-12-03— de revisar el recorte con Sebas Tenjo, aunque la urgencia inmediata se reduce.
10. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 7º día; SLV desde el 25-nov, 14º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad: "Cotiza en segundos" 14º día consecutivo en $0.00, "El futuro de la gestión de nómina" ~30 días sin reportar métricas.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Escalar con Sebas Tenjo la revisión del presupuesto de $3/día** en las 4 campañas \| Odoo — con dos días consecutivos de mejora en CPL y CTR, es un buen momento para decidir si el recorte del 02-dic se mantiene, se ajusta o se revierte parcialmente; la recomendación lleva pendiente desde [[Reports/2026-12-03 - Reporte Performance]] sin respuesta registrada, ya ocho días consecutivos sin ajuste.
- [ ] Verificar en Ads Manager la señal de fatiga de creativo (score 0.32) marcada en el ad set del evento **"Cotiza en segundos"**, que lleva 14 días consecutivos en $0.00 de gasto — confirmar si el score refleja actividad orgánica o un remanente de un período anterior con gasto.

### Corto plazo
- [ ] Dar seguimiento a si la racha de 3 días consecutivos con leads de **PY \| Odoo** se sostiene un cuarto día o se corta.
- [ ] Confirmar si **COL \| Odoo** sostiene su 2º día consecutivo con leads un tercer día, o si vuelve al patrón de recuperaciones de un solo día.
- [ ] Confirmar si **GT \| Odoo** sostiene el lead recuperado hoy o vuelve a caer a cero.
- [ ] Seguir de cerca **SLV \| Odoo** (4º día consecutivo en cero) — es la única de las 4 \| Odoo sin ninguna señal de recuperación desde el 04-dic.
- [ ] Vigilar si el gasto vuelve a superar el tope teórico de $12/día un cuarto día distinto, o si se normaliza.

### Mediano plazo
- [ ] Seguir trabajando el CTR general de la cuenta (2.62% vs. meta 3-4%, aunque es el mejor dato del período) con pruebas A/B de creativo, priorizando CTR antes de CPL según los principios del proyecto.
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 17 campañas históricas pausadas.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, ejecutado a las ~13:06 UTC del 2026-12-09 — ya resuelto correctamente como 2026-12-08, día completo y cerrado en la zona horaria de la cuenta, America/Guatemala) sobre `act_2530001557366648`.
- Se confirma el dato preliminar de [[Daily notes/2026-12-09 - Resumen del Dia]] (gasto $12.62, 2,052 impresiones, 50 clicks, 3 leads confirmados, CPL $4.21) con drift hacia el cierre final (gasto $12.91, 2,099 impresiones, 55 clicks, 3 leads, CPL $4.30) — **sin atribución tardía** en ninguna campaña; los 3 leads (1 GT, 1 COL, 1 PY, 0 SLV) son idénticos al preliminar.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Se verificó `ads_account_get_activity_logs` (rango 2026-12-08 06:00 – 2026-12-09 06:00 UTC): **0 entradas**, octavo día consecutivo sin cambios manuales desde la intervención del 02-dic. `ads_insights_anomaly_signal` tampoco encontró anomalías sobre la cuenta, y `ads_get_errors` no devolvió errores de entrega o publicación.
- **Nota sobre la nota diaria de este día:** siguiendo la convención ya establecida en rutinas anteriores (ver [[Reports/2026-12-07 - Reporte Performance]], sección de notas), la nota diaria preliminar que describe los datos de este período (2026-12-08) se publicó como [[Daily notes/2026-12-09 - Resumen del Dia]] (nombrada con la fecha de ejecución de esa rutina, no con la fecha del día que describe, por el desfase horario de la zona de la cuenta frente a UTC en esa corrida). Esta rutina **no crea un segundo archivo de "Daily notes"** para este período: la nota diaria correspondiente ya existe, y el archivo `Daily notes/2026-12-08 - Resumen del Dia.md` (que coincide por calendario con la fecha de este reporte) documenta en realidad el período 2026-12-07, no este; el enlace correcto a la nota preliminar de 2026-12-08 es [[Daily notes/2026-12-09 - Resumen del Dia]].
- Higiene de repositorio: al iniciar esta rutina, `HEAD` estaba nuevamente **detached** (en el commit `b540ced` "Add Daily Summary - 2026-12-09", ya presente en `origin/main`, mientras la referencia local `main` estaba 1 commit por detrás). Se corrigió con `git checkout main` + `git merge --ff-only origin/main` — fast-forward limpio, sin conflictos ni pérdida de trabajo. Este problema intermitente ya se había documentado en los reportes anteriores; sigue reapareciendo de forma esporádica entre corridas y amerita revisar la configuración de la tarea programada.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-09 - Resumen del Dia]] — nota preliminar de este período (publicada casi al cierre, bajo el nombre de archivo 2026-12-09 por el desfase horario de esa corrida), ahora confirmada con los datos finales de este reporte.
- [[Reports/2026-12-07 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-08
**Próxima revisión:** 2026-12-10

Tags: #daily-note #performance #meta-ads #octopus
