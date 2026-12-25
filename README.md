# Processador RISC-V RV32I: novas instruções e testes

Projeto em equipe da graduação em Engenharia da Computação no CIn-UFPE. A disciplina forneceu um processador de 32 bits com pipeline de 5 estágios que executava **8 instruções**. A equipe adicionou as outras **29**, chegando a **37 instruções do RV32I**, e testou o resultado em simulação e em uma placa FPGA DE2-115.

**Tecnologias:** SystemVerilog · ModelSim · Quartus · FPGA Intel Cyclone IV E · Assembly RISC-V · Python

## O que a equipe adicionou

| Grupo | Já vinha na base | Adicionadas |
|---|---|---|
| Operações entre registradores | `ADD` `SUB` `OR` `AND` `SLT` | `XOR` `SLL` `SRL` `SRA` `SLTU` |
| Operações com imediato | — | `ADDI` `ANDI` `ORI` `XORI` `SLTI` `SLTIU` `SLLI` `SRLI` `SRAI` |
| Leitura da memória | `LW` | `LB` `LH` `LBU` `LHU` |
| Escrita na memória | `SW` | `SB` `SH` |
| Desvios | `BEQ` | `BNE` `BLT` `BGE` `BLTU` `BGEU` |
| Saltos | — | `JAL` `JALR` |
| Imediato superior | — | `LUI` `AUIPC` |

Ficaram de fora `FENCE`, `ECALL` e `EBREAK`.

## Minha parte

- Instruções `XOR`, `SLL`, `SRL`, `SRA` e `SLTU` na ALU, com o programa de teste da etapa 01
- Testes detalhados de leitura e escrita na memória, desvios e saltos da etapa 02
- Correções no envio dos resultados da placa para o computador pela porta serial

## Testes

| Teste | O que cobre | Onde rodou |
|---|---|---|
| [`rtype.asm`](tests/etapa01/rtype.asm) | Operações entre registradores, com valores positivos e negativos | Simulação |
| [`I-B-J-Type.asm`](tests/etapa02/I-B-J-Type.asm) | Instruções da etapa 02 | Simulação e placa ([resultado](tests/etapa02/results.txt)) |
| [`load_store.asm`](tests/etapa02/load_store.asm) | Leitura e escrita por byte e meia palavra | Simulação ([valores esperados](tests/etapa02/load_store_esperado.md)) |
| [`branch_jump.asm`](tests/etapa02/branch_jump.asm) | Desvios e saltos, tomados e não tomados | Simulação ([valores esperados](tests/etapa02/branch_jump_esperado.md)) |

## Um problema que só aparecia na placa

Os testes passavam na simulação, mas a placa não enviava nada pela serial. A causa: o Quartus ignorava o arquivo com os valores iniciais da memória de dados, e a rotina de envio lia zeros no lugar das suas constantes. A solução foi gerar essas constantes com instruções `addi`, dentro do próprio programa.

Esse e outros quatro problemas, com causa e solução, estão no [relatório do projeto](docs/relatorio.md#problemas-encontrados-na-placa-e-soluções).

## Como funciona

```
 IF  →  ID  →  EX  →  MEM  →  WB
busca   lê     ALU e   lê ou    grava o
        regs.  desvios grava    resultado
```

- **Dependência entre instruções:** o resultado é adiantado para quem precisa dele (forwarding)
- **Leitura da memória seguida de uso:** o pipeline espera 1 ciclo
- **Desvio tomado ou salto:** as 2 instruções já buscadas são descartadas

## Como simular

Com o ModelSim no PATH, a partir da pasta `modelsim/`:

```bash
cp ../tests/etapa01/{program.hex,data.hex,golden.txt} .
vlib work
vlog -sv -suppress 7061 ../src/pl_pipe_pkg.sv ../src/pl_*.sv
vsim -c pl_cpu_tb -do "run -all; quit -f"
```

O resultado esperado é `PASS: saida corresponde ao golden.` A opção `-suppress 7061` é necessária no ModelSim 2020.1 por causa da inicialização da memória de dados, usada só na simulação.

O passo a passo para gravar na placa está no [relatório](docs/relatorio.md#como-reproduzir).

## Equipe

- Pedro Henrique de Melo Albuquerque ([PHMA-PEDRO](https://github.com/PHMA-PEDRO))
- Pedro Henrique Borges Ribeiro
- Diogo Dias ([diogodias0902](https://github.com/diogodias0902))

O processador-base foi fornecido pela disciplina, e o montador original (`assembler/assembler.py`) é de [Nathalia Barbosa](https://github.com/nathaliafab).
