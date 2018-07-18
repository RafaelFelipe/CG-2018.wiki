# Fase 3 (18/07)

A terceira fase consiste na visualização de pelo menos quatro objetos distintos; permitir que o usuário possa utilizar duas posições diferentes de câmeras; a implementação de uma curva na cena, sendo esta um movimento ou objeto; e o uso de um shader próprio incluindo o modelo de iluminação e tonalização phong.

## O que foi utilizado?
* Javascript para utilizar o WebGL, mais especificamente a biblioteca three.js;
* Utilização da biblioteca OBJLoader para facilitar o carregamento do objeto;
* Quatro objetos 3D obtido a partir de um arquivo .obj.

## Descrição

Nesta fase foram utilizados os objetos: Uranito, Sun, Moon, Asteroid, Farmer, Potato. Vale ressaltar que dentre estes, os objetos Asteroid e o Sun estão com shader explícitos. Para colocar suas texturas,  foi modificado para que o atributo 'gl_FragColor' seja uma textura. Para isso, a textura criada e configurada é passada para o fragment shader por meio de variáveis uniformes (uniforms). O mapeamento da textura  destes objetos é feito a partir dos vértices, e essa ligação é feita pelo 'vUv'.

O usuário pode optar por dois pontos de vista de câmeras, sendo estes acessíveis pelas teclas '1' e '2' do teclado, além de ter liberdade de movimento com o mouse. Quanto a iluminação existem duas no cenário que afetam todos os objetos, uma ambiente e uma fixa no objeto Sun. Já a tonalização phong foi escolhido aplicá-la no objeto Uranito.

Para criar o trajeto da órbita do objeto Moon o grupo tomou como ponto de referência a posição do objeto Uranito para a criação de duas curvas que juntas formam uma elipse em torno deste, já que este seria teoricamente o centro do objeto e por consequência da órbita também. Porém,  após marcar o primeiro ponto da curva da primeira curva com o mesmo 'y' deste, ficou claro que ele não era exatamente o ponto central do objeto Uranito, o que fez com que o grupo reajustasse o ponto para que então ficasse centralizado. Os pontos inicial e final da curva possuem o mesmo 'y' para que esta forme uma parábola, porém  os 'x' de ambos os pontos foram decididos de forma arbitrária, tendo como única condição que ambos os pontos tivessem a mesma distância de seu ponto central(centro do objeto Uranito), o que neste caso foi determinado uma distância de 130 unidades.

Para concluir a construção da primeira parábola os dois pontos de controle de curva foram alinhados com os pontos inicial e final, o primeiro ponto com o mesmo 'x' que o ponto inicial e o segundo ponto com o mesmo x' que o ponto final, além de usar o mesmo 'y' em todos os pontos afim de manter a parábola concisa. Afim de que a elipse ficasse a mais suave possível, a segunda curva foi foi espelhada na primeira, para isso os pontos iniciais e finais da segunda parábola são os mesmos da primeira, tendo como única diferença suas coordenadas em 'y'.



