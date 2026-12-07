# Atividade prática: controle de ocupação de um estacionamento setorizado

Sistema síncrono com quatro setores de 4 bits (0 a 15), entrada e saída com detecção de overflow e underflow, consulta em dois displays, barreiras, histórico dos quatro últimos eventos e LEDs de erro. Circuito: [problema-2-estacionamento.circ](problema-2-estacionamento.circ) (Logisim 2.7.1), testado no próprio motor do Logisim: codificador nas 16 combinações, consulta de 0 a 15, 128 casos de soma e subtração e os cenários 41 a 45.

## Como usar no Logisim

1. Abrir o `.circ` e usar a ferramenta de dedo. Os pinos começam em 0.
2. Com `EN_DOC` a `EN_SER` em 0, dar um pulso em `CLK` (0, 1, 0): zera os setores e os erros. Depois colocar os quatro `EN` em 1.
3. Escolher o setor (`S0` a `S3`), a quantidade (`P0` a `P3`) e a operação (`M1 M0`).
4. Dar **um** pulso em `CLK`. As entradas são níveis: cada nova borda repete a operação.

## Visão geral (itens 1, 39 e 40)

```mermaid
flowchart LR
    S[S0 a S3] --> COD[Codificador 4:2]
    P[P0 a P3] --> QTD[Quantidade]
    COD -- SEL --> MUX[MUX 4:1 de leitura]
    REG[4 registradores de setor] --> MUX
    MUX --> AS[Somador/subtrator]
    QTD --> AS
    M[M1 M0 e EN] --> CTRL[Controle]
    AS -- Cout --> CTRL
    AS --> DMX[DEMUX 1:4] --> REG
    CTRL -- escrita --> REG
    CTRL -- barreiras --> BAR[Decodificadores 2:4]
    CTRL -- carga --> HIST[Histórico H0 a H3]
    CTRL -- erros --> LED[Flip-flops e LEDs]
    MUX --> BCD[Binário para BCD] --> SEG[2 displays de 7 segmentos]
```

![](imagens/00-principal-consulta-11.png)

| Entradas | Função |
|---|---|
| `S0` a `S3` | sensores dos setores Docentes, Estudantes, Visitantes e Serviço |
| `P0` a `P3` | porte do veículo (1 a 4 unidades) |
| `M1 M0` | 00 consulta, 01 entrada, 10 saída, 11 inválida |
| `EN_DOC`, `EN_EST`, `EN_VIS`, `EN_SER` | 0 reinicializa o setor; 1 habilita |
| `CLK` | borda de subida atualiza registradores e flip-flops |

| Saídas e sinais internos | Função |
|---|---|
| `SEL` | código do setor (seleção de MUX, DEMUX e decodificadores) |
| `OC_DOC` a `OC_SER` | ocupação armazenada |
| `WE_DOC` a `WE_SER` | habilitação de escrita |
| `ENT_*`, `SAI_*` | barreiras de entrada e de saída |
| `LOAD_H` | carga do histórico (evento válido) |
| `OVF_*`, `UNF_*` | estados de erro (LEDs) |
| `H0` a `H3` | histórico, 3 bits cada (`Hn_2 Hn_1 Hn_0`) |
| `DZa` a `DZg`, `DUa` a `DUg` | segmentos da dezena e da unidade |
| `CONS` (interno) | controle dos displays |
| `EN'` de cada setor (interno) | reinicialização e limpeza dos erros |

## 1. Codificador com prioridade 4 para 2 (itens 2 e 3)

| S3 | S2 | S1 | S0 | A1 | A0 | V |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 0 | 1 | X | 0 | 1 | 1 |
| 0 | 1 | X | X | 1 | 0 | 1 |
| 1 | X | X | X | 1 | 1 | 1 |

$A_1 = S_3 + S_2$, $A_0 = S_3 + \overline{S_2}\,S_1$, $V = S_3+S_2+S_1+S_0$. O `V` distingue "nenhum sensor" de "Docentes" (os dois dão 00): sem ele não há operação nem exibição.

![](imagens/codificador-prioridade.png)

## 2. Bloco de quantidade (itens 4 e 5)

| Botão ativo | Q3 Q2 Q1 Q0 | VP |
|---|---|---|
| nenhum | 0000 | 0 |
| P0 (motocicleta) | 0001 | 1 |
| P1 (automóvel) | 0010 | 1 |
| P2 (van) | 0011 | 1 |
| P3 (serviço grande) | 0100 | 1 |

$Q_0 = \overline{P_3}(P_2 + \overline{P_1}P_0)$, $Q_1 = \overline{P_3}(P_2+P_1)$, $Q_2 = P_3$, $Q_3 = 0$. O enunciado não diz o que fazer com dois botões juntos: **vale o maior porte**. Sem botão (`VP = 0`) não há evento.

![](imagens/bloco-quantidade.png)

