# ➕ INSERT

> 🧠 **INSERT** é utilizado para **adicionar novos registros em uma tabela**.
> 
> Diferente de `CREATE TABLE` e `ALTER TABLE`, que trabalham com a estrutura, o `INSERT` trabalha diretamente com os **dados**.
> 
> Ele faz parte da categoria:
> 
> ```text
> DML — Data Manipulation Language
> ```

---

# 📌 O que é INSERT?

Imagine que temos esta tabela:

```text
usuarios

id | nome   | email
---|--------|----------------
1  | João   | joao@email.com
2  | Maria  | maria@email.com
```

Podemos adicionar um novo usuário com:

```sql
INSERT INTO usuarios (id, nome, email)
VALUES (3, 'Carlos', 'carlos@email.com');
```

Resultado:

```text
id | nome   | email
---|--------|----------------
1  | João   | joao@email.com
2  | Maria  | maria@email.com
3  | Carlos | carlos@email.com
```

---

# 🧠 Conceito principal

Pense no `INSERT` assim:

```text
INSERT INTO
      ↓
Em qual tabela?

(colunas)
      ↓
Quais colunas vou preencher?

VALUES
      ↓
Quais valores serão inseridos?
```

A estrutura mais importante é:

```sql
INSERT INTO tabela (coluna1, coluna2, coluna3)
VALUES (valor1, valor2, valor3);
```

---

# 🧱 Sintaxe básica

```sql
INSERT INTO nome_da_tabela
    (coluna1, coluna2, coluna3)
VALUES
    (valor1, valor2, valor3);
```

Exemplo:

```sql
INSERT INTO usuarios
    (id, nome, email)
VALUES
    (1, 'João', 'joao@email.com');
```

---

# 🏷️ INSERT INTO

A palavra:

```sql
INSERT INTO
```

indica:

> "Quero inserir dados nesta tabela."

Exemplo:

```sql
INSERT INTO usuarios
```

Depois informamos as colunas e os valores.

---

# 📋 Informando as colunas

Uma boa prática é especificar quais colunas receberão valores:

```sql
INSERT INTO usuarios
    (nome, email)
VALUES
    ('João', 'joao@email.com');
```

Isso é melhor do que depender da ordem de todas as colunas da tabela.

---

# ⚠️ Por que informar as colunas?

Imagine:

```sql
CREATE TABLE usuarios (
    id INT,
    nome VARCHAR(100),
    email VARCHAR(150),
    telefone VARCHAR(20)
);
```

Você pode inserir:

```sql
INSERT INTO usuarios
    (nome, email)
VALUES
    ('João', 'joao@email.com');
```

A coluna `telefone` não foi informada.

Se ela permitir `NULL` ou possuir um `DEFAULT`, o banco poderá preencher de acordo com essas regras.

---

# 🧠 INSERT sem informar todas as colunas

É permitido não preencher todas as colunas quando as colunas restantes:

```text
aceitam NULL
ou
possuem DEFAULT
ou
são geradas automaticamente
```

Exemplo:

```sql
CREATE TABLE usuarios (
    id INT GENERATED ALWAYS AS IDENTITY,
    nome VARCHAR(100) NOT NULL,
    telefone VARCHAR(20),
    ativo BOOLEAN DEFAULT TRUE
);
```

Podemos fazer:

```sql
INSERT INTO usuarios (nome)
VALUES ('João');
```

O banco pode gerar:

```text
id → automaticamente
nome → João
telefone → NULL
ativo → TRUE
```

---

# 🔢 INSERT com PRIMARY KEY

Se a tabela exigir:

```sql
id INT PRIMARY KEY
```

e não houver geração automática, precisamos informar o `id`.

```sql
INSERT INTO usuarios
    (id, nome)
VALUES
    (1, 'João');
```

Se tentarmos inserir outro registro com:

```sql
id = 1
```

teremos uma violação da `PRIMARY KEY`.

---

# 🧬 INSERT com ID automático

Se o banco gerar o ID automaticamente, não precisamos informar a coluna.

Exemplo no PostgreSQL:

```sql
CREATE TABLE usuarios (
    id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);
```

Então:

```sql
INSERT INTO usuarios (nome)
VALUES ('João');
```

O banco pode gerar:

```text
id = 1
```

Depois:

```sql
INSERT INTO usuarios (nome)
VALUES ('Maria');
```

