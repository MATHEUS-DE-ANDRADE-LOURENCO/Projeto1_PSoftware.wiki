# Dropshipping

## Especificação de casos de uso

**Versão 1.0**

**Feito por:** Matheus de Andrade Lourenço  

---

## Caso de Uso – Inserir produtos no catálogo de vendas

| **Identificador**   | UC002 - Inserir produtos no catálogo de venda  |
|---------------------|------------------------------------------------|
| **Nome**            | Inserir produtos no catálogo de venda          |
| **Atores**          | **Primário:** Fornecedor <br> **Secundários:** Consumidor, Entregador |
| **Sumário**         | Permite que novos produtos sejam cadastrados na plataforma e liberados para venda. |
| **Complexidade**    | Média                                          |
| **Regras de Negócio** | RN4, RN5                                      |
| **Pré-condições**   | O fornecedor já deve estar filiado à plataforma |
| **Pós-condição**    | O produto cadastrado deve estar sintetizado ao banco de dados que contém os produtos vendidos e deve estar disponível para compra do consumidor. |
| **Pontos de Inclusão** | - |
| **Pontos de Extensão** | - |

### Fluxo Principal:

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 1. Fornecedor abre a aba de cadastro de produtos. | 2. Sistema apresenta a aba com a primeira parte de preenchimento que deve informar o nome do produto. |
| 3. Fornecedor preenche o nome do produto no espaço indicado. | 4. Sistema associa o nome do produto a uma categoria de acordo com as palavras-chave e pede para o fornecedor confirmar se o produto se encaixa naquela categoria. |
| 5. Fornecedor confirma a categoria do produto. | 6.Sistema abre a segunda parte de preenchimento, que contém informações de marca do produto e modelo (obrigatório) e outras informações que variam entre as categorias. Além disso, coloca um recado sinalizando a RN5 e pedindo para que o usuário confirme que está cumprindo-a.|
| 7. Fornecedor preenche as informações. | 8. Sistema verifica se o produto já existe entre os cadastrados pelo fornecedor (RN2). Caso não exista, o sistema exibe a próxima tela para preenchimento do texto e imagens que aparecerão no anúncio. |
| 9. Fornecedor preenche as informações. | 10. Sistema exibe a aba de preenchimento do preço do produto. |
| 11. Usuário preenche o preço desejado e confirma. | 12. Sistema anuncia o produto para a venda, sintetiza o produto aos produtos cadastrados pelo respectivo fornecedor, e retorna à tela inicial. |

### Fluxos Alternativos:

- **Fluxo Alternativo – Passo 8:** Se o produto já foi cadastrado anteriormente.

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
| 9. Sistema relata o fato e retorna ao passo 1. |

### Fluxos de Exceção:

- **Fluxo de Exceção – Passo 6:** Caso o usuário prossiga sem preencher informações obrigatórias.

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
||6. Sistema relata o fato e reinicia o passo. |

- **Fluxo de Exceção – Passo 10:** Caso o usuário não informe o preço.

| **Ações do Ator** | **Ações do Sistema** |
|-------------------|----------------------|
||10. Sistema relata o fato e reinicia o passo. |

### **Protótipo da funcionalidade** (Sistema durante o passo 6):

<div align="center">
  <img src="https://github.com/user-attachments/assets/6ba5ae83-e978-433d-9357-984893cd43ba" alt="imagem_2024-09-21_181611149" width="350px">
</div>
