### **Aula dia 17 de Outubro(Sexta feira)**

Esse driver é a parte que conecta o hardware físico (joystick) ao subsistema de entrada do Linux (/dev/input/eventX), permitindo que os botões sejam reconhecidos como teclas reais. 

O arquivo nesjoy_gpiod.c implementa um driver de joystick baseado no protocolo NES, comunicando-se via GPIOs (LATCH, CLOCK, DATA). Ele atua como o console NES, enviando sinais de clock e latch para o controle (ESP32) e lendo o retorno do fio de dados.


**Funcionamento do Driver**

O driver lê 11 bits do joystick, correspondentes aos seguintes botões:

| Ordem  |  Bit  | Botão |
| -------|  -------|  -------| 
| 0 | A | BTN_A |
| 1 | B | BTN_B |
| 2 | Select | BTN_SELECT|
| 3 | Start | BTN_START |
| 4 | Up | BTN_DPAD_UP |
| 5 | Down | BTN_DPAD_DOWN |
| 6 | Left | BTN_DPAD_LEFT |
| 7 | Right | BTN_DPAD_RIGHT |
| 8 | C | BTN_X |
| 9 | D | BTN_Y |
| 10 | Push | BTN_THUMBL |

**Principais Funções**

* nesjoy_read_bits()

Lê o estado de todos os botões (11 bits) através dos pinos GPIO:
> static u16 nesjoy_read_bits(struct nesjoy *nj)

1. Envia um pulso de LATCH para o controle armazenar o estado dos botões.
2. Lê o fio DATA bit a bit, pulsando o CLOCK a cada leitura.
3. Monta uma máscara de 11 bits representando os botões pressionados.
4. Interpreta 0 como pressionado (nível ativo em 0).

* nesjoy_thread_fn()

Thread que roda continuamente lendo os botões e reportando eventos ao sistema:
> static int nesjoy_thread_fn(void *data)

Chama nesjoy_read_bits() em loop.
* Converte o estado lido em eventos input_report_key().
* Atualiza o driver de entrada (input_sync()).
* Roda com intervalo ajustável via parâmetro poll_interval_ms (padrão: 2 ms ≈ 500 Hz).

* nesjoy_probe()

Função executada quando o dispositivo é detectado no Device Tree.
> * Configura os GPIOs (latch, clk, data).
> * Cria e registra um dispositivo de entrada Linux (input_dev).
> * Inicia a thread de leitura.

* nesjoy_remove()

Executada quando o módulo é removido do sistema.
> **Para a thread de leitura.**
> **Libera recursos associados.**

**Integração com o Overlay (nesjoy-overlay.dts)**

O driver é ativado automaticamente quando o Device Tree Overlay define o nó com compatible = "example,nesjoy-gpiod". Isso cria uma instância de platform_device que o driver nesjoy_gpiod reconhece e gerencia.

**Histórico**

| Data | Alteração |
|------| --------|
| 02/10 | Criado nesjoy-overlay.dts e Makefile.txt para suporte GPIO básico.|
|17/10 | Ajustado nesjoy_gpiod.c — driver funcional com leitura de 11 bits, suporte a thread e integração ao subsistema input. |