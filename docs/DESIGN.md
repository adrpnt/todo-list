# Paleta de cores e tipografia

Referência visual do app web (`apps/web`). As cores ficam em `apps/web/src/index.css` e os estilos dos componentes em `apps/web/src/App.css`.

A ideia visual é a de um livro de registros: uma folha de papel (`--paper`) sobre uma mesa (`--desk`), com tinta escura, detalhes em dourado e um "carimbo" avermelhado para ênfase e erros.

## Tipografia

| Papel | Fonte | Pesos | Fallback |
| --- | --- | --- | --- |
| Títulos e marca | Fraunces | 500, 600 | `serif` |
| Corpo, formulários, botões | IBM Plex Mono | 400, 500, 600 | `ui-monospace, monospace` |

Carregamento via Google Fonts:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  rel="stylesheet"
  href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600&family=IBM+Plex+Mono:wght@400;500;600&display=swap"
/>
```

A IBM Plex Mono é a fonte do `body`. A Fraunces é aplicada só nos títulos, sempre com peso 500.

### Escala

| Tamanho | Fonte | Uso |
| --- | --- | --- |
| 34px | Fraunces | Título principal da página (h1) |
| 18px | Fraunces | Título de seção |
| 17px | Fraunces | Nome do app no topo |
| 15px | Plex Mono | Texto base, inputs, itens da lista |
| 13px | Plex Mono | Textos auxiliares |
| 12px | Plex Mono | Botões, datas, legendas, alertas |
| 11px | Plex Mono | Eyebrow (texto acima do título) e metadados |
| 10px | Plex Mono | Selos e marcadores |

### Detalhes

- Eyebrow: 11px, caixa alta, `letter-spacing: 3px`, cor `--gold`.
- Botões e labels em caixa alta: `letter-spacing: 1px`.
- Metadados pequenos: `letter-spacing` entre 0.3px e 0.5px.
- Raio de borda: 2px a 3px. Elementos circulares usam 50%.

## Cores

O tema é definido pelo atributo `data-theme` no `<html>` (`light` ou `dark`). Sem atributo, vale o tema claro.

| Variável | Papel | Claro | Escuro |
| --- | --- | --- | --- |
| `--desk` | Fundo da página | `#E8E1CF` | `#121212` |
| `--desk-ink` | Texto sobre o fundo | `#16221B` | `#EDEDED` |
| `--desk-muted` | Texto secundário sobre o fundo | `#4F5F50` | `#9E9E9E` |
| `--paper` | Superfície principal (a folha) | `#FBF8F1` | `#1C1C1C` |
| `--paper-edge` | Borda da folha | `transparent` | `rgba(255, 255, 255, 0.07)` |
| `--ink` | Texto principal | `#16221B` | `#E6E6E6` |
| `--muted` | Texto secundário | `#5A6B5B` | `#A0A0A0` |
| `--line` | Divisórias | `#D3C9AE` | `#383838` |
| `--gold` | Destaque | `#6F5A17` | `#D4AC4E` |
| `--gold-strong` | Destaque mais forte (hover, sublinhados) | `#5E4C12` | `#E3BF66` |
| `--stamp` | Ênfase, erros, itens concluídos | `#8B3A2E` | `#E07A64` |
| `--stamp-soft` | Fundo de alertas | `rgba(139, 58, 46, 0.08)` | `rgba(224, 122, 100, 0.12)` |
| `--button` | Fundo do botão | `#16221B` | `#E9E2CF` |
| `--button-ink` | Texto do botão | `#FBF8F1` | `#16221B` |
| `--button-hover` | Fundo do botão no hover | `#5E4C12` | `#D4AC4E` |
| `--shadow` | Sombra da folha | `rgba(22, 34, 27, 0.16)` | `rgba(0, 0, 0, 0.55)` |
| `--focus` | Anel de foco | `#8C7126` | `#D4AC4E` |

O anel de foco é `outline: 2px solid var(--focus)` com `outline-offset: 2px`. A folha usa `box-shadow: 0 24px 48px var(--shadow)`.

## Troca de tema

- Um script inline no `<head>` de `apps/web/index.html` aplica o tema antes do React montar, para a tela não piscar no tema errado.
- A ordem de escolha é: valor salvo na chave `@theme` do `localStorage`, depois a preferência do sistema (`prefers-color-scheme`).
- No React, o tema fica em `ThemeProvider` (`src/contexts`), é lido com o hook `useTheme` e trocado pelo componente `ThemeToggle`.
