# Eletrônica Digital — Calculadora e Arquivos das Aulas

Repositório da disciplina **Eletrônica Digital (`CSECBJI.46`)** — 6º Período de Engenharia de Computação (IFF Campus Bom Jesus do Itabapoana), com os circuitos desenvolvidos no **Logisim 2.7.1** e a organização dos conteúdos por aula.

## Estrutura do Repositório

- `calculadora/` — Circuito principal da calculadora digital em Logisim (`calculadora.circ`), estruturado de forma modular para evolução ao longo do semestre.
- `aulas/` — Pastas organizadas por aula com resumos, tabelas-verdade e circuitos de apoio:
  - `aula-01-portas-logicas/` — Portas lógicas básicas (AND, OR, NOT, NAND, NOR, XOR, XNOR).
  - `aula-02-mapas-de-karnaugh/` — Simplificação booleana e Mapas de Karnaugh.
  - `aula-04-correcao/` — Exercícios e correções de álgebra booleana.
  - `aula-07-conversores/` — Conversores e circuitos combinacionais.
  - `aula-09-codificadores-e-decodificadores/` — Codificadores com prioridade e decodificadores.
  - `aula-12-subtracao/` — Subtração binária em complemento de 2.

## Calculadora (`calculadora/calculadora.circ`)

Circuito desenvolvido para **Logisim 2.7.1** contendo os seguintes subcircuitos:

1. **`meio_somador`**: soma dois bits ($A, B$) gerando Soma ($S = A \oplus B$) e Vai-Um ($C_{out} = A \cdot B$).
2. **`somador_completo`**: soma três bits ($A, B, C_{in}$) utilizando dois meios-somadores e uma porta OR.
3. **`somador_subtrator_4bits`**: unidade aritmética de 4 bits com seletor de operação (`Sub = 0` soma $A + B$; `Sub = 1` subtrai $A - B$ via complemento de 2, invertendo $B$ com portas XOR e injetando $C_{in} = 1$).
4. **`main`**: painel principal com entradas de 4 bits (`A`, `B`), seletor de operação (`Op`), displays hexadecimais e indicadores de `Carry/Borrow` e `Overflow`.

### Como executar

Abra o arquivo `calculadora/calculadora.circ` no Logisim 2.7.1:

```bash
java -jar logisim-generic-2-7-1.jar calculadora/calculadora.circ
```
