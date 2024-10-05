# Dropshipping

## Especificação de casos de uso

**Feito por:** Marcelo Luis Simone Lucas

---

## Caso de Uso – Devolução do Produto

| **Identificador**   | UC001 - Devolução do Produto  |
|---------------------|--------------------------------|
| **Nome**            | Devolução do Produto           |
| **Atores**          | **Primário:** Sistema E-commerce, Cliente, Fornecedor <br> **Secundário:** Instituição Financeira |
| **Sumário**         | O cliente inicia a devolução. O sistema processa a solicitação, notifica o fornecedor, onde recebe o produto devolvido e realiza uma análise que é enviada ao sistema. O reembolso é processado pela instituição financeira após a verificação do sistema. |
| **Complexidade**    | Média                          |
| **Regras de Negócio** | RN1, RN2, RN3            |
| **Pré-condições**   | 1. O Cliente deve estar logado na plataforma do site. <br> 2. O produto já deve ter sido entregue ao cliente. <br> |
| **Pós-condição**    | 1. O Sistema marca o pedido como devolvido. <br> 2. O Sistema gera uma transação de reembolso. <br> 3. O Sistema contabiliza a quantidade de pedidos devolvidos daquele item.|
| **Pontos de Inclusão** | - |
| **Pontos de Extensão** | - |

### Fluxo Principal:

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 1. O Cliente acessa o aplicativo. | 2. O sistema autêntica o login do cliente. |
| 3. O Cliente acessa o histórico de pedidos. | 4. O sistema exibe a lista de pedidos do cliente. |
| 5. O Cliente seleciona o pedido e clica na opção de devolução. | 6. O sistema exibe os critérios para devolução e verifica a disponibilidade. |
| 7. O Cliente confirma a devolução do pedido após o aceite do sistema. | 8. O sistema gera e exibe o Código de autorização de Devolução (RMA). |
| 9. O Cliente envia o produto de volta conforme as instruções fornecidas. | 10. O sistema notifica o fornecedor sobre a devolução pendente e atualiza o status de devolução como "aguardando entrega". |
| 11. O fornecedor recebe o produto devolvido e confirma o recebimento no sistema.  | 12. O sistema atualiza o status da devolução após a confirmação do recebimento do produto pelo fornecedor. |
| 13. O Fornecedor realiza uma analise da condição do produto e envia ao sistema | 14. O sistema processa a análise do produto conforme as regras definidas, o sistema autoriza o reembolso e solicita à instituição financeira a emissão da transação.|
| 15. A instituição financeira processa o estorno e envia essas informações ao sistema. | 16. O sistema notifica o cliente com a previsão do reembolso e o método de recebimento. |
| 17. O Cliente recebe o reembolso conforme o informado pelo sistema. |  |  


### Fluxos Alternativos:

- **Fluxo Alternativo – Passo 5:** Fora do prazo permitido.

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 5. O Cliente seleciona o pedido e clica na opção de devolução. | 6. O sistema analise e identifica que o prazo de devolução foi ultrapassado. |
|  | 7. O sistema exibe uma mensagem ao cliente, informando que a devolução não é permitida devido ao prazo expirado. |
| 8. O cliente não consegue prosseguir com a devolução. |  |

- **Fluxo Alternativo – Passo 13:** Produto Não Está nas Condições para Devolução

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 13. O fornecedor realiza uma análise da condição do produto e envia os resultados ao sistema. | 14. O sistema processa a análise do produto conforme as regras definidas, o sistema não autoriza o reembolso e atualiza o status de devolução como "devolução rejeitada". |
|  | 15. O sistema exibe ao cliente o motivo da rejeição, incluindo as evidências fornecidas pelo fornecedor. |
|  | 16. O sistema exibe ao fornecedor as instruções sobre como enviar o produto de volta ao cliente e atualiza o status de acompanhamento para "pendente envio". |
| 17. O fornecedor envia o produto de volta ao cliente. | 18. O sistema atualiza o status de acompanhamento para "produto enviado". |
|  | 19. O sistema atualiza o status de acompanhamento quando o cliente recebe o produto. |
|  | 20. O sistema atualiza o status de devolução como "encerrado". |

### Fluxos de Exceção:

- **Fluxo de Exceção – Passo 2:** Erro no sistema ao processar a devolução.

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 2. O Cliente clica na opção de devolução. | 3. O sistema encontra um erro ao processar a solicitação. |
| | 4. O sistema exibe uma mensagem pedindo para tentar novamente. |

## **Protótipo da funcionalidade**

<div align="center">
  <img src="https://github.com/user-attachments/assets/934a5b75-4b3f-4985-b3ec-9c70ef0f2ae1" alt="imagem_2024-09-21_181611150" width="350px">
</div>

