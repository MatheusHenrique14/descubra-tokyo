# Registro de Uso de IA e documentação técnica — Entrega 3

Projeto: Descubra Tokyo  
Páginas: Início, Pontos Turísticos, Gastronomia e Contato

Este registro cobre o trabalho da Entrega 3 feito com apoio de IA nesta sessão: semântica, caminhos relativos, formulário, acessibilidade e responsividade. O texto e as imagens das páginas já existiam antes desta etapa.

## 1. Mapeamento de uso

A IA participou de todo o ajuste desta entrega. O conteúdo editorial (textos e fotos) não foi reescrito.

| Arquivo | O que teve apoio de IA |
|---|---|
| `html/index.html` | Logo deixou de ser `h1`. Um `h1` na página. Blocos `about`, `reason` e `what-to-visit` viraram `section`. Skip link. Caminhos relativos. Texto alternativo da foto do templo. |
| `html/pontos.html` | Um único `h1`. Banner dentro do `main`. Cards viraram `article`. Skip link. Caminhos relativos. |
| `html/gastronomia.html` | Mesma estrutura de Pontos, nos blocos de gastronomia. |
| `html/contato.html` | `h1` da página. Formulário com nome, e-mail e mensagem. Skip link. Caminhos relativos. |
| `css/style.css` | Foco visível, skip link, variáveis de cor e espaçamento, imagens fluidas e os breakpoints. |
| `css/pontos.css` | Espaçamento com variáveis e breakpoints alinhados aos das outras folhas. |
| `css/gastronomia.css` | O mesmo ajuste de Pontos. |
| `css/contato.css` | Estilo dos campos, breakpoints e correção do hover do botão. |

Não houve JavaScript. Não houve framework CSS.

## 2. Prompts utilizados

Os prompts abaixo estão na íntegra, na ordem em que foram enviados.

### Prompt 1

Preciso conduzir este trabalho de HTML e CSS.

Anexei o PDF que o Professor nos enviou contendo todos os requisitos necessários para a realização do trabalho.

Além disso, ele nos enviou um feedback sobre o que foi descontando do trabalho, pois já estamos na "Entrega 3".

Aqui está o que ele disse:

Boa noite! Tudo certo e vc?

Material avaliado: branch entrega-2 do repositório enviado (commit effa10e, 19/11/2026): css/style.css, css/pontos.css, css/gastronomia.css, css/contato.css e as 4 páginas em html/ (index, pontos, gastronomia, contato) Tema: "Descubra Tokyo", guia turístico de Tóquio (Início, Pontos Turísticos, Gastronomia e Contato)

Descontos
faltam section e article. Os blocos (about, reason, what-to-visit, attractions, gastronomy-items) e os cards continuam sendo div.
dois h1 em pontos.html e gastronomia.html (o logo e o título da página), e nenhum título próprio em index.html e contato.html. Agora o h1 do logo também está dentro de um <a>, o que faz o leitor de tela anunciar o título inteiro como link.
caminhos absolutos (/html/..., /css/..., /images/...). Nesta entrega o problema ficou maior: além da navegação e das imagens, os CSS também deixam de carregar se o site for aberto pelo arquivo (duplo clique) ou publicado no GitHub Pages (que serve o projeto em /descubra-tokyo/). Conferido: aberta direto do disco, pontos.html aparece sem nenhum estilo.
o banner de pontos.html e gastronomia.html continua fora do main, sem landmark.

Abaixo a tabela de critérios:
Quadro por critério
Critério (peso no documento)
Pontos
Máx.
Estrutura e semântica corretas (20%)
12
20
CSS sem framework, Flexbox/Grid, variáveis (25%)
16
25
Responsividade nos 3 breakpoints (20%)
13
20
Acessibilidade: checklist + teclado (20%) (contraste medido, cobrado na Entrega 3)
7
20
Registro de Uso de IA (15%)
0
15
Total
48
100

Lembrando: Sobre o registro do uso de IA relevei e não houve descontos em relação a isso.

Qualquer dúvida estou à disposição.

Antes de começar a mexer no código, me diga o que irá fazer, divida em etapas.

Você tem permissão para mexer em todo o código.

### Prompt 2

