
# 🐙 Como Instalar Git, Criar Repositórios e Clonar no Linux

> [!info] O Fim da Era do Pendrive
> Guia completo para instalar o Git e o GitHub CLI (`gh`), configurar seu perfil, autenticar via navegador e começar a versionar seus projetos (PHP, HTML, Scripts) como um desenvolvedor de verdade, parando de zipar arquivos com o nome `projeto_final_v2.zip`.

## 📦 Fase 1 — Instalação das Ferramentas
Abra o terminal do seu Linux e execute os comandos abaixo para instalar o motor principal (Git) e a ferramenta mágica que conecta o terminal ao site do GitHub (gh):

```bash
sudo apt update
sudo apt install git gh -y
```

## 👤 Fase 2 — Configuração do Perfil Git
O Git é o cartório do seu código. Ele precisa saber quem você é para assinar a autoria de cada linha de código que você escrever.

```bash
git config --global user.name "Joao"
git config --global user.email "joaopalheiros.pf@gmail.com"
```
> [!warning] ALERTA DE SINCRONIZAÇÃO
> Use **EXATAMENTE** o mesmo e-mail que você usou para criar a sua conta no site do GitHub, senão os seus commits vão ficar com a foto de um fantasma cinza e o GitHub não vai atrelar o código ao seu perfil.

## 🔐 Fase 3 — Autenticação (O Jeito Fácil)
Em vez de configurar chaves SSH manualmente ou gerar Tokens bizarros, use o login interativo via navegador do `gh` — é à prova de idiotas.

Inicie o processo:
```bash
gh auth login
```

**Responda ao questionário interativo com as setinhas do teclado:**
1. *What account?* `GitHub.com`
2. *Protocol?* `HTTPS`
3. *Authenticate Git with your credentials?* `Yes`
4. *How to authenticate?* `Login with a web browser`

O terminal vai cuspir um código de 8 dígitos. **Copie esse código.**
Pressione `Enter`. O navegador vai abrir sozinho. Cole o código no site e clique em *Authorize*. Pronto, a porta está aberta.

---

## 🚀 Fase 4 — Criando um Projeto do ZERO (Local ➡️ Nuvem)

Isso é o que você faz quando tem uma ideia nova e quer começar um projeto do zero no seu computador e já garantir que ele vai ter backup no GitHub.

**Passo A: Criar a pasta no PC e entrar nela**
```bash
mkdir ~/meu_novo_projeto
cd ~/meu_novo_projeto
```

**Passo B: Acordar o Git e criar um arquivo**
```bash
git init
echo "# Meu Novo Projeto" > README.md
```
*(O `git init` cria a pasta oculta `.git`, transformando uma pasta burra num cofre de versionamento).*

**Passo C: Salvar o primeiro commit na sua máquina (Local)**
```bash
git add .
git commit -m "Commit inicial: Criação do README"
```

**Passo D: A Mágica do GitHub CLI (Criando na Nuvem)**
Agora você manda o terminal ir lá no site do GitHub, criar um repositório com o mesmo nome e já vincular com a sua pasta local:
```bash
gh repo create meu_novo_projeto --public --source=. --remote=origin
```
*(O `--source=.` avisa que os arquivos já estão aqui na pasta atual).*

**Passo E: Atirar tudo para a Nuvem**
```bash
git branch -M main
git push -u origin main
```
> [!success] SUCESSO!
> Atualize a página do seu perfil no GitHub. O seu código já está lá, são e salvo.

---

## 📥 Fase 5 — Clonar Repositórios Existentes (Nuvem ➡️ Local)

Se você já tem um projeto no GitHub (ou quer baixar o código de outra pessoa) para a sua máquina:

Navegue até o diretório onde você guarda as suas coisas:
```bash
cd ~/estudos
```

Clone usando a facilidade do `gh`:
```bash
gh repo clone nome-do-repositorio
```
*(Esqueça ter que copiar URLs gigantes. Se o repositório é seu, basta digitar o nome dele).*

---

## 🔄 Fase 6 — O Ciclo de Trabalho Diário

Sempre que você alterar seu código (mexer num PHP, criar um script Bash novo), você **DEVE** seguir este ritual de 4 comandos dentro da pasta do projeto para salvar seu progresso:

1. **Olhar o estrago (Ver o que mudou):**
```bash
git status
```
2. **Colocar os arquivos alterados na caixa de envio (*Stage*):**
```bash
git add .
```
3. **Lacrar a caixa e colocar uma etiqueta (*Commit*):**
```bash
git commit -m "Descreva exatamente o que você fez"
```
*(Dica de ADS: Seja claro na etiqueta! Ex: "Adiciona validação no login", "Corrige o bug da tela branca").*

4. **Despachar o caminhão pro servidor (*Push*):**
```bash
git push
```

---

## ⚡ Fase 7 — Referência Rápida de Comandos (Canivete Suíço)

| Ação | Comando |
| :--- | :--- |
| Ver todos os meus repositórios no GitHub | `gh repo list` |
| Puxar atualizações que outra pessoa fez | `git pull` |
| Ver o histórico da máquina do tempo | `git log --oneline` |
| Desfazer o último commit (sem perder os arquivos) | `git reset --soft HEAD~1` |

> [!note] Dicas Extras de Sobrevivência
> *   Use `git pull` SEMPRE antes de começar a trabalhar, principalmente se você usa mais de um computador.
> *   Faça commits pequenos e frequentes. Se você codar o dia inteiro e fizer um commit só, quando algo der errado, você vai ter que reverter um dia inteiro de trabalho.