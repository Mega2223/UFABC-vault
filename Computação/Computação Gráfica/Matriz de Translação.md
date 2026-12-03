---
tags:
  - matemática
  - geometria-analitica
  - computação-gráfica
---
## Definição

Uma matriz de translação é uma [[matriz]] responsável por representar uma translação, que move pontos por uma unidade fixa. As propriedades da multiplicação matricial não permitem que uma translação seja feita (o caso mais notório sendo o vetor $\large \mathbf 0$, onde nenhum produto matricial o muda). Para realizar a translação, adicionamos um último componente dimensional no vetor, que é sempre $\large 1$:
$$\begin{gather}
\Large \textbf T(x,y,z) := \begin{bmatrix}
1&0&0&x \\
0&1&0&y \\
0&0&1&z \\
0&0&0&1 
\end{bmatrix}
\end{gather}$$
Dessa forma, seja $\large \mathbf p = (p_x,p_y,p_z,1)$ um ponto temos que
$$\large
\large \textbf T \large \textbf p =
\begin{bmatrix}
p_x + x\\
p_y + y \\
p_z + z \\
1
\end{bmatrix}$$
A matriz de translação é inversível, de forma geral $\large \large \textbf T(t)^{-1} = \textbf T(-t)$.