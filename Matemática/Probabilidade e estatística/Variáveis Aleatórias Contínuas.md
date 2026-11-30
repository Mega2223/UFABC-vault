---
tags:
  - estatística
  - cálculo
  - matemática
authors: Júlio César
---
## Definição

Em certos casos, estamos estudando probabilidades em espaços contínuos, onde a distribuição se dá em uma função ponderada de $x$ e $P(x)$, para esses casos, cada valor $x$ tem probabilidade 0, então só se pode calcular intervalos de probabilidade por meio da [[Integral]]:

$$\Large P(a<x<b) = \int_a^bf(x)dx$$

É necessário que:
-  $f(x)\ge0 \ \ \forall x \in \mathbb{R}$ [[Probabilidade#Propriedades|(não negatividade)]]
- $\int_{-\infty}^{\infty }f(x)dx = 1$ [[Probabilidade#Propriedades|(normalização)]]

Como resultado dessa função, a probabilidade em um único ponto $p \in \mathbb{R}$ é $\int_p^pf(x) dx = 0$, logo qualquer único valor têm probabilidade 0 e somente intervalos com algum comprimento têm probabilidades positivas.
## Valor Esperado e Variância

Seja $\large X$ uma variável aleatória [[Limite#Continuidade|contínua]]:

$$\large E(X) =\int_{-\infty}^\infty x\ f(x)\ dx$$

$$\large \text{Var}(X)=E(X^2) - [E(X)]^2$$

$$\large\sigma(X) = \sqrt{\text{Var}(X)}$$

### Função de distribuição acumulada
É o valor da área da curva até o ponto analisado, no intervalo $\large [-\infty,a)$:
$$\large F(a) = P(X\le a) = \int_{-\infty}^a f(x)\ dx$$
## Distribuições contínuas

São distribuições contínuas:
- A [[Distribuição Uniforme]]
- A [[Distribuição Exponencial]]
- A [[Distribuição Normal Gaussiana]]