Pode gerar:

```text
id = 2
```

---

# 🐬 MySQL — AUTO_INCREMENT

Exemplo:

```sql
CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);
```

Insert:

```sql
INSERT INTO usuarios (nome)
VALUES ('João');
```

---

# 🪟 SQL Server — IDENTITY

```sql
CREATE TABLE usuarios (
    id INT IDENTITY(1,1) PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);
```

Insert:

```sql
INSERT INTO usuarios (nome)
VALUES ('João');
```

---

# ➕ Inserindo vários registros

Não precisamos fazer um `INSERT` para cada linha.

Podemos inserir várias linhas de uma vez:

```sql
INSERT INTO usuarios
    (nome, email)
VALUES
    ('João', 'joao@email.com'),
    ('Maria', 'maria@email.com'),
    ('Carlos', 'carlos@email.com');
```

Resultado:

```text
João
Maria
Carlos
```

---

# 🧠 Por que inserir várias linhas de uma vez?

Normalmente é mais conveniente e pode ser mais eficiente do que executar várias instruções separadas.

Em vez de:

```sql
INSERT INTO usuarios (nome)
VALUES ('João');

INSERT INTO usuarios (nome)
VALUES ('Maria');

INSERT INTO usuarios (nome)
VALUES ('Carlos');
```

podemos fazer:

```sql
INSERT INTO usuarios (nome)
VALUES
    ('João'),
    ('Maria'),
    ('Carlos');
```

---

# 🏗️ INSERT respeitando a ordem das colunas

Observe:

```sql
INSERT INTO usuarios
    (nome, email)
VALUES
    ('João', 'joao@email.com');
```

A correspondência é:

```text
nome
 ↓
'João'

email
 ↓
'joao@email.com'
```

A ordem precisa estar correta.

---

# ⚠️ Erro clássico

Errado:

```sql
INSERT INTO usuarios
    (nome, email)
VALUES
    ('joao@email.com', 'João');
```

Isso pode tentar colocar:

```text
nome  = joao@email.com
email = João
```

A ordem dos valores corresponde à ordem das colunas.

---

# 📝 INSERT com diferentes tipos de dados

Exemplo:

```sql
INSERT INTO usuarios
    (nome, idade, salario, ativo, data_nascimento)
VALUES
    ('João', 25, 3500.50, TRUE, '2001-05-10');
```

Observe:

```text
'João'
↓
texto

25
↓
inteiro

3500.50
↓
decimal

TRUE
↓
boolean

'2001-05-10'
↓
data
```

---

# 🔤 Strings

Textos normalmente utilizam aspas simples:

```sql
INSERT INTO usuarios (nome)
VALUES ('João');
```

Prefira:

```sql
'João'
```

em vez de:

```sql
"João"
```

porque aspas duplas são utilizadas como delimitadores de identificadores em muitos SGBDs.

---

# 🔢 Números

Não usamos aspas para números normalmente:

```sql
INSERT INTO produtos (preco)
VALUES (150.90);
```

Evite:

```sql
INSERT INTO produtos (preco)
VALUES ('150.90');
```

Embora alguns bancos possam fazer conversões implícitas, é melhor utilizar o tipo correto.

---

# ✅ BOOLEAN

Exemplo:

```sql
INSERT INTO usuarios
    (nome, ativo)
VALUES
    ('João', TRUE);
```

Dependendo do SGBD, a representação e conversão dos valores booleanos pode variar.

---

# 📅 Datas

Exemplo:

```sql
INSERT INTO usuarios
    (nome, data_nascimento)
VALUES
    ('João', '2001-05-10');
```

Uma forma comum e clara é:

```text
YYYY-MM-DD
```

---

# 🕐 TIMESTAMP

Exemplo:

```sql
INSERT INTO pedidos
    (usuario_id, criado_em)
VALUES
    (1, CURRENT_TIMESTAMP);
```

O banco pode preencher com a data e hora atuais.

---

# ❓ INSERT com NULL

Podemos inserir explicitamente `NULL`:

```sql
INSERT INTO usuarios
    (nome, telefone)
VALUES
    ('João', NULL);
```

Resultado:

```text
nome  | telefone
------|---------
João  | NULL
```

Mas isso só funcionará se a coluna permitir `NULL`.

Se tivermos:

```sql
telefone VARCHAR(20) NOT NULL
```

