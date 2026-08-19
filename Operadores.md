# 🧮 Operadores em Python

Os operadores são símbolos utilizados para **realizar operações, comparações, atribuições e combinações de condições**.

Em Python, os principais grupos de operadores são:

- 🔢 Operadores aritméticos
    
- ⚖️ Operadores de comparação
    
- 🧠 Operadores lógicos
    
- 📝 Operadores de atribuição
    

---

# 🔢 Operadores Aritméticos

Os operadores aritméticos são utilizados para realizar **operações matemáticas**.

```python
a = 10
b = 3

print(a + b)   # 13       → adição
print(a - b)   # 7        → subtração
print(a * b)   # 30       → multiplicação
print(a / b)   # 3.33...  → divisão
print(a // b)  # 3        → divisão inteira
print(a % b)   # 1        → resto da divisão
print(a ** b)  # 1000     → potência
```

## 📚 Tabela de operadores

|Operador|Nome|Exemplo|Resultado|
|---|---|---|--:|
|`+`|Adição|`10 + 3`|`13`|
|`-`|Subtração|`10 - 3`|`7`|
|`*`|Multiplicação|`10 * 3`|`30`|
|`/`|Divisão|`10 / 3`|`3.333...`|
|`//`|Divisão inteira|`10 // 3`|`3`|
|`%`|Módulo / resto|`10 % 3`|`1`|
|`**`|Potência|`10 ** 3`|`1000`|

> 💡 A divisão `/` retorna um número do tipo `float`, mesmo quando o resultado é exato.
> 
> ```python
> print(10 / 2)
> ```
> 
> Resultado:
> 
> ```text
> 5.0
> ```

---

# ➗ Divisão inteira — `//`

O operador `//` realiza uma divisão e **descarta a parte decimal** do resultado.

```python
a = 10
b = 3

print(a // b)
```

### Resultado

```text
3
```

A divisão normal seria:

```python
print(a / b)
```

Resultado:

```text
3.3333333333333335
```

Já:

```python
print(a // b)
```

retorna:

```text
3
```

> 💡 O `//` é conhecido como **floor division** ou divisão inteira.

---

# 🔢 Resto da divisão — `%`

O operador `%` retorna o **resto de uma divisão**.

```python
print(10 % 3)
```

Resultado:

```text
1
```

Isso acontece porque:

```text
10 ÷ 3 = 3
```

E:

```text
3 × 3 = 9
```

Então:

```text
10 - 9 = 1
```

O resto é `1`.

---

## 🧠 Verificando se um número é par

O operador `%` é muito utilizado para verificar se um número é **par ou ímpar**.

Um número é par quando o resto da divisão por `2` é igual a `0`.

```python
numero = 10

print(numero % 2 == 0)
```

Resultado:

```text
True
```

Podemos utilizar isso com uma condicional:

```python
numero = 10

if numero % 2 == 0:
    print("O número é par!")
else:
    print("O número é ímpar!")
```

### Saída

```text
O número é par!
```

---

# ⚡ Potência — `**`

O operador `**` é utilizado para calcular potências.

```python
print(10 ** 3)
```

Resultado:

```text
1000
```

Isso significa:

```text
10³ = 10 × 10 × 10
```

Outros exemplos:

```python
print(2 ** 2)
print(2 ** 3)
print(2 ** 4)
```

Resultado:

```text
4
8
16
```

---

# ⚖️ Operadores de Comparação

Os operadores de comparação são utilizados para **comparar valores**.

O resultado de uma comparação sempre será um valor booleano:

```python
True
```

ou:

```python
False
```

Exemplo:

```python
x = 5
y = 10

print(x == y)
```

Resultado:

```text
False
```

---

# 📚 Tabela de comparação

|Operador|Nome|Exemplo|Resultado|
|---|---|---|---|
|`==`|Igual a|`5 == 10`|`False`|
|`!=`|Diferente de|`5 != 10`|`True`|
|`>`|Maior que|`5 > 10`|`False`|
|`<`|Menor que|`5 < 10`|`True`|
|`>=`|Maior ou igual|`5 >= 10`|`False`|
|`<=`|Menor ou igual|`5 <= 10`|`True`|

---

## `==` — Igualdade

Verifica se dois valores são iguais.

```python
x = 5
y = 5

print(x == y)
```

Resultado:

```text
True
```

