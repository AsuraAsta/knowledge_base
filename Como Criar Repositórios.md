# 🐙 Guia Rápido Git + GitHub CLI
## CachyOS / Arch Linux

---

## 1. 📦 Instalação

Instale o **Git** e o **GitHub CLI (`gh`)** pelos repositórios oficiais:

```bash
sudo pacman -S git github-cli
```

- *Verificação:* Rode `git --version && gh --version` para confirmar que ambos respondem sem erro.

---

## 2. ⚙️ Configurar Identidade Local do Git

Defina seu nome e o **mesmo e-mail principal** vinculado à sua conta do GitHub para que os commits apareçam no seu perfil:

```bash
git config --global user.name "Asta"
git config --global user.email "seu-email-do-github@exemplo.com"
```

- *Verificação:* Rode `git config --global --list` e confirme que `user.name` e `user.email` estão gravados corretamente.

---

## 3. 🔐 Autenticar e Sincronizar com o GitHub

Use o `gh` para autenticar via navegador e configurar as credenciais do Git automaticamente (sem precisar gerar chave SSH ou token na mão):

```bash
gh auth login
```

Na sequência interativa, selecione:

1. **Where do you use GitHub?** → `GitHub.com`
2. **What is your preferred protocol for Git operations on this host?** → `HTTPS`
3. **Authenticate Git with your GitHub credentials?** → `Yes`
4. **How would you like to authenticate GitHub CLI?** → `Login with a web browser`

Copie o código de 8 dígitos exibido no terminal, pressione **`Enter`** para abrir o navegador, cole o código e autorize o acesso.

- *Verificação:* Rode `gh auth status` no terminal; deve exibir `✓ Logged in to github.com`.

---

## 4. 📥 Clonar Repositórios

Entre na sua pasta de projetos e puxe o repositório desejado:

```bash
cd ~/Projetos
gh repo list
gh repo clone seu-usuario/nome-do-repositorio
```

*(Ou use `git clone https://github.com/seu-usuario/nome-do-repositorio.git`).*

- *Verificação:* Entre na pasta clonada (`cd nome-do-repositorio`) e rode `git status`; o terminal deve retornar `On branch main` (ou `master`).

---

## 5. 🔄 Ciclo Diário de Uso (Cola Rápida)

Dentro da pasta do projeto clonado:

- `git status` — verifica arquivos modificados ou novos.
- `git add .` — adiciona todas as alterações para o próximo commit.
- `git commit -m "descrição objetiva da alteração"` — registra as mudanças no histórico local.
- `git push` — envia os commits para o GitHub.
- `git pull` — baixa atualizações remotas antes de começar a trabalhar.