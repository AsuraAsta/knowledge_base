# 🗑️ DELETE

> 🧠 **DELETE** é utilizado para **remover registros existentes de uma tabela**.
> 
> Diferente de `TRUNCATE`, que remove todos os registros de uma tabela de uma vez, o `DELETE` permite escolher **quais linhas serão removidas utilizando `WHERE`**.
> 
> Ele pertence à categoria:
> 
> ```text
> DML — Data Manipulation Language
> ```

---

# 📌 O que é DELETE?

Exemplo:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

Esse comando remove o registro cujo:

```text
id = 10
```

A tabela continua existindo.

Antes:

```text
id | nome
---|-------
1  | João
2  | Maria
10 | Carlos
20 | Ana
```

Depois:

```text
id | nome
---|-------
1  | João
2  | Maria
20 | Ana
```

---

# 🧠 Conceito principal

Pense no `DELETE` assim:

```text
DELETE FROM
      ↓
Qual tabela?

WHERE
      ↓
Quais registros quero remover?
```

Estrutura:

```sql
DELETE FROM tabela
WHERE condição;
```

---

# 🚨 A regra mais importante do DELETE

> **DELETE sem WHERE pode remover todos os registros da tabela.**

Exemplo:

```sql
DELETE FROM usuarios;
```

Resultado:

```text
todos os registros
↓
❌
```

Mas:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

remove apenas o registro correspondente.

---

# 🛡️ Regra de segurança

Antes de executar:

```sql
DELETE
```

teste o mesmo filtro com:

```sql
SELECT
```

Exemplo:

```sql
SELECT *
FROM usuarios
WHERE id = 10;
```

Confira o que será removido.

Depois:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

---

# 🔢 Verificando quantos registros serão apagados

Antes de um `DELETE` que pode atingir várias linhas:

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

Você pode verificar:

```text
Quais registros?
Quantos registros?
```

Só então executar:

```sql
DELETE FROM usuarios
WHERE cidade = 'BH';
```

---

# 🧱 Sintaxe básica

```sql
DELETE FROM nome_da_tabela
WHERE condição;
```

Exemplo:

```sql
DELETE FROM produtos
WHERE id = 5;
```

---

# 🔑 DELETE por PRIMARY KEY

Uma das formas mais seguras para excluir um único registro:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

Se `id` for `PRIMARY KEY`, o valor deve identificar uma única linha.

---

# ⚠️ DELETE por uma coluna que não é única

Exemplo:

```sql
DELETE FROM usuarios
WHERE cidade = 'BH';
```

Isso pode excluir:

```text
1 registro
10 registros
100 registros
1000 registros
```

Tudo depende dos dados.

Por isso:

```sql
SELECT COUNT(*)
FROM usuarios
WHERE cidade = 'BH';
```

é uma excelente verificação antes da operação.

---

# 🧩 DELETE + operadores

O `DELETE` utiliza condições semelhantes às do `WHERE` em `SELECT`.

Podemos utilizar:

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
DELETE FROM produtos
WHERE preco < 10;
```

Remove produtos com preço inferior a `10`.

---

# 🔗 DELETE + AND

```sql
DELETE FROM usuarios
WHERE idade >= 18
  AND ativo = FALSE;
```

Remove usuários que:

```text
idade >= 18
E
ativo = FALSE
```

---

# 🔀 DELETE + OR

```sql
DELETE FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim';
```

Remove registros de:

```text
BH
OU
Betim
```

---

# 📋 DELETE + IN

Em vez de:

```sql
DELETE FROM usuarios
WHERE cidade = 'BH'
   OR cidade = 'Betim'
   OR cidade = 'Contagem';
