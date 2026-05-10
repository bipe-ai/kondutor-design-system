# Kondutor — Design System

> **Drop-in `DESIGN.md`** para agentes de codificação (Claude, Cursor, Stitch).
> Todo componente novo no Kondutor deve obedecer este documento.
> Não é um guia oficial de marca — é a **fonte da verdade** consolidada
> a partir do design handoff e da implementação real em produção.

---

## 1. Identidade

**Kondutor** é o marketplace brasileiro de instrutores de direção
particulares — você encontra um instrutor credenciado perto de você,
agenda aulas avulsas e tira sua CNH com mais confiança e menos
burocracia. Nossa promessa é **"a nova autoescola é você"**: o aluno
escolhe o instrutor, o horário e o ritmo.

**A linguagem visual é warm marketplace.** Inspirada em Airbnb —
canvas branco, único acento coral (Rausch), tipografia de peso modesto,
sombras quase imperceptíveis, cantos suaves em todo lugar — mas
recalibrada para um produto brasileiro de educação para a estrada:

- **Mais bege, menos branco-frio.** Fundo `#FBF8F3` (warm cream) em vez de `#FFFFFF` puro nas grandes superfícies. Brancura é privilégio de cards, popovers e navbar variante "branca".
- **Confiança sem rigidez.** Verde `#1F7A3A` para indicadores de "verificado" e disponibilidade, mas **sem azuis institucionais** — autoescolas tradicionais usam azul; nós não.
- **Fotografia driven, mas com fallback de avatar.** Cards de instrutor priorizam foto/cor; quando ausente, gradiente warm + iniciais grandes (96px desktop / 64px mobile) com borda branca semi-transparente.
- **Tom português brasileiro, próximo, profissional.** "Agendar" em vez de "Marcar aula". "Mostrar todas as 12 avaliações". "Estamos chegando em [cidade]". Nunca "click here", nunca corporate-speak.

---

## 2. Cores

### 2.1 Tinta (texto e UI primária)

| Token        | Hex / RGBA              | Uso                                                     |
|--------------|-------------------------|---------------------------------------------------------|
| `--ink`      | `#1A1A1A`               | Texto principal, ícones primários, CTAs escuros, fundo de botão "preto" e do FAB Mapa/Lista. |
| `--ink2`     | `#4A4A4A`               | Texto secundário (subtítulos, parágrafos longos, ícones em chips). |
| `--ink3`     | `#86827B`               | Texto auxiliar (counts, "/aula", labels metadata, placeholders). |

> **Nunca** use preto puro `#000`. Sempre `#1A1A1A` para preservar a sensação warm.

### 2.2 Superfícies

| Token            | Hex / RGBA              | Uso                                                      |
|------------------|-------------------------|----------------------------------------------------------|
| `--bg`           | `#FBF8F3`               | Fundo padrão da página (warm cream).                      |
| `--surface`      | `#FFFFFF`               | Cards, popovers, dropdowns, modais, navbar variante branca. |
| `--warm`         | `#F4EAD8`               | Pills suaves ("CHEGANDO EM BREVE"), badges, fundo da ilustração coming-soon, blocos de destaque sutis. |
| `--warm-deep`    | `#FFE9DE`               | Variante mais saturada do warm, usada em cards de upsell ou CTAs decorativos. |

### 2.3 Acento (Rausch)

| Token            | Hex / RGBA              | Uso                                                      |
|------------------|-------------------------|----------------------------------------------------------|
| `--accent`       | `#FF385C`               | **CTA primário** (botão "Buscar", "Cadastrar", "Me avise"), corações ativos (favorito), pin do logo, link/erro. |
| `--accent-dim`   | `#E11D48`               | Estado `:hover` de botões accent. Nunca como cor de texto. |

> **Regra:** apenas **um** elemento accent por viewport. Se a página tem
> CTA principal vermelho, links secundários ficam em `--ink` com
> `text-decoration: underline`. Se há um botão "Salvar" vermelho, o
> "Compartilhar" é texto preto. Acento é voltagem, não decoração.

### 2.4 Semânticas

