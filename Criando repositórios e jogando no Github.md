# 🐙 Criando um Repositório Git e Enviando para o GitHub

> 🎯 **Objetivo:** aprender o processo completo de criar um projeto no Linux, transformar a pasta em um repositório Git, fazer o primeiro commit e enviar tudo para o GitHub.

O fluxo será:

```text
📁 Criar pasta
   ↓
📂 Entrar na pasta
   ↓
⚙️ Configurar Git
   ↓
🐙 git init
   ↓
📄 Criar arquivos
   ↓
🛡️ Criar .gitignore
   ↓
➕ git add
   ↓
💾 git commit
   ↓
☁️ Criar repositório no GitHub
   ↓
🔗 git remote add origin
   ↓
🌿 Definir main
   ↓
📤 git push
```

---

# 🐧 1. Preparando o Linux

Antes de começar, precisamos verificar se o Git está instalado.

```bash
git --version
```

Se aparecer algo parecido com:

```text
git version 2.x.x
```

o Git está instalado.

Caso o comando não exista, em distribuições baseadas em Debian/Ubuntu:

```bash
sudo apt update
sudo apt install git
```

Depois confira:

```bash
git --version
```

---

# 📁 2. Criando a pasta do projeto

Vamos criar um projeto chamado:

```text
meu-projeto
```

No terminal:

```bash
mkdir meu-projeto
```

Agora entramos na pasta:

```bash
cd meu-projeto
```

Podemos conferir onde estamos:

```bash
pwd
```

Exemplo:

```text
/home/joao/meu-projeto
```

E visualizar o conteúdo:

```bash
ls
```

Como acabamos de criar a pasta, provavelmente estará vazia.

---

# 🧠 `mkdir` e `cd`

```text
mkdir
↓
cria uma pasta

cd
↓
entra em uma pasta

pwd
↓
mostra onde você está

ls
↓
mostra o conteúdo
```

Esses comandos são importantes porque todo o processo do Git acontecerá **dentro da pasta correta do projeto**.

---

# 📂 3. Criando um arquivo inicial

Podemos criar um `README.md`:

```bash
touch README.md
```

Agora:

```bash
ls
```

Deverá aparecer:

```text
README.md
```

Podemos abrir o arquivo com um editor.

Por exemplo:

```bash
nano README.md
```

E colocar:

```markdown
# Meu Projeto

Meu primeiro projeto utilizando Git e GitHub.
```

Salve e saia.

No `nano`:

```text
CTRL + O → salvar
ENTER    → confirmar
CTRL + X → sair
```

---

# 🐙 4. Transformando a pasta em um repositório Git

Agora vem o comando principal:

```bash
git init
```

O Git criará uma pasta oculta:

```text
.git
```

Podemos verificar:

```bash
ls -la
```

Agora veremos algo parecido com:

```text
.
..
.git
README.md
```

---

# 🧠 O que é a pasta `.git`?

A pasta:

```text
.git
```

é onde o Git guarda as informações necessárias para controlar o histórico do projeto.

Ela contém informações como:

```text
commits
branches
configurações
objetos
referências
histórico
```

> ⚠️ **Não apague a pasta `.git`** se quiser continuar utilizando Git naquele projeto.

---

# 🔍 5. Verificando o estado do repositório

Agora execute:

```bash
git status
```

Você verá algo parecido com:

```text
On branch master

No commits yet

Untracked files:
  README.md
```

Isso significa:

```text
Git encontrou o arquivo
↓
Mas ainda não está acompanhando o arquivo
```

---

# 🌿 6. Entendendo a branch inicial

Dependendo da configuração do Git, o `git init` pode criar a branch inicial com nomes diferentes.

Atualmente, `main` é um nome comum para a branch principal.

Podemos definir:

```bash
git branch -M main
```

Agora nossa branch principal será:

```text
main
```

Confira:

```bash
git branch
```

Deverá aparecer:

```text
* main
```

---

# ⚙️ 7. Configurando seu nome e email no Git

O Git precisa saber quem está realizando os commits.

Configure:

```bash
git config --global user.name "Seu Nome"
```

Exemplo:

```bash
git config --global user.name "João Palheiros"
```

Agora o email:

```bash
git config --global user.email "seu-email@example.com"
```

Use o email que você utiliza no GitHub.

