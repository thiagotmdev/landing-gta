# Dev City — Selecione seu personagem

Uma página web interativa inspirada em jogos de ação. Escolha um personagem, troque o cenário ou envie uma foto para transformá-la em um personagem de videogame.

## Prévia do projeto

![Prévia do projeto](img/preview.png)

## Funcionalidades

- Seleção entre Lucia, Jason e CJ.
- Troca entre os cenários disponíveis.
- Upload de uma foto para gerar uma versão ilustrada como personagem de videogame usando a API de imagem do Puter.
- Interface com HTML, CSS e JavaScript, sem etapa de build.

## Como executar

1. Clone ou baixe este repositório.
2. Abra o arquivo `index.html` em um navegador moderno.

Para uma experiência mais consistente, você pode servir a pasta com um servidor local, por exemplo usando a extensão **Live Server** do Visual Studio Code.

## Como usar

- Clique em um dos retratos na parte inferior para selecionar Lucia, Jason ou CJ.
- Clique em uma das miniaturas à direita para trocar o cenário.
- Clique no ícone de câmera e escolha uma imagem para solicitar a geração de um personagem.

> A geração de imagem depende do serviço externo Puter e de conexão com a internet. O projeto carrega a biblioteca do Puter a partir de `https://js.puter.com/v2/`.

## Estrutura de arquivos

```text
.
├── index.html       # Estrutura da página
├── styles.css       # Estilos e layout
├── scripts.js       # Seleção de personagem, cenários e geração de imagem
└── img/             # Personagens e imagens de fundo
```

## Tecnologias

- HTML5
- CSS3
- JavaScript
- [Puter.js](https://js.puter.com/)
- Google Fonts (Bangers e Inter)
