# ⚙️ ALTER TABLE

> 🧠 **ALTER TABLE** é utilizado para **modificar a estrutura de uma tabela que já existe**.
> 
> Com ele podemos adicionar, alterar ou remover **colunas, constraints, chaves e outras propriedades estruturais** da tabela.

---

## 📌 O que é ALTER TABLE?

O comando `ALTER TABLE` pertence à categoria **DDL — Data Definition Language**.

Ele modifica a **estrutura** da tabela, e não os dados diretamente.

```sql
ALTER TABLE nome_da_tabela
comando;
```

Por exemplo:

```sql
ALTER TABLE usuarios
ADD COLUMN telefone VARCHAR(20);
```

Nesse caso, estamos adicionando uma nova coluna chamada `telefone` à tabela `usuarios`.

---

# 🗂️ Principais operações

|Operação|Objetivo|
|---|---|
|`ADD COLUMN`|Adicionar uma coluna|
|`DROP COLUMN`|Remover uma coluna|
|`ALTER COLUMN`|Alterar uma coluna|
|`RENAME COLUMN`|Renomear uma coluna|
|`RENAME TO`|Renomear uma tabela|
|`ADD CONSTRAINT`|Adicionar uma restrição|
|`DROP CONSTRAINT`|Remover uma restrição|
|`SET DEFAULT`|Definir valor padrão|
|`DROP DEFAULT`|Remover valor padrão|
|`SET NOT NULL`|Tornar coluna obrigatória|
|`DROP NOT NULL`|Permitir `NULL`|

---

# 🧱 Tabela utilizada nos exemplos

Vamos imaginar que temos esta tabela:

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100),
    email VARCHAR(150),
    idade INT
);
```

Dados:

```text
id | nome     | email              | idade
---|----------|--------------------|------
1  | João     | joao@email.com     | 25
2  | Maria    | maria@email.com    | 30
3  | Carlos   | carlos@email.com   | 28
```

A partir daqui vamos modificar essa tabela utilizando `ALTER TABLE`.

---

# ➕ ADD COLUMN

Utilizado para **adicionar uma nova coluna**.

## Sintaxe

```sql
ALTER TABLE tabela
ADD COLUMN coluna tipo;
```

## Exemplo

```sql
ALTER TABLE usuarios
ADD COLUMN telefone VARCHAR(20);
```

Agora:

```text
id | nome | email | idade | telefone
```

---

## ➕ Adicionando mais de uma coluna

Dependendo do SGBD, podemos adicionar várias colunas na mesma alteração.

```sql
ALTER TABLE usuarios
ADD COLUMN cidade VARCHAR(100),
ADD COLUMN estado CHAR(2);
```

Resultado:

```text
id | nome | email | idade | telefone | cidade | estado
```

> ⚠️ **Atenção:** a possibilidade de adicionar múltiplas colunas com uma única instrução pode variar conforme o banco.

---

# 🛡️ ADD COLUMN IF NOT EXISTS

Alguns bancos permitem verificar se a coluna já existe antes de criá-la.

No PostgreSQL:

```sql
ALTER TABLE usuarios
ADD COLUMN IF NOT EXISTS telefone VARCHAR(20);
```

Isso evita erro caso `telefone` já exista.

---

# 🗑️ DROP COLUMN

Utilizado para **remover uma coluna da tabela**.

```sql
ALTER TABLE usuarios
DROP COLUMN telefone;
```

A coluna `telefone` será removida.

---

## ⚠️ Cuidado com DROP COLUMN

Ao executar:

```sql
ALTER TABLE usuarios
DROP COLUMN telefone;
```

você não está apenas apagando o conteúdo da coluna.

Você está removendo a **estrutura da coluna**.

Ou seja:

```text
ANTES

