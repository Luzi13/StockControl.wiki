# 1. Introdução 
## 1.1 Objetivos deste documento

Este documento tem como objetivo descrever e especificar as necessidades do **Mercadinho Avistão Ltda**, que devem ser atendidas pelo produto **StockControl**, bem como definir claramente os requisitos para os desenvolvedores. O **StockControl** será um sistema destinado ao controle de estoque automatizado, buscando otimizar processos internos do mercadinho.

### Público-Alvo
* **Cliente**: Mercadinho Avistão Ltda.
* **Usuários**: Operadores de estoque e gerentes.
* **Desenvolvedores**: Responsáveis pelo desenvolvimento e manutenção do sistema.

# 2. Escopo do Produto
## 2.1 Nome de produto e de seus componentes principais.
|**StockControl** (Componente único que inclui funcionalidades de cadastro, controle e organização do estoque.)|
|---------------------|

## 2.2 Missão do Produto
Auxiliar na automação do cadastro das mercadorias e no controle de seu armazenamento no estoque do Mercadinho Avistão Ltda.
## 2.3 Limites do Produto

||
|---------------------------------------------------|
|1. O **StockControl** não calculará os preços de venda.|
|2. O **StockControl** não atualizará os preços das mercadorias.|
|3. O **StockControl** não emitirá Nota Fiscal; apenas será informado sobre a venda pelo PDV para reduzir a quantidade no estoque.|
|4. O **StockControl** não oferecerá ajuda on-line integrada.|
|5. O backup dos dados será de responsabilidade da administração de dados e não será fornecido diretamente pelo **StockControl**.|

## 2.4 Benefícios do Produto
||
|------------------------------------------------|
Cadastro completo de produtos com informações detalhadas (nome, código, categoria, etc.).
Monitoramento em tempo real da quantidade de produtos no estoque.
Prevenção de problemas como falta ou excesso de mercadorias.
Automatização de tarefas manuais (ex.: contagem de itens e movimentação de estoque).
Definição de alertas para itens com estoque baixo.

# 3. Requisitos do Produto
## 3.1 Requisitos Funcionais
### RF. 1: Cadastro de Produtos
* **Descrição**: Os produtos terão um cadastro completo, incluindo código, descrição (exemplo: sabão em pó, Ypê), categoria (exemplo: limpeza), preço, quantidade e setor.
* **Ator Principal**: Operador de Estoque

### RF. 2: Listagem de Produtos
* **Descrição**: Permitir a exibição organizada das mercadorias cadastradas no banco de dados.

* **Ator Principal**: Operador de Estoque
* **Ator Secundário**: Gerente

### RF. 3: Notificação de Reposição
* **Descrição**: Notificar o operador ou gerente sempre que um produto atingir um limite mínimo definido.

* **Ator Principal**: Operador de Estoque
* **Ator Secundário**: Gerente

### RF. 4: Relatórios de Estoque
* **Descrição**: Gerar relatórios detalhados sobre o estoque (exemplo: produtos com menor rotação, previsão de reposição, etc.).

* **Ator Principal**: Gerente

## Requisitos Não Funcionais

### RNF. 1: Compatibilidade
* O sistema será desenvolvido para operar exclusivamente em sistemas operacionais Windows.

* **Justificativa**: A alta compatibilidade com os dispositivos de PDVs e leitores de código de barras.

### RNF. 2: Segurança
* Todos os dados sensíveis serão criptografados (exemplo: senhas de login).
### RNF. 3: Usabilidade
* Interfaces devem ser intuitivas e acessíveis para usuários com nível básico de informática.
### RNF. 4: Manutenção
* O sistema deverá ser modular para facilitar atualizações futuras.

# 4. Interface do Usuário
### 1. Tela de login
(Layton sugerido)

* **Ator**: Operador de estoque/Gerente
* **Descrição**: Interface on-line para inserção de dados de login.

![Captura de tela_17-1-2025_14252_keep google com](https://github.com/user-attachments/assets/369d17e0-b76e-4006-b421-3b0c27a4e272)

## 4.1 Campos

Número | Nome | Formato | Tipo | Restrição
-- | -- | -- | -- | --
1 | Usuário | Texto (Até 60 caract.) | Obrigatório | Alterável
2 | Senha | Texto (Até 8 caract.) | Obrigatório | Alterável e substituída pelo caractere “・”
3 | Cargo | Texto (Até 20 caract.) | Obrigatório | Alterável


