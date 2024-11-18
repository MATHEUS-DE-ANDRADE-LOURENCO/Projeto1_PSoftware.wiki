# Dropshipping

## Especificação de Casos de Uso

**Feito por:** Marcelo Luis Simone Lucas

---

## Caso de Uso – Devolução do Produto

| **Identificador**   | UC001 - Devolução do Produto  |
|---------------------|-------------------------------|
| **Nome**            | Devolução do Produto          |
| **Atores**          | **Primário:** Sistema E-commerce, Cliente, **Secundário:** Instituição Financeira, SistemaFiscal, EntregadoraParceira, Fornecedor |
| **Sumário**         | O cliente inicia a devolução; o sistema processa a solicitação e notifica o fornecedor, que recebe o produto e realiza uma análise. Após a verificação do sistema, o reembolso é processado pela instituição financeira. |
| **Complexidade**    | Alta                         |
| **Regras de Negócio** | RN1, RN2, RN3               |
| **Pré-condições**   | 1. O Cliente deve estar logado na plataforma do site. <br> 2. O produto já deve ter sido entregue ao cliente. <br> |
| **Pós-condição**    | 1. O Sistema marca o pedido como devolvido. <br> 2. O Sistema gera uma transação de reembolso. <br> 3. O Sistema contabiliza a quantidade de pedidos devolvidos daquele item. |

### Fluxo Principal:

| **Ações do Ator**   | **Ações do Sistema**                                                                                     |
|---------------------|---------------------------------------------------------------------------------------------------------|
| 1. O Cliente acessa o aplicativo.                 | 2. O sistema autentica o login do cliente.                                                                     |
| 3. O Cliente acessa o histórico de pedidos.       | 4. O sistema exibe a lista de pedidos do cliente.                                                              |
| 5. O Cliente seleciona o pedido e clica na opção de devolução. | 6. O sistema exibe os critérios para devolução e verifica a disponibilidade.                                     |
| 7. O Cliente confirma a devolução do pedido após o aceite do sistema. | 8. O sistema gera o Código de Autorização de Devolução (RMA) e solicita o agendamento da entrega ao ambiente do fornecedor responsável. |
| 9. O Cliente entrega o produto para o entregador conforme as instruções fornecidas. | 10. O Entregador confirma a coleta do produto no sistema.              |
| 11. O sistema atualiza o status da devolução para "Produto em transporte" e notifica o fornecedor. | 12. O Entregador entrega o produto ao fornecedor e confirma a entrega no sistema. |
| 13. O sistema atualiza o status de devolução para "Aguardando análise do fornecedor".                           |
| 14. O Fornecedor realiza uma análise da condição do produto e envia ao sistema. | 15. O sistema processa a análise do produto conforme as regras definidas, válida o ajuste da NotaFiscal com o SistemaFiscal do governo e solicita à emissão do reembolso há instituição financeira. |
| 16. A instituição financeira processa o estorno e envia essas informações ao sistema.  | 17. O sistema notifica o cliente com a previsão do reembolso e o método de recebimento.                         |
| 18. O Cliente recebe o reembolso conforme o informado pelo sistema.  |   |  

### Fluxos Alternativos:

- **Fluxo Alternativo – Passo 5:** Fora do prazo permitido.

| **Ações do Ator** | **Ações do Sistema**                                                                                     |
|-------------------|---------------------------------------------------------------------------------------------------------|
| 5. O Cliente seleciona o pedido e clica na opção de devolução. | 6. O sistema analisa e identifica que o prazo de devolução foi ultrapassado.                                     |
|                    | 7. O sistema exibe uma mensagem ao cliente, informando que a devolução não é permitida devido ao prazo expirado. |
| 8. O cliente não consegue prosseguir com a devolução. |   |

- **Fluxo Alternativo – Passo 13:** Produto Não Está nas Condições para Devolução

| **Ações do Ator**    | **Ações do Sistema**                                                                                     |
|----------------------|---------------------------------------------------------------------------------------------------------|
| 13. O fornecedor realiza uma análise da condição do produto e envia os resultados ao sistema. | 14. O sistema processa a análise do produto conforme as regras definidas, não autoriza o reembolso e atualiza o status de devolução como "Reembolso rejeitado". |
|                       | 15. O sistema exibe ao cliente o motivo da rejeição, incluindo as evidências fornecidas pelo fornecedor. |
|                       | 16. O sistema exibe ao fornecedor as instruções sobre como enviar o produto de volta ao cliente". |
| 17. O Fornecedor entrega o produto ao Entregador.          | 18. O sistema atualiza o status de acompanhamento para "produto enviado".                                  |
| 19. O Entregador realiza a entrega do produto ao cliente e confirma a entrega no sistema. | 20. O sistema atualiza o status de acompanhamento para "Produto entregue".                                  |
|                       | 21. O sistema atualiza o status de devolução como "encerrado".                                                           |

### Fluxos de Exceção:

- **Fluxo de Exceção – Passo 2:** Erro no sistema ao processar a devolução.

| **Ações do Ator** | **Ações do Sistema**                                                                                     |
|-------------------|---------------------------------------------------------------------------------------------------------|
| 2. O Cliente clica na opção de devolução. | 3. O sistema encontra um erro ao processar a solicitação.                                     |
|                    | 4. O sistema exibe uma mensagem pedindo para tentar novamente. |


## **Protótipo da funcionalidade**

<div align="center">
  <img src="https://github.com/user-attachments/assets/934a5b75-4b3f-4985-b3ec-9c70ef0f2ae1" alt="imagem_2024-09-21_181611150" width="350px">
</div>

