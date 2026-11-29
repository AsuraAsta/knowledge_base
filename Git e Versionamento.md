- [[Instalando GIT no linux]]]
- [[Como Clonar Repositórios]]
- [[Como Criar Repositórios ]]





# 🔄 Git — Fluxo de Commit e Envio ao GitHub

---

## 1. 🧠 Como o Git Enxerga Suas Alterações (Os 3 Estágios)

Antes de sair digitando comandos, entenda onde seus arquivos ficam antes de irem para o GitHub:

1. **Working Directory (Pasta de Trabalho):** Onde você edita, cria e apaga arquivos no VS Code ou terminal.
    
2. **Staging Area (Área de Preparação / Index):** A "caixa" onde você coloca apenas os arquivos que realmente quer salvar no próximo pacote (`git add`).
    
3. **Local Repository (Histórico Local):** O pacote fechado e registrado com uma mensagem (`git commit`), pronto para ser enviado ao GitHub (`git push`).
    

---

## 2. ⚙️ Fluxo Completo de Commit (Passo a Passo)

### 1. Entre na pasta raiz do repositório e verifique o estado atual

```
cd ~/Projetos/nome-do-repositorio
git status
```

- _O que observar:_ Arquivos em **vermelho** foram modificados ou criados, mas ainda não estão na área de preparação. Arquivos em **verde** já estão prontos para o commit.
    
- _Verificação:_ Confirme se você está na branch correta (`On branch main` ou na branch da sua feature) antes de preparar os arquivos.
    

### 2. Revise exatamente o que mudou no código (Opcional, mas recomendado)

```
git diff
```

- _Verificação:_ Exibe linha por linha o que foi adicionado (`+` em verde) ou removido (`-` em vermelho). Pressione `q` para sair da visualização.
    

### 3. Adicione os arquivos à Área de Preparação (`git add`)

- **Para adicionar arquivos específicos (mais seguro):**
    

```
git add arquivo1.py pasta/arquivo2.py
```

- **Para adicionar todas as alterações da pasta atual de uma vez:**
    

```
git add .
```

- _Verificação:_ Rode `git status` novamente; os arquivos adicionados agora devem aparecer em **verde** sob `Changes to be committed`.
    

### 4. Registre o commit com uma mensagem clara (`git commit`)

Use prefixos semânticos curtos para manter o histórico legível no futuro:

|Prefixo|Descrição|
|---|---|
|`feat:`|nova funcionalidade|
|`fix:`|correção de bug|
|`docs:`|documentação / README|
|`refactor:`|melhoria de código sem mudar comportamento|
|`chore:`|configuração, `.gitignore`, dependências|

```
git commit -m "feat: adiciona script de backup automatico"
```

- _Verificação:_ O terminal retornará o hash curto do commit (ex: `[main 8f3a1c2] feat: adiciona script...`) e o resumo de arquivos alterados.
    

### 5. 🚀 Envie os commits locais para o GitHub (`git push`)

```
git push
```

_(Nota: se for o primeiro push de uma branch nova criada localmente, use_ `_git push -u origin nome-da-branch_`_)._

- _Verificação:_ O terminal finalizará com `main -> main` sem mensagens de `rejected` ou `error`.




# 🔄 Git — Sincronização Entre Dois PCs

---

## 1. 🔃 Sincronizando Entre Dois PCs (Baixar Atualizações)

Sempre que trocar de máquina e for continuar um projeto que já está clonado localmente, siga esta rotina **antes** de abrir os arquivos para editar:

### 1. Entre na pasta do projeto e baixe os commits novos do GitHub

```
cd ~/Projetos/nome-do-repositorio
git pull
```

- _O que ele faz:_ Busca o histórico novo do GitHub (`git fetch`) e aplica automaticamente na sua branch atual (`git merge`).
    
- _Verificação:_ O terminal mostrará `Already up to date.` (se não havia nada novo) ou listará os arquivos atualizados com `+` e `-` e a mensagem `Fast-forward`.
    

### 2. Quer apenas espiar se tem coisa nova sem alterar seus arquivos locais ainda?

```
git fetch
git status
```

- _Verificação:_ Se houver atualizações no outro PC que você ainda não baixou, o terminal avisará: `Your branch is behind 'origin/main' by X commits, and can be fast-forwarded.` (basta rodar `git pull` em seguida para aplicar).
    

---

## 2. ⚠️ E se você já começou a mexer no PC atual e esqueceu de dar `git pull` antes?

Se você editou arquivos localmente, ainda não deu commit, e o `git pull` reclamar dizendo `error: Your local changes to the following files would be overwritten by merge`:

### 1. Guarde suas alterações atuais numa "gaveta" temporária (`stash`)

```
git stash
```

### 2. Puxe as atualizações que vieram do outro PC

```
git pull
```

### 3. Tire suas alterações da gaveta e aplique por cima do código atualizado

```
git stash pop
```

- _Verificação:_ Rode `git status`; tanto os commits do outro PC quanto as suas alterações não commitadas estarão na pasta prontos para continuar o trabalho.
    

---

## 3. 🏆 Regra de Ouro dos 2 PCs

- **Terminou de mexer no PC 1:** `git add .` → `git commit -m "..."` → `git push`
    
- **Sentou na frente do PC 2:** `git pull` (antes de encostar no código)