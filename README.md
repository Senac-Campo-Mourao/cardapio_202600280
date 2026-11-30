# Brasa Burger & Pizza — Cardápio digital

Cardápio de um restaurante **fictício**, no estilo dos apps de delivery,
feito na disciplina **202600280 - HTML E CSS - CRIAÇÃO DE WEBSITES** do Senac PR.

## Como abrir

Abra o `index.html` no navegador ou use a extensão Live Server do VS Code.
Para testar a versão de celular, use o modo dispositivo do DevTools (Ctrl + Shift + M).

## Estrutura de pastas

```
cardapio/
├── index.html
├── README.md
├── img/
│   ├── capa.jpg              # imagem de fundo da capa
│   └── pratos/               # uma foto 4:3 por prato
├── styles/
│   ├── reset.css             # 1. zera diferenças entre navegadores
│   ├── variables.css         # 2. cores, fontes, espaços (tokens)
│   ├── base.css              # 3. corpo, tipografia e utilitários
│   ├── layout.css            # 4. grandes regiões e media queries
│   └── components.css        # 5. peças reutilizáveis (card, botão, selo...)
└── scripts/
    └── carrinho.js           # desafio opcional: contador do carrinho
```

Os CSS são carregados na ordem acima, do mais geral para o mais específico.

## Conceitos praticados

- **HTML semântico:** `header`, `nav`, `main`, `section`, `article`, `footer`.
- **Box model:** `padding`, `border`, `margin` e `box-sizing: border-box`.
- **Flexbox:** topo, barra de categorias, interior dos cards e alinhamento dos preços.
- **Grid:** grade de pratos e rodapé, com card de destaque ocupando duas colunas (`grid-column: span 2`).
- **Responsivo e mobile first:** 1 coluna no celular, 2 no tablet (600px) e 3 no computador (960px).
- **Imagens:** `aspect-ratio`, `object-fit: cover` e capa com degradê por cima da foto.
- **Navegação interna:** links `#secao`, `scroll-behavior: smooth` e topo fixo com `position: sticky`.
- **Variáveis CSS e BEM:** `.prato__nome` (elemento) e `.selo--aberto` (modificador).
- **Acessibilidade:** textos alternativos, `aria-label` nos ícones, foco visível e movimento reduzido.

## Como personalizar

- **Identidade:** troque cores e fontes em `styles/variables.css`.
- **Pratos:** copie um `<article class="prato">` inteiro e altere foto, nome, descrição e preço.
- **Fotos:** use imagens em proporção 4:3, com até 800px de largura, na pasta `img/pratos/`.

## Dependências

- [Font Awesome 7](https://fontawesome.com) (versão gratuita), via CDN.
- Fontes Bricolage Grotesque e Inter, do Google Fonts.

## Créditos das imagens

Todas as fotos estão em domínio público (CC0 ou Marca de Domínio Público) e foram
encontradas pelo [Openverse](https://openverse.org). Mesmo sem exigência de
atribuição, registrar a origem é uma boa prática.

| Arquivo | Autor | Licença | Origem |
| --- | --- | --- | --- |
| `aneis-de-cebola.jpg` | Swetha B Chandran | CC0 (domínio público) | https://wordpress.org/photos/photo/3586aa90d6/ |
| `batata-frita.jpg` | StockSnap | CC0 (domínio público) | https://commons.wikimedia.org/w/index.php?curid=113264465 |
| `batata-rustica.jpg` | Yotam Nachum | CC0 (domínio público) | https://commons.wikimedia.org/w/index.php?curid=81735185 |
| `brownie.jpg` | pixellaphoto | CC0 (domínio público) | https://www.flickr.com/photos/137643065@N06/23698710074 |
| `burger-da-horta.jpg` | watts_photos | Marca de Domínio Público | https://www.flickr.com/photos/126288307@N05/16012072741 |
| `calabresa.jpg` | MyStockPhotos | CC0 (domínio público) | https://www.flickr.com/photos/136375272@N05/48692072833 |
| `capa.jpg` | Autor não informado | CC0 (domínio público) | https://www.rawpixel.com/image/5914811/image-public-domain-fire-food |
| `cheddar-bacon.jpg` | Evan-Amos | CC0 (domínio público) | https://commons.wikimedia.org/w/index.php?curid=16922447 |
| `cheeseburger.jpg` | DeepHotSnow | CC0 (domínio público) | https://commons.wikimedia.org/w/index.php?curid=162265611 |
| `classico.jpg` | palewire | CC0 (domínio público) | https://www.flickr.com/photos/77114776@N00/3710886961 |
| `combo-brasa.jpg` | Theipu | CC0 (domínio público) | https://commons.wikimedia.org/w/index.php?curid=138186032 |
| `limonada-de-morango.jpg` | Artem Beliaikin | CC0 (domínio público) | https://www.flickr.com/photos/157635012@N07/43108065435 |
| `limonada-suica.jpg` | Bildflut85 | CC0 (domínio público) | https://www.flickr.com/photos/144218922@N07/31896469500 |
| `margherita.jpg` | Jakub Kapusnak | CC0 (domínio público) | https://www.rawpixel.com/image/448258/authentic-italian-pizza-pieces |
| `milkshake-baunilha.jpg` | Bildflut85 | CC0 (domínio público) | https://www.flickr.com/photos/144218922@N07/32367360645 |
| `pizza-da-casa.jpg` | Jos Velasco | CC0 (domínio público) | https://wordpress.org/photos/photo/9516528906/ |
| `sundae.jpg` | Julianibarra | CC0 (domínio público) | https://commons.wikimedia.org/w/index.php?curid=85382064 |
