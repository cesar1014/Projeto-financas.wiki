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
