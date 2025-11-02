### **Aula dia 15 de Outubro(Quarta feira)**

# **DRIVER**

| Data  | Alteração |
|--------|------------|
| 29/09  | Criação da versão base (`joy_driver.c`) — simulação em espaço de usuário, com logs no terminal. |
| 15/10  | Migração para **módulo de kernel (`joy_driver_module.c`)** com integração ao **subsistema de input** do Linux e geração de eventos reais (`EV_KEY`, `EV_SYN`). |

O módulo foi atualizado para funcionar como um driver real de joystick, executando no kernel Linux.
Ele registra um dispositivo virtual de entrada (Simple Virtual Gamepad) e emite eventos reais de botão que podem ser lidos por sistemas como:

* /dev/input/eventX
* evtest
* jogos e emuladores compatíveis com joysticks padrão Linux.

**Estrutura do código**

| Arquivo  | Função |
|--------|------------|
| joy_driver_module.c  | Implementa o driver de kernel com input_dev, timer e geração de eventos. |
| joy_driver.c  | Versão de testes em espaço de usuário (simulação com /dev/uinput). |
| Makefile  | Compila o módulo de kernel com obj-m e integração Kbuild. |

**Componentes principais**

1. Estrutura de botões

Cada botão é representado por um bit em input_data e um código padrão do subsistema Linux Input (BTN_*):

| Botão  | Máscara |  Código EVDEV |
|--------|------------| ------------|
| A  | 1 << 1 | BTN_SOUTH |
| B  | 1 << 0 | BTN_EAST |
| X  | 1 << 3 | BTN_WEST |
| Y  | 1 << 2 | BTN_NORTH |
| SELECT  | 1 << 4 | BTN_SELECT |
| START  | 1 << 5 | BTN_START |
| UP  | 1 << 8 | BTN_DPAD_UP |
| DOWN  | 1 << 6 | BTN_DPAD_DOWN|
| LEFT  | 1 << 9 | BTN_DPAD_LEFT|
| RIGHT  | 1 << 7 | BTN_SOUTH |

2. Leitura simulada (readGpio)

Durante os testes, a função ainda simula leituras de botões:
<img width="1063" height="274" alt="image" src="https://github.com/user-attachments/assets/17e7c420-8159-4711-8d7d-8de0a27999d4" />

3. Processamento e emissão de eventos (processData)

<img width="534" height="413" alt="image" src="https://github.com/user-attachments/assets/25a189a4-3885-488a-9680-06d0f838bed5" />

Essa rotina detecta mudanças de estado nos botões e envia eventos de tecla (EV_KEY) seguidos por EV_SYN — conforme a API do subsistema de input do Linux.

4. Máquina de estados via timer

O fluxo principal é controlado por um timer periódico, alternando entre:

| Estado  | Ação | 
|--------|------------| 
| DATA_COLLECT  | Coleta o estado atual dos botões (readGpio) | 
| DATA_OUTPUT  | Processa e envia eventos (processData) | 

O intervalo do loop é definido por LOOP_INTERVAL_MS = 10.

5. Inicialização e encerramento

Na inicialização (joy_driver_init), o módulo:

* Aloca e registra um dispositivo de entrada (input_dev).
* Configura tipos de evento (EV_KEY, EV_SYN).
* Agenda o timer periódico (mod_timer).

Na finalização (joy_driver_exit):
* Cancela o timer (timer_delete_sync).
* Remove o dispositivo (input_unregister_device).

**Evoluções**
* O driver agora atua em espaço de kernel.
* Integra-se com o subsistema oficial de input do Linux.
* Gera eventos reais de joystick, reconhecidos pelo sistema e aplicativos.


# **FIRMWARE**

o firmware implementa a leitura de botões digitais e eixos analógicos de um Shield Joystick conectado a um ESP32. Ele envia os estados dos botões e direções via Serial (115200 baud), com tratamento de debounce (eliminação de ruído mecânico) e centralização de eixo analógico.

