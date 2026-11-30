---
tags:
  - matemática
  - estatística
---
## Definição

É uma distribuição de probabilidade [[Variáveis Aleatórias Contínuas|contínua]] onde, dentro de um intervalo $\large [a,b]$, todos os pontos possuem o mesmo valor probabilidade, e fora do intervalo o valor probabilidade é $\large 0$.

A função é dada por
$$\Large {f(x) = \begin{cases} C & \ a \le x \le b\\0\ &\text{caso contrário} \end{cases}}$$

Onde $\large C = \frac{1}{b-a}$. Temos que
$$
\begin{align}
E(X) = \frac{a+b}{2}&&
\text{Var}(X) = \frac{(a-b)^2}{12} &&
\sigma(X) = \frac{b-a}{\sqrt{12}} &&
F(x) = \begin{cases} 0 &x<a \\ \frac{x-a}{b-a} & a\le x\le b\\ 1& x>b\end{cases}
\end{align}
$$
