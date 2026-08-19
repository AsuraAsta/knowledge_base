# 🔄 `while` — Laço de Repetição

## O que é o `while`?

O `while` é uma estrutura de repetição utilizada para **executar um bloco de código enquanto uma determinada condição for verdadeira**.

Pense assim:

> _"Enquanto a porta estiver aberta, continue entrando."_

O programa verifica a condição antes de cada repetição:

```text
Condição é verdadeira?
        ↓
      SIM → executa o código
        ↓
   verifica novamente
        ↓
      NÃO → encerra o laço
```

Diferente do `for`, que normalmente é utilizado quando sabemos a quantidade de repetições ou queremos percorrer uma sequência, o `while` é muito útil quando **não sabemos exatamente quantas vezes o código precisará ser executado**.

---

# 📌 Sintaxe básica

```python
while condição:
    # código executado enquanto a condição for verdadeira
```

### 🔎 Estrutura

- `while` → inicia o laço de repetição.
    
- `condição` → determina se o código continuará sendo executado.
    
- `:` → indica o início do bloco.
    
- **Indentação** → define quais comandos pertencem ao `while`.
    

> ⚠️ **Atenção:** Python utiliza **indentação** para definir os blocos de código. O padrão recomendado é utilizar **4 espaços**.

---

# 🧪 Exemplo 1 — Contador simples

Podemos utilizar o `while` para criar um contador.

```python
contador = 1

while contador <= 5:
    print(contador)
    contador += 1
```

### Saída

```text
1
2
3
4
5
```

### Como funciona?

Inicialmente:

```python
contador = 1
```

O Python verifica:

```python
contador <= 5
```

Enquanto essa condição for verdadeira, o código será executado.

A cada repetição:

```python
contador += 1
```

aumenta o valor do contador em `1`.

O processo acontece assim:

```text
contador = 1 → imprime 1
contador = 2 → imprime 2
contador = 3 → imprime 3
contador = 4 → imprime 4
contador = 5 → imprime 5
contador = 6 → condição falsa → encerra
```

---

# 🧪 Exemplo 2 — Contagem regressiva

O `while` também pode ser utilizado para fazer uma contagem regressiva.

```python
numero = 5

while numero > 0:
    print(numero)
    numero -= 1

print("Fim!")
```

### Saída

```text
5
4
3
2
1
Fim!
```

Nesse exemplo:

```python
numero -= 1
```

é equivalente a:

```python
numero = numero - 1
```

---

# 🧪 Exemplo 3 — Repetindo enquanto uma condição for verdadeira

```python
idade = 10

while idade < 18:
    print("Você ainda é menor de idade.")
    idade += 1

print("Agora você é maior de idade!")
```

O código será executado enquanto:

```python
idade < 18
```

for verdadeiro.

Quando `idade` chegar a `18`, a condição será falsa e o `while` será encerrado.

---

# 🧪 Exemplo 4 — `while` recebendo entrada do usuário

O `while` é muito utilizado quando precisamos continuar solicitando informações até que o usuário forneça um valor válido.

```python
senha = ""

while senha != "1234":
    senha = input("Digite a senha: ")

print("Acesso permitido!")
```

Nesse exemplo, o programa continuará solicitando a senha enquanto:

```python
senha != "1234"
```

for verdadeiro.

Quando o usuário digitar `1234`, a condição será falsa e o laço será encerrado.

---

# 🧪 Exemplo 5 — Menu interativo

O `while` é muito útil para criar menus que precisam continuar funcionando até que o usuário escolha uma opção para sair.

```python
opcao = 0

while opcao != 3:
    print("\n1 - Cadastrar")
    print("2 - Consultar")
    print("3 - Sair")

    opcao = int(input("Escolha uma opção: "))

print("Programa encerrado!")
```

O menu continuará aparecendo enquanto:

```python
opcao != 3
```

Quando o usuário escolher `3`, o programa encerra o `while`.

---

# ⚠️ Cuidado com o loop infinito

Um dos principais cuidados ao utilizar `while` é garantir que a condição eventualmente se torne falsa.

Observe:

```python
contador = 1

while contador <= 5:
    print(contador)
```

Esse código possui um problema.

A variável `contador` nunca é alterada.

Portanto:

```python
contador <= 5
```

sempre será verdadeiro.

O resultado será um **loop infinito**:

```text
1
1
1
1
1
1
1
...
```

### ❌ Problema

```python
contador = 1

while contador <= 5:
    print(contador)
```

### ✅ Correção

```python
contador = 1

while contador <= 5:
    print(contador)
    contador += 1
```

Agora a variável é atualizada e a condição eventualmente se torna falsa.

> 💡 **Regra importante:** Ao utilizar `while`, sempre verifique se existe alguma forma de a condição deixar de ser verdadeira.

---

# 🛑 `break`

O `break` permite **interromper o `while` imediatamente**, mesmo que a condição ainda seja verdadeira.

```python
contador = 1

while contador <= 10:
    print(contador)

    if contador == 5:
        break

    contador += 1
```

### Saída

```text
1
2
3
4
5
```

Quando `contador` chega a `5`, o `break` encerra o laço.

### Estrutura

```python
while condição:
    if outra_condição:
        break
```

---

# ⏭️ `continue`

O `continue` faz o Python **pular a repetição atual** e voltar para a verificação da condição.

```python
contador = 0

while contador < 5:
    contador += 1

    if contador == 3:
        continue

    print(contador)
```

### Saída

```text
1
2
4
5
```

Quando `contador` chega a `3`, o `continue` faz o Python pular o `print()` daquela repetição.

---

# 🧠 `while` + condição

Podemos combinar `while` com `if`, `elif` e `else`.

```python
numero = 1

while numero <= 10:

    if numero % 2 == 0:
        print(numero, "é par")
    else:
        print(numero, "é ímpar")

    numero += 1
```

### Saída

```text
1 é ímpar
2 é par
3 é ímpar
4 é par
5 é ímpar
6 é par
7 é ímpar
8 é par
9 é ímpar
10 é par
```

Nesse exemplo temos:

```text
while
  ↓
if / else
  ↓
atualização da variável
```

Isso permite criar estruturas de lógica mais complexas.

---

# 🔄 `while` vs `for`

Os dois são estruturas de repetição, mas normalmente são utilizados em situações diferentes.

|`for`|`while`|
|---|---|
|Percorre sequências|Repete enquanto uma condição for verdadeira|
|Muito utilizado com listas|Muito utilizado com condições|
|Pode usar `range()`|Depende de uma condição|
|Geralmente sabemos a quantidade de iterações|Nem sempre sabemos a quantidade de iterações|
|Ideal para percorrer dados|Ideal para aguardar uma condição|

### Exemplo com `for`

```python
for numero in range(5):
    print(numero)
```

Aqui sabemos que o código será executado **5 vezes**.

### Exemplo com `while`

```python
numero = 0

while numero < 5:
    print(numero)
    numero += 1
```

Aqui a repetição acontece **enquanto a condição for verdadeira**.

---

# 🎯 Quando usar o `while`?

Utilize o `while` principalmente:

- 🔹 Quando a repetição depende de uma **condição**.
    
- 🔹 Quando você **não sabe exatamente quantas vezes** o código será executado.
    
- 🔹 Para criar **menus interativos**.
    
- 🔹 Para validar entradas do usuário.
    
- 🔹 Para repetir uma ação até que determinado evento aconteça.
    
- 🔹 Para criar sistemas que precisam continuar funcionando até uma determinada condição.
    
- 🔹 Para controlar processos que dependem de uma mudança de estado.
    

---

# 📚 Resumo

|Elemento|Função|
|---|---|
|`while`|Executa o código enquanto a condição for verdadeira|
|`break`|Interrompe o laço imediatamente|
|`continue`|Pula a repetição atual|
|Condição|Determina quando o laço continua ou termina|
|Indentação|Define o bloco de código pertencente ao `while`|

### Estrutura básica

```python
while condição:
    # código executado enquanto a condição for verdadeira
```

### Estrutura com `break`

```python
while condição:

    if outra_condição:
        break
```

### Estrutura com `continue`

```python
while condição:

    if outra_condição:
        continue
```

---

# 💡 Ideia principal

> **O `while` repete um bloco de código enquanto uma determinada condição for verdadeira.**

A principal coisa que você precisa lembrar é:

```text
while → "ENQUANTO"
```

Exemplo:

```python
idade = 10

while idade < 18:
    print("Ainda é menor de idade.")
    idade += 1
```

Leia como:

> **"Enquanto a idade for menor que 18, execute esse código."**