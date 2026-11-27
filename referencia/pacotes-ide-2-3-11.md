# Pacotes instalados na primeira abertura da IDE 2.3.11

Registro de 27 nov 2026. Ao abrir a Arduino IDE 2.3.11 pela primeira vez, ela baixou 4 pacotes da plataforma AVR (placa, compilador, gravador e ferramenta de upload por rede) e 10 bibliotecas (9 funcionais e 1 "casca" que as agrupa). Esta página diz o que cada um faz, agrupa por função, destaca o que importa para a trilha e guarda as versões exatas para consulta.

## Legenda de siglas

| Sigla | Significado |
|---|---|
| IDE | Integrated Development Environment: o programa onde você escreve, compila e envia o código |
| AVR | Família de microcontroladores de 8 bits (Atmel, hoje Microchip) usada no UNO R3 (ATmega328P) |
| GCC | GNU Compiler Collection: o compilador. `avr-gcc` é a versão que gera código para AVR |
| OTA | Over-The-Air: envio de firmware pela rede, sem cabo USB |
| SPI | Serial Peripheral Interface: barramento serial de 4 fios (cartão SD, Ethernet e telas TFT usam) |
| ISP | In-System Programming: gravação do chip por pinos de programação, usando outro programador |
| STK500v1 | Protocolo serial de gravação da Atmel; o bootloader do UNO fala essa língua |
| HID | Human Interface Device: classe USB de teclado, mouse e similares |
| PWM | Pulse-Width Modulation: modulação por largura de pulso |
| TFT | Thin-Film Transistor: tipo de tela LCD colorida |

## Relação instalada

| # | Pacote | Versão | Tipo | Em uma linha |
|---|---|---|---|---|
| 1 | `arduino:avr` | 1.8.8 | Plataforma | Core, placas AVR, bootloaders e 5 bibliotecas embutidas |
| 2 | `arduino:avr-gcc` | 7.3.0-atmel3.6.1-arduino7 | Ferramenta | Compilador C/C++ |
| 3 | `arduino:avrdude` | 8.0.0-arduino1 | Ferramenta | Grava o programa no chip |
| 4 | `arduino:arduinoOTA` | 1.3.0 | Ferramenta | Upload pela rede (OTA) |
| 5 | `Ethernet` | 2.0.2 | Biblioteca | Rede cabeada (chips WIZnet) |
| 6 | `Firmata` | 2.5.9 | Biblioteca | PC controla os pinos pela serial |
| 7 | `SD` | 1.3.0 | Biblioteca | Cartão SD |
| 8 | `LiquidCrystal` | 1.0.7 | Biblioteca | LCD de texto HD44780 |
| 9 | `TFT` | 1.0.6 | Biblioteca | Tela TFT oficial (legada) |
| 10 | `Servo` | 1.3.0 | Biblioteca | Servomotores |
| 11 | `Stepper` | 1.1.3 | Biblioteca | Motores de passo |
| 12 | `Mouse` | 1.0.1 | Biblioteca | Mouse USB (USB nativo) |
| 13 | `Keyboard` | 1.0.7 | Biblioteca | Teclado USB (USB nativo) |
| 14 | `Arduino_BuiltIn` | 1.0.0 | Biblioteca | "Casca" que instala as outras |

## Plataforma e ferramentas (itens 1 a 4)

**`arduino:avr` 1.8.8** é o pacote de placas "Arduino AVR Boards", o que faz a IDE entender o UNO R3. Traz o core (as funções `digitalWrite`, `analogRead`, `millis`, `Serial` e companhia), a lista de placas (`boards.txt`), as pinagens, os bootloaders e a "receita" de compilar e gravar (`platform.txt`). Também carrega **5 bibliotecas dentro de si**: EEPROM, HID, SoftwareSerial, SPI e Wire. Por isso elas não aparecem como pacotes separados no log. A versão 1.8.8 saiu em 21 mai 2026; a anterior, 1.8.7, em jan 2026, e a 1.8.6 em nov 2022. É o core clássico de 8 bits: UNO R4, ESP32 e ESP8266 usam outros pacotes de placa, instalados à parte no Gerenciador de Placas.