```

podemos usar:

```sql
DELETE FROM usuarios
WHERE cidade IN ('BH', 'Betim', 'Contagem');
```

---

# 🚫 DELETE + NOT IN

```sql
DELETE FROM usuarios
WHERE cidade NOT IN ('BH', 'Betim');
```

Isso remove usuários que não estejam nessas cidades.

> ⚠️ `NULL` exige atenção com `NOT IN`. A lógica de três valores do SQL pode fazer com que registros com `NULL` não sejam tratados como você espera.

---

# 📏 DELETE + BETWEEN

```sql
DELETE FROM produtos
WHERE preco BETWEEN 0 AND 10;
```

Remove produtos dentro do intervalo informado.

Os limites normalmente são incluídos.

---

# 🔎 DELETE + LIKE

```sql
DELETE FROM usuarios
WHERE email LIKE '%@teste.com';
```

Pode remover registros cujo email corresponda ao padrão.

---

# ❓ DELETE + IS NULL

```sql
DELETE FROM usuarios
WHERE telefone IS NULL;
```

Remove usuários sem telefone informado.

---

# ❗ DELETE + IS NOT NULL

```sql
DELETE FROM usuarios
WHERE telefone IS NOT NULL;
```

Remove os registros que possuem telefone.

---

# 🧠 DELETE não remove a tabela

Essa diferença é fundamental.

```sql
DELETE FROM usuarios
WHERE id = 10;
```

remove:

```text
registro
```

Mas mantém:

```text
usuarios
├── id
├── nome
├── email
└── telefone
```

---

# 🆚 DELETE x TRUNCATE

Essa é uma das comparações mais importantes.

## DELETE

```sql
DELETE FROM usuarios;
```

Pode remover registros específicos:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

---

## TRUNCATE

```sql
TRUNCATE TABLE usuarios;
```

Remove todos os registros.

Não utiliza `WHERE`.

---

# 📊 Comparação

|Característica|`DELETE`|`TRUNCATE`|
|---|--:|--:|
|Remove registros|✅|✅|
|Pode usar `WHERE`|✅|❌|
|Pode remover parte dos registros|✅|❌|
|Mantém tabela|✅|✅|
|Mantém estrutura|✅|✅|
|Pode reiniciar identidade|Depende|Frequentemente sim, conforme SGBD|
|Útil para excluir linhas específicas|✅|❌|
|Útil para esvaziar tabela|✅|✅|

---

# 🆚 DELETE x DROP TABLE

## DELETE

```sql
DELETE FROM usuarios;
```

Resultado:

```text
Tabela → ✅
Dados → ❌
```

## DROP TABLE

```sql
DROP TABLE usuarios;
```

Resultado:

```text
Tabela → ❌
Dados → ❌
```

Memorize:

```text
DELETE
→ remove registros

TRUNCATE
→ esvazia a tabela

DROP
→ remove a tabela
```

---

# 🧠 DELETE x UPDATE

Também não confunda.

## UPDATE

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE id = 10;
```

Mantém o registro e altera seus dados.

## DELETE

```sql
DELETE FROM usuarios
WHERE id = 10;
```

Remove o registro.

```text
UPDATE
↓
MODIFICA

DELETE
↓
REMOVE
```

---

# 🧩 DELETE e FOREIGN KEY

Esse é um dos assuntos mais importantes.

Imagine:

```text
usuarios
│
├── id
└── nome
     │
     │
     ▼
pedidos
│
├── id
└── usuario_id → usuarios.id
```

Agora imagine:

```text
usuarios
id = 1
```

e:

```text
pedidos
usuario_id = 1
```

Se tentarmos:

```sql
DELETE FROM usuarios
WHERE id = 1;
```

o banco pode impedir a operação porque existem pedidos relacionados.

---

# 🔗 ON DELETE

Quando criamos uma `FOREIGN KEY`, podemos definir o comportamento quando o registro pai for removido.

Exemplo:

```sql
CREATE TABLE pedidos (
    id INT PRIMARY KEY,
    usuario_id INT,

    CONSTRAINT fk_pedidos_usuario
        FOREIGN KEY (usuario_id)
        REFERENCES usuarios(id)
        ON DELETE CASCADE
);
```

Agora:

```text
DELETE usuarios
        ↓
Pedidos relacionados
        ↓
também podem ser removidos
```

---

# 🚨 ON DELETE CASCADE

Muito importante.

Imagine:

```text
usuarios
   ↓
pedidos
```

Se existir:

```sql
ON DELETE CASCADE
```

ao executar:

```sql
DELETE FROM usuarios
WHERE id = 1;
```

os pedidos relacionados ao usuário `1` também poderão ser removidos automaticamente.

Visualmente:

```text
Usuário 1
    ↓
Pedidos do usuário 1
    ↓
❌
```

> 🚨 **Cuidado:** `CASCADE` pode resultar em uma exclusão muito maior do que parece à primeira vista.