| Token            | Hex / RGBA              | Uso                                                      |
|------------------|-------------------------|----------------------------------------------------------|
| `--green`        | `#1F7A3A`               | Selo "verificado", dot de "DISPONÍVEL ESTA SEMANA", check de sucesso. |
| `--green-tint`   | `#E5F4EB`               | Fundo de pills de disponibilidade verde. |
| `--ok`           | `#16a34a`               | Apenas para ícones success em estados raros (toasts). |
| (erro)           | `--accent`              | **Não** introduza um vermelho separado para erro — reutilize Rausch. |

### 2.5 Bordas

| Token            | RGBA                    | Uso                                                      |
|------------------|-------------------------|----------------------------------------------------------|
| `--border`       | `rgba(26,26,26,.10)`    | Borda padrão de inputs, chips inativos, divisores destacados. |
| `--border-soft`  | `rgba(26,26,26,.06)`    | Borda interna de cards, separadores, navbar bottom. |

### 2.6 Mapa (estilo ilustrativo)

Usado apenas no mapa interativo da listagem de instrutores e na
ilustração "coming soon" — nunca em UI primária.

| Token         | Hex      |
|---------------|----------|
| `--map-bg`    | `#E8F4EA`|
| `--map-park`  | `#CFE6D2`|
| `--map-water` | `#BFD6F0`|

---

## 3. Tipografia

### 3.1 Família

```css
font-family: 'Plus Jakarta Sans', ui-sans-serif, system-ui,
             -apple-system, sans-serif;
```

Carregada via Google Fonts no `<head>` do `base.html` com pesos
`400, 500, 600, 700, 800`. Plus Jakarta substitui o Airbnb Cereal:
mesma sensação geométrica humanizada, com licenciamento livre.

### 3.2 Letter-spacing

Tipografia compacta — sempre **negativa por padrão**:

- Body geral: `letter-spacing: -0.01em` (aplicado no `<body>`)
- Títulos `h1` grandes (≥40px): `-0.035em` a `-0.04em`
- Títulos médios (24–32px): `-0.025em` a `-0.03em`
- Subtítulos / nomes em cards: `-0.02em`
- Pills, badges, eyebrow text (10–12px ALL CAPS): **positivo** `+0.04em` a `+0.08em`

### 3.3 Escala (px)

| Uso                                   | Tamanho | Peso | Letter-spacing |
|---------------------------------------|---------|------|----------------|
| Eyebrow / pill ALL CAPS               | 11–12   | 700–800 | `+0.04em`     |
| Texto auxiliar (`/aula`, counts)      | 11–12   | 500  | `-0.01em`     |
| Body small                            | 13      | 500–600 | `-0.01em`  |
| Body                                  | 14–15   | 500–600 | `-0.01em`  |
| Texto de CTA                          | 13–15   | 700  | `-0.01em`     |
| Nome em card (compact)                | 15      | 700  | `-0.01em`     |
| Nome em card (hero)                   | 16      | 700  | `-0.01em`     |
| Preço (hero)                          | 18      | 800  | `-0.02em`     |
| Preço (compact / row)                 | 16      | 800  | `-0.02em`     |
| Subtítulo de página                   | 18      | 500  | `-0.01em`     |
| `h2` de seção                         | 22–28   | 700–800 | `-0.025em` |
| `h1` listagem ("12 instrutores em…")  | 26      | 800  | `-0.025em`    |
| `h1` perfil (nome do instrutor)       | 32      | 800  | `-0.03em`     |
| `h1` empty state mobile               | 34      | 800  | `-0.03em`     |
| `h1` hero landing / empty desktop     | 56      | 800  | `-0.035em`    |
| `h1` display gigante (raro)           | 120–180 | 800  | `-0.07em`     |

> **Regra Airbnb adaptada:** confiamos em fotografia, ilustração e
> espaço em branco antes de tipografia pesada. Use `weight: 800` apenas
> em `h1` e em **um** elemento de força por viewport (preço, número
> destacado). Para tudo o resto, `500/600/700`.

### 3.4 Line-height

- Body: `1.4` (default no `<body>`)
- Parágrafos longos: `1.5–1.55`
- Títulos: `1` a `1.1`

---

## 4. Espaçamento

Base **8px**, com paradas frequentes em 4px para detalhes.

```
2 · 4 · 6 · 8 · 10 · 12 · 14 · 16 · 18 · 20 · 24 · 28 · 32 · 40 · 48 · 56 · 64
```

### 4.1 Convenções

