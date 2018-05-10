# Fase 1 (18/04)
A primeira fase consiste na visualização de um modelo mais complexo do que os apresentados em aula (maior número de vértices e faces) utilizando uma definição explícita dos dois shaders (Vertex Shader e Fragment Shader). Esse objeto pode ser obtido a partir de um arquivo, como o caso de arquivos .obj.

## O que foi utilizado?
* Javascript para utilizar o WebGL, mais especificamente a biblioteca three.js;
* Utilização da biblioteca OBJLoader para facilitar o carregamento do objeto;
* Objeto 3D obtido a partir de um arquivo .obj.

## Descrição
Esta primeira fase exigiu a criação de scripts para elaboração da cena em WebGL. Estes scripts estão inclusos no arquivo index.html, que possui uma estrutura html simples para exibição da cena.

Existem três scripts no arquivo citado: um para o vertex shader, um para o fragment shader e um para a cena como um todo. Como visto em aula, o vertex shader e o fragment shader definem valores para variáveis globais, que são gl_Position e gl_FragColor respectivamente. A biblioteca three.js traz certa facilitação a esse processo ao não exigir a definição explícita de alguns valores, obtendo-os automaticamente. Isso pode ser observado claramente no vertex shader, que utiliza matrizes definidas por esta biblioteca.

Ainda que os shaders estejam explicitamente declarados nesta fase, a three.js define estes valores implicitamente. Logo, para que os valores declarados sejam aplicados ao objeto, é necessário utilizar-se de um recurso chamado shader material. Pode-se observar seu uso no script de definição da cena.

Neste mesmo script, existem certas configurações não exigidas para este momento mas que foram necessárias para a realização desta fase, como configurações de câmera, iluminação e animação.