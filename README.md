# Flip-Flop Astável em PCB (Transferência Térmica + Case 3D)

Projeto de eletrônica desenvolvido durante a graduação em **Engenharia de Computação**, abrangendo desde a prototipação em protoboard até a fabricação artesanal de placa de circuito impresso (PCI) por transferência térmica e encapsulamento impresso em 3D.

## Funcionamento
O circuito é um oscilador de relaxação composto por dois transistores **BC546 (NPN)** em configuração de realimentação cruzada. A carga e descarga alternada dos capacitores eletrolíticos de **22 µF** através dos resistores de base (**1 kΩ**) força cada transistor a alternar continuamente entre corte e saturação, gerando uma onda quadrada que aciona os dois LEDs alternadamente.

* 📄 **[Acesse aqui a Documentação Técnica Completa (PDF)](https://github.com/EdwinBS/flip-flop-astavel-pcb/blob/main/docs/documentacao-flip-flop-astavel-e-pcb.pdf))**
* ⚡ **[Abra a simulação interativa no Falstad](https://www.falstad.com/s.py?s=qy5gt2)**
* 📦 **[Baixar modelo 3D da case (.STL)](https://github.com/EdwinBS/flip-flop-astavel-pcb/blob/main/3d/case-flip-flop-astavel.stl)**

## Esquemático do Circuito
![Esquemático no Falstad](https://raw.githubusercontent.com/EdwinBS/flip-flop-astavel-pcb/main/midia/esquematico.jpg)

## Hardware e Placa Finalizada
A placa de fenolite (5 cm × 5 cm) foi confeccionada via transferência térmica, seguida de corrosão em solução de percloreto de ferro, furação com broca de 1,0 mm e soldagem PTH.

| Lado dos Componentes | Lado das Trilhas Soldadas |
| :---: | :---: |
| ![Placa Frente](https://raw.githubusercontent.com/EdwinBS/flip-flop-astavel-pcb/main/midia/placa-frente.jpg) | ![Placa Trilhas](https://raw.githubusercontent.com/EdwinBS/flip-flop-astavel-pcb/main/midia/placa-trilhas.jpg) |

## Etapas de Fabricação e Encapsulamento 3D
Para tornar o dispositivo portátil e autônomo, foi projetado e impresso um gabinete 3D (fatiado no Bambu Lab) com bateria de lítio interna e módulo carregador USB-C.

| Corrosão no Percloreto | Placa Após Corrosão | Furação (Broca 1,0 mm) |
| :---: | :---: | :---: |
| ![Solução Aquosa](https://raw.githubusercontent.com/EdwinBS/flip-flop-astavel-pcb/main/midia/placa-na-solucao-aquosa.jpg) | ![Após Solução](https://raw.githubusercontent.com/EdwinBS/flip-flop-astavel-pcb/main/midia/apos-a-solucao.jpg) | ![Após Perfuração](https://raw.githubusercontent.com/EdwinBS/flip-flop-astavel-pcb/main/midia/apos-a-perfuracao.jpg) |

| Modelagem 3D (Bambu Lab) | Dispositivo Final Montado |
| :---: | :---: |
| ![Projeto da Caixa](https://raw.githubusercontent.com/EdwinBS/flip-flop-astavel-pcb/main/midia/projeto-da-caixa.jpg) | ![Dispositivo Final](https://raw.githubusercontent.com/EdwinBS/flip-flop-astavel-pcb/main/midia/dispositivo-final.jpg) |

## Demonstração em Vídeo
Devido à frequência de oscilação gerada pelos capacitores de 22 µF (~33 Hz), a alternância entre os LEDs é melhor observada em câmera lenta:

* 🎥 **[Ver vídeo em super câmera lenta (oscilação visível)](https://github.com/EdwinBS/flip-flop-astavel-pcb/blob/main/midia/video-camera-lenta.mp4)**
* 🎥 **[Ver vídeo em velocidade normal](https://github.com/EdwinBS/flip-flop-astavel-pcb/blob/main/midia/video-velocidade-normal.mp4)**

## Lista de Componentes (BOM)
* 2x Transistores NPN BC546
* 2x Capacitores Eletrolíticos de 22 µF
* 2x LEDs de 5 mm
* 2x Resistores de 1 kΩ (polarização de base)
* 1x Resistor de 750 Ω e 1x Resistor de 240 Ω
* Placa de fenolite cobreada (5 cm × 5 cm), bateria de lítio e módulo carregador USB-C
