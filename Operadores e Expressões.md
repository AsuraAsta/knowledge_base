# ⚖️ Operadores e Expressões

> 🧠 **Operadores** são símbolos ou palavras utilizados para realizar operações sobre valores.
> 
> Eles permitem fazer **cálculos, comparações, decisões e atribuições**.

---

# 🔢 1. Operadores Aritméticos

São utilizados para realizar operações matemáticas.

```python
a = 10
b = 3

print(a + b)   # 13  → adição
print(a - b)   # 7   → subtração
print(a * b)   # 30  → multiplicação
print(a / b)   # 3.33 → divisão
print(a // b)  # 3   → divisão inteira
print(a % b)   # 1   → resto da divisão
print(a ** b)  # 1000 → potência
```

### 📋 Principais operadores

|Operador|Função|Exemplo|Resultado|
|---|---|---|---|
|`+`|Adição|`10 + 3`|`13`|
|`-`|Subtração|`10 - 3`|`7`|
|`*`|Multiplicação|`10 * 3`|`30`|
|`/`|Divisão|`10 / 3`|`3.33`|
|`//`|Divisão inteira|`10 // 3`|`3`|
|`%`|Resto da divisão|`10 % 3`|`1`|
|`**`|Potência|`10 ** 3`|`1000`|

> 💡 O operador `%` é muito útil para verificar se um número é **par ou ímpar**.

```python
numero = 10

if numero % 2 == 0:
    print("Par")
else:
    print("Ímpar")
```

---

# ⚖️ 2. Operadores de Comparação

São utilizados para **comparar valores**.

O resultado de uma comparação será:

```text
True
```

ou:

```text
False
```

Exemplo:

```python
x = 5
y = 10

print(x == y)   # False → igual
print(x != y)   # True  → diferente
print(x > y)    # False → maior
print(x < y)    # True  → menor
print(x >= y)   # False → maior ou igual
print(x <= y)   # True  → menor ou igual
```

### 📋 Principais operadores

|Operador|Significado|
|---|---|
|`==`|Igual|
|`!=`|Diferente|
|`>`|Maior que|
|`<`|Menor que|
|`>=`|Maior ou igual|
|`<=`|Menor ou igual|

---

# 🔀 Comparações em condicionais

Os operadores de comparação são muito usados em `if`.

```python
idade = 20

if idade >= 18:
    print("Maior de idade")
```

A comparação:

```python
idade >= 18
```

retorna:

```text
True
```

e a condição é executada.

---

# 🧠 3. Operadores Lógicos

São utilizados para **combinar ou inverter condições**.

Os principais são:

```text
and
or
not
```

---

## 🔗 AND

O `and` significa **E**.

Todas as condições precisam ser verdadeiras.

```python
idade = 20
tem_carteira = True

if idade >= 18 and tem_carteira:
    print("Pode dirigir!")
```

As duas condições precisam ser verdadeiras:

```text
idade >= 18 ✅
tem_carteira ✅

AND
↓

True
```

### Tabela verdade

|A|B|A AND B|
|---|---|---|
|`True`|`True`|`True`|
|`True`|`False`|`False`|
|`False`|`True`|`False`|
|`False`|`False`|`False`|

---

## 🔀 OR

O `or` significa **OU**.

Pelo menos uma condição precisa ser verdadeira.

```python
idade = 10

if idade < 5 or idade > 65:
    print("Meia entrada!")
```

### Tabela verdade

|A|B|A OR B|
|---|---|---|
|`True`|`True`|`True`|
|`True`|`False`|`True`|
|`False`|`True`|`True`|
|`False`|`False`|`False`|

---

## 🚫 NOT

O `not` **inverte** o resultado.

```python
esta_chovendo = False

if not esta_chovendo:
    print("Pode sair sem guarda-chuva")
```

Funciona assim:

```text
NOT True
↓
False

NOT False
↓
True
```

---

# ✏️ 4. Operadores de Atribuição

São utilizados para **atribuir ou atualizar valores**.

O principal é:

```python
=
```

Exemplo:

```python
pontos = 100
```

Podemos utilizar atalhos para atualizar a variável:

```python
pontos += 10
pontos -= 20
pontos *= 2
pontos //= 3
```

Esses atalhos equivalem a:

```python
pontos += 10
# pontos = pontos + 10

pontos -= 20
# pontos = pontos - 20

pontos *= 2
# pontos = pontos * 2

pontos //= 3
# pontos = pontos // 3
```

### 📋 Principais operadores

|Operador|Equivalente|
|---|---|
|`=`|Atribuição|
|`+=`|`x = x + valor`|
|`-=`|`x = x - valor`|
|`*=`|`x = x * valor`|
|`/=`|`x = x / valor`|
|`//=`|`x = x // valor`|
|`%=`|`x = x % valor`|
|`**=`|`x = x ** valor`|

---

# 🧠 Precedência dos operadores

Assim como na matemática, alguns operadores possuem **maior prioridade** que outros.

Exemplo:

```python
resultado = 2 + 3 * 4
```

Primeiro:

```text
3 * 4 = 12
```

Depois:

```text
2 + 12 = 14
```

Resultado:

```text
14
```

---

## 🔢 Usando parênteses

Podemos alterar a ordem:

```python
resultado = (2 + 3) * 4
```

Primeiro:

```text
2 + 3 = 5
```

Depois:

```text
5 * 4 = 20
```

Resultado:

```text
20
```

---

# 📋 Ordem de prioridade

De forma simplificada:

```text
1. ()
2. **
3. *, /, //, %
4. +, -
5. ==, !=, >, <, >=, <=
6. not
7. and
8. or
```

> 💡 **Na dúvida, use parênteses.** Além de evitar erros, eles deixam a intenção do código mais clara.

---

# 🧮 Expressões

Uma **expressão** é uma combinação de valores, variáveis e operadores que produz um resultado.

Exemplo:

```python
idade + 5
```

Ou:

```python
salario * 1.10
```

Ou:

```python
idade >= 18
```

Cada expressão produz algum resultado:

```text
10 + 5
↓
15
```

```text
idade >= 18
↓
True / False
```

---

# 🧪 Exemplo prático — Calculadora de IMC

O IMC é calculado utilizando:

```text
IMC = peso / altura²
```

Em Python:

```python
peso = 80
altura = 1.75

imc = peso / (altura ** 2)

print(f"IMC: {imc:.2f}")
```

O cálculo envolve:

```text
/
↓
divisão

**
↓
potência
```

---

# 🎯 Resumindo

```text
Aritméticos
↓
fazem cálculos

Comparação
↓
comparam valores

Lógicos
↓
combinam condições

Atribuição
↓
guardam ou atualizam valores
```

### 🧠 Memorize

```text
+  -  *  /  //  %  **
↓
Matemática

== != > < >= <=
↓
Comparação

and or not
↓
Lógica

= += -= *= /=
↓
Atribuição
```

> 🚀 **Os operadores são a base para construir expressões e condições. Quando você domina operadores, começa a conseguir transformar regras do mundo real em lógica que o computador consegue executar.**

---

# 🔗 Próximo assunto

➡️ [[Condicionais — Tomando Decisões]]