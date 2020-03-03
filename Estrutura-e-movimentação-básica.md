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

Além disso, estou utilizando uma ponte H para fazer o controle dos motores.  Então,  a alimentação positiva e negativa dos motores estão sendo ligados nesta placa.  

<a><img src="https://i.ibb.co/Gvgtvy0/Captura-de-tela-de-2020-03-03-10-11-04.png" alt="Captura-de-tela-de-2020-03-03-10-11-04" border="0"></a>

A ligação está feita da seguinte maneira:

1. Pino **A-IA** na porta 9;
2. Pino **A-IB** na porta 5;
3. Pino **B-IA** na porta 10;
4. Pino **B-IB** Na porta 6;

Além dos pinos de alimentação VCC e GND,  que deverá ser ligado na tensão de alimentação dos motores,  que no meu caso uma bateria de 6V. 

EM DESENVOLVIMENTO!!! Aguarde futuras atualizações =)

***

## **Referencias**
https://www.instructables.com/id/Escape-Robot-RC-Car-for-an-Escape-Game/
https://www.turtlebot.com/
***