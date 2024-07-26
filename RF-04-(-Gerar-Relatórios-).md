Lucas Eduardo

| RF04                                                | Gerar Relatórios                                                   |
|-----------------------------------------------------|--------------------------------------------------------------------|
| **Descrição**                                       | Deve ser possível gerar relatórios por período de tempo específico entre duas datas informadas. Neste relatório, exibir o saldo do período e todas as movimentações realizadas neste período. É possível categorizar as movimentações pela categoria informada, exibindo o total pela categoria ao invés de todos os itens. Neste caso, permitir expandir as categorias para ver as movimentações nestas categorias. |
| **Entradas**                                        | Período de tempo específicado no intervalo de datas que o usuário selecionar, e opção de categorizar por categoria. |
| **Origem**                                          | Este requisito é executado quando o usuário solicita a geração de um relatório financeiro. |
| **Saída**                                           | Relatório contendo saldo do período, todas as movimentações realizadas no período especificado, total por categoria (se categorizado) e possibilidade de expandir categorias para ver detalhes das movimentações. |
| **Destino**                                         | O relatório gerado é exibido na interface do usuário. |
| **Ação**                                            | 1. Permitir ao usuário selecionar o período de tempo que ele desejar para o relatório.<br>2. Gerar um relatório exibindo o saldo do período e todas as movimentações realizadas.<br>3. Permitir ao usuário categorizar as movimentações e exibir o total por categoria.<br>4. Permitir a expansão das categorias para visualizar as movimentações detalhadas dentro de cada categoria. |
| **Pré-condição**                                    | O usuário deve estar autenticado e acessar a funcionalidade de geração de relatórios. |
| **Pós-condição**                                    | O relatório é gerado e exibido corretamente, permitindo ao usuário visualizar o saldo do período, movimentações e detalhes por categoria. |
| **Efeitos colaterais**                              | Nenhum.                                                            |


**Diagrama de Sequência - Gerar Relatórios**

```mermaid
sequenceDiagram
    participant User
    participant Form as Relatorios Form
    participant DB as Database

    User->>Form: Abre o Formulário
    Form->>Form: InitializeComponent()
    Form->>Form: ConfigurarEstilos()
    Form->>Form: LoadCategories()
    Form->>DB: Conectar ao Banco de Dados
    DB->>Form: Retorna Categorias
    Form->>User: Exibe Categorias no ComboBox

    User->>Form: Seleciona Categoria no ComboBox
    Form->>Form: comboBox1_SelectedIndexChanged_1()
    Form->>DB: SearchCategory(selectedCategory)
    DB->>Form: Retorna Detalhes da Categoria
    Form->>Form: Atualiza Labels com Detalhes

    User->>Form: Seleciona Datas no DateTimePicker
    Form->>Form: dateTimePicker1_ValueChanged()
    Form->>Form: dateTimePicker2_ValueChanged()

    User->>Form: Clica no Botão de Filtro
    Form->>Form: button1_Click()
    Form->>DB: Consulta Dados com Filtros
    DB->>Form: Retorna Dados Filtrados
    Form->>Form: Atualiza DataGridView com Dados
    Form->>Form: Atualiza Totais (Entrada, Saída, Diferença)
    
    User->>Form: Marca/Desmarca CheckBox de Entrada/Saída
    Form->>Form: checkBox1_CheckedChanged()
    Form->>Form: checkBox2_CheckedChanged()
    Form->>DB: LoadCategories(tipo)
    DB->>Form: Retorna Categorias Filtradas
    Form->>User: Atualiza ComboBox com Categorias Filtradas

```

