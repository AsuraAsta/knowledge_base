# 🗑️ TRUNCATE TABLE

> 🧠 **TRUNCATE TABLE** é utilizado para **remover todos os registros de uma tabela de uma só vez**, mantendo a estrutura da tabela.
> 
> Ele faz parte da categoria **DDL — Data Definition Language** em muitos materiais didáticos, embora o tratamento exato possa variar entre SGBDs.

---

# 📌 O que é TRUNCATE?

Imagine esta tabela:

```text
usuarios
────────────────────────────
id | nome   | email
────────────────────────────
1  | João   | joao@email.com
2  | Maria  | maria@email.com
3  | Carlos | carlos@email.com
```

Ao executar:

```sql
TRUNCATE TABLE usuarios;
```

os registros são removidos:

```text
usuarios
────────────────────────────
id | nome   | email
────────────────────────────

```

Mas a tabela **continua existindo**.

A estrutura permanece:

```text
usuarios
│
├── id
├── nome
└── email
```

---

# 🧠 O que o TRUNCATE faz?

A ideia principal é:

```text
TRUNCATE TABLE
      ↓
Remove todos os registros
      ↓
Mantém a tabela
      ↓
Mantém colunas
      ↓
Mantém constraints/estrutura
```

Ele **não é usado para remover apenas algumas linhas**.

---

# 🧱 Sintaxe

```sql
TRUNCATE TABLE nome_da_tabela;
```

Exemplo:

```sql
TRUNCATE TABLE usuarios;
```

---

# ⚠️ TRUNCATE remove tudo

Esta é uma das regras mais importantes.

Você não faz:

```sql
TRUNCATE TABLE usuarios
WHERE id = 10;
```

Isso é inválido.

`TRUNCATE` atua sobre a tabela inteira.

Se você precisa remover apenas determinadas linhas, utilize `DELETE`.

Exemplo:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

---

# 🆚 TRUNCATE x DELETE

Essa é provavelmente a comparação mais importante para memorizar.

## DELETE

```sql
DELETE FROM usuarios;
```

Remove registros através de uma operação de exclusão de linhas.

Pode utilizar `WHERE`:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

---

## TRUNCATE

```sql
TRUNCATE TABLE usuarios;
```

Remove todos os registros da tabela.

Não usamos `WHERE`.

---

# 📊 Comparação

|Característica|`DELETE`|`TRUNCATE`|
|---|---|---|
|Remove dados|✅|✅|
|Remove todos os registros|✅|✅|
|Pode usar `WHERE`|✅|❌|
|Mantém a tabela|✅|✅|
|Mantém colunas|✅|✅|
|Remove estrutura|❌|❌|
|Pode resetar identidade|Depende|Frequentemente possível/automático conforme SGBD|
|Operação de remoção em massa|Menos específica|✅|
|Ideal para apagar tudo|Possível|✅|

> ⚠️ O comportamento de transações, identidade, triggers e chaves estrangeiras varia entre PostgreSQL, MySQL, SQL Server e outros SGBDs.

---

# 🆚 TRUNCATE x DROP TABLE

Outro ponto fundamental.

## TRUNCATE

```sql
TRUNCATE TABLE usuarios;
```

Resultado:

```text
Tabela continua
Dados são removidos
```

---

## DROP TABLE

```sql
DROP TABLE usuarios;
```

Resultado:

```text
Tabela é removida
Dados são removidos
Estrutura é removida
```

Visualmente:

```text
TRUNCATE

usuarios
   ↓
┌──────────────┐
│   TABELA     │
│              │
│   vazia      │
└──────────────┘
```

Enquanto:

```text
DROP TABLE

usuarios
   ↓
   ❌
```

---

# 🧠 Regra simples

Memorize:

```text
DELETE
↓
Apaga registros

TRUNCATE
↓
Esvazia a tabela

DROP
↓
Apaga a tabela
```

---

# 🔄 TRUNCATE NÃO REMOVE A ESTRUTURA

Depois de:

```sql
TRUNCATE TABLE usuarios;
```

