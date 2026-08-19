# ✏️ UPDATE

> 🧠 **UPDATE** é utilizado para **modificar dados que já existem em uma tabela**.
> 
> Ele permite alterar o conteúdo de uma ou várias colunas de registros existentes.
> 
> Diferente de `INSERT`, que cria novos registros, o `UPDATE` **altera registros existentes**.
> 
> ```text
> INSERT → adiciona
> UPDATE → modifica
> DELETE → remove
> ```

---

# 📌 O que é UPDATE?

O `UPDATE` faz parte da categoria:

```text
DML — Data Manipulation Language
```

Sua função é modificar os valores armazenados nas linhas de uma tabela.

Exemplo:

```sql
UPDATE usuarios
SET nome = 'João Silva'
WHERE id = 1;
```

Antes:

```text
id | nome
---|------
1  | João
```

Depois:

```text
id | nome
---|------------
1  | João Silva
```

---

# 🧱 Sintaxe básica

```sql
UPDATE tabela
SET coluna = valor
WHERE condição;
```

Exemplo:

```sql
UPDATE usuarios
SET idade = 30
WHERE id = 1;
```

A estrutura mental é:

```text
UPDATE
↓
Qual tabela?

SET
↓
O que quero alterar?

WHERE
↓
Quais registros devem ser alterados?
```

---

# 🚨 A parte mais importante: WHERE

Uma das regras mais importantes de SQL:

> **Nunca execute um UPDATE sem entender exatamente quais linhas o WHERE irá atingir.**

Exemplo:

```sql
UPDATE usuarios
SET ativo = FALSE;
```

Essa instrução pode alterar:

```text
TODOS OS USUÁRIOS
```

Agora:

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE id = 10;
```

altera somente o usuário `10`.

---

# 🛡️ Regra de ouro do UPDATE

Antes de fazer:

```sql
UPDATE
```

faça primeiro:

```sql
SELECT
```

com o mesmo `WHERE`.

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH';
```

Confira os registros.

Somente depois:

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE cidade = 'BH';
```

Isso é uma das práticas mais importantes para evitar acidentes.

---

# 🧠 UPDATE altera dados, não estrutura

Compare:

```sql
ALTER TABLE usuarios
ADD COLUMN telefone VARCHAR(20);
```

Isso altera a **estrutura**.

Já:

```sql
UPDATE usuarios
SET telefone = '999999999'
WHERE id = 1;
```

altera o **conteúdo**.

```text
ALTER TABLE
↓
estrutura

UPDATE
↓
dados
```

---

# ✏️ Alterando uma coluna

Exemplo:

```sql
UPDATE usuarios
SET nome = 'João Silva'
WHERE id = 1;
```

Somente `nome` será alterado.

---

# ✏️ Alterando várias colunas

Podemos alterar várias colunas no mesmo comando:

```sql
UPDATE usuarios
SET
    nome = 'João Silva',
    email = 'joao.silva@email.com',
    idade = 30
WHERE id = 1;
```

Resultado:

```text
nome
→ João Silva

email
→ joao.silva@email.com

idade
→ 30
```

---

# 🧠 Uma instrução UPDATE pode alterar quantas colunas?

Quantas forem necessárias:

```sql
UPDATE usuarios
SET
    nome = 'João',
    idade = 25,
    cidade = 'BH',
    ativo = TRUE
WHERE id = 10;
```

---

# 🔢 UPDATE com números

```sql
UPDATE produtos
SET preco = 199.90
WHERE id = 10;
```

---

# 🔤 UPDATE com texto

```sql
UPDATE usuarios
SET nome = 'Maria Silva'
WHERE id = 5;
```

---

# ✅ UPDATE com BOOLEAN

```sql
UPDATE usuarios
SET ativo = TRUE
WHERE id = 10;
```

Ou:

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE id = 10;
```

---

# ❓ UPDATE colocando NULL

Se a coluna aceitar `NULL`:

```sql
UPDATE usuarios
SET telefone = NULL
WHERE id = 10;
```