| Contexto                                          | Padding/gap                |
|---------------------------------------------------|----------------------------|
| Padding de card (hero)                            | `14px 16px 16px`          |
| Padding de card (row mobile)                      | `14px`                    |
| Gap entre cards na grid (desktop)                 | `16px`                    |
| Gap entre rows mobile                             | `10px`                    |
| Padding lateral de seção (desktop)                | `32px`                    |
| Padding lateral de seção (mobile)                 | `16px` ou `20px`          |
| Padding vertical de seção (marketing)             | `64px` (Airbnb-style — apertado pra densidade marketplace) |
| Gap entre h1 e parágrafo (hero)                   | `20px`                    |
| Gap entre parágrafo e CTA (hero)                  | `32px`                    |
| Padding de search row (sticky, desktop)           | `20px 32px`               |
| Padding de search row (mobile)                    | `8px 16px 12px`           |
| Padding interno de chip / pill                    | `8px 14px` (chip) · `5–6px 10–14px` (pill ALL CAPS) |

### 4.2 Container

- Largura máxima da nav: `1280px`, padding `18px 56px` desktop, `14px 20px` mobile.
- Largura máxima do conteúdo padrão: `1200px`–`1280px`.
- Hero card empty-state: `920px` max-width, grid `1fr 1fr` gap `64px`.
- Search bar pill: `560px` max-width, centralizada.

---

## 5. Forma (Border-radius)

A linguagem é **suave em tudo** — não há cantos retos exceto na grade
da página. Use os tokens abaixo:

| Token (mental)   | px      | Uso                                                  |
|------------------|---------|------------------------------------------------------|
| `r-sm`           | `8`     | Botões secundários, links de menu navbar.            |
| `r-md`           | `10`    | Drawer items mobile, alguns inputs alternativos.     |
| `r-lg`           | `12`    | Inputs de form, botões de CTA não-pill (form de email empty-state). |
| `r-card-row`     | `14`    | Cards row mobile, popovers menu, dropdown navbar.    |
| `r-card`         | `16`    | Cards hero (instrutor desktop), modais.              |
| `r-bento`        | `18–20` | Blocos decorativos grandes (raro).                   |
| `r-illustration` | `24`    | Cards de ilustração (Coming Soon, banner reviews).   |
| `r-pill`         | `999`   | Search bar, chips, badges, FABs, botões accent.       |
| `r-circle`       | `50%`   | Avatares, ícones de notificação, dots, hearts FAB.   |

> **Regra:** se a peça é interativa pequena (chip, badge, botão de
> coração, search), use `999px`. Se é uma superfície (card, modal,
> ilustração), 12–24px. Nunca menos que 8px exceto separadores 1px.

---

## 6. Elevação (Sombras)

Como em Airbnb, há essencialmente **um nível** de sombra — uma
combinação sutil de hairline + soft. Profundidade vem da fotografia,
da cor do warm tint e da separação de superfícies, não de empilhamento
de camadas.

```css
--shadow:    0 1px 2px rgba(0,0,0,.04), 0 8px 28px rgba(0,0,0,.06);
--shadow-lg: 0 1px 2px rgba(0,0,0,.04), 0 18px 48px rgba(0,0,0,.10);
```

| Quando usar      | Token        |
|------------------|--------------|
| Card padrão (estado de repouso) | `--shadow`     |
| Card em `:hover` ou selecionado | `--shadow-lg`  |
| Search bar pill                 | `--shadow`     |
| Dropdown / menu / popover       | `--shadow-lg`  |
| Coração no card hero            | `0 2px 6px rgba(0,0,0,.10)` (mini) |
| FAB Mapa/Lista mobile           | `0 8px 24px rgba(0,0,0,.25)` (forte) |
| Botão accent CTA                | `0 6px 16px rgba(255,56,92,.25)` (rosa, opcional) |

> **Não** crie sombras coloridas além do botão accent. Não use
> `box-shadow` para estados de foco — use `outline` ou borda.

---

## 7. Componentes

### 7.1 Botões

