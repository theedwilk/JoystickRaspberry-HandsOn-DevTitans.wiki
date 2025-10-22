### **Aula dia 15 de Outubro(Quarta feira)**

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
