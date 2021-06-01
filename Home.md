# Abra a Caixa

- [Abra a Caixa](#abra-a-caixa)
  * [Descrição do Processo de Desenvolvimento](#descri--o-do-processo-de-desenvolvimento)
    + [Descrição e Objetivos do Projeto](#descri--o-e-objetivos-do-projeto)
    + [Timeline Prevista](#timeline-prevista)
    + [Estado de Desenvolvimento](#estado-de-desenvolvimento)
  * [Requisitos Funcionais](#requisitos-funcionais)
  * [Interligação dos Componentes](#interliga--o-dos-componentes)
  * [Documentação dos Componentes/módulos e Interações](#documenta--o-dos-componentes-m-dulos-e-intera--es)
    + [Interligação do Material com os Componentes](#interliga--o-do-material-com-os-componentes)
    + [Interação dos Componentes:](#intera--o-dos-componentes-)
    + [Protocolos de Comunicação (state machines)](#protocolos-de-comunica--o--state-machines-)
  * [Autores](#autores)


## Descrição do Processo de Desenvolvimento 

### Descrição e Objetivos do Projeto 
O tema escolhido para o projeto da UC Sistemas Embutidos foi “Abra a Caixa”. O objetivo deste projeto, é a construção de um caixa, com um sistema de fecho, que apenas abre após a introdução correta de um certo código, composto por uma combinação de um código numérico com uma sequência de batidas e de rotações, pela ordem de execução definida.  Outro método de abertura de caixa será a partir de uma aplicação para smartphone.
A caixa irá possuir também um mecanismo luminoso para indicar se a caixa se encontra aberta ou fechada e um mecanismo de som, que será emitido durante a abertura da caixa ou como alarme quando o código é inserido incorretamente 3 vezes consecutivas.
A aplicação de smartphone, para além de permitir a abertura da caixa, terá também incorporada uma característica que indica o estado da caixa, isto é, se a caixa se encontra aberta ou fechada, tal como o estado do progresso da introdução dos códigos e em caso da introdução incorreta do código, será emitida uma notificação. 
Para desativar o alarme, o utilizador terá que ter acesso ao smartphone ou introduzir o código correto. Após demasiadas tentativas incorretas, só será possível abrir a caixa a partir do smartphone.


### Timeline Prevista 

[[https://github.com/MaraAlmeida99/Abra-a-caixa-/blob/main/Images/gantt_melhorado.png]]

### Estado de Desenvolvimento 

O estado corrente de acordo com o timeline prevista esteve com uma média de duas semanas de atraso. Os atrasos que tivemos foram detetar o input do TFT Touch Shield e transmitir o input detetado pelos sensores ligados aos arduinos ao raspberry pi e ao android pela firebase.
Tivemos dificuldade em detetar toque com o TFT Touch Shield e ligar os arduinos ao firebase.
Na parte Android, também surgiram alguns problemas ao tentar realizar a ligação ao firebase.

Uma das alterações efetuadas, foi a eliminação do botão que tinha como função fechar a caixa, passando a ser fechada passado um temporizador.
Não vai ser utilizada base de dados entre o arduino e o raspberry pi, passando a ser ligados diretamente por cabo, e passou a ser o arduino a trabalhar com o servo moto em vez do raspberry pi.


## Requisitos Funcionais 

RF001 - Aplicação móvel: Para que seja possível configurar e visualizar o estado da caixa, é apresentada um aplicação móvel.

RF001.1 - Definir código: A definição do código que permite a abertura da caixa é configurado na aplicação móvel. Este código tem de ser constituído obrigatoriamente por uma combinação de batidas, rotações e um código numérico de 4 dígitos.
Caso estas condições não verifiquem, será apresentada um mensagem de erro. Também na aplicação é possível visualizar que partes do código já foram introduzidas corretamente.

RF001.2 - Estado caixa: Através da aplicação é possível verificar o estado da caixa, que pode variar entre aberta ou fechada. Aqui é também possível alterar o estado da caixa sem que seja necessária a introdução do código.

RF002 - Código de abertura: É apresentado ao utilizador três formas de input do código que permite a abertura da caixa, um teclado numérico, um touch e um joycestick. Caso o código inserido não esteja correto, a caixa permanece fechada sendo disparada um notificação para o smartphone. Caso o utilizador insira três vezes consecutivas o código errado em menos de 5 minutos, será ativado um alarme sonoro, assim como disparada uma notificação no smartphone. Este sinal sonoro indica que a caixa se encontra bloqueada, só sendo possível desbloqueá-la através do smartphone através da  desativação do alarme e definindo um novo código para a caixa.

RF003 - Funções da caixa: A caixa contém um mecanismo luminoso que indica se a mesma se encontra aberta, (sinal luminoso verde), ou fechada (sinal luminoso vermelho). Contém também, um sinal sonoro, que pode ser ativado de duas formas, a primeira é através da abertura da caixa, através do código ou do smartphone, em que é emitido um sinal sonoro de curta duração. A segunda forma acontece quando é introduzido o código incorreto mais de três vezes seguidas, no espaço de 5 minutos, onde será emitido um sinal sonoro de longa duração, que só poderá ser desativado através do smartphone.

## Interligação dos Componentes

No projeto temos três elementos principais de hardware, o Android, Raspberry Pi e Arduino. Utilizamos também uma base de dados, o Firebase, que serve de ponto intermédio entre o raspberry pi e o android, e é atualizada pelo raspberry pi e consultada pelo android.   

1. Android 

No que diz respeito ao android, serve de ponto de ligação entre a caixa e o utilizador. É no android que é possivel tanto fechar, abrir e desbloquear a caixa, como alterar o código caso seja inserido um código errado mais de 3 vezes, e receber notificações sobre os vários estados da caixa.

2. Raspberry Pi 

O elemento de hardware Raspberry Pi, será responsável pelo mecanismo de abertura da caixa, através de um pequeno motor rotativo. Neste será também possível verificar o estado da caixa através de dois sensores, um luminoso e uns speakers. Neste elemento de hardware vai ser possível abrir e fechar a caixa, assim como alterar a cor do sensor luminoso consoante o estado da caixa, por fim, vai ser possível emitir um som dependendo da ação que foi realizada.

3. Arduino 

O Arduino, segundo ponto de interação entre o utilizador e a caixa. Através dos seus três sensores, é possível introduzir o código que permite que a caixa se abra.


## Documentação dos Componentes/módulos e Interações
 
Material utilizado para a montagem do projeto:

- 2 arduinos uno r3;
- Keypad;
- Tinkerkit Joystick;
- Resistive TFT Touch Shield;
- Servo motor;
- 15 cabos macho-macho;
- 2 cabos USB para arduinos;
- Raspberry Pi Model B+;
- 2 LED's (1 vermelho +  1verde);
- 1 breadbord;
- Smartphone;
- Rato;
- Monitor;
- Teclado;

### Interligação do Material com os Componentes

 - Keypad e joystick ligados ao mesmo arduino, keypad às entradas digitais \textit{2} à \textit{9}, joystick alimentado pelo output de \textit{5v} do arduino e envia input da posição no eixo do \textit{x} e do \textit{y} para as entradas analógicas \textit{A0} e \textit{A1} respetivamente.
TFT touch shield conectado ao arduino como shield. O motor está ligado ao arduino e recebe o input na entrada digital 11. 

-  O RPi consegue-se ligar ao firebase e fazer consultas e atualizações. Falta embutir os LEDs e o speaker sendo que a lógica na parte dos LEDs já está feita. 

### Interação dos Componentes:

-Arduino to Raspberry Pi: Estes dois componentes estão ligados por cabo como foi dito anteriormente. 
As mensagens enviadas do arduino para o raspberry pi podem ser de 3 tipos:

->keypad: Envia a sequencia do código efetuada até ao cardinal que serve para submeter. 

->joystick: conforme os movimentos efetuados, envia um U(se movimento for feito para cima-up), envia R(se movimento for feito para a direita), envia L(se movimento for feito para a esquerda), envia D(se movimento for feito para baixo), a mensagem é enviada quando o ponteiro do joystick for largado e volte para o centro. 

->Touch: sequiencia de 5 toques, em que o 5º toque finaliza o input. E há dois tipos de toque que podem ser feitos, toque longo é enviado para o raspberry como uma mensagem (L) , e o toque curto , envia um S(short). 

Raspberry Pi para Arduino: dois tipos de mensagem (open, close) 

->motor: caso os inputs estejam corretos, o raspberry envia uma mensagem de open, e é inicializado um temporizador de 15segundos, que quando atingido, é enviada uma mensagem de close para o arduino para fechar a caixa. 

raspberry para o smartphone: 
AS mensagens enviados do arduino para o raspberry são reencaminhadas para o smartphone, através da base de dados do firebase. O smartphone para atualizar a informaçâo em tempo real consulta o firebase.


### Protocolos de Comunicação (state machines)

tipos de mensagem:

Campo chave: codigo que tem de ser inserido para a abertura da caixa
- codigo_batidas: código inserido no touch enviado do arduino para o raspberry pi. Ex: "SSSSS"
- codigo_numerico:  código inserido no keypad enviado do arduino para o raspberry pi. Ex: "123"
- codigo_rotacoes: Rotações efetuadas no joystick enviado do arduino para o raspberry pi. Ex "LUR"
 -codigo_ordem: ordem pela qual os codigos foram enviados, sendo que, o "1" diz repeito ao codigo das batidas, o "2" é o numerico, e o "3" é o  joystick. Ex "321" 

campo codigo: codigo que está a ser submetido em tempo real
- num_tentativas: numero de tentativas erradas. EX:5
-partes_corretas: Parte do input correto até ao momento. EX:32

campo estado: estado da caixa , aberto ("Aberto") ou fechado ("Fechado". 

campo message: 

## Autores


