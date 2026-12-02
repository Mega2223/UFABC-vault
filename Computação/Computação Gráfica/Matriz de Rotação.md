---
tags:
  - matemática
  - computação
  - incompleto
---
## Definição

Uma matriz de rotação é uma matriz que representa uma rotação pela origem em termos matriciais, para qualquer ponto $\large \mathbf p$ em um espaço geométrico, temos que:
$$\large \textbf R\mathbf p$$
representa a rotação aplicada a $\large \mathbf p$, por exemplo, a matriz
$$\large \textbf R = \begin{bmatrix}
0 & 1 \\
-1 & 0
\end{bmatrix}$$
representa uma rotação de 90 graus no $\large \mathbb R^2$. Matrizes de rotação possuem sempre determinante 1, e são inversíveis, de forma geral, se $\large \text R$ é uma matriz de rotação, então temos que $\large \textbf R^{-1} = \textbf R^T$.

## Composição

Todo produto de matrizes de rotação é uma matriz de rotação. A matriz de rotação pode geralmente ser representada em termos de uma rotação sob cada eixo do espaço, as submatrizes são ditas rotações elementares:
$$\Large \textbf R =\textbf R_z \textbf R_y \textbf R_x$$
Não há ordem certa para as matrizes de rotação, mas a ordem da rotação não é irrelevante. Levando em conta as rotações entre eixos, podemos considerar que $\large \textbf R$ e suas rotações são matrizes paramétricas:
$$\large \textbf R(\theta_x,\theta_y,\theta_z) = \textbf R_z(\theta_z)\textbf R_y(\theta_y)\textbf R_x(\theta_x)$$
De forma geral
$$
\begin{align}
\Large \textbf R_x = \begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & \cos \theta & -\sin \theta & 0 \\
0 &\sin \theta & \cos \theta & 0  \\
0 & 0 & 0  & 1
\end{bmatrix} \\\\
\Large \textbf R_y = \begin{bmatrix}
\cos \theta & 0 &  \sin \theta & 0 \\
0 & 1 & 0 & 0\\
-\sin \theta &0  & \cos \theta & 0  \\
0 & 0 & 0  & 1
\end{bmatrix} \\
\\
\Large \textbf R_z = \begin{bmatrix}
\cos \theta & - \sin \theta  &0&0 \\
\sin \theta &\cos \theta & 0 & 0 \\
0 & 0 & 1 & 0  \\
0 & 0 & 0 & 1  
\end{bmatrix}
\end{align}$$
