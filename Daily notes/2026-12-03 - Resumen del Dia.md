---
date: 2026-12-03
aliases: [resumen-2026-12-03]
tags: [daily-note, summary, meta-ads, octopus]
---

# Resumen del Dia - 2026-12-03

> [!warning] Nota sobre la fecha y los datos (mismo desajuste de zona horaria de rutinas anteriores)
> Esta rutina se ejecutó a las **~05:53 UTC del 03-dic** (≈ 23:53 del 2026-12-02 en `America/Guatemala`, zona horaria de la cuenta `act_2530001557366648`). A esa hora el día local de la cuenta **todavía no cambiaba a 2026-12-03**: `date_preset=today` resolvió a **2026-12-02** (casi final, faltan ~7 minutos de cierre) y `date_preset=yesterday` resolvió a **2026-12-01** (final, ya publicado en [[Reports/2026-12-01 - Reporte Performance]]). Por lo tanto, los datos de "hoy" en esta nota corresponden en realidad al día **2026-12-02** (casi final) y la comparación es contra **2026-12-01** (final). Se mantiene el nombre de archivo `2026-12-03` siguiendo el mismo patrón de rutinas anteriores (fecha del sistema al momento de ejecutarse).
>
> **Verificación contra el reporte final del 1-dic:** al re-consultar `date_preset=yesterday` (2026-12-01) hoy, las cifras coinciden con el reporte final publicado con drift marginal esperado (gasto GT \| Odoo $34.43 hoy vs. $34.38 publicado; leads idénticos en las 4 campañas comparables: 1, 2, 2, 6). Consistente con el patrón de drift de días anteriores; no se corrige el reporte ya publicado.
>
> **Higiene de repositorio:** `git status` al iniciar mostró `HEAD` **detached** (no en `main`) por segunda vez en el período, con el contenido local idéntico a `origin/main` (ambos en `d07dcd6`). Se corrigió con `git checkout main` + `git pull --ff-only origin main` — fast-forward limpio sin conflictos ni pérdida de trabajo.

---

## 🎯 Campañas Revisadas

**🔔 Cambio mayor detectado hoy:** el equipo (Sebas Tenjo) tomó acción directa sobre la cuenta a las **8:01–8:02 AM (hora de Guatemala, 2026-12-02)** — primera actividad manual registrada en el activity log tras varios días consecutivos en cero. Se revisaron las campañas vía `ads_get_ad_entities` (nivel campaña y nivel ad set, `date_preset=today` → día real 2026-12-02, casi final):

| Campaña | Status | Gasto | Impresiones | Clicks | CTR | Leads | CPL | Cambio hoy |
|---|---|---|---|---|---|---|---|---|
| 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $5.00 | 915 | 16 | 1.75% | 3 | **$1.67** | Presupuesto ad set bajó de $8.00→$3.00/día |
| 🟡 PY \| Odoo \| CP \| Servicios | ACTIVE | $5.93 | 1,236 | 24 | 1.94% | 1 | $5.93 | Presupuesto ad set bajó de $8.00→$3.00/día |
| 🔴 GT \| Odoo \| CP \| Servicios | ACTIVE | $12.28 | 1,723 | 37 | 2.15% | 1 | $12.28 | Presupuesto ad set bajó de **$30.00→$3.00/día** |
| ⚪ COL \| Odoo \| CP \| Servicios | ACTIVE | $4.32 | 368 | 3 | 0.82% | 0 | — (2º día consecutivo en cero) | Presupuesto ad set bajó de $8.00→$3.00/día |
| ⚫ GT \| Beco \| CP \| Conjuntos | **PAUSADA hoy** (8:01 AM, Sebas Tenjo) | $2.98 (antes de pausar) | 409 | — | — | 0 | — | Status: Active → Inactive |
| ⚫ PY \| Beco \| CP \| Conjuntos | **PAUSADA hoy** (8:01 AM, Sebas Tenjo) | $1.99 (antes de pausar) | 373 | — | — | 1 | $1.99 | Status: Active → Inactive |
| ⚫ SLV \| Beco \| CP \| Conjuntos | **PAUSADA** (desde 25-nov, Sebas Tenjo) | $0.00 | 0 | 0 | — | 0 | — (pausada, 8º día consecutivo) | Sin cambios hoy |
| ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (8º día consecutivo en $0.00) | Sin cambios |
| ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | $0.00 | 0 | 0 | — | n/a | n/a (~24 días sin actividad) | Sin cambios |

**Blendeado cuenta completa (incluye el gasto de GT \| Beco y PY \| Beco antes de ser pausadas hoy):** Gasto $32.50, Impresiones 5,024, Clicks 93, CTR 1.85%, Leads 6, CPL $5.42.