---

# 🛡️ ON DELETE RESTRICT

Podemos definir que a remoção seja impedida enquanto existirem registros relacionados.

Exemplo:

```sql
FOREIGN KEY (usuario_id)
REFERENCES usuarios(id)
ON DELETE RESTRICT
```

Nesse caso:

```text
Existe pedido?
      ↓
     SIM
      ↓
Não deixa apagar usuário
```

---

# 🔄 ON DELETE SET NULL

Outra possibilidade:

```sql
FOREIGN KEY (usuario_id)
REFERENCES usuarios(id)
ON DELETE SET NULL
```

Ao excluir o usuário, o relacionamento pode ser definido como:

```text
usuario_id = NULL
```

Mas a coluna precisa permitir `NULL`.

---

# 🧠 Principais comportamentos

```text
CASCADE
↓
Apaga os dependentes

RESTRICT
↓
Impede a exclusão

SET NULL
↓
Mantém o registro dependente
↓
Coloca FK como NULL

NO ACTION
↓
Comportamento padrão/controle depende do SGBD
```

---

# 🔥 Exemplo completo de relacionamento

```sql
CREATE TABLE usuarios (
    id INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);
```

Depois:

```sql
CREATE TABLE pedidos (
    id INT PRIMARY KEY,
    usuario_id INT NOT NULL,

    CONSTRAINT fk_pedidos_usuario
        FOREIGN KEY (usuario_id)
        REFERENCES usuarios(id)
        ON DELETE CASCADE
);
```

Agora:

```sql
DELETE FROM usuarios
WHERE id = 1;
```

Pode causar:

```text
usuarios.id = 1
        ↓
DELETE
        ↓
pedidos.usuario_id = 1
        ↓
DELETE CASCADE
```

---

# 🧠 DELETE e transações

`DELETE` pode participar de uma transação.

Exemplo:

```sql
BEGIN;

DELETE FROM usuarios
WHERE id = 10;

COMMIT;
```

Se percebermos um problema:

```sql
ROLLBACK;
```

Exemplo:

```sql
BEGIN;

DELETE FROM usuarios
WHERE id = 10;

ROLLBACK;
```

A exclusão pode ser desfeita dentro da transação, de acordo com o comportamento transacional do SGBD.

---

# 🛡️ Estratégia segura com transação

Imagine que precisamos remover um usuário.

Primeiro:

```sql
BEGIN;
```

Depois:

```sql
SELECT *
FROM usuarios
WHERE id = 10;
```

Confirme:

```text
É o usuário correto?
```

Depois:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

Verifique:

```sql
SELECT *
FROM usuarios
WHERE id = 10;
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

# 🚨 DELETE em produção

`DELETE` pode ser extremamente destrutivo.

Imagine:

```sql
DELETE FROM clientes
WHERE cidade = 'BH';
```

Em uma base real, isso pode atingir milhares de registros.

Antes de executar:

```text
✅ Confirme servidor
✅ Confirme banco
✅ Confirme schema
✅ Confirme tabela
✅ Teste o WHERE
✅ Conte as linhas
✅ Verifique dependências
✅ Avalie backup/recuperação
```

---

# 🔢 Verificando o impacto

Antes:

```sql
SELECT COUNT(*)
FROM clientes
WHERE cidade = 'BH';
```

Depois:

```sql
SELECT *
FROM clientes
WHERE cidade = 'BH';
```

Se esperado:

```text
Quantidade correta?
Registros corretos?
```

Só então:

```sql
DELETE FROM clientes
WHERE cidade = 'BH';
```

---

# 🧠 DELETE com JOIN

A sintaxe para apagar dados relacionados varia bastante entre SGBDs.

Esse é um ponto onde você precisa saber qual banco está usando.

---

# 🐘 PostgreSQL — DELETE ... USING

No PostgreSQL podemos utilizar:

```sql
DELETE FROM pedidos p
USING usuarios u
WHERE p.usuario_id = u.id
  AND u.ativo = FALSE;
```

Isso remove pedidos relacionados a usuários inativos.

---

# 🐬 MySQL — DELETE com JOIN

Uma forma comum:

```sql
DELETE p
FROM pedidos p
INNER JOIN usuarios u
    ON p.usuario_id = u.id
