---
tags:
  - estatística
  - matemática
  - incompleto
---
## Definição

A distribuição normal gaussiana é uma [[Variáveis Aleatórias Contínuas|distribuição de probabilidade contínua]] definida em torno de uma média e um desvio padrão, de forma geral, dizemos que $\large X$ é uma variável aleatória normalmente distribuída com parâmetros $\large \mu$ (média) e $\large \sigma^2$ (desvio padrão) se a distribuição de densidade de $\large X$ é dada por
$$\LARGE
f(x):= \frac{1}{\sigma \sqrt{2\pi}} e ^{-(x-\mu)^2/2\sigma ^2}
$$
### Distribuição Normal Padrão
A distribuição normal padrão é a [[Variáveis Aleatórias Contínuas#Variável Normal Gaussiana|distribuição normal]] cujo $\micro = 0$ e $\sigma = 1$.
$$\large f(x) = \frac{1}{\sqrt{2\pi}}e^{-{x^2}/2}$$
$$
\begin{align}
E(X) = 0 &&
\text{Var}(X) = 1 &&
\sigma(X) = 1 &&
F(x) = \Phi(x)
\end{align}
$$
#### Função distribuição acumulada padrão
A função distribuição acumulada padrão é a [[Variáveis Aleatórias Contínuas#Função de distribuição acumulada|função de distribuição acumulada]] da distribuição normal padrão, ela se dá pela integral $$\large\Phi(x) = \frac{1}{\sqrt{2\pi}}\int_{-\infty}^x{e^{-{t^2}/2} dt}$$