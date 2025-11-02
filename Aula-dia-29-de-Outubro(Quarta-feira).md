# Atualização do firmware — Hardware/ControlJoystick02

> **Resumo:** houve uma mudança no driver de pinos e no formato de saída Serial para os sketches `ControlJoystick02.ino` e `ControlJoystick02v2.ino`.  
> Também há um problema de compatibilidade do kernel com o AOSP (Android Open Source Project) que afeta testes/integração do driver.

---

## Arquivos atualizados
- `Hardware/ControlJoystick02/ControlJoystick02.ino` — versão que usa impressão CSV (texto) no Serial (baud 9600).
- `Hardware/ControlJoystick02/ControlJoystick02v2.ino` — evolução que envia 1 **byte de status** (binário) + `\n` (baud 115200).

---

## Mapeamento de pinos (novo)

| Função  | Pino |
|--------:|:----:|
| UP      | 36   |
| RIGHT   | 39   |
| DOWN    | 34   |
| LEFT    | 35   |
| START   | 32   |
| SELECT  | 33   |
| ANALOGB | 25 (apenas em `ControlJoystick02.ino`) |
| X Axis  | 26   |
| Y Axis  | 27   |

> Observação: `ControlJoystick02v2.ino` **removeu** o botão `ANALOG` (PIN_ANALOGB) da lista de botões lidos — os eixos passaram a ser representados por bits no byte de status.

---

## Diferenças principais entre as versões

### `ControlJoystick02.ino`
- `Serial.begin(9600)`.
- Lê 7 botões + eixos X e Y.
- Saída Serial em **texto CSV**:


| Data       | Alteração |
|------------|-----------|
| <29/10> | Atualização do firmware: mudança no mapeamento de pinos e alteração do formato Serial. `ControlJoystick02v2.ino` envia 1 byte binário (status) + `\n`. Compatibilidade com host e kernel (AOSP) precisa ser verificada. |
