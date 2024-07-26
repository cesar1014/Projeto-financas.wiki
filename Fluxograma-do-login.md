Cesar Augusto

# Descrições dos Diagramas

![WhatsApp Image 2024-07-22 at 13 16 31](https://github.com/user-attachments/assets/8b3bdca5-f7a9-4865-8ed5-100a0fa91929)


## Diagrama de Login (FormLogin)

- **Início**: Usuário abre o `FormLogin`.
- **Ação**: Usuário clica no botão 'Login'.
- **Processo**: O sistema realiza o hash da senha digitada.
- **Verificação**: O sistema verifica a combinação de usuário e senha no banco de dados.
- **Decisão**: 
  - Se o usuário ou a senha estão incorretos, exibe um erro de login.
  - Se o usuário e a senha estão corretos, exibe uma mensagem de sucesso, abre o `FormMain` e oculta o `FormLogin`.

![WhatsApp Image 2024-07-22 at 13 18 00](https://github.com/user-attachments/assets/9f81e898-2da5-4856-b060-afdf963db71c)

## Diagrama de Alteração de Senha (FormTrocaSenha)

- **Início**: Usuário abre o `FormTrocaSenha`.
- **Ação**: Usuário clica no botão 'Alterar Senha'.
- **Processo**: Validações da senha:
  - Senha inválida, exibe erro de senha.
  - Nova senha igual à atual, exibe erro de senha igual.
  - Nova senha e confirmação diferentes, exibe erro de senhas diferentes.
  - Senhas válidas e diferentes, continua o processo.
- **Verificação**: Realiza o hash da senha atual e verifica no banco de dados.
- **Decisão**: 
  - Senha atual incorreta, exibe erro de senha atual.
  - Senha atual correta, realiza o hash da nova senha, atualiza no banco de dados, exibe mensagem de sucesso e fecha o formulário de alteração de senha.

![WhatsApp Image 2024-07-22 at 13 16 09](https://github.com/user-attachments/assets/41cadf79-8aea-44ce-9cd7-83ec6ee280af)

## Diagrama de Registro (FormRegistro)

- **Início**: Usuário abre o `FormRegistro`.
- **Ação**: Usuário clica no botão 'Registrar'.
- **Processo**: Validações da senha:
  - Senha inválida, exibe erro de senha.
  - Senhas não coincidem, exibe erro de senhas diferentes.
  - Senhas válidas e iguais, continua o processo.
- **Processo**: Realiza o hash da senha.
- **Ação**: Cria o usuário no banco de dados, exibe mensagem de sucesso e fecha o formulário de registro.
