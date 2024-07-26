Cesar Augusto

## Dicionário de Dados

### Tabela: Usuario

| Campo     | Tipo         | Descrição                                   |
|-----------|--------------|---------------------------------------------|
| ID        | int          | Identificador único do usuário.             |
| usuario   | string       | Nome de usuário.                            |
| senha     | string       | Senha do usuário armazenada em hash SHA256. |
| saldo     | decimal      | Saldo do usuário.                           |

### Classe: FormLogin

| Propriedade    | Tipo           | Descrição                                                 |
|----------------|----------------|-----------------------------------------------------------|
| usuario        | TextBox        | Campo para entrada do nome de usuário.                    |
| senha          | TextBox        | Campo para entrada da senha.                              |
| btnLogin       | Button         | Botão para enviar as credenciais de login.                |
| btnRegistrar   | Button         | Botão para abrir o formulário de registro.                |
| lblMensagem    | Label          | Rótulo para exibir mensagens de erro ou sucesso.          |
| UsuarioLogado  | Usuario        | Instância do usuário logado.                              |

### Classe: FormRegistro

| Propriedade      | Tipo           | Descrição                                             |
|------------------|----------------|-------------------------------------------------------|
| usuario          | TextBox        | Campo para entrada do nome de usuário.                |
| senha            | TextBox        | Campo para entrada da senha.                          |
| confirmarSenha   | TextBox        | Campo para confirmar a senha.                         |
| btnRegistrar     | Button         | Botão para registrar o novo usuário.                  |
| lblMensagem      | Label          | Rótulo para exibir mensagens de erro ou sucesso.      |

### Classe: FormTrocaSenha

| Propriedade          | Tipo           | Descrição                                                 |
|----------------------|----------------|-----------------------------------------------------------|
| senhaAtual           | TextBox        | Campo para entrada da senha atual.                        |
| novaSenha            | TextBox        | Campo para entrada da nova senha.                         |
| confirmarNovaSenha   | TextBox        | Campo para confirmar a nova senha.                        |
| btnAlterarSenha      | Button         | Botão para alterar a senha.                               |
| lblMensagem          | Label          | Rótulo para exibir mensagens de erro ou sucesso.          |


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