Prossiga para a Etapa 1.

### Prompt 3

Prossiga para a Etapa 2.

### Prompt 4

Prossiga para a Etapa 3.

### Prompt 5

Prossiga para a Etapa 4.

### Prompt 6

Prossiga para a Etapa 5.

### Prompt 7

Revise tudo que foi feito e veja se atende aos requisitos do PDF.

### Prompt 8

Mas o article e aside não se tratam de uma obrigação, correto?

### Prompt 9

Então está tudo certo com o projeto?

### Prompt 10

Vamos criar este relatório agora.

## 3. Revisão técnica

Três alterações feitas na revisão do código gerado, no formato pedido: o que a IA gerou, o que foi alterado e por quê.

### Alteração 1 — validação do nome

O que a IA gerou: o campo nome com `pattern="[A-Za-zÀ-ÿ -]{2,}"`.

O que foi alterado: o hífen foi escapado, ficando `pattern="[A-Za-zÀ-ÿ \-]{2,}"`.

Por que foi alterado: no Chrome o atributo `pattern` usa a flag `v`. Com o hífen solto dentro da classe, a expressão era inválida e o navegador ignorava o `pattern`. O valor "123" passava. Com o hífen escapado, número é recusado e nomes como "Maria Silva" e "João" continuam válidos.

### Alteração 2 — largura das imagens da home

O que a IA gerou: as fotos de Início permaneceram com largura fixa, 600px em `.about` e `.what-to-visit`, e 1200px em `.reason`.

O que foi alterado: as três passaram a `width: min(600px, 46%)`, com `min-width: 0`, `object-fit: cover` e `max-width: 100%` em `img`.

Por que foi alterado: a largura fixa, somada ao tamanho intrínseco da foto, estourava a tela. O item flex também não encolhia, porque a largura mínima automática de uma imagem é o tamanho do arquivo. Em 1280px, 768px e 480px a página ficou sem rolagem horizontal.

### Alteração 3 — texto justificado no mobile

O que a IA gerou: os parágrafos continuaram com `text-align: justify` também abaixo de 480px.

O que foi alterado: nesse breakpoint, os parágrafos da home, de Pontos e de Gastronomia passaram a `text-align: left`.

Por que foi alterado: na coluna estreita a justificação abria vãos grandes entre as palavras e o texto ficava difícil de ler. A partir de 768px a justificação foi mantida.

### Decisão de revisão que não entrou no código

Na revisão final, a ausência de `aside` e de `article` em Início e Contato foi apontada como possível lacuna. A leitura correta do enunciado é outra: esses elementos entram quando o conteúdo pede. Os cards de Pontos e Gastronomia são `article` porque cada um se sustenta sozinho. Início e Contato ficam em `section`. Não há conteúdo complementar, então não foi criado um `aside` vazio.

## 4. Documentação técnica

### Abordagem desktop-first

O layout nasceu largo: faixas lado a lado na home e grade de três colunas em Pontos e Gastronomia. Por isso a base do CSS vale para desktop, a partir de 1200px, e as telas menores são ajustadas com `max-width`.

| Largura | O que muda |
|---|---|
| 1200px ou mais | Base. Faixas lado a lado e cards em três colunas. |
| até 1199px | Cards em duas colunas. Faixas da home com espaçamento menor. |
| até 768px | Tablet. Menu e faixas empilham. |
| até 480px | Mobile. Uma coluna, títulos menores e texto alinhado à esquerda. |

A mesma explicação está no comentário no início de `css/style.css`.

### Convenção de classes

As classes usam kebab-case e o nome descreve o bloco.

- Seção da página: `about`, `reason`, `what-to-visit`, `attractions`, `gastronomy-items`, `contact-title`, `contact-form`, `banner`.
- Peça dentro do bloco: `text-block`, `card-attraction`, `card-gastronomy`, `card-image`, `card-description`, `field`.
- Peça repetida no site: `logo`, `skip-link`.

Não foi usada metodologia pronta (BEM, Bootstrap ou outra). O padrão é o mesmo nas quatro folhas: o bloco recebe a classe, e o que só existe dentro dele repete o nome do bloco (`card-image`, `card-description`).