o insert será rejeitado.

---

# 🛡️ INSERT e DEFAULT

Imagine:

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100),
    ativo BOOLEAN DEFAULT TRUE
);
```

Podemos fazer:

```sql
INSERT INTO usuarios
    (id, nome)
VALUES
    (1, 'João');
```

O banco poderá aplicar:

```text
ativo = TRUE
```

automaticamente.

---

# 🧠 DEFAULT x NULL

São coisas diferentes.

### DEFAULT

O banco fornece um valor padrão.

```sql
ativo BOOLEAN DEFAULT TRUE
```

### NULL

Indica ausência de valor.

```sql
telefone = NULL
```

---

# ⚠️ Uma observação importante

Se você fizer:

```sql
INSERT INTO usuarios
    (nome, ativo)
VALUES
    ('João', NULL);
```

você está explicitamente colocando `NULL`.

Nesse caso, o `DEFAULT` normalmente não será aplicado simplesmente porque a coluna possui um valor explícito.

Para utilizar o padrão, omita a coluna ou, quando suportado pelo SGBD, use a palavra `DEFAULT`.

Exemplo:

```sql
INSERT INTO usuarios
    (nome, ativo)
VALUES
    ('João', DEFAULT);
```

---

# 🔄 INSERT + DEFAULT

Exemplo:

```sql
INSERT INTO usuarios
    (nome, ativo)
VALUES
    ('João', DEFAULT);
```

Se:

```sql
ativo BOOLEAN DEFAULT TRUE
```

o resultado será:

```text
ativo = TRUE
```

---

# 🔗 INSERT em tabelas relacionadas

Imagine:

```text
usuarios
│
├── id
└── nome

pedidos
│
├── id
├── usuario_id
└── valor
```

Primeiro inserimos o usuário:

```sql
INSERT INTO usuarios
    (id, nome)
VALUES
    (1, 'João');
```

Depois inserimos o pedido:

```sql
INSERT INTO pedidos
    (usuario_id, valor)
VALUES
    (1, 500.00);
```

A `FOREIGN KEY` garante que:

```text
pedidos.usuario_id
        ↓
usuarios.id
```

seja um relacionamento válido.

---

# 🚨 FOREIGN KEY e INSERT

Imagine:

```sql
INSERT INTO pedidos
    (usuario_id, valor)
VALUES
    (999, 500.00);
```

Se não existir:

```text
usuarios.id = 999
```

o banco pode rejeitar o `INSERT` por violação de `FOREIGN KEY`.

---

# 🔑 INSERT e UNIQUE

Se temos:

```sql
email VARCHAR(150) UNIQUE
```

e já existe:

```text
joao@email.com
```

tentar:

```sql
INSERT INTO usuarios
    (email)
VALUES
    ('joao@email.com');
```

pode gerar erro por duplicidade.

---

# 🔐 INSERT e CHECK

Imagine:

```sql
idade INT CHECK (idade >= 18)
```

Então:

```sql
INSERT INTO usuarios
    (idade)
VALUES
    (15);
```

será rejeitado porque:

```text
15 < 18
```

viola a regra.

---

# 🧩 INSERT INTO ... SELECT

Uma forma muito poderosa é inserir dados vindos de outra consulta.

Exemplo:

```sql
INSERT INTO usuarios_backup
    (id, nome, email)
SELECT
    id,
    nome,
    email
FROM usuarios;
```

Isso faz:

```text
usuarios
   ↓
SELECT
   ↓
usuarios_backup
   ↓
INSERT
```

---

# 🧠 Por que usar INSERT ... SELECT?

Muito utilizado para:

- migração de dados;
    
- criação de cópias;
    
- carga de dados;
    
- transformação;
    
- ETL;
    
- movimentação entre tabelas.
    

---

# 🔥 Exemplo com filtro

Podemos inserir apenas usuários ativos:

```sql
INSERT INTO usuarios_ativos
    (id, nome, email)
SELECT
    id,
    nome,
    email
FROM usuarios
WHERE ativo = TRUE;
```

Aqui:

```text
SELECT
↓
seleciona ativos

INSERT
↓
coloca em outra tabela
```

---

# 🧮 INSERT ... SELECT com transformação

Também podemos transformar os dados:

```sql
INSERT INTO usuarios_resumo
    (id, nome_completo)
