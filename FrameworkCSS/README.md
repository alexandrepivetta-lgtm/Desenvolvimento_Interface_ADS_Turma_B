# Unidade 6 — Calculadora de Média (HTML + Bootstrap + Vue)

Página que recebe duas notas (de 0 a 10) e mostra a média e a situação. A partir de 7,0 a situação é **Aprovado**; abaixo de 7,0, **Em recuperação**.

## Integrantes

- Alexandre Pivetta Xavier

## Como executar

1. Baixe ou clone o repositório.
2. Abra a pasta `FrameworkCSS` e dê dois cliques em `index.html` para abri-lo no navegador.
3. É preciso ter acesso à internet: o Bootstrap (jsDelivr) e o Vue (unpkg) são carregados por CDN.

## Testes

Executados no Google Chrome.

| Entrada ou ação | Resultado esperado | O que observamos |
|---|---|---|
| 8 e 6 | Média 7,0 · Aprovado | Média 7,0 · Aprovado |
| 6,5 e 7 | Média 6,75 · Em recuperação | Média 6,75 · Em recuperação |
| 0 e 10 | Média 5,0 · Em recuperação | Média 5,0 · Em recuperação |
| 11 e 8 | O navegador indica que 11 excede o limite. | O navegador bloqueou o envio e nenhuma média apareceu. |
| Primeiro campo vazio e 8 | O navegador solicita o preenchimento. | O navegador bloqueou o envio e nenhuma média apareceu. |
| Alterar uma nota depois de calcular | A mensagem anterior desaparece. | A mensagem "Média 7,0 · Aprovado" sumiu ao editar a nota 1. |
| Diminuir e ampliar a janela | Os campos passam de uma coluna para duas a partir de 768 px. | 360 px e 767 px: uma coluna. 768 px e 1024 px: duas colunas. |

Cálculo no papel: a média de 5 e 7 é (5 + 7) ÷ 2 = 6, então a mensagem esperada é "Média 6,0 · Em recuperação". Na página, 5 e 7 deram exatamente esse resultado.

## Responsividade

- Janela estreita (360 px): [captura-janela-estreita.png](captura-janela-estreita.png). Os campos **Nota 1** e **Nota 2** ocupam a linha inteira, um embaixo do outro.
- Janela larga (1024 px): [captura-janela-larga.png](captura-janela-larga.png). Os campos ficam lado a lado, cada um ocupando metade da largura.
- A mudança acontece a partir de 768 px, por causa das classes `col-12 col-md-6` do Bootstrap.

## Fechamento individual

**Qual classe do Bootstrap ajudou a organizar os campos?** `col-12 col-md-6`, dentro de um formulário com `row g-3`. `col-12` faz o campo ocupar a linha inteira em telas estreitas, e `col-md-6` faz ocupar metade a partir de 768 px.

**Qual instrução do Vue chamou o cálculo ao enviar o formulário?** `@submit.prevent="calcular"`. Ela chama o método `calcular` quando o formulário é enviado, e o `.prevent` impede que a página recarregue.
