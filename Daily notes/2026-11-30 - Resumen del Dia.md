---
date: 2026-11-30
aliases: [resumen-2026-11-30]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2026-11-30

> [!success] ✅ Cierre confirmado (actualizado 2026-12-01 vía reporte final)
> El cierre formal del día confirma el CPL ($15.96 final vs. $15.80 preliminar) y los 5 leads reportados abajo, con drift marginal esperado en gasto ($79.78 final vs. $79.00 preliminar) e impresiones (10,425 vs. 10,308) — sin atribución tardía significativa. El CPL queda muy por encima de la meta ($6-7), el peor resultado del período documentado. Dos campañas caen a cero leads el mismo día: PY \| Odoo y GT \| Beco. SLV \| Odoo es la única que se recupera, quedando dentro de meta ($7.04). Ver reporte completo y recomendaciones en [[Reports/2026-11-30 - Reporte Performance]].

> [!warning] Nota sobre la fecha y los datos (mismo desajuste de zona horaria de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:51 UTC del 30-nov** (≈ 23:51 del 2026-11-29 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta **todavía no cambiaba a 2026-11-30**: `date_preset=today` resolvió a **2026-11-29** (casi final, faltan ~9 minutos de cierre) y `date_preset=yesterday` resolvió a **2026-11-28** (final, ya publicado en [[Reports/2026-11-28 - Reporte Performance]]). Por lo tanto, los datos de "hoy" en esta nota corresponden en realidad al día **2026-11-29** (casi final) y la comparación es contra **2026-11-28** (final). Se mantiene el nombre de archivo `2026-11-30` siguiendo el mismo patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse).
>
> **Verificación contra el reporte final del 28-nov:** al re-consultar `date_preset=yesterday` (2026-11-28) hoy, las cifras coinciden con el reporte final publicado con drift marginal esperado (gasto blendeado $71.21 hoy vs. $70.48 publicado; leads idénticos, 17, en todas las campañas; impresiones 8,988 vs. 8,739). Consistente con el patrón de drift de días anteriores; no se corrige el reporte ya publicado.
>
> **Higiene de repositorio:** `git status` al iniciar mostró `HEAD` **detached**, 12 commits por delante de la rama local `main` (que seguía en `c7e0402`, "Add Daily Performance Report - 2026-11-22"). Se corrigió con `git checkout main && git fetch origin && git merge --ff-only origin/main` — fast-forward limpio hasta `a80d405`, sin pérdida de datos ni divergencia real con `origin`. Este problema se repite rutina tras rutina desde el 20-nov; sigue pendiente investigar la causa raíz.

---

## 🎯 Campañas Revisadas

Se revisaron las 6 campañas lead-gen activas + 2 de evento vía `ads_get_ad_entities` (nivel campaña, `date_preset=today` → día real 2026-11-29, casi final, ~9 min de cierre restantes):

| Campaña | Status | Gasto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|
| 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $11.31 | 674 | 24 | 3.56% | 4 | **$2.83** |
| 🟢 PY \| Odoo \| CP \| Servicios | ACTIVE | $10.16 | 1,511 | 30 | 1.99% | 4 | **$2.54** |
| 🟢 PY \| Beco \| CP \| Conjuntos | ACTIVE | $10.28 | 1,679 | 34 | 2.03% | 2 | $5.14 |
| 🔴 SLV \| Odoo \| CP \| Servicios | ACTIVE | $10.22 | 1,233 | 22 | 1.78% | 0 | — (sin leads, cae de 4 ayer) |
| 🔴 GT \| Beco \| CP \| Conjuntos | ACTIVE | $17.32 | 2,120 | 49 | 2.31% | 1 | $17.32 |
| 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $40.43 | 4,779 | 90 | 1.88% | 3 | $13.48 |
| ⚫ SLV \| Beco \| CP \| Conjuntos | **PAUSADA** (desde 25-nov, 14:24h, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (pausada, 5º día consecutivo) |
| ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a |

**Resto de la cuenta — todo PAUSED** (~15 campañas históricas, confirmado vía `ads_get_ad_entities` sin filtro de status: COL \| Beco, COL \| Odoo versión de prueba anterior, SLV \| Beco, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales — sin cambios desde días anteriores).

**🔔 Actividad detectada hoy en Meta (vía `ads_account_get_activity_logs`, rango 2026-11-29 06:00 – 2026-11-30 06:00 UTC):** **0 entradas** — por primera vez en el período documentado, ni siquiera se registró el cargo automático de Meta (`Account billed`) que apareció los días anteriores. Ningún cambio manual de campaña, presupuesto, targeting o creativo por parte del equipo. SLV \| Beco sigue pausada tal como quedó el 25-nov.

---

## 📊 Análisis e Insights

1. **🔻 El mejor día del período se revierte parcialmente al día siguiente:** el CPL blendeado sube a **$7.12** (+71.6% vs. $4.15 publicado ayer), quedando justo por encima del techo de la meta ($6-7) por primera vez en varios días. Los leads caen de 17 a **14** (-17.6%) mientras el gasto sube con fuerza (+41.5%, $99.72 vs. $70.48) — el pico de eficiencia de ayer no se sostuvo.
2. **GT \| Odoo confirma que su mejora de ayer fue un pico aislado, no estructural:** CPL $12.83 (27-nov) → $4.24 (28-nov) → **$13.48** (hoy), con leads cayendo de 7 a 3 — vuelve al rango alto que había mostrado en días previos, y sigue siendo la campaña de mayor gasto ($40.43, +36.2% vs. ayer). Esto responde directamente la pregunta pendiente de la nota anterior.
3. **SLV \| Odoo es el retroceso más marcado del día:** de 4 leads (su mejor día histórico, CPL $1.89) a **0 leads** hoy, a pesar de gastar prácticamente lo mismo ($10.22 vs. $7.57) — el único cambio de "mejor a peor" entre las campañas que ayer lideraban la mejora.
4. **PY \| Odoo y COL \| Odoo son las únicas campañas que sostienen o mejoran:** PY \| Odoo mantiene 4 leads con CPL $2.54 (vs. $1.83 ayer, sigue muy por debajo de meta); COL \| Odoo mejora de 1 a 4 leads (CPL $5.58 → $2.83, -49%), su mejor día del período.
5. **GT \| Beco se recupera de cero a 1 lead**, pero con CPL $17.32 — sigue muy por encima de la meta ($6-7) y de su propio resultado dentro de meta de hace dos días ($6.73).
6. **PY \| Beco mejora:** de 1 a 2 leads (CPL $5.93 → $5.14, -13.3%), dentro de meta.
7. **No se detectó ningún cambio manual que explique el retroceso generalizado** (`ads_account_get_activity_logs` no registró ninguna entrada en absoluto hoy, ni el cargo automático habitual de Meta) — el movimiento parece atribuible a dinámica de subasta/entrega, igual que la mejora de ayer; pendiente de confirmar en Ads Manager.
8. **El CTR blendeado sube levemente:** 2.08% vs. 1.99% ayer (+0.09pp), sigue bajo la meta 3-4% pero no explica la caída de leads (el problema fue de conversión, no de clics).
9. **El tráfico sigue creciendo con fuerza:** impresiones +37.3% (11,996 vs. 8,739) y clicks +43.1% (249 vs. 174) — el mayor salto del período documentado, pero sin traducirse en más leads proporcionalmente (gasto y tráfico crecen más rápido que los leads).
10. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) y **`ads_get_errors` no devolvió errores** de entrega/publicación — ninguna señal técnica que explique ni la caída de SLV \| Odoo a cero ni el alza de CPL de GT \| Odoo.
11. **SLV \| Beco sigue pausada sin novedad** (5º día consecutivo desde que Sebas Tenjo la pausó el 25-nov).
12. **Evento "El futuro de la gestión de nómina"** sigue sin gasto/impresiones por ~21º día consecutivo; **Evento "Cotiza en segundos"** continúa en $0.00 de gasto (5º día consecutivo en cero).
13. No hubo otra sesión de Claude Code activa en la cuenta hoy aparte de esta rutina, y no se realizó investigación externa de competencia o tendencias de mercado.
14. **Dato pendiente de cierre:** como se explica en la nota de advertencia arriba, los números de "hoy" (2026-11-29) están casi finales (~9 minutos de cierre restantes); se espera que la rutina de reporte final confirme estas cifras con variación marginal.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno en las campañas lead-gen — rutina de solo lectura/análisis (`ads_get_ad_accounts`, `ads_get_ad_entities` con `date_preset=today`/`yesterday` y sin filtro de status, `ads_account_get_activity_logs`, `ads_insights_anomaly_signal`, `ads_get_errors`); no se modificó presupuesto, targeting, copy ni creativo de ninguna campaña.

**Cambios manuales en Meta:** ninguno detectado hoy — el activity log del día completo de la cuenta no registró ninguna entrada (ni siquiera el cargo automático de Meta que apareció días anteriores), sin ninguna acción de un miembro del equipo.

**Repositorio:** se corrigió un desajuste de `HEAD`/`main` local (fast-forward de 12 commits hasta `origin/main`, sin pérdida de datos) — ver nota de advertencia arriba. Problema recurrente desde el 20-nov, causa raíz aún sin investigar.

---

## 🔬 Investigación Realizada

- Se consultó `ads_get_ad_accounts` para confirmar que `act_2530001557366648` (GT | Octopus Innovations) sigue activa y consultable.
- Se consultó `ads_get_ad_entities` (nivel cuenta) para confirmar la zona horaria real de la cuenta (`timezone_name=America/Guatemala`), confirmando que "hoy" de la cuenta = 2026-11-29 (casi final, ~9 min de cierre).
- Se consultó `ads_get_ad_entities` (nivel campaña) con `date_preset=today` (→ 29-nov) y `date_preset=yesterday` (→ 28-nov) para las 6 campañas lead-gen activas más las 2 de evento.
- Se consultó `ads_get_ad_entities` (nivel campaña, sin filtro de status) para listar el estado completo de la cuenta: 6 activas lead-gen + 2 de evento activas + 15 históricas en PAUSED (incluye SLV \| Beco, confirmada aún pausada).
- Se comparó `date_preset=yesterday` (28-nov) contra las cifras ya publicadas en [[Reports/2026-11-28 - Reporte Performance]], confirmando consistencia (leads idénticos, 17, gasto con drift marginal esperado: $71.21 vs. $70.48).
- Se consultó `ads_account_get_activity_logs` para el rango 2026-11-29 06:00 – 2026-11-30 06:00 UTC (día completo de la cuenta): 0 entradas, ni siquiera el cargo automático habitual de Meta — sin cambios manuales de campaña.
- Se ejecutó `ads_insights_anomaly_signal` sobre la cuenta: sin anomalías de solapamiento de subasta, fatiga de creativo o audiencia estrecha.
- Se ejecutó `ads_get_errors` sobre la cuenta: sin errores bloqueantes de publicación o entrega.
- Se auditó `git status`/`git log`: se detectó `HEAD` detached y `main` local 12 commits por detrás de `origin/main`; se corrigió con fast-forward, sin divergencia real ni pérdida de datos.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica (blendeada, 6 campañas lead-gen + 2 de evento) | 2026-11-29 (casi final, ~9 min de cierre) | 2026-11-28 (final, publicado) | Meta | Status |
|---|---|---|---|---|
| CPL Promedio | **$7.12** | $4.15 | $6-7 | 🔴 +71.6%, ligeramente por encima de la meta |
| Gasto Total | $99.72 | $70.48 | - | 🔴 +41.5% |
| Leads Totales | **14** | 17 | 4-5/día | 🟡 -17.6%, aún por encima de meta |
| CTR Promedio | 2.08% | 1.99% | 3-4% | 🟡 +0.09pp, sigue bajo meta |
| Impresiones | 11,996 | 8,739 | - | 🟢 +37.3% (mayor salto del período) |
| Clicks | 249 | 174 | - | 🟢 +43.1% |
| Campañas activas sin ningún lead | 1 (SLV Odoo) | 1 (GT Beco) | - | — Igual, cambia cuál |
| Mejor campaña del día | PY Odoo ($2.54 CPL, 4 leads) | PY Odoo ($1.83 CPL, 4 leads) | - | — |
| Peor campaña del día | GT Beco ($17.32 CPL, 1 lead) / SLV Odoo (0 leads) | GT Beco (0 leads) | - | — |
| Cambios de campaña ejecutados hoy | 0 | 0 | - | — |

---

## 📋 Proximas Acciones

- [x] Confirmar al cierre formal del 2026-11-29 si el CPL ($7.12) y el conteo de leads (14) se mantienen, o si hay atribución tardía — generar `Reports/2026-11-29 - Reporte Performance.md` una vez cierre el día. **Hecho:** cierre final publicado en [[Reports/2026-11-29 - Reporte Performance]] (CPL $7.23, 14 leads).
- [ ] **Investigar por qué SLV \| Odoo cayó de 4 leads a 0** manteniendo el gasto casi igual ($10.22 vs. $7.57) — el retroceso más marcado del día, en una campaña que venía de su mejor resultado histórico.
- [ ] **Documentar que la mejora de GT \| Odoo del 28-nov fue un pico aislado:** vuelve a CPL $13.48 (3 leads) tras el $4.24 (7 leads) de ayer — evaluar si el gasto ($40.43, el mayor de la cuenta) debería reducirse mientras no se estabilice por debajo de meta.
- [ ] Dar seguimiento a si el salto de tráfico (+37.3% impresiones, +43.1% clicks) sin aumento proporcional de leads indica fatiga de conversión o cambio en calidad de audiencia, aunque `ads_insights_anomaly_signal` no haya detectado nada aún.
- [ ] Confirmar que **PY \| Odoo** y **COL \| Odoo** sostienen su buen desempeño (CPL $2.54 y $2.83) otro día más antes de considerarlo estable.
- [ ] Dar seguimiento a si **SLV \| Beco**, pausada por Sebas Tenjo desde el 25-nov (ya 5 días), se reactiva, se reemplaza, o permanece pausada.
- [ ] Verificar en Ads Manager por qué **"Evento: Cotiza en segundos"** sigue en $0.00 de gasto (5º día consecutivo).
- [ ] Verificar en Ads Manager por qué **"Evento: El futuro de la gestión de nómina"** sigue sin reportar gasto ni métricas (~21 días).
- [ ] Seguir trabajando el CTR blendeado (2.08% vs. meta 3-4%) con pruebas A/B de creativo, evaluando primero por CTR y luego por CPL.
- [ ] Pendiente heredado: decidir el futuro de las ~15 campañas históricas pausadas.
- [ ] Pendiente heredado (recurrente desde el 20-nov): investigar la causa raíz de por qué cada rutina encuentra `HEAD`/`main` local desincronizado de `origin/main` al iniciar.
- [ ] Investigar por qué el activity log de hoy no registró ni el cargo automático de Meta (patrón distinto a días anteriores) — confirmar si es solo timing de cierre de ciclo o un cambio real.

---

## 🔗 Enlaces

- [[Reports/2026-11-28 - Reporte Performance]] — reporte final y verificado del día anterior, usado como base de comparación en esta nota.
- [[Daily notes/2026-11-29 - Resumen del Dia]] — nota del día anterior.
- Tags: #daily-note #summary #meta-ads #octopus
