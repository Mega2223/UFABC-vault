---
tags:
  - matemática-discreta
  - matemática
  - estatística
aliases:
  - Arranjos
authors: Júlio César
---
## Definição

Uma variável aleatória pode ter um valor numérico, uma variável aleatória é dita discreta se o conjunto de valores que ela pode assumir é finito. De forma geral, definimos a Função de Massa de Probabilidade (FMP) $\large p$ para variáveis aleatórias discretas como a [[probabilidade]] desse valor ser o parâmetro da função, seja $\large X$ uma variável aleatória discreta, temos que a FMP se dá por:
$$\large p(a) = P(X=a)$$
Podemos considerar $\large \{x_1,x_2,\dots\}$ o conjunto de possíveis valores de $\large X$. Levando em conta que todos os possíveis resultados precisam ter soma $\large 1$, temos que

$$\Large \sum_{i} p(x_i) = 1$$
## Valor Esperado

Seja $\large X$ uma variável discreta aleatória com uma função de distribuição $\large p(x)$, o valor esperado de $\large X$ se dá por
$$\Large E[X] := \sum_{p(x) \gt 0} x \cdot p(x)$$
// TODO tudo praa baixo daqui é obsoleto
## Funções e axiomas
### Função de probabilidade / Média ponderada:

$$\large E(X) = \sum_i x_i\ p(x_i)$$
### Função de probabilidade acumulada:
$$\large F(a) = P(x\le a) = \sum_{x_i\le a} P(x_i)$$
### Variância
$$\large \text{Var}(X) = E(X^2) - (E(X))^2$$
### Desvio padrão
$$\large \sigma(X) = \sqrt{\text{Var}{(X)}}$$

## Distribuição de Poisson

Dado $n$ eventos em um intervalo fixo ou em uma taxa média constante, a probabilidade de que ocorram exatamente $k$ ocorrências é de
$$\large \frac{e^{-\lambda}\lambda^k}{k!}$$
Onde $\lambda \in \mathbb{R}$ é o número esperado de ocorrências num determinado intervalo de tempo, se o evento ocorre $n$ vezes a cada $t$, mas queremos saber quantos eventos ocorrem em $t_1$, $\lambda = \frac{t_1}{t}$. 

## Principio fundamental da contagem

$$\large Q = \prod_i q_i$$
Onde:
- $q_i$ é o modo distinto de cada ação
- $Q$ é o número de modos distintos

