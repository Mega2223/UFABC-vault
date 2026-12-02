---
tags:
  - incompleto
  - computação
---
## Definição

A matriz de visão converte coordenadas do mundo para coordenadas no espaço da câmera. A câmera é um objeto com uma localização e orientação de onde a cena é renderizada, de forma que é sua transformação é representada pela matriz
$$\large \textbf C = \textbf T\textbf R$$
Onde
- $\large\textbf T$ é sua [[matriz de translação]]
- $\large \textbf R$ é sua [[matriz de rotação]]

No caso, $\large\textbf C$ transforma objetos no espaço da câmera para o espaço do mundo, para realizar o processo oposto usamos a [[Matriz#Propriedades da Inversão|propriedade multiplicativa da inversão]] para chegar em
$$\large \textbf V =  \textbf C^{-1} = \textbf R^{-1}\textbf T^{-1}$$
Onde $\large \textbf R^{-1} = \textbf R^T$. Temos que para um determinado ponto $\large \mathbf p$ no espaço do mundo, temos que seu correspondente $\large \textbf p_\text{cam}$ se dá por:
$$\large \mathbf p_\text{cam} := \textbf V \mathbf p$$
Se $\large \mathbf p$ está no espaço do modelo, temos que 
$$\large \large \mathbf p_\text{cam} := \textbf V \textbf M \mathbf p$$
Onde $\large \textbf M$ é a [[matriz de modelo]] do vértice.

## Matriz LookAt
// TODO