WHERE u.ativo = FALSE;
```

---

# 🪟 SQL Server — DELETE com JOIN

Uma forma comum:

```sql
DELETE p
FROM pedidos p
INNER JOIN usuarios u
    ON p.usuario_id = u.id
WHERE u.ativo = 0;
```

> ⚠️ A sintaxe de `DELETE` envolvendo múltiplas tabelas varia entre SGBDs. Sempre valide no banco utilizado.

---

# 🧩 DELETE com subquery

Também podemos usar uma subconsulta.

Exemplo:

```sql
DELETE FROM pedidos
WHERE usuario_id IN (
    SELECT id
    FROM usuarios
    WHERE ativo = FALSE
);
```

Lógica:

```text
1. Descobre usuários inativos
        ↓
2. Pega seus IDs
        ↓
3. Remove os pedidos desses usuários
```

---

# ⚠️ Cuidado com subqueries

Antes de executar:

```sql
DELETE FROM pedidos
WHERE usuario_id IN (
    SELECT id
    FROM usuarios
    WHERE ativo = FALSE
);
```

teste primeiro:

```sql
SELECT *
FROM pedidos
WHERE usuario_id IN (
    SELECT id
    FROM usuarios
    WHERE ativo = FALSE
);
```

---

# 🔥 DELETE com EXISTS

Também podemos usar:

```sql
DELETE FROM pedidos p
WHERE EXISTS (
    SELECT 1
    FROM usuarios u
    WHERE u.id = p.usuario_id
      AND u.ativo = FALSE
);
```

Leia:

> "Remova pedidos para os quais existe um usuário correspondente que está inativo."

---

# 🧠 DELETE e NULL

Para remover registros sem telefone:

```sql
DELETE FROM usuarios
WHERE telefone IS NULL;
```

Não faça:

```sql
DELETE FROM usuarios
WHERE telefone = NULL;
```

O correto é:

```sql
IS NULL
```

---

# 🧩 DELETE e CASE

Diferente de `UPDATE`, `DELETE` normalmente não precisa de `CASE`, porque não estamos escolhendo novos valores; estamos escolhendo **quais linhas serão eliminadas**.

Se a regra for complexa, podemos construir uma condição com:

```text
CASE
AND
OR
EXISTS
IN
subqueries
```

conforme a necessidade.

---

# 🔥 Exemplo completo

Imagine:

```text
usuarios

id | nome   | ativo | cidade
---|--------|-------|--------
1  | João   | true  | BH
2  | Maria  | false | BH
3  | Carlos | false | Betim
4  | Ana    | true  | BH
```

Queremos:

> Remover usuários inativos de BH.

Primeiro:

```sql
SELECT *
FROM usuarios
WHERE ativo = FALSE
  AND cidade = 'BH';
```

Resultado:

```text
Maria
```

Agora:

```sql
DELETE FROM usuarios
WHERE ativo = FALSE
  AND cidade = 'BH';
```

Resultado:

```text
id | nome   | ativo | cidade
---|--------|-------|--------
1  | João   | true  | BH
3  | Carlos | false | Betim
4  | Ana    | true  | BH
```

---

# 🔥 Exemplo com IN

> Remover usuários de determinadas cidades:

```sql
DELETE FROM usuarios
WHERE cidade IN ('BH', 'Betim');
```

Antes:

```sql
SELECT *
FROM usuarios
WHERE cidade IN ('BH', 'Betim');
```

Depois:

```sql
DELETE FROM usuarios
WHERE cidade IN ('BH', 'Betim');
```

---

# 🔥 Exemplo com faixa

> Remover produtos abaixo de R$10.

```sql
DELETE FROM produtos
WHERE preco < 10;
```

---

# 🔥 Exemplo com data

> Remover registros antigos.

```sql
DELETE FROM logs
WHERE criado_em < '2025-01-01';
```

Para tabelas com grande volume de dados, exclusões por data são muito comuns em rotinas de limpeza.

---

# 📅 DELETE por intervalo de datas

```sql
DELETE FROM logs
WHERE criado_em >= '2025-01-01'
  AND criado_em < '2025-02-01';
