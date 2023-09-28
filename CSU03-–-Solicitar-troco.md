|Caso de Uso| |
|--------|---------|
|**Identificador**|CSU03|
|**Nome**|Solicitar troco|
| **Atores** | Cliente |
| **Sumário** | O troco é devolvido. Vale ressaltar que o troc também é em nota de papel-moeda. |  
| **Complexidade**  | Fácil | 
| **Regras de Negócio** | N/D |  
| **Pré-condições** | É necessário a máquina possuir dinheiro suficiente para realizar a troca do dinheiro restante. | 
| **Pós-condições** | O valor em nota de papel-moeda é devolvido e o salfo disponível é zerado. | 
| **Pontos de Inclusão** | N/D | 
| **Pontos de Extensão** | N/D | 

| **Fluxo Principal** ||
|--------|---------|
| **Ações do Ator** | **Ações do Sistema** |
| 1. O cliente solicita a devolução do saldo restante como troco. |                      |
|| 2. O sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda |
|| 3. O sistema informa o saldo atual. Caso de Uso é encerrado. |
