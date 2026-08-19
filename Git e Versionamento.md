# 🐙 Git e Versionamento

> 🧭 Mapa de conteúdo para estudar **Git, GitHub e controle de versão**, começando pelos conceitos básicos e avançando para branches, commits e trabalho em equipe.

---

## 📚 Fundamentos

🧠 [[O que é Git]]  
📦 [[Versionamento]]  
🗂️ [[Repositório]]  
💻 [[Git x GitHub]]

---

## ⚙️ Configuração e Primeiros Passos

🔧 [[git config]]  
📁 [[git init]]  
📥 [[git clone]]  
🔍 [[git status]]

---

## 📝 Commits

➕ [[git add]]  
💾 [[git commit]]  
📜 [[git log]]  
🔎 [[git diff]]  
↩️ [[git restore]]  
↶ [[git reset]]

---

## 🌿 Branches

🌿 [[git branch]]  
🔀 [[git switch]]  
🔀 [[git checkout]]  
🤝 [[git merge]]  
🧹 [[git branch -d]]

---

## ☁️ GitHub e Repositórios Remotos

☁️ [[git remote]]  
📤 [[git push]]  
📥 [[git pull]]  
🔄 [[git fetch]]  
🔗 [[GitHub]]  
📋 [[Pull Request]]

---

## ⚔️ Conflitos

⚠️ [[Conflitos de Merge]]  
🛠️ [[Resolvendo Conflitos]]  
🔄 [[git merge]]  
🔄 [[git rebase]]

---

## 🧹 Desfazendo Alterações

↩️ [[git restore]]  
↶ [[git reset]]  
⏪ [[git revert]]  
🗑️ [[git clean]]

---

## 🏷️ Tags e Versões

🏷️ [[git tag]]  
📌 [[Versionamento Semântico]]  
🚀 [[Releases]]

---

## 🔐 Git na prática

🔑 [[Usando 2 máquinas no mesmo projeto]]  
📄 [[Criando repositórios e jogando no Github]]  


---

## 🧠 Fluxo básico do Git

```text
Arquivo
   ↓
git add
   ↓
Staging Area
   ↓
git commit
   ↓
Repositório Local
   ↓
git push
   ↓
GitHub
```

---

## 🌿 Fluxo com Branch

```text
main
 │
 ├── feature
 │      ↓
 │   desenvolvimento
 │      ↓
 │   commit
 │      ↓
 │   merge
 │      ↓
 └── main
```

---

## 🎯 Ordem recomendada de estudo

```text
Git
 ↓
Versionamento
 ↓
Repositório
 ↓
git init / clone
 ↓
git status
 ↓
git add
 ↓
git commit
 ↓
git log / diff
 ↓
Branches
 ↓
merge
 ↓
GitHub
 ↓
push / pull / fetch
 ↓
Conflitos
 ↓
rebase
 ↓
tags / releases
```

> 🎯 **Objetivo:** aprender a controlar versões do código, acompanhar alterações, criar branches, trabalhar com GitHub e colaborar com outras pessoas de forma segura.