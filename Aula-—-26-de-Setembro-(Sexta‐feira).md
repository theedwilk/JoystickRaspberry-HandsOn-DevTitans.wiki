### **Aula — 26 de Setembro (Sexta‐feira)**

# **Hardware**

Durante a aula, foi desenvolvido o protótipo físico do joystick, conectando o ESP32 aos botões e joystick analógico. Essa etapa representa a base de hardware do projeto final, servindo de ponto de partida para a integração com o software e o driver de Kernel no Raspberry Pi.
Este  é o protótipo do joystick desenvolvido, demonstra a conexão entre o ESP32 e os botões físicos do controle.
O circuito foi projetado no Fritzing e tem como finalidade permitir a leitura dos comandos do joystick que serão posteriormente integrados ao Raspberry Pi.

**Diagrama de Montagem**

**Joystick02.fzz**: este arquivo contém todas as conexões e pode ser aberto no Fritzing para edição ou visualização do circuito.


**Montagem no Protoboard**

<img width="1239" height="2139" alt="JoystickDevTitans_bb" src="https://github.com/user-attachments/assets/82c42e6f-8799-4fc4-b222-ee3d4f30903c" />

A imagem acima mostra a montagem realizada no protoboard, com todas as ligações entre o ESP32 e os botões físicos.

**Componentes Utilizados**

| Componente           | Quantidade | Descrição                         |
|----------------------|-------------|-----------------------------------|
| ESP32 DevKit v1      | 1           | Microcontrolador principal        |
| Botão (Push Button)  | 4           | Entradas digitais do joystick     |
| Joystick analógico   | 1           | Controle direcional (Eixo X e Y)  |
| Resistores 10kΩ      | 4           | Resistores de pull-down           |
| Protoboard           | 1           | Montagem dos componentes          |
| Cabos Jumper         | Diversos    | Conexão entre os componentes      |


**Ligações Principais**

| Componente        | Pino ESP32 | Função            |
|-------------------|-------------|-------------------|
| Botão A           | GPIO 12     | Entrada digital   |
| Botão B           | GPIO 14     | Entrada digital   |
| Botão C           | GPIO 27     | Entrada digital   |
| Botão D           | GPIO 26     | Entrada digital   |
| Joystick Eixo X   | GPIO 34     | Entrada analógica |
| Joystick Eixo Y   | GPIO 35     | Entrada analógica |
| GND               | GND         | Terra comum       |
| 3V3               | 3V3         | Alimentação       |

**Obs**.: As ligações podem variar conforme a montagem feita em sala. Os pinos acima refletem o modelo padrão utilizado no circuito apresentado.

**Explicação do Circuito**

O ESP32 é responsável por ler os sinais elétricos enviados pelos botões e pelo joystick analógico.
Cada botão, ao ser pressionado, fecha o circuito e altera o estado lógico do pino correspondente (de HIGH para LOW).
Os eixos analógicos do joystick (X e Y) variam a tensão de saída, permitindo leituras contínuas dos movimentos.

**Ferramenta Utilizada**

* Fritzing (versão 0.9.x)

> * Usada para desenhar o esquemático e gerar o diagrama visual da montagem.

> * Arquivos gerados:

> > * Joystick02.fzz (projeto completo)

> > * JoystickDevTitans_bb.png (imagem do circuito)



# **Driver**

Em continuidade da aula do dia 26, no dia 27 foi implementado o driver. Ele é responsável por simular e testar a lógica de leitura de um joystick, este módulo implementa um driver em C que reproduz o comportamento básico de um subsistema de entrada.
Ele processa sinais simulados de botões e exibe os resultados no terminal, preparando a base para uma futura implementação em nível de driver de kernel.


**Estrutura do código**

O projeto é composto pelos seguintes arquivos:

| Arquivo        | Função |
|----------------|--------|
| `main.c`       | Função principal — executa o loop do driver |
| `joy_driver.h` | Declara as funções públicas (`readGpio`, `processData`, `loop`) |
| `joy_driver.c` | Implementa a lógica do driver, estados e simulação de GPIO |
| `Makefile`     | Regras de compilação e limpeza do projeto |


**Componentes principais**
1. Leitura de GPIOs — readGpio()

Responsável por ler o estado dos botões. Atualmente, a leitura é simulada — a função apenas ativa os bits correspondentes aos botões A e X:

<img width="663" height="182" alt="image" src="https://github.com/user-attachments/assets/11e48642-c451-491d-b6d0-c848c83fe3a6" />

Atualizaremos esta função para realizar a leitura real dos pinos GPIO do hardware.

2. Processamento de dados — processData()

Percorre cada bit de input_data e imprime no terminal o estado de cada botão (pressionado ou não):

<img width="607" height="399" alt="image" src="https://github.com/user-attachments/assets/289184ba-b568-457b-af09-bf389f0fa243" />

Cada bit representa um botão (B, A, Y, X, SELECT, START). Isso permite processar todos os botões de forma compacta e eficiente.

3. Máquina de estados — loop()

Controla o fluxo principal do driver, alternando entre dois estados:

| Estado | Descrição |
|----------------|--------|
| DATA_COLLECT       | Coleta dados simulados dos GPIOs |
| DATA_OUTPUT | Processa e imprime os dados lidos |

<img width="414" height="461" alt="image" src="https://github.com/user-attachments/assets/a98d1351-971a-4ec5-843d-1c0f1973d643" />

O intervalo entre iterações é definido por LOOP_INTERVAL = 10000 microsegundos (aprox 10 ms).


**Máscaras de botões**

Cada botão é mapeado a um bit específico em input_data:

| Botão  | Máscara (bit) |
|---------|---------------|
| B       | `1 << 0`      |
| A       | `1 << 1`      |
| Y       | `1 << 2`      |
| X       | `1 << 3`      |
| SELECT  | `1 << 4`      |
| START   | `1 << 5`      |


Essas máscaras permitem detectar múltiplos botões pressionados com operações bit a bit (&, |, >>).


**Compilação e execução**

* O projeto é compilado via Makefile: make
Isso gera o executável test.

* Para executar: ./test

**Próximos passos**
* Implementar a leitura real de GPIOs (substituindo simulação).
* Integrar com subsistema input do Linux.
* Gerar eventos de entrada reais (EV_KEY)

