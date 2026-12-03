# Unidade 7 — Portfólio de TI (duas implementações)

Portfólio pessoal de Alexandre Pivetta Xavier, feito de duas formas, com o mesmo perfil e os mesmos seis projetos:

- `Portfolio_TI_Bootstrap_Vue.html`: Bootstrap + Vue (precisa de internet para carregar as bibliotecas).
- `Portfolio_TI_HTML_CSS_JS.html`: HTML5 + CSS + JavaScript nativos (funciona também offline).

Em ambas é possível buscar por palavra-chave, escolher uma categoria, ver a contagem de resultados e limpar os filtros.

## Como executar

Baixe a pasta e abra o arquivo `.html` desejado no navegador.

## Testes

Executados no Google Chrome, nas duas versões, com o mesmo resultado.

| Ação | Resultado esperado | Resultado observado |
|---|---|---|
| Abrir a página | 6 projetos. | 6 projetos. |
| Buscar Python | 4 projetos. | 4 projetos (Painel de evasão, Organizador de acervo, Análise de atendimentos e Relatório semanal). |
| Buscar evasao e selecionar Dados | 1 projeto, Painel de evasão. | 1 projeto, Painel de evasão. |
| Buscar Python e selecionar Web | Nenhum projeto. | Nenhum projeto encontrado. |
| Clicar em Limpar filtros | Busca vazia, categoria Todas e 6 projetos. | Busca vazia, categoria Todas e 6 projetos. |

## Responsividade

Nas duas versões: 1 coluna abaixo de 768 px, 2 colunas a partir de 768 px e 3 a partir de 992 px.

| Largura | Colunas (Bootstrap + Vue) | Colunas (HTML + CSS + JS) |
|---|---|---|
| 360 px | 1 | 1 |
| 800 px | 2 | 2 |
| 1.024 px | 3 | 3 |

## Fechamento individual

**1. Qual trecho organiza três cartões por linha em telas largas?**

- Bootstrap + Vue: a classe `row-cols-lg-3` do contêiner `<div id="lista" class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-3">`.
- Nativo: a regra `@media (min-width: 992px) { .grid { grid-template-columns: repeat(3, minmax(0, 1fr)); } }`.

**2. Se o usuário mudar de categoria, o que provoca a atualização em cada versão?**

- Vue: o `v-model="categoria"` guarda a escolha no **estado**. A propriedade computada `projetosVisiveis` é recalculada com esse novo estado e o Vue atualiza o **DOM** sozinho com os cartões filtrados.
- Nativo: o **evento** `change` do `<select>` chama `atualizarProjetos()`, que percorre os cartões e altera diretamente a propriedade `hidden` de cada um no **DOM**, além do texto da contagem.