---

# 🔍 8. Conferindo a configuração

Podemos verificar:

```bash
git config --global --list
```

Ou especificamente:

```bash
git config --global user.name
git config --global user.email
```

Resultado esperado:

```text
João Palheiros
seu-email@example.com
```

> 💡 Essa configuração é normalmente feita **uma vez por máquina**.

---

# 🛡️ 9. Criando um `.gitignore`

Antes de começar a adicionar tudo ao Git, é uma boa prática criar um arquivo:

```text
.gitignore
```

Ele informa ao Git quais arquivos ou pastas **não devem ser versionados**.

Crie:

```bash
touch .gitignore
```

---

# 📌 Exemplo de `.gitignore`

Para um projeto Python, por exemplo:

```gitignore
__pycache__/
*.pyc
.venv/
venv/
.env
```

Isso evita enviar coisas como:

```text
ambiente virtual
arquivos temporários
cache
credenciais
```

> 🚨 **Nunca envie senhas, tokens, chaves de API ou outros segredos para um repositório Git.**

---

# 🔍 10. Conferindo o projeto

Agora:

```bash
ls -la
```

Podemos ter:

```text
.
..
.git
.gitignore
README.md
```

---

# ➕ 11. Adicionando arquivos ao Staging Area

Agora fazemos:

```bash
git add .
```

O `.` significa:

> "Adicione as alterações deste diretório e subdiretórios que não estejam ignoradas pelo `.gitignore`."

---

# 🧠 Staging Area

O Git possui uma etapa intermediária antes do commit:

```text
Arquivo
   ↓
git add
   ↓
Staging Area
   ↓
git commit
   ↓
Histórico
```

É como se você dissesse:

> "Essas são as alterações que quero colocar no próximo snapshot."

---

# 📋 Verificando o que foi adicionado

Depois:

```bash
git status
```

Agora deveremos ver:

```text
Changes to be committed:
    new file: README.md
```

Se houver `.gitignore`, ele também poderá aparecer.

---

# 💾 12. Fazendo o primeiro commit

Agora registramos a primeira versão:

```bash
git commit -m "primeiro commit"
```

Exemplo:

```bash
git commit -m "cria estrutura inicial do projeto"
```

O commit cria um registro permanente no histórico local do Git.

---

# 🧠 O que o commit representa?

Pense assim:

```text
Você fez alterações
       ↓
git add
       ↓
escolheu o que será registrado
       ↓
git commit
       ↓
criou um ponto no histórico
```

Cada commit representa um **snapshot daquilo que foi preparado no staging**.

---

# 🔎 13. Conferindo o histórico

Agora:

```bash
git log
```

Você verá algo semelhante a:

```text
commit a1b2c3d4...
Author: João Palheiros
Date: ...

    cria estrutura inicial do projeto
```

Para uma visualização mais resumida:

```bash
git log --oneline
```

Exemplo:

```text
a1b2c3d cria estrutura inicial do projeto
```

---

# ✅ 14. Conferindo o status novamente

```bash
git status
```

Se tudo estiver correto:

```text
nothing to commit, working tree clean
```

Isso significa:

```text
✅ Nenhuma alteração pendente
✅ Tudo já foi commitado
```

---

# ☁️ 15. Criando o repositório no GitHub

Agora vamos criar a parte **remota**.

Acesse o GitHub e faça login.

Na interface do GitHub:

```text
+ 
↓
New repository
```

Ou utilize a opção de criação de novo repositório.

O GitHub permite criar um novo repositório pela interface web.

---

# 🏷️ 16. Escolhendo o nome do repositório

Imagine que seu projeto se chama:

```text
meu-projeto
```

No GitHub, coloque:

```text
Repository name:
meu-projeto
```

Você pode escolher:

```text
Public
```

ou:

```text
Private
```

---

# ⚠️ 17. Não inicialize arquivos novamente

Como já temos um repositório local:

```text
.git
README.md
.gitignore
```

na criação do repositório remoto, é mais simples **não inicializar o GitHub com README, `.gitignore` ou licença**.

Assim o repositório remoto fica vazio e você envia sua história local para ele. O próprio GitHub recomenda não inicializar esses arquivos quando você está publicando um repositório local existente dessa forma.

Então:

```text
README       ❌
.gitignore   ❌
License      ❌
```