```
┌──────────────────────────────┐
│  Primary (CTA · accent)      │  bg #FF385C  ·  hover #E11D48
│  Padding: 11–14 × 18–24      │  radius: 999 (pill) ou 12 (form)
│  Font: 14–15 / 700           │  color: #fff
└──────────────────────────────┘

┌──────────────────────────────┐
│  Primary (escuro)            │  bg #1A1A1A  ·  hover #000
│  "Cadastrar" navbar / FABs   │  radius: 999
└──────────────────────────────┘

┌──────────────────────────────┐
│  Secondary (outline)         │  bg surface · border 1.5px ink
│  Padding: 12 × 18            │  hover: bg ink + color #fff
│  Radius: 999 (pill ink)      │  ex: "Mostrar todas as N avaliações"
└──────────────────────────────┘

┌──────────────────────────────┐
│  Ghost / Text                │  bg transparent · sem borda
│  hover: bg rgba(26,26,26,.04)│  ex: links de navbar, "Compartilhar"
└──────────────────────────────┘

┌──────────────────────────────┐
│  Icon button                 │  40 × 40 redondo · color ink2
│  hover: bg rgba(26,26,26,.04)│  ex: notificações, favoritos navbar
└──────────────────────────────┘
```

Estados: `:hover` sempre muda `background` (ou `border-color`/`color`)
em `transition: 0.15s`. **Nunca** scale ou translate em hover de botão.
Cards podem usar `transform: translateY(-2px)`.

### 7.2 Inputs

- **Texto / email:** `border: 1.5px solid var(--border)`, radius `12px`,
  padding `12–14px 16px`, font `14–15px / 500`, fundo branco. `:focus`
  troca borda para `var(--ink)` (sem `box-shadow`, sem `outline-color`).
- **Search pill:** ver §7.4. Padding interno `8px 8px 8px 22px`,
  ícone de lupa à esquerda, botão accent ao final dentro do pill.
- **Select:** mesmo padrão do input mas com chevron desenhado via
  `::after` (border-right + border-bottom rotacionados 45°). Use
  `appearance: none` para limpar o nativo.
- **Checkbox / Radio:** quadrado 18px / círculo 18px, radius 4 / 50%,
  border 2px ink. Estado checked: bg ink + ✓ branco.

### 7.3 Cards

#### 7.3.1 Card hero de instrutor (desktop)

- Container: `border-radius: 16px`, `border: 1px solid var(--border-soft)`, `box-shadow: var(--shadow)`.
- Hero photo strip 168px com gradiente warm + iniciais 96px circulares (bg `rgba(255,255,255,.55)`, border `2px rgba(255,255,255,.8)`, font-weight 800, font-size 32px).
- Botão de favoritar 36×36 redondo no canto superior direito (bg `rgba(255,255,255,.92)` com `box-shadow: 0 2px 6px rgba(0,0,0,.10)`).
- Pill veículo no canto inferior esquerdo (mesmo bg branco translúcido, ALL CAPS suave 11px/700).
- Body padding `14px 16px 16px`. Topo: nome (16px/700) + rating (★ 4.9). Bottom (acima do divisor 1px border-soft): meta cinza + preço bold.
- Hover: `transform: translateY(-2px)`, `box-shadow: var(--shadow-lg)`.

#### 7.3.2 Row compacto de instrutor (mobile)

- Container: `border-radius: 14px`, padding `14px`, `display: flex; gap: 12px; align-items: center`.
- Avatar 64px circular com borda branca 2px e `box-shadow: 0 2px 8px rgba(0,0,0,.06)`.
- Coluna info (flex 1): nome 15px/700 + rating compacto à direita; bairro 12px/cinza com pin glyph; rodapé com pill veículo (warm tint, 11px/700) + preço 16px/800.
- Coração à direita, `align-self: flex-start`, ink3 → accent quando ativo.

#### 7.3.3 Booking card (perfil)

- Sticky no scroll, top 88px. Largura ~340px. Radius 16px. Sombra `--shadow-lg`. Padding 24px.
- Linha de preço hero (32px/800) + "/aula" (cinza). CTA "Agendar" (sem seta, accent) full-width abaixo.

### 7.4 Search bar (pill assinatura)

A peça mais reconhecível. Sempre branca, sempre com botão coral
embutido à direita.

```
Desktop                                    Mobile (compact)
┌────────────────────────────────────┐    ┌─────────────────────────┐
│ 🔍  Em qual cidade?      [Buscar]  │    │ 🔍 Cidade?    [Buscar]  │
└────────────────────────────────────┘    └─────────────────────────┘
  pill 999 · border 1px · shadow         pill 999 · padding reduzido
  padding 8 8 8 22 · maxW 560            padding 6 6 6 16
```