**Estrutura do Código**

> **Declarações de Pinos**

| Constante| Pino | Descrição  | 
|--------|------------| ------------|
| const int PIN_UP | 2 | Botão direcional para cima |
| const int PIN_RIGHT | 3 | Botão direcional para direita |
| const int PIN_DOW | 4 | Botão direcional para baixo |
| const int PIN_LEFT | 5 | Botão direcional para esquerda |
| const int PIN_START |  6 | Botão de início/start |
| const int PIN_SELECT | 7 | Botão de seleção/menu |
| const int PIN_ANALOGB | 8 | Botão embutido no eixo analógico |
| const int PIN_AXIS_X  | A0 | Eixo horizontal do joystick analógico |
| const int PIN_AXIS_Y | A1 | Eixo vertical do joystick analógico |


Esses pinos correspondem aos botões direcionais, botões de função e eixos analógicos do joystick.

> **Constantes de Configuração**

| Constante                | Valor | Descrição       |
|---------------------------|--------|---------------------|
| `const uint16_t DEBOUNCE_MS` | 25     | Tempo mínimo para considerar a mudança de estado de um botão (evita leituras falsas). |
| `const int AXIS_CENTER_VAL_X` | 333    | Valor médio de centralização do eixo analógico X (ajustável conforme o hardware). |
| `const int AXIS_CENTER_VAL_Y` | 330    | Valor médio de centralização do eixo analógico Y (ajustável conforme o hardware). |
| `const int AXIS_THRESHOLD`    | 300    | Sensibilidade de movimento; define quando um deslocamento é considerado “ativo”. |


> **Estrutura Button**

<img width="180" height="168" alt="image" src="https://github.com/user-attachments/assets/03b5a512-1d6d-46bb-ad8c-a00ec98b350a" />

Representa um botão com:
* Nome identificador.
* Pino associado.
* Indicação se usa pull-up interno.
* Estados de leitura e estabilidade (para debounce).
* Tempo da última mudança.

**Vetor de Botões**

<img width="339" height="188" alt="image" src="https://github.com/user-attachments/assets/1d3414c0-7af8-4809-b496-f504b1b7cda8" />

Cada botão é configurado com suas propriedades e estado inicial.


**Funções Principais**

> **setupPinModes()**
> > Configura os pinos conforme o tipo de entrada:
<img width="303" height="203" alt="image" src="https://github.com/user-attachments/assets/45c25b14-57f6-49a7-9227-afb6ed2017d9" />

> **readButtons(int states[])**
> > Realiza leitura com debounce dos botões digitais.
<img width="329" height="383" alt="image" src="https://github.com/user-attachments/assets/7a626553-2632-4c13-a26a-4e3016696f8c" />

> **readDPadFromAnalog(int dpadStates[])**
> > Interpreta os eixos analógicos (A0, A1) como direções do D-Pad (cima, baixo, esquerda, direita). Aplica limiar de tolerância para eliminar ruído. 
> * Função presente na nova versão — substitui os antigos readAnalogs() e readButtons() simples da versão anterior.

> **loop()**
> > Executa leituras periódicas e envia dados via Serial:
<img width="298" height="223" alt="image" src="https://github.com/user-attachments/assets/369ed4ec-96a7-4b7b-ac30-086f0860ea21" />


**Histórico de Versões**

| Versão | Data | Alterações principais |
|---------------------------|--------|---------------------|
| v1.0 | 24/09  | Leitura simples de botões e analógicos. Sem debounce. Lógica linear com if. |
|v1.1 |  29/09 | Pequenas melhorias na estrutura e filtragem analógica. Logs seriais ajustados. |
| v2.0 | 15/10 | Reescrita modular com structs e arrays. Implementado debounce, thresholds analógicos e leitura em lote. Código otimizado e extensível para novos botões. |