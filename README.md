# Calculadora de Funções — Pitágoras, Bhaskara, Distância e Juros

Projeto escrito em **linguagem C** (exercício da disciplina AP2-PC).

## O que o programa faz
Calculadora em menu com quatro operações: teorema de Pitágoras (com sub-menu para
descobrir hipotenusa ou cateto), fórmula de Bhaskara, distância entre pontos no plano
(2D) e no espaço (3D) e cálculo de juros compostos. Cada operação oferece "calcular
novamente" ou voltar ao menu.

## Menu principal
1. Teorema de Pitágoras
2. Fórmula de Bhaskara
3. Distância entre dois pontos no plano e espaço
4. Cálculo de juros compostos
5. Sair do programa

## Como compilar e rodar
```bash
gcc -o calculadora calculadora_funcoes_versao_estendida.c -lm -llocale
./calculadora
```

## Observações
- Compila sem erros; usa `setlocale(LC_ALL, "Portuguese")` para acentuação.
- A versão é toda escrita dentro de `main()` com laços `do/while`.
