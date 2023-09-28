| **Atores** | Cliente |
|--------|---------|
| **Sumário** | Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda |  
| **Complexidade**  | Médio | 
| **Regras de Negócio** | N/D |  
| **Pré-condições** | N/D | 
| **Pós-condições** | O valor inserido é adicionado ao saldo total disponível | 
| **Pontos de Inclusão** | N/D | 
|**Pontos de Extensão** | N/D | 

| **Fluxo Principal** |---------------------------------------------|
| **Ações do Ator** | **Ações do Sistema** |
| 1. O cliente insere uma nota de papel-moeda | --------------------------------------------- |
|---------------------------------------------| 2. O sistema mostra uma mensagem informando para o cliente aguardar alguns instantes. |
|---------------------------------------------| 3. O sistema valida a nota de papel-moeda inserida.                                   |
|---------------------------------------------| 4. O sistema adiciona o valor ao saldo disponível.                                    |
|---------------------------------------------| 5. O sistema informa que a nota de papel-moeda foi aceita.                            |
|---------------------------------------------| 6. O sistema informa o saldo atual do usuário. Caso de Uso encerrado.                 |

| **Fluxo Exceção 1: 3a. Sistema não valida a nota de papel-moeda.** |
| **Ações do Ator** | **Ações do Sistema** |
|---------------------------------------------| 1. O sistema devolve a nota de papel-moeda.                                           |
|---------------------------------------------| 2. Enquanto o cliente não retirar a nota de papel-moeda, o sistema informa que a nota de papel-moeda é inválida.                                     |
| 3. O cliente retira a nota de papel-moeda   |---------------------------------------------------------------------------------------|
|---------------------------------------------| 4. Volta ao passo 6 do Fluxo Principal.                                               |
