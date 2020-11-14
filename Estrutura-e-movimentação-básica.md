Status: Concluído 

## **Chassis**

O modelo do chassis optei por um mais próximo possível da versão mais conhecida do [Turtlebot](https://www.turtlebot.com/), um chassis redondo,  com uma roda castor e duas rodas tracionadas. 

<a><img src="https://i.ibb.co/7jtNbqk/00000-IMG-00000-BURST20200212100519921-COVER.jpg" alt="00000-IMG-00000-BURST20200212100519921-COVER" border="0"></a>

Foi utilizado um MDF de 6mm para a estrutura,  a qual foi cortada a lazer.  O modelo 3D do carro foi inspirado em um modelo de um robô utilizado em um jogo denominado [Escape Robot](https://www.instructables.com/id/Escape-Robot-RC-Car-for-an-Escape-Game/),  lá vocês podem encontrar os arquivos 3D para donwload e ver a cerca do jogo.  No meu caso,  eu estava apenas interessado em uma parte  no modelo do chassis do robô.  Futuramente editarei o modelo 3D para adicionar alguns furos estratégicos e retirar outros desnecessários.  

## **Motores e eletrônica**
O motor que estão sendo utilizados neste projeto são motores DC 6V,  com encoder já acoplado em seu eixo.

<a><img src="https://i.ibb.co/Wsnv3jH/Captura-de-tela-de-2020-03-03-09-47-44.png" alt="Captura-de-tela-de-2020-03-03-09-47-44" border="0"></a>

O mais importante do encoder é saber a funcionalidade de cada fio e em onde eles serão ligados,  como podemos ver abaixo para o motor esquedo.

1. **Fio Vermelho** - Alimentação positiva do **motor**.
2. **Fio Preto**    - Alimentação negativa do **Encoder**
3. **Fio Amarelo**  - Sinal do encoder ( Ligado no pino digital 2 )
4. **Fio Verde**    - Sinal do encoder ( Ligado no pino digital 4)
5. **Fio Azul**     - Alimentação positiva do **Encoder** (3.3 - 5v)
6. **Fio Branco**   - Alimentação negativa do **motor**

Já para o motor direito,  só irá se alterar a ligação dos pinos digitais.  
1. **Fio Amarelo** - Sinal do encoder ( Ligado no pino digital 3)
2. **Fio Verde**   - Sinal do encoder ( Ligado no pino digital 8)

Além disso, estou utilizando uma ponte H do modelo L298N para fazer o controle dos motores,com ela é possível controlar até 2 motores DC ou 1 motor de passo. Podemos ver abaixo a ilustração da ponte H,  imagem a qual retirei no blob da [FilipeFlop](https://www.filipeflop.com/blog/motor-dc-arduino-ponte-h-l298n/), onde pode ser encontradas maiores informações sobre essa ponte H. 

<a><img src="https://uploads.filipeflop.com/2013/03/Ponte_H_L298n31.jpg" alt="Captura-de-tela-de-2020-03-03-10-11-04" border="0"></a>

Algumas informações importantes para se ter em mente. 
* O GND da fonte de alimentação externa deverá ser ligada na ponte H juntamente com o GND do Arduíno.  

A ligação de controle da ponte H será feito pelos pinos IN1 a IN4, que definem o sentido de giro do motor. Suas ligações no Arduino são feitas da seguinte maneira:
`#define pinEnableMotorA  5`

`#define pinEnableMotorB 6`

`#define pinSentido1MotorA 7`

`#define pinSentido2MotorA 9`

`#define pinSentido1MotorB 10`

`#define pinSentido2MotorB 11`

ficando da seguinte forma

<img src="https://s1.imghub.io/XHyof.png" alt="imagem 2020 11 14 154734" border="0">

## **Controladores**
Nesse projeto estou utilizando o Arduino Nano como micro-controlador e o Raspberry Pi 3 como micro-computador.  Eles estão comunicando entre si por meio de I2C, utilizando um sistema de mestre e escravo.  O Raspberry irá mandar instruções para o Arduino, como leitura de Encoder e acionamento de motores.  Para essa ligação I2c com o Arduino nano, estou utilizando a seguinte placa que eu desenvolvi.

<a><img src="https://i.ibb.co/vZtJHqs/Untitled-Diagram.png" alt="Untitled-Diagram" border="0"></a>

Para mais informações sobre a palca ou sobre a ligação I2C basta acessar o meu outro projeto [Christina](https://github.com/willcribeiro/Christina/wiki/Controle-usando-Raspberry) onde eu explico mais como é feito o I2C e como vou utilizar,  já que será exatamente igual para esse projeto. 

## **Funcionamento**
Com todas as peças eletrônicas montadas, basta apenas programar o robô para que ele se movimente.  O robô após montagem ficou da seguinte forma

**Fotos tiradas em 14/11/2020**

<img src="https://s1.imghub.io/XcDyI.jpg" alt="IMG 20201114 160040" border="0">

<img src="https://s1.imghub.io/Xc3zC.jpg" alt="IMG 20201114 155954" border="0">

<img src="https://s1.imghub.io/Xc9HX.jpg" alt="IMG 20201114 160126 (1)" border="0">

**Algumas observações**.

 Estou utilizando para alimentar o Arduino e o Raspberry uma bateria externa (powerbank) que está fixa na parte de cima do robô,  como podem observar.  Na parte inferior do robô,  fixei as baterias de Li-ion (um total de 7,30V aproximadamente).  Não coloquei na parte interior do robô para que não tenha que desmontar a cada recarga de baterias. Além disso, como podem observar na primeira imagem, utilizo uma chave para ligar os motores e a ponte H. Basicamente minhas baterias vão para essa chave e a chave está ligada na minha ponte H,  para que eu consiga ligar e desligar a energia dos motores de forma mais simples. 

**Algumas melhorias futuras**.  

1. Futuramente para o robô, pretendo fixar uma nova chave de desligar e ligar na parte superior do robô(a que tenho no momento não cabe no espaço). 
2. Realizar a pintura do MDF para a cor preta, para ficar mais apresentável. 
3. Uma solução melhor de alimentação do Arduino e do Raspberry, para que possa retirar a bateria externa da parte superior do robô. 
4. Colocar leds indicadores na parte superior,  para identificar que o robô está ligado. 

Para testar o funcionamento básico dele, criei um código para que possa movimentar ele por meio de comandos no teclado. O código para a movimentação pode ser encontrada [aqui](https://github.com/willcribeiro/Alice/tree/master/ControleRemoto)

Acesse a Wiki de [Alice](https://github.com/willcribeiro/Alice/wiki) para ver outros projetos utilizando este robô :)

[Aqui](https://youtu.be/WEp61WMTmzY) é possível ver o vídeo do funcionamento do robô utilizando a programação citada acima. 

***

## **Referencias**
https://www.instructables.com/id/Escape-Robot-RC-Car-for-an-Escape-Game/

https://www.turtlebot.com/

***