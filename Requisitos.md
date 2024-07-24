# Requisitos Funcionais do Sistema

## - RF01 - Login / Autenticação
O sistema deve permitir que o usuário crie uma senha na primeira inicialização e, nas inicializações seguintes, solicitar essa senha para acesso. Após a autenticação bem-sucedida, o usuário é redirecionado para a página principal. O sistema deve armazenar a senha de forma segura e permitir a alteração da senha pelo usuário autenticado.<br>
[Página detalhada do requisito](RF 01 (Login Autenticação))

## - RF02 - Controle de Entradas e Saídas (CRUD)
O sistema deve permitir o registro, edição e exclusão de depósitos (entradas) e despesas (saídas) na conta do usuário. Cada transação deve incluir valor, categoria, data e descrição. O usuário pode gerenciar essas transações conforme necessário.<br>
[Página detalhada do requisito](RF02)

## - RF03 - Página Principal / Exibir Dados
Após a autenticação, a página principal deve exibir a data atual, as transações do dia e o saldo do dia. O sistema deve mostrar o valor disponível atual e permitir a visualização das transações de uma data específica quando selecionada pelo usuário.<br>
[Página detalhada do requisito](RF03)

## - RF04 - Gerar Relatórios
O sistema deve possibilitar a geração de relatórios para períodos específicos (diário, mensal, entre duas datas, últimos 30 dias, etc.). Os relatórios devem mostrar o saldo do período e todas as transações realizadas. Deve ser possível categorizar as transações e visualizar o total por categoria, com a opção de expandir categorias para ver detalhes das transações.<br>
[Página detalhada do requisito](RF04)

# Requisitos Não Funcionais do Sistema

## - RNF01 - Segurança
A aplicação deve usar práticas avançadas de segurança para proteger os dados do usuário, incluindo criptografia de senhas e comunicação segura via HTTPS.

## - RNF02 - Desempenho
A aplicação deve ser responsiva, com operações de CRUD e geração de relatórios realizadas em menos de 2 segundos em 95% dos casos.

## - RNF03 - Usabilidade
A interface do usuário deve ser intuitiva e fácil de usar, com uma experiência fluida e agradável. Deve ser realizada uma avaliação de usabilidade com uma pontuação mínima de 80%.

## - RNF04 - Compatibilidade
A aplicação deve ser compatível com os principais navegadores (Chrome, Firefox, Safari e Edge) e dispositivos (desktop, tablet e mobile).

## - RNF05 - Manutenibilidade
O código da aplicação deve ser bem estruturado e documentado, facilitando a manutenção e a adição de novas funcionalidades. Deve-se garantir que pelo menos 80% do código esteja coberto por testes unitários e documentação adequada.
