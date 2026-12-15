▶ Ver funcionando: https://cauanicordeiro.github.io/responsividade/

# Responsividade — 3 mini-projetos 📱

Desafio prático de responsividade do curso FullStack da Rocketseat: três páginas pensadas para desktop e adaptadas para tablet e mobile com media queries, seguindo a abordagem **Mobile First**.

## Os projetos

### 1. Perfil de viagens (`perfil-viagens/`)

Página de perfil com foto de capa, avatar, dados da viajante, estatísticas e galeria de fotos.

- **Mobile:** perfil empilhado e centralizado, galeria em 1 coluna
- **Tablet (≥ 640px):** galeria em 2 colunas, capa mais alta
- **Desktop (≥ 960px):** perfil lado a lado (avatar + dados), galeria em 3 colunas
- Técnicas: Flexbox para o perfil, Grid para a galeria, `object-fit: cover` e `aspect-ratio` nas fotos

### 2. Portal de notícias (`portal-noticias/`)

Portal de notícias de tecnologia com manchete em destaque e grade de notícias — no **modo claro** da marca caucode_.

- **Mobile:** manchete empilhada, notícias em 1 coluna
- **Tablet (≥ 640px):** notícias em 2 colunas
- **Desktop (≥ 960px):** manchete lado a lado (imagem + texto), notícias em 3 colunas
- Técnicas: Grid que colapsa por breakpoint, `aspect-ratio` nas imagens, links em musgo sublinhados (no modo claro, o amarelo nunca é cor de texto)

### 3. Formulário de matrícula (`formulario-matricula/`)

Formulário completo com dados pessoais, endereço e escolha de curso.

- **Mobile:** todos os campos empilhados em 1 coluna
- **Desktop (≥ 720px):** grade de 2 colunas, com campos largos (nome, rua, curso) ocupando a linha inteira
- Técnicas: Grid com `grid-column: 1 / -1` para campos largos, alvos de toque de 48px, validação com mensagens de erro

## Técnicas de responsividade usadas

- **Mobile First:** estilos base para telas pequenas, media queries com `min-width` adicionando colunas conforme a tela cresce
- **CSS Grid** para galerias, grades de notícias e campos de formulário
- **Flexbox** para perfis, navegação e alinhamentos
- **Imagens fluidas:** `max-width: 100%`, `object-fit: cover` e `aspect-ratio` para não distorcer nem quebrar o layout
- **Tipografia e espaçamento em sistema:** escala 32/24/20/16/14 e grade de espaçamento de 8px
- **Acessibilidade:** foco visível de 2px, texto base de 16px, alvos de toque de 44px+, `prefers-reduced-motion` respeitado

## Como visualizar

Abra o `index.html` de cada subpasta no navegador e redimensione a janela (ou use o modo de dispositivo das ferramentas de desenvolvedor) para ver os layouts mudarem.

## Tecnologias

- HTML5 semântico
- CSS3 (Grid, Flexbox, media queries, variáveis)
- Identidade visual **caucode_** 💛 (verde musgo + amarelo, modos escuro e claro)

---

Feito com 💛 por **caucode_**
