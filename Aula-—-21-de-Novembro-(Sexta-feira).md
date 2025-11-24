# Levantamento de Dificuldades do Projeto

## **1.** Comunicação entre ESP32 e Raspberry Pi

**Dificuldade:** Encontrar um protocolo estável de comunicação para envio de eventos do controle sem perda de sincronização ou dados corrompidos.


**Solução:** Utilização do protocolo com linha de sincronismo (clock + busy/ready) enviado anteriormente, garantindo que o escravo (ESP32) só envie dados quando o mestre (Raspberry) estiver pronto.

---

## 2. AOSP reconhecer o driver como dispositivo de entrada

**Dificuldade:** O Android não reconhecia automaticamente o nosso driver GPIO como um dispositivo de input válido.


**Solução:** Utilização dos arquivos:

   * `.kl` para mapear scancodes para keycodes Android
   * `.idc` para definir o tipo de dispositivo e seu comportamento

Esses arquivos garantem que o dispositivo seja interpretado como um gamepad real.

---

## 3. Encontrar o threshold ideal do joystick analógico

**Dificuldade:** O analógico envia ruído elétrico mesmo em posição neutra, resultando em movimentos fantasmas (D-pad falso ativo).


**Solução:** Determinar experimentalmente:

   * valores médios de centro (`AXIS_CENTER_VAL_X / Y`)
   * valores mínimos de deadzone (`AXIS_THRESHOLD`)

Primeiro no Arduino (protótipo), depois calibrado para a ESP32.

---

## 4. Modo de envio de dados do joystick

**Dificuldade:** No início era feito via polling constante pelo Raspberry Pi, gerando tráfego irrelevante e consumo desnecessário.

**Solução:** Enviar dados **somente quando há mudança real de estado**

   * implementado via interrupção/trigger
   * reduz ruído
   * melhora responsividade
   * diminui overhead

Exemplo prático já aplicado no firmware:

* Se botões não mudaram → nada é enviado

* Se botão mudou → transmite apenas nesse momento
---

## 5. Escolha das GPIOs no ESP32 e Raspberry

**Dificuldade:** Alguns GPIOs da ESP32 e da Raspberry possuem funções especiais (I2C, SPI, boot, JTAG, etc)
se usados incorretamente causam falhas.

**Solução:** Mapear as GPIOs disponíveis e seguras para uso:

   * Documentadas internamente
   * Evitar GPIOs reservadas
   * Definir padrão de conexão no projeto

---

## 6. Instalação do driver no Android


**Dificuldade:** Existem várias estratégias e testamos todas:

Tentativas:

   * Compilar o driver dentro do AOSP inteiro
   * Compilar o kernel inteiro com o módulo
   * Recompilar a imagem completa
   * Flash no SD card

**Problema:** Esses processos demoravam muito e atrasavam o desenvolvimento.


**Solução final adotada:** Compilar somente o driver → enviar manualmente para o Android

   * instalar via shell (`insmod`)

Isso permitiu ciclo rápido de teste-ajuste-teste.

---

## 7. Compatibilidade entre versões do Kernel e AOSP 

**Dificuldade:** Algumas versões do Android exigem kernels ainda não liberados publicamente
ou versões internas em branch experimental.

**Resultado:** Ao inserir o módulo .ko, o Android retornava erro de version mismatch.

**Solução:** Identificar combinações exatas de versões compatíveis:

   * branch do driver

   * branch do firmware

   * branch do manin


E padronizar para a equipe.

---

# Branches do Repositório

O repositório foi organizado em múltiplas branches para separar claramente as responsabilidades do projeto:

* **main** — branch principal, contém o estado atual integrado e funcional do projeto.

* **driver** — branch dedicada ao desenvolvimento do driver Linux (joy_driver_module.c), testes de GPIO no kernel e integração com o input subsystem.

* **firmware** — branch dedicada ao desenvolvimento do firmware do ESP32, incluindo leitura de botões, leitura analógica do eixo e envio serial/GPIO.

Essa separação permitiu o desenvolvimento independente de cada parte, reduzindo conflitos de merge e facilitando revisão de código.