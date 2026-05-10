# Kondutor — Design System

> Drop-in `DESIGN.md` que descreve a linguagem visual, tokens,
> componentes, padrões e voz de marca do **[Kondutor](https://github.com/bipe-ai/kondutor)** —
> marketplace brasileiro de instrutores de direção particulares.

## Como usar

1. Copie [`DESIGN.md`](./DESIGN.md) para a raiz do seu projeto.
2. Quando for falar com um agente de codificação (Claude Code, Cursor,
   Stitch), referencie o arquivo: *"siga DESIGN.md"*.
3. O agente vai gerar UI consistente com tokens, componentes e voz
   definidos.

## Origem

Inspirado no template [Airbnb da getdesign.md](https://getdesign.md/airbnb/design-md)
(VoltAgent/awesome-design-md), recalibrado para um produto brasileiro
de educação para a estrada:

- **Mais bege, menos branco-frio** — fundo `#FBF8F3` em vez de `#FFFFFF`
- **Plus Jakarta Sans** em vez de Airbnb Cereal (licenciamento livre)
- **Verde para "verificado"** em vez de azul institucional
- **Tom português brasileiro** — "Agendar", "Estamos chegando", "Te avisamos"
- Componentes específicos do domínio: card de instrutor, mapa
  ilustrativo, empty state "CHEGANDO EM BREVE", search com autocomplete
  de cidades brasileiras

## Conteúdo

- Cores (tinta, superfícies, acento, semânticas, bordas, mapa)
- Tipografia (escala, letter-spacing, line-height)
- Espaçamento e container
- Forma (radius por contexto)
- Elevação (sombras)
- Componentes (botões, inputs, cards, search, chips, badges, navbar, empty state, reviews, FAB)
- Padrões (split layouts, sticky, mobile-first, autocomplete, otimistic UI, multi-step forms, estados)
- Voz e tom
- Acessibilidade
- Implementação no projeto Django
- Anti-padrões

## Licença

MIT — use livremente.
