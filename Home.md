# TICKET MACHINE
## Integrantes:<br>
Gustavo Miranda de Oliveira - 22.121.091-7<br>
João Victor da Silva Paula  - 22.121.098-2
<br>
## Sobre<br>
As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.<br>

|Ator|Descrição|
|----|----|
|Cliente|Usuário da máquina de vender bilhete|
## Diagramas de Casos de Uso<br>
![diagramaCasoUso](https://github.com/user-attachments/assets/464d6b45-ef84-4b1b-bc03-7d52fb6ad25a)
## Especificação dos Casos de Uso<br>
CSU01 - Inserir dinheiro<br>
<table> <tr> <th>Identificador</th> <td>CSU01</td> </tr> <tr> <th>Nome</th> <td>Inserir dinheiro</td> </tr> <tr> <th>Atores</th> <td>Cliente</td> </tr> <tr> <th>Sumário</th> <td>Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.</td> </tr> <tr> <th>Complexidade</th> <td>Médio</td> </tr> <tr> <th>Regras de Negócio</th> <td>N/D</td> </tr> <tr> <th>Pré-condições</th> <td>Necessário inserir um valor válido dentre as notas 100, 50, 20, 10, 5 e/ou 2.</td> </tr> <tr> <th>Pós-condição</th> <td>O valor inserido é adicionado ao saldo total disponível.</td> </tr> <tr> <th>Pontos de Inclusão</th> <td>N/D</td> </tr> <tr> <th>Pontos de Extensão</th> <td>N/D</td> </tr> <tr> <th>Fluxo Principal</th> <td> <ol> <li>O Cliente insere uma nota de papel-moeda.</li> <li>O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.</li> <li>O Sistema valida a nota de papel-moeda inserida.</li> <li>O Sistema adiciona o valor ao saldo disponível.</li> <li>O Sistema informa que a nota de papel-moeda foi aceita.</li> <li>O sistema informa o saldo atual. Caso de Uso é encerrado.</li> </ol> </td> </tr> <tr> <th>Fluxo de Exceção 1</th> <td> <ol> <li>O Sistema não valida a nota de papel-moeda.</li> <li>O Sistema devolve a nota de papel-moeda.</li> <li>Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota é inválida.</li> <li>O Cliente retira a nota de papel-moeda.</li> <li>Volta ao passo 6 do Fluxo Principal.</li> </ol> </td> </tr> </table><br>
CSU02 – Solicitar bilhete<br>
<br><table> <tr> <th>Identificador</th> <td>CSU02</td> </tr> <tr> <th>Nome</th> <td>Solicitar bilhete</td> </tr> <tr> <th>Atores</th> <td>Cliente</td> </tr> <tr> <th>Sumário</th> <td>Um único bilhete de transporte é impresso.</td> </tr> <tr> <th>Complexidade</th> <td>Fácil</td> </tr> <tr> <th>Regras de Negócio</th> <td>N/D</td> </tr> <tr> <th>Pré-condições</th> <td>Necessário ter saldo.</td> </tr> <tr> <th>Pós-condição</th> <td>Um bilhete é impresso e seu valor é debitado do saldo disponível.</td> </tr> <tr> <th>Pontos de Inclusão</th> <td>N/D</td> </tr> <tr> <th>Pontos de Extensão</th> <td>N/D</td> </tr> <tr> <th>Fluxo Principal</th> <td> <ol> <li>O Cliente solicita impressão do bilhete de transporte.</li> <li>O Sistema verifica o saldo e emite o bilhete.</li> <li>O sistema informa o saldo atual. Caso de Uso é encerrado.</li> </ol> </td> </tr> <tr> <th>Fluxo de Exceção 1</th> <td> <ol> <li>O saldo é insuficiente para emissão do bilhete.</li> <li>O Sistema informa que o saldo é insuficiente.</li> <li>Volta ao passo 3 do Fluxo Principal.</li> </ol> </td> </tr> </table><br>
CSU03 – Solicitar troco<br>
<table> <tr> <th>Identificador</th> <td>CSU03</td> </tr> <tr> <th>Nome</th> <td>Solicitar troco</td> </tr> <tr> <th>Atores</th> <td>Cliente</td> </tr> <tr> <th>Sumário</th> <td>O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda.</td> </tr> <tr> <th>Complexidade</th> <td>Fácil</td> </tr> <tr> <th>Regras de Negócio</th> <td>N/D</td> </tr> <tr> <th>Pré-condições</th> <td>Necessário ter saldo para solicitar o troco</td> </tr> <tr> <th>Pós-condição</th> <td>O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado.</td> </tr> <tr> <th>Pontos de Inclusão</th> <td>N/D</td> </tr> <tr> <th>Pontos de Extensão</th> <td>N/D</td> </tr> <tr> <th>Fluxo Principal</th> <td> <ol> <li>O Cliente solicita devolução do saldo restante como troco.</li> <li>O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda.</li> <li>O Sistema zera o valor do saldo.</li> <li>O sistema informa o saldo atual. Caso de Uso é encerrado.</li> </ol> </td> </tr> </table><br>

### Diagrama de Classes<br>
Diagrama de Classe Principal<br>
![diagramaClassePrincipal](https://github.com/user-attachments/assets/6022e500-c1b0-4689-a6bf-3cecb9fdbb13)
<br>
Diagrama de Classe Interação<br>
![diagramaClasseInteracao](https://github.com/user-attachments/assets/44ef3366-61da-4905-90a1-ce52b2097134)
<br>
### Diagrama de Sequência<br>
Solicitar Bilhete<br>
![diagramaSequenciaSolicitarBilhete](https://github.com/user-attachments/assets/59816200-a4e5-42d4-9ea4-2bcc9b282964)<br>
Solicitar Troco<br>
![diagramaSequenciaSolicitarTroco](https://github.com/user-attachments/assets/d43fd1bc-cd12-4552-bfed-b4fc3397aa57)<br>
Inserir Dinheiro<br>
![diagramSequenciaInserirDinheiro](https://github.com/user-attachments/assets/bedac72f-3167-4f61-974a-507d784e04b2)<br>