> ⚠️ **Atenção:** `=` e `==` possuem funções diferentes.
> 
> `=` → atribuição
> 
> `==` → comparação

Exemplo:

```python
idade = 18
```

Aqui estamos atribuindo `18` à variável.

Já:

```python
idade == 18
```

estamos perguntando:

> "A idade é igual a 18?"

---

## `!=` — Diferente

Verifica se dois valores são diferentes.

```python
x = 5
y = 10

print(x != y)
```

Resultado:

```text
True
```

---

## `>` — Maior que

Verifica se o primeiro valor é maior que o segundo.

```python
print(10 > 5)
```

Resultado:

```text
True
```

---

## `<` — Menor que

Verifica se o primeiro valor é menor que o segundo.

```python
print(5 < 10)
```

Resultado:

```text
True
```

---

## `>=` — Maior ou igual

Verifica se um valor é maior ou igual a outro.

```python
idade = 18

print(idade >= 18)
```

Resultado:

```text
True
```

---

## `<=` — Menor ou igual

Verifica se um valor é menor ou igual a outro.

```python
idade = 15

print(idade <= 18)
```

Resultado:

```text
True
```

---

# 🧠 Operadores Lógicos

Os operadores lógicos são utilizados para **combinar condições**.

Os principais são:

```text
and
or
not
```

---

# `and` — E

O `and` exige que **todas as condições sejam verdadeiras**.

```python
idade = 20
tem_carteira = True

print(idade >= 18 and tem_carteira)
```

Resultado:

```text
True
```

As duas condições são verdadeiras:

```text
idade >= 18 → True
tem_carteira → True
```

Portanto:

```text
True and True → True
```

### Exemplo com uma condição falsa

```python
idade = 16
tem_carteira = True

print(idade >= 18 and tem_carteira)
```

Resultado:

```text
False
```

Porque:

```text
idade >= 18 → False
tem_carteira → True
```

Então:

```text
False and True → False
```

> 💡 Com `and`, **todas as condições precisam ser verdadeiras**.

---

# `or` — OU

O `or` retorna `True` quando **pelo menos uma condição é verdadeira**.

```python
idade = 20
tem_carteira = True

print(idade < 18 or tem_carteira)
```

Resultado:

```text
True
```

Porque:

```text
idade < 18 → False
tem_carteira → True
```

E:

```text
False or True → True
```

### Outro exemplo

```python
tem_dinheiro = False
tem_cartao = True

if tem_dinheiro or tem_cartao:
    print("Pode realizar a compra!")
```

### Saída

```text
Pode realizar a compra!
```

> 💡 Com `or`, basta **uma das condições ser verdadeira**.

---

# `not` — Negação

O `not` **inverte o resultado** de uma condição.

```python
tem_carteira = True

print(not tem_carteira)
```

Resultado:

```text
False
```

Isso acontece porque:

```text
True → False
False → True
```

Outro exemplo:

```python
esta_chovendo = False

print(not esta_chovendo)
```

Resultado:

```text
True
```

---

# 📊 Tabela verdade

## `and`

|A|B|`A and B`|
|---|---|---|
|`True`|`True`|`True`|
|`True`|`False`|`False`|
|`False`|`True`|`False`|
|`False`|`False`|`False`|

## `or`

|A|B|`A or B`|
|---|---|---|
|`True`|`True`|`True`|
|`True`|`False`|`True`|
|`False`|`True`|`True`|
|`False`|`False`|`False`|

## `not`

|A|`not A`|
|---|---|
|`True`|`False`|
|`False`|`True`|

---

# 📝 Operadores de Atribuição

Os operadores de atribuição são utilizados para **atribuir ou atualizar valores de variáveis**.

O operador básico é:

```python
=
```

Exemplo:

```python
pontos = 0
```

Podemos utilizar atalhos para realizar operações e atualizar uma variável.

---

# `+=`

Adiciona um valor à variável.

```python
pontos = 0

pontos += 10

print(pontos)
```

Resultado:

```text
10
```

É equivalente a:

```python
pontos = pontos + 10
```

---

# `-=`

Subtrai um valor da variável.

```python
pontos = 10

pontos -= 3

print(pontos)
```

Resultado:

```text
7
```

É equivalente a:

```python
pontos = pontos - 3
```

---

# `*=`

Multiplica o valor da variável.

```python
pontos = 7

pontos *= 2

print(pontos)
```

