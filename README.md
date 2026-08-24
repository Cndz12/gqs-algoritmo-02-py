# Verificador de Par ou Ímpar

## Sobre o projeto

Este projeto consiste em um algoritmo simples desenvolvido em **Python** capaz de verificar se um número inteiro informado pelo usuário é **par ou ímpar**.

O programa recebe um número através do teclado, realiza uma operação matemática utilizando o operador de módulo (`%`) e informa o resultado na tela.

---

## Tecnologias utilizadas

| Tecnologia | Utilização                          |
| ---------- | ----------------------------------- |
| Python     | Desenvolvimento do algoritmo        |
| GitHub     | Hospedagem do código e documentação |
| Markdown   | Documentação do projeto             |

---

## Código do programa

```python
# Verificador de número par ou ímpar

numero = int(input("Digite um número inteiro: "))

if numero % 2 == 0:
    print(f"O número {numero} é PAR.")
else:
    print(f"O número {numero} é ÍMPAR.")
```

---

## Como o algoritmo funciona?

O programa solicita que o usuário digite um número inteiro.

Em seguida, é utilizado o operador `%`, conhecido como **operador de módulo**, que retorna o resto de uma divisão.

Um número é considerado **par** quando o resto da divisão por 2 é igual a 0.

Caso o resto seja diferente de 0, o número é considerado **ímpar**.

### Principais comandos utilizados

* `input()` → Recebe uma informação digitada pelo usuário.
* `int()` → Converte o valor recebido para um número inteiro.
* `if` → Verifica uma condição.
* `else` → Executa uma ação caso a condição seja falsa.
* `print()` → Exibe uma mensagem no console.
* `%` → Calcula o resto da divisão entre dois números.

---

## Como executar o programa

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/gqs-algoritmo-02-py.git
```

### 2. Entre na pasta do projeto

```bash
cd gqs-algoritmo-02-py
```

### 3. Execute o programa

```bash
python main.py
```

Caso necessário, utilize:

```bash
python3 main.py
```

---

## 📺 Exemplo de execução

### Exemplo 1

```text
Digite um número inteiro: 10
O número 10 é PAR.
```

### Exemplo 2

```text
Digite um número inteiro: 7
O número 7 é ÍMPAR.
```

---

## Estrutura do projeto

```text
gqs-algoritmo-02-py/
│
├── main.py
└── README.md
```

---

## Sobre o autor

**Desenvolvido por:** Vitor Hugo Xavier Afonso Dos Santos

Projeto desenvolvido para a disciplina de **Gestão e Qualidade de Software**.

**Professor:** Daniel Henrique Matos de Paiva