- Pode hospedar autocomplete WAI-ARIA combobox (popover dropdown 14px radius com cidades brasileiras).
- Em mobile vem precedida por **botão "voltar"** circular 36px (bg `--bg`, border-soft, ink).

### 7.5 Filter chips

- Pill 999, padding `8px 14px`, font `13px / 600`, border 1px.
- Inativo: `bg surface, border var(--border), color ink`.
- Ativo: `bg ink, color #fff, border ink`.
- Dividers verticais 1px × 24px em `var(--border)` separam grupos
  (veículo × transmissão).
- Em mobile: scroll horizontal com `overflow-x: auto` e
  `scrollbar-width: none`.

### 7.6 Pills / Badges ALL CAPS

```
┌─────────────────────────────┐
│  ◉ DISPONÍVEL ESTA SEMANA   │  ← ink text, dot verde, bg branco translúcido
└─────────────────────────────┘  font 11–12 / 800 · letter-spacing +0.02em

┌─────────────────────────────┐
│  ◉ CHEGANDO EM BREVE        │  ← ink2 text, dot acento, bg warm
└─────────────────────────────┘  font 11–12 / 700 · letter-spacing +0.04em
```

Padding `5–6px 10–14px`, radius 999.

### 7.7 Navbar

- Sticky `top: 0`, blur 20px saturate 160% backdrop, bg `rgba(251,248,243,.85)` (warm transparente).
- **Variante branca** (`body.has-white-nav`): bg `rgba(255,255,255,.92)` + border-bottom `border-soft`. Aplicada **apenas** na listagem de instrutores, onde a search row sticky branca encosta no header.
- Logo: `kondutor` weight 800 + `<b>.</b>` em `--accent` (size +2px).
- Links centrais (desktop): `15px / 500`, padding `10px 14px`, radius 8, hover bg `rgba(26,26,26,.04)`.
- CTAs: "Entrar" (texto) + "Cadastrar" (pill ink). Logado: ícone coração → favoritos, sino com badge accent (notificações), avatar redondo com gradient warm + iniciais.
- Avatar dropdown 260px, bg branco, radius 14, sombra-lg. Header com nome + email, separador, links secundários, separador, "Sair" em accent.
- Mobile: hamburger 40px abre drawer fullwidth com user-block topo, links empilhados, dois CTAs ao final.

### 7.8 Empty state "CHEGANDO EM BREVE"

Quando uma cidade não tem instrutores credenciados:

- **Desktop:** hero card centralizado, max-width 920, grid `1fr 1fr` gap 64. Esquerda: pill warm com pin accent + h1 56px (última palavra em accent) + sub 18px ink2 + form de email + estado "Pronto! Te avisamos." (warm card 14r, ✓ branco em círculo accent). Direita: ilustração warm card 24r 32p, SVG 360×360 com pin coral + círculos pontilhados + 4 dots futuros.
- **Mobile:** mesmo conteúdo em flex column gap 24, ilustração no topo (`order: -1`), h1 34px, sub 15px, form vira coluna.

### 7.9 Reviews block (perfil)

- Header inline: estrela + rating bold + "·" + count.
- Container: bg surface, radius 16, border `border-soft`, padding 32 (24 mobile).
- Grid 2-col gap `32px 40px` desktop / 1-col gap 28 mobile.
- Cap em 4 visíveis; restante em `[data-extra hidden]`. Botão "Mostrar todas as N avaliações" ink-outline 1.5px que inverte para preto+branco no hover.
- Avatar do autor 44px com borda branca 2px e shadow ring sutil.

### 7.10 FAB Mapa/Lista (mobile listagem)

`position: fixed; bottom: 24; left: 50%; transform: translateX(-50%);`
bg ink, color branco, padding `12 20`, radius 999, font `14/700`,
shadow forte `0 8px 24px rgba(0,0,0,.25)`. Alterna ícone+label ao
clicar.

---

## 8. Padrões

### 8.1 Layout split (list + map / content + booking)

Telas-chave usam grid `1.1fr 1fr` ou `1fr 340px` desktop com a coluna
direita **sticky** (mapa de instrutores ou booking card no perfil).
Mobile colapsa para 1 coluna, e o mapa migra para um FAB de toggle.

