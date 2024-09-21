# Dropshipping

## Especificação de Casos de Uso

**Feito por:** Murillo Cardoso Ferreira

---

## Caso de Uso – Realizar Compra

| **Identificador**   | UC001 - Realizar Compra |
|---------------------|-------------------------|
| **Nome**            | Realizar Compra          |
| **Atores**          | **Primário:** Cliente, Sistema E-commerce, Fornecedor <br> **Secundário:** Instituição Financeira |
| **Sumário**         | O cliente seleciona produtos no site, escolhe a forma de pagamento e conclui a compra. O sistema processa o pagamento e notifica o fornecedor para envio dos produtos. |
| **Complexidade**    | Alta                     |
| **Regras de Negócio** | RN1, RN2, RN5             |
| **Pré-condições**   | 1. O Cliente deve estar logado na plataforma. <br> 2. O Cliente deve ter um método de pagamento válido. <br> 3. O Produto deve estar disponível no estoque. |
| **Pós-condição**    | 1. O Pedido será registrado no sistema. <br> 2. O Pagamento será processado pela Instituição Financeira. <br> 3. O Cliente receberá a confirmação da compra. <br> 4. O Sistema atualizará o estoque do produto. |
| **Pontos de Inclusão** | Verificação de limite de crédito do cliente e processamento do pagamento. |
| **Pontos de Extensão** | Caso o pagamento seja recusado, o cliente será notificado e será sugerida outra forma de pagamento. |

### Fluxo Principal:

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 1. O Cliente acessa o site e faz login. | 2. O sistema autentica o login do cliente. |
| 3. O Cliente navega pelos produtos. | 4. O sistema exibe os produtos disponíveis e suas informações. |
| 5. O Cliente seleciona um produto e adiciona ao carrinho. | 6. O sistema verifica a disponibilidade do estoque. |
| 7. O Cliente vai para o checkout. | 8. O sistema exibe as opções de pagamento. |
| 9. O Cliente escolhe a forma de pagamento (ex: Cartão de Crédito, Pix). | 10. O sistema verifica os dados de pagamento. |
| 11. O Cliente confirma a compra. | 12. O sistema processa o pagamento com a Instituição Financeira. |
| 13. A Instituição Financeira aprova o pagamento. | 14. O sistema confirma a compra e notifica o cliente. |
| 15. O Sistema notifica o fornecedor sobre o pedido. | 16. O Fornecedor processa o envio dos produtos. |
