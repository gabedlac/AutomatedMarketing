---
date: 2026-12-15
aliases: [resumen-2026-12-15]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2026-12-15

> [!info] Nota sobre la fecha y los datos (mismo patrón horario de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:50 UTC del 15-dic** (≈ 23:50 del 2026-12-14 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta **todavía no cambiaba a 2026-12-15**: `date_preset=today` resolvió a **2026-12-14** (casi final, faltan ~10 minutos de cierre) y `date_preset=yesterday` resolvió a **2026-12-13** (final, ya publicado en [[Reports/2026-12-13 - Reporte Performance]]: $71.54, 9 leads, CPL $7.95 — se usan esas cifras finales como base de comparación en vez de la pull en vivo de "yesterday", que mostró un drift menor de atribución tardía: $73.96/9 leads). Se mantiene el nombre de archivo `2026-12-15` siguiendo el patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse). Las 4 herramientas de métricas/diagnóstico (`ads_get_ad_entities`, `ads_account_get_activity_logs`, `ads_insights_anomaly_signal`, `ads_get_errors`) respondieron con normalidad en el primer intento — sin la falla puntual que afectó a la rutina del 14-dic.
>
> **Higiene de repositorio:** al iniciar esta rutina, `HEAD` estaba **detached** en el commit `92c5298` ("Add Daily Performance Report - 2026-12-13"), 2 commits por delante de la rama local `main` (que apuntaba a `b8192ee`). Se hizo `git checkout main` + `git merge --ff-only 92c5298` (fast-forward limpio) y `git push`; `git fetch` confirmó que `origin/main` ya tenía esos 2 commits (empujados por la rutina anterior pese al `HEAD` detached local), así que no hubo nada nuevo que subir en ese paso. Sin pérdida de trabajo ni conflictos.

---

## 🎯 Campañas Revisadas

**🔴 Reversión casi total en el ranking de CPL entre ad sets por segundo día consecutivo — la cuenta sigue en patrón de alta rotación.** `ads_account_get_activity_logs` para el rango 2026-12-14 06:00 – 2026-12-15 06:00 UTC (día completo de la cuenta) devolvió **0 entradas** — continúa la racha sin ningún cambio manual de presupuesto, targeting, copy o creativo desde el escalón de presupuesto del 09-dic (séptimo día consecutivo, sobre la base del sexto día ya confirmado en [[Reports/2026-12-13 - Reporte Performance]]).

| Ad set (campaña) | Status | Presupuesto/día | Gasto | Impresiones | Clicks | CTR | Leads | CPL | % Presupuesto |
|---|---|---|---|---|---|---|---|---|---|
| 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $6.18 | 994 | 15 | 1.51% | 2 | **$3.09** | 77.3% |
| 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $8.85 | 766 | 22 | **2.87%** | 2 | **$4.43** | 110.6% |
| 🔴 PY \| Odoo \| CP \| Servicios | ACTIVE | $8 (sin cambio) | $9.33 | 1,780 | 27 | 1.52% | 1 | $9.33 | 116.6% |
| 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 (sin cambio) | $36.68 | 5,268 | 75 | 1.42% | 3 | $12.23 | 81.5%* |
| ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | 0 | 0 | — | 0 | — | 13º día |
| ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | 0 | 0 | — | 0 | — | 13º día |
| ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | 0 | 0 | — | 0 | — | 20º día |
| ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a | 21º día sin gasto |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | 0 | 0 | — | n/a | n/a | sin actividad |

\* Dato casi final: la pull se hizo ~10 min antes del cierre del día local de la cuenta, por lo que el gasto/impresiones/clicks/leads de hoy pueden subir ligeramente en el reporte final de mañana.

**Blendeado cuenta completa (casi final, ~10 min de cierre):** Gasto **$61.04**, Impresiones 8,808, Clicks 139, CTR **1.58%**, Leads **8**, CPL blendeado **$7.63**.

**Resto de la cuenta — todo PAUSED** (confirmado vía `ads_get_ad_entities`, misma lista de 17 campañas históricas de rutinas anteriores: COL \| Beco, COL \| Odoo versión de prueba anterior, 2x boosts "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales). Sin cambios de status hoy.

---

## 📊 Análisis e Insights

1. **CPL blendeado mejora levemente pero se mantiene fuera del rango meta, con caída de escala.** El CPL baja de $7.95 (final, 13-dic) a **$7.63 (-4.0%)**, aún por encima del rango meta ($6-7) por segundo día consecutivo, mientras que **leads caen de 9 a 8 (-11.1%)** y **gasto baja de $71.54 a $61.04 (-14.7%)** — la leve mejora de eficiencia ocurre con menos escala, no con más.
2. **El ranking de CPL entre ad sets vuelve a invertirse casi por completo frente a ayer, por segundo día seguido.** SLV pasa de **sin leads confirmados (peor)** a **mejor CPL del día ($3.09)**; GT pasa de **mejor CPL de ayer ($7.20)** a **peor de hoy ($12.23)**; PY cae de mejor absoluto ($5.47) a casi el peor ($9.33); solo COL se mantiene relativamente estable (de $9.13 a $4.43, mejorando). Esta rotación repite el patrón ya señalado en [[Reports/2026-12-13 - Reporte Performance]] (que documentó la misma inversión entre el 12 y 13-dic) — son ya dos días consecutivos de reversión casi total en el ranking, consistente con variación de subasta entre ad sets que comparten el mismo pool de audiencia Advantage+ (sin causa de configuración identificable: `ads_account_get_activity_logs` sigue en 0 entradas).
3. **CTR blendeado retrocede y sigue muy por debajo de meta:** 1.84% (ayer, final) → **1.58% hoy** (-0.26pp), lejos del rango 3-4%. COL vuelve a ser la única campaña por encima del CTR promedio de la cuenta (2.87%), consistente con el patrón de días previos donde COL es la única en tendencia GOOD de CTR a nivel histórico (ver punto 5).
4. **PY y COL vuelven a sobregastar sus presupuestos de $8/día** (116.6% y 110.6% respectivamente), mientras **GT y SLV subgastan** (81.5% y 77.3%, aunque GT con ~10 min de cierre pendiente) — mismo patrón de sobregasto en los ad sets pequeños ya observado en rutinas anteriores.
5. **`ads_insights_performance_trend` (histórico completo, no acotado a hoy) confirma el mismo patrón de tendencia por ad set que días anteriores:** CTR BAD en SLV, GT y PY; **GOOD solo en COL** (+26.68%, la única consistentemente por encima de meta). A diferencia del reporte de ayer, hoy **los 4 ad sets muestran tendencia GOOD en "Cost per result"** (incluyendo SLV, que ayer aparecía BAD en esa métrica) — mejora en la ventana histórica larga, aunque no contradice la reversión puntual de hoy en el ranking diario.
6. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) a nivel cuenta, y **`ads_get_errors` devolvió una lista limpia (`[]`)** — ambas herramientas respondieron con normalidad.
7. **Persiste la señal de fatiga de creativo (score 0.32) en el ad set del evento "Cotiza en segundos"** (ID `120258033286610211`), ahora fechada "as of 2026-12-12" — el mismo score estático reportado en rutinas de fechas distintas (10-dic, 11-dic, 13-dic) sin cambiar. Se mantiene la sospecha, ya documentada en notas previas, de que es un valor que no refleja actividad real, dado que ese ad set sigue en $0.00 de gasto desde hace 21 días.
8. No se realizó investigación externa de competencia ni de tendencias de mercado en esta rutina.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno en Meta Ads — rutina de solo lectura/análisis. No se modificó presupuesto, targeting, copy ni creativo de ninguna campaña. No se probaron copys nuevos ni se iniciaron tests.

**Cambios manuales en Meta:** **ninguno.** `ads_account_get_activity_logs` no registró ninguna entrada en las últimas 24h de la cuenta — séptimo día consecutivo sin actividad manual del equipo desde el escalón de presupuesto del 09-dic.

**Repositorio:** al iniciar esta rutina, `HEAD` estaba detached 2 commits por delante de la rama local `main` (ver nota de higiene de repositorio al inicio de esta nota). Se sincronizó `main` con `git checkout main` + `merge --ff-only` y se confirmó que `origin/main` ya tenía ambos commits. Working tree limpio antes y después.

---

## 🔬 Investigación Realizada

- `ads_get_ad_accounts`: confirmó que `act_2530001557366648` (GT \| Octopus Innovations) está `ACTIVE`, `is_queryable: true`, zona horaria `America/Guatemala`.
- `ads_get_ad_entities` nivel `campaign` (`date_preset=today` y `yesterday`) y nivel `adset` (`date_preset=today`, filtrando `effective_status=ACTIVE`): datos de gasto, impresiones, clicks, CTR, leads y CPL para las 4 campañas \| Odoo activas y confirmación de status de las 17 campañas PAUSED, 3 \| Beco pausadas y 2 eventos activos sin gasto.
- `ads_account_get_activity_logs` (rango 2026-12-14 06:00 – 2026-12-15 06:00 UTC): **0 entradas**.
- `ads_insights_anomaly_signal` sobre la cuenta completa: sin anomalías reportadas.
- `ads_insights_performance_trend` (nivel ad set, histórico completo): tendencias de CTR, costo por resultado, tasa de resultados, CPC y CPM por ad set — ver Análisis e Insights, punto 5.
- `ads_get_errors` sobre la cuenta: `[]`, sin errores de entrega o publicación.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica | 2026-12-14 (hoy, casi final) | 2026-12-13 (ayer, final) | Variación |
|---|---|---|---|
| CPL (blendeado) | **$7.63** | $7.95 | 🟡 -4.0% (mejora leve, sigue fuera de meta $6-7) |
| CTR (blendeado) | 1.58% | 1.84% | 🔴 -0.26pp (meta 3-4%, sin acercarse) |
| Leads totales | 8 | 9 | 🔴 -11.1% |
| Gasto total | $61.04 | $71.54 | 🟡 -14.7% (dato casi final, faltan ~10 min de cierre) |
| Impresiones | 8,808 | 9,357 | 🔴 -5.9% |
| Clicks | 139 | 172 | 🔴 -19.2% |
| Cambios manuales ejecutados | 0 | 0 | 🟢 séptimo día consecutivo sin cambios |
| Anomalías detectadas | Ninguna | Ninguna | 🟢 Sin alertas |

**Mejor/peor ad set del día (por CPL):** 🟢 SLV ($3.09, 2 leads) — 🔴 GT ($12.23, 3 leads). Inversión casi total frente al ranking de ayer (mejor: PY $5.47 — peor: SLV sin leads).

---

## 📋 Proximas Acciones

- [ ] Dar seguimiento a la rotación de CPL entre ad sets (dos días consecutivos de reversión casi total) para distinguir variación normal de subasta de un patrón estructural — considerar si vale la pena revisar el pool de audiencia Advantage+ compartido entre las 4 \| Odoo.
- [ ] Verificar en Ads Manager el cierre final de 2026-12-14 (esta nota usa datos casi finales, ~10 min antes del cierre local) y confirmarlo en el próximo reporte de performance.
- [ ] Seguir el CTR blendeado (1.58%, meta 3-4%) — solo COL se mantiene por encima del promedio de cuenta.
- [ ] Pendiente heredado: decidir el futuro de las 3 campañas \| Beco pausadas (GT/PY desde 02-dic, 13º día; SLV desde 25-nov, 20º día) y de las 17 campañas históricas pausadas.
- [ ] Pendiente heredado: evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin gasto — "Cotiza en segundos" lleva ya 21 días consecutivos en $0.00.
- [ ] Pendiente heredado: confirmar si el score de fatiga de creativo (0.32) del ad set del evento "Cotiza en segundos" refleja actividad real o es un valor estático, dado que no cambia entre fechas distintas pese a $0.00 de gasto.

---

## 🔗 Enlaces

- [[Reports/2026-12-13 - Reporte Performance]] — último reporte final y verificado disponible (período 2026-12-13), usado como base de comparación numérica.
- [[Daily notes/2026-12-14 - Resumen del Dia]] — nota del día anterior.
- Tags: #daily-note #summary #meta-ads #octopus
