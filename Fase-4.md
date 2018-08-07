# Fase 4 (08/08)
Esta fase final consiste no carregamento de arquivo de pelo menos mais 2 objetos, totalizando o mínimo de 5 objetos; dois movimentos distintos na cena; a utilização de pelo menos uma curva de bézier, textura em algum modelo obj e em algum objeto simples, shader próprio com cálculo de iluminação phong; duas posições distintas de câmeras; permitir interação com o usuário e algum objeto articulado.

## O que foi utilizado?
* Javascript para utilizar o WebGL, mais especificamente a biblioteca three.js;
* Utilização da biblioteca OBJLoader para facilitar o carregamento do objeto;
* Objeto 3D obtido a partir de um arquivo .obj;
* FBXLoader;
* Instance.

## Descrição

Nesta fase foram utilizados os objetos: Uranito, Moon, Asteroid, Farmer, Potato, Cactus, moonwalk(astronauta) e Sun.  Vale ressaltar que, assim como na última fase, os objetos Asteroid e o Sun estão com shader explícitos, porém nesta fase também o objeto Planet e o Sun são esferas definidas pelo algoritmo (linhas 377 até 384) que recebem shader explícito. Para colocar suas texturas, foi modificado para que o atributo 'gl_FragColor' seja uma textura. Para isso, a textura criada e configurada é passada para o fragment shader por meio de variáveis uniformes (uniforms). O mapeamento da textura destes objetos é feito a partir dos vértices, e essa ligação é feita pelo 'vUv'.

Diferente da fase anterior, nesta o usuário pode optar por quatro câmeras, sendo estas acessíveis pelas teclas '1', '2', '3' e '4'. As câmeras 1 e 2, que são a padrão e a visão de trás do Uranito, respectivamente, e estas permitem o movimento da câmera com o mouse. A câmera 3 é a visão da Lua que fica rotacionando o Uranito. A câmera 4 é a visão de trás do astronauta, e somente quando nesta câmera é possível para o usuário controlar o astronauta usando a tecla 'W', quando isso acontece a câmera o acompanha. O usuário ainda tem a opção de aplicar ou tirar o zoom(taxa de 5 pixeis) em algumas câmeras através das teclas '-' (tira zoom) e '+' (aplica zoom), porém estas opções(linhas 281 até 303) são apenas disponíveis na câmera do astronauta(4), uranito(1) e a câmera atrás do Uranito(2). Ao inicio da cena a câmera utilizada é a do Uranito e o astronauta estará andando no outro planeta. Quanto a iluminação existem duas no cenário que afetam todos os objetos, uma ambiente e uma fixa no objeto Sun. Já a tonalização phong foi escolhido aplicá-la no objeto Uranito.

A parte responsável pela execução dessas tarefas descritas acima é o KEYMANAGER(linha 574), este monitora  e executa os comandos para cada caso especificado onde uma das teclas é pressionadas. Por exemplo, com o pressionar das teclas de 1 a 4, é acionado a função de gerenciamento de câmeras(changecam). Quando a tecla 'W' é acionada, a função 'moveastronaut'(linhas 306 até 331) é chamada, nesta função primeiro é verificado se no momento esta ou não na câmera do astronauta, caso de fato esteja na 'astrocam', a função realiza uma translação no eixo x e começa a mover o astronauta nos eixos y e z. Para conseguir manter o astronauta em pé em relação ao planeta durante sua caminhada é utilizado uma variável 'angle', que foi criada para incrementar numa taxa de 0.003 a inclinação do movimento do astronauta. O mesmo é aplicado à câmera que o segue.

Para realizar a animação do astronauta, é utilizado as animações que vieram junto ao objeto e o tratamento destas é realizado no código. Existem duas animações disponíveis, uma seria o 'idle' do astronauta, onde ele fica parado e acenando, a outra seria a 'walk' que faz com que ele realize o movimento de caminhada. O comando action.play executa uma dessas animações. Para solucionar o ciclo da animação 'walk' foi criado a variável 'clock' onde esta determina em que instante da animação ele se encontra, desta forma é possível manter o ciclo da caminhada simples e conseguir faze-lo reiniciar a animação em qualquer momento.

