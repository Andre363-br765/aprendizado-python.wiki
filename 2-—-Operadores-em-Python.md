Perfeito, entendi bem 👍
Vou **retranscrever a Aula 2 inteira** (2.1 → 2.6) deixando:

* ✨ **menos repetitiva**
* 🌊 **mais fluida**
* 🧠 **mais fácil para iniciantes**
* 📚 **com cara de Wiki** (explicações diretas + exemplos claros)

Vou manter **o conteúdo técnico**, mas cortar redundâncias e organizar melhor o fluxo.

---

# 🧮 Aula 2 — Operadores em Python

Nesta aula, você vai aprender como o Python **realiza cálculos, comparações, atribuições e decisões lógicas** usando operadores.

Esses operadores são a base para criar **condições**, **regras** e **comportamentos inteligentes** nos programas.

---

## 📘 2.1 Operadores Aritméticos

Os operadores aritméticos permitem realizar **cálculos matemáticos**.

### Operadores disponíveis

| Operador | Função          | Exemplo   | Resultado |
| -------- | --------------- | --------- | --------- |
| `+`      | Soma            | `10 + 5`  | `15`      |
| `-`      | Subtração       | `10 - 5`  | `5`       |
| `*`      | Multiplicação   | `10 * 5`  | `50`      |
| `/`      | Divisão         | `10 / 5`  | `2.0`     |
| `//`     | Divisão inteira | `10 // 5` | `2`       |
| `%`      | Resto           | `10 % 3`  | `1`       |
| `**`     | Potência        | `2 ** 3`  | `8`       |

### Exemplo prático

```python
print(10 + 5)
print(10 // 3)
print(2 ** 4)
```

---

### Ordem das operações (precedência)

O Python segue a lógica matemática:

1. Parênteses `( )`
2. Potência `**`
3. Multiplicação, divisão, módulo
4. Soma e subtração

```python
print(10 - 5 * 2)      # 0
print((10 - 5) * 2)    # 10
```

> 💡 Use parênteses sempre que quiser deixar o cálculo mais claro.

---

## 🔍 2.2 Operadores de Comparação

Esses operadores comparam valores e retornam **True** ou **False**.

| Operador | Significado    |
| -------- | -------------- |
| `==`     | Igual          |
| `!=`     | Diferente      |
| `>`      | Maior          |
| `<`      | Menor          |
| `>=`     | Maior ou igual |
| `<=`     | Menor ou igual |

### Exemplo

```python
saldo = 1500
saque = 700

print(saldo >= saque)   # True
print(saldo == saque)   # False
```

⚠️ Comparações entre tipos diferentes podem gerar erro:

```python
print(10 == "10")   # False
# print(10 > "5")   # TypeError
```

---

## 💾 2.3 Operadores de Atribuição

Servem para **definir ou atualizar** valores de variáveis.

### Atribuição simples

```python
saldo = 500
```

### Atribuição combinada

| Operador | Exemplo  | Equivale a  |
| -------- | -------- | ----------- |
| `+=`     | `x += 1` | `x = x + 1` |
| `-=`     | `x -= 1` | `x = x - 1` |
| `*=`     | `x *= 2` | `x = x * 2` |
| `/=`     | `x /= 2` | `x = x / 2` |

```python
saldo = 500
saldo += 200
saldo -= 100
print(saldo)  # 600
```

Também funcionam com strings e listas:

```python
msg = "Olá"
msg += " mundo"
print(msg)

lista = [1, 2]
lista += [3, 4]
```

---

## 🔗 2.4 Operadores Lógicos

Permitem **combinar comparações**.

| Operador | Significado |
| -------- | ----------- |
| `and`    | E           |
| `or`     | OU          |
| `not`    | NÃO         |

### Exemplo

```python
saldo = 1000
saque = 200
limite = 100

print(saldo >= saque and saque <= limite)  # False
print(saldo >= saque or saque <= limite)   # True
```

O operador `not` inverte o resultado:

```python
print(not saldo < saque)
```

---

## 🧠 2.5 Operadores de Identidade

Comparam **se duas variáveis apontam para o mesmo objeto na memória**.

| Operador | Uso                |
| -------- | ------------------ |
| `is`     | Mesmo objeto       |
| `is not` | Objetos diferentes |

```python
a = [1, 2]
b = [1, 2]

print(a == b)  # True (valores)
print(a is b)  # False (objetos diferentes)
```

### Verificando `None` (forma correta)

```python
valor = None
print(valor is None)
```

---

## 📘 2.6 Operadores de Associação

Usados para verificar se um elemento **está dentro** de uma sequência.

| Operador | Função            |
| -------- | ----------------- |
| `in`     | Está presente     |
| `not in` | Não está presente |

```python
frutas = ["banana", "uva", "pera"]

print("banana" in frutas)     # True
print("maçã" not in frutas)   # True
```

Funcionam com strings, listas, tuplas, sets e dicionários:

```python
print("fruta" in "feira da fruta")

dados = {"nome": "Ana"}
print("nome" in dados)  # verifica chave
```

---

## ✅ Conclusão da Aula 2

Agora você já sabe:

* Fazer cálculos
* Comparar valores
* Atualizar variáveis
* Criar condições lógicas
* Verificar identidade e associação

Esses operadores serão usados **o tempo todo** nas próximas aulas.

---

**Próxima aula:** [Estruturas Condicionais — if, elif e else](3_estrutura_condicional)