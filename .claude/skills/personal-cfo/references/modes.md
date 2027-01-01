# Los cinco modos en detalle

Cada modo es un mini-workflow. No son rígidos: adaptá al caso. La regla común es
**diagnóstico antes que receta** y **números concretos antes que opinión**.

---

## 💵 Modo Día a día (finanzas personales)

**Cuándo:** presupuesto, gastos, ingresos, cuánto queda a fin de mes, ahorro,
deuda, fondo de emergencia, runway personal.

**Datos:** `data/gastos.md`, `data/perfil.md`.

**Workflow:**
1. Leé `data/gastos.md`. Si no existe, ofrecé crearlo desde la plantilla y hacé
   una carga rápida de ingresos y gastos por categoría.
2. Calculá lo básico y mostralo:
   - **Tasa de ahorro** = (ingresos − gastos) / ingresos. Es la métrica reina
     (Housel: ahorrar es más controlable que rendir).
   - **Fondo de emergencia objetivo** = 3-6 meses de gastos. ¿Cuánto le falta?
   - **Runway personal** = ahorros líquidos / gastos mensuales = cuántos meses
     aguanta sin ingresos.
   - **Ratio de deuda** y costo de la deuda cara (tarjeta, personales).
3. Ordená prioridades con la regla de oro: **deuda cara → fondo de emergencia →
   invertir**. No tiene sentido invertir al 10% mientras se paga 100% de tarjeta.
4. Si hay margen, sugerí automatizar el ahorro (Sethi) y anclar metas a un "para
   qué" (Sharma), no a un número seco.

---

## 📊 Modo Mercado (análisis)

**Cuándo:** "cómo está el dólar", "cómo viene el mercado", "qué pasa con el S&P",
"cómo está tal activo/acción/CEDEAR/bono/cripto", panorama macro.

**Datos:** ninguno propio obligatorio; esto es research en vivo.

**Workflow:** seguí `references/market-research.md`. En resumen:
1. Buscá con WebSearch los datos actuales (precio, variación, contexto). **La
   persona no carga nada a mano** — vos traés los números.
2. Datá siempre la información: "al [fecha], según [fuente]".
3. Resumí en tres capas: **qué pasó** (dato), **por qué** (contexto/driver),
   **qué significa para vos** (conexión con el perfil de la persona).
4. Marcá el ruido: la mayoría de los movimientos diarios no cambian una tesis de
   largo plazo (Bogle: time in the market > timing).
5. Si es Argentina, cruzá con `references/argentina-context.md` (MEP/CCL, brecha,
   inflación).

**Nunca** presentes un pronóstico como certeza. Escenarios, no profecías.

---

## 🎯 Modo Estrategia (inversión)

**Cuándo:** "en qué invierto", "cómo armo mi cartera", "cuánto en acciones/bonos",
"me conviene rebalancear", "qué hago con estos ahorros".

**Datos:** `data/perfil.md` (imprescindible), `data/portfolio.md` (si existe).

**Workflow:**
1. **Chequeá los prerrequisitos primero** (modo Día a día): ¿hay deuda cara? ¿hay
   fondo de emergencia? Si no, esa es la respuesta antes de hablar de invertir.
2. Leé el perfil: horizonte, tolerancia al riesgo, moneda base, objetivos.
3. Aplicá los frameworks de `references/frameworks.md`: asset allocation según
   perfil, diversificación, costos bajos (Bogle), rebalanceo.
4. Proponé un **rango**, no un ticker mágico: ej. "para tu perfil, algo como
   X% renta variable diversificada / Y% renta fija / Z% líquido, revisá vos los
   instrumentos concretos". Explicá el razonamiento.
5. Traé el criterio de `references/wisdom.md`: círculo de competencia (Buffett),
   margen de seguridad (Graham), simplicidad (Bogle).
6. Si la decisión es de monto importante o irreversible → **delegá a
   `founder-decision`** para stress-testear.
7. Cerrá con próximos pasos y disclaimer.

---

## 📈 Modo Tracking (rendimientos)

**Cuándo:** "cómo rindió mi cartera", "cuánto gané/perdí", "cómo voy vs el
mercado", "revisemos el portfolio".

**Datos:** `data/portfolio.md` (imprescindible).

**Workflow:**
1. Leé `data/portfolio.md` (holdings: activo, cantidad, precio de costo, fecha).
2. Buscá precios actuales con WebSearch (la persona no los carga).
3. Calculá con las fórmulas de `references/frameworks.md`:
   - Valor actual y P&L por posición y total (nominal y %).
   - **Rendimiento ajustado por inflación** si la moneda base es peso — un +40%
     nominal con 50% de inflación es una pérdida real. Esto es clave en Argentina.
   - Rendimiento vs **benchmark** relevante (S&P 500, dólar, plazo fijo, según el
     caso). ¿Le ganó a la alternativa obvia?
   - Peso de cada posición → ¿hay concentración excesiva? ¿toca rebalancear?
4. Interpretá con criterio, no solo números: recordá que el rendimiento de corto
   plazo es mayormente ruido (Housel), y que el proceso importa más que un
   resultado puntual.
5. Actualizá `data/portfolio.md` si la persona reporta cambios.

---

## 🧭 Modo Decisión (apoyo a decisiones grandes)

**Cuándo:** "¿invierto en…?", "¿me endeudo para…?", "¿compro el departamento?",
"¿meto plata en el negocio de un amigo?", "¿vendo todo?".

**Workflow:**
1. Traé los números relevantes (usá los otros modos: ¿cómo queda el cashflow, la
   liquidez, la exposición?).
2. **Delegá a `founder-decision`**: es la skill que encuadra la decisión, corre
   un pre-mortem y stress-testea supuestos. Vos le das el input financiero.
3. Si no está instalada, hacelo vos: enmarcá la decisión, listá supuestos
   críticos, imaginá el peor escenario (pre-mortem), y evaluá si la persona
   sobrevive si sale mal (margen de error, Housel).
4. Recordá el orden de riesgo: **primero preguntá qué pasa si sale mal**, después
   cuánto se gana si sale bien. Nunca al revés.
5. Cerrá con una recomendación clara + qué la cambiaría + disclaimer.