Resultado:

```text
14
```

É equivalente a:

```python
pontos = pontos * 2
```

---

# `/=`

Divide o valor da variável.

```python
pontos = 10

pontos /= 2

print(pontos)
```

Resultado:

```text
5.0
```

É equivalente a:

```python
pontos = pontos / 2
```

---

# `//=`

Realiza uma divisão inteira e atualiza a variável.

```python
pontos = 14

pontos //= 3

print(pontos)
```

Resultado:

```text
4
```

É equivalente a:

```python
pontos = pontos // 3
```

---

# 📚 Principais operadores de atribuição

|Operador|Exemplo|Equivalente|
|---|---|---|
|`=`|`x = 10`|`x = 10`|
|`+=`|`x += 5`|`x = x + 5`|
|`-=`|`x -= 5`|`x = x - 5`|
|`*=`|`x *= 5`|`x = x * 5`|
|`/=`|`x /= 5`|`x = x / 5`|
|`//=`|`x //= 5`|`x = x // 5`|
|`%=`|`x %= 5`|`x = x % 5`|
|`**=`|`x **= 5`|`x = x ** 5`|

---

# 🧪 Exemplo combinado

Podemos combinar diferentes tipos de operadores em um único programa.

```python
idade = 20
tem_carteira = True
dinheiro = 100

if idade >= 18 and tem_carteira:

    dinheiro -= 50

    print("Compra realizada!")
    print("Dinheiro restante:", dinheiro)

else:

    print("Não pode realizar a compra.")
```

### O que acontece?

Primeiro:

```python
idade >= 18
```

Resultado:

```text
True
```

Depois:

```python
tem_carteira
```

Resultado:

```text
True
```

Como utilizamos:

```python
and
```

as duas condições precisam ser verdadeiras.

Então:

```text
True and True → True
```

O código entra no `if`.

Depois:

```python
dinheiro -= 50
```

É equivalente a:

```python
dinheiro = dinheiro - 50
```

Resultado:

```text
50
```

### Saída

```text
Compra realizada!
Dinheiro restante: 50
```

---

# 🧠 Exemplo completo

Agora podemos combinar **variáveis, operadores aritméticos, comparação, operadores lógicos e condicionais**.

```python
idade = 25
salario = 3000
tem_experiencia = True

if idade >= 18 and salario >= 2500 and tem_experiencia:

    salario += 500

    print("Candidato aprovado!")
    print("Novo salário:", salario)

else:

    print("Candidato não aprovado.")
```

### Fluxo do programa

```text
idade >= 18
      ↓
    True
      ↓
salario >= 2500
      ↓
    True
      ↓
tem_experiencia
      ↓
    True
      ↓
True and True and True
      ↓
    True
      ↓
Executa o if
```

---

# 🎯 Quando usar cada operador?

|Categoria|Utilização|
|---|---|
|Aritméticos|Realizar cálculos|
|Comparação|Comparar valores|
|Lógicos|Combinar condições|
|Atribuição|Armazenar ou atualizar valores|

---

# 📚 Resumo geral

### 🔢 Aritméticos

```text
+    adição
-    subtração
*    multiplicação
/    divisão
//   divisão inteira
%    resto da divisão
**   potência
```

### ⚖️ Comparação

```text
==   igual
!=   diferente
>    maior
<    menor
>=   maior ou igual
<=   menor ou igual
```

### 🧠 Lógicos

```text
and   todas as condições precisam ser True
or    pelo menos uma condição precisa ser True
not   inverte o resultado
```

### 📝 Atribuição

```text
=     atribuição
+=    adiciona
-=    subtrai
*=    multiplica
/=    divide
//=   divisão inteira
%=    resto
**=   potência
```

---

# 💡 Ideia principal

> **Operadores são ferramentas utilizadas pelo Python para realizar cálculos, comparar valores, combinar condições e modificar variáveis.**

Uma forma simples de memorizar:

```text
Aritméticos
    ↓
"Quero fazer uma conta?"

Comparação
    ↓
"Quero comparar dois valores?"

Lógicos
    ↓
"Quero combinar condições?"

Atribuição
    ↓
"Quero armazenar ou atualizar um valor?"
```

> 🧠 **Os operadores são a base da lógica de programação. Eles aparecem constantemente em `if`, `for`, `while`, funções e praticamente todas as estruturas de um programa Python.**