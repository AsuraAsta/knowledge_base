# 🔀 Condicionais — Tomando Decisões

> 🧠 **Condicionais** permitem que o programa **tome decisões** e execute diferentes blocos de código dependendo de uma situação.

Sem condicionais, o programa seguiria sempre o mesmo caminho.

Com elas:

```text
Condição
   ↓
Verdadeira → caminho A
   ↓
Falsa → caminho B
```

---

# 🔀 IF / ELIF / ELSE

A estrutura básica em Python é:

```python
if condição:
    # executado se a condição for True

elif outra_condição:
    # executado se a primeira for False
    # e esta for True

else:
    # executado se nenhuma condição for True
```

> ⚠️ **Python utiliza indentação** para definir o que pertence ao `if`, `elif` ou `else`.
> 
> O padrão mais utilizado é **4 espaços**.

---

# 1. ✅ IF — Uma decisão simples

Usamos `if` quando queremos executar algo **somente se uma condição for verdadeira**.

```python
temperatura = 35

if temperatura > 30:
    print("Está muito quente! Beba água.")
```

Como:

```text
35 > 30
↓
True
```

a mensagem será exibida.

---

# 2. 🔀 IF + ELSE — Dois caminhos

Quando existem duas possibilidades:

```python
saldo = 150
valor_compra = 200

if saldo >= valor_compra:
    print("Compra aprovada!")
else:
    print("Saldo insuficiente.")
```

Lógica:

```text
Saldo >= compra?
       ↓
     SIM → Compra aprovada
       ↓
     NÃO → Saldo insuficiente
```

---

# 3. 🔀 IF + ELIF + ELSE — Vários caminhos

Quando existem várias possibilidades, usamos `elif`.

```python
nota = 72

if nota >= 90:
    print("A — Excelente!")
elif nota >= 80:
    print("B — Ótimo!")
elif nota >= 70:
    print("C — Bom")
elif nota >= 60:
    print("D — Suficiente")
else:
    print("F — Reprovado")
```

O Python verifica as condições **de cima para baixo**.

Quando encontra uma condição verdadeira, executa aquele bloco e ignora os demais.

---

# 🧠 Ordem das condições

A ordem do `if` e dos `elif` é importante.

Exemplo:

```python
nota = 95

if nota >= 60:
    print("Aprovado")
elif nota >= 90:
    print("Excelente")
```

O resultado será:

```text
Aprovado
```

Porque:

```text
95 >= 60
↓
True
```

O Python para ali.

Por isso, em situações como essa, devemos colocar as condições mais específicas ou mais restritivas primeiro:

```python
if nota >= 90:
    print("Excelente")
elif nota >= 60:
    print("Aprovado")
else:
    print("Reprovado")
```

---

# 🔗 Condições compostas

Podemos combinar várias condições usando:

```text
and
or
not
```

---

## AND

As duas condições precisam ser verdadeiras.

```python
idade = 22
tem_ingresso = True

if idade >= 18 and tem_ingresso:
    print("Pode entrar no show!")
```

Lógica:

```text
idade >= 18 ✅
        AND
tem_ingresso ✅
        ↓
      True
```

---

## OR

Pelo menos uma condição precisa ser verdadeira.

```python
idade = 10

if idade < 12 or idade > 60:
    print("Desconto especial!")
```

---

## NOT

Inverte a condição.

```python
chovendo = False

if not chovendo:
    print("Dia perfeito para caminhar!")
```

---

# 🧩 Condicionais aninhadas

Podemos colocar um `if` dentro de outro `if`.

```python
usuario_logado = True
is_admin = False

if usuario_logado:
    print("Bem-vindo!")

    if is_admin:
        print("Área administrativa liberada.")
    else:
        print("Área administrativa restrita.")

else:
    print("Faça login para continuar.")
```

A lógica:

```text
Usuário está logado?
       ↓
     SIM
       ↓
É administrador?
   ↙       ↘
 SIM       NÃO
 ↓          ↓
Admin      Acesso
liberado   restrito
```

> 💡 Muitos níveis de `if` podem deixar o código difícil de entender. Quando isso acontecer, pode ser melhor dividir a lógica em funções.

---

# ⚡ Operador ternário

Para decisões muito simples, podemos escrever um `if` em uma única linha.

### Forma tradicional

```python
idade = 20

if idade >= 18:
    status = "adulto"
else:
    status = "menor"
```

### Forma curta

```python
status = "adulto" if idade >= 18 else "menor"

print(status)
```

Resultado:

```text
adulto
```

Estrutura:

```text
valor_se_verdadeiro
    if condição
    else
valor_se_falso
```

---

# 🧪 Exemplo completo — Sistema de login

```python
USUARIO_CORRETO = "admin"
SENHA_CORRETA = "python123"

usuario = input("Usuário: ")
senha = input("Senha: ")

if usuario == USUARIO_CORRETO and senha == SENHA_CORRETA:
    print("Login realizado com sucesso!")

elif usuario == USUARIO_CORRETO and senha != SENHA_CORRETA:
    print("Senha incorreta.")

else:
    print("Usuário não encontrado.")
```

A lógica:

```text
Usuário correto?
      ↓
Senha correta?
      ↓
SIM → Login realizado

Usuário correto?
      ↓
Senha errada?
      ↓
SIM → Senha incorreta

Caso contrário
      ↓
Usuário não encontrado
```

---

# 🧠 Condicionais e operadores

As condicionais utilizam bastante os operadores que estudamos anteriormente:

```python
if idade >= 18:
```

```python
if idade == 18:
```

```python
if idade != 18:
```

```python
if cidade == "BH":
```

E também:

```python
if idade >= 18 and ativo:
```

```python
if cidade == "BH" or cidade == "Betim":
```

---

# 🎯 Quando usar?

Use condicionais quando o programa precisar:

- ✅ Tomar decisões
    
- ✅ Reagir a situações diferentes
    
- ✅ Validar informações
    
- ✅ Classificar dados
    
- ✅ Controlar acesso
    
- ✅ Tratar casos especiais
    

Exemplos:

```text
Login
↓
Usuário correto?

Pagamento
↓
Saldo suficiente?

Nota
↓
Aluno aprovado?

Idade
↓
É maior de idade?

Estoque
↓
Existem produtos?
```

---

# 🏆 REGRA DE OURO

> **IF = "SE isso acontecer, faça isso."**

Memorize:

```text
if
↓
SE

elif
↓
SENÃO, SE

else
↓
SENÃO
```

Exemplo:

```python
if idade >= 18:
    print("Maior de idade")
else:
    print("Menor de idade")
```

Leia:

> **"Se a idade for maior ou igual a 18, mostre maior de idade. Caso contrário, mostre menor de idade."**

---

# 🔗 Próximo assunto

➡️ [[Loops — Repetindo Ações]]