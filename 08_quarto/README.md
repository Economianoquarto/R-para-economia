# Tutorial 08 — Páginas, sites e blogs com Quarto (sem elementos dinâmicos)

Esta pasta mostra **três maneiras de publicar uma análise em R como página
web**, usando arquivos Quarto (`.qmd`):

1. uma **página única**, igual à dos painéis do curso, mas sem menu dinâmico;
2. um **site** com várias páginas e barra de navegação;
3. um **blog**, com uma lista automática de posts.

Os três usam os **mesmos dados reais**: o valor adicionado por setor (agropecuária,
indústria e serviços) dos municípios do Maranhão em 2021, baixado do
**SIDRA/IBGE** com `sidrar`, com os mapas feitos com **geobr** e os gráficos com
**ggplot2**. Assim, o que muda de um exemplo para o outro é só a **estrutura**,
não o conteúdo.

> **Atenção:** os exemplos baixam os dados **na hora de renderizar**. Precisam de
> internet, e cada exemplo leva de 40 a 60 segundos para ser gerado.

**Material de apoio:** o [guia em PDF](guia_comandos_quarto.pdf) explica, com
exemplos curtos, os principais comandos do Quarto e do R usados aqui, e termina
com uma "cola rápida" (*quero... então uso...*). Para gerar o PDF de novo:
`quarto render guia_comandos_quarto.qmd --to pdf` (precisa de LaTeX instalado).

---

## 1. Qual é a ideia?

Os dois painéis do curso:

- [Labor share nos setores industriais](https://economianoquarto-ls.share.connect.posit.cloud/)
  (repositório: [Economianoquarto/LS](https://github.com/Economianoquarto/LS));
- [Participação setorial no valor adicionado](https://economianoquarto-va2021estados.share.connect.posit.cloud/)
  (repositório: [Economianoquarto/VA](https://github.com/Economianoquarto/VA)).

São páginas Quarto com um menu (`selectInput`) em que o leitor escolhe um setor
ou um estado, e o gráfico ou o mapa **muda na hora**. Para isso funcionar, o R
precisa ficar rodando em um servidor (por isso o `server: shiny` no cabeçalho).

Os exemplos desta pasta refazem o painel **VA** sem essa parte: o R roda **uma
única vez**, no momento de gerar a página, e tudo o que ele produz (números,
tabelas, gráficos e mapas) vira conteúdo fixo dentro de arquivos HTML.

| Nos painéis dinâmicos (LS e VA)               | Nos exemplos desta pasta                                |
|-----------------------------------------------|---------------------------------------------------------|
| `server: shiny` no cabeçalho                  | não existe                                              |
| `selectInput()` para escolher o estado        | um estado fixo, escolhido no código (`uf_codigo`)       |
| `renderPlot()` que redesenha o gráfico        | gráfico `ggplot2` comum, salvo como imagem              |
| mapa interativo com `leaflet`                 | mapa estático com `ggplot2` e `geom_sf()`               |
| escolher o setor em um menu                   | `facet_wrap()`: um mapa por setor, lado a lado          |
| precisa de um servidor com R                  | qualquer hospedagem de páginas estáticas serve          |

---

## 2. O que há nesta pasta

```text
08_quarto/
├── README.md                     <- este documento
├── guia_comandos_quarto.pdf      <- guia em PDF com os principais comandos
├── guia_comandos_quarto.qmd      <- código-fonte do guia (para editar e gerar de novo)
│
├── 01_pagina_unica/              <- exemplo 1: UMA página
│   └── pagina_unica.qmd
│
├── 02_site/                      <- exemplo 2: site com várias páginas
│   ├── _quarto.yml               <- configuração do site (menu, tema, idioma)
│   ├── index.qmd                 <- página inicial (só texto)
│   ├── dados.qmd                 <- página "Dados": SIDRA e conferências
│   ├── graficos.qmd              <- página "Gráficos": ggplot2
│   ├── mapas.qmd                 <- página "Mapas": geobr + geom_sf
│   └── sobre.qmd                 <- página "Sobre"
│
└── 03_blog/                      <- exemplo 3: blog
    ├── _quarto.yml               <- configuração do blog
    ├── index.qmd                 <- página inicial, com a lista de posts
    ├── sobre.qmd
    └── posts/
        ├── _metadata.yml         <- opções comuns a todos os posts
        ├── 01-o-que-e-valor-adicionado/index.qmd      (tabelas)
        ├── 02-composicao-dos-maiores-municipios/index.qmd   (gráficos)
        └── 03-mapa-do-setor-predominante/index.qmd    (mapa)
```

Não há arquivos de dados nem scripts auxiliares: **os próprios `.qmd` baixam os
dados**. Cada subpasta é um projeto independente, que pode ser copiado,
renderizado e publicado sozinho.

Ao renderizar, o Quarto cria arquivos novos (`pagina_unica.html`, as pastas
`_site/` e `.quarto/`). Eles são **resultado**, não código-fonte, e estão no
`.gitignore`. Pode apagá-los quando quiser: renderizar de novo os recria.

---

## 3. Anatomia de um arquivo `.qmd`

Um `.qmd` é um arquivo de texto com **três tipos de conteúdo**:

````markdown
---
title: "Meu título"
format:
  html:
    toc: true
---

## Uma seção

Texto normal, escrito em **Markdown**. Também dá para escrever R no meio da
frase: a base tem `r nrow(dados)` linhas.

```{r}
#| label: meu-bloco
#| echo: true

dados %>% count(setor)
```
````

| Parte                  | O que é                                                                 | Exemplo acima                |
|------------------------|-------------------------------------------------------------------------|------------------------------|
| **Cabeçalho (YAML)**   | Configurações do documento, entre dois `---`. Aqui `nome: valor` e a identação importam. | `title`, `format`            |
| **Texto (Markdown)**   | Títulos com `#`, **negrito** com `**`, listas com `-`, tabelas com `\|`. | `## Uma seção`               |
| **Bloco de código (chunk)** | Código R entre ` ```{r} ` e ` ``` `. O R roda e o resultado entra na página. | o bloco `meu-bloco`          |
| **Opções do bloco**    | Linhas que começam com `#\|`, no topo do bloco.                        | `label`, `echo`              |
| **Código em linha**    | `` `r expressao` `` dentro do texto: o R calcula e escreve o valor.    | `` `r nrow(dados)` ``        |

Três regras que evitam muita dor de cabeça:

- no YAML, **use espaços, nunca Tab**, e mantenha o recuo de cada nível;
- as opções do bloco (`#|`) vêm **antes** do código, sem linha em branco entre
  elas e o `{r}`;
- o Quarto roda os blocos **de cima para baixo**. Um objeto só existe depois do
  bloco que o cria; usar `` `r nome_uf` `` no texto antes de criá-lo dá erro.

### Quem manda em quem: três níveis de configuração

Uma mesma opção (por exemplo, `echo`, que mostra ou esconde o código) pode ser
definida em três lugares. **O mais específico ganha**:

```text
_quarto.yml  (o site inteiro)   <  cabeçalho do .qmd (a página)   <  opção #| do bloco
```

Isso aparece no site: o `_quarto.yml` diz `echo: false` (código oculto), a
página `dados.qmd` diz `echo: true` (código à mostra, dobrável) e, na página
`graficos.qmd`, um único bloco (o histograma) usa `#| echo: true`. Compare os
três arquivos.

---

## 4. Como gerar (renderizar) os exemplos

**Pacotes necessários:** `tidyverse` (já usado nos outros tutoriais), `sidrar`,
`geobr` e `sf` (tutoriais 02, 05 e 06), além de `knitr` e `rmarkdown`. O **Quarto**
já vem com o RStudio recente e com o Posit Cloud; no computador próprio, veja
[quarto.org/docs/get-started](https://quarto.org/docs/get-started/).

**Pelo RStudio / Posit Cloud:** abra o `.qmd` e clique em **Render**. Isso gera a
página aberta. Para o site e o blog, o mais simples é o terminal (aba
**Terminal**):

```bash
cd 08_quarto/01_pagina_unica
quarto render pagina_unica.qmd      # gera pagina_unica.html

cd ../02_site
quarto render                       # gera a pasta _site/

cd ../03_blog
quarto render                       # gera a pasta _site/
```

Para ver o resultado, abra o `.html` no navegador (no site e no blog, abra
`_site/index.html`). No Posit Cloud, clique no arquivo `.html` no painel
**Files** e escolha **View in Web Browser**.

Durante a edição, `quarto preview` (no terminal, dentro da pasta do projeto)
abre uma prévia que se atualiza sempre que você salva um arquivo.

> Os exemplos foram testados com Quarto 1.1.251, R 4.4.1 e geobr 2.1.0. Em
> versões antigas do Quarto pode aparecer o aviso `Deprecated: --self-contained`.
> Ele é inofensivo: a página é gerada normalmente.

---

## 5. Os dados

### De onde vêm

| Fonte | O que traz | Como é baixada |
|-------|------------|----------------|
| **SIDRA/IBGE**, Tabela 5938 (PIB dos Municípios) | valor adicionado bruto de cada município, em **mil reais**, a preços correntes, em 2021 | `get_sidra()`, do pacote `sidrar` |
| **Malha municipal do IBGE**, 2021 | o desenho de cada município | `read_municipality()`, do pacote `geobr` |

As variáveis da Tabela 5938 usadas nos exemplos:

| Código | Variável                                        | Entra no cálculo como... |
|--------|-------------------------------------------------|--------------------------|
| 498    | Valor adicionado bruto total                    | total do município       |
| 513    | Valor adicionado bruto da agropecuária          | **agropecuária**         |
| 517    | Valor adicionado bruto da indústria             | **indústria**            |
| 525    | Valor adicionado bruto da administração pública | parte dos **serviços**   |
| 6575   | Valor adicionado bruto dos demais serviços      | parte dos **serviços**   |

**Serviços = 525 + 6575.** O SIDRA separa a administração pública (que inclui a
educação e a saúde públicas) dos demais serviços. Quem usa só o 6575 como
"serviços" deixa de fora uma parte grande da economia municipal: no Maranhão,
a administração pública responde, na mediana dos municípios, por 48% do VA.

### A unidade de observação em cada etapa

Esta é a parte em que um erro silencioso é mais provável. Em cada passo, a base
muda de nível, e os exemplos conferem isso no código:

| Etapa                              | Unidade de observação      | Linhas (Maranhão) | Como conferir                         |
|------------------------------------|----------------------------|-------------------|---------------------------------------|
| `get_sidra()` (`va_sidra`)         | município × variável       | 1.085 (217 × 5)   | `nrow(va_sidra)`                      |
| `pivot_wider()` (`va_municipios`)  | município                  | 217               | `anyDuplicated(code_muni)` igual a 0  |
| `left_join()` com a malha (`mapa_va`) | município               | 217               | `nrow()`, `anti_join()`, valores ausentes |
| `pivot_longer()` (mapas por setor) | município × setor          | 651 (217 × 3)     | `nrow(...) == 3 * nrow(mapa_va)`      |
| `summarise()` (post 1 do blog)     | estado                     | 1                 | uma linha                             |

Outras conferências que aparecem nos exemplos:

- **Chave:** o código do município no IBGE (`code_muni`), com 7 dígitos. Nunca
  juntamos pelo **nome** do município (no SIDRA vem "Caxias - MA"; no geobr,
  "Caxias").
- **Tipo da chave:** no geobr o código vem como **número**; no SIDRA, como
  **texto**. O `left_join()` não junta os dois, então passamos para texto com
  `as.character()`.
- **Valores ausentes:** `sum(is.na(...))` deve ser 0. Se algum município tivesse
  `NA`, ele ficaria cinza no mapa e isso precisaria ser explicado, não
  preenchido com zero.
- **A soma fecha?** agropecuária + indústria + serviços deve dar o VA total. A
  diferença máxima é de 1 ou 2 mil reais, que é arredondamento da própria fonte.
- **Ano fixo:** `period = "2021"` e `year = 2021` no geobr. Com `"last"`, o
  resultado mudaria a cada divulgação do IBGE.

### Por que cada página baixa os dados de novo?

**Cada `.qmd` é uma sessão do R independente.** Uma página do site não enxerga os
objetos criados em outra. Por isso as páginas que usam os dados repetem o bloco
de download e preparo (no site, ele aparece à mostra só na página `dados.qmd`;
nas demais, fica oculto por causa do `echo: false`).

Isso é simples de entender, mas tem custo: mais tempo de renderização e
dependência da internet. Os painéis LS e VA resolvem isso de outro jeito: um
script `.R` separado baixa os dados **uma vez** e os salva em um arquivo, e o
`.qmd` só lê esse arquivo. Vale a pena usar essa organização quando o site
crescer, ou quando o SIDRA estiver lento.

---

## 6. Exemplo 1 — Página única (`01_pagina_unica/`)

É a estrutura dos painéis LS e VA: **O que é? → Como foi feito? → Painel**.

**Arquivo:** [`pagina_unica.qmd`](01_pagina_unica/pagina_unica.qmd).

| Trecho do arquivo                         | O que faz                                                       |
|-------------------------------------------|-----------------------------------------------------------------|
| `format: html: theme: cosmo`              | escolhe a aparência da página                                   |
| `toc: true`                               | cria o índice "Nesta página" a partir dos títulos `##`          |
| `code-fold: true`                         | esconde o código em uma caixa "Ver o código"                    |
| `embed-resources: true`                   | gera **um único arquivo** `.html` (fácil de enviar por e-mail)  |
| `::: {.callout-note}`                     | caixa colorida de aviso                                         |
| bloco `pacotes-e-estado`                  | carrega os pacotes e define `uf_codigo` e `uf_sigla`            |
| blocos `download-sidra` e `preparo-va`    | baixam a Tabela 5938 e calculam as participações               |
| bloco `conferencia-va`                    | confere linhas, chave, valores ausentes e a soma dos setores    |
| blocos `juncao-mapa`                      | junta a malha do geobr aos dados e confere a junção             |
| `` `r nome_uf` `` no texto                | o nome do estado vem do R, não é digitado                       |
| `#\| label: fig-setor-predominante` + `@fig-setor-predominante` | numera a figura e cria o link "Figura 1" no texto |
| `case_when()`                             | descobre o setor de maior participação em cada município        |
| `pivot_longer()` + `facet_wrap(~ setor)`  | desenha os três mapas lado a lado, no lugar do menu             |
| `knitr::kable()`                          | transforma um data frame em tabela                              |

**Para analisar outro estado**, troque `uf_codigo` (código do IBGE: 21 =
Maranhão, 22 = Piauí, 35 = São Paulo) e `uf_sigla` no bloco `pacotes-e-estado`
e renderize de novo. O nome do estado nos títulos muda sozinho. Confira sempre a
tabela de conferências: se o código e a sigla não forem do mesmo estado, a
junção deixa municípios sem dados.

---

## 7. Exemplo 2 — Site (`02_site/`)

Um site é um conjunto de páginas `.qmd` ligadas por um menu. O que **transforma
a pasta em site** é o arquivo [`_quarto.yml`](02_site/_quarto.yml):

```yaml
project:
  type: website          # <- isto faz do conjunto de .qmd um site
website:
  navbar:
    left:
      - href: index.qmd  # arquivo da página
        text: "Início"   # texto do menu
```

| Arquivo        | Página        | O que ensina                                                       |
|----------------|---------------|--------------------------------------------------------------------|
| `_quarto.yml`  | (configuração) | menu (`navbar`), rodapé, tema, idioma e opções do código para o site todo |
| `index.qmd`    | Início        | página só de texto, com links entre páginas (`[Dados](dados.qmd)`) |
| `dados.qmd`    | Dados         | `get_sidra()`, tabela escrita em Markdown, `pivot_wider()`, conferências, código dobrável |
| `graficos.qmd` | Gráficos      | barras empilhadas (`geom_col(position = "fill")`), histograma, código oculto e um bloco com `#\| echo: true` |
| `mapas.qmd`    | Mapas         | `read_municipality()`, `left_join()`, `stopifnot()`, `geom_sf()`, `facet_wrap()` |
| `sobre.qmd`    | Sobre         | página de texto simples                                            |

Pontos para observar:

- **`stopifnot()` em `mapas.qmd`:** uma conferência *silenciosa*. Se a junção
  deixar algum município sem dado, a página nem é gerada (em vez de sair um mapa
  com buracos).
- **`facet_wrap(~ setor)` faz o papel do menu:** em vez de o leitor escolher um
  setor, mostramos um mapa por setor.
- **Mesma escala de cores nos três mapas (0% a 100%)**, para que as cores
  possam ser comparadas entre os setores.

---

## 8. Exemplo 3 — Blog (`03_blog/`)

Um blog é um site com duas ideias a mais: **cada post é um arquivo** dentro de
`posts/`, e a página inicial tem uma **listagem** que monta sozinha a lista de
posts.

A listagem está no cabeçalho de [`index.qmd`](03_blog/index.qmd):

```yaml
listing:
  contents: posts       # procura os posts nesta pasta
  sort: "date desc"     # mais recente primeiro
  categories: true      # mostra as categorias ao lado
```

Para cada post, o Quarto lê o cabeçalho e usa `title`, `date`, `description` e
`categories` para montar a lista. Veja o cabeçalho de um post:

```yaml
---
title: "O que é valor adicionado?"
description: "O conceito, os dados da Tabela 5938 do SIDRA e uma tabela com o valor adicionado do Maranhão por setor."
date: "2026-11-10"
categories: [conceitos, tabelas]
---
```

| Arquivo                                   | O que ensina                                                  |
|-------------------------------------------|---------------------------------------------------------------|
| `_quarto.yml`                             | blog como `type: website`, menu à direita                     |
| `index.qmd`                               | a `listing`, que cria a lista de posts                        |
| `posts/_metadata.yml`                     | opções **comuns a todos os posts** (autor, código dobrável), para não repetir o cabeçalho |
| `posts/01-o-que-e-valor-adicionado/`      | conceito, download do SIDRA, agregação de município para estado, tabela |
| `posts/02-composicao-dos-maiores-municipios/` | `pivot_longer()`, barras empilhadas e histograma com `ggplot2` |
| `posts/03-mapa-do-setor-predominante/`    | malha do `geobr`, o problema do tipo da chave, `left_join()` e mapa |

**Para publicar um novo post:** crie uma pasta em `posts/` (por exemplo,
`04-meu-post/`), coloque nela um `index.qmd` com título, data, descrição e
categorias, e renderize de novo. Não é preciso mexer na página inicial.

---

## 9. Comparando os três

| Pergunta                                      | Página única     | Site                  | Blog                      |
|-----------------------------------------------|------------------|-----------------------|---------------------------|
| Quantos arquivos `.qmd`?                      | 1                | 5 (uma por página)    | 1 por post + 2 fixos      |
| Precisa de `_quarto.yml`?                     | não              | sim                   | sim                       |
| Como o leitor navega?                         | índice na lateral | menu no topo         | lista de posts + categorias |
| Resultado da renderização                     | 1 arquivo `.html` | pasta `_site/`       | pasta `_site/`            |
| Bom para...                                   | um painel ou relatório curto | um projeto com várias partes | análises curtas, publicadas aos poucos |

---

## 10. Opções mais usadas (colinha)

| Opção                        | Onde                         | Efeito                                               |
|------------------------------|------------------------------|------------------------------------------------------|
| `echo: false`                | cabeçalho, `_quarto.yml` ou bloco | esconde o código e mostra só o resultado        |
| `warning: false` / `message: false` | idem                  | esconde avisos e mensagens do R                      |
| `code-fold: true`            | `format: html:`              | código dentro de caixa dobrável                      |
| `toc: true`                  | `format: html:`              | índice de títulos                                    |
| `theme: cosmo`               | `format: html:`              | tema visual (teste `flatly`, `journal`, `litera`...) |
| `embed-resources: true`      | `format: html:`              | um único `.html`, sem pastas auxiliares              |
| `lang: pt`                   | cabeçalho ou `_quarto.yml`   | textos automáticos em português ("Figura", "Nesta página") |
| `#\| label: fig-nome`        | bloco                        | nome da figura; `fig-` permite citar com `@fig-nome` |
| `#\| fig-cap: "..."`         | bloco                        | legenda da figura                                    |
| `#\| fig-alt: "..."`         | bloco                        | texto alternativo (para leitores de tela)            |
| `#\| fig-height: 7`          | bloco                        | altura da figura, em polegadas (também `fig-width`)  |

---

## 11. Publicação (opcional)

Como não há elementos dinâmicos, o resultado é só um conjunto de arquivos
HTML. **Os dados já estão dentro das páginas**: quem abre o site não precisa de
R, do SIDRA nem de internet para ver os mapas e gráficos (a internet só é
necessária na hora de **gerar** o site).

- **Página única:** o `pagina_unica.html` é autossuficiente. Dá para anexar a
  um e-mail ou abrir direto no navegador.
- **Site e blog:** publique o conteúdo da pasta `_site/` em qualquer hospedagem
  de páginas estáticas. O Quarto tem atalhos, como `quarto publish quarto-pub`
  e `quarto publish gh-pages` (GitHub Pages). Veja
  [quarto.org/docs/publishing](https://quarto.org/docs/publishing/).
- **GitHub Pages (`quarto publish gh-pages`):** rode o comando **dentro da pasta
  do projeto** (por exemplo, `02_site`), em um repositório Git ligado ao GitHub.
  O Quarto renderiza no seu computador, grava o resultado em um ramo chamado
  `gh-pages` e o envia ao GitHub; o endereço fica
  `https://usuario.github.io/nome-do-repositorio/`. Pontos de atenção:
  1. é preciso ter permissão de **escrita** no repositório. Quem clonou o
     repositório do curso no Posit Cloud pode *puxar* (`pull`), mas não pode
     *enviar* (`push`) para ele: precisa de um repositório **próprio** e de
     autenticação no GitHub;
  2. um repositório tem **um** ramo `gh-pages`, ou seja, um site. Para publicar
     o site e o blog ao mesmo tempo, use repositórios diferentes (publicar um
     segundo projeto no mesmo repositório tende a substituir o primeiro);
  3. como a renderização acontece na sua máquina, os pacotes (`sidrar`, `geobr`,
     `sf`) e a internet só são necessários aí, e não no GitHub.
- **Posit Connect Cloud**, onde estão os painéis LS e VA, também aceita
  documentos Quarto estáticos. Siga a documentação da plataforma.

Os painéis LS e VA **precisam** de um servidor com R porque usam Shiny. Estes
exemplos não precisam.

---

## 12. Erros comuns

| Sintoma                                                     | Causa provável                                               | Como resolver                                           |
|-------------------------------------------------------------|--------------------------------------------------------------|---------------------------------------------------------|
| Erro de conexão ou de download ao renderizar                | sem internet, ou SIDRA/geobr fora do ar                      | confira a conexão e tente de novo mais tarde            |
| O download da malha demora muito ou dá `timeout`            | arquivo grande e conexão lenta                               | mantenha `options(timeout = 600)` antes de `read_municipality()` |
| `there is no package called 'sidrar'` (ou `geobr`, `sf`, `rmarkdown`, `knitr`) | pacote não instalado                       | `install.packages("nome_do_pacote")`                    |
| `object 'nome_uf' not found` (ou outro objeto)              | o objeto é usado antes do bloco que o cria                   | mova o bloco para cima: o Quarto roda de cima para baixo |
| `Can't join x$code_muni with y$code_muni because of incompatible types` | código como número em uma base e texto na outra | `mutate(code_muni = as.character(code_muni))` na base que estiver como número |
| `sem_dado_sidra` diferente de 0, ou mapa com municípios cinza | `uf_codigo` e `uf_sigla` de estados diferentes, ou valor ausente no SIDRA | confira o par código/sigla e `sum(is.na(...))` |
| O YAML dá erro de leitura                                   | Tab em vez de espaços, ou recuo errado                       | use espaços e alinhe cada nível                         |
| Aparece `?@fig-nome` no texto, em vez de "Figura 1"         | o `label` do bloco não começa com `fig-`, ou falta `fig-cap`  | `#\| label: fig-nome` e `#\| fig-cap: "..."`            |
| O site renderiza, mas a página nova não aparece no menu     | falta incluí-la em `navbar` no `_quarto.yml`                  | acrescente um item `- href: ...  text: ...`             |
| Mudei o código e a página não mudou                         | a página foi aberta sem renderizar de novo                   | rode `quarto render` de novo                            |

---

## 13. Exercícios

Faça nesta ordem. Renderize depois de cada mudança.

1. **Página única.** Em `pagina_unica.qmd`, mude o `theme` para `flatly`, troque
   o autor e coloque `code-fold: false`. Renderize e compare.
2. **Página única.** Troque `uf_codigo` e `uf_sigla` para outro estado e
   renderize. Olhe a tabela de conferências: os números fazem sentido para o novo
   estado? O que mudou no mapa de setor predominante?
3. **Página única.** Acrescente uma seção `## Conclusões` com duas frases. Use
   **código em linha** (`` `r ...` ``) para que o município de maior VA total seja
   escrito pelo R, e não digitado por você.
4. **Site.** Crie uma página `servicos.qmd` que separe os serviços em
   **administração pública** (`va_adm_publica`) e **demais serviços**
   (variável 6575 do SIDRA), e coloque-a no menu editando o `_quarto.yml`.
   Dica: copie o bloco de download da página `dados.qmd` e guarde também a
   variável `6575`.
5. **Blog.** Crie um quarto post copiando a pasta de um post existente. Mude
   título, data, descrição e categoria, e faça um mapa da participação da
   **indústria** (e não do setor predominante).
6. **Desafio.** Os três exemplos repetem o download dos dados em cada página.
   Pensando em como os painéis LS e VA fazem, que mudança reduziria o tempo de
   renderização do site? O que você precisaria criar, e o que mudaria nos `.qmd`?
7. **Leitura.** Sem rodar nada, responda: em qual arquivo é definido o menu do
   site? E a ordem dos posts do blog? E o idioma?

Para enviar sua resolução, use as instruções de compartilhamento do
[README principal](../README.md), nomeando o projeto
`SeuNome_SeuSobrenome - Tutorial 08`.

---

## 14. Antes de publicar: lista de conferência

- [ ] Cada fonte de dados está citada (tabela do SIDRA, ano e unidade de medida).
- [ ] O período está **fixo** (por exemplo, `period = "2021"`), não `"last"`.
- [ ] A unidade de observação e a chave estão descritas, e a chave foi conferida
      (`anyDuplicated()`).
- [ ] Toda junção foi conferida (`nrow()`, valores ausentes e `anti_join()`).
- [ ] Toda mudança de nível da base (município × variável → município → estado)
      está explicada no texto ou no código.
- [ ] Toda figura tem `fig-cap` e `fig-alt`.
- [ ] A página foi renderizada **depois da última mudança** no código.
- [ ] Nenhum caminho absoluto (`C:/Users/...`) ficou no código.
