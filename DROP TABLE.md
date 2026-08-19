# 💣 DROP TABLE

> 🧠 **DROP TABLE** é utilizado para **remover uma tabela inteira do banco de dados**.
> 
> Diferente do `DELETE` e do `TRUNCATE`, o `DROP TABLE` não apenas remove os registros: ele remove a **própria estrutura da tabela**.

---

# 📌 O que é DROP TABLE?

O comando `DROP TABLE` pertence à categoria:

```text
DDL — Data Definition Language
```

Sua função é eliminar uma tabela do banco.

Sintaxe básica:

```sql
DROP TABLE nome_da_tabela;
```

Exemplo:

```sql
DROP TABLE usuarios;
```

Depois dessa instrução:

```text
usuarios
   ↓
   ❌
```

A tabela deixa de existir.

---

# 🧠 O que exatamente é removido?

Quando executamos:

```sql
DROP TABLE usuarios;
```

a tabela é removida junto com sua estrutura.

Isso significa que deixam de existir, associados àquela tabela:

```text
❌ Registros
❌ Colunas
❌ Estrutura
❌ Constraints da tabela
❌ Índices da tabela
❌ Relacionamentos definidos nela
```

O comportamento exato de objetos dependentes depende do SGBD e de opções como `CASCADE`.

---

# 🆚 DROP TABLE x TRUNCATE x DELETE

Essa é a comparação mais importante para memorizar.

|Comando|Registros|Estrutura|`WHERE`|
|---|--:|--:|--:|
|`DELETE`|Remove|Mantém|✅|
|`TRUNCATE`|Remove todos|Mantém|❌|
|`DROP TABLE`|Remove|❌|❌|

Pense assim:

```text
DELETE
↓
Apaga dados

TRUNCATE
↓
Esvazia dados

DROP TABLE
↓
Destrói a tabela
```

---

# 💥 Exemplo visual

Antes:

```text
usuarios

┌─────────────────────────┐
│ id │ nome │ email       │
├────┼──────┼─────────────┤
│ 1  │ João │ joao@...    │
│ 2  │ Maria│ maria@...   │
└─────────────────────────┘
```

Executamos:

```sql
DROP TABLE usuarios;
```

Depois:

```text
usuarios
   ↓
   ❌
```

Agora uma consulta como:

```sql
SELECT *
FROM usuarios;
```

resultará em erro porque a tabela não existe mais.

---

# 🧱 DROP TABLE x DROP COLUMN

Não confunda os dois.

## DROP COLUMN

```sql
ALTER TABLE usuarios
DROP COLUMN email;
```

Remove somente:

```text
email
```

A tabela continua.

---

## DROP TABLE

```sql
DROP TABLE usuarios;
```

Remove:

```text
a tabela inteira
```

Visualmente:

```text
DROP COLUMN

usuarios
├── id
├── nome
└── email ❌


DROP TABLE

usuarios ❌
```

---

# 🛡️ DROP TABLE IF EXISTS

Uma forma muito útil é:

```sql
DROP TABLE IF EXISTS usuarios;
```

Isso verifica se a tabela existe antes de tentar removê-la.

A lógica é:

```text
A tabela existe?
      ↓
     SIM
      ↓
    DROP

      ou

      ↓
     NÃO
      ↓
Não gerar erro
```

Isso é bastante utilizado em:

- scripts;
    
- testes;
    
- ambientes de desenvolvimento;
    
- recriação de banco;
    
- pipelines;
    
- scripts de inicialização.
    

---

# 🐘 PostgreSQL

No PostgreSQL:

```sql
DROP TABLE usuarios;
```

Ou:

```sql
DROP TABLE IF EXISTS usuarios;
```

Também podemos usar `CASCADE`:

```sql
DROP TABLE usuarios CASCADE;
```

E:

```sql
DROP TABLE IF EXISTS usuarios CASCADE;
```

---

