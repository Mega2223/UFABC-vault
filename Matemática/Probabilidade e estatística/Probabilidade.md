---
tags:
  - matemática
  - estatística
authors: Júlio César
---
## Definição

São os axiomas que referem às chances de determinados acontecimentos acontecerem sob determinadas circunstâncias incertas. Dizemos que, para algum evento, o [[conjunto]] $\large S$ é um espaço amostral de possíveis resultados. Um subconjunto $\large E \subseteq S$ é dito um evento, se o resultado da ocorrência for um membro de $\large E$, dizemos que $\large E$ aconteceu.

Sendo $\large S$ o conjunto [[Conjunto#Conjunto Universo e Conjunto Complementar|universo]] de resultados, temos que o complemento de $\large E$, dado por $\large E^c$, é dado por $\large \{a\ |\ a \in S, a \not \in E \}$. Todas as [[Conjunto#União e Intersecção|leis de DeMorgan sobre união e intersecção]] se aplicam normalmente.
## Função Probabilidade

A função probabilidade, dada por $\large P$ é a função que determina a probabilidade de um determinado evento ocorrer, onde $\large P(E)$ é a probabilidade de $\large E$ ocorrer.

De forma geral, para um determinado evento $\large E$, presumimos a execução das mesmas circunstâncias em um determinado número $\large n$ de vezes, dizemos que $\large n(E)$ foi o número de vezes em que $\large E$ aconteceu, a função probabilidade $\large P(E)$ é dada pela convergência de ocorrências de $\large E$ sobre $\large n$ quando $\large n$ tende ao infinito:
$$\large P(E) := \lim_{n \to \infty} \frac{n(E)}n$$

A função probabilidade obedece os axiomas:
- $\large 0 \le P(E) \le 1$
- $\large P(S) = 1$

Além disso para qualquer união de tipo $\large E_1 \cup E_2 \cup \dots \cup E_n$ de eventos que são **mutualmente exclusivos** ($\large E_i \cap E_j = \not O$), temos que
$$\large P \big(\bigcup_i E_i\big) = \sum_i P(E_i)$$
## Valor esperado

A função $E(x)$ é o valor esperado de um determinado $x$ aleatório, isso é, o valor médio ponderado de $x$ em um determinado espaço amostral. Esta função depende da natureza do espaço amostral (se é discreto ou contínuo).
## Espaço amostral

O espaço amostral/universo, normalmente denotado por $\Omega$, é o conjunto de todos os possíveis eventos.
$$\Large p(\Omega) = 1$$
## Axiomas

Não negatividade: $1 \geq P(E) \geq 0$

Aditividade: $P(A\cup B)$ = $P(A) + P(B) - P(A\cap B)$

Normalização: $P(\Omega) = 1$

## Teorema de Bayes

$$\large P(A | B) = \frac{P(B | A) P (A)}{P(B)}$$
($A$ e $B$ independentes)
## Regra de produto
$$\large P(B|A)=\frac{P(B\cap A)}{P(A)}$$
($A$ e $B$ independentes)
## Propriedades e definições

Sejam A e B eventos **independentes**:
$$P(\varnothing) = 0$$
$$P(E^C) = 1 - (P(E))$$
$$P(A\cap B) = P(A)P(B)$$
$$P(B|A) = P(B)\ \text{dado}\ A\ =\frac{P(B\cap A)}{P(A)}$$
$$P(A\cap B) = P(B|A)\ P(A)$$