SELECT
    id,
    UPPER(nome)
FROM usuarios;
```

O valor será inserido em maiúsculas.

---

# 🔄 INSERT de uma tabela para outra

Exemplo:

```sql
INSERT INTO produtos_backup
    (id, nome, preco)
SELECT
    id,
    nome,
    preco
FROM produtos;
```

Isso copia os registros selecionados.

> ⚠️ Isso não significa necessariamente que toda a estrutura, constraints e índices da tabela original sejam copiados.

---

# 🧠 INSERT ... SELECT x CREATE TABLE AS

Não confunda.

### INSERT ... SELECT

A tabela destino já existe:

```sql
INSERT INTO backup
SELECT ...
FROM origem;
```

### CREATE TABLE AS

Cria uma nova tabela a partir de um `SELECT`:

```sql
CREATE TABLE backup AS
SELECT *
FROM origem;
```

---

# 🧩 INSERT e SELECT em conjunto

Um exemplo bastante utilizado:

```sql
INSERT INTO clientes_ativos
    (id, nome, email)
SELECT
    id,
    nome,
    email
FROM clientes
WHERE ativo = TRUE;
```

Isso é uma excelente forma de praticar `SELECT` + `WHERE` + `INSERT`.

---

# 🧠 INSERT e transações

O `INSERT` pode participar de uma transação.

Exemplo:

```sql
BEGIN;

INSERT INTO usuarios
    (nome)
VALUES
    ('João');

INSERT INTO pedidos
    (usuario_id, valor)
VALUES
    (1, 500.00);

COMMIT;
```

Se alguma etapa falhar, dependendo do SGBD e do tratamento adotado, podemos utilizar:

```sql
ROLLBACK;
```

Por exemplo:

```sql
BEGIN;

INSERT INTO usuarios
    (nome)
VALUES
    ('João');

ROLLBACK;
```

O objetivo é desfazer as alterações da transação.

---

# 🔄 INSERT + COMMIT

Fluxo:

```text
BEGIN
 ↓
INSERT
 ↓
INSERT
 ↓
COMMIT
 ↓
Alterações confirmadas
```

---

# ↩️ INSERT + ROLLBACK

Fluxo:

```text
BEGIN
 ↓
INSERT
 ↓
ROLLBACK
 ↓
Alterações desfeitas
```

O comportamento de autocommit e alguns detalhes variam conforme o SGBD e a ferramenta utilizada.

---

# 🧠 INSERT e autocommit

Dependendo da configuração, uma ferramenta pode trabalhar com **autocommit**.

Nesse caso, a alteração pode ser confirmada automaticamente após a execução.

Exemplo conceitual:

```text
INSERT
 ↓
COMMIT automático
```

Por isso, em operações importantes, é importante saber como a sua ferramenta e seu banco estão configurados.

---

# 🛠️ RETURNING — PostgreSQL

No PostgreSQL, podemos obter os dados inseridos imediatamente:

```sql
INSERT INTO usuarios (nome)
VALUES ('João')
RETURNING id, nome;
```

Resultado:

```text
id | nome
---|------
1  | João
```

Isso é muito útil quando o banco gera automaticamente o ID.

---

# 🐬 INSERT IGNORE — MySQL

O MySQL possui:

```sql
INSERT IGNORE
```

Exemplo:

```sql
INSERT IGNORE INTO usuarios
    (email)
VALUES
    ('joao@email.com');
```

Ele pode ignorar determinados erros de inserção, dependendo do caso.

> ⚠️ Use com cuidado. Ignorar erros pode esconder problemas nos dados.

---

# 🐘 ON CONFLICT — PostgreSQL

No PostgreSQL podemos tratar conflitos de chave/unique.

Exemplo:

```sql
INSERT INTO usuarios
    (email, nome)
VALUES
    ('joao@email.com', 'João')
ON CONFLICT (email)
DO NOTHING;
```

Se o email já existir:

```text
não insere novamente
```

---

# 🔄 ON CONFLICT DO UPDATE

Também podemos atualizar quando ocorrer conflito.

```sql
INSERT INTO usuarios
    (email, nome)
VALUES
    ('joao@email.com', 'João')
ON CONFLICT (email)
DO UPDATE SET
    nome = EXCLUDED.nome;
```

Isso é um exemplo de **UPSERT**.

---

# 🔄 UPSERT

UPSERT significa, de forma simplificada:

```text
INSERT
   ↓