# 🔗 DROP TABLE e FOREIGN KEY

Esse é um dos pontos mais importantes.

Imagine:

```text
usuarios
   │
   │ id
   ▼
pedidos.usuario_id
```

Onde:

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY
);
```

E:

```sql
CREATE TABLE pedidos (
    id INT PRIMARY KEY,
    usuario_id INT,
    
    FOREIGN KEY (usuario_id)
        REFERENCES usuarios(id)
);
```

Agora tentamos:

```sql
DROP TABLE usuarios;
```

Dependendo do SGBD, a operação pode ser bloqueada porque `pedidos` depende de `usuarios`.

---

# 🚨 CASCADE

Alguns SGBDs permitem:

```sql
DROP TABLE usuarios CASCADE;
```

Isso significa, conceitualmente:

> "Remova a tabela e também os objetos dependentes que possam ser removidos em cascata."

Exemplo:

```text
usuarios
   ↓
pedidos
   ↓
outros objetos
```

Ao usar:

```sql
DROP TABLE usuarios CASCADE;
```

objetos dependentes podem também ser removidos.

> 🚨 **Muito cuidado com `CASCADE`.** Ele pode ter um impacto muito maior do que simplesmente apagar uma tabela.

---

# ⚠️ RESTRICT

Alguns SGBDs também permitem comportamento de restrição explícito.

No PostgreSQL:

```sql
DROP TABLE usuarios RESTRICT;
```

A ideia é:

```text
Existem dependências?
        ↓
       SIM
        ↓
Não remover
```

Isso é útil quando você quer evitar que o banco saia removendo objetos dependentes automaticamente.

---

# 🧠 CASCADE x RESTRICT

Memorize:

```text
CASCADE
↓
Pode remover dependências

RESTRICT
↓
Impede remoção quando existem dependências
```

Exemplo:

```sql
DROP TABLE usuarios CASCADE;
```

vs.

```sql
DROP TABLE usuarios RESTRICT;
```

---

# 🧩 DROP TABLE e relacionamentos

Imagine:

```text
┌───────────────┐
│   usuarios    │
│───────────────│
│ id PK         │
└───────┬───────┘
        │
        │
        ▼
┌───────────────┐
│    pedidos    │
│───────────────│
│ id PK         │
│ usuario_id FK │
└───────────────┘
```

Se você tentar apagar:

```sql
DROP TABLE usuarios;
```

o banco pode responder:

```text
❌ Existem objetos dependentes.
```

Você precisa avaliar:

```text
Posso remover a tabela?
        ↓
Existem dependências?
        ↓
     Verificar
        ↓
CASCADE ou remoção manual das dependências
```

---

# 🧠 DROP TABLE NÃO É DELETE

Isso é muito importante.

### DELETE

```sql
DELETE FROM usuarios;
```

Remove os registros.

A tabela continua:

```text
usuarios
├── id
├── nome
└── email
```

---

### DROP TABLE

```sql
DROP TABLE usuarios;
```

Remove a própria tabela:

```text
usuarios
   ↓
   ❌
```

---

# 🧠 DROP TABLE NÃO É TRUNCATE

### TRUNCATE

```sql
TRUNCATE TABLE usuarios;
```

Resultado:

```text
Tabela → ✅
Dados   → ❌
```

### DROP TABLE

```sql
DROP TABLE usuarios;
```

Resultado:

```text
Tabela → ❌
Dados   → ❌
```

---

# 🆚 Os três juntos

Imagine uma tabela:

```text
usuarios
│
├── id
├── nome
└── email
```

Com dados:

```text
1 | João
2 | Maria
3 | Carlos
```

### DELETE

```sql
DELETE FROM usuarios;
```

Resultado:

```text
usuarios
├── id
├── nome
└── email

Sem registros
```

---

### TRUNCATE

```sql
TRUNCATE TABLE usuarios;
```

Resultado:

```text
usuarios
├── id
├── nome
└── email

