🚀 Novo projeto de Automação de Testes E2E no portfólio!
Acabei de concluir e publicar no GitHub um projeto prático de automação de testes utilizando Cypress para validar os principais fluxos da plataforma SauceDemo (Swag Labs).
O objetivo deste projeto foi garantir a qualidade e o comportamento esperado das funcionalidades críticas de um e-commerce, aplicando boas práticas de validação (asserções) e estruturação de cenários.
🔍 O que foi testado e validado:
✅ Fluxo de Login: Autenticação com sucesso (standard_user) e validação de mensagens de erro para credenciais inválidas ou campos obrigatórios vazios.
✅ Gestão de Carrinho: Adição e remoção de produtos, verificando a atualização dinâmica do contador de itens e dos estados dos botões.
✅ Fluxo de Checkout: Preenchimento de dados de envio, revisão do resumo da compra e validação da confirmação final do pedido.
🛠️ Tecnologias e ferramentas:
• Cypress
• JavaScript
• Git & GitHub
• VS Code

#QA #QualityAssurance #TestesAutomatizados #Cypress #SoftwareTesting #AutomacaoDeTestes #JavaScript #PortfolioQA



# 🧪 Automação de Testes E2E - SauceDemo (Swag Labs)

Projeto de automação de testes end-to-end (E2E) desenvolvido com **Cypress** para validar os principais fluxos da loja virtual **SauceDemo**.

## 📋 Cenários de Teste Validados

* **Login:**
  * Login com credenciais válidas (`standard_user`).
  * Validação de mensagens de erro para utilizador inválido, palavra-passe inválida e campo de senha vazio.
* **Carrinho de Compras (Add to Cart):**
  * Adicionar produto ao carrinho e validar atualização do ícone.
  * Remover produto do carrinho e validar limpeza do estado.
* **Checkout:**
  * Fluxo completo de compra desde o carrinho até à confirmação final do pedido (`Thank you for your order!`).

## 🚀 Como executar o projeto

1. Clonar este repositório:
   ```bash
   git clone https://github.com
   ```
2. Instalar as dependências:
   ```bash
   npm install
   ```
3. Executar os testes:
   * Modo interativo: `npx cypress open`
   * Modo headless (terminal): `npx cypress run`
