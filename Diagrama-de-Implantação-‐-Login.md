Cesar Augusto

# Diagrama de Implantação

Este documento descreve o diagrama de implantação do sistema. O diagrama de implantação ilustra a arquitetura física do sistema, mostrando como os componentes de software são distribuídos entre os nodos de hardware.

## Visão Geral

![WhatsApp Image 2024-07-23 at 20 36 08](https://github.com/user-attachments/assets/b47f4f9e-7d50-4079-9d45-940e85e0ec5f)

## Componentes

### Usuário
- O usuário interage com o sistema através de uma interface gráfica Windows Forms.

### Cliente Windows Forms
- Este é o aplicativo que o usuário final utiliza. Ele acessa diferentes interfaces e se comunica com o servidor para realizar diversas operações.

### Interfaces do Cliente
- **Interface de Registro**: Permite que o usuário registre novos dados no sistema.
- **Interface de Login**: Permite que o usuário faça login no sistema.
- **Interface de Alteração de Senha**: Permite que o usuário altere sua senha.

### Servidor
- **Servidor Web API**: Recebe e processa solicitações enviadas pelo cliente. Ele se comunica com o banco de dados para realizar operações CRUD.

### Banco de Dados
- **Banco de Dados SQL Server**: Armazena todos os dados persistentes do sistema.

## Fluxo de Comunicação

1. **Usuário** acessa o **Cliente Windows Forms**.
2. **Cliente Windows Forms** acessa as interfaces de Registro, Login e Alteração de Senha conforme necessário.
3. **Cliente Windows Forms** envia solicitações ao **Servidor Web API**.
4. **Servidor Web API** se conecta ao **Banco de Dados SQL Server** para realizar operações de leitura e escrita.

## Conexões

- O **Cliente Windows Forms** envia solicitações ao **Servidor Web API**.
- O **Servidor Web API** realiza conexões com o **Banco de Dados SQL Server** para armazenar e recuperar dados.