Sem registros
```

---

### DROP

```sql
DROP TABLE usuarios;
```

Resultado:

```text
usuarios
   ↓
   ❌
```

---

# 🧱 DROP TABLE e CREATE TABLE

Uma prática comum em ambientes de desenvolvimento é:

```sql
DROP TABLE IF EXISTS usuarios;

CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

A lógica é:

```text
Apagar tabela antiga
        ↓
Criar novamente
        ↓
Estrutura limpa
```

Isso é muito utilizado para recriar tabelas durante testes.

> 🚨 Em produção, esse padrão exige extremo cuidado.

---

# 🧪 Exemplo completo

Imagine que temos:

```sql
CREATE TABLE produtos (
    id INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    preco DECIMAL(10,2)
);
```

Inserimos dados:

```sql
INSERT INTO produtos (id, nome, preco)
VALUES
(1, 'Teclado', 150.00),
(2, 'Mouse', 80.00),
(3, 'Monitor', 900.00);
```

Agora executamos:

```sql
DROP TABLE produtos;
```

A tabela inteira desaparece.

Tentando:

```sql
SELECT *
FROM produtos;
```

teremos erro, porque:

```text
produtos
   ↓
não existe
```

---

# 🔄 Recriando depois do DROP

Depois de:

```sql
DROP TABLE produtos;
```

podemos criar novamente:

```sql
CREATE TABLE produtos (
    id INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    preco DECIMAL(10,2)
);
```

Mas atenção:

```text
A tabela foi recriada.
Os dados antigos NÃO voltaram.
```

---

# ⚠️ DROP TABLE é destrutivo

Considere:

```sql
DROP TABLE clientes;
```

Você está removendo a tabela `clientes`.

Isso pode significar a perda de:

```text
Clientes
Pedidos relacionados
Índices
Constraints
Configurações associadas
Objetos dependentes
```

Dependendo do banco e das dependências.

Por isso, antes de executar, tenha certeza sobre:

```text
✅ Banco correto
✅ Schema correto
✅ Tabela correta
✅ Ambiente correto
✅ Dependências
✅ Backup/política de recuperação
✅ Necessidade da operação
```

---

# 🔍 Verificando antes do DROP

Antes de remover:

```sql
DROP TABLE usuarios;
```

você pode verificar se a tabela existe.

Exemplo:

```sql
SELECT *
FROM information_schema.tables
WHERE table_name = 'usuarios';
```

No PostgreSQL, também pode utilizar o `psql`:

```sql
\dt
```

ou:

```sql
\d usuarios
```

---

# 🛡️ Cuidado com o ambiente

Talvez o maior erro operacional seja executar:

```sql
DROP TABLE usuarios;
```

no banco errado.

Imagine:

```text
DEV
↓
DROP TABLE usuarios
✅

PRODUÇÃO
↓
DROP TABLE usuarios
🚨
```

Por isso, antes de operações destrutivas:

```text
1. Confirme servidor
2. Confirme banco
3. Confirme schema
4. Confirme tabela
5. Verifique dependências
6. Confirme autorização
7. Avalie recuperação
```

---

# 🧠 DROP TABLE em scripts

Um padrão muito comum:

```sql
DROP TABLE IF EXISTS usuarios;

CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

Isso pode ser útil em ambientes descartáveis.

Outro exemplo:

```sql
DROP TABLE IF EXISTS pedidos;
DROP TABLE IF EXISTS usuarios;

CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);

CREATE TABLE pedidos (
    id INT PRIMARY KEY,
    usuario_id INT,
    FOREIGN KEY (usuario_id)
        REFERENCES usuarios(id)
);
```

---

# 🧩 Ordem para apagar tabelas relacionadas

Imagine:

```text
usuarios
   ↑
   │
pedidos
   ↑
   │
itens_pedido
```

Ou seja:

```text
itens_pedido
     ↓
pedidos
     ↓
