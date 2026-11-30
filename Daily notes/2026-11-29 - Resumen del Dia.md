---
date: 2026-11-29
aliases: [resumen-2026-11-29]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2026-11-29

> [!success] ✅ Cierre confirmado (actualizado 2026-11-30 vía reporte final)
> El cierre formal del día confirma el CPL ($7.23 final vs. $7.12 preliminar) y los 14 leads reportados abajo, con drift marginal esperado en gasto ($101.20 final vs. $99.72 preliminar) e impresiones (12,148 vs. 11,996) — sin atribución tardía significativa. El CPL queda levemente sobre la meta ($6-7) y revierte gran parte de la mejora histórica del 28-nov. El retroceso más marcado es SLV \| Odoo, que cae de 4 leads a 0. Ver reporte completo y recomendaciones en [[Reports/2026-11-29 - Reporte Performance]].

> [!warning] Nota sobre la fecha y los datos (mismo desajuste de zona horaria de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:51 UTC del 29-nov** (≈ 23:51 del 2026-11-28 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta **todavía no cambiaba a 2026-11-29**: `date_preset=today` resolvió a **2026-11-28** (casi final, faltan ~9 minutos de cierre) y `date_preset=yesterday` resolvió a **2026-11-27** (final, ya publicado en [[Reports/2026-11-27 - Reporte Performance]]). Por lo tanto, los datos de "hoy" en esta nota corresponden en realidad al día **2026-11-28** (casi final) y la comparación es contra **2026-11-27** (final). Se mantiene el nombre de archivo `2026-11-29` siguiendo el mismo patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse).
>
> **Verificación contra el reporte final del 27-nov:** al re-consultar `date_preset=yesterday` (2026-11-27) hoy, las cifras coinciden con el reporte final publicado con drift marginal esperado (gasto blendeado $67.39 hoy vs. $67.06 publicado; leads idénticos, 8, en todas las campañas). Consistente con el patrón de drift de días anteriores; no se corrige el reporte ya publicado.
>
> **Higiene de repositorio:** `git status` al iniciar mostró `HEAD` **detached**, 10 commits por delante de la rama local `main` (que seguía en `c7e0402`, "Add Daily Performance Report - 2026-11-22"). Se corrigió con `git checkout main && git fetch origin && git merge --ff-only origin/main` — fast-forward limpio hasta `e2a5213`, sin pérdida de datos ni divergencia real con `origin`. Este problema se repite rutina tras rutina desde el 20-nov; sigue pendiente investigar la causa raíz.

---

## 🎯 Campañas Revisadas

Se revisaron las 6 campañas lead-gen activas + 2 de evento vía `ads_get_ad_entities` (nivel campaña, `date_preset=today` → día real 2026-11-28, casi final, ~9 min de cierre restantes):

| Campaña | Status | Gasto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|
| 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $7.57 | 895 | 24 | 2.68% | 4 | **$1.89** |
| 🟢 PY \| Odoo \| CP \| Servicios | ACTIVE | $7.28 | 1,179 | 27 | 2.29% | 4 | **$1.82** |
| 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $29.52 | 3,595 | 73 | 2.03% | 7 | $4.22 |
| 🟡 COL \| Odoo \| CP \| Servicios | ACTIVE | $5.52 | 502 | 7 | 1.39% | 1 | $5.52 |
| 🟡 PY \| Beco \| CP \| Conjuntos | ACTIVE | $5.91 | 953 | 14 | 1.47% | 1 | $5.91 |
| 🔴 GT \| Beco \| CP \| Conjuntos | ACTIVE | $14.21 | 1,534 | 29 | 1.89% | 0 | — (sin leads) |
| ⚫ SLV \| Beco \| CP \| Conjuntos | **PAUSADA** (desde 25-nov, 14:24h, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (pausada, 5º día consecutivo) |
| ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a |

**Resto de la cuenta — todo PAUSED** (~15 campañas históricas, confirmado vía `ads_get_ad_entities` sin filtro de status: COL \| Beco, COL \| Odoo versión de prueba anterior, SLV \| Beco, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales — sin cambios desde días anteriores).

**🔔 Actividad detectada hoy en Meta (vía `ads_account_get_activity_logs`, rango 2026-11-28 06:00 – 2026-11-29 06:00 UTC):** **1 entrada** — `Account billed` (actor "Meta", sistema), cargo automático de **$900.00 USD** a la cuenta. Ningún cambio manual de campaña, presupuesto, targeting o creativo por parte del equipo. SLV \| Beco sigue pausada tal como quedó el 25-nov.

---

## 📊 Análisis e Insights

1. **🚀 Mejor día del período documentado, por amplio margen:** el CPL blendeado cae a **$4.12** (-50.8% vs. $8.38 publicado ayer) y los leads **más que se duplican**: 17 hoy vs. 8 ayer (+112.5%), con gasto casi plano (+4.4%, $70.01 vs. $67.06). Ningún día anterior documentado en esta bóveda alcanza un CPL blendeado bajo $6; hoy queda muy por debajo incluso de la meta ($6-7).
2. **GT \| Odoo revierte de golpe su racha de deterioro de 5 días:** CPL $5.06 (24-nov) → $10.42 → $12.24 → $12.83 (27-nov) → **$4.22** (hoy), con leads saltando de 2 a 7 — la mayor mejora individual del día y, pese a seguir siendo la campaña de mayor gasto ($29.52), vuelve a quedar dentro de rango saludable.
3. **SLV \| Odoo y PY \| Odoo tienen su mejor día histórico registrado:** SLV pasa de 1 a 4 leads (CPL $7.20 → $1.89, -74%) y PY de 2 a 4 leads (CPL $3.43 → $1.82, -47%) — ambas muy por debajo de la meta $6-7.
4. **GT \| Beco es la única campaña que retrocede, y de forma notable:** de 2 leads (CPL $6.73, dentro de meta) a **0 leads** hoy, a pesar de mantener el mayor gasto después de GT \| Odoo ($14.21, +5.5% vs. ayer) — rompe la mejora generalizada del resto de la cuenta.
5. **COL \| Odoo se recupera de cero:** 0 → 1 lead (CPL $5.52), revirtiendo el cero de ayer.
6. **PY \| Beco mejora levemente:** CPL $6.73 → $5.91 (-12.2%), manteniendo 1 lead, ahora dentro de meta.
7. **No se detectó ningún cambio manual que explique la mejora generalizada** (`ads_account_get_activity_logs` solo registra el cargo automático de Meta, sin ajustes de presupuesto/targeting/creativo por el equipo) — la mejora parece atribuible a dinámica de subasta/entrega, no a una acción deliberada; pendiente de confirmar en Ads Manager.
8. **El CTR blendeado se mantiene prácticamente estable:** 2.01% vs. 1.99% ayer (+0.02pp), sigue bajo la meta 3-4% a pesar del salto en leads.
9. **La caída de tráfico de días anteriores se detiene:** impresiones +0.3% (8,658 vs. 8,631) y clicks +1.2% (174 vs. 172) vs. el día anterior — primera estabilización tras varios días de caída sostenida, aunque sin recuperar los niveles previos a esa caída (~11,000 impresiones).
10. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) y **`ads_get_errors` no devolvió errores** de entrega/publicación — ninguna señal negativa que contraste con la mejora observada.
11. **SLV \| Beco sigue pausada sin novedad** (5º día consecutivo desde que Sebas Tenjo la pausó el 25-nov).
12. **Evento "El futuro de la gestión de nómina"** sigue sin gasto/impresiones por ~20º día consecutivo; **Evento "Cotiza en segundos"** continúa en $0.00 de gasto (4º día consecutivo en cero, tras caer desde $6.59 el 25-nov).
13. No hubo otra sesión de Claude Code activa en la cuenta hoy aparte de esta rutina, y no se realizó investigación externa de competencia o tendencias de mercado.
14. **Dato pendiente de cierre:** como se explica en la nota de advertencia arriba, los números de "hoy" (2026-11-28) están casi finales (~9 minutos de cierre restantes); se espera que la rutina de reporte final confirme estas cifras con una variación marginal, dado que es el mejor día del período y conviene descartar atribución tardía antes de celebrar el resultado.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno en las campañas lead-gen — rutina de solo lectura/análisis (`ads_get_ad_accounts`, `ads_get_ad_entities` con `date_preset=today`/`yesterday` y sin filtro de status, `ads_account_get_activity_logs`, `ads_insights_anomaly_signal`, `ads_get_errors`); no se modificó presupuesto, targeting, copy ni creativo de ninguna campaña.

**Cambios manuales en Meta:** ninguno detectado hoy — el activity log del día completo de la cuenta solo registró un cargo automático de Meta (`Account billed`, $900.00), sin ninguna acción de un miembro del equipo.

**Repositorio:** se corrigió un desajuste de `HEAD`/`main` local (fast-forward de 10 commits hasta `origin/main`, sin pérdida de datos) — ver nota de advertencia arriba. Problema recurrente desde el 20-nov, causa raíz aún sin investigar.

---

## 🔬 Investigación Realizada

- Se consultó `ads_get_ad_accounts` para confirmar que `act_2530001557366648` (GT | Octopus Innovations) sigue activa y consultable.
- Se consultó `ads_get_ad_entities` (nivel cuenta) para confirmar la zona horaria real de la cuenta (`timezone_name=America/Guatemala`), confirmando que "hoy" de la cuenta = 2026-11-28 (casi final, ~9 min de cierre).
- Se consultó `ads_get_ad_entities` (nivel campaña) con `date_preset=today` (→ 28-nov) y `date_preset=yesterday` (→ 27-nov) para las 6 campañas lead-gen activas más las 2 de evento.
- Se consultó `ads_get_ad_entities` (nivel campaña, sin filtro de status) para listar el estado completo de la cuenta: 6 activas lead-gen + 2 de evento activas + 15 históricas en PAUSED (incluye SLV \| Beco, confirmada aún pausada).
- Se comparó `date_preset=yesterday` (27-nov) contra las cifras ya publicadas en [[Reports/2026-11-27 - Reporte Performance]], confirmando consistencia (leads idénticos, gasto con drift marginal esperado).
- Se consultó `ads_account_get_activity_logs` para el rango 2026-11-28 06:00 – 2026-11-29 06:00 UTC (día completo de la cuenta): 1 entrada, un cargo automático de Meta (`Account billed`, $900.00), sin cambios manuales de campaña.
- Se ejecutó `ads_insights_anomaly_signal` sobre la cuenta: sin anomalías de solapamiento de subasta, fatiga de creativo o audiencia estrecha.
- Se ejecutó `ads_get_errors` sobre la cuenta: sin errores bloqueantes de publicación o entrega.
- Se auditó `git status`/`git log`: se detectó `HEAD` detached y `main` local 10 commits por detrás de `origin/main`; se corrigió con fast-forward, sin divergencia real ni pérdida de datos.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica (blendeada, 6 campañas lead-gen + 2 de evento) | 2026-11-28 (casi final, ~9 min de cierre) | 2026-11-27 (final, publicado) | Meta | Status |
|---|---|---|---|---|
| CPL Promedio | **$4.12** | $8.38 | $6-7 | 🟢 Mejor día del período, -50.8%, muy bajo meta |
| Gasto Total | $70.01 | $67.06 | - | 🟡 +4.4% |
| Leads Totales | **17** | 8 | 4-5/día | 🟢 +112.5%, muy por encima de meta |
| CTR Promedio | 2.01% | 1.99% | 3-4% | 🟡 +0.02pp, estable, sigue bajo meta |
| Impresiones | 8,658 | 8,631 | - | 🟢 +0.3% (se detiene la caída de días previos) |
| Clicks | 174 | 172 | - | 🟢 +1.2% |
| Campañas activas sin ningún lead | 1 (GT Beco) | 1 (COL Odoo) | - | — Igual, cambia cuál |
| Mejor campaña del día | PY Odoo ($1.82 CPL, 4 leads) | PY Odoo ($3.43 CPL, 2 leads) | - | — |
| Cambios de campaña ejecutados hoy | 0 | 0 | - | — |

---

## 📋 Proximas Acciones

- [ ] **Confirmar al cierre formal del 2026-11-28 que el CPL ($4.12) y los 17 leads se mantienen** y no hay atribución tardía que infle el resultado — generar `Reports/2026-11-28 - Reporte Performance.md` una vez cierre el día.
- [ ] **Investigar en Ads Manager qué impulsó la mejora generalizada de hoy** (GT Odoo, SLV Odoo, PY Odoo), ya que el activity log no registró ningún cambio manual — podría ser dinámica de subasta/aprendizaje del algoritmo; documentar la causa si se identifica, para intentar replicarla.
- [ ] **Investigar por qué GT \| Beco cayó a cero leads hoy** pese a mantener (incluso subir) su gasto, siendo la única campaña que retrocede en un día generalizadamente bueno.
- [ ] Confirmar que la recuperación de **GT \| Odoo** (CPL $12.83 → $4.22) no es un pico aislado tras 5 días consecutivos de deterioro.
- [ ] Confirmar que **SLV \| Odoo** y **PY \| Odoo** sostienen su mejor día histórico (CPL $1.89 y $1.82) y no son resultado de atribución tardía.
- [ ] Dar seguimiento a si **SLV \| Beco**, pausada por Sebas Tenjo desde el 25-nov (ya 5 días), se reactiva, se reemplaza, o permanece pausada.
- [ ] Verificar en Ads Manager por qué **"Evento: Cotiza en segundos"** sigue en $0.00 de gasto (4º día consecutivo).
- [ ] Verificar en Ads Manager por qué **"Evento: El futuro de la gestión de nómina"** sigue sin reportar gasto ni métricas (~20 días).
- [ ] Seguir trabajando el CTR blendeado (2.01% vs. meta 3-4%, estable pero bajo meta) con pruebas A/B de creativo, evaluando primero por CTR y luego por CPL.
- [ ] Pendiente heredado: decidir el futuro de las ~15 campañas históricas pausadas.
- [ ] Pendiente heredado (recurrente desde el 20-nov): investigar la causa raíz de por qué cada rutina encuentra `HEAD`/`main` local desincronizado de `origin/main` al iniciar.

---

## 🔗 Enlaces

- [[Reports/2026-11-27 - Reporte Performance]] — reporte final y verificado del día anterior, usado como base de comparación en esta nota.
- [[Daily notes/2026-11-28 - Resumen del Dia]] — nota del día anterior.
- Tags: #daily-note #summary #meta-ads #octopus
