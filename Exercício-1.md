# Blinker
Nesse exercício, foi pedido para fazer um LED piscar intermitentemente.
O pino 13 possui um LED atrelado a ele.

> São necessários:
>1. Arduino
>2. LED Azul
>3. Resistor de 220 ohms
>4. Jumpers
>5. Protoboard

### Circuito
Na protoboard, deve-se ligar o resistor de 220 ohms à entrada do pino 13.

O LED deve ter ligação com o resistor e o pino GND.

[Circuito no Tinkercad](https://csg.tinkercad.com/things/0Y2F3ZLZYIR/t725.png?rev=1619807841701000000&s=&v=1&type=circuits)

### Código
O código a ser executado está na pasta "exercicio1".

A função "setup( )", tem de ser executada antes, para determinar previamente as variaveis necessárias para a execução do programa.

Após isso o programa entra em Loop até que o Arduino seja desligado.

O programa alterna o pino 13 em dois estados, HIGH e LOW, ou ligado e desligado.

Após cada estado, há um delay de 1 segundo para que se possa ver facilmente sua alternância.

Desta forma o LED pisca intermitentemente.

[Execução](https://drive.google.com/file/d/1C5rr7mJFxrWu0HGNPnOqXVYD29wTxQq1/view?usp=sharing)