## 3. Banco de registradores, controle e reinicialização (itens 6 a 10)

São quatro cópias do subcircuito `setor`, cada uma com um registrador de 4 bits e dois flip-flops D de erro.

- Dado: $D_i = novo_i \cdot EN_x$. Com `EN_x = 0` entra 0000.
- Carga: $LOAD_x = WE_x + \overline{EN_x}$.
- **Prioridade (item 10):** a reinicialização vence qualquer operação porque `EN_x = 0` força o dado a zero e a carga a 1; além disso o controle exige `EN_SEL = 1` para qualquer evento. Ela é **síncrona**: acontece na próxima borda, como o resto do projeto.
- `EN_SEL` sai de um MUX 4:1 de 1 bit que escolhe o `EN` do setor selecionado.

![](imagens/setor.png)

## 4. Leitura, somador/subtrator e controle (itens 11, 12, 18 a 20)

O MUX 4:1 de 4 bits, selecionado por `SEL`, entrega o valor atual ao somador/subtrator e ao bloco de consulta.

O somador/subtrator usa quatro somadores completos ($S = A \oplus B \oplus C_{in}$, $C_{out} = AB + C_{in}(A \oplus B)$). Na saída (`SUB = 1`) cada bit de B é invertido por XOR e $C_{in} = 1$, o complemento de 2. Como os valores não têm sinal:

- **Overflow** (soma maior que 15): `Cout = 1` na entrada.
- **Underflow** (retirar mais do que há): `Cout = 0` na saída, isto é, houve empréstimo.

![](imagens/somador-completo.png)
![](imagens/somador-subtrator-4bits.png)

Equações do controle, com $ENT = \overline{M_1}M_0$, $SAI = M_1\overline{M_0}$ e $OK = V \cdot VP \cdot EN_{SEL}$:

| Sinal | Expressão |
|---|---|
| `CONS` | $\overline{M_1}\,\overline{M_0}\,V$ |
| `SUB` | $SAI$ |
| `OVF` | $ENT \cdot OK \cdot C_{out}$ |
| `UNF` | $SAI \cdot OK \cdot \overline{C_{out}}$ |
| `VAL_ENT` | $ENT \cdot OK \cdot \overline{C_{out}}$ |
| `VAL_SAI` | $SAI \cdot OK \cdot C_{out}$ |
| `EVENTO` | $VAL_{ENT} + VAL_{SAI}$ |

![](imagens/controle-operacao.png)

## 5. Atualização, escrita e barreiras (itens 21 a 27)

- O **DEMUX 1:4 de 4 bits** leva o resultado ao setor selecionado.
- Um **decodificador 2:4** habilitado por `EVENTO` gera `WE_x`. Consulta, operação inválida, overflow, underflow e setor desabilitado não geram `EVENTO`, então o valor anterior se mantém.
- Um decodificador 2:4 habilitado por `VAL_ENT` gera `ENT_*`; outro, habilitado por `VAL_SAI`, gera `SAI_*`. São saídas combinacionais: ficam ativas enquanto a operação válida está aplicada, e no máximo uma por vez.

## 6. Consulta, BCD e displays (itens 12 a 17)

O valor exibido é o do MUX multiplicado por `EN_SEL` (setor desabilitado mostra 00). Fora da consulta os displays ficam apagados.

| Binário | Decimal | Dezena BCD | Unidade BCD |
|---|---|---|---|
| 0000 | 0 | 0000 | 0000 |
| 0001 | 1 | 0000 | 0001 |
| 0010 | 2 | 0000 | 0010 |
| 0011 | 3 | 0000 | 0011 |
| 0100 | 4 | 0000 | 0100 |
| 0101 | 5 | 0000 | 0101 |
| 0110 | 6 | 0000 | 0110 |
| 0111 | 7 | 0000 | 0111 |
| 1000 | 8 | 0000 | 1000 |
| 1001 | 9 | 0000 | 1001 |
| 1010 | 10 | 0001 | 0000 |
| 1011 | 11 | 0001 | 0001 |
| 1100 | 12 | 0001 | 0010 |
| 1101 | 13 | 0001 | 0011 |
| 1110 | 14 | 0001 | 0100 |
| 1111 | 15 | 0001 | 0101 |

Com $T = B_3(B_2+B_1)$ (valor maior ou igual a 10): dezena $= 000T$; $U_3 = B_3\overline{T}$, $U_2 = B_2(\overline{T}+B_1)$, $U_1 = B_1 \oplus T$, $U_0 = B_0$.

![](imagens/binario-para-bcd.png)

Decodificador BCD 8421 para 7 segmentos (1 = segmento aceso; de 10 a 15 são condições irrelevantes; `EN = 0` apaga tudo):

