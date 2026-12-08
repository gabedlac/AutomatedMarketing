---
date: 2026-12-07
report-type: Daily
period: 2026-12-07
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-07

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-07 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-08, datos finales (`date_preset=yesterday`, ejecutado a las ~13:06 UTC — ya resuelto como día cerrado, sin el desajuste de zona horaria de rutinas anteriores)

### 🎯 Métricas Clave (blendeado, 4 campañas con gasto + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$5.78** | $6-7 | 🟢 Mejor que el techo de meta, -26.5% vs. ayer ($7.86) — segundo mejor CPL del período documentado, solo detrás del $5.15 del 05-dic |
| CTR | 1.18% | 3-4% | 🔴 Bajo meta, -0.81pp vs. ayer, el peor CTR del período documentado |
| Leads Totales | 2 | 4-5/día | 🔴 Bajo meta, sin cambio vs. ayer (plano) |
| Gasto Total | $11.55 | — | 🟢 -26.5% vs. ayer ($15.71) — vuelve a quedar bajo el tope teórico de $12.00/día (4 campañas × $3/día) tras el único día de sobregasto registrado (06-dic) |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 1,698 | — | 🔴 -11.1% vs. ayer (1,910) |
| Clicks | 20 | — | 🔴 -47.4% vs. ayer (38), igual al dato preliminar |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **Sin atribución tardía — el cierre confirma el dato preliminar casi exacto:** la nota preliminar [[Daily notes/2026-12-08 - Resumen del Dia]] (generada ~9 minutos antes del cierre del día) ya reportaba 2 leads confirmados (CPL $5.70) y la misma mejora de CPL. Al cierre formal, los 2 leads se mantienen exactamente iguales (0 en SLV, 1 en PY, 1 en COL, 0 en GT) — no hubo atribución tardía adicional en ninguna campaña. El gasto, las impresiones y los clicks finales ($11.55 / 1,698 / 20) muestran un drift ligero al alza respecto al preliminar ($11.39 / 1,667 / 20, +1.4% / +1.9% / sin cambio), consistente con el patrón de drift habitual de minutos finales del día.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Gasto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 PY \| Odoo \| CP \| Servicios | ACTIVE | $2.20 | 562 | 5 | 0.89% | 1 | **$2.20** |
| 2 | 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $3.41 | 273 | 4 | 1.47% | 1 | **$3.41** |
| — | 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $2.78 | 450 | 6 | 1.33% | 0 | — (3er día consecutivo sin leads) |
| — | 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $3.16 | 413 | 5 | 1.21% | 0 | — (2º día consecutivo sin leads) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (6º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (6º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (13º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (13º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (~29 días sin actividad) |

**Resto de la cuenta:** 17 campañas PAUSED sin gasto ni actividad, confirmadas vía `ads_get_ad_entities` filtrando `effective_status=PAUSED` (COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales). Sin cambios vs. días anteriores (confirmado por `ads_account_get_activity_logs`: 0 entradas).

---

## 💡 Insights Clave y Análisis

1. **Primera mejora de CPL confirmada en cierre formal, rompiendo la racha de deterioro de dos días:** el CPL blendeado baja a **$5.78** (-26.5% vs. los $7.86 finales de ayer), con los mismos **2 leads** pero un gasto -26.5% menor ($15.71 → $11.55) — el segundo mejor CPL del período documentado, solo detrás del $5.15 del 2026-12-05, y el primero en volver a quedar dentro/bajo el rango de meta ($6-7) desde entonces.
2. **El gasto vuelve a quedar por debajo del tope teórico de $12/día** (4 campañas × $3/día) tras el único día de sobregasto registrado (06-dic, $15.71, +30.9% sobre el tope) — hoy cierra en $11.55, dentro del tope, sin ningún cambio manual de presupuesto (`ads_account_get_activity_logs` sin entradas; los 4 ad sets activos confirman `daily_budget=$3` sin modificar).
3. **El CTR blendeado empeora a pesar de la mejora de CPL, marcando el peor dato del período documentado:** cae a 1.18% (-0.81pp vs. 1.99% de ayer), con clicks -47.4% (38 → 20) e impresiones -11.1% (1,910 → 1,698) — la mejora de CPL de hoy viene de un gasto y volumen menores, no de una mejora de eficiencia por impresión.
4. **COL \| Odoo recupera el lead perdido el día anterior** (0 → 1, CPL $3.41, CTR 1.47%) — continúa el patrón ya observado de recuperaciones alternas de un solo día, sin mostrar aún una racha sostenida de más de un día.
5. **PY \| Odoo encadena su 2º día consecutivo con al menos un lead** (2 leads el 06-dic, 1 lead hoy) — es la primera vez en el período documentado que esta campaña logra leads en dos días seguidos desde el recorte de presupuesto del 02-dic, aunque con volumen y CTR muy por debajo de ayer (clicks 14→5, CTR 2.46%→0.89%) y CPL individual más alto ($2.06 → $2.20).
6. **SLV \| Odoo encadena su 3er día consecutivo en cero leads** tras su única recuperación del período (2 leads el 04-dic) — sigue siendo, junto con GT, la campaña más rezagada entre las 4 \| Odoo.
7. **GT \| Odoo permanece en cero por segundo día consecutivo**, tras revertir el lead que había logrado el 05-dic — su CTR (1.21%) se mantiene similar al de días anteriores pero sin traducirse en conversión.
8. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) y **`ads_get_errors` no devolvió errores** de entrega o publicación — ni la mejora de CPL ni el deterioro de CTR tienen una causa técnica identificada; es consistente con la alta variabilidad día a día ya observada sobre presupuestos pequeños ($3/día).
9. **Sexto día consecutivo sin ninguna acción manual del equipo** (`ads_account_get_activity_logs`, rango 2026-12-07 06:00–2026-12-08 06:00 UTC: 0 entradas) — los recortes de presupuesto a $3.00/día en las 4 campañas \| Odoo, aplicados el 2026-12-02 por Sebas Tenjo, siguen vigentes sin ajuste. Aunque el CPL mejoró hoy, el peor CPL del período ($7.86) se registró apenas el día anterior, por lo que se mantiene la recomendación pendiente —desde el reporte del 2026-12-03— de revisar el recorte con Sebas Tenjo.
10. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 6º día; SLV desde el 25-nov, 13º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad: "Cotiza en segundos" 13º día consecutivo en $0.00, "El futuro de la gestión de nómina" ~29 días sin reportar métricas.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Escalar con Sebas Tenjo la revisión del presupuesto de $3/día** en las 4 campañas \| Odoo — aunque el CPL mejoró hoy ($5.78, -26.5%), el peor CPL del período ($7.86) se registró apenas ayer; la recomendación lleva pendiente desde [[Reports/2026-12-03 - Reporte Performance]] sin respuesta registrada, ya seis días consecutivos sin ajuste.
- [ ] Vigilar si la mejora de CPL de hoy es el inicio de una estabilización dentro de meta o un rebote puntual tras el sobregasto del 06-dic — confirmar con el cierre de los próximos 2-3 días.

### Corto plazo
- [ ] Dar seguimiento a si la racha de 2 días consecutivos con leads de **PY \| Odoo** se sostiene un tercer día o se corta, como ya ocurrió con COL y GT en días anteriores.
- [ ] Confirmar si **COL \| Odoo**, que recuperó el lead perdido ayer, rompe el patrón de recuperaciones de un solo día o vuelve a caer a cero mañana.
- [ ] Seguir de cerca **SLV \| Odoo** (3er día consecutivo en cero) y **GT \| Odoo** (2º día consecutivo en cero) — ninguna de las 4 \| Odoo ha mostrado todavía una racha sostenida de más de 2 días con leads desde el recorte del 02-dic.

### Mediano plazo
- [ ] Seguir trabajando el CTR general de la cuenta (1.18% vs. meta 3-4%, el peor dato del período) con pruebas A/B de creativo, priorizando CTR antes de CPL según los principios del proyecto.
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 17 campañas históricas pausadas.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, ejecutado a las ~13:06 UTC del 2026-12-08 — ya resuelto correctamente como 2026-12-07, día completo y cerrado en la zona horaria de la cuenta, America/Guatemala) sobre `act_2530001557366648`. A diferencia de las rutinas anteriores (ejecutadas ~05:51 UTC, antes del cierre del día local), esta corrida no tuvo desajuste de zona horaria.
- Se confirma el dato preliminar de [[Daily notes/2026-12-08 - Resumen del Dia]] (gasto $11.39, 1,667 impresiones, 20 clicks, 2 leads confirmados, CPL $5.70) con drift mínimo hacia el cierre final (gasto $11.55, 1,698 impresiones, 20 clicks, 2 leads, CPL $5.78) — **sin atribución tardía** en ninguna campaña; los 2 leads (0 SLV, 1 PY, 1 COL, 0 GT) son idénticos al preliminar.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Se verificó `ads_account_get_activity_logs` (rango 2026-12-07 06:00 – 2026-12-08 06:00 UTC): **0 entradas**, sexto día consecutivo sin cambios manuales desde la intervención del 02-dic. `ads_insights_anomaly_signal` tampoco encontró anomalías sobre la cuenta, y `ads_get_errors` no devolvió errores de entrega o publicación.
- **Nota sobre la nota diaria de este día:** siguiendo la convención ya establecida en rutinas anteriores (ver [[Reports/2026-12-06 - Reporte Performance]], sección de notas), la nota diaria preliminar que describe los datos de este período (2026-12-07) se publicó como [[Daily notes/2026-12-08 - Resumen del Dia]] (nombrada con la fecha de ejecución de esa rutina, no con la fecha del día que describe, por el desfase horario de la zona de la cuenta frente a UTC en esa corrida). Esta rutina **no crea un segundo archivo de "Daily notes"** para este período: la nota diaria correspondiente ya existe (y además coincide, por calendario, con la fecha de este reporte — `Daily notes/2026-12-07 - Resumen del Dia.md` — pero ese archivo documenta en realidad el período 2026-12-06, no este; el enlace correcto a la nota preliminar de 2026-12-07 es [[Daily notes/2026-12-08 - Resumen del Dia]]).
- Higiene de repositorio: al iniciar esta rutina, `HEAD` estaba nuevamente **detached** (en el commit `c86fbc6` "Add Daily Summary - 2026-12-08", ya presente en `origin/main`, mientras la referencia local `main` estaba 3 commits por detrás). Se corrigió con `git checkout main` + `git merge --ff-only origin/main` — fast-forward limpio, sin conflictos ni pérdida de trabajo. Este problema intermitente ya se había documentado en los dos reportes anteriores; sigue reapareciendo de forma esporádica entre corridas y amerita revisar la configuración de la tarea programada.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-08 - Resumen del Dia]] — nota preliminar de este período (publicada casi al cierre, bajo el nombre de archivo 2026-12-08 por el desfase horario de esa corrida), ahora confirmada con los datos finales de este reporte.
- [[Reports/2026-12-06 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-07
**Próxima revisión:** 2026-12-09

Tags: #daily-note #performance #meta-ads #octopus