usuarios
```

Se você não estiver usando `CASCADE`, normalmente precisa considerar as dependências e remover primeiro quem depende de quem.

Por exemplo:

```sql
DROP TABLE itens_pedido;
DROP TABLE pedidos;
DROP TABLE usuarios;
```

A lógica é:

```text
Dependente
   ↓
Tabela intermediária
   ↓
Tabela principal
```

> ⚠️ A ordem exata depende das constraints existentes e do SGBD.

---

# 🧠 DROP TABLE com múltiplas tabelas

Alguns SGBDs permitem:

```sql
DROP TABLE tabela1, tabela2;
```

Por exemplo:

```sql
DROP TABLE usuarios, produtos;
```

Mas em scripts importantes pode ser mais legível separar as operações.

---

# 🐘 PostgreSQL — exemplos importantes

## Remover tabela

```sql
DROP TABLE usuarios;
```

## Remover somente se existir

```sql
DROP TABLE IF EXISTS usuarios;
```

## Remover com dependências

```sql
DROP TABLE usuarios CASCADE;
```

## Impedir remoção se existirem dependências

```sql
DROP TABLE usuarios RESTRICT;
```

## Remover várias

```sql
DROP TABLE usuarios, produtos;
```

---

# 🐬 MySQL

Forma básica:

```sql
DROP TABLE usuarios;
```

Com verificação:

```sql
DROP TABLE IF EXISTS usuarios;
```

Para múltiplas tabelas:

```sql
DROP TABLE usuarios, produtos;
```

> ⚠️ `CASCADE`, foreign keys e outros detalhes possuem comportamento diferente do PostgreSQL. Consulte a documentação do SGBD utilizado antes de usar opções destrutivas.

---

# 🪟 SQL Server

Forma básica:

```sql
DROP TABLE usuarios;
```

Também é possível verificar a existência por meios próprios do SQL Server antes de executar a operação.

Por exemplo:

```sql
DROP TABLE IF EXISTS usuarios;
```

Em versões modernas do SQL Server, essa sintaxe é suportada.

---

# 🧠 DROP TABLE e backup

Uma pergunta importante:

> "Se eu dei `DROP TABLE`, consigo recuperar?"

A resposta depende do ambiente e do mecanismo de recuperação utilizado.

Possibilidades podem incluir:

```text
Backup
↓
Restore
```

ou recursos de recuperação do próprio banco.

Por isso, em ambientes importantes, nunca trate:

```sql
DROP TABLE
```

como uma operação casual.

---

# 🚨 Erros comuns

## ❌ Remover tabela errada

```sql
DROP TABLE clientes;
```

quando você queria:

```sql
DROP TABLE clientes_teste;
```

Sempre confirme o nome.

---

## ❌ Confundir tabela com coluna

Errado:

```sql
DROP TABLE email;
```

se `email` é uma coluna.

Nesse caso seria:

```sql
ALTER TABLE usuarios
DROP COLUMN email;
```

---

## ❌ Usar DROP quando queria TRUNCATE

Se a intenção era:

> "Quero limpar os dados."

Use:

```sql
TRUNCATE TABLE usuarios;
```

e não:

```sql
DROP TABLE usuarios;
```

---

## ❌ Usar DROP quando queria DELETE

Se queria:

> "Remover somente o usuário 10."

Use:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

---

## ❌ Usar CASCADE sem entender as dependências

Evite executar cegamente:

```sql
DROP TABLE usuarios CASCADE;
```

Primeiro descubra o que depende da tabela.

---

# 🧠 Como pensar quando receber uma tarefa

### "Apague esse registro."

```text
DELETE
```

Exemplo:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

---

### "Zere essa tabela."

```text
TRUNCATE
```

Exemplo:

```sql
TRUNCATE TABLE usuarios;
```

---

### "Essa tabela não será mais utilizada."

```text
DROP TABLE
```

Exemplo:

```sql
DROP TABLE usuarios;
```

---

### "Remova uma coluna."

```text
ALTER TABLE
+
DROP COLUMN
```

Exemplo:

```sql
ALTER TABLE usuarios
DROP COLUMN telefone;
```

---

# 📋 CHEAT SHEET

## Remover tabela

```sql
DROP TABLE usuarios;
```

## Remover somente se existir

```sql
DROP TABLE IF EXISTS usuarios;
```

## PostgreSQL — remover dependências

```sql
DROP TABLE usuarios CASCADE;
```

## PostgreSQL — impedir remoção com dependências

```sql
DROP TABLE usuarios RESTRICT;
```

## Remover várias tabelas

```sql
DROP TABLE usuarios, pedidos, produtos;
```

---

# 🆚 MEMORIZE ISSO

```text
📝 DELETE
→ remove registros específicos

