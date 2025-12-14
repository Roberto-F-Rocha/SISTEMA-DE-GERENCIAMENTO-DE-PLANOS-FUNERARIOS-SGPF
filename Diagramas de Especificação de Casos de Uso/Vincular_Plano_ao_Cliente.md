## Vincular Plano ao Cliente

### Identificação

- **Nome:** Vincular Plano ao Cliente
- **Código:** UC-02
- **Ator Principal:** Funcionário da Funerária
- **Atores Secundários:** —
- **Módulo:** Gestão de Planos Funerários

---
### Descrição

Este caso de uso descreve o processo de vinculação de um plano funerário a um cliente, definindo o período de vigência do plano, conforme as regras implementadas no modelo `ClientePlano`.

---
### Pré-condições

- O funcionário deve estar autenticado no sistema.
- O cliente deve estar previamente cadastrado.
- O plano funerário deve estar previamente cadastrado.
- O plano deve possuir status válido.

---
### Pós-condições

- O plano fica vinculado ao cliente.
- O plano passa a constar como ativo para o cliente.
- A data de fim pode ser calculada automaticamente, conforme o tipo de renovação.

---
### Fluxo Principal

1. O funcionário seleciona a opção **Vincular Plano ao Cliente**.
2. O sistema solicita:
    - Cliente
    - Plano funerário
    - Data de início
3. O funcionário informa os dados solicitados.
4. O sistema verifica se o cliente já possui vínculo com o mesmo plano.
5. O sistema identifica se o plano possui tipo de renovação associado.
6. O sistema calcula automaticamente a data de fim, caso a duração em dias esteja definida.
7. O sistema registra a vinculação do plano ao cliente como ativa.
8. O sistema confirma a operação.

---
### Fluxos Alternativos

#### FA01 — Plano já vinculado ao cliente
- No passo 4, se o vínculo já existir:
    - O sistema bloqueia a operação.
    - O sistema informa que o plano já está vinculado ao cliente.
#### FA02 — Tipo de renovação sem duração definida
- No passo 6, se o plano possuir tipo de renovação sem duração:
    - O sistema exige o preenchimento manual da data de fim.
    - Caso não seja informada, o sistema retorna erro.

---
### Regras de Negócio

- **RN01:** Um cliente não pode ter o mesmo plano vinculado mais de uma vez.
- **RN02:** A data de fim não pode ser anterior à data de início.
- **RN03:** Se houver tipo de renovação com duração definida, a data de fim deve ser calculada automaticamente.
- **RN04:** O plano vinculado inicia-se como ativo.

---
### Dados Envolvidos

- `ClientePlano`
- `ClienteFuneraria`
- `PlanoFuneraria`
- `FunerariaTipos`