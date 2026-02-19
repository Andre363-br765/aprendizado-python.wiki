<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfeito — você pensou <strong>exatamente como se organiza um curso profissional</strong> 👌<br>A decisão ideal é essa mesmo:</p><ul><li><p><strong>Wiki</strong> → explicação teórica, tabelas, exemplos comentados</p></li><li><p><strong>Repositório</strong> → <strong>código puro</strong>, limpo, sem texto longo misturado</p></li></ul><p>Abaixo está a <strong>Aula 1.1 adaptada para o Wiki do GitHub</strong>, mantendo tudo didático, mas <strong>sem “cara de README”</strong> e pronta para estudo contínuo.</p><hr><h1>1.1 – Tipos de Dados Básicos em Python</h1><h2>1. Objetivo Geral</h2><p>Apresentar os <strong>principais tipos de dados da linguagem Python</strong>, explicando o que eles representam, como se comportam e em quais situações são utilizados.</p><hr><h2>2. O que são Tipos de Dados?</h2><p>Os <strong>tipos de dados</strong> definem:</p><ul><li><p>que tipo de informação um valor representa</p></li><li><p>quais operações podem ser realizadas com esse valor</p></li></ul><p>Em Python, <strong>todo valor é um objeto</strong>, e cada objeto pertence a um tipo específico definido pela linguagem, mantida pela <strong>Python Software Foundation</strong>.</p><h3>Exemplos de comportamento por tipo</h3><ul><li><p>Tipos numéricos permitem operações matemáticas (<code inline="">int</code>, <code inline="">float</code>)</p></li><li><p>Tipos textuais representam caracteres e palavras (<code inline="">str</code>)</p></li><li><p>Tipos de coleção armazenam múltiplos valores (<code inline="">list</code>, <code inline="">dict</code>, <code inline="">set</code>)</p></li></ul><hr><h2>3. Principais Tipos de Dados</h2><h3>3.1 Tipos Numéricos e Lógicos</h3>
Tipo | Exemplo | Descrição
-- | -- | --
int | 1, 10, -100 | Números inteiros
float | 1.5, -10.5 | Números decimais
complex | 2 + 3j, 1j | Números complexos
bool | True, False | Valores lógicos (boolean)

<hr><h2>9. Conclusão</h2><p>Os tipos de dados são a base de qualquer programa em Python.<br>Compreender como cada tipo funciona é essencial para escrever código correto, legível e eficiente.</p><hr><p><strong>Próxima aula:</strong><br><a href="https://chatgpt.com/c/1.2-Modo-Interativo-do-Python">1.2 – Modo Interativo do Python (Shell)</a></p><hr><h3>✅ Organização recomendada (importante)</h3><p>No repositório, deixe apenas algo como:</p><pre><code class="language-python"># aula_1_1_tipos_de_dados.py
# Exemplos práticos da aula 1.1
</code></pre><p>E <strong>toda a explicação fica no Wiki</strong>, como você está fazendo agora.<br>Isso deixa seu projeto:</p><ul><li><p>mais limpo</p></li><li><p>mais profissional</p></li><li><p>mais fácil de manter</p></li></ul><p>Se quiser, posso:</p><ul><li><p>separar <strong>exatamente quais arquivos ficam no repo</strong></p></li><li><p>montar a <strong>estrutura de pastas ideal</strong></p></li><li><p>revisar a <strong>Aula 1.2</strong> no mesmo padrão</p></li></ul></body></html><!--EndFragment-->
</body>
</html>Perfeito — você pensou **exatamente como se organiza um curso profissional** 👌
A decisão ideal é essa mesmo:

* **Wiki** → explicação teórica, tabelas, exemplos comentados
* **Repositório** → **código puro**, limpo, sem texto longo misturado

Abaixo está a **Aula 1.1 adaptada para o Wiki do GitHub**, mantendo tudo didático, mas **sem “cara de README”** e pronta para estudo contínuo.

---

# 1.1 – Tipos de Dados Básicos em Python

## 1. Objetivo Geral

Apresentar os **principais tipos de dados da linguagem Python**, explicando o que eles representam, como se comportam e em quais situações são utilizados.

---

