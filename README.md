# Portfólio — Pedro Leal Gonçalves

Portfólio pessoal em formato de jogo. Explora um pequeno mapa e visita as quatro
estações para descobrir o perfil, as competências, os projetos e os contactos.

## Jogar

Abre `index.html` no browser ou usa a versão publicada no GitHub Pages.

- **WASD / setas** — mover
- **E / Enter** — interagir com a estação mais próxima
- Em telemóvel, usa os controlos táteis por baixo do mapa

## Editar o conteúdo

Todo o conteúdo está no objeto `PROFILE`, no topo do `<script>` em `index.html`:

```js
const PROFILE = {
  name: "Pedro Leal Gonçalves",
  role: "Engenheiro de Software",
  about: "...",
  skills: ["JavaScript", "Node.js", "..."],
  projects: ["...", "..."],
  contact: "https://github.com/Pedro742007"
};
```

Basta alterar esses valores e voltar a abrir a página.

## Tecnologia

HTML, CSS e JavaScript puros, sem dependências. O mapa é desenhado num
`<canvas>` de 720x480 e o jogo corre com `requestAnimationFrame`.
