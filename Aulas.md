O que foi desenvolvidos nas aulas

[[Aula — 24 de Setembro (Quarta‐feira)]]

* Foi desenvolvido a base do firmware que lê os eixos do joystick e sete botões, detecta mudanças e envia apenas atualizações pela Serial para reduzir ruído. O código usa pinos analógicos para X e Y, digitais com INPUT_PULLUP para botões e só transmite quando um valor muda além do limite. O sistema roda a ~100 Hz e envia mensagens no formato CHAVE:VALOR.

[[Aula — 26 de Setembro (Sexta‐feira)]]

* Trabalhamos na montagem física do joystick com ESP32, conectando botões e eixos analógicos conforme o circuito projetado no Fritzing. Em seguida, foi desenvolvido um driver em C que simula a leitura de botões, processa estados via máscaras de bits e organiza a lógica em uma máquina de estados. Isso estabelece a base para futura integração com GPIO real e com o subsistema de entrada do Linux.

[[Aula — 29 de Setembro (Segunda‐feira)]]

* O principal objetivo foi desenvolver o firmware ControlJoystick02.ino, trazendo debounce, leitura analógica, geração de D-Pad e envio estruturado dos estados do joystick via Serial. O código lê 7 botões, eixos X/Y e converte o movimento analógico em direções digitais, formando um array completo com 11 valores. Essa versão aprimora o firmware anterior, tornando o joystick mais estável e adequado para integração com o Raspberry Pi.

[[Aula — 01 de Outubro (Quarta-feira)]]

* Criamos o nesjoy-overlay.dts, que mapeia os pinos GPIO do joystick no Device Tree do Linux, e o Makefile, que compila e carrega o módulo do kernel nesjoy_gpiod.ko. Esses arquivos permitem que o sistema reconheça o joystick no boot e associe automaticamente o driver correto. Com isso, o hardware passa a se integrar ao kernel de forma modular, configurável e sem necessidade de recompilar o kernel.

[[Aula — 03 de Outubro (Sexta-feira)]]

[[Aula — 06 de Outubro (Segunda-feira)]]

[[Aula — 08 de Outubro (Quarta-feira)]]

[[Aula — 10 de Outubro (Sexta-feira)]]

[[Aula — 13 de Outubro (Segunda-feira)]]

[[Aula — 15 de Outubro (Quarta-feira)]]

[[Aula — 17 de Outubro (Sexta-feira)]]

[[Aula — 20 de Outubro (Segunda-feira)]]

[[Aula — 22 de Outubro (Quarta-feira)]]

[[Aula — 29 de Outubro (Quarta-feira)]]

 * [[Tutorial de Compilação do AOSP e Inclusão de Driver na Raspberry Pi]]

[[Aula — 31 de Outubro (Sexta-feira)]]

[[Aula — 03 de Novembro (Segunda-feira)]]

[[Aula — 05 de Novembro (Quarta-feira)]]

[[Aula — 07 de Novembro (Sexta-feira)]]

[[Aula — 10 de Novembro (Segunda-feira)]]

[[Aula — 12 de Novembro (Quarta-feira)]]
 
 * Tutorial de Compilação Cruzada do Módulo para ARM64

[[Aula — 14 de Novembro (Sexta-feira)]]

[[Aula — 17 de Novembro (Segunda-feira)]]

[[Aula — 19 de Novembro (Quarta-feira)]]

[[Aula — 21 de Novembro (Sexta-feira)]]