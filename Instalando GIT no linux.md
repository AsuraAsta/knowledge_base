# 🐙 Guia Rápido Git + GitHub CLI

## CachyOS / Arch Linux

---

## 1. 📦 Instalação

Instale o **Git** e o **GitHub CLI (**`**gh**`**)** pelos repositórios oficiais:

```
sudo pacman -S git github-cli
```

- _Verificação:_ Rode `git --version && gh --version` para confirmar que ambos respondem sem erro.
    

---

## 2. ⚙️ Configurar Identidade Local do Git

Defina seu nome e o **mesmo e-mail principal** vinculado à sua conta do GitHub para que os commits apareçam no seu perfil:

```
git config --global user.name "Asta"
git config --global user.email "seu-email-do-github@exemplo.com"
```

- _Verificação:_ Rode `git config --global --list` e confirme que `user.name` e `user.email` estão gravados corretamente.
    

---

## 3. 🔐 Autenticar e Sincronizar com o GitHub

Use o `gh` para autenticar via navegador e configurar as credenciais do Git automaticamente (sem precisar gerar chave SSH ou token na mão):

```
gh auth login
```

Na sequência interativa, selecione:

1. **Where do you use GitHub?** → `GitHub.com`
    
2. **What is your preferred protocol for Git operations on this host?** → `HTTPS`
    
3. **Authenticate Git with your GitHub credentials?** → `Yes`
    
4. **How would you like to authenticate GitHub CLI?** → `Login with a web browser`
    

Copie o código de 8 dígitos exibido no terminal, pressione `**Enter**` para abrir o navegador, cole o código e autorize o acesso.

- _Verificação:_ Rode `gh auth status` no terminal; deve exibir `✓ Logged in to github.com`.