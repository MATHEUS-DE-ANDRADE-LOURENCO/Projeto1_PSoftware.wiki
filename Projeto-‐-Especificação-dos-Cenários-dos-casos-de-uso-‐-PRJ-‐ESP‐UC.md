# Dropshipping

## Especificação de casos de uso

**Feito por:** Marcelo Luis Simone Lucas

---

## Caso de Uso – Devolução do Produto

| **Identificador**   | UC002 - Devolução do Produto  |
|---------------------|--------------------------------|
| **Nome**            | Devolução do Produto           |
| **Atores**          | Sistema E-commerce, Cliente, Fornecedor, Instituição Financeira |
| **Sumário**         | O cliente inicia a devolução, o sistema processa a solicitação e notifica o fornecedor, que recebe o produto devolvido. O reembolso é então processado pelo sistema. |
| **Complexidade**    | Média                          |
| **Regras de Negócio** | RN1, RN2, RN3, RN4             |
| **Pré-condições**   | 1. O Cliente deve estar logado na plataforma do site. <br> 2. O produto já deve ter sido entregue ao cliente. <br> 3. O prazo de devolução deve respeitar as políticas da empresa. |
| **Pós-condição**    | 1. O Pedido será marcado como devolvido no sistema. <br> 2. O Fornecedor recebe o produto. <br> 3. O Cliente recebe a emissão do reembolso. <br> 4. O Sistema contabiliza a quantidade de pedidos devolvidos daquele item. |
| **Pontos de Inclusão** | Verificação de elegibilidade para o reembolso após processar o pagamento. |
| **Pontos de Extensão** | Caso o produto venha danificado, será emitida uma mensagem de rejeição de devolução com prova da rejeição. |

### Fluxo Principal:

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 1. O Cliente acessa o site. | 2. O sistema autêntica o login do cliente. |
| 3. O Cliente acessa o histórico de pedidos. | 4. O sistema mostra o total de pedidos. |
| 5. O Cliente seleciona o pedido e clica na opção de devolução. | 6. O sistema exibe os critérios e verifica a disponibilidade para a devolução. |
| 7. O Cliente confirma a devolução do pedido após o aceite do sistema. | 8. O sistema gera o Código de Autorização de Devolução (RMA). |
| 9. O Cliente envia o produto de volta conforme as instruções fornecidas. | 10. O sistema notifica o fornecedor sobre a devolução pendente. |
| 11. O Fornecedor recebe o produto devolvido. | 12. O sistema atualiza o status da devolução pendente. |
| 13. O Fornecedor analisa o produto devolvido. | 14. O sistema atualiza o status da devolução após a confirmação do recebimento. |
| 15. O Fornecedor autoriza o reembolso. | 16. O Fornecedor informa a instituição financeira do reembolso. |
| 17. A Instituição Financeira emite o reembolso. | 18. O Cliente é notificado com uma previsão de tempo para o reembolso. |

### Fluxos Alternativos:

- **Fluxo Alternativo – Passo 6:** Fora do prazo permitido.

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 7. O Cliente tenta devolver um produto após o prazo permitido. | 8. O sistema verifica que o prazo de devolução foi ultrapassado e exibe uma mensagem informando que a devolução não é permitida. |

- **Fluxo Alternativo – Passo 13:** Produto não conforme o regulamento.

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 7. O Fornecedor analisa o produto devolvido. | 8. O Fornecedor identifica que o produto não está de acordo com o regulamento. |
| 9. O Fornecedor envia o produto novamente ao cliente e envia evidência. | 10. O sistema exibe que o item será entregue ao cliente com evidência de mau uso. |

### Fluxos de Exceção:

- **Fluxo de Exceção – Passo 2:** Erro no sistema ao processar a devolução.

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 2. O Cliente clica na opção de devolução. | 3. O sistema encontra um erro ao processar a solicitação. |
| | 4. O sistema exibe uma mensagem pedindo para tentar novamente. |

<div align="center">
  <img src="https://github.com/user-attachments/assets/934a5b75-4b3f-4985-b3ec-9c70ef0f2ae1" alt="imagem_2024-09-21_181611150" width="350px">
</div>

![Imagem do WhatsApp de 2024-09-21 à(s) 16 11 46_b8646dc8](https://github.com/user-attachments/assets/934a5b75-4b3f-4985-b3ec-9c70ef0f2ae1)