id | nome | email | telefone
```

Depois:

```text
id | nome | email
```

Os dados existentes naquela coluna também serão perdidos.

> 🚨 **Regra prática:** antes de executar `DROP COLUMN`, confirme se a coluna realmente não é mais utilizada.

---

# 🛡️ DROP COLUMN IF EXISTS

No PostgreSQL:

```sql
ALTER TABLE usuarios
DROP COLUMN IF EXISTS telefone;
```

Se a coluna não existir, o PostgreSQL não gera erro.

---

# ✏️ ALTERAR O TIPO DE UMA COLUNA

Uma situação muito comum é precisar mudar o tipo de uma coluna.

Por exemplo:

```sql
idade INT
```

para:

```sql
idade BIGINT
```

---

## 🐘 PostgreSQL

No PostgreSQL usamos:

```sql
ALTER TABLE usuarios
ALTER COLUMN idade TYPE BIGINT;
```

---

## 🐬 MySQL

No MySQL normalmente usamos:

```sql
ALTER TABLE usuarios
MODIFY COLUMN idade BIGINT;
```

---

## 🪟 SQL Server

No SQL Server:

```sql
ALTER TABLE usuarios
ALTER COLUMN idade BIGINT;
```

> ⚠️ **Importante:** `ALTER TABLE` é um comando SQL, mas algumas operações possuem sintaxe diferente dependendo do SGBD.

---

# 🔄 ALTERANDO VARCHAR

Imagine:

```sql
nome VARCHAR(50)
```

e precisamos aumentar para:

```sql
nome VARCHAR(150)
```

### PostgreSQL

```sql
ALTER TABLE usuarios
ALTER COLUMN nome TYPE VARCHAR(150);
```

### MySQL

```sql
ALTER TABLE usuarios
MODIFY COLUMN nome VARCHAR(150);
```

### SQL Server

```sql
ALTER TABLE usuarios
ALTER COLUMN nome VARCHAR(150);
```

---

# ⚠️ Alteração de tipo pode causar problemas

Imagine:

```sql
idade VARCHAR(10)
```

com os seguintes valores:

```text
25
30
vinte
28
```

Se você tentar:

```sql
ALTER TABLE usuarios
ALTER COLUMN idade TYPE INT;
```

o banco pode impedir a operação porque `"vinte"` não pode ser convertido para `INT`.

Antes de alterar tipos, verifique os dados.

---

# 🔄 RENAME COLUMN

Utilizado para **renomear uma coluna**.

Exemplo:

```text
nome
```

para:

```text
nome_completo
```

---

## 🐘 PostgreSQL

```sql
ALTER TABLE usuarios
RENAME COLUMN nome TO nome_completo;
```

---

## 🐬 MySQL

```sql
ALTER TABLE usuarios
RENAME COLUMN nome TO nome_completo;
```

Em versões/uso específicos do MySQL também existe:

```sql
ALTER TABLE usuarios
CHANGE nome nome_completo VARCHAR(100);
```

---

## 🪟 SQL Server

```sql
EXEC sp_rename
    'usuarios.nome',
    'nome_completo',
    'COLUMN';
```

> ⚠️ Renomear uma coluna pode quebrar consultas, aplicações, views, procedures ou scripts que dependam do nome antigo.

---

# 🏷️ RENAME TABLE

Utilizado para alterar o nome da tabela.

Exemplo:

```sql
ALTER TABLE usuarios
RENAME TO clientes;
```

A tabela:

```text
usuarios
```

passa a ser:

```text
clientes
```

---

## ⚠️ Sintaxe varia entre bancos

### PostgreSQL

```sql
ALTER TABLE usuarios
RENAME TO clientes;
```

### MySQL

```sql
RENAME TABLE usuarios TO clientes;
```

### SQL Server

```sql
EXEC sp_rename 'usuarios', 'clientes';
```

---

# 🔐 CONSTRAINTS

`ALTER TABLE` também é muito utilizado para trabalhar com **constraints**.

Constraints são regras que controlam a integridade dos dados.

Principais:

```text
PRIMARY KEY
FOREIGN KEY
UNIQUE
NOT NULL
CHECK
DEFAULT
```

---

# 🔑 ADD PRIMARY KEY

Imagine uma tabela:

```sql
CREATE TABLE usuarios (
    id INT,
    nome VARCHAR(100)
);
```

Podemos adicionar uma chave primária posteriormente:

```sql
ALTER TABLE usuarios
ADD CONSTRAINT pk_usuarios
PRIMARY KEY (id);
```

Agora `id` será a chave primária.

---

# 🔗 ADD FOREIGN KEY

Imagine:

```sql
CREATE TABLE pedidos (
    id INT PRIMARY KEY,
    usuario_id INT
);
```

E temos:

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100)
);
```

Podemos criar o relacionamento:

```sql
ALTER TABLE pedidos
ADD CONSTRAINT fk_pedidos_usuario
FOREIGN KEY (usuario_id)
REFERENCES usuarios(id);
```

Agora:

```text
usuarios
   │
   │ id
   ▼
pedidos.usuario_id
```

A coluna `usuario_id` passa a referenciar `usuarios.id`.

---

# 🔒 ADD UNIQUE

Podemos garantir que determinados valores não sejam duplicados.

```sql
ALTER TABLE usuarios
ADD CONSTRAINT uk_usuarios_email
UNIQUE (email);
```

Agora não podemos ter:

```text
joao@email.com
joao@email.com
```

em duas linhas diferentes.

---

# ✅ ADD CHECK

Podemos adicionar uma regra para validar os dados.

```sql
ALTER TABLE usuarios
ADD CONSTRAINT chk_idade
CHECK (idade >= 18);
```

Agora o banco não aceitará:

```sql
INSERT INTO usuarios (id, nome, idade)
VALUES (10, 'Pedro', 15);
```

A regra será violada.

---

# 🛡️ DEFAULT

Podemos definir um valor padrão para uma coluna.

Por exemplo:

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100),
    ativo BOOLEAN
);
```

Podemos definir:

```sql
ALTER TABLE usuarios
ALTER COLUMN ativo SET DEFAULT TRUE;
```

No PostgreSQL.

Agora, quando um registro for inserido sem informar `ativo`, o banco poderá utilizar:

```text
TRUE
```

---

# ❌ DROP DEFAULT

Para remover o valor padrão:

```sql
ALTER TABLE usuarios
ALTER COLUMN ativo DROP DEFAULT;
```

---

# 🚫 SET NOT NULL

Podemos tornar uma coluna obrigatória.

Exemplo:

```sql
ALTER TABLE usuarios
ALTER COLUMN nome SET NOT NULL;
```

Agora:

```sql
INSERT INTO usuarios (id)
VALUES (10);
```

será rejeitado porque `nome` não pode ser `NULL`.

---

# ⚠️ Cuidado ao usar NOT NULL

Antes de executar:

```sql
ALTER TABLE usuarios
ALTER COLUMN nome SET NOT NULL;
```

verifique se existem valores `NULL`:

```sql
SELECT *
FROM usuarios
WHERE nome IS NULL;
```

Se existirem registros com `NULL`, primeiro será necessário tratar esses dados.

Por exemplo:

```sql
UPDATE usuarios
SET nome = 'Não informado'
WHERE nome IS NULL;
```

Depois:

```sql
ALTER TABLE usuarios
ALTER COLUMN nome SET NOT NULL;
```

---

# 🔓 DROP NOT NULL

No PostgreSQL:

```sql
ALTER TABLE usuarios
ALTER COLUMN nome DROP NOT NULL;
```

Isso permite que a coluna volte a aceitar `NULL`.

---

# 🗑️ DROP CONSTRAINT

Se uma constraint possui nome:

```sql
ALTER TABLE usuarios
DROP CONSTRAINT uk_usuarios_email;
```

Isso remove a constraint.

---

# 🔗 Removendo uma FOREIGN KEY

Exemplo:

```sql
ALTER TABLE pedidos
DROP CONSTRAINT fk_pedidos_usuario;
```

A relação entre:

```text
pedidos.usuario_id
```

e:

```text
usuarios.id
```

será removida.

> ⚠️ Remover a `FOREIGN KEY` não remove automaticamente a coluna.

---

# 🧠 ALTER TABLE NÃO ALTERA OS DADOS?

Essa é uma dúvida importante.

`ALTER TABLE` é principalmente utilizado para alterar a **estrutura**.

Por exemplo:

```sql
ALTER TABLE usuarios
ADD COLUMN telefone VARCHAR(20);
```

Estamos alterando a estrutura.

Já:

```sql
UPDATE usuarios
SET telefone = '31999999999';
```

estamos alterando os dados.

### Resumindo:

```text
ALTER TABLE → estrutura

INSERT       → adiciona dados
UPDATE       → modifica dados
DELETE       → remove dados
SELECT       → consulta dados
```

---

# 🆚 ALTER TABLE x UPDATE

Essa diferença é muito importante.

### ALTER TABLE

```sql
ALTER TABLE usuarios
ADD COLUMN telefone VARCHAR(20);
```

Cria uma nova coluna.

### UPDATE

```sql
UPDATE usuarios
SET telefone = '31999999999'
WHERE id = 1;
```

Modifica o conteúdo de uma linha.

### Visualmente:

```text
ALTER TABLE
     ↓