Se não existir → insere
   ↓
Se já existir → atualiza
```

Cada SGBD possui sua própria sintaxe.

### PostgreSQL

```sql
INSERT INTO usuarios (email, nome)
VALUES ('joao@email.com', 'João')
ON CONFLICT (email)
DO UPDATE SET
    nome = EXCLUDED.nome;
```

### MySQL

Uma abordagem comum utiliza:

```sql
INSERT INTO usuarios (email, nome)
VALUES ('joao@email.com', 'João')
ON DUPLICATE KEY UPDATE
    nome = VALUES(nome);
```

A sintaxe disponível e recomendada pode variar conforme a versão do MySQL.

---

# 🧠 INSERT e sequência de IDs

Imagine:

```text
id
1
2
3
```

Se os IDs forem gerados automaticamente, não devemos normalmente fazer:

```sql
INSERT INTO usuarios
    (id, nome)
VALUES
    (4, 'João');
```

sem necessidade.

É melhor deixar o banco gerenciar o ID:

```sql
INSERT INTO usuarios
    (nome)
VALUES
    ('João');
```

---

# ⚠️ Inserir manualmente um ID automático

Pode ser necessário em alguns cenários, como:

- migração;
    
- restauração;
    
- carga de dados;
    
- correção controlada.
    

Mas isso exige atenção com a sequência/identity para evitar futuros conflitos.

---

# 📊 INSERT em massa

Para inserir muitos registros:

```sql
INSERT INTO produtos
    (nome, preco)
VALUES
    ('Teclado', 150.00),
    ('Mouse', 80.00),
    ('Monitor', 900.00),
    ('Headset', 250.00);
```

---

# 🚀 Performance em grandes volumes

Para poucos registros, `INSERT` convencional é suficiente.

Para milhões de linhas, pode ser melhor utilizar recursos específicos do SGBD, como:

```text
Bulk Load
COPY
LOAD DATA
BULK INSERT
```

dependendo do banco.

Por exemplo, PostgreSQL possui:

```sql
COPY
```

para cargas de dados de alto volume.

---

# 🧪 Exemplo completo

Vamos imaginar:

```sql
CREATE TABLE produtos (
    id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    preco DECIMAL(10,2) NOT NULL,
    estoque INT DEFAULT 0,
    ativo BOOLEAN DEFAULT TRUE
);
```

Agora inserimos:

```sql
INSERT INTO produtos
    (nome, preco, estoque)
VALUES
    ('Teclado', 150.00, 10);
```

O banco poderá gerar:

```text
id    → automático
nome  → Teclado
preço → 150.00
estoque → 10
ativo → TRUE
```

---

# 🔥 Inserindo vários produtos

```sql
INSERT INTO produtos
    (nome, preco, estoque)
VALUES
    ('Teclado', 150.00, 10),
    ('Mouse', 80.00, 25),
    ('Monitor', 900.00, 5),
    ('Headset', 250.00, 15);
```

---

# 🔎 Conferindo o INSERT

Depois:

```sql
SELECT *
FROM produtos;
```

Resultado possível:

```text
id | nome     | preco  | estoque | ativo
---|----------|--------|---------|------
1  | Teclado  | 150.00 | 10      | true
2  | Mouse    | 80.00  | 25      | true
3  | Monitor  | 900.00 | 5       | true
4  | Headset  | 250.00 | 15      | true
```

---

# 🧠 Fluxo mental

Quando alguém disser:

> "Cadastre um novo usuário."

Pense:

```text
Quero adicionar uma linha
        ↓
INSERT
        ↓
Qual tabela?
        ↓
usuarios
        ↓
Quais campos?
        ↓
nome, email
        ↓
Quais valores?
        ↓
João, joao@email.com
```

SQL:

```sql
INSERT INTO usuarios
    (nome, email)
VALUES
    ('João', 'joao@email.com');
```

---

Outro exemplo:

> "Cadastre três produtos."

```sql
INSERT INTO produtos
    (nome, preco)
VALUES
    ('Teclado', 150.00),
    ('Mouse', 80.00),
    ('Monitor', 900.00);
```

---

# 🚨 Erros comuns

## ❌ Esquecer os valores

Errado:

```sql
INSERT INTO usuarios
    (nome, email);
