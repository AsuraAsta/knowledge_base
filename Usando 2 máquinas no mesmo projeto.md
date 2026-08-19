# 🔄 Git + GitHub — Trabalhando em 2 Máquinas

> 🎯 **Objetivo:** trabalhar no mesmo projeto em **2 máquinas diferentes** (ex.: PC e Notebook), usando o **Git + GitHub** como ponte entre elas.

---

# 🗺️ Como funciona o ciclo

O GitHub funciona como um **ponto central** entre suas máquinas:

```text
📓 Notebook
    ↓
  git push
    ↓
☁️ GitHub
    ↓
  git pull
    ↓
🖥️ PC
```

Ou seja:

```text
Notebook → GitHub
```

Você **envia** suas alterações.

```text
GitHub → PC
```

Você **baixa** as alterações para a outra máquina.

---

# 📓 Passo 1 — Terminou no Notebook

Quando terminar de programar no Notebook, abra o terminal **dentro da pasta do projeto**.

## 1. Adicionar as alterações

```bash
git add .
```

> Prepara os arquivos modificados para serem incluídos no próximo commit.

---

## 2. Criar o commit

```bash
git commit -m "descreva o que você fez"
```

Exemplo:

```bash
git commit -m "adiciona validação de login"
```

> O `commit` cria um registro das alterações feitas no projeto.

---

## 3. Enviar para o GitHub

```bash
git push
```

> Envia os commits do seu repositório local para o GitHub.

Agora:

```text
💻 Notebook
    ↓
git add
    ↓
git commit
    ↓
git push
    ↓
☁️ GitHub ✅
```

---

# 🖥️ Passo 2 — Chegando no PC

Antes de começar a trabalhar:

```bash
git pull
```

O Git irá:

```text
GitHub
   ↓
verificar alterações
   ↓
baixar commits novos
   ↓
atualizar seu projeto
```

Agora o PC possui as alterações que foram enviadas pelo Notebook.

---

# ⚡ Fluxo completo

### 📓 Quando terminar no Notebook

```bash
git add .
git commit -m "minha alteração"
git push
```

### 🖥️ Quando chegar no PC

```bash
git pull
```

### 🔁 Quando terminar no PC

```bash
git add .
git commit -m "minha alteração"
git push
```

### 📓 Quando voltar para o Notebook

```bash
git pull
```

---

# 🔄 Ciclo de trabalho

```text
┌──────────────┐
│   Notebook   │
└──────┬───────┘
       │
       │ git push
       ▼
┌──────────────┐
│    GitHub    │
└──────┬───────┘
       │
       │ git pull
       ▼
┌──────────────┐
│      PC      │
└──────────────┘
```

Depois o processo acontece no sentido contrário:

```text
PC
 ↓
git push
 ↓
GitHub
 ↓
git pull
 ↓
Notebook
```

---

# 🧠 O que cada comando faz?

|Comando|Função|
|---|---|
|`git add .`|Prepara as alterações|
|`git commit -m "..."`|Registra as alterações|
|`git push`|Envia para o GitHub|
|`git pull`|Baixa e integra alterações do GitHub|

---

# ⚠️ Regra de ouro

> **Antes de começar a trabalhar em uma máquina, faça `git pull`.**

Por exemplo:

```bash
git pull
```

Depois disso:

```text
✅ Seu código está atualizado
✅ Você está trabalhando na versão mais recente
✅ Menor chance de conflitos
```

---

# 🚨 O que acontece se esquecer o `git pull`?

Imagine:

```text
Notebook
↓
faz alterações
↓
git push
↓
GitHub
```

Agora você vai para o PC e começa a trabalhar sem executar:

```bash
git pull
```

O PC pode estar com uma versão antiga.

Então:

```text
GitHub
→ versão nova

PC
→ versão antiga
```

Você começa a fazer alterações em arquivos desatualizados.

Dependendo do que for feito, isso pode resultar em:

```text
⚠️ conflitos
⚠️ alterações divergentes
⚠️ necessidade de merge
```

---

# 🔐 Rotina segura

Sempre siga:

```text
CHEGOU NA MÁQUINA
        ↓
    git pull
        ↓
   trabalha
        ↓
    git add .
        ↓
    git commit
        ↓
    git push
        ↓
      PRONTO
```

---

# 📝 Exemplo real

Imagine que no Notebook você criou:

```text
login.py
```

Terminou:

```bash
git add .
git commit -m "cria sistema de login"
git push
```

Agora o GitHub possui:

```text
login.py ✅
```

Você vai para o PC:

```bash
git pull
```

Agora:

```text
PC
↓
login.py ✅
```

Você continua trabalhando normalmente.

---

# 🧠 Resumo mental

Memorize:

```text
git add
↓
PREPARA

git commit
↓
REGISTRA

git push
↓
ENVIA

git pull
↓
RECEBE
```

Ou ainda:

```text
📦 add
→ prepara

💾 commit
→ salva no histórico

☁️ push
→ manda para o GitHub

📥 pull
→ traz do GitHub
```

---

# 🎯 Resumo rápido

|Situação|Comando|
|---|---|
|Terminou no Notebook|`git add .`|
|Criar registro|`git commit -m "mensagem"`|
|Enviar para GitHub|`git push`|
|Chegou no PC|`git pull`|
|Terminou no PC|`git push`|
|Voltou para Notebook|`git pull`|

---

> 🏆 **Regra de ouro:**  
> **Terminou de trabalhar → `add` → `commit` → `push`.**  
> **Vai começar em outra máquina → `pull`.**