# Diagrama de Classes UML

## Finalidade do Diagrama de Classes

Um **Diagrama de Classes UML (Unified Modeling Language)** é uma representação visual que ilustra as classes de um sistema de software e suas interações. Ele é amplamente utilizado durante a fase de design de software para:

- **Visualizar a Estrutura do Sistema**: Mostra as classes, atributos, métodos e os relacionamentos entre elas, proporcionando uma visão clara e organizada da arquitetura do sistema.
- **Planejamento e Design**: Ajuda a planejar a implementação de um projeto, fornecendo uma estrutura clara antes de escrever o código.
- **Comunicação**: Serve como uma ferramenta de comunicação entre desenvolvedores, engenheiros de software e outras partes interessadas no projeto, garantindo que todos tenham uma compreensão comum do sistema.
- **Documentação**: Atua como parte da documentação técnica do sistema, que pode ser referenciada durante a manutenção ou expansão do projeto.

## Descrição do Diagrama de Classes

### Componentes do Diagrama:

1. **FormLogin**:
   - **Propriedades**:
     - `DataContext context`: Um objeto para gerenciar a conexão com o banco de dados.
     - `TextBox txtUsuario`: Campo de texto para o nome de usuário.
     - `TextBox txtSenha`: Campo de texto para a senha.
     - `Button btnLogin`: Botão para iniciar o login.
     - Labels para exibir erros e outras informações (e.g., `lblErro`, `lblTitulo`).

   - **Métodos**:
     - `btnLogin_Click(sender, EventArgs)`: Método para tratar o clique no botão de login.
     - `ComputeSha256Hash(rawData: string)`: Método para calcular o hash SHA-256 da senha.
     - Métodos para manipulação de placeholders em campos de texto.

2. **FormMain**:
   - **Propriedades**:
     - `string usuario`: Nome do usuário.
     - `string senha`: Senha do usuário.
     - `UsuarioController usuarioController`: Controlador para gerenciar ações do usuário.
     - Labels para exibir boas-vindas e um botão para alterar a senha.

   - **Métodos**:
     - Construtor que recebe `usuario`, `senha`, e `usuarioController`.
     - `btnAlterarSenha_Click(sender, EventArgs)`: Método para tratar o clique no botão de alteração de senha.

3. **FormRegister**:
   - **Propriedades**:
     - `bool RegistroBemSucedido`: Indica se o registro foi bem-sucedido.
     - `UsuarioController usuarioController`: Controlador para gerenciar ações do usuário.
     - Campos de texto para nome, senha e confirmação de senha.
     - Botão para registrar e labels para mensagens de erro e informações.

   - **Métodos**:
     - `btnRegister_Click(sender, EventArgs)`: Método para tratar o clique no botão de registro.
     - `IsValidPassword(password: string)`: Método para validar a senha.
     - Métodos para hash de senha e manipulação de placeholders.

4. **FormChangePassword**:
   - **Propriedades**:
     - `string nomeUsuario`: Nome do usuário atual.
     - Labels para informações.
     - `UsuarioController usuarioController`: Controlador para gerenciar ações do usuário.

   - **Métodos**:
     - Construtor que recebe `nomeUsuario` e `usuarioController`.
     - `btnAlterarSenha_Click(sender, EventArgs)`: Método para tratar o clique no botão de alteração de senha.
     - Métodos para validação de senha, hash e manipulação de placeholders.

5. **UsuarioController**:
   - **Métodos**:
     - `CreateUsuario(usuario: Usuario)`: Método para criar um novo usuário.
     - `ReadUsuario(nomeUsuario: string)`: Método para ler os dados de um usuário existente.
     - `UpdateUsuario(nomeUsuario: string, novaSenha: string)`: Método para atualizar a senha de um usuário.

6. **DataContext**:
   - **Propriedades**:
     - `DbSet<Usuario> Usuarios`: Coleção de usuários, usada para interagir com a base de dados.

7. **Usuario**:
   - **Propriedades**:
     - `int ID`: Identificador único do usuário.
     - `string usuario`: Nome do usuário.
     - `string senha`: Senha do usuário (armazenada como hash).
     - `double saldo`: Saldo associado ao usuário (possivelmente parte de uma funcionalidade financeira).

### Considerações Finais

Este diagrama oferece uma visão estruturada e detalhada das principais classes no seu aplicativo de login, destacando como elas se inter-relacionam. Isso é essencial para entender o fluxo de dados e a lógica de negócios implementada, garantindo um desenvolvimento consistente e eficiente do software. Se precisar de mais ajuda com qualquer parte do desenvolvimento ou esclarecimentos adicionais sobre o diagrama, não hesite em perguntar!