Depois:

```text
Create repository
```

---

# 🔗 18. Pegando a URL do GitHub

Depois de criar o repositório, o GitHub exibirá uma URL semelhante a:

```text
https://github.com/seu-usuario/meu-projeto.git
```

Ou você pode copiar a URL SSH, caso tenha configurado autenticação por SSH:

```text
git@github.com:seu-usuario/meu-projeto.git
```

Neste exemplo vamos utilizar HTTPS:

```text
https://github.com/seu-usuario/meu-projeto.git
```

---

# 🔗 19. Conectando o Git local ao GitHub

Voltamos ao terminal:

```bash
git remote add origin https://github.com/seu-usuario/meu-projeto.git
```

Aqui:

```text
git remote
↓
trabalha com repositórios remotos

add
↓
adiciona um remoto

origin
↓
nome dado ao remoto

URL
↓
endereço do GitHub
```

---

# 🧠 O que é `origin`?

`origin` é simplesmente um **apelido** para a URL do repositório remoto.

Em vez de escrever:

```text
https://github.com/seu-usuario/meu-projeto.git
```

toda vez, usamos:

```text
origin
```

Por isso:

```bash
git push origin main
```

significa:

> "Envie a branch `main` para o remoto chamado `origin`."

---

# 🔍 20. Conferindo o remoto

Execute:

```bash
git remote -v
```

Resultado:

```text
origin  https://github.com/seu-usuario/meu-projeto.git (fetch)
origin  https://github.com/seu-usuario/meu-projeto.git (push)
```

O GitHub recomenda verificar o remoto dessa forma antes do primeiro push.

---

# 🌿 21. Garantindo que a branch seja `main`

Execute:

```bash
git branch -M main
```

Agora:

```bash
git branch
```

deverá mostrar:

```text
* main
```

---

# 📤 22. Primeiro `git push`

Agora vamos enviar tudo:

```bash
git push -u origin main
```

Esse é o primeiro envio.

O `-u` configura a relação entre:

```text
branch local main
        ↓
branch remota origin/main
```

Depois disso, em uma situação normal, você poderá usar apenas:

```bash
git push
```

O procedimento `git push -u origin main` é o fluxo documentado pelo GitHub para publicar um repositório local existente.

---

# 🧠 O que aconteceu?

Você acabou de fazer:

```text
📁 Projeto
   ↓
🐙 git init
   ↓
📝 arquivos
   ↓
➕ git add
   ↓
💾 git commit
   ↓
🔗 remote
   ↓
📤 git push
   ↓
☁️ GitHub
```

Agora seu projeto está:

```text
LOCAL ✅
REMOTE ✅
```

---

# 🔄 23. Alterando o projeto depois do primeiro push

Agora vamos imaginar que você criou um arquivo:

```bash
touch calculadora.py
```

Edite:

```bash
nano calculadora.py
```

Coloque:

```python
print("Minha calculadora")
```

---

# 🔍 24. Verificando as alterações

```bash
git status
```

O Git mostrará algo como:

```text
Untracked files:
    calculadora.py
```

---

# ➕ 25. Adicionando

```bash
git add calculadora.py
```

Ou:

```bash
git add .
```

---

# 💾 26. Criando outro commit

```bash
git commit -m "adiciona calculadora inicial"
```

---

# 📤 27. Enviando novamente

Agora basta:

```bash
git push
```

Porque anteriormente executamos:

```bash
git push -u origin main
```

---

# 🔄 Fluxo normal depois disso

Depois que o repositório já estiver configurado:

```text
editar
  ↓
git status
  ↓
git add .
  ↓
git commit -m "mensagem"
  ↓
git push
```

---

# 🧠 28. E quando estiver em outro computador?

No outro Linux, você não precisa fazer:

```bash
git init
```

Você utiliza:

```bash
git clone https://github.com/seu-usuario/meu-projeto.git
```

Isso baixa o repositório inteiro.

Depois:

```bash
cd meu-projeto
```

Agora:

```bash
git status
```

---

# 📥 CLONE x INIT

Essa diferença é importante.

## Novo projeto local

```bash
git init
```

Você começa localmente.

## Projeto que já existe no GitHub

```bash
git clone URL
```

Você baixa um repositório existente.

Memorize:

