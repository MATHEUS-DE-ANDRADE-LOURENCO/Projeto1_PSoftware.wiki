# Dropshipping

## Especificação de casos de uso

**Versão 1.0**

**Feito por:** Pietro Zanaga Neto

---

## Caso de Uso – Avaliação do Produto

| **Identificador**   | UC002 - Avaliação do Produto  |
|---------------------|--------------------------------|
| **Nome**            | Avaliação do Produto           |
| **Atores**          | **Primário:** Cliente <br> **Secundários:** Sistema E-commerce, Fornecedor |
| **Sumário**         | O cliente inicia a publicação de sua avaliação no sistema. O sistema publica a avaliação. Outros clientes podem visualizar a avaliação na página do produto. |
| **Complexidade**    | Simples                        |
| **Regras de Negócio** | RN7                           |
| **Pré-condições**   | 1. O Cliente deve estar logado na plataforma do site. <br> 2. O Produto já deve ter sido entregue ao cliente. <br> 3. O conteúdo da avaliação deve respeitar as diretrizes do e-commerce. |
| **Pós-condição**    | 1. A avaliação é exibida na página do produto. <br> 2. A nota média do produto é atualizada. |
| **Pontos de Inclusão** | - |
| **Pontos de Extensão** | - |

### Fluxo Principal:

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 1. O cliente acessa o aplicativo. | 2. O sistema autêntica o login do cliente. |
| 3. O cliente acessa o histórico de pedidos. | 4. O sistema mostra o histórico de pedidos. |
| 5. O cliente seleciona o pedido que deseja avaliar. | 6. O Sistema exibe detalhes do pedido. |
| 7. O cliente seleciona a opção de avaliar o produto. | 8. O Sistema mostra o formulário de avaliação do produto. |
| 9. O cliente insere os dados da avaliação (nota, título, descrição, imagem). | 10. O sistema envia a avaliação para análise das diretrizes do e-commerce. |
| 11. O fornecedor recebe a avaliação. | 12. O sistema exibe o status da avaliação como pendente. |
| 13. O fornecedor aprova a avaliação. | 14. O sistema publica a avaliação no site. |

### Fluxos Alternativos:

- **Fluxo Alternativo – Passo 4:** O fornecedor rejeita a avaliação.

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 13. O fornecedor rejeita a avaliação. | 14. O sistema informa o cliente que a avaliação foi recusada. |

## **Protótipo da funcionalidade**

<div align="center">
  <img src="https://github.com/user-attachments/assets/0cc359e0-0556-4071-8e50-3b9b09cadf96" alt="imagem_2024-09-21_181611151" width="350px">
</div>


