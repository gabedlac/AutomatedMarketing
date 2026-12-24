---
date: 2026-12-23
report-type: Daily
period: 2026-12-23
campaign: GT | Octopus Innovations (act_2530001557366648)
tags: [daily-note, performance, meta-ads, octopus]
---

# 📊 Reporte Performance - 2026-12-23

## 📋 Resumen Ejecutivo

**Cuenta:** GT | Octopus Innovations (`act_2530001557366648`)
**Período:** 2026-12-23 (día completo, zona horaria de la cuenta — America/Guatemala)
**Generado:** 2026-12-24, datos finales (`date_preset=yesterday` resuelto a `2026-12-23`, ejecutado a las ~13:05 UTC / ~07:05 America/Guatemala — día cerrado desde las 06:00 UTC)

### 🎯 Métricas Clave (blendeado, 3 campañas Odoo activas + 2 de evento sin actividad)

| Métrica | Valor | Meta | Status |
|---|---|---|---|
| CPL (Costo por Lead) | **$4.07** | $6-7 | 🟢 **Primer día dentro (incluso por debajo) de la meta** — -75.0% vs. ayer ($16.27) |
| CTR | 2.30% | 3-4% | 🟡 Mejora pero sigue bajo meta — +0.54pp vs. ayer (1.76%) |
| Leads Totales | **16** | 4-5/día | 🟢 **Más del triple de la meta** — +300% vs. ayer (4), máximo del período documentado |
| Gasto Total | $65.17 | — | ⚪ Prácticamente plano vs. ayer ($65.09, +0.12%) |
| ROAS | No aplica | — | — (campañas de Leads/Evento, sin valor de conversión asignado) |
| Impresiones | 8,641 | — | ⚪ +0.65% vs. ayer (8,585) |
| Clicks | 199 | — | 🟢 +31.8% vs. ayer (151) |

> **Nota sobre ROAS:** no aplica porque todas las campañas activas tienen objetivo `OUTCOME_LEADS` (generación de leads) o `EVENT_RESPONSES` (campañas de evento), sin pixel de valor de compra asociado.

> 🟢 **Mejor día del período documentado, por amplio margen: las 3 campañas activas cumplen la meta de CPL simultáneamente por primera vez, y la cuenta genera más del triple de leads de la meta diaria, con el mismo nivel de gasto que ayer.** El CPL blendeado cae de $16.27 (final, 22-dic) a **$4.07 (-75.0%)**, muy por debajo incluso del piso de meta ($6-7), mientras los leads se disparan de 4 a **16 (+300%)** — sin que el gasto se mueva (+0.12%, $65.09→$65.17) ni que haya cambios manuales de presupuesto, targeting, copy o creativo (`ads_account_get_activity_logs`: 0 entradas en las 24h de cuenta). **GT, que venía de 3 días consecutivos de deterioro de CPL ($6.69→$13.84→$23.26), da un giro radical a $4.75 (10 leads, su mejor CPL del período)**; **SLV mantiene el mejor CPL de la cuenta ($2.23, 4 leads)**; **COL rompe su racha de 2 días sin ningún lead y convierte 2, con CPL $4.40**. `ads_insights_anomaly_signal` no marcó ninguna anomalía (sin solapamiento de subasta, fatiga de creativo ni audiencia estrecha) y `ads_get_errors` devolvió lista limpia — la mejora **no tiene una causa técnica ni manual identificable** con las herramientas disponibles; se documenta como una mejora genuina de conversión a verificar si se sostiene. Ver Performance por Campaña e Insights.

---

## 📈 Performance por Campaña (ranked por CPL)

