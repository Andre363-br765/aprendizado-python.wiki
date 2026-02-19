Ótima ideia 👍
Vou **refazer a Aula 0 inteira**, deixando:

* 🧠 **menos repetitiva**
* 🌊 **mais fluida**
* 📘 **no padrão de Wiki**
* 👶 **amigável para iniciantes**
* 🧱 com progressão lógica clara (história → ambiente → prática → ferramentas)

Abaixo está a **versão reescrita e organizada da Aula 0**, pronta para colar na **Wiki**.

---

# 🌀 Aula 0 — Introdução, Ambiente e Primeiros Passos em Python

> Nesta aula inicial, você vai entender **o que é Python**, **por que ele existe**, **como preparar o ambiente**, **como usar o terminal**, **como criar seu primeiro programa** e **como versionar seus códigos com Git e GitHub**.

---

## 📌 Visão Geral da Aula 0

Ao final desta aula, você será capaz de:

* Entender a proposta da linguagem Python
* Instalar e configurar o ambiente de desenvolvimento
* Usar o terminal para executar scripts
* Criar seu primeiro programa em Python
* Versionar seus códigos usando Git e GitHub

---

## 🐍 0.1 — Introdução ao Python

### 🎯 Objetivo

Conhecer a origem do Python, sua filosofia e os principais motivos para utilizá-lo.

---

### 📜 Origem do Python

O Python surgiu em **1989**, criado por **Guido van Rossum**, como um projeto pessoal durante o período de férias.

A ideia era criar uma linguagem que fosse:

* simples de aprender
* poderosa para uso profissional
* legível como uma linguagem humana

Python foi inspirado na linguagem **ABC**, que já tinha foco em iniciantes, mas corrigindo suas limitações práticas.

---

### 💡 Filosofia da Linguagem

Python foi projetado com alguns princípios claros:

* Código simples é melhor que código complexo
* Legibilidade importa
* Produtividade acima de burocracia
* A linguagem deve ajudar o programador, não atrapalhar

Esses princípios tornaram o Python uma das linguagens mais populares do mundo.

---

### 🧭 Linha do Tempo Resumida

* **1989** — Início do desenvolvimento
* **1991** — Primeira versão pública (0.9.0)
* **2001** — Criação da **Python Software Foundation**
* **2008** — Lançamento do Python 3.0
* **Hoje** — Python 3.12 / 3.13 são as versões modernas

---

### 🌍 Onde Python é Usado?

Python é extremamente versátil:

* Desenvolvimento web
* Ciência de dados
* Inteligência artificial
* Automação de tarefas
* Scripts e ferramentas

> ⚠️ Python não é ideal para apps mobile nativos, mas há soluções alternativas.

---

### ✅ Por que aprender Python?

* Curva de aprendizado baixa
* Multiplataforma
* Comunidade enorme
* Código limpo e legível
* Muito usado no mercado

> “Python é poderoso o bastante para profissionais e simples o bastante para iniciantes.”

---

➡️ **Próxima seção:** *Configuração do Ambiente*

---

## 🛠️ 0.2 — Configuração do Ambiente

### 🎯 Objetivo

Preparar o computador para **escrever, executar e testar códigos em Python**.

---

### 🐧 Linux e 🍎 macOS

Na maioria dos casos, Python já vem instalado.
Verifique no terminal:

```bash
python3 -V
```

Se não estiver instalado:

```bash
sudo apt install python3
```

---

### 🪟 Windows

1. Acesse: [https://www.python.org](https://www.python.org)
2. Baixe a versão mais recente
3. **Marque “Add Python to PATH”**
4. Conclua a instalação

Verifique no terminal (CMD):

```bash
python -V
```

---

### 🧠 IDE Recomendada: VS Code

Usaremos o **Visual Studio Code**, por ser:

* gratuito
* leve
* multiplataforma
* extensível

Instale a extensão **Python (Microsoft)** dentro do VS Code.

---

➡️ **Próxima seção:** *Terminal e comandos básicos*

---

## 💻 0.3 — Terminal e Comandos Básicos

### 🎯 Objetivo

Aprender a navegar pelo sistema, executar scripts Python e usar comandos essenciais.

---

### 📂 Navegação Básica

| Ação            | Windows   | Linux/macOS |
| --------------- | --------- | ----------- |
| Listar arquivos | `dir`     | `ls`        |
| Entrar em pasta | `cd nome` | `cd nome`   |
| Voltar          | `cd ..`   | `cd ..`     |
| Limpar tela     | `cls`     | `clear`     |

---

### ▶️ Executando Python

```bash
python arquivo.py
# ou
python3 arquivo.py
```

---

### 📦 Gerenciador de Pacotes (pip)

```bash
pip install pacote
pip list
pip uninstall pacote
```

---

➡️ **Próxima seção:** *Primeiro programa*

---

## 🚀 0.4 — Primeiro Programa em Python

### 🧠 Conceito

Programar é dar **instruções passo a passo** para o computador executar.

---

### 📝 Criando o Arquivo

Crie um arquivo chamado:

```txt
primeiro_programa.py
```

Conteúdo:

```python
print("Olá, mundo!")
```

Execute no terminal:

```bash
python primeiro_programa.py
```

Se aparecer `Olá, mundo!`, tudo está funcionando 🎉

---

➡️ **Próxima seção:** *Versionamento com Git e GitHub*

---

## 🔁 0.5 — Versionamento com Git e GitHub

### 🎯 Objetivo

Aprender a controlar versões do código e manter projetos organizados.

---

### 🧠 O que é Versionamento?

Versionamento é um **histórico automático do projeto**, que permite:

* voltar no tempo
* entender mudanças
* trabalhar em equipe
* manter backup

Evita arquivos como:

```
projeto_final_v7_agora_vai.py
```

---

### ⚙️ O que é Git?

O **Git** controla versões **localmente**.

Principais conceitos:

* repositório
* commit
* branch
* merge
* `.gitignore`

---

### ☁️ O que é GitHub?

O **GitHub** hospeda repositórios Git na nuvem.

Permite:

* backup automático
* trabalho em equipe
* issues
* Wiki
* projetos públicos ou privados

---

### 🔐 Autenticação

Desde 2021, **senha não funciona mais**.

Opções atuais:

* Token (HTTPS)
* SSH (recomendado)

> A autenticação SSH elimina a necessidade de senha para sempre.

---

## ✅ Conclusão da Aula 0

Agora você já sabe:

* O que é Python e por que ele existe
* Como configurar o ambiente
* Usar terminal e pip
* Criar seu primeiro programa
* Versionar projetos com Git e GitHub

Você está oficialmente pronto para **começar a programar de verdade** 🚀🐍

---

➡️ **Próxima aula:**
👉 **Aula 1 — Conhecendo a Linguagem Python**

Se quiser, no próximo passo posso:

* padronizar **todas as aulas no mesmo estilo**
* revisar linguagem para **nível iniciante absoluto**
* ou transformar isso em **material didático PDF**