**`avr-gcc` 7.3.0-atmel3.6.1-arduino7** é o compilador. Leitura da versão: `7.3.0` é o GCC 7.3; `atmel3.6.1` é a base de ferramentas da Atmel/Microchip; `arduino7` é a revisão do empacotamento da Arduino (essa última leitura é minha, pelo padrão dos nomes). Essa versão entrou junto com o core AVR 1.8.3, então é um compilador relativamente antigo (GCC 7 é de 2017), o que limita o C++ moderno. Pelo que conheço do `platform.txt`, o padrão da plataforma é `gnu++11`; para conferir, ligue *Arquivo → Preferências → Show verbose output during compile* e olhe a linha de comando do compilador.

**`avrdude` 8.0.0-arduino1** é o gravador. No UNO ele conversa com o bootloader (Optiboot) usando o protocolo STK500v1, que o avrdude chama de programador `arduino`. Também grava por programador ISP, usado em *Gravar bootloader* e *Carregar usando programador*. A série 8.0 é um salto grande: pacotes anteriores da Arduino vinham na série 6.3. Se um upload falhar de forma estranha, a versão do avrdude é um dos primeiros suspeitos, e a mensagem completa aparece ligando *Show verbose output during upload*.

**`arduinoOTA` 1.3.0** é a ferramenta de upload pela rede. Está aqui porque a definição do UNO declara essa ferramenta para o caso de a porta de upload ser de rede. No UNO R3 com cabo USB você não vai usá-la; só ganha sentido com placa de rede e bootloader preparado para OTA.

## Bibliotecas

Na IDE 1.x elas vinham dentro do instalador; na 2.x ficam como bibliotecas comuns, gerenciáveis pelo Gerenciador de Bibliotecas, e o `Arduino_BuiltIn` (item 14) existe só para instalá-las. No log, as nove aparecem antes dele, o que é compatível com serem as dependências dele (isso é leitura minha do log; a página da biblioteca não lista as dependências).

### Ligadas ao seu inventário

- **`SD` 1.3.0** lê e escreve em cartão SD (sistema de arquivos FAT) pelo barramento SPI. É a base do registrador de dados (datalogger) da trilha, e a biblioteca traz o exemplo *Datalogger*. Cuidados: no UNO ela ocupa uma fatia grande dos 2 kB de RAM (de memória, a conferir medindo com `avr-size`), e no shield W5500 da RoboCore o microSD **compartilha o SPI** com o chip Ethernet (CS do SD no D4, CS do W5500 no D10): só um pode estar ativo por vez.
- **`LiquidCrystal` 1.0.7** comanda LCDs com controlador HD44780 em interface paralela, que é exatamente o seu LCD 16×2 sem adaptador I2C. Em 4 bits ele pede 6 linhas, e é esse aperto de pinos que o inventário já registra.
- **`Ethernet` 2.0.2** é a pilha de rede do shield W5500. Suporta a família WIZnet W5100/W5200/W5500, e a RoboCore recomenda essa biblioteca nativa em vez da própria. Os relatos do inventário (sem reconexão automática após queda de rede, reset por watchdog não reinicia o shield) valem também aqui.
- **`Servo` 1.3.0** controla servomotores por PWM gerado por timer; no UNO R3 chega a 12 servos. Cuidado de memória, a conferir: no UNO ela ocupa o Timer1 e desativa o `analogWrite()` nos pinos 9 e 10. Nada no plano atual usa servo, mas o efeito sobre timers é bom exemplo para o módulo de arquitetura.

### Para usar com o PC

- **`Firmata` 2.5.9** é um protocolo serial padronizado: com o sketch *StandardFirmata* gravado, programas no computador (Python com `pyfirmata`, Processing e outros) leem e escrevem os pinos como se a placa fosse uma interface de E/S. É prático para testes rápidos e combina com o plano de Python, mas a lógica passa a rodar no PC e o tempo real se perde.