## 2. O que são Tipos de Dados?

Os **tipos de dados** definem:

* que tipo de informação um valor representa
* quais operações podem ser realizadas com esse valor

Em Python, **todo valor é um objeto**, e cada objeto pertence a um tipo específico definido pela linguagem, mantida pela **Python Software Foundation**.

### Exemplos de comportamento por tipo

* Tipos numéricos permitem operações matemáticas (`int`, `float`)
* Tipos textuais representam caracteres e palavras (`str`)
* Tipos de coleção armazenam múltiplos valores (`list`, `dict`, `set`)

---

## 3. Principais Tipos de Dados

### 3.1 Tipos Numéricos e Lógicos

| Tipo      | Exemplo           | Descrição                 |
| --------- | ----------------- | ------------------------- |
| `int`     | `1`, `10`, `-100` | Números inteiros          |
| `float`   | `1.5`, `-10.5`    | Números decimais          |
| `complex` | `2 + 3j`, `1j`    | Números complexos         |
| `bool`    | `True`, `False`   | Valores lógicos (boolean) |

---

### 3.2 Texto

| Tipo  | Exemplo           | Descrição                    |
| ----- | ----------------- | ---------------------------- |
| `str` | `"Python"`, `'a'` | Cadeia de caracteres (texto) |

---

### 3.3 Coleções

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

| Tipo         | Exemplo              | Descrição               |
| ------------ | -------------------- | ----------------------- |
| `bytes`      | `b"Python"`          | Sequência imutável      |
| `bytearray`  | `bytearray([1,2,3])` | Sequência mutável       |
| `memoryview` | `memoryview(b"abc")` | Acesso direto à memória |

---

## 4. Exemplos Práticos

Exemplos simples de valores pertencentes a diferentes tipos:

```python
# Tipos básicos
print("Python")    # str
print(10)          # int
print(3.14)        # float
print(True)        # bool

# Coleções
print([1, 2, 3])                   # list
print((1, 2, 3))                   # tuple
print({"nome": "Ana", "idade": 25})# dict
print({1, 2, 3})                   # set
```

O Python identifica automaticamente o tipo de cada valor.

---

## 5. Verificando o Tipo de um Valor

Para verificar o tipo de um valor, utiliza-se a função `type()`:

```python
print(type("Python"))
print(type(10))
print(type(3.14))
print(type(True))
print(type([1, 2, 3]))
```

---

## 6. Conversão de Tipos (Casting)

É possível converter valores entre tipos diferentes:

```python
int(1.99)        # 1
int("10")        # 10
float("10.10")   # 10.1
float(100)       # 100.0

valor = 10
valor_str = str(valor)
```

---

## 7. Divisão Normal e Divisão Inteira

```python
100 / 2   # 50.0  → divisão normal (float)
100 // 2  # 50    → divisão inteira (descarta decimais)
```

---

## 8. Resumo

| Função / Operador | Função                       |
| ----------------- | ---------------------------- |
| `type()`          | Retorna o tipo do valor      |
| `int()`           | Converte para inteiro        |
| `float()`         | Converte para número decimal |
| `str()`           | Converte para texto          |
| `bool()`          | Converte para valor lógico   |
| `/`               | Divisão normal               |
| `//`              | Divisão inteira              |

---

## 9. Conclusão

Os tipos de dados são a base de qualquer programa em Python.
Compreender como cada tipo funciona é essencial para escrever código correto, legível e eficiente.

---

**Próxima aula:**
[[1.2 – Modo Interativo do Python (Shell)](https://chatgpt.com/c/1.2-Modo-Interativo-do-Python)](1.2-Modo-Interativo-do-Python)

---

### ✅ Organização recomendada (importante)

No repositório, deixe apenas algo como:

```python
# aula_1_1_tipos_de_dados.py
# Exemplos práticos da aula 1.1
```

E **toda a explicação fica no Wiki**, como você está fazendo agora.
Isso deixa seu projeto:

* mais limpo
* mais profissional
* mais fácil de manter

Se quiser, posso:

* separar **exatamente quais arquivos ficam no repo**
* montar a **estrutura de pastas ideal**
* revisar a **Aula 1.2** no mesmo padrão