```text
git init
↓
"Quero começar um repositório aqui."

git clone
↓
"Quero trazer um repositório que já existe."
```

---

# 🧠 29. Como começar um projeto do zero

Fluxo completo:

```bash
mkdir meu-projeto
cd meu-projeto

git init
git branch -M main

touch README.md
touch .gitignore

git add .
git commit -m "commit inicial"
```

Depois você cria o repositório vazio no GitHub.

Então:

```bash
git remote add origin https://github.com/seu-usuario/meu-projeto.git

git push -u origin main
```

---

# 🧭 30. Fluxo completo para decorar

```bash
mkdir meu-projeto
cd meu-projeto

git init
git branch -M main

touch README.md
touch .gitignore

git config --global user.name "Seu Nome"
git config --global user.email "seu-email@example.com"

git add .
git commit -m "primeiro commit"

git remote add origin https://github.com/seu-usuario/meu-projeto.git

git push -u origin main
```

> 💡 A configuração de `user.name` e `user.email` normalmente é feita uma única vez por máquina, então não precisa ser repetida para cada projeto.

---

# 🗂️ 31. Entendendo a estrutura do projeto

Depois de tudo configurado:

```text
meu-projeto/
│
├── .git/
├── .gitignore
├── README.md
└── calculadora.py
```

### `.git/`

Informações internas do Git.

### `.gitignore`

Arquivos que não devem ser versionados.

### `README.md`

Documentação do projeto.

### Arquivos do projeto

Seu código.

---

# 🚨 32. O que NÃO colocar no Git

Nunca coloque diretamente no repositório:

```text
❌ Senhas
❌ API Keys
❌ Tokens
❌ Chaves privadas
❌ Arquivos .env com segredos
❌ Credenciais
```

Por exemplo:

```text
.env
```

pode estar no:

```text
.gitignore
```

```gitignore
.env
```

O GitHub recomenda não adicionar informações sensíveis, como senhas e chaves de API, ao repositório.

---

# 🧪 33. Sempre confira antes do `git add`

Antes:

```bash
git add .
```

faça:

```bash
git status
```

Pergunte:

```text
O que mudou?
Tem algum segredo?
Tem arquivo desnecessário?
Tem arquivo enorme?
Estou no projeto correto?
```

Depois:

```bash
git add .
```

---

# 🔍 34. Vendo exatamente o que mudou

Use:

```bash
git diff
```

Isso mostra alterações ainda não preparadas.

Depois do `git add`, você pode ver as alterações preparadas com:

```bash
git diff --cached
```

Isso ajuda a revisar o conteúdo antes do commit.

---

# 📝 35. Como escrever uma boa mensagem de commit

Evite:

```bash
git commit -m "coisas"
```

ou:

```bash
git commit -m "teste"
```

Prefira algo que explique a alteração:

```bash
git commit -m "adiciona sistema de login"
```

```bash
git commit -m "corrige validação de senha"
```

```bash
git commit -m "cria estrutura inicial do projeto"
```

A mensagem deve responder:

> **"O que foi alterado neste commit?"**

---

# 🔄 36. Mudança → commit → push

Depois que você já entende o básico:

```text
Alterei o código
      ↓
git status
      ↓
git diff
      ↓
git add .
      ↓
git commit
      ↓
git push
```

---

# 📥 37. Recebendo alterações do GitHub

Se você estiver trabalhando em outra máquina:

```bash
git pull
```

Isso atualiza seu repositório local com alterações remotas.

Fluxo:

```text
GitHub
   ↓
git pull
   ↓
máquina local
```

---

# ⚠️ 38. Antes de começar em outra máquina

Se você trabalha no mesmo projeto em:

```text
💻 PC
💻 Notebook
```

faça:

```bash
git pull
```

antes de começar.

Quando terminar:

```bash
git add .
git commit -m "minha alteração"
git push
```

Quando mudar de máquina:

```bash
git pull
```

---

# 🔄 Fluxo entre duas máquinas

```text
📓 Notebook
    ↓
git add
    ↓
git commit
    ↓
git push
    ↓
☁️ GitHub
    ↓
git pull
    ↓
🖥️ PC
```

Depois:

```text
🖥️ PC
    ↓
git add
    ↓
git commit
    ↓
git push
    ↓
☁️ GitHub
    ↓
git pull
    ↓
📓 Notebook
```