```

Essa abordagem pode ser preferível a `BETWEEN` quando a coluna possui horário, pois evita problemas com o fim do dia.

---

# 🧠 DELETE e registros duplicados

Às vezes queremos eliminar duplicidades.

Por exemplo:

```text
email
----------------
a@email.com
a@email.com
b@email.com
```

Isso normalmente exige uma estratégia mais avançada, como:

```text
ROW_NUMBER()
CTE
subquery
```

Em PostgreSQL, por exemplo, podemos usar `ctid` em casos específicos, mas isso é uma técnica dependente do banco e deve ser utilizada com muito cuidado.

Não existe simplesmente:

```sql
DELETE DUPLICATES;
```

como comando SQL padrão.

---

# 🧩 DELETE + CTE

Alguns problemas complexos podem ser resolvidos com `CTE`.

Exemplo conceitual:

```sql
WITH registros AS (
    SELECT
        id,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY id
        ) AS numero
    FROM usuarios
)
DELETE FROM usuarios
WHERE id IN (
    SELECT id
    FROM registros
    WHERE numero > 1
);
```

A ideia:

```text
1. Agrupa duplicados
2. Numera registros
3. Mantém o primeiro
4. Remove os demais
```

A sintaxe exata e a estratégia ideal dependem do SGBD.

---

# 🧠 DELETE x Soft Delete

Em aplicações, nem sempre queremos apagar fisicamente o registro.

Uma alternativa é o **soft delete**.

Em vez de:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

podemos fazer:

```sql
UPDATE usuarios
SET deleted_at = CURRENT_TIMESTAMP
WHERE id = 10;
```

O registro continua armazenado.

A aplicação pode então considerar:

```text
deleted_at IS NULL
```

como "ativo".

---

# 🆚 DELETE físico x Soft Delete

### DELETE físico

```sql
DELETE FROM usuarios
WHERE id = 10;
```

Registro:

```text
❌ removido
```

### Soft delete

```sql
UPDATE usuarios
SET deleted_at = CURRENT_TIMESTAMP
WHERE id = 10;
```

Registro:

```text
✅ continua armazenado
```

Mas marcado como excluído.

---

# 🧠 Quando usar Soft Delete?

Pode ser útil quando existe necessidade de:

```text
auditoria
recuperação
histórico
rastreabilidade
regulamentação
```

Mas ele também aumenta a complexidade das consultas, porque a aplicação precisa lembrar de filtrar registros "excluídos".

---

# 🔥 DELETE físico x UPDATE ativo

Outra implementação comum:

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE id = 10;
```

Isso não exclui o registro.

É um tipo de desativação lógica.

Enquanto:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

remove fisicamente a linha.

---

# 🧠 DELETE e auditoria

Em sistemas importantes, apagar dados pode exigir:

```text
logs
auditoria
permissão
backup
aprovação
registro da operação
```

Isso depende das regras do sistema e do ambiente.

---

# 🚀 DELETE em grandes volumes

Imagine:

```sql
DELETE FROM logs
WHERE criado_em < '2024-01-01';
```

Se existirem milhões de linhas, uma única operação pode causar:

```text
locks
grande quantidade de logs
I/O elevado
transação muito grande
impacto no banco
```

Em alguns ambientes pode ser melhor apagar em lotes, por exemplo:

```text
lote 1
↓
confirma

lote 2
↓
confirma

lote 3
↓
confirma
```

A forma exata depende do SGBD e da necessidade de consistência.

---

# 🧹 DELETE em lotes — conceito

Em vez de tentar remover milhões de linhas de uma vez:

```text
1.000.000 registros
        ↓
100.000
        ↓
100.000
        ↓
100.000
...
```

Isso pode ajudar a controlar:

```text
tempo de transação
locks
logs
uso de recursos
```

Mas precisa ser implementado de forma segura.

---

# 🔍 DELETE e índices

Considere:

```sql
DELETE FROM usuarios
WHERE email = 'joao@email.com';
```

Se existir índice em:

```text
email
```

o banco pode localizar o registro mais rapidamente.

Mas o índice também precisa ser atualizado durante a exclusão.

Por isso, índice é uma ferramenta de busca, não uma solução automática para todo problema de performance.

---

# 🧠 EXPLAIN

Podemos analisar o plano de determinada consulta.

No PostgreSQL:

```sql
EXPLAIN
DELETE FROM usuarios
WHERE email = 'joao@email.com';
```