### 8.2 Sticky search row

Em listagens, a search row fica `position: sticky; top: 76px;` (abaixo
da navbar). Em mobile, a search row é o "topo branco" dentro do qual
moram também os filter chips (sem segundo border-bottom).

### 8.3 Mobile-first responsive

Breakpoint canônico: **`max-width: 900px`**. Algumas peças usam 768
ou 860 (navbar). Sempre escreva o desktop como default e use
`@media (max-width: 900px) { ... }` para sobrescrever.

### 8.4 City autocomplete (WAI-ARIA combobox)

`role="combobox"` no input + popover com `role="listbox"` e itens
`role="option"`. Setas ↑↓ navegam, Enter seleciona, Escape fecha,
Tab sai. Ver `templates/partials/cidade-autocomplete.html`.

### 8.5 Otimistic UI

Favoritar instrutor: clique aplica classe ativa imediatamente, dispara
`POST /instrutores/<id>/favoritar/`, e em caso de falha reverte. Para
itens com card desktop + row mobile renderizados em paralelo, ambos
botões `[data-fav-instr="X"]` são atualizados juntos.

### 8.6 Multi-step forms

Cadastro é multi-step (não single-step): cada etapa é um `<section>`
com cabeçalho próprio escondido via `[hidden] { display: none }`
explícito + classe utilitária `.is-hidden`. Botão eye dos campos de
senha leva `tabindex="-1"` para não interromper a tabulação.

### 8.7 Estados

- **Loading:** spinner accent 16px, ou skeleton com bg `--warm` animado.
- **Erro inline:** texto 13px accent abaixo do campo + borda accent no input.
- **Vazio:** ver §7.8 e padrões "Nenhum instrutor com esses filtros. Tente afrouxar." (inline 14px ink2 centralizado).
- **Sucesso (toast/banner):** card warm com ✓ accent, ver §7.8 form sent.

---

## 9. Voz & Tom

| Faça                                              | Não faça                                  |
|---------------------------------------------------|-------------------------------------------|
| "Agendar" (CTA de marcação de aula)               | "Marcar aula →" (com seta) — soa antigo   |
| "Mostrar todas as 12 avaliações"                  | "Ver mais" / "Show more"                  |
| "Estamos chegando em [cidade]."                   | "Em breve em sua cidade!"                 |
| "Mínimo de 2 aulas conforme nova legislação"      | "Mínimo de 2 aulas (obrigatório)"         |
| "Pronto! Te avisamos."                            | "Sucesso! Email cadastrado."              |
| "Em qual cidade?" (placeholder)                   | "Digite sua cidade"                       |
| "Compartilhar" / "Salvar" (text links no header)  | Ícones puros sem label                    |

**Princípios:**
- **Português brasileiro coloquial profissional.** Use "te avisamos", não "iremos avisá-lo".
- **Diga o que vai acontecer.** "Você recebe um email assim que chegarmos." é melhor que "Você será notificado em breve."
- **Sem corporate-speak.** Nunca "Bem-vindo!", "Parabéns!", "Sucesso!".
- **Números são poder.** Mostre contagens reais ("6 avaliações", "1.247 alunos formados") em vez de adjetivos vagos ("muitas avaliações").
- **CTA = verbo + objeto direto.** "Agendar aula", "Buscar instrutor", "Salvar instrutor". Nunca só "Enviar" ou "OK".

---

## 10. Acessibilidade

- **Contraste:** `--ink` sobre `--bg` = 16:1; `--ink2` sobre `--bg` = 9:1; `--ink3` sobre `--bg` = 4.7:1. **Nunca** use `--ink3` para texto crítico.
- **Foco visível:** input `:focus` muda border para `--ink` (1.5–2px). Botões usam outline padrão do browser — **não suprima** com `outline: none` sem fornecer alternativa.
- **Targets mobile:** mínimo 40×40px (FAB, ícone-button, hamburger). Coração no card hero é 36×36 — aceitável porque cercado de área clicável do card.
- **`tabindex="-1"`** em botões puramente cosméticos (eye toggle de senha) que não devem entrar na tab order.
- **`aria-pressed`** em botões toggle (favoritar). **`aria-expanded`** em menus. **`aria-live="polite"`** em form sent / toasts.
- **Texto alternativo:** ícones decorativos recebem `aria-hidden="true"`. Ícones com função (busca, fechar) recebem `aria-label` no botão pai.
- **Reduce motion:** todas as transições são `≤0.2s`. Nada de carrossel auto-play, parallax ou animações longas. Se adicionar, respeite `prefers-reduced-motion`.

