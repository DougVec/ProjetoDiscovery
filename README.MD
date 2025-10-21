# DevLinks – Página de Links Pessoais

Uma página simples de perfil e links, no estilo "link-in-bio", com alternância de tema claro/escuro, avatar circular e lista de atalhos para suas redes e projetos.

## Visão geral

Este projeto é uma adaptação inspirada no DevLinks da Rocketseat. Ele apresenta:

- Avatar redondo centralizado com borda adaptativa ao tema
- Botão para alternar entre tema claro e escuro
- Lista de links com efeito hover
- Ícones sociais usando Ionicons
- Fundo responsivo (imagens para mobile e desktop)
- Variáveis CSS para facilitar personalização

## Tecnologias

- HTML5
- CSS3 (variáveis, media queries, efeitos de blur)
- JavaScript (toggle de tema)
- Google Fonts (Inter)
- Ionicons

## Como executar

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` diretamente no navegador.
   - Opcional: use uma extensão como Live Server no VS Code para recarregar automaticamente.

## Estrutura do projeto

```
index.html        # Estrutura da página (perfil, links, ícones)
style.css         # Estilos, temas (claro/escuro) e responsividade
script.js         # Lógica do botão de tema e troca de imagem/alt
assets/           # Imagens de fundo e avatar
```

## Personalização rápida

- Avatar e foto de perfil: substitua `assets/Avatar.png` pela sua imagem.
- Nome/usuário: edite o conteúdo do elemento `<p>` dentro de `#profile` em `index.html`.
- Links: ajuste os itens da lista `<ul>` em `index.html` com seus URLs.
- Ícones sociais: edite os `<ion-icon>` e URLs na seção `#social-links`.
- Temas e cores: altere as variáveis em `:root` e `.light` no `style.css`.
- Fundos: troque as imagens de `--bg-url` em `style.css` (mobile e desktop).

## Créditos

Baseado e inspirado no projeto DevLinks da Rocketseat (Mayk Brito). Este repositório adapta o layout e as ideias para fins de estudo e uso pessoal.
