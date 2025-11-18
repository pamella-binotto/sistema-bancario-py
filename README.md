# 🏦 Sistema Bancário Simples em Python

Este é um projeto de sistema bancário básico implementado em Python. Ele simula operações essenciais como depósito, saque, visualização de extrato, criação de usuários e contas correntes.

---

## ✨ Funcionalidades

O sistema oferece as seguintes operações, acessíveis através de um menu interativo:

* **[d] Depositar:** Realiza um depósito na conta. O valor deve ser positivo.
* **[s] Sacar:** Realiza um saque da conta, sujeito a **limites de valor e quantidade**.
* **[e] Extrato:** Exibe o saldo atual e o histórico de todas as transações (depósitos e saques).
* **[nc] Nova Conta:** Cria uma nova conta corrente vinculada a um usuário existente.
* **[lc] Listar Contas:** Exibe uma lista detalhada de todas as contas cadastradas.
* **[nu] Novo Usuário:** Cadastra um novo usuário no sistema (pessoa física).
* **[q] Sair:** Encerra a execução do programa.

---

## ⚙️ Regras de Negócio

O sistema aplica as seguintes regras para as operações financeiras:

| Operação | Regra |
| :--- | :--- |
| **Depósito** | Deve ser um valor positivo. |
| **Saque** | O valor **máximo por saque** é de **R$ 500.00**. |
| **Saque** | O **limite diário de saques** é de **3** operações. |
| **Saque** | Não é permitido sacar um valor superior ao **saldo** atual. |
| **Usuário** | O CPF do usuário deve ser único (não permite cadastro duplicado). |
| **Conta** | A agência é fixa: **"0001"**. |
| **Conta** | O número da conta é sequencial, iniciado em 1. |
| **Conta** | Uma conta só pode ser criada se o usuário (CPF) já estiver cadastrado. |

---

## 💻 Como Executar

1.  **Requisitos:** Certifique-se de ter o **Python 3** instalado em sua máquina.
2.  **Execução:** Salve o código em um arquivo chamado `banco.py` (ou nome similar) e execute-o via terminal:

    ```bash
    python banco.py
    ```

3.  **Uso:** Siga as instruções no menu apresentado para interagir com o sistema.

---

## 🛠️ Detalhes da Implementação

O código está estruturado em **funções** para organizar as diferentes operações do sistema, conforme o paradigma de **Programação Estruturada**.

### Parâmetros de Funções

O projeto faz uso estratégico de _positional-only arguments_ (`/`) e _keyword-only arguments_ (`*`) em algumas funções, o que força a forma como os argumentos devem ser passados, melhorando a clareza e robustez do código.

| Função | Assinatura | Descrição |
| :--- | :--- | :--- |
| `depositar` | `(saldo, valor, extrato, /)` | Argumentos passados **apenas por posição**. |
| `sacar` | `(*, saldo, valor, extrato, limite, numero_saques, limite_saques)` | Argumentos passados **apenas por nome (keyword)**. |
| `exibir_extrato` | `(saldo, /, *, extrato)` | **Misto** (Saldo por posição, Extrato por nome). |

### Estrutura de Dados

* **Usuários:** Armazenados em uma lista de dicionários, contendo `nome`, `data_nascimento`, `cpf` e `endereco`.
* **Contas:** Armazenadas em uma lista de dicionários, contendo `agencia`, `numero_conta` e o dicionário completo do `usuario` ao qual está vinculada.
* **Variáveis Globais (em `main`):** `saldo`, `limite`, `extrato`, `numero_saques`, `usuarios` e `contas` são mantidas no escopo da função `main` para simular o estado da aplicação.