---

# 🔐 39. Autenticação no GitHub

Para fazer `push`, o Git precisa estar autenticado no GitHub.

Hoje, o GitHub não usa a senha normal da conta como autenticação Git por HTTPS; você pode usar métodos como:

```text
SSH
ou
Git Credential Manager
ou
GitHub CLI
```

O próprio GitHub também documenta autenticação para uso do Git na linha de comando.

---

# 🔑 40. HTTPS x SSH

Você pode conectar seu repositório utilizando:

### HTTPS

```text
https://github.com/usuario/projeto.git
```

### SSH

```text
git@github.com:usuario/projeto.git
```

Para quem utiliza Linux com frequência, aprender **SSH + GitHub** é muito útil porque evita ficar digitando credenciais e se encaixa bem no fluxo de terminal.

---

# 🐙 41. GitHub CLI

Existe também o `gh`, a ferramenta oficial de linha de comando do GitHub.

Depois de instalar e autenticar, você pode criar e publicar um repositório diretamente pelo terminal.

Por exemplo:

```bash
gh repo create
```

O GitHub CLI também permite criar um repositório a partir de um repositório Git local e enviar os commits.

---

# ⚡ 42. Criando e publicando pelo terminal com GitHub CLI

Depois de ter:

```bash
git init
```

e um commit:

```bash
git add .
git commit -m "primeiro commit"
```

o `gh` pode criar o repositório remoto.

Uma opção:

```bash
gh repo create
```

O CLI irá perguntar algumas opções.

Também existe a possibilidade de automatizar o processo usando:

```bash
gh repo create --source=. --public --push
```

Ou:

```bash
gh repo create --source=. --private --push
```

O GitHub documenta essa forma para publicar um repositório local existente.

---

# 🧠 43. Git x GitHub

Não confunda:

```text
Git
↓
sistema de controle de versão
```

com:

```text
GitHub
↓
plataforma que hospeda repositórios Git
```

Você pode utilizar Git sem GitHub.

Por exemplo:

```text
Git local
↓
histórico
↓
commits
↓
branches
```

O GitHub adiciona:

```text
☁️ hospedagem
🤝 colaboração
🔀 Pull Requests
🐛 Issues
🚀 Releases
```

---

# 🧩 44. Local x remoto

É importante entender os dois lados.

```text
LOCAL
↓
seu computador
```

```text
REMOTE
↓
GitHub
```

Exemplo:

```text
PC
│
└── meu-projeto
       ↓
   Repositório Git
       ↓
   origin
       ↓
    GitHub
```

---

# 🧠 45. O que realmente acontece no push?

Quando fazemos:

```bash
git push
```

o Git envia **commits que ainda não estão no repositório remoto**.

Não é simplesmente:

> "Copie minha pasta inteira para o GitHub."

O Git trabalha com histórico e objetos versionados.

De maneira simplificada:

```text
Arquivos
   ↓
git add
   ↓
staging
   ↓
git commit
   ↓
histórico local
   ↓
git push
   ↓
histórico remoto
```

---

# 📌 46. Primeiro projeto — exemplo completo

Vamos montar um exemplo do zero.

## Criar a pasta

```bash
mkdir estudos-python
cd estudos-python
```

## Inicializar Git

```bash
git init
```

## Definir main

```bash
git branch -M main
```

## Criar arquivos

```bash
touch README.md
touch .gitignore
touch main.py
```

## Adicionar conteúdo

```bash
nano README.md
```

```markdown
# Estudos Python

Repositório para meus estudos de Python.
```

Depois:

```bash
nano main.py
```

```python
print("Olá, mundo!")
```

E:

```bash
nano .gitignore
```

```gitignore
__pycache__/
.venv/
.env
```

---

# ➕ 47. Primeiro `git add`

```bash
git status
```

Confira.

Depois:

```bash
git add .
```

E confira novamente:

```bash
git status
```

---

# 💾 48. Primeiro commit

```bash
git commit -m "cria estrutura inicial dos estudos"
```

Confira:

```bash
git log --oneline
```

---

# ☁️ 49. Criar GitHub

No GitHub:

```text
New repository
↓
Nome: estudos-python
↓
Public ou Private
↓
Não criar README
↓
Não criar .gitignore
↓
Create repository
```

