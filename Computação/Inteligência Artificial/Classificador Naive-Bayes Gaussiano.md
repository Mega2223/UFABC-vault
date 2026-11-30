---
tags:
  - computação
  - algoritmo
  - incompleto
authors: Júlio César
---
## Definição

É um algoritmo de [[classificação]], de forma geral classificadores de tipo Naive-Bayes presumem que cada variável seja aleatoriamente distribuída, sem correlação umas com as outras, e faz pressuposições a partir do [[Axiomas da probabilidade#Teorema de Bayes|teorema de Bayes]], o classificador Naive-Bayes Gaussiano presume que cada classe é distribuída de acordo com uma [[Léxico de Distribuições de Probabilidade#Distribuição Normal|distribuição normal gaussiana]].
$$
\begin{gather}\LARGE
P(x | y) = \prod_{i=1}^d \frac 1 {\sigma_i \sqrt{2\pi}}e^{-\frac 1 2 \frac{(x_i - \mu_i)^2}{\sigma_i²}}
\end{gather}$$
Onde
- $\large x \in \mathbb R^d$ é a variável de entrada
- $\large \mu \in \mathbb R ^ d$ é a média de todas as entradas do conjunto de treinamento
- $\large \sigma \in \mathbb R^d$ é o desvio padrão entre as entradas de treinamento e a média

Para um problema multiclasse, a predição é a classe de maior probabilidade.