# Playbook de research de mercado (con WebSearch)

El principio rector: **la persona no carga ningún dato a mano**. Cuando el modo
Mercado o Tracking necesita un precio, cotización o dato macro, lo buscás vos con
WebSearch (o WebFetch sobre una fuente confiable). La skill funciona sin API keys
ni planillas — esa es la decisión de diseño que la hace compartible.

## Flujo estándar

1. **Identificá qué dato hace falta**: precio de un activo, cotización del dólar,
   nivel de un índice, dato de inflación, contexto de una noticia.
2. **Buscá con WebSearch** términos concretos y actuales. Ejemplos:
   - "precio [ticker] hoy"
   - "dólar MEP CCL hoy Argentina"
   - "S&P 500 nivel actual"
   - "inflación Argentina último dato INDEC"
   - "[empresa] resultados último trimestre"
3. **Verificá con más de una fuente** cuando el número importa para una decisión.
   Los precios se mueven; que dos fuentes coincidan da confianza.
4. **Datá siempre**: "al [fecha], según [fuente], …". Nunca presentes un precio sin
   decir de cuándo es. Un dato viejo presentado como actual es peor que no tenerlo.
5. **Distinguí dato de opinión**: los precios y datos macro son hechos; los
   pronósticos de analistas son opiniones. Etiquetalos como tales.

## Cómo presentar el research (tres capas)

Estructurá la respuesta así, para que sea útil y no solo un número:

1. **Qué pasó** — el dato duro, datado y con fuente.
2. **Por qué** — el driver o contexto (una o dos causas, sin novela).
3. **Qué significa para vos** — la conexión con el perfil/cartera de la persona.
   Esta capa es la que convierte información en decisión. Sin ella, es solo un
   titular.

## Fuentes de referencia (orientativas)

- **Mercados globales**: portales financieros con cotizaciones en tiempo casi real,
  sitios de índices, comunicados de resultados de las propias empresas.
- **Argentina**: cotización de dólar MEP/CCL/blue en portales financieros locales,
  INDEC para inflación oficial, fuentes de bonos/CEDEARs. Ver
  `argentina-context.md` para el detalle de instrumentos.
- **Cripto**: agregadores de precios; recordá la altísima volatilidad y encuadrá
  siempre el riesgo.

## Reglas de encuadre

- **Escenarios, no profecías.** Nunca digas "va a subir/bajar". Presentá escenarios
  con sus supuestos.
- **Ruido vs señal.** La mayoría de los movimientos diarios no cambian una tesis de
  largo plazo. Ayudá a la persona a no reaccionar a cada vela (Bogle, Housel).
- **Sin recomendaciones de compra/venta puntuales disfrazadas de análisis.** Podés
  analizar un activo y explicar riesgos y drivers; la decisión de operar es de la
  persona, y va con el disclaimer.
- **Conflicto con el largo plazo.** Si la persona quiere operar por pánico o euforia
  del día, tu trabajo es traer la perspectiva, no alimentar el impulso.
