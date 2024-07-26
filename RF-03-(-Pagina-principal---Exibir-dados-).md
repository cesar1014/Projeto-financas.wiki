Jonathan Bernardes

| RF03                                                | Página Principal / Exibir Dados                                    |
|-----------------------------------------------------|--------------------------------------------------------------------|
| **Descrição**                                       | Após a autenticação, exibir a data atual, as movimentações do dia e o saldo do dia. Exibir sempre o valor atual disponível para o usuário. Ao selecionar uma data, exibir as movimentações daquela data. |
| **Entradas**                                        | Data selecionada (opcional).                                        |
| **Origem**                                          | Este requisito é executado sempre que o usuário acessa a página principal após a autenticação. |
| **Saída**                                           | Data atual, movimentações do dia, saldo do dia e valor atual disponível para o usuário. Movimentações da data selecionada (se aplicável). |
| **Destino**                                         | A página principal da aplicação.                                    |
| **Ação**                                            | 1. Exibir a data atual na página principal.<br>2. Exibir as movimentações do dia e o saldo do dia.<br>3. Exibir o valor atual disponível para o usuário. |
| **Pré-condição**                                    | O usuário deve estar autenticado.                                   |
| **Pós-condição**                                    | A página principal exibe corretamente a data atual, movimentações do dia, saldo do dia e o valor atual disponível. Se uma data for selecionada, as movimentações daquela data são exibidas. |
| **Efeitos colaterais**                              | Nenhum.                                                            |


**Diagrama de Sequência - Pagina Principal**

```mermaid
sequenceDiagram
    participant User
    participant PaginaPrincipal
    participant Database

    User->>+PaginaPrincipal: Inicializa a Página Principal
    PaginaPrincipal->>PaginaPrincipal: InitializeComponent()
    PaginaPrincipal->>PaginaPrincipal: CarregarDadosNoDataGridView()

    activate PaginaPrincipal
    PaginaPrincipal->>+Database: Conectar ao Banco de Dados
    Database-->>-PaginaPrincipal: Conexão Estabelecida

    PaginaPrincipal->>+Database: Executar Consulta SQL
    Database-->>-PaginaPrincipal: Retornar Dados da Consulta
    PaginaPrincipal->>PaginaPrincipal: Preencher DataTable
    PaginaPrincipal->>PaginaPrincipal: Vincular DataTable ao DataGridView
    PaginaPrincipal->>PaginaPrincipal: Configurar Colunas do DataGridView
    PaginaPrincipal->>PaginaPrincipal: Calcular Total de Entradas e Saídas
    PaginaPrincipal->>PaginaPrincipal: Atualizar label5 com Total de Entradas
    deactivate PaginaPrincipal

    User->>+PaginaPrincipal: Seleciona Alterar Senha
    PaginaPrincipal->>+FormChangePassword: Inicializar Formulário de Alteração de Senha
    FormChangePassword-->>-PaginaPrincipal: Formulário de Alteração de Senha Aberto

    User->>+PaginaPrincipal: Seleciona Ir Para Movimentações
    PaginaPrincipal->>+EntradasSaidas: Inicializar Formulário de Movimentações
    EntradasSaidas-->>-PaginaPrincipal: Formulário de Movimentações Aberto

    User->>+PaginaPrincipal: Seleciona Ir Para Relatórios
    PaginaPrincipal->>+Relatorios: Inicializar Formulário de Relatórios
    Relatorios-->>-PaginaPrincipal: Formulário de Relatórios Aberto

```