ESTRUTURA

UPDATE
     ↓
DADOS
```

---

# 🆚 DROP TABLE x DROP COLUMN

Outro ponto que costuma gerar confusão.

## DROP COLUMN

```sql
ALTER TABLE usuarios
DROP COLUMN telefone;
```

Remove uma **coluna**.

Resultado:

```text
usuarios
├── id
├── nome
└── email
```

---

## DROP TABLE

```sql
DROP TABLE usuarios;
```

Remove a **tabela inteira**.

Resultado:

```text
usuarios
    ↓
   ❌
```

> 🚨 `DROP TABLE` é muito mais destrutivo.

---

# 🆚 DELETE x TRUNCATE x DROP

|Comando|Remove|
|---|---|
|`DELETE`|Registros|
|`TRUNCATE`|Todos os registros|
|`DROP TABLE`|A tabela inteira|

Exemplo:

```sql
DELETE FROM usuarios
WHERE id = 1;
```

Remove uma linha.

```sql
TRUNCATE TABLE usuarios;
```

Remove os dados da tabela.

```sql
DROP TABLE usuarios;
```

Remove a tabela.

---

# 🧩 ALTER TABLE com múltiplas alterações

Em alguns bancos podemos fazer várias alterações em uma instrução.

Exemplo:

```sql
ALTER TABLE usuarios
ADD COLUMN telefone VARCHAR(20),
ADD COLUMN cidade VARCHAR(100);
```

Porém, para scripts de produção, muitas vezes é interessante separar alterações para facilitar:

- leitura;
    
- manutenção;
    
- rollback;
    
- identificação de erros;
    
- auditoria.
    

---

# 🏷️ Nomeando CONSTRAINTS

Uma boa prática é dar nomes às constraints.

Em vez de:

```sql
ALTER TABLE usuarios
ADD UNIQUE (email);
```

podemos fazer:

```sql
ALTER TABLE usuarios
ADD CONSTRAINT uk_usuarios_email
UNIQUE (email);
```

Assim podemos remover posteriormente:

```sql
ALTER TABLE usuarios
DROP CONSTRAINT uk_usuarios_email;
```

### Padrão interessante

```text
pk_   → Primary Key
fk_   → Foreign Key
uk_   → Unique
chk_  → Check
```

Exemplo:

```text
pk_usuarios
fk_pedidos_usuario
uk_usuarios_email
chk_usuarios_idade
```

---

# 🔍 Como descobrir a estrutura de uma tabela?

Antes de alterar uma tabela, é muito importante saber como ela está atualmente.

## PostgreSQL

No `psql`:

```sql
\d usuarios
```

Ou usando catálogo/informações do banco:

```sql
SELECT *
FROM information_schema.columns
WHERE table_name = 'usuarios';
```

---

## MySQL

```sql
DESCRIBE usuarios;
```

ou:

```sql
SHOW COLUMNS FROM usuarios;
```

---

## SQL Server

```sql
EXEC sp_help 'usuarios';
```

---

# 🧪 Exemplo completo

Vamos começar com:

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100),
    email VARCHAR(150)
);
```

### 1️⃣ Adicionar telefone

```sql
ALTER TABLE usuarios
ADD COLUMN telefone VARCHAR(20);
```

### 2️⃣ Adicionar cidade

```sql
ALTER TABLE usuarios
ADD COLUMN cidade VARCHAR(100);
```

### 3️⃣ Criar UNIQUE no email

```sql
ALTER TABLE usuarios
ADD CONSTRAINT uk_usuarios_email
UNIQUE (email);
```

### 4️⃣ Tornar nome obrigatório

PostgreSQL:

```sql
ALTER TABLE usuarios
ALTER COLUMN nome SET NOT NULL;
```

### 5️⃣ Renomear telefone

```sql
ALTER TABLE usuarios
RENAME COLUMN telefone TO celular;
```

### 6️⃣ Remover cidade

```sql
ALTER TABLE usuarios
DROP COLUMN cidade;
```

Resultado final:

```text
usuarios
│
├── id
├── nome
├── email
└── celular
```

---

# 🚨 Erros comuns

## ❌ Tentar adicionar uma coluna que já existe

```sql
ALTER TABLE usuarios
ADD COLUMN email VARCHAR(100);
```

Se `email` já existir, haverá erro.

Quando suportado:

```sql
ALTER TABLE usuarios
ADD COLUMN IF NOT EXISTS email VARCHAR(100);
```

---

## ❌ Remover coluna sem verificar dependências

Antes:

```sql
ALTER TABLE usuarios
DROP COLUMN email;
```

Verifique se:

- aplicações utilizam a coluna;
    
- queries utilizam a coluna;
    
- views dependem dela;
    
- procedures dependem dela;
    
- índices dependem dela;
    
- constraints dependem dela.
    

---

## ❌ Alterar tipo sem verificar os dados

Evite fazer diretamente:

```sql
ALTER TABLE usuarios
ALTER COLUMN idade TYPE INT;
```

sem antes verificar se todos os valores podem ser convertidos.

---

## ❌ Criar NOT NULL sem verificar NULL

Antes:

```sql
ALTER TABLE usuarios
ALTER COLUMN nome SET NOT NULL;
```

Faça:

```sql
SELECT *
FROM usuarios
WHERE nome IS NULL;
```

---

## ❌ Confundir coluna com constraint

Isso:

```sql
ALTER TABLE usuarios
DROP COLUMN email;
```

remove a coluna.

Enquanto:

```sql
ALTER TABLE usuarios
DROP CONSTRAINT uk_usuarios_email;
```

remove apenas a regra `UNIQUE`.

A coluna continua existindo.

---

# 🧠 Como pensar no ALTER TABLE

Quando você receber uma tarefa como:

> "Precisamos adicionar telefone na tabela clientes."

Pense:

```text
Preciso modificar a estrutura?
        ↓
       SIM
        ↓
ALTER TABLE
        ↓
ADD COLUMN
```

Então:

```sql
ALTER TABLE clientes
ADD COLUMN telefone VARCHAR(20);
```

---

Outra tarefa:

> "O nome da coluna telefone está errado."

Pense:

```text
Preciso mudar o nome?
        ↓
       SIM
        ↓
RENAME COLUMN
```

---

Outra:

> "A coluna telefone não será mais utilizada."

Pense:

```text
Preciso remover a coluna?
        ↓
       SIM
        ↓
DROP COLUMN
```

---

Outra:

> "O email não pode ser duplicado."

Pense:

```text
Preciso criar uma regra?
        ↓
       SIM
        ↓
UNIQUE CONSTRAINT
```

Então:

```sql
ALTER TABLE usuarios
ADD CONSTRAINT uk_usuarios_email
UNIQUE (email);
```

---

# 📋 Cheat Sheet

## Adicionar coluna

```sql
ALTER TABLE tabela
ADD COLUMN coluna TIPO;
```

## Remover coluna

```sql
ALTER TABLE tabela
DROP COLUMN coluna;
```

## Renomear coluna

```sql
ALTER TABLE tabela
RENAME COLUMN antigo TO novo;
```

## Renomear tabela

```sql
ALTER TABLE tabela
RENAME TO novo_nome;
```

## Adicionar Primary Key

```sql
ALTER TABLE tabela
ADD CONSTRAINT pk_tabela
PRIMARY KEY (id);
```

## Adicionar Foreign Key

```sql
ALTER TABLE tabela
ADD CONSTRAINT fk_tabela
FOREIGN KEY (coluna)
REFERENCES outra_tabela(id);
```

## Adicionar UNIQUE

```sql
ALTER TABLE tabela
ADD CONSTRAINT uk_tabela_coluna
UNIQUE (coluna);
```

## Adicionar CHECK

```sql
ALTER TABLE tabela
ADD CONSTRAINT chk_tabela_coluna
CHECK (coluna > 0);
```

## Remover constraint

```sql
ALTER TABLE tabela
DROP CONSTRAINT nome_constraint;
```

---

# 🐘 PostgreSQL — Resumo

Como o PostgreSQL é bastante utilizado para estudos e backend, vale memorizar estas formas:

