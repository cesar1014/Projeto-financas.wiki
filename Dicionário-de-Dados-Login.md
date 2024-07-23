## Dicionário de Dados

### Tabela: `Usuario`

| Campo     | Tipo         | Descrição                                   |
|-----------|--------------|---------------------------------------------|
| `ID`      | `int`        | Identificador único do usuário.             |
| `usuario` | `string`     | Nome de usuário.                            |
| `senha`   | `string`     | Senha do usuário armazenada em hash SHA256. |
| `saldo`   | `decimal`    | Saldo do usuário.                           |

### Classe: `FormLogin`

| Propriedade    | Tipo           | Descrição                                   |
|----------------|----------------|---------------------------------------------|
| `context`      | `DataContext`  | Contexto do banco de dados.                 |
| `txtUsuario`   | `TextBox`      | Campo de texto para entrada do nome de usuário. |
| `txtSenha`     | `TextBox`      | Campo de texto para entrada da senha.       |
| `btnLogin`     | `Button`       | Botão para realizar o login.                |
| `lblErro`      | `Label`        | Rótulo para exibir mensagens de erro.       |
| `lblTitulo`    | `Label`        | Rótulo para exibir o título da tela de login. |
| `label1`       | `Label`        | Rótulo para "Usuário".                      |
| `label2`       | `Label`        | Rótulo para "Senha".                        |

### Classe: `FormMain`

| Propriedade           | Tipo                | Descrição                                   |
|-----------------------|---------------------|---------------------------------------------|
| `usuario`             | `string`            | Nome de usuário logado.                     |
| `senha`               | `string`            | Senha do usuário logado.                    |
| `usuarioController`   | `UsuarioController` | Controlador de operações relacionadas ao usuário. |
| `lblBemVindo`         | `Label`             | Rótulo para exibir mensagem de boas-vindas. |
| `btnAlterarSenha`     | `Button`            | Botão para alterar a senha.                 |

### Classe: `FormRegister`

| Propriedade         | Tipo                | Descrição                                   |
|---------------------|---------------------|---------------------------------------------|
| `RegistroBemSucedido` | `bool`            | Indicador de sucesso no registro.           |
| `context`           | `DataContext`       | Contexto do banco de dados.                 |
| `usuarioController` | `UsuarioController` | Controlador de operações relacionadas ao usuário. |
| `txtNome`           | `TextBox`           | Campo de texto para entrada do nome de usuário. |
| `txtSenha`          | `TextBox`           | Campo de texto para entrada da senha.       |
| `txtConfirmarSenha` | `TextBox`           | Campo de texto para confirmar a senha.      |
| `btnRegister`       | `Button`            | Botão para realizar o registro.             |
| `lblErro`           | `Label`             | Rótulo para exibir mensagens de erro.       |
| `lblTitulo`         | `Label`             | Rótulo para exibir o título da tela de registro. |
| `label1`            | `Label`             | Rótulo para "Usuário".                      |
| `label2`            | `Label`             | Rótulo para "Senha".                        |
| `label3`            | `Label`             | Rótulo para "Confirmar Senha".              |

### Classe: `FormChangePassword`

| Propriedade             | Tipo                | Descrição                                   |
|-------------------------|---------------------|---------------------------------------------|
| `nomeUsuario`           | `string`            | Nome de usuário logado.                     |
| `usuarioController`     | `UsuarioController` | Controlador de operações relacionadas ao usuário. |
| `txtSenhaAtual`         | `TextBox`           | Campo de texto para entrada da senha atual. |
| `txtNovaSenha`          | `TextBox`           | Campo de texto para entrada da nova senha.  |
| `txtConfirmarNovaSenha` | `TextBox`           | Campo de texto para confirmar a nova senha. |
| `btnAlterarSenha`       | `Button`            | Botão para alterar a senha.                 |
| `lblErro`               | `Label`             | Rótulo para exibir mensagens de erro.       |
| `label1`                | `Label`             | Rótulo para "Senha Atual".                  |
| `label2`                | `Label`             | Rótulo para "Nova Senha".                   |
| `label3`                | `Label`             | Rótulo para "Confirmar Nova Senha".         |

### Métodos

#### `ComputeSha256Hash(string rawData)`

- **Descrição**: Calcula o hash SHA256 para a entrada fornecida.
- **Parâmetros**: 
  - `rawData` (`string`): Dados a serem hashados.
- **Retorno**: 
  - (`string`): Hash SHA256 calculado.

#### `IsValidPassword(string password)`

- **Descrição**: Verifica se a senha atende aos critérios de complexidade.
- **Parâmetros**: 
  - `password` (`string`): Senha a ser validada.
- **Retorno**: 
  - (`bool`): `true` se a senha for válida, caso contrário, `false`.

### Controllers

#### `UsuarioController`

| Método               | Descrição                                             |
|----------------------|-------------------------------------------------------|
| `CreateUsuario(Usuario usuario)` | Cria um novo usuário no banco de dados.               |
| `ReadUsuario(string nomeUsuario)` | Lê os dados de um usuário a partir do nome de usuário. |
| `UpdateUsuario(string nomeUsuario, string novaSenha)` | Atualiza a senha de um usuário.                      |

### Contexto de Dados

#### `DataContext`

- **Descrição**: Contexto do banco de dados utilizado para interagir com as tabelas e realizar operações CRUD.

---

### Telas e Formulários

#### `FormLogin`

- Tela de login onde o usuário pode inserir seu nome de usuário e senha para acessar o sistema.

#### `FormMain`

- Tela principal exibida após o login bem-sucedido, onde o usuário pode ver uma mensagem de boas-vindas e alterar sua senha.

#### `FormRegister`

- Tela de registro onde o usuário pode criar uma nova conta fornecendo um nome de usuário, senha e confirmação de senha.

#### `FormChangePassword`

- Tela onde o usuário pode alterar sua senha fornecendo a senha atual, nova senha e confirmação da nova senha.
---