Agora:

```text
telefone
↓
NULL
```

---

# 🎯 UPDATE com valor DEFAULT

Em alguns SGBDs podemos utilizar:

```sql
UPDATE usuarios
SET ativo = DEFAULT
WHERE id = 10;
```

Isso faz com que a coluna volte a utilizar seu valor padrão definido na tabela.

> ⚠️ O suporte exato depende do SGBD.

---

# 🔎 UPDATE com WHERE usando igualdade

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE id = 10;
```

---

# 🔎 UPDATE com operadores

Podemos utilizar os mesmos operadores do `WHERE`:

```text
=
<>
!=
>
<
>=
<=
```

Exemplo:

```sql
UPDATE produtos
SET categoria = 'Premium'
WHERE preco >= 1000;
```

Todos os produtos com preço maior ou igual a `1000` serão alterados.

---

# 🔗 UPDATE + AND

```sql
UPDATE usuarios
SET desconto = 20
WHERE idade >= 18
  AND ativo = TRUE;
```

Apenas registros que atendam às duas condições serão atualizados.

---

# 🔀 UPDATE + OR

```sql
UPDATE usuarios
SET desconto = 10
WHERE cidade = 'BH'
   OR cidade = 'Betim';
```

Registros de uma das duas cidades serão afetados.

---

# 📋 UPDATE + IN

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE cidade IN ('BH', 'Betim', 'Contagem');
```

Isso é equivalente, conceitualmente, a:

```sql
WHERE cidade = 'BH'
   OR cidade = 'Betim'
   OR cidade = 'Contagem'
```

---

# 📏 UPDATE + BETWEEN

```sql
UPDATE produtos
SET categoria = 'Intermediário'
WHERE preco BETWEEN 100 AND 500;
```

Os limites normalmente são incluídos.

---

# 🔎 UPDATE + LIKE

```sql
UPDATE usuarios
SET categoria = 'Cliente'
WHERE email LIKE '%@empresa.com';
```

Pode alterar usuários cujo email contenha esse padrão.

---

# ❓ UPDATE + IS NULL

```sql
UPDATE usuarios
SET telefone = 'Não informado'
WHERE telefone IS NULL;
```

Isso é muito útil para preencher dados que estão ausentes.

---

# ❗ UPDATE + IS NOT NULL

```sql
UPDATE usuarios
SET possui_telefone = TRUE
WHERE telefone IS NOT NULL;
```

---

# 🧮 UPDATE usando a própria coluna

Podemos calcular um novo valor a partir do valor atual.

Exemplo:

```sql
UPDATE produtos
SET preco = preco * 1.10;
```

Isso aumenta o preço em 10%.

Antes:

```text
100
200
300
```

Depois:

```text
110
220
330
```

---

# ⚠️ UPDATE usando a própria coluna sem WHERE

Cuidado:

```sql
UPDATE produtos
SET preco = preco * 1.10;
```

Isso altera **todos os produtos**.

Se essa não for a intenção:

```sql
UPDATE produtos
SET preco = preco * 1.10
WHERE categoria = 'Eletrônicos';
```

---

# 💰 Aplicando aumento específico

```sql
UPDATE produtos
SET preco = preco * 1.15
WHERE categoria = 'Eletrônicos';
```

Isso aumenta em 15% apenas os eletrônicos.

---

# 📉 Aplicando desconto

```sql
UPDATE produtos
SET preco = preco * 0.90
WHERE categoria = 'Promoção';
```

Isso aplica 10% de desconto.

---

# 🧠 UPDATE + CASE

Podemos aplicar regras diferentes dentro de um único `UPDATE`.

Exemplo:

```sql
UPDATE produtos
SET categoria = CASE
    WHEN preco >= 1000 THEN 'Premium'
    WHEN preco >= 500 THEN 'Intermediário'
    ELSE 'Econômico'
END;
```

Agora:

```text
preço >= 1000
→ Premium

500 até 999.99
→ Intermediário

abaixo de 500
→ Econômico
```