| # | Campaña | Status | Presupuesto/día | Gasto | % Presupuesto | Impresiones | Clicks | CTR | Leads | CPL |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 🟢 SLV \| Odoo \| CP \| Servicios | ACTIVE | $8 | $8.91 | 111.4% | 1,235 | 38 | **3.08%** (mejor CTR del día) | 4 | **$2.23** (mejor CPL del día, muy por debajo de meta) |
| 2 | 🟢 COL \| Odoo \| CP \| Servicios | ACTIVE | $8 | $8.79 | 109.9% | 919 | 19 | 2.07% | 2 | **$4.40** (dentro de meta, rompe racha de 2 días sin leads) |
| 3 | 🟢 GT \| Odoo \| CP \| Servicios | ACTIVE | $45 | $47.47 | 105.5% | 6,487 | 142 | 2.19% | 10 | **$4.75** (giro radical tras 3 días de deterioro; mejor CPL del período para esta campaña) |
| — | ⚫ PY \| Odoo \| CP \| Servicios | PAUSADA (desde 17-dic 10:05 AM, Sebas Tenjo) | $8 | $0.00 | — | 0 | 0 | — | 0 | — (8º día completo pausada) |
| — | ⚫ GT \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (24º día) |
| — | ⚫ PY \| Beco \| CP \| Conjuntos | PAUSADA (desde 02-dic) | — | $0.00 | — | 0 | 0 | — | 0 | — (24º día) |
| — | ⚫ SLV \| Beco \| CP \| Conjuntos | PAUSADA (desde 25-nov) | — | $0.00 | — | 0 | 0 | — | 0 | — (32º día consecutivo) |
| — | ⚪ Evento: Cotiza en segundos y cierra ventas desde el celular (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (32º día consecutivo sin gasto) |
| — | ⚪ Evento: El futuro de la gestión de nómina (Odoo) | ACTIVE (EVENT_RESPONSES, no lead-gen) | — | $0.00 | — | 0 | 0 | — | n/a | n/a (sin actividad) |

**Las 3 campañas activas cumplen la meta de CPL simultáneamente por primera vez en el período documentado** (SLV $2.23, COL $4.40, GT $4.75 — todas por debajo del piso de meta de $6), y las 3 generan leads el mismo día (algo que no ocurría desde antes del 21-dic, cuando SLV y COL cayeron a cero).

**GT sigue concentrando el mayor gasto de la cuenta (72.8% de $65.17) pero ahora también el 62.5% de los leads (10 de 16)** — a diferencia de los días anteriores, donde su peso en gasto no se traducía en una proporción equivalente de leads a buen costo; hoy su CPL ($4.75) es incluso mejor que el de COL.

**Las 3 campañas activas sostienen el sobregasto de presupuesto diario (105.5%-111.4%)**, en línea con el patrón habitual de la cuenta de los últimos días, sin cambios bruscos vs. el 22-dic (103.4%-119.3%).

**Resto de la cuenta:** 18 campañas históricas adicionales PAUSED sin gasto ni actividad (confirmadas vía `ads_get_ad_entities`, sin cambios vs. días anteriores), más PY \| Odoo (pausada desde el 17-dic) y las 3 \| Beco. Presupuestos diarios confirmados vía campañas y reportes anteriores: $45 GT, $8 SLV/COL/PY — sin cambios.

---

## 💡 Insights Clave y Análisis

1. **Mejor día del período documentado, por amplio margen: CPL cae -75% y leads se triplican, con el gasto prácticamente plano.** El CPL blendeado pasa de $16.27 (final, 22-dic) a **$4.07 (-75.0%)**, por debajo incluso del piso de meta ($6-7); los leads pasan de 4 a **16 (+300%)**, muy por encima del techo de meta (4-5/día); el gasto apenas sube +0.12% ($65.09→$65.17). Es la primera vez en el período documentado que la cuenta cumple ambas metas (CPL y volumen de leads) el mismo día.
2. **GT \| Odoo revierte por completo 3 días consecutivos de deterioro de CPL:** ~$6.69 (20-dic) → $13.84 (21-dic) → $23.26 (22-dic) → **$4.75 (23-dic, hoy)** — su mejor CPL de todo el período documentado, además de su mayor volumen de leads (10, frente a 2-3/día en los días previos) con el mismo presupuesto ($45/día). Es la campaña que más pesa en el gasto de la cuenta (72.8%) y hoy también la de mejor eficiencia relativa a su volumen.
3. **COL \| Odoo rompe su racha de 2 días consecutivos sin ningún lead** (21-dic y 22-dic: 0 leads pese a buen CTR) y convierte 2 leads hoy con CPL $4.40, dentro de meta — resuelve, al menos por hoy, la preocupación de un posible problema estructural en el formulario o la landing señalada en los dos reportes anteriores.
4. **SLV \| Odoo sostiene su buen desempeño por segundo día consecutivo y mejora aún más:** de $4.77 (22-dic, dentro de meta) a **$2.23 (23-dic, el mejor CPL de la cuenta)**, duplicando sus leads (2→4) con un gasto casi idéntico ($9.54→$8.91) — ya no parece un repunte puntual aislado tras el día en cero del 21-dic, sino una mejora sostenida.
5. **`ads_insights_anomaly_signal` no detectó ninguna anomalía a nivel cuenta** (sin solapamiento de subasta, fatiga de creativo ni audiencia estrecha) y **`ads_get_errors` devolvió lista limpia (`[]`)**, sin errores de entrega o publicación. Al igual que el deterioro de días anteriores no tuvo causa técnica identificable, esta mejora tampoco la tiene con las herramientas disponibles — no hay evidencia de que sea producto de un cambio de configuración.
6. **`ads_account_get_activity_logs` no registró ninguna entrada en las 24h de cuenta (2026-12-23 06:00 – 2026-12-24 06:00 UTC)** — ni cambios manuales de presupuesto, targeting, copy o creativo, ni siquiera el cobro automático de Meta que sí apareció en los dos reportes anteriores. La mejora ocurre sin ninguna intervención registrada del equipo ni evento de facturación ese día.
7. **Clicks suben +31.8% (151→199) con impresiones casi planas (+0.65%)**, empujando el CTR blendeado de 1.76% a 2.30% (+0.54pp) — el mayor salto de CTR del período documentado, aunque la cuenta sigue bajo el piso de meta de 3-4%. El salto de CTR es menor en magnitud que el salto de leads, por lo que la mejora de conversión (leads/clicks) explica una parte mayor de la ganancia que la mejora de exposición.
8. **Octavo día completo con PY pausada** (desde la pausa manual de Sebas Tenjo el 17-dic a las 10:05 AM) — cero actividad, cero gasto. Sin cambios manuales nuevos registrados.
9. Las 3 campañas \| Beco de la cuenta siguen pausadas sin novedad (GT y PY desde el 02-dic, 24º día; SLV desde el 25-nov, 32º día consecutivo). Ambos eventos (`EVENT_RESPONSES`) continúan sin actividad propia — "Cotiza en segundos" lleva ya 32 días consecutivos en $0.00 de gasto.
10. No hubo investigación externa de competencia ni de tendencias de mercado por parte de esta rutina.

---

## ✅ Recomendaciones Accionables

### Inmediatas
- [ ] **Dar seguimiento prioritario a si la mejora se sostiene mañana** — es un solo día de datos; sin causa técnica ni manual identificable, no se puede descartar que sea una fluctuación puntual de subasta/audiencia, igual que la caída del 21-dic tampoco tuvo causa identificable.
- [ ] **Documentar y preservar lo que esté funcionando hoy en GT, SLV y COL** (creativo, audiencia, horario de entrega) antes de cualquier cambio manual futuro, dado que las 3 campañas mejoraron el mismo día sin intervención registrada — si se pierde el patrón no habrá forma de replicarlo intencionalmente.
- [ ] **Confirmar si COL realmente resolvió su problema de conversión** o si los 2 leads de hoy son un evento aislado — mantener el campaign bajo observación un día más antes de descartar la hipótesis de formulario/landing señalada en los dos reportes anteriores.

### Corto plazo
- [ ] Si la mejora de GT se confirma un segundo día, considerar evaluar un incremento gradual de presupuesto dado el salto en eficiencia (antes mantenía leads estables solo a costos crecientes).
- [ ] Verificar manualmente en Ads Manager la señal de fatiga de creativo (score 0.32/1, fecha "as of" sin actualizar en varias rutinas) sobre el ad set del evento "Cotiza en segundos" (`120258033286610211`) — descartar si es un valor estático no recalculado.
- [ ] Confirmar con el equipo si se reactivará PY (pausada desde el 17-dic 10:05 AM) — ya van 8 días completos sin actividad ni gasto.

### Mediano plazo
- [ ] Decidir el futuro de las 3 campañas \| Beco pausadas y de las 18 campañas históricas pausadas (incluyendo PY \| Odoo).
- [ ] Evaluar si relanzar o pausar definitivamente los dos eventos (`EVENT_RESPONSES`) que siguen sin ninguna actividad propia — "Cotiza en segundos" lleva ya 32 días consecutivos sin gasto.

---

## 📌 Notas y Observaciones

- Datos obtenidos vía `ads_get_ad_entities` (`date_preset=yesterday`, resuelto a `2026-12-23`, ejecutado a las ~13:05 UTC del 2026-12-24 — bien después del cierre local de la cuenta a las ~06:00 UTC, por lo que 2026-12-23 ya es un día completo y cerrado en la zona horaria de la cuenta, America/Guatemala). Se verificó el total a nivel cuenta (`level=ad_account`) contra la suma de las 3 campañas activas con gasto: coinciden exactamente (gasto $65.17, 16 leads, 8,641 impresiones, 199 clicks).
- **Drift frente al dato preliminar/casi final ya publicado:** [[Daily notes/2026-12-24 - Resumen del Dia]], generado por la rutina distinta "Daily Summary" (~05:50 UTC del 24-dic, ~10 minutos antes del cierre de cuenta). No se recalcularon aquí sus cifras casi finales para esta nota — ver ese archivo para la comparación numérica puntual; en reportes anteriores el drift de cierre fue siempre menor (+1-2%) y en la misma dirección (cifras finales levemente más altas).
- **Esta rutina ("Daily Meta Ads Performance Report") genera únicamente el archivo de `Reports/`**, consistente con su propio historial de commits (`Add Daily Performance Report - YYYY-MM-DD`) y con la nota explícita dejada en los dos reportes anteriores ([[Reports/2026-12-21 - Reporte Performance]], [[Reports/2026-12-22 - Reporte Performance]]). El archivo de `Daily notes/` para este período (2026-12-23) ya existe bajo el nombre `Daily notes/2026-12-24 - Resumen del Dia.md`, publicado por la rutina separada "Daily Summary" con su propio calendario y commits propios; esta rutina no crea un archivo adicional en `Daily notes/` para no duplicar ni entrar en conflicto con esa documentación ya existente.
- ROAS no se reporta porque las campañas activas de la cuenta son 100% de generación de leads (`OUTCOME_LEADS`) o de respuesta a evento (`EVENT_RESPONSES`), sin valor de conversión de compra asociado.
- **Higiene de repositorio al iniciar esta rutina:** `git status` reportó nuevamente **HEAD en estado "detached"**, separado de `main` — el commit `a5fd7d9` (Daily Summary 2026-12-24) había quedado 1 commit adelante de `main` local, sin fusionar. Se corrigió con `git checkout main && git merge --ff-only a5fd7d9`; `main` local ya estaba al día con `origin/main` antes del merge, así que el fast-forward solo incorporó el commit stranded, sin necesidad de `git push` adicional previo a este reporte. Tercera vez documentada que una rutina automatizada termina en HEAD detached (21-dic, 23-dic, 24-dic) — sigue pendiente investigar la causa raíz en la configuración del contenedor/sesión.

---

## 🔗 Enlaces

- [[Daily notes/2026-12-24 - Resumen del Dia]] — nota preliminar de este período (datos casi finales, generada por la rutina "Daily Summary"), a confirmar con drift menor por los datos finales de este reporte.
- [[Reports/2026-12-22 - Reporte Performance]] — reporte final del día anterior, usado como base de comparación.

---

**Generado por:** Claude (rutina automática "Daily Meta Ads Performance Report")
**Período cubierto:** 2026-12-23
**Próxima revisión:** 2026-12-25

Tags: #daily-note #performance #meta-ads #octopus
