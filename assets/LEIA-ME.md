# Imagens necessárias

Coloque os arquivos exatamente com estes nomes. Todos devem ser **locais**
(nunca CDN externo). O `index.html` já aponta para cada caminho abaixo.

## Mockup principal (hero + card VIP)
- `hero-mockup.png` — ebook + celular + páginas. É o LCP da página.

## Vitrine de desejo (6 cards)
- `tema-medo-do-futuro.png`
- `tema-comparacao.png`
- `tema-pressao.png`
- `tema-solidao.png`
- `tema-proposito.png`
- `capa-83-esbocos.png` — capa do ebook (card largo)

## Bônus (PNG com **fundo transparente** — senão o efeito flutuante quebra)
- `bonus-plano-12-meses.png`
- `bonus-perguntas-celula.png`
- `bonus-versiculos-ansiedade.png`

## Páginas internas — marquees (`inside/`)
- `inside/2.png` … `inside/15.png` (14 arquivos)

## Depoimentos (`depoimentos/`)
- `depoimentos/depoimento-1.jpg`
- `depoimentos/depoimento-2.jpg`
- `depoimentos/depoimento-3.jpg`

---

# Placeholders a trocar no `index.html`

| Placeholder | Onde | O que é |
|---|---|---|
| `[PIXEL_ID_UTMIFY]` | `<head>` | pixelId da UTMify |
| `[URL_FLIPBOOK_HEYZINE]` | seção "Veja por dentro" | URL do embed Heyzine |
| `[LINK_CHECKOUT_VIP]` | IIFE `LINKS` | checkout R$ 29,90 |
| `[LINK_CHECKOUT_DOWNSELL]` | IIFE `LINKS` | checkout R$ 25,90 |
| `[LINK_CHECKOUT_BASICO]` | IIFE `LINKS` | checkout R$ 19,90 |