a tabela continua podendo ser utilizada:

```sql
INSERT INTO usuarios (id, nome)
VALUES (1, 'João');
```

Ou seja:

```text
TRUNCATE
   ↓
Tabela vazia
   ↓
INSERT
   ↓
Tabela volta a ter dados
```

---

# 🧪 Exemplo completo

Antes:

```text
usuarios

id | nome
---|------
1  | João
2  | Maria
3  | Carlos
```

Executamos:

```sql
TRUNCATE TABLE usuarios;
```

Depois:

```text
usuarios

id | nome
---|------
```

Agora:

```sql
INSERT INTO usuarios (id, nome)
VALUES (1, 'Pedro');
```

Resultado:

```text
id | nome
---|------
1  | Pedro
```

A tabela continua funcionando normalmente.

---

# 🔢 TRUNCATE E AUTO INCREMENT

Aqui existe uma diferença importante entre SGBDs.

Suponha:

```text
id | nome
---|------
1  | João
2  | Maria
3  | Carlos
```

Depois:

```sql
TRUNCATE TABLE usuarios;
```

E então:

```sql
INSERT INTO usuarios (nome)
VALUES ('Pedro');
```

Dependendo do banco e de como a coluna foi configurada, o novo ID pode começar novamente em `1` ou continuar a sequência anterior.

---

# 🐘 PostgreSQL

No PostgreSQL, podemos controlar a sequência de identidade usando:

```sql
TRUNCATE TABLE usuarios RESTART IDENTITY;
```

Isso remove os registros e reinicia as sequências associadas à tabela.

Exemplo:

```sql
TRUNCATE TABLE usuarios
RESTART IDENTITY;
```

Depois:

```sql
INSERT INTO usuarios (nome)
VALUES ('Pedro');
```

A identidade poderá voltar ao início da sequência.

---

## 🔄 CONTINUE IDENTITY

Também existe:

```sql
TRUNCATE TABLE usuarios
CONTINUE IDENTITY;
```

Isso mantém as sequências existentes.

Resumo:

```text
RESTART IDENTITY
        ↓
Reinicia identidade

CONTINUE IDENTITY
        ↓
Mantém identidade
```

---

# 🔗 TRUNCATE E FOREIGN KEY

Esse assunto é muito importante.

Imagine:

```text
usuarios
   │
   │
   ▼
pedidos
```

onde:

```text
pedidos.usuario_id
        ↓
usuarios.id
```

Se existirem registros relacionados, dependendo do SGBD, o `TRUNCATE` pode ser bloqueado.

No PostgreSQL, por exemplo, podemos usar:

```sql
TRUNCATE TABLE usuarios CASCADE;
```

Isso permite propagar a operação para tabelas dependentes.

Exemplo:

```text
usuarios
    ↓
pedidos
    ↓
itens_pedido
```

Um `CASCADE` pode afetar toda essa cadeia de dependências.

> 🚨 **Cuidado extremo com `CASCADE`.** Ele pode limpar dados de várias tabelas relacionadas.

---

# 🐘 PostgreSQL — TRUNCATE

No PostgreSQL, podemos escrever:

```sql
TRUNCATE TABLE usuarios;
```

Ou:

```sql
TRUNCATE TABLE usuarios RESTART IDENTITY;
```

Ou:

```sql
TRUNCATE TABLE usuarios CASCADE;
```

E podemos combinar opções:

```sql
TRUNCATE TABLE usuarios
RESTART IDENTITY
CASCADE;
```

Significado:

```text
TRUNCATE
   +
RESTART IDENTITY
   +
CASCADE
```

Ou seja:

```text
Remove os dados
        +
Reinicia identidades
        +
Propaga para tabelas dependentes
```

---

# 🐘 PostgreSQL — múltiplas tabelas

Podemos utilizar:

```sql
TRUNCATE TABLE usuarios, pedidos;
```

Por exemplo:

```sql
TRUNCATE TABLE usuarios, pedidos
RESTART IDENTITY;
```