Em operações destrutivas, muitas vezes é prudente primeiro analisar o `SELECT` equivalente:

```sql
EXPLAIN
SELECT *
FROM usuarios
WHERE email = 'joao@email.com';
```

E conferir:

```sql
SELECT *
FROM usuarios
WHERE email = 'joao@email.com';
```

antes de executar o `DELETE`.

---

# 🚨 Erros comuns

## ❌ DELETE sem WHERE

```sql
DELETE FROM usuarios;
```

Pode remover todos os registros.

---

## ❌ WHERE errado

```sql
DELETE FROM usuarios
WHERE cidade = 'BH';
```

quando você queria apenas:

```text
id = 10
```

Pode apagar muito mais do que o esperado.

---

## ❌ Não verificar o resultado antes

Evite ir direto para:

```sql
DELETE
```

Prefira:

```sql
SELECT
```

primeiro.

---

## ❌ Confundir DELETE com DROP

```sql
DELETE FROM usuarios;
```

mantém a tabela.

```sql
DROP TABLE usuarios;
```

remove a tabela.

---

## ❌ Confundir DELETE com TRUNCATE

```sql
DELETE FROM usuarios
WHERE id = 10;
```

remove uma linha.

```sql
TRUNCATE TABLE usuarios;
```

esvazia a tabela.

---

## ❌ Não considerar Foreign Keys

Pode haver registros dependentes em outras tabelas.

Sempre verifique relacionamentos antes de excluir dados importantes.

---

# 🧠 Fluxo seguro

Uma sequência profissional para uma exclusão importante:

```text
1. Confirmar ambiente
        ↓
2. Confirmar banco/schema
        ↓
3. Confirmar tabela
        ↓
4. Escrever a condição
        ↓
5. Executar SELECT com a mesma condição
        ↓
6. Fazer COUNT(*)
        ↓
7. Verificar dependências
        ↓
8. Iniciar transação quando apropriado
        ↓
9. Executar DELETE
        ↓
10. Validar resultado
        ↓
11. COMMIT ou ROLLBACK
```

---

# 🔥 Exemplo desse fluxo

### 1. Identificar

```sql
SELECT *
FROM usuarios
WHERE id = 10;
```

### 2. Contar

```sql
SELECT COUNT(*)
FROM usuarios
WHERE id = 10;
```

Resultado esperado:

```text
1
```

### 3. Iniciar transação

```sql
BEGIN;
```

### 4. Excluir

```sql
DELETE FROM usuarios
WHERE id = 10;
```

### 5. Conferir

```sql
SELECT *
FROM usuarios
WHERE id = 10;
```

Resultado:

```text
0 registros
```

### 6. Confirmar

```sql
COMMIT;
```

Ou desfazer:

```sql
ROLLBACK;
```

---

# 📋 CHEAT SHEET

## Apagar um registro

```sql
DELETE FROM usuarios
WHERE id = 10;
```

## Apagar vários registros

```sql
DELETE FROM usuarios
WHERE cidade = 'BH';
```

## Usar IN

```sql
DELETE FROM usuarios
WHERE cidade IN ('BH', 'Betim');
```

## Usar BETWEEN

```sql
DELETE FROM produtos
WHERE preco BETWEEN 0 AND 10;
```

## Usar LIKE

```sql
DELETE FROM usuarios
WHERE email LIKE '%@teste.com';
```

## Remover NULL

```sql
DELETE FROM usuarios
WHERE telefone IS NULL;
```

## Todos os registros

```sql
DELETE FROM usuarios;
```

> 🚨 **Extremo cuidado:** sem `WHERE`, o comando pode remover todos os registros.

## Com subquery

```sql
DELETE FROM pedidos
WHERE usuario_id IN (
    SELECT id
    FROM usuarios
    WHERE ativo = FALSE
);
```

## Com EXISTS

```sql
DELETE FROM pedidos p
WHERE EXISTS (
    SELECT 1
    FROM usuarios u
    WHERE u.id = p.usuario_id
      AND u.ativo = FALSE
);
```

## Dentro de transação

```sql
BEGIN;

DELETE FROM usuarios
WHERE id = 10;

COMMIT;
```

ou:

```sql
BEGIN;

DELETE FROM usuarios
WHERE id = 10;

ROLLBACK;
```

---

