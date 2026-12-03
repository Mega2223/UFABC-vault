---
tags:
  - computação
  - matemática
  - incompleto
---
## Definição

Um número de ponto flutuante, ou uma _float_, é uma representação binária de algum número não-inteiro, tipicamente as floats são especificadas sob o IEEE 754-1985, que estabelece um padrão de precisão simples e outro de precisão dupla. De forma geral um número é representado como
$$\Large x = (-1)^s (1+m) 2^{E-\text{bias}}$$
Onde
- $\large s$ é o sinal do número, $\large (-1)$ caso negativo.
- $\large m$ é a mantissa do número.
- $\large E$ é o expoente do número
- $\large \text{bias}$ é o viés do expoente para o sistema numérico, em precisão simples esse número é $\large 127$, em precisão dupla é $\large 1023$.

Estes campos são armazenados sequencialmente de forma binária, geralmente na ordem
$$\large \langle s,E,m \rangle$$
O expoente é um inteiro não-negativo armazenado na forma sem sinal, os expoentes $\large 000 \dots 0$ e $\large 111 \dots 1$ são armazenados para os valores especiais do sistema de floats. Para precisão simples, o expoente tem $\large 8$ bits, para precisão dupla, tem $\large 11$.

A mantissa expressa o número 'normalizado', de forma geral representa uma normalização para a notação científica em binário, o número normalizado é da forma
$$
\begin{gather}
n = 1.m \\
\large 1 \le n \lt 2
\end{gather}$$
O $\large (1.)$ é implícito, logo a mantissa só armazena o $\large m$, que é um número inteiro sem sinal, 23 bits para precisão simples, 52 no caso da precisão dupla.
### Infinity e NaN
// TODO
## Aritmética de Floats
// TODO