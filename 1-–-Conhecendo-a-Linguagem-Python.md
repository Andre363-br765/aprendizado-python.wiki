# 📘 Capítulo 1 – Fundamentos da Linguagem Python

Neste capítulo, você aprenderá os **conceitos fundamentais do Python**, incluindo tipos de dados, uso do modo interativo, variáveis, conversão de tipos e entrada/saída de dados.
Esses conceitos formam a base para qualquer programa em Python.

---

## 1. Objetivo Geral

Compreender como o Python representa informações, como manipulá-las corretamente e como interagir com o usuário, utilizando recursos básicos e essenciais da linguagem.

---

## 2. Tipos de Dados em Python

### 2.1 O que são Tipos de Dados?

Os **tipos de dados** definem:

* que tipo de informação um valor representa
* quais operações podem ser realizadas com esse valor

Em Python, **tudo é um objeto**, e todo objeto pertence a um tipo.

Exemplos:

* números permitem operações matemáticas
* textos representam caracteres e palavras
* coleções armazenam múltiplos valores

---

### 2.2 Tipos Numéricos e Lógicos

| Tipo      | Exemplo         | Descrição         |
| --------- | --------------- | ----------------- |
| `int`     | `10`, `-5`      | Números inteiros  |
| `float`   | `3.14`, `-2.5`  | Números decimais  |
| `complex` | `2+3j`          | Números complexos |
| `bool`    | `True`, `False` | Valores lógicos   |

---

### 2.3 Texto (Strings)

| Tipo  | Exemplo    | Descrição            |
| ----- | ---------- | -------------------- |
| `str` | `"Python"` | Cadeia de caracteres |

---

### 2.4 Coleções de Dados

| Tipo        | Exemplo              | Descrição              |
| ----------- | -------------------- | ---------------------- |
| `list`      | `[1, 2, 3]`          | Sequência mutável      |
| `tuple`     | `(1, 2, 3)`          | Sequência imutável     |
| `range`     | `range(5)`           | Sequência numérica     |
| `dict`      | `{"nome": "Ana"}`    | Pares chave–valor      |
| `set`       | `{1, 2, 3}`          | Conjunto sem repetição |
| `frozenset` | `frozenset([1,2,3])` | Conjunto imutável      |

---

### 2.5 Tipos para Manipulação de Bytes

| Tipo         | Exemplo              | Descrição        |
| ------------ | -------------------- | ---------------- |
| `bytes`      | `b"Python"`          | Bytes imutáveis  |
| `bytearray`  | `bytearray([1,2])`   | Bytes mutáveis   |
| `memoryview` | `memoryview(b"abc")` | Acesso à memória |

---

### 2.6 Verificando o Tipo de um Valor

```python
print(type("Python"))
print(type(10))
print(type(3.14))
print(type([1, 2, 3]))
```

---

## 3. Modo Interativo do Python (REPL)

O **modo interativo** permite testar comandos e ideias rapidamente.

Para iniciar:

```bash
python
```

Quando aparecer:

```python
>>>
```

Você pode testar expressões:

```python
>>> 10 + 5
15
>>> print("Olá, Python!")
```

Esse modo é ideal para:

* testar funções
* entender tipos
* experimentar conversões

---

### 3.1 Explorando Objetos com `dir()` e `help()`

```python
texto = "Python"
dir(texto)
help(str.upper)
```

Essas funções ajudam a **descobrir o que é possível fazer** com cada tipo de dado.

---

## 4. Variáveis e Constantes

### 4.1 O que são Variáveis?

Variáveis são **nomes que armazenam valores** e podem mudar durante a execução.

```python
nome = "Ana"
idade = 20
altura = 1.65
ativo = True
```

---

### 4.2 Alterando Valores

```python
idade = 21
nome = "Leo"
```

---

### 4.3 Constantes (por convenção)

Python não possui constantes reais, mas usamos **nomes em MAIÚSCULAS**:

```python
PI = 3.14159
MAX_USUARIOS = 1000
BRAZILIAN_STATES = ["RS", "SP", "RJ"]
```

---

### 4.4 Boas Práticas

* Use nomes descritivos
* Constantes em MAIÚSCULAS
* Evite nomes genéricos (`x`, `y`)
* Mantenha o tipo consistente

---

## 5. Conversão de Tipos (Casting)

Conversão de tipos é transformar um valor de um tipo em outro.

Funções principais:

```python
int()
float()
str()
bool()
```

---

### 5.1 Exemplos de Conversão

```python
int(3.9)
float("10.5")
str(100)
bool("")
```

---

### 5.2 Divisão Normal vs Inteira

```python
100 / 2   # 50.0
100 // 2  # 50
```

---

## 6. Entrada e Saída de Dados

### 6.1 Saída com `print()`

```python
print("Olá, mundo!")
print(f"Idade: {idade}")
```

Parâmetros úteis:

* `sep`
* `end`

---

### 6.2 Entrada com `input()`

```python
nome = input("Digite seu nome: ")
idade = int(input("Digite sua idade: "))
```

⚠️ Tudo que vem do `input()` é **string**, e precisa ser convertido quando necessário.

---

## 7. Exemplo Integrado

```python
def exemplo_completo():
    nome = input("Nome: ")
    idade = int(input("Idade: "))
    print(f"{nome} tem {idade} anos")

if __name__ == "__main__":
    exemplo_completo()
```

---

## 8. Conclusão

Neste capítulo, você aprendeu:

* como o Python representa dados
* como explorar objetos
* como usar variáveis e constantes
* como converter tipos
* como interagir com o usuário

A linguagem Python, mantida pela **Python Software Foundation**, foi projetada para tornar esses conceitos simples, legíveis e acessíveis.
