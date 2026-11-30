---
tags:
  - matemática
  - estatística
authors: Júlio César
---
## Definição

São os axiomas que referem às chances de determinados acontecimentos acontecerem sob determinadas circunstâncias incertas. Dizemos que, para algum evento, o [[conjunto]] $\large S$ é um espaço amostral de possíveis resultados. Um subconjunto $\large A \subseteq S$ é dito um evento, se o resultado da ocorrência for um membro de $\large A$, dizemos que $\large A$ aconteceu.

Sendo $\large S$ o conjunto [[Conjunto#Conjunto Universo e Conjunto Complementar|universo]] de resultados, temos que o complemento de $\large A$, dado por $\large A^c$, é dado por $\large \{a\ |\ a \in S, a \not \in A \}$. Todas as [[Conjunto#União e Intersecção|leis de DeMorgan sobre união e intersecção]] se aplicam normalmente.

Se $\large A$ e $\large B$ são eventos, dizemos que $\large AB$ é o evento dado quando $\large A$ e $\large B$ acontecem, sendo a intersecção dos conjuntos, ou seja, $\large A\cap B$. Se $\large AB = \not O$, dizemos que os eventos são mutualmente exclusivos.
## Função Probabilidade

A função probabilidade, dada por $\large P$ é a função que determina a probabilidade de um determinado evento ocorrer, onde $\large P(A)$ é a probabilidade de $\large A$ ocorrer.

De forma geral, para um determinado evento $\large A$, presumimos a execução das mesmas circunstâncias em um determinado número $\large n$ de vezes, dizemos que $\large n(A)$ foi o número de vezes em que $\large A$ aconteceu, a função probabilidade $\large P(A)$ é dada pela convergência de ocorrências de $\large A$ sobre $\large n$ quando $\large n$ tende ao infinito:
$$\large P(A) := \lim_{n \to \infty} \frac{n(A)}n$$

A função probabilidade obedece os axiomas:
- $\large 0 \le P(A) \le 1$
- $\large P(S) = 1$

Logicamente, $\large P(A^c) = 1 - P(A)$. Além disso para qualquer união de tipo $\large A_1 \cup A_2 \cup \dots \cup A_n$ de eventos que são **mutualmente exclusivos** ($\large i \neq j \to A_i \cap A_j = \not O$), temos que
$$\large P \big(\bigcup_i A_i\big) = \sum_i P(A_i)$$
## Probabilidade Condicional e o Teorema de Bayes

Sejam $\large A, B$ dois eventos, dizemos que a probabilidade condicional de $\large A$ acontecer, tendo $\large B$ já acontecido, é dada por
$$\large P(A|B)$$
Isso é, a probabilidade de $\large A$ dado $\large B$. De forma geral, temos que
$$\large P(A|B) = \frac{P(A \cap B)}{P(B)}$$
O Teorema de Bayes nos diz que
$$\large P(A | B) = \frac{P(B|A)P(A)}{P(B)}$$
Se $\large P(A|B) = P(A)$, o conhecimento que $\large B$ aconteceu geralmente não influencia a probabilidade de $\large A$, dizemos que $\large A$ é independente de $\large B$. De forma geral, $\large A$ é independente de $\large B$ se 
$$\large P(AB) = P(A) P(B)$$