# 🔀 if / elif / else — Condicionais

# 🐍 Condicionais em Python

## O que são condicionais?

Condicionais permitem que o seu programa **tome decisões**.

Você diz para o Python:

> **"Se isso for verdade, faça isso. Senão, faça aquilo."**

Pense assim: é exatamente como na vida real:

> _"Se estiver chovendo, levo guarda-chuva. Senão, não levo."_

As estruturas condicionais são fundamentais para controlar o **fluxo de execução** de um programa.

---

# 📌 Sintaxe básica

A estrutura básica de uma condicional em Python utiliza `if`, `elif` e `else`:

```python
if condição:
    # código executado se a condição for VERDADEIRA

elif outra_condição:
    # código executado se a segunda condição for VERDADEIRA

else:
    # código executado se NENHUMA condição for verdadeira
```

### 🔎 Estrutura

- `if` → verifica a primeira condição.
    
- `elif` → verifica uma nova condição caso o `if` seja falso.
    
- `else` → executa quando nenhuma das condições anteriores for verdadeira.
    

> ⚠️ **Atenção:** Python utiliza **indentação** para definir os blocos de código.
> 
> O padrão recomendado é utilizar **4 espaços** para cada nível de indentação.

---

# 🧪 Exemplos práticos

## Exemplo 1 — `if` simples

O `if` pode ser utilizado sozinho quando queremos executar uma ação apenas se determinada condição for verdadeira.

```python
idade = 18

if idade >= 18:
    print("Você é maior de idade!")
```

### Como funciona?

O Python verifica:

```text
idade >= 18
```

Como `18 >= 18` é verdadeiro, o código dentro do `if` será executado.

**Saída:**

```text
Você é maior de idade!
```

---

## Exemplo 2 — `if` + `else`

Podemos utilizar `else` quando queremos definir uma ação alternativa caso a condição seja falsa.

```python
idade = 15

if idade >= 18:
    print("Pode entrar na festa!")
else:
    print("Entrada não permitida.")
```

### Como funciona?

O Python verifica:

```text
idade >= 18
```

Como `15 >= 18` é falso, o bloco do `if` não será executado.

Então o Python executa o bloco `else`.

**Saída:**

```text
Entrada não permitida.
```

---

## Exemplo 3 — `if` + `elif` + `else`

Quando precisamos verificar **mais de uma condição**, podemos utilizar `elif`.

```python
nota = 75

if nota >= 90:
    print("Aprovado com distinção!")

elif nota >= 60:
    print("Aprovado!")

else:
    print("Reprovado.")
```

### Como funciona?

O Python verifica as condições **de cima para baixo**.

Primeiro:

```text
nota >= 90
```

Como `75 >= 90` é falso, ele passa para:

```text
nota >= 60
```

Como `75 >= 60` é verdadeiro, o Python executa:

```python
print("Aprovado!")
```

Depois disso, as demais condições não são verificadas.

**Saída:**

```text
Aprovado!
```

> 💡 **Importante:** Assim que o Python encontra uma condição verdadeira em uma estrutura `if / elif / else`, ele executa aquele bloco e ignora os demais.

---

## Exemplo 4 — Condições compostas (`and` / `or`)

Também podemos combinar várias condições utilizando operadores lógicos.

```python
temperatura = 30
esta_chovendo = False

if temperatura > 25 and not esta_chovendo:
    print("Dia perfeito para a praia!")
else:
    print("Melhor ficar em casa.")
```

Nesse exemplo temos duas condições:

```python
temperatura > 25
```

e:

```python
not esta_chovendo
```

Elas estão conectadas pelo operador:

```python
and
```

Para que o `if` seja verdadeiro, **as duas condições precisam ser verdadeiras**.

### Resultado

```text
Dia perfeito para a praia!
```

---

# 🧠 Operadores lógicos

As condicionais podem utilizar operadores lógicos para combinar diferentes condições.

|Operador|Significado|
|---|---|
|`and`|E|
|`or`|OU|
|`not`|NÃO / negação|

### `and`

Todas as condições precisam ser verdadeiras.

```python
idade = 20
tem_ingresso = True

if idade >= 18 and tem_ingresso:
    print("Pode entrar!")
```

### `or`

Pelo menos uma das condições precisa ser verdadeira.

```python
tem_dinheiro = False
tem_cartao = True

if tem_dinheiro or tem_cartao:
    print("Pode realizar a compra!")
```

### `not`

Inverte o valor lógico de uma condição.

```python
esta_chovendo = False

if not esta_chovendo:
    print("Pode sair!")
```

---

# 🎯 Quando usar condicionais?

As estruturas condicionais são utilizadas quando o programa precisa **tomar decisões com base em determinadas condições**.

### Principais situações:

- ✅ Quando o programa precisa **reagir de forma diferente** dependendo de uma situação.
    
- ✅ Para **validar entradas do usuário**.
    
- ✅ Para verificar se um número é positivo, negativo ou zero.
    
- ✅ Para **classificar dados**.
    
- ✅ Para trabalhar com notas, idades e categorias.
    
- ✅ Para verificar permissões de acesso.
    
- ✅ Para controlar o **fluxo de execução** do programa.
    

---

# 📚 Resumo

|Estrutura|Função|
|---|---|
|`if`|Executa um bloco se a condição for verdadeira|
|`elif`|Verifica outra condição caso a anterior seja falsa|
|`else`|Executa caso nenhuma condição anterior seja verdadeira|
|`and`|Exige que todas as condições sejam verdadeiras|
|`or`|Exige que pelo menos uma condição seja verdadeira|
|`not`|Inverte o resultado lógico da condição|

### Estrutura completa

```python
if condição:
    # primeira possibilidade

elif outra_condição:
    # segunda possibilidade

else:
    # caso nenhuma condição seja verdadeira
```

> 💡 **Ideia principal:** Condicionais permitem que o programa **tome decisões** e execute diferentes códigos dependendo dos valores e situações encontrados durante a execução.