---

# 🔗 50. Conectar

Copie a URL fornecida pelo GitHub:

```bash
git remote add origin https://github.com/seu-usuario/estudos-python.git
```

Confira:

```bash
git remote -v
```

---

# 🌿 51. Branch

```bash
git branch -M main
```

Confira:

```bash
git branch
```

---

# 📤 52. Primeiro push

```bash
git push -u origin main
```

Agora entre no GitHub e atualize a página.

Seu projeto deverá aparecer lá.

---

# 🎉 53. Você acabou de criar seu primeiro repositório

Você fez:

```text
📁 Criou a pasta
   ↓
🐙 Inicializou o Git
   ↓
📄 Criou arquivos
   ↓
🛡️ Criou .gitignore
   ↓
➕ git add
   ↓
💾 git commit
   ↓
☁️ Criou o GitHub
   ↓
🔗 adicionou origin
   ↓
🌿 definiu main
   ↓
📤 git push
```

---

# 📋 CHEAT SHEET

## Criar projeto

```bash
mkdir projeto
cd projeto
```

## Git

```bash
git init
git branch -M main
```

## Configuração

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

## Arquivos

```bash
touch README.md
touch .gitignore
```

## Verificar

```bash
git status
```

## Adicionar

```bash
git add .
```

## Commit

```bash
git commit -m "primeiro commit"
```

## Histórico

```bash
git log --oneline
```

## Conectar GitHub

```bash
git remote add origin https://github.com/usuario/projeto.git
```

## Verificar remoto

```bash
git remote -v
```

## Enviar

```bash
git push -u origin main
```

## Próximos pushes

```bash
git push
```

## Receber alterações

```bash
git pull
```

## Clonar outro projeto

```bash
git clone https://github.com/usuario/projeto.git
```

---

# 🚨 Erros comuns

## `fatal: not a git repository`

Você provavelmente está fora da pasta do projeto.

Confira:

```bash
pwd
ls -la
```

Se for realmente um novo projeto:

```bash
git init
```

---

## `remote origin already exists`

Você já adicionou um remoto.

Confira:

```bash
git remote -v
```

Se precisar alterar:

```bash
git remote set-url origin https://github.com/usuario/projeto.git
```

---

## `nothing to commit`

Isso significa que não existem alterações novas para registrar.

Confira:

```bash
git status
```

---

## `src refspec main does not match any`

Normalmente significa que ainda não existe um commit na branch `main`.

Faça:

```bash
git add .
git commit -m "primeiro commit"
```

Depois:

```bash
git push -u origin main
```

---

## `rejected` no push

Pode acontecer quando o remoto possui commits que seu repositório local ainda não possui.

Por exemplo:

```text
GitHub
↓
tem histórico novo

Local
↓
histórico antigo
```

Nesse caso, não execute comandos destrutivos no impulso.

Primeiro:

```bash
git status
git pull
```

Analise o que aconteceu antes de continuar.

---

# 🧠 Fluxo para decorar

## 🆕 Projeto novo

```text
mkdir
↓
cd
↓
git init
↓
git add
↓
git commit
↓
GitHub
↓
git remote add origin
↓
git push
```

## 🔄 Projeto existente

```text
git clone
↓
cd
↓
git pull
↓
trabalhar
↓
git add
↓
git commit
↓
git push
```

---

# 🏆 REGRA DE OURO

> **Git controla o histórico local. GitHub hospeda o repositório remoto.**

Para criar um projeto novo:

```bash
git init
```

Para adicionar alterações:

```bash
git add .
```

Para registrar:

```bash
git commit -m "mensagem"
```

Para enviar:

```bash
git push
```

Para receber:

```bash
git pull
```

Para baixar um projeto existente:

```bash
git clone URL
```

### O fluxo principal:

```text
📁 projeto
   ↓
git init
   ↓
git add .
   ↓
git commit
   ↓
git remote add origin
   ↓
git push
   ↓
☁️ GitHub
```

> 💡 **Dica de estudo:** faça esse processo manualmente pelo menos algumas vezes no terminal Linux. Não tente decorar apenas os comandos. Entenda o que cada etapa representa:
> 
> ```text
> add    → preparar
> commit → registrar
> push   → enviar
> pull   → receber
> ```