**Resto de la cuenta — todo PAUSED** (~17 campañas históricas tras sumar GT \| Beco y PY \| Beco hoy: COL \| Beco, COL \| Odoo versión de prueba anterior, SLV \| Beco, 2x boosts de "Evento: Odoo en Acción", Pyme Colombia, Toma El control de tu pyme GT/USA, Accurate Partners - Loyalti, Odoo Test GT, Beco GT histórica, Pyme El Salvador, Conversión Clientes Potenciales MX/PY, 🟡 Conversión - Clientes Potenciales).

---

## 📊 Análisis e Insights

1. **Primera actividad manual del equipo en varios días:** tras 4-5 días consecutivos en cero (`ads_account_get_activity_logs` sin ninguna entrada), Sebas Tenjo ejecutó 6 acciones hoy a las 8:01–8:02 AM (hora Guatemala) vía Power Editor: pausó **GT \| Beco** y **PY \| Beco**, y recortó el presupuesto diario de los 4 ad sets "CP \| Advantage + Sugerencias \| OCT" (uno por cada campaña \| Odoo activa).
2. **Recorte de presupuesto significativo:** COL, PY y SLV \| Odoo bajaron de $8.00/día a $3.00/día cada una (-62.5%); **GT \| Odoo bajó de $30.00/día a $3.00/día (-90%)** — el recorte más agresivo de los cuatro, sobre la campaña que venía siendo la de mayor volumen y gasto de la cuenta.
3. **Se resuelve el pendiente de GT \| Beco:** la campaña llevaba 2 días consecutivos en cero leads con gasto subiendo (reportado como acción inmediata en [[Reports/2026-12-01 - Reporte Performance]]) — hoy fue pausada antes de generar ningún lead adicional, cortando el gasto sin retorno.
4. **PY \| Beco se pausó junto con GT \| Beco pese a tener 1 lead hoy (CPL $1.99)** — no mostraba el mismo problema de cero leads; su pausa parece una decisión conjunta de reasignar presupuesto hacia las campañas \| Odoo, no una reacción a bajo rendimiento propio.
5. **El CPL blendeado mejora a $5.42 (preliminar, día casi cerrado), dentro de meta ($6-7) por primera vez en el período documentado** — pero el contexto es distinto a una mejora orgánica: el gasto total cae -65.9% ($32.50 vs. $95.45 final ayer) y los leads caen -50% (6 vs. 12), ambos como consecuencia directa de los recortes de presupuesto y la pausa de Beco a media mañana, no de una mejor conversión por dólar gastado en igualdad de condiciones.
6. **GT \| Odoo retrocede con fuerza tras el recorte:** de 6 leads/CPL $5.73 (final, ayer) a apenas 1 lead/CPL $12.28 hoy — el recorte de $30→$3/día (aplicado a media mañana) limitó la entrega durante el resto del día en la campaña que más leads venía generando.
7. **SLV \| Odoo es la gran ganadora del día:** sube a 3 leads con CPL **$1.67**, el mejor resultado individual del período documentado, a pesar (o quizás gracias a la eficiencia relativa) del recorte de presupuesto a $3/día.
8. **COL \| Odoo acumula su 2º día consecutivo en cero leads** (0 ayer, 0 hoy) — sigue sin resolverse el pendiente señalado en el reporte anterior, ahora además con presupuesto reducido a $3/día.
9. **Tráfico cae fuertemente vs. ayer:** impresiones 5,024 (preliminar) vs. 15,703 (final ayer), -68.0%; clicks 93 vs. 285, -67.4% — esperable dado el recorte de presupuesto combinado de ~$42/día sólo en las 4 campañas \| Odoo, más la pausa de dos campañas adicionales.
10. **El CTR blendeado se mantiene estable:** ~1.85% (preliminar, hoy) vs. 1.81% (final, ayer) — sin cambio estructural, sigue bajo la meta 3-4%.
11. **`ads_insights_anomaly_signal` no detectó anomalías** (solapamiento de subasta, fatiga de creativo, audiencia estrecha) y **`ads_get_errors` no devolvió errores** de entrega/publicación — la caída de tráfico y leads es completamente explicable por los cambios manuales detectados, no por un problema técnico.
12. **SLV \| Beco** sigue pausada sin novedad (8º día consecutivo desde que Sebas Tenjo la pausó el 25-nov) — ahora se suman GT \| Beco y PY \| Beco al grupo de campañas Beco inactivas; de las 3 campañas \| Beco de la cuenta, las 3 están pausadas.
13. **Ambos eventos (`EVENT_RESPONSES`) siguen sin actividad:** "Cotiza en segundos" 8º día consecutivo en $0.00 de gasto; "El futuro de la gestión de nómina" ~24 días sin reportar métricas.
14. No hubo investigación externa de competencia ni tendencias de mercado por parte de esta rutina.

