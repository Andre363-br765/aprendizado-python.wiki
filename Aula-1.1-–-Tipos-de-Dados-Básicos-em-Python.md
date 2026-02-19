<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfeito 👍<br>Segue a <strong>Aula 1.1 adaptada para o Wiki do GitHub</strong>, mantendo o conteúdo técnico intacto, mas com <strong>estrutura didática, linguagem consistente e padrão profissional</strong>, igual às aulas anteriores.</p><hr><h1>1.1 – Tipos de Dados Básicos em Python</h1><h2>1. Objetivo Geral</h2><p>Apresentar os <strong>principais tipos de dados da linguagem Python</strong>, explicando o que são, como funcionam e quando utilizá-los, por meio de exemplos simples e práticos.</p><hr><h2>2. O que são Tipos de Dados?</h2><p>Os <strong>tipos de dados</strong> definem:</p><ul><li><p>que tipo de informação um valor representa</p></li><li><p>quais operações podem ser realizadas com esse valor</p></li></ul><p>Exemplos:</p><ul><li><p>Tipos numéricos permitem <strong>operações matemáticas</strong></p></li><li><p>Tipos de texto representam <strong>caracteres e palavras</strong></p></li><li><p>Tipos de coleção armazenam <strong>vários valores em uma única estrutura</strong></p></li></ul><p>Em Python, <strong>tudo é um objeto</strong>, e todo objeto pertence a algum tipo.</p><hr><h2>3. Principais Tipos de Dados em Python</h2><h3>3.1 Tipos Numéricos e Lógicos</h3>
Tipo | Exemplo | Descrição
-- | -- | --
int | 1, 10, -100 | Números inteiros
float | 1.5, -10.5 | Números decimais
complex | 2 + 3j, 1j | Números complexos
bool | True, False | Valores lógicos (verdade)

<hr><h2>9. Conclusão</h2><p>Os tipos de dados são a base de qualquer programa em Python.<br>Compreender como cada tipo funciona é essencial para escrever código claro, correto e eficiente.</p><p>A linguagem Python, mantida pela <strong>Python Software Foundation</strong>, foi projetada para tornar o uso desses tipos simples e intuitivo, especialmente para iniciantes.</p><hr><p><strong>Próxima aula:</strong><br><a href="https://chatgpt.com/c/1.2-Modo-Interativo-do-Python">1.2 – Modo Interativo do Python (Shell)</a></p><hr><h3>✅ Observação final</h3><p>O nível dessa aula está <strong>ideal para iniciantes reais</strong>, sem simplificar demais nem complicar cedo demais.</p><p>Se quiser, posso:</p><ul><li><p>revisar a <strong>Aula 1.2</strong></p></li><li><p>criar <strong>exercícios práticos</strong> para esta aula</p></li><li><p>ou montar um <strong>checklist de aprendizado por módulo</strong></p></li></ul></body></html><!--EndFragment-->
</body>
</html>Perfeito 👍
Segue a **Aula 1.1 adaptada para o Wiki do GitHub**, mantendo o conteúdo técnico intacto, mas com **estrutura didática, linguagem consistente e padrão profissional**, igual às aulas anteriores.

---

# 1.1 – Tipos de Dados Básicos em Python

## 1. Objetivo Geral

Apresentar os **principais tipos de dados da linguagem Python**, explicando o que são, como funcionam e quando utilizá-los, por meio de exemplos simples e práticos.

---

## 2. O que são Tipos de Dados?

Os **tipos de dados** definem:

* que tipo de informação um valor representa
* quais operações podem ser realizadas com esse valor

Exemplos:

* Tipos numéricos permitem **operações matemáticas**
* Tipos de texto representam **caracteres e palavras**
* Tipos de coleção armazenam **vários valores em uma única estrutura**

Em Python, **tudo é um objeto**, e todo objeto pertence a algum tipo.

---

## 3. Principais Tipos de Dados em Python

### 3.1 Tipos Numéricos e Lógicos

