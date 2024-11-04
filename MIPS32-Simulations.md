As simulações da arquitetura do MIPS32 tem o propósito didático de: apresentar as informações internas do microprocessador em nível de sinais digitais. Utilizando o software Logisim-Evolution, foram obtidos simuladores bastante próximos da arquitetura explorada por Patterson e Hennessy (2013). É importante ressaltar que no software Logisim-Evolution, cada componente (ULA, Banco de Registradores, Unidade de Controle) criado pelo autor podem ser acessados para sua visão interna, permitindo assim uma visão muito mais completa do nível de hardware de um microprocessador.


## MIPS 32 Bits Single Cycle

Esse projeto é uma versão do subconjunto de instruções da arquitetura MIPS apresentado anteriormente com funcionamento de ciclo único por instrução. Na figura abaixo, pode-se observar o caminho de dados dessa implementação.
 
![MIPS32SCycle](https://github.com/user-attachments/assets/1019b0b8-e8fa-488d-8b6f-b6610f81503b)

## MIPS 32 Bits Multicycle

Esse projeto é uma versão do subconjunto de instruções da arquitetura MIPS apresentado anteriormente com funcionamento de múltiplos ciclos por instrução. Na figura abaixo, pode-se observar o caminho de dados dessa implementação.
 
![MIPS32_Multicycle](https://github.com/user-attachments/assets/b26bfc20-cd24-439a-9fa9-19ad7ccb0ab1)

## MIPS 32 Bits Pipeline

Esse projeto é uma versão do subconjunto de instruções da arquitetura MIPS apresentado anteriormente com de paralelismo em nível de instrução (Pipeline). Na figura abaixo, pode-se observar o caminho de dados dessa implementação. Dentre as implementações, essa é a mais complexa, mas também é a que proporciona a maior compatibilidade com projetos de microprocessadores reais.
 
![MIPS32_Pipeline](https://github.com/user-attachments/assets/bb5dc648-7336-434a-b5aa-cfec1032ad75)