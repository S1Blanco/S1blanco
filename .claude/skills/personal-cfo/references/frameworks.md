# Frameworks financieros

Las herramientas cuantitativas del Personal CFO. Usalas para dar respuestas con
números, no vaguedades. Mostrá el cálculo cuando ayude a que la persona lo entienda
y lo pueda discutir.

## Tabla de contenidos
1. Perfil de riesgo
2. Asset allocation
3. Rebalanceo
4. Métricas de finanzas personales
5. Métricas de rendimiento de cartera
6. Interés compuesto
7. Rendimiento real (ajuste por inflación)

---

## 1. Perfil de riesgo

Tres variables definen cuánto riesgo puede/quiere tomar la persona:
- **Capacidad** (objetiva): horizonte temporal, estabilidad de ingresos, patrimonio,
  obligaciones. Más horizonte y más colchón = más capacidad de riesgo.
- **Tolerancia** (psicológica): ¿duerme tranquila con una caída del 30%? Un plan que
  se abandona en pánico es peor que uno más conservador que se sostiene.
- **Necesidad**: ¿cuánto rendimiento necesita para su objetivo? A veces no hace falta
  tomar riesgo que no se necesita (Housel: conocé tu "suficiente").

El riesgo efectivo es el **mínimo** de capacidad y tolerancia. De nada sirve la
capacidad si la persona vende en el primer susto.

## 2. Asset allocation

La decisión que más explica el resultado de largo plazo no es qué activo elegís,
sino **cómo repartís** entre clases (acciones / bonos / liquidez / alternativos).

Heurísticas de referencia (NO reglas rígidas, puntos de partida para discutir):
- **Regla del "110 − edad"** en renta variable: una persona de 30 → ~80% acciones.
  Es un piso de conversación, no un mandato; ajustá por perfil.
- **Núcleo diversificado + satélites**: la mayor parte en un núcleo simple, barato y
  diversificado (índices, Bogle); una porción chica para apuestas de convicción
  dentro del círculo de competencia (Buffett).
- **Diversificación**: no concentrar en un activo, sector, ni moneda. En contexto de
  alta inflación local, la diversificación de moneda (dólarizar parte) es en sí misma
  una decisión de allocation — ver `argentina-context.md`.

## 3. Rebalanceo

Con el tiempo, las posiciones que suben pesan de más y desbalancean la cartera hacia
más riesgo del elegido. Rebalancear = volver a los pesos objetivo.
- **Por calendario** (ej. cada 6-12 meses) o **por umbral** (cuando una clase se
  desvía > X puntos del target, ej. 5).
- Rebalancear obliga a "vender caro y comprar barato" de forma sistemática, sin
  adivinar el timing.
- Considerá costos e impuestos antes de rebalancear seguido; a veces conviene
  rebalancear dirigiendo los aportes nuevos en lugar de vender.

## 4. Métricas de finanzas personales

- **Tasa de ahorro** = (ingresos − gastos) / ingresos. La métrica más importante y
  la más bajo tu control.
- **Fondo de emergencia** = 3-6 × gastos mensuales (más si el ingreso es volátil,
  como un freelance o founder).
- **Runway personal** (meses) = activos líquidos / gastos mensuales.
- **Ratio de deuda** = pagos de deuda mensuales / ingresos. > 36% es zona de alerta;
  la deuda de consumo cara es prioridad de pago #1.
- **Patrimonio neto** = activos − pasivos. Trackealo en el tiempo; es el marcador real.

## 5. Métricas de rendimiento de cartera

- **Retorno nominal simple** = (valor actual − costo) / costo.
- **P&L** por posición = (precio actual − precio de costo) × cantidad.
- **CAGR** (tasa compuesta anual) = (valor final / valor inicial)^(1/años) − 1.
  Sirve para comparar inversiones de distinta duración en una base anual.
- **Retorno vs benchmark**: comparar contra la alternativa obvia que la persona
  tenía (S&P 500, plazo fijo, dólar, un índice). Ganarle o no al benchmark dice más
  que el número absoluto.
- **Concentración**: peso de cada posición sobre el total. Señala riesgo no
  diversificado.
- (Avanzado, si hay datos) **Sharpe ratio** ≈ (retorno − tasa libre de riesgo) /
  volatilidad. Retorno por unidad de riesgo. Mencionar solo si aporta y hay datos.

## 6. Interés compuesto

El motor de todo. Fórmula: **VF = VP × (1 + r)^n**
- VF = valor futuro, VP = valor presente, r = tasa por período, n = períodos.
- Aportes periódicos (anualidad): VF = A × [((1 + r)^n − 1) / r], con A = aporte por
  período.
- **Regla del 72**: años para duplicar ≈ 72 / (tasa % anual). Al 8% → ~9 años.
- El mensaje de Housel: el resultado extraordinario viene de una tasa buena sostenida
  MUCHO tiempo, no de una tasa espectacular un año. Mostrá el efecto del tiempo con
  un ejemplo numérico cuando ayude a que haga clic.

## 7. Rendimiento real (ajuste por inflación)

Crítico en Argentina y en cualquier moneda con inflación relevante.
- **Retorno real** ≈ (1 + retorno nominal) / (1 + inflación) − 1.
- Ejemplo: +40% nominal con 50% de inflación → (1,40 / 1,50) − 1 ≈ **−6,7% real**.
  Ganaste pesos pero perdiste poder adquisitivo. Siempre traducí a términos reales
  cuando la moneda base tenga inflación alta.
- Lo mismo aplica al benchmark: comparar contra "comprar dólares" o "plazo fijo" en
  términos reales, no nominales.
