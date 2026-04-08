# CPU 8 bits

<img src="CPU_img.png">

## Sobre

O projeto é uma CPU de arquitetura simplificada de 8 bits, capaz de buscar, decodificar e executar instruções armazenadas sequencialmente em memória. O circuito foi desenvolvido no software [Digital](https://github.com/hneemann/Digital) e implementa os ciclos de busca e execução de forma automática, sincronizada por clock.

## Vídeo de apresentação

[![Apresentação](https://img.youtube.com/vi/4uVipL0Skt4/0.jpg)](https://youtu.be/4uVipL0Skt4)

## Componentes

### Contador (Program Counter)
Incrementa automaticamente a cada pulso de clock, apontando para o próximo endereço de instrução na memória. Funciona como o PC (Program Counter) da arquitetura.

### EEPROM (x2)
Memórias responsáveis por armazenar as instruções. O primeiro EEPROM contém as instruções de operação, enquanto o segundo guarda as instruções do operando. 

### ALU (Unidade Lógica e Aritmética)
Construída manualmente a partir de portas lógicas e circuitos aritméticos. Suporta as seguintes operações:

| Sel(AC) | Operação |
|---------|----------|
| 000 | Soma |
| 001 | Subtração |
| 010 | Multiplicação |
| 011 | Divisão |
| 100 | Shift lógico |
| 101 | NAND |
| 110 | XOR |

Para multiplicação e divisão, o resultado de 16 bits é dividido entre dois registradores:
- **AC** recebe os 8 LSB (multiplicação) ou o resto (divisão)
- **MQ** recebe os 8 MSB (multiplicação) ou o quociente (divisão)

### Registradores (x2)
- **Reg AC** — armazena o resultado principal da ALU e realiza o feedback para a próxima operação
- **Reg MQ** — armazena o resultado secundário (quociente ou MSB da multiplicação)

## Ciclo de operação

```
1. FETCH:   Contador envia endereço → EEPROM retorna instrução de 13 bits
2. DECODE:  Splitter separa os 5 bits em Sel(AC) e Sel(MQ)
3. EXECUTE: ALU opera sobre AC (feedback) e N → resultado vai para Reg AC e Reg MQ
4. UPDATE:  Reg AC atualiza o acumulador → serve de entrada para a próxima instrução
```

## Como executar

1. Baixe o [Digital](https://github.com/hneemann/Digital/releases)
2. Clone este repositório
3. Abra o arquivo `CPU.dig` no Digital
4. Clique em **Simulation → Start**
5. Use o botão de clock para avançar manualmente ou ative o clock automático