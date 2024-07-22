# Dicionário de Dados

## Tabela: Usuario

| Campo      | Tipo de Dados     | Descrição                         |
|------------|-------------------|-----------------------------------|
| ID         | int               | Identificador único do usuário    |
| usuario    | string            | Nome de usuário                   |
| senha      | string            | Senha do usuário (hash SHA256)    |
| saldo      | decimal           | Saldo financeiro do usuário       |

## Campos

### ID
- Tipo: int
- Descrição: Identificador único para cada usuário.

### usuario
- Tipo: string
- Descrição: Nome de usuário que o usuário utiliza para login.
- Restrições: Deve ser único.

### senha
- Tipo: string
- Descrição: Senha do usuário armazenada como hash SHA256.
- Restrições: Deve ser confirmada no momento do registro e da troca de senha.

### saldo
- Tipo: decimal
- Descrição: Saldo financeiro do usuário.
- Restrições: Não pode ser negativo.
