| RF03                                                | Página Principal / Exibir Dados                                    |
|-----------------------------------------------------|--------------------------------------------------------------------|
| **Descrição**                                       | Após a autenticação, exibir a data atual, as movimentações do dia e o saldo do dia. Exibir sempre o valor atual disponível para o usuário. Ao selecionar uma data, exibir as movimentações daquela data. |
| **Entradas**                                        | Data selecionada (opcional).                                        |
| **Origem**                                          | Este requisito é executado sempre que o usuário acessa a página principal após a autenticação. |
| **Saída**                                           | Data atual, movimentações do dia, saldo do dia e valor atual disponível para o usuário. Movimentações da data selecionada (se aplicável). |
| **Destino**                                         | A página principal da aplicação.                                    |
| **Ação**                                            | 1. Exibir a data atual na página principal.<br>2. Exibir as movimentações do dia e o saldo do dia.<br>3. Exibir o valor atual disponível para o usuário.<br>4. Permitir ao usuário selecionar uma data para visualizar as movimentações daquela data. |
| **Pré-condição**                                    | O usuário deve estar autenticado.                                   |
| **Pós-condição**                                    | A página principal exibe corretamente a data atual, movimentações do dia, saldo do dia e o valor atual disponível. Se uma data for selecionada, as movimentações daquela data são exibidas. |
| **Efeitos colaterais**                              | Nenhum.                                                            |
