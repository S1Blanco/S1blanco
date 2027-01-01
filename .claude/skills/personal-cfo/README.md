# Personal CFO 💼

Una [skill de Claude](https://docs.claude.com/en/docs/claude-code/skills) que actúa
como tu **director financiero personal**: un copiloto que te ayuda con las finanzas
del día a día, analiza el mercado, te acompaña a armar estrategia de inversión,
trackea el rendimiento de tu cartera y te apoya en las decisiones grandes de plata.

No es un gurú que te dice "comprá esto". Es el copiloto que **estructura la
información, trae el criterio de los que ya lo hicieron bien, y hace que decidas
vos con la cabeza fría.**

> ⚠️ **Encuadre**: Personal CFO es un copiloto **educativo y organizativo**, no
> asesoría de inversión con licencia. Te ayuda a razonar, organizar y trackear; la
> decisión y la responsabilidad son tuyas. Validá con un profesional matriculado
> antes de mover montos importantes.

## Qué hace

Es una skill **orquestadora**: detecta qué necesitás y enruta a uno de cinco modos.

| Modo | Para qué |
|------|----------|
| 💵 **Día a día** | Presupuesto, cashflow, tasa de ahorro, fondo de emergencia, deuda, runway |
| 📊 **Mercado** | Análisis en vivo (dólar, inflación, índices, un activo) — busca los datos solo, vos no cargás nada |
| 🎯 **Estrategia** | Asset allocation, rebalanceo, perfil de riesgo, diversificación |
| 📈 **Tracking** | Rendimiento de tu cartera, P&L, comparación vs benchmark, ajuste por inflación |
| 🧭 **Decisión** | Apoyo para decisiones grandes (delega en la skill `founder-decision`) |

Trae dos capas transversales:
- **Sabiduría destilada** de Buffett, Housel (*Psychology of Money*), Kiyosaki
  (*Padre Rico, Padre Pobre*), Sharma (*El monje que vendió su Ferrari*), Bogle,
  Graham, Naval y otros — como criterio accionable, no como frases sueltas.
- **Contexto argentino**: dólar MEP/CCL, inflación, CEDEARs, plazo fijo, FCI, bonos.

## Privacidad

Tus datos financieros reales viven en `data/`, que está **gitignored**: nunca se
suben a GitHub. Solo se comparten las plantillas vacías. Por eso podés forkear y
compartir esta skill sin filtrar nada tuyo.

## Instalación

```bash
git clone https://github.com/mgrinberg1/personal-cfo-skill.git
ln -s "$(pwd)/personal-cfo-skill" ~/.claude/skills/personal-cfo
```

Después, en Claude Code, invocala con `/personal-cfo` o simplemente hablando de tus
finanzas: la skill se activa sola cuando mencionás plata, inversiones, mercado,
presupuesto o una decisión de dinero.

La primera vez te ofrece un **onboarding**: copia las plantillas a `data/` y te
ayuda a armar tu perfil.

## Estructura

```
personal-cfo-skill/
├── SKILL.md              # el orquestador
├── references/           # detalle de modos, frameworks, sabiduría, contexto ARG
├── templates/            # plantillas vacías (perfil, portfolio, gastos, tesis)
└── data/                 # tus datos reales (gitignored)
```

## Licencia

MIT — usala, forkeala, compartila.
