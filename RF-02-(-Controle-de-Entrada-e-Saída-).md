GABRIEL LUCAS

| RF02                                                | Controle de Entradas e Saídas (CRUD)                                |
|-----------------------------------------------------|--------------------------------------------------------------------|
| **Descrição**                                       | Armazenar depósitos (entradas) e gastos (saídas) na conta (carteira) do usuário. Cada entrada/saída deve possuir valor, categoria (que pode ser personalizada), data e descrição. Esses itens podem ser atualizados e excluídos a critério do usuário. |
| **Entradas**                                        | Valor, categoria, data e descrição da entrada/saída.                |
| **Origem**                                          | Este requisito é executado sempre que o usuário deseja gerenciar suas finanças. |
| **Saída**                                           | Registro de entrada/saída armazenado, atualizado ou excluído com sucesso. |
| **Destino**                                         | Os dados são armazenados na carteira do usuário.                    |
| **Ação**                                            | 1. Permitir ao usuário adicionar um novo depósito (entrada) ou gasto (saída).<br>2. Permitir ao usuário atualizar os detalhes de uma entrada/saída existente.<br>3. Permitir ao usuário excluir uma entrada/saída.<br>4. Armazenar as entradas/saídas com os detalhes fornecidos (valor, categoria, data e descrição). |
| **Pré-condição**                                    | O usuário deve estar autenticado e acessando a carteira.            |
| **Pós-condição**                                    | O registro de entrada/saída é corretamente armazenado, atualizado ou excluído, refletindo nas finanças do usuário. |
| **Efeitos colaterais**                              | Nenhum.                                                            |


**Diagrama de Sequência - Controle de Entrada e Saída*

```mermaid
sequenceDiagram
    participant User
    participant EntradasSaidas
    participant DataContext
    participant TransacoesController

    User->>+EntradasSaidas: Inicializa a página de Entradas e Saídas
    EntradasSaidas->>EntradasSaidas: InitializeComponent()
    EntradasSaidas->>EntradasSaidas: context = new DataContext()
    EntradasSaidas->>DataContext: Obter todas as Categorias
    DataContext-->>EntradasSaidas: Retorna lista de Categorias
    EntradasSaidas->>EntradasSaidas: transacoesController = new TransacoesController(context)

    User->>+EntradasSaidas: Evento Load da página
    EntradasSaidas->>EntradasSaidas: CarregarCategorias()
    EntradasSaidas->>EntradasSaidas: CarregarTransacoes()

    EntradasSaidas->>DataContext: Obter Categorias Filtradas
    DataContext-->>EntradasSaidas: Retorna Categorias Filtradas
    EntradasSaidas->>EntradasSaidas: Atualiza ComboBoxes com Categorias

    EntradasSaidas->>DataContext: Obter Transações
    DataContext-->>EntradasSaidas: Retorna lista de Transações
    EntradasSaidas->>EntradasSaidas: Preencher DataGridView com Transações

    User->>+EntradasSaidas: Seleciona Categoria
    EntradasSaidas->>EntradasSaidas: CarregarCategorias()

    User->>+EntradasSaidas: Digita Valor
    EntradasSaidas->>EntradasSaidas: FormatacaoMoeda(ref textBox2)

    User->>+EntradasSaidas: Clica em Adicionar Transação
    EntradasSaidas->>EntradasSaidas: Valida entrada de dados
    alt Dados válidos
        EntradasSaidas->>TransacoesController: Criar Transação
        TransacoesController-->>EntradasSaidas: Confirmação de criação
        EntradasSaidas->>EntradasSaidas: Mensagem de sucesso
        EntradasSaidas->>EntradasSaidas: Zera campos de entrada
        EntradasSaidas->>EntradasSaidas: CarregarTransacoes()
    else Dados inválidos
        EntradasSaidas->>EntradasSaidas: Exibe mensagem de erro
    end

    User->>+EntradasSaidas: Seleciona linha na DataGridView
    EntradasSaidas->>EntradasSaidas: Preencher campos de edição com dados da linha

    User->>+EntradasSaidas: Clica em Alternar Edição
    EntradasSaidas->>EntradasSaidas: AlternarCampos()

```
