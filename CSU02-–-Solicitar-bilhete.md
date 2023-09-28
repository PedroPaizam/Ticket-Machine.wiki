|Caso de Uso| |
|--------|---------|
|**Identificador**|CSU02|
|**Nome**|Solicitar bilhete|
| **Atores** | Cliente |
| **Sumário** | Um único bilhete de transporte é impresso |  
| **Complexidade**  | Fácil | 
| **Regras de Negócio** | N/D |  
| **Pré-condições** | É necessário que a máquina possua o bilhete para ser possível a solicitação do mesmo, | 
| **Pós-condições** | Um bilhete é impresso e seu valor é debitado do saldo disponível | 
| **Pontos de Inclusão** | N/D | 
| **Pontos de Extensão** | N/D | 



| **Fluxo Principal** ||
|--------|---------|
| **Ações do Ator** | **Ações do Sistema** |
|1. O cliente solicita impressão do bilhete de transporte. | |
|| 2. O sistema verifica o saldo e emite o bilhete. |
|| 3. O sistema debita o valor do bilhete do saldo do cliente. |
|| 4. O sistema informa o saldo atual do cliente. Caso de uso é encerrado. |



| **Fluxo Exceção 1: 3a. Sistema não valida a nota de papel-moeda.** ||
|--------|---------|
| **Ações do Ator** | **Ações do Sistema** |
|| 1. O sistema informa que o saldo é insuficiente. |
|| 2. Volta ao passo 3 do Fluxo Principal. |