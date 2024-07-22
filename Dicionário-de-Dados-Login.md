# Dicionário de Dados

## Tabela: Usuario

| Campo      | Tipo de Dados     | Descrição                         | Restrições                                   | Exemplo                 |
|------------|-------------------|-----------------------------------|---------------------------------------------|-------------------------|
| ID         | int               | Identificador único do usuário    | Chave primária, Auto-incremento             | 1                       |
| usuario    | string            | Nome de usuário                   | Único, Não nulo, Máx. 50 caracteres         | "joaosilva"             |
| senha      | string            | Senha do usuário (hash SHA256)    | Não nulo, Máx. 64 caracteres                | "5e884898da28047151d0e56f8dc6292773603d0d6aabbdd3" |
| saldo      | decimal(18, 2)    | Saldo financeiro do usuário       | Não nulo, Valor inicial 0.00                | 1000.50                 |

### Descrições Detalhadas

#### ID
- **Tipo:** int
- **Descrição:** Identificador único para cada usuário.
- **Restrições:** 
  - Chave primária: Garante que cada usuário tenha um identificador único.
  - Auto-incremento: Valor gerado automaticamente pelo banco de dados.
- **Exemplo:** 1

#### usuario
- **Tipo:** string
- **Descrição:** Nome de usuário que o usuário utiliza para login.
- **Restrições:** 
  - Único: Não pode haver dois usuários com o mesmo nome de usuário.
  - Não nulo: O campo não pode ser deixado vazio.
  - Máx. 50 caracteres: Limita o tamanho do nome de usuário.
- **Exemplo:** "joaosilva"

#### senha
- **Tipo:** string
- **Descrição:** Senha do usuário armazenada como hash SHA256.
- **Restrições:** 
  - Não nulo: O campo não pode ser deixado vazio.
  - Máx. 64 caracteres: Limita o tamanho do hash da senha.
- **Exemplo:** "5e884898da28047151d0e56f8dc6292773603d0d6aabbdd3"

#### saldo
- **Tipo:** decimal(18, 2)
- **Descrição:** Saldo financeiro do usuário.
- **Restrições:** 
  - Não nulo: O campo não pode ser deixado vazio.
  - Valor inicial 0.00: O saldo inicial ao criar um novo usuário é zero.
- **Exemplo:** 1000.50
