# CAOS

O projeto CAOS (Computer Architecture and Organization Simulations) busca proporcionar simulações dos conceitos apresentados pelo livro-texto utilizado na disciplina de Arquitetura de Computadores (BSI1105), com o principal enfoque em simulações didáticas de microprocessadores. Atualmente, é utilizado um subconjunto de instruções da arquitetura MIPS comportando as seguintes instruções:


| Instrução | Formato | Opcode/funct |
|-----------|---------|--------------|
| add       | R       | 0/20 (hex)         |
| sub       | R       | 0/22 (hex)         |
| and       | R       | 0/24 (hex)         |
| or        | R       | 0/25 (hex)         |
| nand      | R       | 0/26 (hex)         |
| nor       | R       | 0/27 (hex)         |
| slt       | R       | 0/2a (hex)         |
| addi      | I       | 8    (hex)         |
| lw        | I       | 23   (hex)         |
| sw        | I       | 2b   (hex)         |
| beq       | I       | 4    (hex)         |
| j         | J       | 2    (hex)         |
***

Os projetos desenvolvidos até o momento são:

* [MIPS Single Cycle](https://github.com/iagoggurgel/MIPSasmExamples/wiki/MIPS32-Simulations#mips-32-bits-single-cycle)
* [MIPS Multicycle](https://github.com/iagoggurgel/MIPSasmExamples/wiki/MIPS32-Simulations#mips-32-bits-multicycle)
* [MIPS Pipeline](https://github.com/iagoggurgel/MIPSasmExamples/wiki/MIPS32-Simulations#mips-32-bits-pipeline)