Isso pode ser muito útil em ambientes de desenvolvimento e testes.

---

# 🐬 MySQL

Exemplo:

```sql
TRUNCATE TABLE usuarios;
```

O MySQL trata `TRUNCATE TABLE` de forma diferente de `DELETE`, inclusive em relação ao `AUTO_INCREMENT`.

Em muitos cenários, o `AUTO_INCREMENT` é reiniciado.

Exemplo:

```sql
TRUNCATE TABLE usuarios;
```

Depois:

```sql
INSERT INTO usuarios (nome)
VALUES ('Pedro');
```

O próximo valor de `AUTO_INCREMENT` pode voltar ao início.

---

# 🪟 SQL Server

Exemplo:

```sql
TRUNCATE TABLE usuarios;
```

No SQL Server, o `TRUNCATE` também remove todos os registros e pode reiniciar a identidade da tabela.

Exemplo conceitual:

```text
Antes:

id
1
2
3

TRUNCATE

Depois do próximo INSERT:

id
1
```

Isso diferencia `TRUNCATE` de um simples `DELETE` em muitos cenários.

---

# 🧠 TRUNCATE e TRANSAÇÕES

Outro ponto importante:

O comportamento de `TRUNCATE` dentro de transações depende do SGBD.

No PostgreSQL, por exemplo:

```sql
BEGIN;

TRUNCATE TABLE usuarios;

ROLLBACK;
```

A operação pode ser revertida porque o PostgreSQL possui suporte transacional para `TRUNCATE`.

> ⚠️ Não generalize esse comportamento para todos os bancos. Sempre consulte o comportamento do SGBD utilizado.

---

# 🔄 TRUNCATE x ROLLBACK

No PostgreSQL:

```sql
BEGIN;

TRUNCATE TABLE usuarios;

ROLLBACK;
```

Depois do `ROLLBACK`, os dados podem voltar.

Visualmente:

```text
BEGIN
  ↓
TRUNCATE
  ↓
Tabela vazia
  ↓
ROLLBACK
  ↓
Dados restaurados
```

Isso é uma característica muito útil em ambientes de teste.

---

# ⚡ Por que TRUNCATE pode ser mais rápido?

`TRUNCATE` é projetado para remover **todos os dados de uma tabela**, em vez de processar cada linha individualmente como uma operação de `DELETE`.

Por isso, para limpar tabelas inteiras, normalmente é uma operação muito mais apropriada.

Pense:

```text
DELETE
↓
Processa remoção de linhas

TRUNCATE
↓
Esvazia a tabela de forma estruturalmente mais direta
```

> ⚠️ "Mais rápido" depende do SGBD, do tamanho da tabela, dos índices, triggers, constraints e ambiente.

---

# 🚨 TRUNCATE NÃO DEVE SER USADO COMO DELETE

Evite:

```sql
TRUNCATE TABLE usuarios;
```

quando a intenção é:

> "Quero excluir somente um usuário."

Nesse caso:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

A pergunta deve ser:

```text
Quero excluir...
      ↓
Uma parte dos registros?
      ↓
DELETE

Todos os registros?
      ↓
TRUNCATE
```

---

# 🧪 Cenário prático — ambiente de testes

Imagine que você tenha:

```text
usuarios
10.000 registros

pedidos
40.000 registros

produtos
2.000 registros
```

Você terminou seus testes e quer começar novamente com as tabelas vazias.

Em vez de executar milhares de `DELETE`, pode utilizar:

```sql
TRUNCATE TABLE usuarios;
TRUNCATE TABLE pedidos;
TRUNCATE TABLE produtos;
```

No PostgreSQL, por exemplo:

```sql
TRUNCATE TABLE usuarios, pedidos, produtos
RESTART IDENTITY;
```

Isso é muito comum em:

- ambientes de desenvolvimento;
    
- testes automatizados;
    
- bancos temporários;
    
- preparação de massa de testes.
    

---

# ⚠️ TRUNCATE EM PRODUÇÃO

Tenha muito cuidado.

Imagine:

