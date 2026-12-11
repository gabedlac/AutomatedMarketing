---
date: 2026-12-10
report-type: Daily
period: 2026-12-10
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-10

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-10 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-11, datos finales (`date_preset=yesterday`, ejecutado a las ~13:06 UTC — ya resuelto como día cerrado, bien después del cierre local ~06:00 UTC)

### 🎯 Métricas Clave (blendeado, 4 campañas con gasto + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$12.46** | $6-7 | 🔴 Muy por encima de meta (casi 2x el techo) — el peor CPL de todo el período documentado desde el recorte del 02-dic, +105.8% vs. ayer ($6.05) |
| CTR | 1.42% | 3-4% | 🔴 Bajo meta — cuarta caída consecutiva desde el recorte del 02-dic (2.60% → 1.78% → 1.42%) |
| Leads Totales | 5 | 4-5/día | 🟢 Dentro de meta (borde inferior) — pero -50.0% vs. ayer (10), cae tras haber superado la meta por primera vez el día anterior |
| Gasto Total | $62.28 | — | 🟢 +2.9% vs. ayer ($60.54), prácticamente estable — 90.3% de utilización sobre el tope teórico de $69.00/día (vs. 87.7% ayer) |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 10,035 | — | 🟡 -1.2% vs. ayer (10,153) |
| Clicks | 142 | — | 🔴 -21.5% vs. ayer (181) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **Sin atribución tardía — el cierre confirma el dato preliminar con drift mínimo:** la nota preliminar [[Daily notes/2026-12-11 - Resumen del Dia]] (generada ~7 minutos antes del cierre del día) ya reportaba 5 leads confirmados (CPL $12.32) y el mismo desplome de leads/CTR sin cambios manuales. Al cierre formal, los 5 leads se mantienen exactamente iguales (4 en GT, 1 en COL, 0 en SLV, 0 en PY) — no hubo atribución tardía adicional en ninguna campaña. El gasto, las impresiones y los clicks finales ($62.28 / 10,035 / 142) muestran un drift al alza respecto al preliminar ($61.62 / 9,865 / 139, +1.1% / +1.7% / +2.2%), consistente con el patrón de drift habitual de minutos finales del día.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟡 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 (sin cambio) | $40.32 | 7,051 | 111 | 1.57% | 4 | **$10.08** |
| 2 | 🔴 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $9.33 | 750 | 8 | 1.07% | 1 | **$9.33** |
| — | 🔴 PY \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $6.53 | 1,360 | 12 | 0.88% | 0 | — (sin leads) |
| — | 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $6.10 | 874 | 11 | 1.26% | 0 | — (sin leads) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | — | $0.00 | 0 | 0 | — | 0 | — (9º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic, Sebas Tenjo) | — | $0.00 | 0 | 0 | — | 0 | — (9º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov, Sebas Tenjo) | — | $0.00 | 0 | 0 | — | 0 | — (16º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a (16º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a (~32 días sin actividad) |

**Resto de la cuenta:** 17 campañas PAUSED sin gasto ni actividad, confirmadas vía `ads_get_ad_entities` filtrando `effective_status=PAUSED` (COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales). Sin cambios vs. días anteriores.

---

## 💡 Insights Clave y Análisis

1. **El cierre formal confirma el desplome ya reportado preliminarmente: el peor CPL de todo el período documentado, sin ningún cambio manual que lo explique.** `ads_account_get_activity_logs` sobre el rango 2026-12-10 06:00 – 2026-12-11 06:00 UTC (día completo de la cuenta) devolvió **1 sola entrada**: un evento automático de Meta ("Account billed", cargo de $448.21), ningún cambio de presupuesto, targeting, copy o creativo por parte del equipo. Los presupuestos de ad set se mantienen idénticos a los fijados el 09-dic por Sebas Tenjo (GT $45, SLV/PY/COL $8). Pese a eso: **el CPL blendeado se dispara a $12.46** (+105.8% vs. $6.05 de ayer), casi el doble del techo de meta ($6-7), y **los leads caen de 10 a 5** (-50.0%), al borde inferior de la meta diaria (4-5/día) tras haberla superado por primera vez el día anterior.
2. **El CTR blendeado encadena su cuarta caída consecutiva desde el recorte de presupuesto del 02-dic:** 2.60% (07-dic) → 1.78% (09-dic) → **1.42% hoy** (final) — la tendencia de deterioro más sostenida del período documentado, coincidiendo con el sostenimiento del presupuesto ampliado (tope teórico de $69/día desde el 09-dic, antes $12/día).
3. **SLV y PY \| Odoo caen a cero leads simultáneamente**, revirtiendo exactamente la mejora que ambas habían mostrado el día anterior (2 y 1 lead respectivamente) — primera vez en el período documentado que 2 de las 4 campañas con gasto quedan en cero el mismo día tras haber generado leads el día previo. Ninguna de las dos agota su presupuesto diario (SLV 76.3% de $8, PY 81.6% de $8), descartando que el cero de leads se deba a falta de alcance por presupuesto insuficiente.
4. **GT \| Odoo, con el mayor presupuesto, es la única que sostiene volumen de leads (4) pero a un CPL mucho peor:** $6.95 (ayer, final) → $10.08 (+45.0%), ya muy por encima del techo de meta. Sigue concentrando el 64.8% del gasto total de la cuenta ($40.32 de $62.28) — la campaña a vigilar más de cerca para confirmar si el CPL se estabiliza o sigue escalando.
5. **COL \| Odoo es la única con al menos 1 lead entre SLV/PY, pero también se deteriora fuerte:** CPL $4.39 → $9.33 (+112.5%), con la mitad de leads que ayer (2→1), y es el **único ad set que gastó por encima de su presupuesto diario** (116.6% de $8.00) — posible variación normal de subasta más que un problema de configuración, pero a vigilar si se repite.
6. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) a nivel cuenta y **`ads_get_errors` no devolvió errores** de entrega o publicación — el desplome del día no tiene una causa técnica bloqueante visible con las herramientas disponibles; es compatible con variación normal de subasta/aprendizaje de Advantage+ tras escalar presupuesto, pero ya lleva dos días consecutivos de deterioro y amerita seguimiento si se repite un tercer día.
7. **El ad set del evento "Cotiza en segundos" sigue señalado con el mismo score de fatiga de creativo de rutinas anteriores (0.32, por encima del umbral de 0.25 de Ads Manager), aunque la propia herramienta indica que ese dato está fechado al 2026-12-08** — pendiente de confirmar en Ads Manager si sigue vigente, ya que el ad set lleva 16 días consecutivos en $0.00 de gasto.
8. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 9º día; SLV desde el 25-nov, 16º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia: "Cotiza en segundos" 16º día consecutivo en $0.00, "El futuro de la gestión de nómina" ~32 días sin reportar métricas.
9. **Segundo día consecutivo sin ninguna acción manual del equipo** desde el escalón de presupuesto del 09-dic — el deterioro de CPL/CTR/leads de los últimos dos días sigue sin una decisión registrada de Sebas Tenjo sobre si mantener, ajustar o revertir los nuevos presupuestos.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Escalar con Sebas Tenjo con prioridad alta:** dos días consecutivos de deterioro tras el escalón de presupuesto del 09-dic (CPL $6.05→$12.46, leads 10→5, CTR 1.78%→1.42%) sin ninguna decisión registrada — definir si se mantiene el presupuesto ampliado ($45 GT, $8 SLV/PY/COL), se ajusta a la baja, o se revierte al nivel anterior ($3/día) mientras se investiga la causa.
- [ ] **Investigar la causa del cero de leads simultáneo en SLV y PY \| Odoo:** ninguna de las dos agotó su presupuesto diario, por lo que el cero no se explica por falta de alcance — revisar creativo, targeting y fase de aprendizaje de Advantage+ en Ads Manager.
- [ ] **Vigilar el sobregasto de COL \| Odoo** (116.6% de su presupuesto de $8/día) un segundo día consecutivo antes de descartarlo como variación normal de subasta.

### Corto plazo
- [ ] Confirmar si **GT \| Odoo** estabiliza su CPL ($10.08) o sigue escalando — concentra casi dos tercios del gasto de la cuenta.
- [ ] Dar seguimiento a la caída sostenida de CTR blendeado (cuarta caída consecutiva: 2.60% → 1.78% → 1.42%) para confirmar si se estabiliza, se recupera, o sigue cayendo.
- [ ] Verificar en Ads Manager si la señal de fatiga de creativo del ad set del evento **"Cotiza en segundos"** (score 0.32, dato fechado al 08-dic) sigue vigente, dado que lleva 16 días consecutivos en $0.00 de gasto.

### Mediano plazo
- [ ] Seguir trabajando el CTR general de la cuenta (1.42% vs. meta 3-4%) con pruebas A/B de creativo, priorizando CTR antes de CPL según los principios del proyecto.
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 17 campañas históricas pausadas.
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, ejecutado a las ~13:06 UTC del 2026-12-11 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-10 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala) sobre `act_2530001557366648`.
- Se confirma el dato preliminar de [[Daily notes/2026-12-11 - Resumen del Dia]] (gasto $61.62, 9,865 impresiones, 139 clicks, 5 leads confirmados, CPL $12.32) con drift hacia el cierre final (gasto $62.28, 10,035 impresiones, 142 clicks, 5 leads, CPL $12.46) — **sin atribución tardía** en ninguna campaña; los 5 leads (4 GT, 1 COL, 0 SLV, 0 PY) son idénticos al preliminar.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- Se verificó `ads_account_get_activity_logs` (rango 2026-12-10 06:00 – 2026-12-11 06:00 UTC): **1 entrada**, un evento automático de Meta ("Account billed", $448.21) — ningún cambio manual durante el día. `ads_insights_anomaly_signal` no encontró anomalías sobre la cuenta, y `ads_get_errors` no devolvió errores de entrega o publicación.
- **Nota sobre la nota diaria de este período:** siguiendo la convención ya establecida en rutinas anteriores (ver [[Reports/2026-12-09 - Reporte Performance]], sección de notas), la nota diaria preliminar que describe los datos de este período (2026-12-10) ya se publicó como [[Daily notes/2026-12-11 - Resumen del Dia]] (nombrada con la fecha de ejecución de esa rutina, no con la fecha del período, por el desfase horario de la zona de la cuenta frente a UTC en esa corrida). Esta rutina **no crea un segundo archivo de "Daily notes" con nombre "2026-12-10"**: ese archivo ya existe en el repositorio y documenta en realidad el período 2026-12-09, no este — sobrescribirlo destruiría esa documentación. El enlace correcto a la nota preliminar de este período es [[Daily notes/2026-12-11 - Resumen del Dia]].
- Higiene de repositorio: al iniciar esta rutina, `HEAD` estaba sincronizado con `main`/`origin/main` (commit `1b14584`, "Add Daily Summary - 2026-12-11"), `git status` limpio. No fue necesario ningún fast-forward ni corrección antes de escribir este reporte.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-11 - Resumen del Dia]] — nota preliminar de este período (publicada casi al cierre, bajo el nombre de archivo 2026-12-11 por el desfase horario de esa corrida), ahora confirmada con los datos finales de este reporte.
- [[Reports/2026-12-09 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-10
**Próxima revisión:** 2026-12-12

Tags: #daily-note #performance #meta-ads #octopus