```sql
-- Adicionar coluna
ALTER TABLE usuarios
ADD COLUMN telefone VARCHAR(20);

-- Remover coluna
ALTER TABLE usuarios
DROP COLUMN telefone;

-- Renomear coluna
ALTER TABLE usuarios
RENAME COLUMN telefone TO celular;

-- Renomear tabela
ALTER TABLE usuarios
RENAME TO clientes;

-- Alterar tipo
ALTER TABLE usuarios
ALTER COLUMN idade TYPE BIGINT;

-- Definir DEFAULT
ALTER TABLE usuarios
ALTER COLUMN ativo SET DEFAULT TRUE;

-- Remover DEFAULT
ALTER TABLE usuarios
ALTER COLUMN ativo DROP DEFAULT;

-- NOT NULL
ALTER TABLE usuarios
ALTER COLUMN nome SET NOT NULL;

-- Remover NOT NULL
ALTER TABLE usuarios
ALTER COLUMN nome DROP NOT NULL;

-- Adicionar constraint
ALTER TABLE usuarios
ADD CONSTRAINT uk_usuarios_email
UNIQUE (email);

-- Remover constraint
ALTER TABLE usuarios
DROP CONSTRAINT uk_usuarios_email;
```

---

# 🧭 Fluxo recomendado antes de alterar uma tabela

```text
1. Identificar a tabela
        ↓
2. Verificar a estrutura atual
        ↓
3. Verificar os dados existentes
        ↓
4. Verificar constraints/dependências
        ↓
5. Definir a alteração
        ↓
6. Executar ALTER TABLE
        ↓
7. Validar a estrutura
        ↓
8. Testar as aplicações/queries dependentes
```

---

# 🧠 Perguntas rápidas

### `ALTER TABLE` é DDL ou DML?

**DDL.**

```text
DDL
└── ALTER TABLE
```

---

### `ALTER TABLE` altera dados?

Pode afetar dados indiretamente em algumas alterações estruturais, mas seu objetivo principal é **alterar a estrutura do banco**.

---

### Posso adicionar uma coluna?

Sim:

```sql
ALTER TABLE usuarios
ADD COLUMN telefone VARCHAR(20);
```

---

### Posso remover uma coluna?

Sim:

```sql
ALTER TABLE usuarios
DROP COLUMN telefone;
```

---

### Posso renomear uma coluna?

Sim:

```sql
ALTER TABLE usuarios
RENAME COLUMN telefone TO celular;
```

---

### Posso alterar o tipo?

Sim, mas a sintaxe depende do SGBD.

PostgreSQL:

```sql
ALTER TABLE usuarios
ALTER COLUMN idade TYPE BIGINT;
```

MySQL:

```sql
ALTER TABLE usuarios
MODIFY COLUMN idade BIGINT;
```

---

### Posso adicionar uma FOREIGN KEY depois que a tabela já existe?

Sim:

```sql
ALTER TABLE pedidos
ADD CONSTRAINT fk_pedidos_usuario
FOREIGN KEY (usuario_id)
REFERENCES usuarios(id);
```

---

# 🎯 O que você deve dominar

Para considerar `ALTER TABLE` bem estudado, domine principalmente:

-  Entender o propósito do `ALTER TABLE`
    
-  `ADD COLUMN`
    
-  `DROP COLUMN`
    
-  `RENAME COLUMN`
    
-  `RENAME TABLE`
    
-  Alteração de tipos
    
-  `ADD CONSTRAINT`
    
-  `DROP CONSTRAINT`
    
-  `PRIMARY KEY`
    
-  `FOREIGN KEY`
    
-  `UNIQUE`
    
-  `CHECK`
    
-  `DEFAULT`
    
-  `NOT NULL`
    
-  Diferenças entre PostgreSQL, MySQL e SQL Server
    
-  Verificar dados antes de alterar tipos
    
-  Verificar `NULL` antes de adicionar `NOT NULL`
    
-  Verificar dependências antes de `DROP COLUMN`
    

---

> 💡 **Regra de ouro:** antes de executar um `ALTER TABLE` em um banco importante, pense sempre: **"O que essa alteração vai quebrar ou modificar?"**
> 
> `ADD` geralmente adiciona estrutura.  
> `ALTER` modifica estrutura.  
> `RENAME` muda nomes.  
> `DROP` remove estrutura.  
> `ADD CONSTRAINT` cria regras.  
> `DROP CONSTRAINT` remove regras.