### Instaladas, mas inertes ou sem uso imediato

- **`Mouse` 1.0.1 e `Keyboard` 1.0.7** fazem a placa se passar por mouse e teclado USB. Só funcionam em placas com USB nativo (Leonardo, Micro, Due, Zero, MKR, UNO R4). No UNO R3 o ATmega328P não tem USB: quem fala USB é o ATmega16U2, que só faz a ponte serial. Ficam instaladas e não servem para a sua placa.
- **`TFT` 1.0.6** desenha texto, imagens e formas na tela TFT oficial da Arduino, via SPI. É uma biblioteca legada; para telas atuais, usam-se outras (família Adafruit GFX e similares). Não há tela TFT no inventário.
- **`Stepper` 1.1.3** gira motores de passo através de ponte H ou driver, com `step()` bloqueante (o programa fica preso até o movimento terminar; de memória). Sem uso no plano atual.

### A casca

- **`Arduino_BuiltIn` 1.0.0** é uma "biblioteca casca": não tem código útil, só a função de instalar as bibliotecas padrão que antes vinham com a IDE. Se alguma delas sumir da sua máquina, reinstalar essa biblioteca é o caminho curto.

## O que não aparece no log

- **EEPROM, HID, SoftwareSerial, SPI e Wire**: estão dentro da plataforma `arduino:avr` (item 1), não como pacotes soltos.
- **ESP32 e ESP-01 (ESP8266)**: precisam de pacotes de placa próprios, instalados à parte no Gerenciador de Placas.
- **UNO R4**: também usa outro pacote de placa.

## Onde ficam no disco (Windows)

- Plataforma e ferramentas: `C:\Users\<usuário>\AppData\Local\Arduino15\packages\arduino\`, com `hardware\avr\1.8.8` e `tools\<ferramenta>\<versão>`.
- Bibliotecas: na pasta do sketchbook, por padrão `Documentos\Arduino\libraries`. O local exato está em *Arquivo → Preferências → Local do sketchbook*.

## Como ler os números de versão

- `pacote@X.Y.Z` é o formato do log da IDE. As ferramentas da Arduino ganham sufixo `-arduinoN`, que marca a revisão do empacotamento deles em cima da versão original do programa.

## Fontes e ressalvas

- [Arduino_BuiltIn na referência da Arduino](https://reference.arduino.cc/reference/en/libraries/arduino_builtin): finalidade da biblioteca casca (consultada em 27 nov 2026).
- [Lançamentos do ArduinoCore-avr, via releasealert](https://releasealert.dev/github/arduino/ArduinoCore-avr): datas das versões 1.8.6, 1.8.7 e 1.8.8 do core AVR (consultada em 27 nov 2026).
- [Notas das versões 1.8.x da IDE no GitHub](https://www.github.com/arduino/Arduino/releases): entrada do avr-gcc 7.3.0-atmel3.6.1-arduino7 com o core AVR 1.8.3.
- [Manual do avrdude](https://man.archlinux.org/man/avrdude.1.en): programador `arduino` para UNO R3 e Optiboot.
- [Exemplos das bibliotecas na documentação da Arduino](https://wiki-content.arduino.cc/en/Tutorial/LibraryExamples): exemplo *Datalogger* da biblioteca SD.

Consultado nas páginas acima: a finalidade do `Arduino_BuiltIn`, as datas do core AVR, a origem do avr-gcc e o programador `arduino` do avrdude. **Vem do meu conhecimento e deve ser conferido antes de tratar como definitivo**: o que cada biblioteca faz em detalhe, o efeito do `Servo` nos pinos 9 e 10, o consumo de RAM da `SD`, o padrão `gnu++11` do compilador, a lista de dependências do `Arduino_BuiltIn`, a ausência de USB nativo no UNO R3 e as pastas do Windows. Nada foi testado na sua máquina.
