Cesar Augusto

![WhatsApp Image 2024-07-23 at 22 02 01](https://github.com/user-attachments/assets/ecda43cc-c5ac-4d57-b0cd-8166cbd53d46)
# Descrição do Diagrama de Classes

O diagrama de classes apresentado a seguir descreve a estrutura e os relacionamentos das principais classes do sistema de gerenciamento financeiro. Este diagrama fornece uma visão geral das classes, seus atributos, métodos e como elas se interrelacionam.

## Classes Principais

### DataContext
A classe `DataContext` é responsável por gerenciar a conexão com o banco de dados e o conjunto de entidades mapeadas. Ela inclui:
- **Categorias**: Conjunto de entidades da classe `Categoria`.
- **Transacoes**: Conjunto de entidades da classe `Transacao`.
- **Usuarios**: Conjunto de entidades da classe `Usuario`.
- **OnModelCreating**: Método utilizado para configurar o modelo do banco de dados.

### Categoria
A classe `Categoria` representa uma categoria financeira e inclui:
- **Id**: Identificador único da categoria.
- **Nome**: Nome da categoria.

### Transacao
A classe `Transacao` representa uma transação financeira e inclui:
- **Id**: Identificador único da transação.
- **Valor**: Valor da transação.
- **Data**: Data da transação.
- **CategoriaId**: Identificador da categoria associada à transação.
- **Categoria**: Objeto `Categoria` associado à transação.

### Usuario
A classe `Usuario` representa um usuário do sistema e inclui:
- **Id**: Identificador único do usuário.
- **Nome**: Nome do usuário.
- **Email**: Email do usuário.
- **Senha**: Senha do usuário.

### EntradasSaidas
A classe `EntradasSaidas` gerencia as entradas e saídas financeiras e inclui métodos para:
- **AdicionarEntrada**: Adiciona uma nova entrada.
- **AdicionarSaida**: Adiciona uma nova saída.
- **ListarTransacoes**: Lista todas as transações.

### FormLogin
A classe `FormLogin` gerencia a interface de login do usuário e inclui:
- **context**: Contexto de dados.
- **txtUsuario**: Campo de texto para o usuário.
- **txtSenha**: Campo de texto para a senha.
- **btnLogin**: Botão de login.
- **lblErro**: Rótulo para exibir mensagens de erro.
- Métodos para gerenciamento de login e placeholders de texto.

### FormMain
A classe `FormMain` gerencia a interface principal do sistema após o login e inclui:
- **usuario**: Nome do usuário logado.
- **usuarioController**: Controlador de usuário.
- **lblBemVindo**: Rótulo de boas-vindas.
- **btnAlterarSenha**: Botão para alterar senha.
- Métodos para inicialização e gerenciamento da interface principal.

### FormRegistro
A classe `FormRegistro` gerencia a interface de registro de novos usuários e inclui:
- **RegistroBemSucedido**: Indicador de sucesso do registro.
- **usuarioController**: Controlador de usuário.
- **context**: Contexto de dados.
- **txtNome**: Campo de texto para o nome.
- **txtEmail**: Campo de texto para o email.
- **txtSenha**: Campo de texto para a senha.
- **txtConfirmarSenha**: Campo de texto para confirmar a senha.
- **btnRegister**: Botão de registro.
- **lblErro**: Rótulo para exibir mensagens de erro.
- **lblTitulo**: Rótulo do título do formulário.
- Métodos para gerenciamento de registro e placeholders de texto.

### FormTrocaSenha
A classe `FormTrocaSenha` gerencia a interface de troca de senha do usuário e inclui:
- **nomeUsuario**: Nome do usuário.
- **usuarioController**: Controlador de usuário.
- **lblErro**: Rótulo para exibir mensagens de erro.
- Métodos para gerenciamento de troca de senha e placeholders de texto.

### relatorios
A classe `relatorios` gera relatórios financeiros e inclui métodos para:
- **GerarRelatorioMensal**: Gera um relatório mensal.
- **GerarRelatorioAnual**: Gera um relatório anual.

### Form1
A classe `Form1` gerencia a inicialização dos componentes do sistema e inclui:
- **InicializarComponentes**: Método para inicializar componentes.

### PaginaPrincipal
A classe `PaginaPrincipal` gerencia a navegação entre as interfaces principais do sistema e inclui:
- **MostrarFormLogin**: Exibe a interface de login.
- **MostrarFormMain**: Exibe a interface principal.

### UsuarioController
A classe `UsuarioController` gerencia as operações relacionadas aos usuários e inclui métodos para:
- **CreateUsuario**: Cria um novo usuário.
- **ReadUsuario**: Lê informações de um usuário existente.
- **UpdateUsuario**: Atualiza informações de um usuário existente.

## Relacionamentos
- `DataContext` gerencia instâncias de `Categoria`, `Transacao` e `Usuario`.
- `Transacao` está associada a `Categoria` através de `CategoriaId`.
- `FormLogin`, `FormRegistro`, `FormMain`, `FormTrocaSenha` utilizam `UsuarioController` para operações de usuário.
- `PaginaPrincipal` gerencia a navegação entre `FormLogin`, `FormMain`, `FormRegistro`, `FormTrocaSenha` e `relatorios`.

O diagrama completo oferece uma visão abrangente da arquitetura de classes, suas responsabilidades e como interagem entre si, proporcionando uma base sólida para o desenvolvimento e manutenção do sistema.