```sql
TRUNCATE TABLE clientes;
```

em produção.

Resultado:

```text
TODOS OS CLIENTES
       ↓
      ❌
```

Mesmo quando existe mecanismo de rollback, isso não significa que devemos executar o comando de forma irresponsável.

Antes de executar:

```text
1. Confirme o ambiente
2. Confirme a tabela
3. Confirme a necessidade
4. Verifique dependências
5. Verifique backup/política de recuperação
6. Entenda o comportamento do SGBD
```

---

# 🔍 Como verificar antes de truncar?

Uma boa prática é consultar:

```sql
SELECT COUNT(*)
FROM usuarios;
```

Isso mostra quantos registros existem.

Depois:

```sql
SELECT *
FROM usuarios
LIMIT 10;
```

Assim você consegue confirmar que está olhando para a tabela correta.

---

# 🛡️ Cuidado com ambiente

Um erro muito comum:

```text
DESENVOLVIMENTO
      ↓
TRUNCATE
      ↓
OK
```

Mas o profissional estava conectado em:

```text
PRODUÇÃO
      ↓
TRUNCATE
      ↓
🚨 PROBLEMA
```

Antes de operações destrutivas, confirme sempre:

```text
Servidor
Banco
Schema
Tabela
Ambiente
```

---

# 🆚 TRUNCATE x DELETE x DROP

Guarde esta tabela:

|Comando|Registros|Estrutura|`WHERE`|
|---|--:|--:|--:|
|`DELETE`|Remove|Mantém|✅|
|`TRUNCATE`|Remove todos|Mantém|❌|
|`DROP TABLE`|Remove|❌|❌|

Exemplo:

```sql
DELETE FROM usuarios
WHERE id = 1;
```

➡️ Remove um registro.

```sql
TRUNCATE TABLE usuarios;
```

➡️ Remove todos os registros.

```sql
DROP TABLE usuarios;
```

➡️ Remove a tabela.

---

# 🧠 TRUNCATE x DELETE FROM tabela

Estas duas instruções parecem semelhantes:

```sql
DELETE FROM usuarios;
```

```sql
TRUNCATE TABLE usuarios;
```

Mas não devem ser consideradas equivalentes.

A intenção é diferente:

```text
DELETE
↓
Excluir registros

TRUNCATE
↓
Esvaziar a tabela
```

Além disso, aspectos como:

- logging;
    
- triggers;
    
- identidade;
    
- locks;
    
- transações;
    
- foreign keys;
    
- performance;
    

podem se comportar de maneira diferente.

---

# 🔥 Exemplo completo

Imagine:

```sql
CREATE TABLE usuarios (
    id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);
```

Inserindo:

```sql
INSERT INTO usuarios (nome)
VALUES
('João'),
('Maria'),
('Carlos');
```

Temos:

```text
id | nome
---|-------
1  | João
2  | Maria
3  | Carlos
```

Agora:

```sql
TRUNCATE TABLE usuarios
RESTART IDENTITY;
```

Resultado:

```text
usuarios

id | nome
---|-------
```

Depois:

```sql
INSERT INTO usuarios (nome)
VALUES ('Pedro');
```

Resultado:

```text
id | nome
---|-------
1  | Pedro
```

---

# 🧠 Fluxo mental

Quando alguém disser:

> "Preciso zerar essa tabela."

Pense:

```text
Preciso apagar TODOS os registros?
             ↓
            SIM
             ↓
        TRUNCATE
```

Se disser:

> "Preciso apagar alguns registros."

Pense:

```text
Preciso apagar PARTE dos registros?
             ↓
            SIM
             ↓
          DELETE
             ↓
          WHERE
```

Se disser:

> "Essa tabela não existe mais."

Pense:

```text
Preciso eliminar a estrutura?
             ↓
            SIM
             ↓
       DROP TABLE
```

---

# 📋 CHEAT SHEET

## Esvaziar uma tabela

```sql
TRUNCATE TABLE usuarios;
```

## PostgreSQL — reiniciar identidade