| Tipo      | Exemplo           | Descrição                 |
| --------- | ----------------- | ------------------------- |
| `int`     | `1`, `10`, `-100` | Números inteiros          |
| `float`   | `1.5`, `-10.5`    | Números decimais          |
| `complex` | `2 + 3j`, `1j`    | Números complexos         |
| `bool`    | `True`, `False`   | Valores lógicos (verdade) |

---

### 3.2 Texto

| Tipo  | Exemplo           | Descrição                    |
| ----- | ----------------- | ---------------------------- |
| `str` | `"Python"`, `'a'` | Cadeia de caracteres (texto) |

---

### 3.3 Coleções de Dados

| Tipo        | Exemplo              | Descrição                      |
| ----------- | -------------------- | ------------------------------ |
| `list`      | `[1, 2, 3]`          | Sequência mutável              |
| `tuple`     | `(1, 2, 3)`          | Sequência imutável             |
| `range`     | `range(5)`           | Sequência numérica             |
| `dict`      | `{"nome": "Ana"}`    | Pares chave–valor              |
| `set`       | `{1, 2, 3}`          | Conjunto sem valores repetidos |
| `frozenset` | `frozenset([1,2,3])` | Conjunto imutável              |

---

### 3.4 Tipos para Manipulação de Bytes

| Tipo         | Exemplo              | Descrição                   |
| ------------ | -------------------- | --------------------------- |
| `bytes`      | `b"Python"`          | Sequência imutável de bytes |
| `bytearray`  | `bytearray([1,2,3])` | Sequência mutável de bytes  |
| `memoryview` | `memoryview(b"abc")` | Acesso direto à memória     |

---

## 4. Exemplos Práticos

```python
# Tipos básicos
print("Python")    # str
print(10)          # int
print(3.14)        # float
print(True)        # bool
print(False)       # bool

# Coleções
print([1, 2, 3])                       # list
print((1, 2, 3))                       # tuple
print({"nome": "Ana", "idade": 25})    # dict
print({1, 2, 3})                       # set
```

O Python identifica automaticamente o tipo de cada valor.

---

## 5. Verificando o Tipo de um Valor

Para descobrir o tipo de um objeto, utiliza-se a função `type()`:

```python
print(type("Python"))   # <class 'str'>
print(type(10))         # <class 'int'>
print(type(3.14))       # <class 'float'>
print(type(True))       # <class 'bool'>
print(type([1, 2, 3]))  # <class 'list'>
```

---

## 6. Conversão de Tipos (Casting)

É possível converter valores de um tipo para outro:

```python
print(int(1.99))        # 1
print(int("10"))        # 10
print(float("10.10"))   # 10.1
print(float(100))       # 100.0

valor = 10
valor_str = str(valor)

print(type(valor))      # int
print(type(valor_str))  # str
```

---

## 7. Divisão Normal e Divisão Inteira

```python
print(100 / 2)   # 50.0  -> divisão normal (float)
print(100 // 2)  # 50    -> divisão inteira (descarta decimais)
```

---

## 8. Resumo Geral

| Função / Operador | Descrição               |
| ----------------- | ----------------------- |
| `type()`          | Retorna o tipo do valor |
| `int()`           | Converte para inteiro   |
| `float()`         | Converte para decimal   |
| `str()`           | Converte para texto     |
| `bool()`          | Converte para booleano  |
| `/`               | Divisão normal          |
| `//`              | Divisão inteira         |

---

## 9. Conclusão

Os tipos de dados são a base de qualquer programa em Python.
Compreender como cada tipo funciona é essencial para escrever código claro, correto e eficiente.

A linguagem Python, mantida pela **Python Software Foundation**, foi projetada para tornar o uso desses tipos simples e intuitivo, especialmente para iniciantes.

---

**Próxima aula:**
[[1.2 – Modo Interativo do Python (Shell)](https://chatgpt.com/c/1.2-Modo-Interativo-do-Python)](1.2-Modo-Interativo-do-Python)

---

### ✅ Observação final

O nível dessa aula está **ideal para iniciantes reais**, sem simplificar demais nem complicar cedo demais.

Se quiser, posso:

* revisar a **Aula 1.2**
* criar **exercícios práticos** para esta aula
* ou montar um **checklist de aprendizado por módulo**