---

# 🔥 UPDATE + CASE + WHERE

Podemos combinar:

```sql
UPDATE produtos
SET categoria = CASE
    WHEN preco >= 1000 THEN 'Premium'
    WHEN preco >= 500 THEN 'Intermediário'
    ELSE 'Econômico'
END
WHERE ativo = TRUE;
```

Somente produtos ativos serão classificados.

---

# 🧩 UPDATE com expressão

Também podemos fazer cálculos:

```sql
UPDATE funcionarios
SET salario = salario + 500
WHERE departamento = 'TI';
```

Todos os funcionários de TI recebem aumento de `500`.

---

# 🔢 UPDATE percentual

```sql
UPDATE funcionarios
SET salario = salario * 1.10
WHERE departamento = 'TI';
```

Aumento de 10%.

---

# 🧠 UPDATE baseado em outra coluna

Exemplo:

```sql
UPDATE produtos
SET preco_venda = preco_custo * 1.30;
```

Aqui:

```text
preço de venda
=
preço de custo + 30%
```

---

# 🔗 UPDATE com outra tabela

Esse assunto é muito importante.

Suponha:

```text
usuarios
│
├── id
├── nome
└── cidade_id

cidades
│
├── id
└── nome
```

Dependendo do SGBD, podemos atualizar utilizando dados de outra tabela.

---

# 🐘 PostgreSQL — UPDATE ... FROM

No PostgreSQL:

```sql
UPDATE usuarios u
SET cidade_nome = c.nome
FROM cidades c
WHERE u.cidade_id = c.id;
```

Lógica:

```text
usuarios.cidade_id
        ↓
cidades.id
        ↓
pega cidades.nome
        ↓
atualiza usuarios.cidade_nome
```

---

# 🪟 SQL Server — UPDATE com JOIN

Exemplo:

```sql
UPDATE u
SET u.cidade_nome = c.nome
FROM usuarios u
INNER JOIN cidades c
    ON c.id = u.cidade_id;
```

---

# 🐬 MySQL — UPDATE com JOIN

Exemplo:

```sql
UPDATE usuarios u
JOIN cidades c
    ON c.id = u.cidade_id
SET u.cidade_nome = c.nome;
```

> ⚠️ A sintaxe de `UPDATE` envolvendo várias tabelas varia entre os SGBDs.

---

# 🧠 UPDATE usando subquery

Também podemos utilizar uma subconsulta.

Exemplo:

```sql
UPDATE produtos
SET preco = (
    SELECT AVG(preco)
    FROM produtos
)
WHERE categoria = 'Teste';
```

Aqui o preço dos registros selecionados será definido com base na média calculada.

---

# 🔗 UPDATE baseado em EXISTS

Podemos atualizar registros com base na existência de dados relacionados.

Exemplo:

```sql
UPDATE usuarios u
SET ativo = FALSE
WHERE NOT EXISTS (
    SELECT 1
    FROM pedidos p
    WHERE p.usuario_id = u.id
);
```

Isso pode desativar usuários que não possuem pedidos.

---

# 🧠 UPDATE e JOIN x Subquery

Existem várias formas de fazer a mesma lógica.

Por exemplo:

```text
UPDATE + JOIN
```

ou:

```text
UPDATE + subquery
```

A melhor escolha depende do:

```text
SGBD
legibilidade
performance
regra da aplicação
```

---

# 🛡️ UPDATE e PRIMARY KEY

Podemos utilizar a chave primária para atingir exatamente um registro:

```sql
UPDATE usuarios
SET nome = 'João Silva'
WHERE id = 1;
```

Essa é uma das formas mais seguras de fazer uma alteração pontual.

---

# 🚨 Por que PRIMARY KEY é tão importante aqui?

Imagine:

```sql
UPDATE usuarios
SET nome = 'João Silva'
WHERE id = 1;
```

Sabemos que:

```text
id = 1
```

deve identificar uma única linha se `id` for `PRIMARY KEY`.

Agora compare:

```sql
UPDATE usuarios
SET nome = 'João Silva'
WHERE cidade = 'BH';
```

Pode alterar:

```text
10
100
1000
```

registros.

---

# 🔢 Verificando quantas linhas serão alteradas

Antes de:

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE cidade = 'BH';
```

faça:

```sql
SELECT COUNT(*)
FROM usuarios
WHERE cidade = 'BH';
```

Depois:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH';
```

Assim você sabe o impacto da alteração.

---

# 🔥 Fluxo seguro para UPDATE

Use este processo:

```text
1. Escreva o WHERE
        ↓
2. Faça um SELECT usando o mesmo WHERE
        ↓
3. Confira as linhas
        ↓
4. Faça COUNT(*), se necessário
        ↓
5. Escreva o UPDATE
        ↓
6. Execute
        ↓
7. Confirme o resultado
```

Exemplo:

### 1. Teste

```sql
SELECT *
FROM usuarios
WHERE id = 10;
```

### 2. Atualize

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE id = 10;
```

### 3. Confirme

```sql
SELECT *
FROM usuarios
WHERE id = 10;
```

---

# 🔄 UPDATE + TRANSACTION

Em alterações importantes, podemos usar uma transação.

```sql
BEGIN;

UPDATE usuarios
SET ativo = FALSE
WHERE cidade = 'BH';

COMMIT;
```

Se percebermos que algo está errado antes de confirmar:

```sql
ROLLBACK;
```

Exemplo:

```sql
BEGIN;

UPDATE usuarios
SET ativo = FALSE
WHERE cidade = 'BH';

ROLLBACK;
```

A alteração pode ser desfeita dentro da transação, conforme o comportamento e configuração do SGBD.

---

# 🛡️ Por que usar transação?

Porque permite trabalhar com:

```text
BEGIN
 ↓
Alterações
 ↓
Validação
 ↓
COMMIT
```

ou:

```text
BEGIN
 ↓
Alterações
 ↓
Problema
 ↓
ROLLBACK
```

Isso é especialmente importante em operações que afetam muitos registros.

---

# 🔥 Exemplo seguro

Imagine que precisamos desativar usuários de uma cidade.

Primeiro:

```sql
BEGIN;
```

Depois:

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE cidade = 'BH';
```

Conferimos:

```sql
SELECT *
FROM usuarios
WHERE cidade = 'BH';
```

Se estiver correto:

```sql
COMMIT;
```

Se estiver errado:

```sql
ROLLBACK;
```

---

# 🧠 UPDATE e locks

Quando um `UPDATE` é executado, o banco precisa controlar concorrência e pode bloquear ou versionar linhas conforme o seu mecanismo de armazenamento.

Isso significa que consultas de atualização em grande volume podem causar:

```text
locks
esperas
contenção
impacto em outras consultas
```

Por isso, alterações grandes devem ser planejadas.

---

# 🚀 UPDATE em grandes volumes

Imagine:

```sql
UPDATE usuarios
SET ativo = FALSE;
```

em uma tabela com:

```text
50 milhões de registros
```

Isso pode gerar impacto significativo.

Em cenários reais, pode ser necessário:

```text
processar em lotes
usar índices adequados
avaliar locks
avaliar transação
acompanhar logs
monitorar performance
```

A estratégia depende do SGBD e do ambiente.

---

# 🔍 UPDATE e índices