---

## ✏️ Cambios Realizados

**Por esta rutina (Claude Code):** ninguno en las campañas — rutina de solo lectura/análisis (`ads_get_ad_accounts` vía contexto previo, `ads_get_ad_entities` a nivel cuenta/campaña/ad set con `date_preset=today`/`yesterday` y sin filtro de status, `ads_account_get_activity_logs`, `ads_insights_anomaly_signal`, `ads_get_errors`); no se modificó presupuesto, targeting, copy ni creativo de ninguna campaña.

**Cambios manuales en Meta (detectados vía `ads_account_get_activity_logs`, actor: Sebas Tenjo, app: Power Editor, 2026-12-02 entre 8:01–8:02 AM hora de Guatemala):**
- 🔴 **GT \| Beco \| CP \| Conjuntos** — status cambiado de Active a Inactive (pausada).
- 🔴 **PY \| Beco \| CP \| Conjuntos** — status cambiado de Active a Inactive (pausada).
- 💰 Ad set **CP \| Advantage + Sugerencias \| OCT** (bajo **COL \| Odoo**) — presupuesto diario $8.00 → $3.00.
- 💰 Ad set **CP \| Advantage + Sugerencias \| OCT** (bajo **PY \| Odoo**) — presupuesto diario $8.00 → $3.00.
- 💰 Ad set **CP \| Advantage + Sugerencias \| OCT** (bajo **SLV \| Odoo**) — presupuesto diario $8.00 → $3.00.
- 💰 Ad set **CP \| Advantage + Sugerencias \| OCT** (bajo **GT \| Odoo**) — presupuesto diario **$30.00 → $3.00**.

**Repositorio:** `HEAD` se encontró **detached** al iniciar la rutina (segunda vez en el período), con el contenido local ya idéntico a `origin/main`. Se corrigió con `git checkout main` + `git pull --ff-only origin main` — fast-forward limpio, sin conflictos ni pérdida de trabajo.

---

## 🔬 Investigación Realizada

- Se confirmó la zona horaria real de la cuenta (`timezone_name=America/Guatemala`) vía `ads_get_ad_entities` a nivel cuenta, confirmando que "hoy" de la cuenta = 2026-12-02 (casi final, ~7 min de cierre).
- Se consultó `ads_get_ad_entities` (nivel campaña) con `date_preset=today` (→ 2-dic) y `date_preset=yesterday` (→ 1-dic) filtrando `effective_status=ACTIVE`, para las 4 campañas \| Odoo activas y los 2 eventos.
- Se consultó `ads_get_ad_entities` (nivel campaña, sin filtro de status, límite 30) para listar el estado completo de la cuenta: 4 activas lead-gen + 2 de evento activas + 17 históricas/recién pausadas en PAUSED.
- Se consultó `ads_get_ad_entities` (nivel ad set) sobre los 4 ad sets "CP \| Advantage + Sugerencias \| OCT" identificados en el activity log, confirmando campaña padre, presupuesto actual ($3.00/día cada uno) y gasto/leads del día.
- Se comparó `date_preset=yesterday` (1-dic) contra las cifras ya publicadas en [[Reports/2026-12-01 - Reporte Performance]], confirmando consistencia (leads idénticos: 1, 2, 2, 6; gasto con drift marginal esperado, ej. GT \| Odoo $34.43 hoy vs. $34.38 publicado).
- Se consultó `ads_account_get_activity_logs` para el rango 2026-12-02 06:00 – 2026-12-03 06:00 UTC (día completo de la cuenta): **6 entradas** — primera actividad manual tras varios días en cero (ver sección Cambios Realizados).
- Se consultó `ads_account_get_activity_logs` para el rango 2026-12-01 06:00 – 2026-12-02 06:00 UTC: **0 entradas** — confirma que el día anterior (1-dic) siguió sin ninguna actividad manual ni cargo automático de Meta.
- Se ejecutó `ads_insights_anomaly_signal` sobre la cuenta: sin anomalías de solapamiento de subasta, fatiga de creativo o audiencia estrecha.
- Se ejecutó `ads_get_errors` sobre la cuenta: sin errores bloqueantes de publicación o entrega.
- Se auditó `git status`/`git fetch`/`git diff`: `HEAD` detached detectado (idéntico a `origin/main`) y corregido (`git checkout main` + `git pull --ff-only`), fast-forward limpio.
- No se realizó investigación externa de competencia ni tendencias de mercado.

---

## 📊 Datos Clave del Día

