# Documentação do Projeto: Controle Financeiro Pessoal

## Descrição do Projeto

O projeto desenvolvido em sala de aula é um sistema de controle financeiro pessoal. Este sistema permite que o usuário se cadastre na plataforma e insira seus ganhos e gastos, facilitando o gerenciamento de suas finanças. O programa possibilita ao usuário:

- Cadastrar ganhos e gastos.
- Visualizar um balanço financeiro.
- Editar e excluir registros de ganhos e gastos.
- Filtrar e buscar registros por categoria, data ou valor.
- Gerar relatórios financeiros detalhados.

## Funcionalidades

### Cadastro de Usuário

- **Registro de novo usuário**: Permite ao usuário criar uma conta com informações básicas, como nome, e-mail e senha.
- **Login**: Autenticação de usuários registrados para acessar suas informações financeiras.
- **Recuperação de Senha**: Função para recuperar ou redefinir a senha em caso de esquecimento.

### Gestão de Finanças

- **Cadastro de Ganhos e Gastos**: O usuário pode registrar entradas e saídas financeiras, categorizando-as de acordo com sua natureza (ex.: salário, alimentação, transporte).
- **Edição de Registros**: Possibilidade de editar informações de ganhos e gastos previamente cadastrados.
- **Exclusão de Registros**: Permite a remoção de registros financeiros que não são mais necessários ou foram inseridos incorretamente.
- **Visualização do Balanço Financeiro**: Exibição de um resumo financeiro que mostra a diferença entre os ganhos e os gastos, destacando se o usuário está economizando ou gastando mais do que ganha.

### Ferramentas de Análise

- **Filtragem de Registros**: Busca por registros específicos utilizando filtros como categoria, data ou valor.
- **Relatórios Financeiros**: Geração de relatórios detalhados que mostram a distribuição dos gastos e ganhos ao longo do tempo, ajudando o usuário a identificar padrões de consumo e oportunidades de economia.
- **Gráficos e Visualizações**: Exibição de gráficos para facilitar a compreensão do balanço financeiro e a visualização das tendências de gastos e ganhos.

## Tecnologias Utilizadas

- **Frontend**: Desenvolvido com React ou outra biblioteca/framework moderna, proporcionando uma interface amigável e responsiva.
- **Backend**: Implementado com Node.js e Express, garantindo a robustez e a escalabilidade necessárias para a aplicação.
- **Banco de Dados**: Utilização de MongoDB para armazenar as informações dos usuários e seus registros financeiros, permitindo fácil acesso e manipulação dos dados.
- **Autenticação**: Implementação de autenticação segura com JWT (JSON Web Tokens) para proteger as informações dos usuários.

## Estrutura do Código

### Diretório de Backend

- **models/**: Contém os modelos de dados do MongoDB.
- **routes/**: Define as rotas da API para operações de cadastro, login, e gestão financeira.
- **controllers/**: Implementa a lógica de negócios e manipulação de dados.
- **middleware/**: Inclui middleware para autenticação e validação.

### Diretório de Frontend

- **components/**: Componentes reutilizáveis da interface do usuário.
- **pages/**: Páginas principais do aplicativo, como dashboard, login, e cadastro.
- **services/**: Serviços para interagir com a API do backend.

## Considerações Finais

O projeto de controle financeiro pessoal visa proporcionar aos usuários uma maneira eficiente e intuitiva de gerenciar suas finanças, auxiliando na tomada de decisões mais informadas sobre seus gastos e economias. O sistema foi desenvolvido com foco em usabilidade e segurança, garantindo que os dados financeiros dos usuários sejam geridos de maneira confiável e acessível.
