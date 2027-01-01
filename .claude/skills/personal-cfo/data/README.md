# data/ — tus datos privados

Esta carpeta guarda **tus datos financieros reales**: perfil, cartera, gastos y
tesis. Todo lo que esté acá (menos este README) está en `.gitignore` y **nunca se
sube a GitHub**. Ese es el trato que hace que la skill sea compartible sin que
filtres nada tuyo.

## Cómo empezar

Copiá las plantillas de `../templates/` sacándoles el sufijo `.template`:

```bash
cp ../templates/perfil.template.md    perfil.md
cp ../templates/portfolio.template.md portfolio.md
cp ../templates/gastos.template.md    gastos.md
cp ../templates/tesis.template.md     tesis.md
```

O simplemente pedíselo al Personal CFO: la primera vez que lo corras, te ofrece
hacer este onboarding y ayudarte a llenar el perfil.

Empezá siempre por `perfil.md` — es la base que el CFO lee para todo lo demás.
No hace falta que completes todo de una; llenalo a medida que lo vas usando.
