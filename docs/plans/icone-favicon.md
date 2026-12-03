---
titulo: Ícone customizado e favicon
data: 2026-12-03
status: implementado
---

# Ícone customizado e favicon

## Decisões

- **Motivo:** monograma "E" geométrico, desenhado em `path` (sem depender da Fraunces, que um favicon SVG não carrega), em tinta `#1B1A17` sobre quadrado dourado `#F2B705`, com borda preta e sombra deslocada, no mesmo estilo do `.empty-icon`.
- **Formatos:** `favicon.svg` (navegadores modernos) e `apple-touch-icon.png` de 180px com fundo papel `#FAF7EF` opaco (o iOS não aceita transparência e arredonda os cantos).
- **Local:** pasta `assets/`, referenciada com caminhos relativos por causa do GitHub Pages.
- **Uso na UI:** além do favicon, o ícone aparece no header como `<img>` decorativo (`alt=""`) de ~40px à esquerda do `h1`; leitores de tela continuam lendo só o título.

## Implementação

1. Criar `assets/favicon.svg` em grade 32×32.
2. Gerar `assets/apple-touch-icon.png` renderizando o SVG no Chromium (Playwright) sobre fundo papel.
3. Em `index.html`, adicionar `<link rel="icon" type="image/svg+xml">` e `<link rel="apple-touch-icon">` e o logo no header.
4. Verificar no navegador: favicon carregado (HTTP 200) e header em desktop e mobile.
