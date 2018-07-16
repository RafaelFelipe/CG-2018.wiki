# Fase 2 (09/05)

Nesta fase foi adicionado um novo objeto ao cenário que, assim como no primeiro objeto, sofre alterações em suas dimensões e na sua posição, porém estas foram realizadas a partir de matrizes criadas na CPU, que então são enviadas para a GPU junto com os shaders. As transformações que o grupo realizou no segundo objeto foram de translação e escala, a translação foi para levar o objeto mais à esquerda e um pouco para cima da tela e a escala para aumentar o objeto em 50 em todas as dimensões

## O que foi utilizado?
* Javascript para utilizar o WebGL, mais especificamente a biblioteca three.js;
* Utilização da biblioteca OBJLoader para facilitar o carregamento do objeto;
* Objeto 3D obtido a partir de um arquivo .obj.

## Descrição

Não muito diferente da primeira fase, nesta foram utilizados os mesmo passos descritos na fase anterior para a inserção de um novo objeto, porém desta vez este foi modificado em sua posição original e tamanho. Para isto foram implementadas matrizes de escalonamento e e translação que quando aplicadas ao novo objeto, alteram o resultado final de forma a satisfazer o desejado.