🧹 TRUNCATE
→ remove todos os registros

💣 DROP TABLE
→ remove a tabela inteira
```

Outra forma:

```text
DELETE
   ↓
Dados específicos

TRUNCATE
   ↓
Todos os dados

DROP
   ↓
Dados + estrutura
```

---

# 🧠 Perguntas rápidas

### DROP TABLE apaga os registros?

✅ Sim.

Mas ele também remove a estrutura da tabela.

---

### DROP TABLE apaga as colunas?

✅ Sim, porque a própria tabela deixa de existir.

---

### DROP TABLE aceita WHERE?

❌ Não.

Não existe:

```sql
DROP TABLE usuarios
WHERE id = 1;
```

Para registros específicos:

```sql
DELETE FROM usuarios
WHERE id = 1;
```

---

### Posso usar DROP TABLE para limpar uma tabela?

Tecnicamente ele remove tudo, mas **não é a ferramenta correta quando você quer manter a tabela**.

Nesse caso:

```sql
TRUNCATE TABLE usuarios;
```

---

### DROP TABLE remove Foreign Keys?

As constraints da própria tabela são removidas junto com ela.

Mas outras tabelas podem possuir Foreign Keys apontando para essa tabela e impedir a operação ou exigir tratamento, dependendo do SGBD e das opções utilizadas.

---

### DROP TABLE é DDL?

✅ Sim.

Ele é tradicionalmente classificado como **DDL — Data Definition Language**.

---

### Posso criar a tabela novamente depois?

✅ Sim.

```sql
DROP TABLE usuarios;

CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

Mas os dados anteriores não serão restaurados automaticamente.

---

# 🎯 O que você precisa dominar

Para considerar `DROP TABLE` bem estudado:

-  Entender o que é `DROP TABLE`
    
-  Entender DDL
    
-  Saber que a tabela inteira é removida
    
-  Diferenciar `DROP TABLE` de `DROP COLUMN`
    
-  Diferenciar `DROP TABLE` de `TRUNCATE`
    
-  Diferenciar `DROP TABLE` de `DELETE`
    
-  Entender `IF EXISTS`
    
-  Entender `CASCADE`
    
-  Entender `RESTRICT`
    
-  Saber analisar Foreign Keys
    
-  Entender dependências entre tabelas
    
-  Saber verificar a tabela antes de apagar
    
-  Confirmar ambiente antes de operações destrutivas
    
-  Entender que recuperação depende de backup/mecanismos do banco
    
-  Conhecer diferenças entre PostgreSQL, MySQL e SQL Server
    

---

# 🏆 REGRA DE OURO

> **DROP TABLE não limpa a tabela. Ele elimina a tabela.**

Memorize:

```text
🗑️ DELETE
↓
Apaga registros

🧹 TRUNCATE
↓
Esvazia registros

💣 DROP TABLE
↓
Apaga registros
+
Apaga estrutura
```

Ou:

```text
DELETE   → "apague esses dados"
TRUNCATE → "deixe a tabela vazia"
DROP     → "essa tabela não deve mais existir"
```