# 0.5 – Versionamento de Código com Git e GitHub

## 1. Objetivo Geral

Compreender o conceito de **versionamento de código**, aprender como o **Git** funciona localmente, para que serve o **GitHub**, e como autenticar o computador de forma segura usando **Token** ou **SSH**.

---

## 2. O que é Versionamento de Código

O versionamento de código funciona como um **histórico inteligente** de um projeto.
Cada alteração relevante é registrada, permitindo:

* Retornar a versões anteriores quando algo dá errado
* Identificar quem fez cada modificação
* Trabalhar em equipe sem sobrescrever arquivos
* Manter cópias de segurança (backup) do projeto

### Analogia

É semelhante ao recurso **“Salvar como”** de editores de texto, porém:

* automático
* organizado
* sem criar dezenas de arquivos como:

```
projeto_final_v6_versao_agora_vai.py
```

O versionamento resolve esse problema de forma profissional.

---

## 3. O que é Git

O **Git** é um sistema de controle de versões que funciona **localmente no seu computador**.

Ele monitora mudanças nos arquivos e permite registrar o progresso do projeto ao longo do tempo.

### Conceitos Fundamentais

* **Repositório (repository):** pasta monitorada pelo Git
* **Commit:** registro de uma alteração com uma mensagem explicativa
* **Branch:** linha paralela de desenvolvimento
* **Merge:** união de branches
* **.gitignore:** arquivo que define o que o Git deve ignorar

### Resumo Importante

> **Git** → controla versões no seu computador
> **GitHub** → hospeda repositórios na nuvem

---

## 4. O que é GitHub

O **GitHub** é uma plataforma online para hospedar repositórios Git.

### Com o GitHub é possível:

* Criar repositórios remotos
* Manter backup automático do código
* Trabalhar em equipe com *pull requests*
* Criar *issues*, documentação e **Wiki**
* Publicar projetos de forma pública ou privada

### Outras plataformas semelhantes

* GitLab
* Bitbucket
* Gitea

---

## 5. Instalando o Git

1. Acesse o site oficial do Git:
   [https://git-scm.com/downloads](https://git-scm.com/downloads)
2. Baixe a versão compatível com seu sistema operacional.
3. No Windows, mantenha as opções padrão durante a instalação.
4. Verifique se o Git foi instalado corretamente:

```bash
git --version
```

---

## 6. Autenticação no GitHub

Desde 2021, o GitHub não aceita mais autenticação por **senha** via terminal.

Atualmente, existem duas formas recomendadas:

* Token de acesso pessoal (HTTPS)
* Chave SSH (método recomendado)

---

## 7. Autenticação via Token (HTTPS)

Método simples e rápido, ideal para iniciantes.

### 7.1 Criando um Token

1. Acesse:
   [https://github.com/settings/tokens](https://github.com/settings/tokens)
2. Clique em **Generate new token** → **Fine-grained token**
3. Configure:

   * Nome do token
   * Tempo de validade
   * Permissões:

     * `repo`
     * `workflow`
     * `delete_repo`
4. Gere o token e **guarde-o com segurança**

⚠️ O token só é exibido uma vez.

---

### 7.2 Usando o Token no Terminal

Ao executar `git push` ou `git pull`:

```bash
Username: seu_usuario
Password: cole_o_token_aqui
```

Para salvar o token localmente:

```bash
git config --global credential.helper store
```

---

## 8. Autenticação via Chave SSH (Recomendada)

A autenticação por **SSH** é mais segura e elimina a necessidade de senha ou token no dia a dia.

---

### 8.1 Criar uma Chave SSH

```bash
ssh-keygen -t ed25519 -C "seu_email@exemplo.com"
```

Caso não funcione:

```bash
ssh-keygen -t rsa -b 4096 -C "seu_email@exemplo.com"
```

---

### 8.2 Copiar a Chave Pública

```bash
cat ~/.ssh/id_ed25519.pub
```

Funciona no Linux, macOS e Git Bash no Windows.

---

### 8.3 Adicionar a Chave no GitHub

Caminho no GitHub:

**Settings → SSH and GPG Keys → New SSH key**

* **Title:** nome do computador
* **Key:** cole a chave pública

---

### 8.4 Testar a Conexão

```bash
ssh -T git@github.com
```

Mensagem esperada:

```
Hi usuario! You’ve successfully authenticated...
```

A partir disso, a autenticação estará configurada corretamente.

---

### Dica Extra — Alterar um Repositório Existente para SSH

```bash
git remote set-url origin git@github.com:usuario/repositorio.git
```

---

## 9. Conclusão

Após esta aula, você já sabe:

* O que é versionamento de código
* Como o Git funciona localmente
* Para que serve o GitHub
* Como autenticar usando Token ou SSH

Esses conhecimentos formam a base do **fluxo de trabalho profissional** em projetos de software.
