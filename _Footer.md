# Diagrama de Sequência

![WhatsApp Image 2024-07-22 at 13 43 07](https://github.com/user-attachments/assets/47adacea-fdf8-4568-80f4-1fd5d7f941e6)


## Finalidade do Diagrama de Sequência

O **Diagrama de Sequência é uma ferramenta poderosa que ilustra a interação entre objetos em um sistema em ordem cronológica. Este tipo de diagrama é essencial para compreender:

- **A Ordem dos Eventos**: Mostra a sequência de mensagens trocadas entre os objetos participantes de uma interação.
- **A Comunicação Entre Objetos**: Destaca como os objetos colaboram para executar um fluxo específico do sistema.
- **Detalhes de Implementação**: Ajuda desenvolvedores a compreender o comportamento dinâmico do sistema, ideal para planejamento e implementação de funcionalidades complexas.
- **Identificação de Requisitos**: Fornece insights sobre os requisitos funcionais e ajuda a identificar possíveis melhorias ou refatorações.

## Descrição do Diagrama de Sequência

### Componentes e Fluxo:

1. **Usuário**:
   - Interage com a aplicação, iniciando ações como login, registro, e troca de senha.

2. **Application**:
   - **`ApplicationConfiguration.Initialize()`**: Inicializa a configuração do aplicativo.
   - **`Application.Run(new FormLogin())`**: Inicia a aplicação com o formulário de login.

3. **FormLogin**:
   - Recebe a interação inicial do usuário para login.
   - **Clique em "Registrar"**: O usuário decide criar uma nova conta, acionando a abertura do `FormRegistro`.
   - **Preenchimento de dados de login**: O usuário insere seu nome e senha.
   - **Hash da senha (SHA256)**: A senha é criptografada para segurança.
   - **Validação de credenciais**: Verifica se o usuário e senha são válidos, interagindo com o banco de dados.
   - **Notificação de erro de autenticação**: Informa o usuário caso as credenciais sejam inválidas.

4. **FormRegistro**:
   - **Preenchimento de dados de registro (usuário, senha, confirmaçãoSenha)**: Captura as informações do novo usuário.
   - **Validação de dados de entrada**: Confirma que todos os dados necessários estão corretos.
   - **Hash da senha (SHA256)**: Criptografa a senha do usuário.
   - **Verificação de existência de usuário**: Checa se o nome de usuário já está em uso.
   - **Inserção de novo usuário**: Adiciona o novo usuário ao banco de dados.
   - **Confirmação de registro**: Notifica que o registro foi bem-sucedido.

5. **FormTrocaSenha**:
   - **Clique em "Trocar Senha"**: O usuário inicia o processo de alteração de senha.
   - **Preenchimento de senha atual e nova senha (senhaAtual, novaSenha, confirmaçãoSenhaNova)**: Captura as informações de troca de senha.
   - **Verificação de senha atual**: Confirma se a senha atual inserida está correta.
   - **Validação de nova senha**: Checa a confirmação e a força da nova senha.
   - **Hash da nova senha (SHA256)**: Criptografa a nova senha do usuário.
   - **Atualização de senha no banco**: Atualiza a senha do usuário no banco de dados.
   - **Confirmação de atualização**: Notifica que a troca de senha foi bem-sucedida.

6. **BancoDeDados**:
   - **Validação de credenciais (usuário, senhaHash)**: Verifica as credenciais do usuário durante o login.
   - **Inserção e atualização de dados do usuário**: Manipula as operações de registro e atualização de senha no banco de dados.

7. **FormMain**:
   - **Inicialização do FormMain**: Após login bem-sucedido, o `FormMain` é carregado.
   - **Exibe mensagem "Bem-vindo {nome}"**: Dá boas-vindas ao usuário logado.
   - **Exibição de mensagem de sucesso**: Notifica o usuário de operações concluídas com êxito.

### Considerações Finais

Este diagrama de sequência descreve claramente o fluxo de eventos em um aplicativo de gerenciamento de usuários, destacando as interações entre formulários de login, registro e troca de senha, além da comunicação com o banco de dados. Ele serve como um guia útil para entender o comportamento dinâmico do sistema, essencial para desenvolvimento, teste e manutenção do software.

Se você tiver mais dúvidas ou precisar de informações adicionais sobre o diagrama, sinta-se à vontade para perguntar!