```sql
TRUNCATE TABLE usuarios
RESTART IDENTITY;
```

## PostgreSQL — propagar para dependências

```sql
TRUNCATE TABLE usuarios
CASCADE;
```

## PostgreSQL — ambas

```sql
TRUNCATE TABLE usuarios
RESTART IDENTITY
CASCADE;
```

## Múltiplas tabelas

```sql
TRUNCATE TABLE usuarios, pedidos, produtos;
```

---

# 🎯 Quando usar?

Use `TRUNCATE` principalmente quando:

```text
✅ Você precisa remover TODOS os registros
✅ A estrutura deve continuar existindo
✅ Você está limpando ambiente de teste
✅ Você está resetando massa de dados
✅ Você quer esvaziar rapidamente uma tabela
```

---

# 🚫 Quando NÃO usar?

Não use quando:

```text
❌ Precisa remover somente algumas linhas
❌ Precisa usar WHERE
❌ A tabela possui dependências que você não avaliou
❌ Você não confirmou o ambiente
❌ Existe risco de limpar dados importantes
```

Para excluir parte dos dados:

```sql
DELETE FROM usuarios
WHERE id = 10;
```

---

# 🧠 Perguntas rápidas

### TRUNCATE apaga a tabela?

❌ Não.

Ele remove os registros, mas mantém a tabela.

---

### TRUNCATE apaga as colunas?

❌ Não.

As colunas continuam existindo.

---

### TRUNCATE aceita WHERE?

❌ Não.

```sql
TRUNCATE TABLE usuarios
WHERE id = 1;
```

não é a forma correta.

---

### Quero apagar somente um usuário. Uso TRUNCATE?

❌ Não.

Use:

```sql
DELETE FROM usuarios
WHERE id = 1;
```

---

### Quero apagar todos os usuários, mas manter a tabela. Posso usar TRUNCATE?

✅ Sim.

```sql
TRUNCATE TABLE usuarios;
```

---

### TRUNCATE é igual a DROP?

❌ Não.

```text
TRUNCATE → limpa dados
DROP     → remove estrutura
```

---

### TRUNCATE é igual a DELETE?

❌ Não.

Embora ambos possam remover todos os registros, possuem diferenças importantes de comportamento e uso.

---

### TRUNCATE pertence a DDL ou DML?

Em muitos materiais didáticos, `TRUNCATE` é classificado como **DDL**, porque atua sobre a estrutura/estado da tabela de maneira diferente de uma exclusão convencional de linhas.

> ⚠️ A classificação pode variar conforme a documentação ou a forma como determinado curso apresenta SQL.

---

# 🎯 O que você precisa dominar

Para considerar `TRUNCATE` bem estudado:

-  Entender o que é `TRUNCATE TABLE`
    
-  Saber que ele remove todos os registros
    
-  Saber que a tabela continua existindo
    
-  Saber que não utiliza `WHERE`
    
-  Saber diferenciar `TRUNCATE` de `DELETE`
    
-  Saber diferenciar `TRUNCATE` de `DROP`
    
-  Entender o impacto sobre identidade/auto incremento
    
-  Entender `RESTART IDENTITY`
    
-  Entender `CASCADE`
    
-  Saber que comportamento varia entre SGBDs
    
-  Entender riscos com `FOREIGN KEY`
    
-  Saber verificar a tabela antes de executar
    
-  Saber diferenciar ambiente de teste e produção
    
-  Entender o comportamento transacional do SGBD utilizado
    

---

# 🏆 REGRA DE OURO

> **TRUNCATE = esvaziar a tabela sem destruir sua estrutura.**

Memorize:

```text
DELETE
↓
Apaga registros
↓
Pode usar WHERE

TRUNCATE
↓
Esvazia a tabela
↓
Não usa WHERE

DROP
↓
Apaga a tabela
↓
Estrutura deixa de existir
```

Ou, de forma ainda mais simples:

```text
🗑️ DELETE   → apagar registros
🧹 TRUNCATE → limpar a tabela
💣 DROP     → destruir a tabela
```