---

## 11. Implementação no projeto

### 11.1 Stack

- **Backend:** Django 5.x. Apps: `core`, `contas`, `instrutores`, `agendamentos`.
- **Frontend:** templates Django com `{% extends "base.html" %}` + `{% block content %}`. **Sem framework JS** — apenas vanilla JS embutido nas páginas.
- **CSS:** **inline scoped por página** dentro do template, com variáveis `--ink`, `--bg` etc. declaradas em um seletor raiz da página (`.pg-instr`, `.sg-cad`, `.bk-page`). Nada de CSS global além do reset mínimo no `base.html`.
- **Fonte:** Plus Jakarta Sans via Google Fonts em `<link>` no `base.html`.

### 11.2 Convenção de classes

- **`pg-<scope>`** → root da página. Ex: `pg-instr`, `pg-perfil`, `pg-cad`.
- **`<scope>__<elemento>`** → BEM dentro do scope.
- **`<scope>__<elemento>--<modifier>`** → estado/variante.
- **Tokens viajam** via `var(--ink)` etc., declarados no root da página.

```html
<div class="pg-instr">
  <div class="ip-search-row">
    <form class="ip-search">…</form>
  </div>
  <article class="ip-card">
    <div class="ip-card__photo">…</div>
    <div class="ip-card__body">
      <div class="ip-card__name">…</div>
      <button class="ip-card__fav ip-card__fav--active">…</button>
    </div>
  </article>
</div>
```

### 11.3 Body class por página

`base.html` expõe `{% block body_class %}{% endblock %}` no `<body>`.
A listagem de instrutores usa `has-white-nav` para inverter o
`background` da navbar para branco. **Use esse mecanismo** sempre que
um ajuste de chrome global precisar ser específico de uma rota.

### 11.4 Comentários no template

Em Django templates, `{# … #}` **só é single-line**. Para blocos,
use `{% comment %}…{% endcomment %}`. Quebras de linha dentro de
`{# #}` vazam para o HTML.

### 11.5 `[hidden]` + `display`

`hidden` é sobrescrito por qualquer `display: flex/block` da classe.
Quando precisar esconder algo que tem display explícito, adicione:

```css
.classe[hidden] { display: none; }
```

Ou prefira uma classe utilitária (`.is-hidden { display: none !important; }`).

---

## 12. Anti-padrões

Coisas que **não** existem no Kondutor (e não devem ser introduzidas):

- ❌ Azul institucional (`#1E40AF` etc.) — autoescolas tradicionais usam azul; nós nunca.
- ❌ Cantos retos em peças interativas (chips, cards, search). Apenas grid de página pode ter canto reto.
- ❌ Sombras coloridas além do botão accent.
- ❌ Gradientes em texto (sempre cor sólida).
- ❌ Drop-shadows e glow excessivo (sensação de "neon SaaS").
- ❌ Botões com seta de "→" no texto. Texto + arrow é noise — use só o verbo.
- ❌ Ícones pequenos com fill colorido (apenas estrela `#F5B400` é exceção, vinda de Airbnb).
- ❌ Tipografia com peso 900 ou italic — nem display, nem body.
- ❌ Modais centralizados full-overlay para ações simples — preferimos sheets, popovers ou inline.
- ❌ Toast no topo da tela — feedback é inline ou banner contextual.
- ❌ `text-transform: uppercase` em parágrafos. Apenas em pills/eyebrows ≤12px.

---

## 13. Referências

- **Inspiração base:** [getdesign.md/airbnb/design-md](https://getdesign.md/airbnb/design-md) — adaptado para um marketplace brasileiro de educação para a estrada.
- **Cor accent:** Rausch (`#FF385C`) — herdado de Airbnb por afinidade conceitual de marketplace warm.
- **Tipografia:** [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) (substitui Airbnb Cereal por motivo de licenciamento).
- **Implementação:** repositório [github.com/bipe-ai/kondutor](https://github.com/bipe-ai/kondutor).