Considere:

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE email = 'joao@email.com';
```

Se `email` possuir um índice apropriado, o banco pode localizar o registro com maior eficiência.

Mas lembre:

> Índice ajuda a encontrar registros, mas também possui custo de manutenção durante `UPDATE`.

Se você atualizar uma coluna indexada, o banco também precisa atualizar o índice.

---

# ⚠️ UPDATE em coluna indexada

Imagine:

```sql
CREATE INDEX idx_usuarios_email
ON usuarios(email);
```

Agora:

```sql
UPDATE usuarios
SET email = 'novo@email.com'
WHERE id = 1;
```

Além de alterar a tabela, o banco precisa manter o índice consistente.

---

# 🧩 UPDATE e constraints

O `UPDATE` precisa respeitar as regras da tabela.

Exemplos:

```text
PRIMARY KEY
UNIQUE
FOREIGN KEY
NOT NULL
CHECK
```

---

# 🔑 UPDATE violando PRIMARY KEY

Imagine:

```text
id = 1
id = 2
```

Se executarmos:

```sql
UPDATE usuarios
SET id = 2
WHERE id = 1;
```

poderemos receber erro porque o `id = 2` já existe.

---

# 🔒 UPDATE violando UNIQUE

Se:

```sql
email UNIQUE
```

temos:

```text
joao@email.com
maria@email.com
```

e fazemos:

```sql
UPDATE usuarios
SET email = 'maria@email.com'
WHERE id = 1;
```

o banco poderá rejeitar porque o valor já existe.

---

# ✅ UPDATE violando CHECK

Se:

```sql
idade INT CHECK (idade >= 18)
```

então:

```sql
UPDATE usuarios
SET idade = 15
WHERE id = 1;
```

será rejeitado.

---

# 🔗 UPDATE violando FOREIGN KEY

Imagine:

```text
usuarios
id = 1
id = 2
```

Se:

```text
pedidos.usuario_id → usuarios.id
```

e fizermos:

```sql
UPDATE pedidos
SET usuario_id = 999
WHERE id = 10;
```

se `usuarios.id = 999` não existir, a `FOREIGN KEY` pode impedir a alteração.

---

# 🧠 UPDATE e NULL

Podemos utilizar:

```sql
UPDATE usuarios
SET telefone = NULL
WHERE id = 1;
```

Mas:

```text
telefone
```

precisa permitir `NULL`.

---

# 🔄 UPDATE de NULL para valor

```sql
UPDATE usuarios
SET telefone = '999999999'
WHERE telefone IS NULL;
```

Isso preenche todos os telefones ausentes.

---

# 🧩 UPDATE com CASE para vários cenários

Imagine:

```text
salario
1000
3000
6000
```

Queremos:

```text
< 2000 → categoria A
2000-5000 → categoria B
> 5000 → categoria C
```

Podemos fazer:

```sql
UPDATE funcionarios
SET categoria = CASE
    WHEN salario < 2000 THEN 'A'
    WHEN salario <= 5000 THEN 'B'
    ELSE 'C'
END;
```

---

# 🔥 UPDATE baseado em faixa

```sql
UPDATE produtos
SET desconto = CASE
    WHEN preco >= 1000 THEN 20
    WHEN preco >= 500 THEN 10
    ELSE 5
END
WHERE ativo = TRUE;
```

Resultado:

```text
preço >= 1000 → 20%
preço >= 500  → 10%
restante      → 5%
```

---

# 🧠 UPDATE com várias colunas calculadas

```sql
UPDATE produtos
SET
    preco = preco * 1.10,
    preco_promocional = preco * 0.95
WHERE categoria = 'Eletrônicos';
```

> ⚠️ Em expressões que alteram múltiplas colunas, o comportamento de referência aos valores antigos/novos pode exigir atenção conforme o SGBD. Para operações complexas, valide com cuidado antes de executar.

---

# 🧪 Exemplo completo

Tabela:

```sql
CREATE TABLE produtos (
    id INT PRIMARY KEY,
    nome VARCHAR(100),
    preco DECIMAL(10,2),
    estoque INT,
    ativo BOOLEAN
);
```

Dados:

```text
id | nome      | preco  | estoque | ativo
---|-----------|--------|---------|------
1  | Teclado   | 150.00 | 10      | true
2  | Mouse     | 80.00  | 20      | true
3  | Monitor   | 900.00 | 5       | true
4  | Headset   | 250.00 | 0       | true
```

---

# 1️⃣ Alterar um produto

```sql
UPDATE produtos
SET preco = 170.00
WHERE id = 1;
```

---

# 2️⃣ Alterar estoque

```sql
UPDATE produtos
SET estoque = 15
WHERE id = 1;
```

---

# 3️⃣ Alterar duas colunas

```sql
UPDATE produtos
SET
    preco = 180.00,
    estoque = 20