```

Correto:

```sql
INSERT INTO usuarios
    (nome, email)
VALUES
    ('João', 'joao@email.com');
```

---

## ❌ Quantidade de colunas diferente da quantidade de valores

Errado:

```sql
INSERT INTO usuarios
    (nome, email)
VALUES
    ('João');
```

Você informou:

```text
2 colunas
1 valor
```

Correto:

```sql
INSERT INTO usuarios
    (nome, email)
VALUES
    ('João', 'joao@email.com');
```

---

# ❌ Ordem errada dos valores

```sql
INSERT INTO usuarios
    (nome, email)
VALUES
    ('joao@email.com', 'João');
```

A ordem não corresponde aos tipos e significados das colunas.

---

# ❌ Inserir NULL em NOT NULL

Se:

```sql
nome VARCHAR(100) NOT NULL
```

e fizermos:

```sql
INSERT INTO usuarios
    (nome)
VALUES
    (NULL);
```

o banco rejeitará a operação.

---

# ❌ Violar PRIMARY KEY

```sql
INSERT INTO usuarios
    (id, nome)
VALUES
    (1, 'João');
```

Se `id = 1` já existir:

```text
❌ violação de PRIMARY KEY
```

---

# ❌ Violar UNIQUE

Se:

```sql
email UNIQUE
```

e já existir:

```text
joao@email.com
```

não podemos inserir outro registro com o mesmo email, salvo se o SGBD/nossa instrução tratar explicitamente o conflito.

---

# ❌ Violar FOREIGN KEY

Se:

```sql
usuario_id = 999
```

mas:

```text
usuarios.id = 999
```

não existir, a inserção poderá ser rejeitada.

---

# ❌ Violar CHECK

Se:

```sql
idade INT CHECK (idade >= 18)
```

não faça:

```sql
INSERT INTO usuarios
    (idade)
VALUES
    (15);
```

---

# 🚨 INSERT sem especificar colunas

Pode existir:

```sql
INSERT INTO usuarios
VALUES
    (1, 'João', 'joao@email.com');
```

Mas essa abordagem é mais frágil porque depende da ordem exata das colunas.

Prefira:

```sql
INSERT INTO usuarios
    (id, nome, email)
VALUES
    (1, 'João', 'joao@email.com');
```

---

# 🧠 INSERT x UPDATE

Essa diferença precisa ficar clara.

## INSERT

Cria um novo registro:

```sql
INSERT INTO usuarios
    (nome)
VALUES
    ('João');
```

Resultado:

```text
Nova linha
```

---

## UPDATE

Modifica uma linha existente:

```sql
UPDATE usuarios
SET nome = 'João Silva'
WHERE id = 1;
```

Resultado:

```text
Linha existente alterada
```

Memorize:

```text
INSERT
↓
ENTRA dado novo

UPDATE
↓
MUDA dado existente
```

---

# 🆚 INSERT x CREATE TABLE

Também não confunda:

```sql
CREATE TABLE usuarios (...);
```

Cria a estrutura.

Enquanto:

```sql
INSERT INTO usuarios (...);
```

adiciona dados.

```text
CREATE TABLE
↓
estrutura

INSERT
↓
dados
```

---

# 🆚 INSERT x ALTER TABLE

```sql
ALTER TABLE usuarios
ADD COLUMN telefone VARCHAR(20);
```

Modifica a estrutura.

Enquanto:

```sql
INSERT INTO usuarios
    (nome, telefone)
VALUES
    ('João', '999999999');
```

adiciona um registro.

---

# 🧩 INSERT com SELECT

Um dos padrões que você deve memorizar:

```sql
INSERT INTO destino
    (coluna1, coluna2)
SELECT
    coluna1,
    coluna2
FROM origem
WHERE condição;
```

Exemplo:

```sql
INSERT INTO usuarios_ativos
    (id, nome)
SELECT
    id,
    nome
FROM usuarios
WHERE ativo = TRUE;
```

---

# 🧭 MODELO MENTAL

Antes de escrever um `INSERT`, pergunte:

```text
1. Qual tabela?
        ↓
2. Quais colunas?
        ↓
3. Quais valores?
        ↓
4. Alguma coluna é automática?
        ↓
5. Existem NOT NULL?
        ↓
6. Existem DEFAULT?
        ↓
7. Existem UNIQUE?
        ↓
8. Existem FOREIGN KEY?
        ↓
