# Soma de dois numeros

## Enunciado

Peca ao utilizador dois numeros inteiros e escreva o resultado da soma.

## Formato de entrada e saida

A ultima linha do output deve ser exatamente: `Soma: <resultado>`

## Notas de implementacao

- Le-se cada valor com um scanf("%d", &variavel) proprio.
- Imprimir a linha "Soma: %d\n" com o resultado.

## Avaliacao

Este exercicio e corrigido automaticamente a cada `push` para `main` (ver
separador **Actions** e depois **Releases** do repositorio para o resultado
detalhado). A pontuacao e composta por:

- **compiles** (10 pts) - o programa tem de compilar sem erros com `gcc main.c -o main -lm -Wall`.
- 4 casos de teste (10 pts cada) - o valor apresentado na saida tem de corresponder ao resultado esperado.

Se o compilador assinalar um aviso de formato (-Wformat), isso aparece
explicado na pagina de resultados - normalmente quer dizer que falta um `&`
antes de uma variavel no `scanf`, ou que o especificador (`%d`/`%f`) nao
corresponde ao tipo da variavel.

Podes submeter tantas vezes quantas quiseres antes do prazo; cada `push` gera
uma nova avaliacao.
