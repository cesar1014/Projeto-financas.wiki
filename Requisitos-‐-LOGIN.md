Cesar Augusto

# Requisitos do Sistema de Gerenciamento de Usuários

## Requisitos Funcionais (RF)

**RF1** - O sistema deve permitir que o usuário faça login com nome de usuário e senha.

- **Descrição:** O usuário deve inserir suas credenciais (nome de usuário e senha) para acessar o sistema.

**RF2** - O sistema deve fornecer um formulário de registro para novos usuários.

- **Descrição:** Os novos usuários devem poder se registrar inserindo um nome de usuário, senha e confirmação de senha.

**RF3** - O sistema deve validar os dados de entrada durante o registro.

- **Descrição:** O sistema deve verificar se o nome de usuário já existe e se a senha e a confirmação de senha coincidem.

**RF4** - O sistema deve permitir a alteração de senha para usuários autenticados.

- **Descrição:** Usuários logados devem poder alterar sua senha atual fornecendo a senha antiga e a nova senha.

**RF5** - O sistema deve criptografar a senha do usuário usando SHA-256 antes de armazená-la no banco de dados.

- **Descrição:** Todas as senhas devem ser criptografadas usando o algoritmo SHA-256 antes de serem salvas para segurança.

**RF6** - O sistema deve exibir mensagens de erro quando o login ou registro falhar.

- **Descrição:** O sistema deve fornecer feedback ao usuário quando houver falhas de autenticação ou de entrada de dados.

**RF7** - O sistema deve exibir uma mensagem de boas-vindas ao usuário após o login bem-sucedido.

- **Descrição:** Após o login, o usuário deve ser saudado com uma mensagem que inclua seu nome.

**RF8** - O sistema deve interagir com o banco de dados para validar credenciais e gerenciar dados de usuários.

- **Descrição:** O sistema deve ser capaz de consultar o banco de dados para autenticar usuários e manipular informações de perfil.

**RF9** - O sistema deve permitir que o usuário saia do sistema.

- **Descrição:** Os usuários devem ter a opção de sair de sua sessão atual.

## Requisitos Não Funcionais (RNF)

**RNF1** - O sistema deve ser compatível com Windows.

- **Descrição:** O aplicativo deve ser executável em plataformas Windows usando Windows Forms.

**RNF2** - O sistema deve usar uma interface gráfica de usuário (GUI) intuitiva.

- **Descrição:** A interface do usuário deve ser amigável, com botões e campos de entrada claramente rotulados.

**RNF3** - O sistema deve assegurar a segurança dos dados do usuário.

- **Descrição:** Os dados do usuário, especialmente senhas, devem ser protegidos contra acesso não autorizado.

**RNF4** - O sistema deve oferecer um tempo de resposta rápido ao usuário.

- **Descrição:** As ações do usuário, como login e registro, devem ser processadas em tempo hábil.

**RNF5** - O sistema deve ser escalável para suportar um grande número de usuários.

- **Descrição:** A arquitetura do sistema deve permitir um aumento no número de usuários sem degradação de desempenho.

**RNF6** - O sistema deve ter logs de auditoria para atividades críticas.

- **Descrição:** Todas as ações críticas, como logins e mudanças de senha, devem ser registradas para auditoria.

**RNF7** - O sistema deve seguir as diretrizes de acessibilidade.

- **Descrição:** O aplicativo deve ser acessível a pessoas com deficiência, com suporte para navegação via teclado.

**RNF8** - O sistema deve ser robusto e tolerante a falhas.

- **Descrição:** O aplicativo deve lidar adequadamente com erros e falhas sem comprometer a integridade dos dados.

**RNF9** - O sistema deve permitir fácil manutenção e atualização.

- **Descrição:** O código-fonte deve ser bem documentado e modular para facilitar futuras atualizações.