| Dígito | D3 D2 D1 D0 | a | b | c | d | e | f | g |
|---|---|---|---|---|---|---|---|---|
| 0 | 0000 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0001 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 0010 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 0011 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0100 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 0101 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 6 | 0110 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 7 | 0111 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 1000 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 9 | 1001 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |


$a = D_3 + D_1 + D_2D_0 + \overline{D_2}\,\overline{D_0}$

$b = \overline{D_2} + \overline{D_1}\,\overline{D_0} + D_1D_0$

$c = D_2 + \overline{D_1} + D_0$

$d = D_3 + \overline{D_2}\,\overline{D_0} + \overline{D_2}D_1 + D_1\overline{D_0} + D_2\overline{D_1}D_0$

$e = \overline{D_2}\,\overline{D_0} + D_1\overline{D_0}$

$f = D_3 + \overline{D_1}\,\overline{D_0} + D_2\overline{D_1} + D_2\overline{D_0}$

$g = D_3 + D_2\overline{D_1} + \overline{D_2}D_1 + D_1\overline{D_0}$

![](imagens/decodificador-7seg.png)
![](imagens/exibicao.png)

## 7. Histórico (itens 28 a 34)

Quatro registradores de 3 bits em série, com o mesmo clock e a mesma carga (`EVENTO`). Código: bit 2 = tipo (`M1`: 0 entrada, 1 saída), bits 1 e 0 = `SEL`.

| Registrador | Recebe na borda com evento válido | Conteúdo |
|---|---|---|
| H0 | código do novo evento | mais recente |
| H1 | H0 anterior | 2º mais recente |
| H2 | H1 anterior | 3º mais recente |
| H3 | H2 anterior (o antigo H3 se perde) | 4º mais recente |

| Evento | Docentes | Estudantes | Visitantes | Serviço |
|---|---|---|---|---|
| Entrada | 000 | 001 | 010 | 011 |
| Saída | 100 | 101 | 110 | 111 |

**Evento inválido (item 33):** `EVENTO = 0`, a carga fica desligada e os quatro registradores mantêm o valor, mesmo com o clock pulsando. Limitação: o histórico começa em 000, igual ao código de "entrada de Docentes"; um quarto bit de validade resolveria, mas o enunciado pede 3 bits.

![](imagens/historico.png)

## 8. LEDs de erro (itens 35 a 38)

Cada setor tem um flip-flop D para overflow e outro para underflow, com um LED cada.

$D_{OVF} = (Q_{OVF} + OVF \cdot sel_x)\cdot EN_x$ e o mesmo para underflow.

- **Armazenamento:** o próprio flip-flop; a realimentação de `Q` mantém o LED aceso.
- **Limpeza:** `EN_x = 0` zera o flip-flop na borda.
- **Interpretação adotada:** o erro permanece até a reinicialização do setor, que é a única limpeza citada no enunciado. Se o professor quiser que uma operação válida também apague, basta multiplicar a realimentação por $\overline{WE_x}$.

## 9. Cenários pedidos (itens 41 a 45)

**41. S2 e S0 juntos, P1, entrada, Visitantes com 0110, `EN_VIS = 1`.** O codificador escolhe S2: `SEL = 10`. Quantidade 0010. Soma 0110 + 0010 = 1000 com `Cout = 0`, então é válida: só `ENT_VIS` acende e `WE_VIS = 1`. Na borda, Visitantes passa a 1000 e H0 recebe 010; o restante do histórico se desloca.

**42. S1, `M1M0 = 00`, Estudantes com 1011.** `SEL = 01` e `CONS = 1`. Para 1011, $T = 1$: dezena 0001 e unidade 0001. Os dois displays acendem os segmentos b e c e mostram **11**. Não há escrita, barreira nem histórico.

**43. Serviço com 1110, P3, entrada, `EN_SER = 1`.** 1110 + 0100 = 1 0010: `Cout = 1`, overflow. `EVENTO = 0`: o registrador continua em 1110, nenhuma barreira abre e o histórico não muda. Na borda acende o LED de overflow de Serviço.

**44. Docentes com 0010, P2, saída, `EN_DOC = 1`.** Subtração por complemento de 2: 0010 + 1100 + 1 = 0 1111. `Cout = 0`, underflow. O registrador continua em 0010, sem barreira e sem histórico; acende o LED de underflow de Docentes.

**45. Estudantes com 1001, saída, P0, mas `EN_EST = 0`.** `EN_SEL = 0`, logo `OK = 0`: não há evento, erro, barreira nem histórico. No setor, `D = 0000` e `LOAD = 1`: na borda Estudantes vai a 0000 e os LEDs do setor se apagam. O resultado 1000 calculado pelo subtrator é descartado.

## Interpretações adotadas

- LEDs de erro só apagam na reinicialização.
- Com dois botões de porte juntos, vale o maior.
- Displays apagados fora da consulta.
- Reinicialização síncrona (na borda), não imediata.
