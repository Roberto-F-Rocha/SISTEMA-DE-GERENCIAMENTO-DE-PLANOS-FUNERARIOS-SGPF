## Cadastrar Cliente

### Identificação
- **Nome:** Cadastrar Cliente
- **Código:** UC-01
- **Ator Principal:** Funcionário da Funerária
- **Atores Secundários:** —
- **Módulo:** Gestão de Clientes

---
### Descrição

Este caso de uso descreve o processo de cadastro de um cliente no sistema da funerária, permitindo que um funcionário registre as informações pessoais, contato e status do cliente, conforme as regras definidas no modelo `ClienteFuneraria`.

---
### Pré-condições

- O funcionário deve estar autenticado no sistema.
- Deve existir ao menos um **Status de Cliente** cadastrado na tabela `FunerariaStatus`, com categoria `cliente`.

---
### Pós-condições

- O cliente é armazenado no banco de dados.
    
- O cliente passa a possuir um status válido.
    
- As informações de criação e atualização ficam associadas ao funcionário responsável.

---
### Fluxo Principal

1. O funcionário seleciona a opção **Cadastrar Cliente**.
2. O sistema solicita os dados do cliente:
    - Nome
    - CPF
    - Data de nascimento
    - Telefone
    - Endereço
    - E-mail
    - Status do cliente
3. O funcionário informa os dados solicitados.
4. O sistema valida:
    - Formato e validade do CPF.
    - Formato do telefone.
    - Se a data de nascimento não é futura.
    - Se o CPF ainda não está cadastrado.
5. O sistema registra o cliente no banco de dados.
6. O sistema associa o funcionário como responsável pelo cadastro e atualização.
7. O sistema confirma o cadastro do cliente.

---
### Fluxos Alternativos

#### FA01 — CPF inválido
- No passo 4, se o CPF for inválido:
    - O sistema interrompe o cadastro.
    - O sistema informa que o CPF é inválido.
#### FA02 — CPF já cadastrado
- No passo 4, se o CPF já existir:
    - O sistema impede o cadastro.
    - O sistema informa que o CPF já está em uso.
#### FA03 — Data de nascimento futura
- No passo 4, se a data de nascimento for maior que a data atual:
    - O sistema rejeita o cadastro.
    - O sistema exibe mensagem de erro.

---
### Regras de Negócio
- **RN01:** O CPF do cliente deve ser único e válido.
- **RN02:** A data de nascimento não pode ser futura.
- **RN03:** O status do cliente deve pertencer à categoria `cliente`.

---
### Dados Envolvidos
- `ClienteFuneraria`
- `FunerariaStatus`
- `FuncionarioFuneraria`