| Métrica (blendeada, cuenta completa — incluye Beco antes de pausar) | 2026-12-02 (casi final, ~7 min de cierre) | 2026-12-01 (final, publicado) | Meta | Status |
|---|---|---|---|---|
| CPL Promedio | **$5.42** | $7.95 | $6-7 | 🟢 -31.8%, dentro de meta por primera vez, pero por recorte de presupuesto, no mejora orgánica |
| Gasto Total | $32.50 | $95.45 | - | 🔴 -65.9% (recorte de presupuesto + pausa de 2 campañas a media mañana) |
| Leads Totales | 6 | 12 | 4-5/día | 🟢 -50.0% pero aún dentro/sobre meta diaria |
| CTR Promedio | ~1.85% | 1.81% | 3-4% | 🔴 +0.04pp, sin cambio estructural, sigue bajo meta |
| Impresiones | 5,024 | 15,703 | - | 🔴 -68.0% |
| Clicks | 93 | 285 | - | 🔴 -67.4% |
| Campañas activas sin ningún lead | 1 (COL Odoo, 2º día) + GT Beco (pausada hoy, también en cero) | 2 (COL Odoo, GT Beco) | - | 🟡 COL Odoo repite por 2º día consecutivo |
| Mejor campaña del día | SLV Odoo ($1.67 CPL, 3 leads) | PY Beco ($4.96 CPL, 2 leads) | - | — |
| Peor campaña del día | GT Odoo ($12.28 CPL, 1 lead) | COL Odoo / GT Beco (0 leads) | - | — |
| Cambios de campaña ejecutados hoy | **6** (2 pausas + 4 recortes de presupuesto) | 0 | - | 🔔 Primera actividad manual en varios días |

---

## 📋 Proximas Acciones

- [x] Confirmar al cierre formal del 2026-12-02 si el CPL ($5.42) y el conteo de leads (6) suben o bajan por atribución tardía — generar `Reports/2026-12-02 - Reporte Performance.md` cuando cierre el día. **Hecho:** cierre final publicado en [[Reports/2026-12-02 - Reporte Performance]] (CPL $5.44, 6 leads).
- [ ] **Evaluar si el recorte de presupuesto de GT \| Odoo ($30→$3/día, -90%) es la decisión correcta** — era la campaña de mayor volumen de leads (6 el día final anterior); confirmar con Sebas Tenjo la lógica detrás del recorte y si se mantendrá o se revertirá parcialmente tras ver el impacto de un día completo con el nuevo presupuesto.
- [ ] **Dar seguimiento al impacto de los recortes de presupuesto en COL, PY y SLV \| Odoo** ($8→$3/día cada una) durante al menos 2-3 días más antes de evaluar si el ahorro de gasto compensa la caída de volumen.
- [ ] **Confirmar con el equipo por qué se pausó PY \| Beco** junto con GT \| Beco — a diferencia de GT \| Beco, PY \| Beco no mostraba el problema de cero leads (tenía 1 lead el día de la pausa); confirmar si fue intencional o un error al pausar ambas Beco juntas.
- [ ] **Seguir investigando por qué COL \| Odoo lleva 2 días consecutivos en cero leads** (ahora con presupuesto reducido a $3/día, lo que puede dificultar aún más la recuperación).
- [ ] Dar seguimiento a si **SLV \| Beco**, pausada desde el 25-nov (8 días), se reactiva, se reemplaza, o permanece pausada — ahora las 3 campañas \| Beco de la cuenta están pausadas.
- [ ] Verificar en Ads Manager por qué **"Evento: Cotiza en segundos"** sigue en $0.00 de gasto (8º día consecutivo).
- [ ] Verificar en Ads Manager por qué **"Evento: El futuro de la gestión de nómina"** sigue sin reportar gasto ni métricas (~24 días).
- [ ] Seguir trabajando el CTR blendeado (~1.81-1.85% vs. meta 3-4%) con pruebas A/B de creativo, evaluando primero por CTR y luego por CPL.
- [ ] Pendiente heredado: decidir el futuro de las ~17 campañas históricas pausadas (incluyendo ahora GT \| Beco y PY \| Beco).
- [ ] Pendiente heredado: vigilar que el `HEAD` local de la rutina no vuelva a quedar detached o desincronizado de `main`/`origin/main` en próximas ejecuciones (segunda vez en el período que aparece este patrón; hoy se corrigió sin incidentes ni divergencia de contenido).

---

## 🔗 Enlaces

- [[Reports/2026-12-01 - Reporte Performance]] — reporte final y verificado del día anterior, usado como base de comparación en esta nota.
- [[Daily notes/2026-12-02 - Resumen del Dia]] — nota del día anterior.
- Tags: #daily-note #summary #meta-ads #octopus
