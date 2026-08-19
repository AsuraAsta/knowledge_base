# 🔄 Loops — Repetindo Ações

> 🧠 **Loops** permitem repetir um bloco de código várias vezes sem precisar escrever o mesmo código novamente.

Imagine precisar imprimir:

```python
print("Olá")
```

1000 vezes.

Com um loop, conseguimos fazer isso com poucas linhas.

---

# 🔁 FOR

O `for` é normalmente utilizado quando sabemos **quantas vezes queremos repetir** ou quando queremos **percorrer uma sequência**, como uma lista.

---

## 🔢 Repetindo uma quantidade de vezes

```python
for i in range(5):
    print(f"Repetição {i}")
```

Resultado:

```text
Repetição 0
Repetição 1
Repetição 2
Repetição 3
Repetição 4
```

> ⚠️ `range(5)` começa em `0` e vai até `4`. O valor final não é incluído.

---

# 🔢 range()

Podemos definir início, fim e passo.

### `range(início, fim)`

```python
for i in range(1, 6):
    print(i)
```

Resultado:

```text
1
2
3
4
5
```

---

### `range(início, fim, passo)`

```python
for i in range(0, 11, 2):
    print(i)
```

Resultado:

```text
0
2
4
6
8
10
```

---

# 📋 Percorrendo uma lista

O `for` é muito utilizado para percorrer listas.

```python
frutos = ["maçã", "banana", "laranja", "uva"]

for fruto in frutos:
    print(fruto)
```

Resultado:

```text
maçã
banana
laranja
uva
```

---

# 🔢 Percorrendo com índice

Podemos utilizar `enumerate()`:

```python
frutos = ["maçã", "banana", "laranja", "uva"]

for i, fruto in enumerate(frutos):
    print(f"{i + 1}. {fruto}")
```

Resultado:

```text
1. maçã
2. banana
3. laranja
4. uva
```

---

# 🔄 WHILE

O `while` é utilizado quando queremos repetir enquanto uma **condição for verdadeira**.

```python
contador = 0

while contador < 5:
    print(f"Contador: {contador}")
    contador += 1
```

Resultado:

```text
Contador: 0
Contador: 1
Contador: 2
Contador: 3
Contador: 4
```

---

# ⚠️ Cuidado com loop infinito

No `while`, precisamos garantir que a condição eventualmente se torne falsa.

Exemplo perigoso:

```python
contador = 0

while contador < 5:
    print(contador)
```

Nesse caso, `contador` nunca muda.

Resultado:

```text
∞
```

O loop nunca termina.

O correto:

```python
contador = 0

while contador < 5:
    print(contador)
    contador += 1
```

---

# 🧪 Exemplo — validação de entrada

Um uso comum de `while` é continuar perguntando até o usuário fornecer um valor válido.

```python
while True:
    numero = int(input("Digite um número positivo: "))

    if numero > 0:
        print(f"Valor válido: {numero}")
        break

    print("Valor inválido. Tente novamente.")
```

Aqui:

```text
while True
↓
repete continuamente

if numero > 0
↓
verifica se está correto

break
↓
sai do loop
```

---

# ⛔ BREAK

`break` interrompe o loop imediatamente.

```python
numeros = [3, 7, 2, 9, 1, 5]

for numero in numeros:
    if numero == 9:
        print("Encontrei o 9!")
        break

    print(numero)
```

Resultado:

```text
3
7
2
Encontrei o 9!
```

Quando encontra `9`, o loop termina.

---

# ➡️ CONTINUE

`continue` não encerra o loop.

Ele apenas **pula a iteração atual** e vai para a próxima.

```python
for i in range(10):
    if i % 2 == 0:
        continue

    print(i)
```

Resultado:

```text
1
3
5
7
9
```

A lógica:

```text
0 → par → pula
1 → ímpar → mostra
2 → par → pula
3 → ímpar → mostra
...
```

---

# 🔁 Loops aninhados

Podemos colocar um loop dentro de outro.

Exemplo:

```python
for i in range(1, 6):
    for j in range(1, 11):
        print(f"{i} x {j} = {i * j}")

    print("---")
```

Aqui temos:

```text
FOR externo
    ↓
    FOR interno
```

O loop interno é executado para cada repetição do loop externo.

---

# ⚠️ Cuidado com loops aninhados

Loops aninhados podem aumentar bastante a quantidade de operações.

Exemplo:

```text
100 repetições
   ×
100 repetições
   =
10.000 operações
```

Quanto maior o número de repetições, maior pode ser o custo da operação.

---

# 🆚 FOR x WHILE

|Situação|Melhor opção|
|---|---|
|Sabe quantas vezes repetir|`for`|
|Percorrer uma lista|`for`|
|Percorrer uma string|`for`|
|Contar de 1 até N|`for` + `range()`|
|Não sabe quantas vezes repetir|`while`|
|Esperar uma condição acontecer|`while`|
|Validar entrada do usuário|`while`|
|Loop até determinada condição|`while`|

---

# 🧠 Regra simples

Pense:

```text
SEI quantas vezes?
      ↓
     FOR
```

Ou:

```text
NÃO SEI quantas vezes?
      ↓
     WHILE
```

---

# 🧪 Exemplo — Calculadora de média

Imagine que queremos receber 3 notas e calcular a média.

```python
soma = 0

for i in range(3):
    nota = float(input(f"Digite a nota {i + 1}: "))
    soma += nota

media = soma / 3

print(f"Média: {media:.2f}")
```

A lógica:

```text
soma = 0
   ↓
repete 3 vezes
   ↓
recebe uma nota
   ↓
adiciona à soma
   ↓
calcula a média
   ↓
mostra o resultado
```

---

# 🎯 Quando usar loops?

Use loops quando precisar:

- ✅ Repetir uma ação
    
- ✅ Percorrer listas
    
- ✅ Processar vários registros
    
- ✅ Fazer contagens
    
- ✅ Repetir até uma condição ser satisfeita
    
- ✅ Validar entradas
    
- ✅ Processar dados automaticamente
    

---

# 🏆 REGRA DE OURO

```text
FOR
↓
"Repita para cada item / por uma quantidade determinada."

WHILE
↓
"Continue enquanto essa condição for verdadeira."

BREAK
↓
"Pare o loop agora."

CONTINUE
↓
"Pule esta repetição e continue."
```

Exemplo simples:

```python
for numero in range(1, 6):
    print(numero)
```

Leia:

> **"Para cada número de 1 até 5, execute o código."**

E:

```python
contador = 0

while contador < 5:
    print(contador)
    contador += 1
```

Leia:

> **"Enquanto o contador for menor que 5, continue repetindo."**

---

# 🔗 Próximo assunto

➡️ [[Funções — Organizando o Código]]