# 🧭 MODELO MENTAL

Quando alguém disser:

> "Remova o usuário 10."

Pense:

```text
Preciso remover dados?
        ↓
       SIM
        ↓
      DELETE
        ↓
Qual tabela?
        ↓
usuarios
        ↓
Qual registro?
        ↓
id = 10
```

SQL:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

---

Para:

> "Remova usuários inativos de BH."

```sql
DELETE FROM usuarios
WHERE ativo = FALSE
  AND cidade = 'BH';
```

---

Para:

> "Remova produtos abaixo de R$50."

```sql
DELETE FROM produtos
WHERE preco < 50;
```

---

Para:

> "Remova logs anteriores a 2025."

```sql
DELETE FROM logs
WHERE criado_em < '2025-01-01';
```

---

# 🧠 DELETE x TRUNCATE x DROP

Memorize definitivamente:

```text
DELETE
↓
Remove registros
↓
Pode usar WHERE

TRUNCATE
↓
Remove TODOS os registros
↓
Não usa WHERE

DROP TABLE
↓
Remove a tabela inteira
↓
Estrutura deixa de existir
```

Tabela:

|Comando|Dados|Tabela|`WHERE`|
|---|--:|--:|--:|
|`DELETE`|❌|✅|✅|
|`TRUNCATE`|❌|✅|❌|
|`DROP TABLE`|❌|❌|❌|

---

# 🧠 DELETE x UPDATE

```text
UPDATE
↓
"Quero manter a linha, mas alterar os dados."

DELETE
↓
"Quero remover a linha."
```

Exemplo:

```sql
UPDATE usuarios
SET ativo = FALSE
WHERE id = 10;
```

vs.

```sql
DELETE FROM usuarios
WHERE id = 10;
```

---

# 🎯 O que você precisa dominar

Para considerar `DELETE` bem estudado:

-  Entender o que é `DELETE`
    
-  Entender DML
    
-  `DELETE FROM`
    
-  `WHERE`
    
-  Excluir um registro
    
-  Excluir vários registros
    
-  Excluir todos os registros
    
-  `AND`
    
-  `OR`
    
-  `IN`
    
-  `NOT IN`
    
-  `BETWEEN`
    
-  `LIKE`
    
-  `IS NULL`
    
-  `IS NOT NULL`
    
-  `DELETE` com subquery
    
-  `DELETE` com `EXISTS`
    
-  `DELETE` envolvendo JOIN
    
-  `FOREIGN KEY`
    
-  `ON DELETE CASCADE`
    
-  `ON DELETE RESTRICT`
    
-  `ON DELETE SET NULL`
    
-  Transações
    
-  `COMMIT`
    
-  `ROLLBACK`
    
-  Diferença entre `DELETE`, `TRUNCATE` e `DROP`
    
-  Diferença entre `DELETE` e soft delete
    
-  Verificar registros antes da exclusão
    
-  `COUNT(*)` antes de operações em massa
    
-  Locks e concorrência
    
-  Performance em grandes volumes
    
-  Índices
    
-  Noções de `EXPLAIN`
    
-  Analisar dependências antes de excluir
    
-  Segurança operacional em produção
    

---

# 🏆 REGRA DE OURO

> **DELETE = "Quais registros eu quero remover?"**

A estrutura principal:

```sql
DELETE FROM tabela
WHERE condição;
```

Memorize:

```text
DELETE FROM
↓
QUAL tabela?

WHERE
↓
QUAIS registros?
```

E principalmente:

```text
⚠️ DELETE sem WHERE
        ↓
Pode apagar TODOS os registros
```

### Padrão seguro

```sql
-- 1. Veja o que será excluído
SELECT *
FROM usuarios
WHERE id = 10;

-- 2. Confira quantos registros
SELECT COUNT(*)
FROM usuarios
WHERE id = 10;

-- 3. Exclua
DELETE FROM usuarios
WHERE id = 10;

-- 4. Confirme
SELECT *
FROM usuarios
WHERE id = 10;
```

> 💡 **Dica de estudo:** pratique `DELETE` depois de dominar `SELECT` e `WHERE`. Sempre monte primeiro o `SELECT` que identifica os registros e só depois transforme a consulta em `DELETE`. Essa prática é uma das melhores formas de evitar exclusões acidentais.