9. Existem CHECK?
```

---

# 🔥 EXEMPLO COMPLETO

Tabela:

```sql
CREATE TABLE usuarios (
    id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    idade INT CHECK (idade >= 18),
    ativo BOOLEAN DEFAULT TRUE,
    criado_em TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Insert:

```sql
INSERT INTO usuarios
    (nome, email, idade)
VALUES
    ('João', 'joao@email.com', 25);
```

O banco pode gerar automaticamente:

```text
id        → automático
nome      → João
email     → joao@email.com
idade     → 25
ativo     → TRUE
criado_em → data/hora atual
```

---

# 📋 CHEAT SHEET

## Inserir um registro

```sql
INSERT INTO usuarios
    (nome, email)
VALUES
    ('João', 'joao@email.com');
```

## Inserir vários registros

```sql
INSERT INTO usuarios
    (nome, email)
VALUES
    ('João', 'joao@email.com'),
    ('Maria', 'maria@email.com'),
    ('Carlos', 'carlos@email.com');
```

## Inserir NULL

```sql
INSERT INTO usuarios
    (nome, telefone)
VALUES
    ('João', NULL);
```

## Utilizar DEFAULT

```sql
INSERT INTO usuarios
    (nome, ativo)
VALUES
    ('João', DEFAULT);
```

## INSERT sem coluna automática

```sql
INSERT INTO usuarios
    (nome)
VALUES
    ('João');
```

## INSERT ... SELECT

```sql
INSERT INTO usuarios_backup
    (id, nome)
SELECT
    id,
    nome
FROM usuarios;
```

## PostgreSQL — retornar dados inseridos

```sql
INSERT INTO usuarios
    (nome)
VALUES
    ('João')
RETURNING id, nome;
```

## PostgreSQL — tratar conflito

```sql
INSERT INTO usuarios
    (email, nome)
VALUES
    ('joao@email.com', 'João')
ON CONFLICT (email)
DO NOTHING;
```

---

# 🎯 O que você precisa dominar

Para considerar `INSERT` bem estudado:

-  Entender o que é `INSERT`
    
-  Entender DML
    
-  `INSERT INTO`
    
-  `VALUES`
    
-  Inserir uma linha
    
-  Inserir várias linhas
    
-  Especificar colunas
    
-  Trabalhar com `NULL`
    
-  Trabalhar com `DEFAULT`
    
-  Inserir datas
    
-  Inserir números
    
-  Inserir textos
    
-  Inserir booleanos
    
-  Entender IDs automáticos
    
-  `PRIMARY KEY`
    
-  `UNIQUE`
    
-  `NOT NULL`
    
-  `CHECK`
    
-  `FOREIGN KEY`
    
-  `INSERT ... SELECT`
    
-  Inserir em tabelas relacionadas
    
-  Transações com `INSERT`
    
-  `COMMIT`
    
-  `ROLLBACK`
    
-  PostgreSQL `RETURNING`
    
-  PostgreSQL `ON CONFLICT`
    
-  Conceito de UPSERT
    
-  Diferença entre `INSERT`, `UPDATE` e `CREATE TABLE`
    
-  Entender erros de constraints
    
-  Inserção em massa
    
-  Noções de performance em cargas grandes
    

---

# 🏆 REGRA DE OURO

> **INSERT = adicionar uma nova linha à tabela.**

Memorize:

```text
CREATE TABLE
↓
Cria a estrutura

INSERT
↓
Adiciona dados

SELECT
↓
Consulta dados

UPDATE
↓
Modifica dados

DELETE
↓
Remove dados
```

A estrutura principal:

```sql
INSERT INTO tabela
    (coluna1, coluna2, coluna3)
VALUES
    (valor1, valor2, valor3);
```

E para vários registros:

```sql
INSERT INTO tabela
    (coluna1, coluna2)
VALUES
    (valor1, valor2),
    (valor3, valor4),
    (valor5, valor6);
```

> 💡 **Dica de estudo:** pratique `INSERT` junto com `CREATE TABLE`, `SELECT` e `WHERE`. Crie uma tabela pequena, insira 10–20 registros e depois use `SELECT` para conferir o resultado. Depois tente propositalmente violar `PRIMARY KEY`, `UNIQUE`, `NOT NULL`, `CHECK` e `FOREIGN KEY` para entender os erros na prática.