WHERE id = 1;
```

---

# 4️⃣ Desativar produtos sem estoque

```sql
UPDATE produtos
SET ativo = FALSE
WHERE estoque = 0;
```

Resultado:

```text
Headset → FALSE
```

---

# 5️⃣ Aumentar preço

```sql
UPDATE produtos
SET preco = preco * 1.10
WHERE categoria = 'Eletrônicos';
```

---

# 6️⃣ Atualizar usando outra tabela

PostgreSQL:

```sql
UPDATE produtos p
SET categoria = c.nome
FROM categorias c
WHERE p.categoria_id = c.id;
```

---

# 🧠 UPDATE x INSERT x DELETE

Essa comparação precisa estar muito clara:

|Comando|Função|
|---|---|
|`INSERT`|Adiciona registros|
|`UPDATE`|Modifica registros|
|`DELETE`|Remove registros|

Exemplo:

```sql
INSERT INTO usuarios (nome)
VALUES ('João');
```

➡️ Cria.

```sql
UPDATE usuarios
SET nome = 'João Silva'
WHERE id = 1;
```

➡️ Modifica.

```sql
DELETE FROM usuarios
WHERE id = 1;
```

➡️ Remove.

---

# 🆚 UPDATE x ALTER TABLE

Também não confunda:

```sql
ALTER TABLE usuarios
ADD COLUMN telefone VARCHAR(20);
```

Modifica a estrutura.

Enquanto:

```sql
UPDATE usuarios
SET telefone = '999999999'
WHERE id = 1;
```

modifica os dados.

---

# 🧠 UPDATE x TRUNCATE

```sql
UPDATE usuarios
SET ativo = FALSE;
```

Pode alterar os valores dos registros.

Já:

```sql
TRUNCATE TABLE usuarios;
```

remove todos os registros.

---

# 🧠 UPDATE x DELETE

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE id = 1;
```

mantém o registro, apenas altera seus dados.

Já:

```sql
DELETE FROM usuarios
WHERE id = 1;
```

remove o registro.

---

# 📋 CHEAT SHEET

## Alterar um registro

```sql
UPDATE usuarios
SET nome = 'João Silva'
WHERE id = 1;
```

## Alterar várias colunas

```sql
UPDATE usuarios
SET
    nome = 'João Silva',
    idade = 30
WHERE id = 1;
```

## Alterar vários registros

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE cidade = 'BH';
```

## Aumentar preço

```sql
UPDATE produtos
SET preco = preco * 1.10
WHERE categoria = 'Eletrônicos';
```

## Preencher NULL

```sql
UPDATE usuarios
SET telefone = 'Não informado'
WHERE telefone IS NULL;
```

## Usar IN

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE cidade IN ('BH', 'Betim');
```

## Usar CASE

```sql
UPDATE produtos
SET categoria = CASE
    WHEN preco >= 1000 THEN 'Premium'
    ELSE 'Normal'
END;
```

## Atualizar usando outra tabela — PostgreSQL

```sql
UPDATE usuarios u
SET cidade_nome = c.nome
FROM cidades c
WHERE u.cidade_id = c.id;
```

## Atualizar com subquery

```sql
UPDATE produtos
SET preco = (
    SELECT AVG(preco)
    FROM produtos
)
WHERE categoria = 'Teste';
```

## Usar transação

```sql
BEGIN;

UPDATE usuarios
SET ativo = FALSE
WHERE cidade = 'BH';

COMMIT;
```

ou:

```sql
BEGIN;

UPDATE usuarios
SET ativo = FALSE
WHERE cidade = 'BH';

ROLLBACK;
```

---

# 🧭 MODELO MENTAL

Quando alguém disser:

> "Preciso alterar o email do usuário 10."

Pense:

```text
Alterar dados existentes?
        ↓
       SIM
        ↓
      UPDATE
        ↓
Tabela?
        ↓
usuarios
        ↓
O que mudar?
        ↓
email
        ↓
Qual registro?
        ↓
id = 10
```

SQL:

```sql
UPDATE usuarios
SET email = 'novo@email.com'
WHERE id = 10;
```

---

Outro exemplo:

> "Aumente em 10% o preço de todos os produtos eletrônicos."

Pense:

```text
Alterar?
↓
UPDATE

O quê?
↓
preco = preco * 1.10

Quais?
↓
categoria = 'Eletrônicos'
```

SQL:

```sql
UPDATE produtos
SET preco = preco * 1.10
WHERE categoria = 'Eletrônicos';
```

---

Outro:

> "Desative os usuários que não têm telefone."

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE telefone IS NULL;
```

---

# 🧠 REGRA DE SEGURANÇA

Antes de executar:

```sql
UPDATE tabela
SET ...
WHERE ...;
```

execute:

```sql
SELECT *
FROM tabela
WHERE ...;
```

Depois, se necessário:

```sql
SELECT COUNT(*)
FROM tabela
WHERE ...;
```

Confirme:

```text
Quais linhas serão afetadas?
Quantas linhas serão afetadas?
O WHERE está correto?
Estou no banco correto?
Estou no ambiente correto?
```

Somente então execute o `UPDATE`.

---

# 🎯 O que você precisa dominar

Para considerar `UPDATE` bem estudado:

-  Entender o que é `UPDATE`
    
-  Entender DML
    
-  `UPDATE`
    
-  `SET`
    
-  `WHERE`
    
-  Alterar uma coluna
    
-  Alterar várias colunas
    
-  Alterar vários registros
    
-  Operadores de comparação
    
-  `AND`
    
-  `OR`
    
-  `IN`
    
-  `BETWEEN`
    
-  `LIKE`
    
-  `IS NULL`
    
-  `IS NOT NULL`
    
-  Cálculos no `SET`
    
-  `CASE`
    
-  `DEFAULT`
    
-  `UPDATE` com JOIN
    
-  `UPDATE` com subquery
    
-  `UPDATE` com `EXISTS`
    
-  Atualização respeitando constraints
    
-  `PRIMARY KEY`
    
-  `UNIQUE`
    
-  `FOREIGN KEY`
    
-  `NOT NULL`
    
-  `CHECK`
    
-  Transações
    
-  `COMMIT`
    
-  `ROLLBACK`
    
-  Locks e concorrência
    
-  Performance
    
-  Índices
    
-  Verificação com `SELECT`
    
-  Diferença entre `UPDATE`, `INSERT` e `DELETE`
    
-  Diferença entre `UPDATE` e `ALTER TABLE`
    

---

# 🏆 REGRA DE OURO

> **UPDATE = "Quais dados existentes eu quero modificar?"**

A estrutura principal é:

```sql
UPDATE tabela
SET coluna = novo_valor
WHERE condição;
```

Memorize:

```text
UPDATE
↓
QUAL tabela?

SET
↓
O QUE mudar?

WHERE
↓
QUAIS registros?
```

E principalmente:

```text
⚠️ UPDATE sem WHERE
        ↓
Pode alterar TODOS os registros
```

### Padrão seguro

```sql
-- 1. Teste primeiro
SELECT *
FROM usuarios
WHERE id = 10;

-- 2. Atualize
UPDATE usuarios
SET nome = 'João Silva'
WHERE id = 10;

-- 3. Confira
SELECT *
FROM usuarios
WHERE id = 10;
```

> 💡 **Dica de estudo:** pratique `UPDATE` junto com `WHERE`. Crie uma tabela com uns 20 registros e faça alterações por `id`, por faixa de preço, por cidade, por `NULL`, por `IN` e por `BETWEEN`. Depois pratique `CASE` e atualizações envolvendo outra tabela. O ponto mais importante é aprender a prever **exatamente quais linhas serão alteradas antes de executar o comando**.