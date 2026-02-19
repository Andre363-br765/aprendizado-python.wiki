# 1 – Conhecendo a Linguagem Python

## Objetivo do Módulo

Apresentar os **conceitos fundamentais da linguagem Python**, focando em tipos de dados, uso do modo interativo, variáveis, conversão de tipos e entrada/saída de informações.

Este módulo serve como **base para todos os próximos conteúdos**.

---

## 📘 Conteúdos

1. Tipos de dados básicos
2. Modo interativo e funções úteis
3. Variáveis e constantes
4. Conversão de tipos (casting)
5. Entrada e saída de dados

---

## 📚 Índice das Aulas

| Aula | Título                    | Conteúdo Principal                       |
| ---- | ------------------------- | ---------------------------------------- |
| 1.1  | 🧩 Tipos de Dados Básicos | `int`, `float`, `str`, `bool` e `type()` |
| 1.2  | 💬 Modo Interativo        | Uso do terminal e função `dir()`         |
| 1.3  | 📦 Variáveis e Constantes | Mutabilidade, convenções e boas práticas |
| 1.4  | 🔄 Conversão de Tipos     | `int()`, `float()`, `str()`, `bool()`    |
| 1.5  | 🖥️ Entrada e Saída       | `print()`, `input()`, `sep` e `end`      |

---

## 🧩 Aula 1.1 – Tipos de Dados Básicos

### Tipos principais

| Tipo      | Exemplo         | Descrição       |
| --------- | --------------- | --------------- |
| `int`     | `10`            | Número inteiro  |
| `float`   | `3.14`          | Número decimal  |
| `complex` | `2 + 3j`        | Número complexo |
| `bool`    | `True`, `False` | Lógico          |
| `str`     | `"Olá, mundo!"` | Texto           |

💡 Use `type(valor)` para identificar o tipo de um dado.

---

## 💬 Aula 1.2 – Modo Interativo e Ferramentas Úteis

O **modo interativo** permite testar comandos rapidamente sem criar arquivos.

Pode ser acessado por:

* Terminal → `python` ou `python3`
* IDLE
* `python -i arquivo.py`

### Função útil: `dir()`

```python
texto = "Python"
print(dir(texto))
```

Mostra métodos e atributos disponíveis para um objeto, facilitando a exploração da linguagem.

---

## 📦 Aula 1.3 – Variáveis e Constantes

### Variáveis

Armazenam valores que podem mudar:

```python
nome = "Ana"
idade = 20
altura = 1.65
```

### Constantes (convenção)

Valores que não devem ser alterados:

```python
PI = 3.14159
TAXA = 0.05
```

### Boas práticas

* Use nomes claros (`idade_usuario`)
* Não sobrescreva palavras reservadas
* Constantes em MAIÚSCULAS

---

## 🔄 Aula 1.4 – Conversão de Tipos (Casting)

```python
int(3.14)
float("10.5")
str(100)
bool(0)
```

### Divisão

```python
100 / 2   # divisão normal (float)
100 // 2  # divisão inteira
```

---

## 🖥️ Aula 1.5 – Funções de Entrada e Saída

### Saída com `print()`

```python
print("Nome:", nome)
print(f"Idade: {idade}")
```

### Parâmetros úteis

| Parâmetro | Função         |
| --------- | -------------- |
| `sep`     | Separador      |
| `end`     | Final da linha |

### Entrada com `input()`

```python
idade = int(input("Digite sua idade: "))
```

⚠️ `input()` sempre retorna **string**.

---

## 📘 Resumo Geral

| Tema            | Conceito                       |
| --------------- | ------------------------------ |
| Tipos de dados  | Formas de armazenar informação |
| Modo interativo | Testes rápidos                 |
| Variáveis       | Valores mutáveis               |
| Constantes      | Valores fixos                  |
| Casting         | Conversão de tipos             |
| Entrada/Saída   | Comunicação com usuário        |

---

## ✅ Boas Práticas Gerais

* Use nomes claros
* Converta tipos antes de cálculos
* Prefira **f-strings**
* Teste ideias no modo interativo

A linguagem Python é mantida pela **Python Software Foundation**, com foco em simplicidade, legibilidade e produtividade.

---

**Próxima aula:**
[2.1 – Operações Aritméticas](../2_operacoes/1_operacoes_aritmeticas.md)

---

### ✔️ Observação final

Essa estrutura ficou **perfeita para Wiki**:

* leitura rápida
* consulta fácil
* sem excesso de teoria
* ótima para iniciantes reais

Se quiser, posso:

* condensar o **Módulo 2** no mesmo estilo
* criar um **sumário geral do Wiki**
* ou transformar isso num **curso navegável por links**