

**Dropshipping**

Especificação de Requisitos de Software 

Versão 1.1 

Especificação do Cenário – Devolução

Feito por: Marcelo Lucas - Ra: 10332213

**Caso de Uso – Devolução**

| Identificador | UC002 |
| :---- | :---- |
| Nome | Devolução do produto |
| Atores | Sistema E-commerce, Cliente, Fornecedor, Instituição financeira. |
| Sumário |  O cliente inicia a devolução, o sistema processa a solicitação e notifica o fornecedor, que recebe o produto devolvido. O reembolso é então processado pelo sistema.  |
| Complexidade | Média |
| Regras de Negócio | R1, R2, R3 |
| Pré-condições | 1 – Cliente deve estar logado na plataforma do Site 2 – O produto já deve ter sido entregue ao cliente. 3 – O Prazo de devolução deve respeitar o prazo das políticas da empresa. |
| Pós-condição |  O Pedido vai ser marcado como devolvido no sistema. O Fornecedor recebe o produto O Cliente recebe a emissão do reembolso. O Sistema contabiliza a quantidade de pedidos devolvidos daquele item em específico |

**Fluxo Principal**:

| Fluxo Principal |  |
| ----- | ----- |
| Ações do Ator | Ações do Sistema |
| 1. O Cliente acessa o site | 2. Sistema autêntica o login do cliente |
| 3. O cliente faz o acesso ao histórico de pedidos. | 4. Sistema mostra o total de pedidos |
| 5. O Cliente seleciona o Pedido e clica na opção devolução | 6. O sistema exibe os critérios e verifica a disponibilidade para a devolução. |
| 7. Cliente confirma a devolução do pedido após o aceite do Sistema. | 8. O Sistema gera o Código de autorização de devolução (RMA) |
| 9. O Cliente envia o produto de volta conforme as instruções fornecidas. | 10. O sistema notifica o fornecedor sobre a devolução pendente. |
| 11. O Fornecedor recebe o produto devolvido. | 12. O Sistema atualiza o status da devolução pendente. |
| 13. O Fornecedor analisa o produto devolvido. | 14. O Sistema atualiza o status da devolução após a confirmação do recebimento. |
| 15. O Fornecedor autoriza o reembolso | 16. O Sistema informa a instituição financeira do reembolso |
| 17. Instituição financeira emite reembolso | 18. O cliente é notificado com a data de previsão e o método de recebimento. |

**Regras de Negócio Casos de Uso**

| Número | Regra de Negócio |
| :---- | :---- |
| RN1 | Prazo de devolução: O Cliente deve solicitar a devolução dentro do prazo de 7 dias, ou 90 dias para defeito |
| RN2 | Condição de produto: O produto precisa estar nas condições em que foi entregue ao cliente. |
| RN3 | Processamento do reembolso: Existem 10 dias úteis após a confirmação do recebimento do produto devolvido pelo fornecedor. |

