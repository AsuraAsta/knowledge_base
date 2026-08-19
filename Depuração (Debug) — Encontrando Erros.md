# 🐛 Depuração (Debug) — Encontrando Erros

> 🧠 **Depuração**, ou _debug_, é o processo de **encontrar e corrigir erros no código**.

Erros fazem parte da programação. O importante não é nunca errar, mas saber **identificar o problema e descobrir onde ele está**.

---

# 🐞 O que é um bug?

Um **bug** é um comportamento incorreto ou inesperado no programa.

Por exemplo:

```python
def somar(a, b):
    return a - b
```

A função deveria somar, mas está subtraindo.

O código pode executar normalmente, mas o resultado está errado.

Isso é um **erro de lógica**.

---

# 🚨 Os 3 principais tipos de erro

## 1. ❌ Erro de Sintaxe

Acontece quando o código foi escrito de uma forma que o Python não consegue interpretar.

Exemplo:

```python
# ❌ Errado
if idade > 18
    print("Adulto")
```

Faltou `:`.

Correto:

```python
# ✅ Correto
if idade > 18:
    print("Adulto")
```

O Python normalmente mostra:

```text
SyntaxError
```

---

# 2. ⚠️ Erro de Execução

O código está escrito corretamente, mas acontece algum problema **durante a execução**.

Exemplo:

```python
def dividir(a, b):
    return a / b

dividir(10, 0)
```

Resultado:

```text
ZeroDivisionError
```

Podemos tratar:

```python
def dividir(a, b):
    if b == 0:
        return "Erro: não é possível dividir por zero"

    return a / b
```

---

# 3. 🧠 Erro de Lógica

É quando o programa **executa normalmente**, mas produz o resultado errado.

Exemplo:

```python
def e_par(numero):
    return numero % 2 == 1
```

Teste:

```python
print(e_par(4))
```

Resultado:

```text
False
```

Mas `4` é par.

O erro está na lógica.

Correto:

```python
def e_par(numero):
    return numero % 2 == 0
```

Agora:

```python
print(e_par(4))
```

Resultado:

```text
True
```

> 💡 Esse tipo de erro pode ser mais difícil de encontrar porque o Python não necessariamente apresenta uma mensagem de erro.

---

# 🔎 Como fazer Debug?

Existem várias formas de encontrar problemas no código.

---

# 1. 🖨️ Print Debugging

Uma das técnicas mais simples é utilizar `print()` para descobrir o que está acontecendo.

```python
def calcular_desconto(preco, percentual):
    print(f"DEBUG: preco={preco}")
    print(f"DEBUG: percentual={percentual}")

    desconto = preco * percentual

    print(f"DEBUG: desconto={desconto}")

    preco_final = preco - desconto

    return preco_final
```

Ao executar:

```python
resultado = calcular_desconto(100, 20)
```

podemos perceber que:

```text
percentual = 20
```

quando provavelmente deveria ser:

```text
0.20
```

---

# 2. 📖 Leia a mensagem de erro

Quando o Python apresenta um erro, ele normalmente mostra informações importantes.

Exemplo:

```text
Traceback (most recent call last):
  File "app.py", line 8, in <module>
    resultado = soma("10", 5)
  File "app.py", line 2, in soma
    return a + b

TypeError: can only concatenate str (not "int") to str
```

Observe principalmente:

```text
Arquivo
↓
Linha
↓
Código executado
↓
Tipo do erro
↓
Mensagem
```

> 💡 A **última linha do traceback** geralmente contém o tipo do erro e a mensagem principal.

---

# 3. 🧪 Teste com valores simples

Quando uma função está apresentando problemas, tente primeiro os casos mais simples.

```python
def calcular_media(notas):
    return sum(notas) / len(notas)
```

Teste:

```python
print(calcular_media([10]))
```

Resultado esperado:

```text
10.0
```

Depois:

```python
print(calcular_media([8, 6]))
```

Resultado:

```text
7.0
```

E finalmente:

```python
print(calcular_media([]))
```

Aqui teremos um problema porque não é possível calcular uma média de uma lista vazia.

---

# 🧩 Testando casos diferentes

Ao testar uma função, pense em:

```text
✅ Caso normal
⚠️ Caso limite
❌ Caso inválido
```

Exemplo:

```python
calcular_media([10, 8, 6])  # normal
calcular_media([10])        # limite
calcular_media([])          # inválido
```

Isso ajuda a encontrar bugs mais rapidamente.

---

# 🛡️ try / except

Podemos capturar determinados erros para impedir que o programa simplesmente pare.

```python
def dividir(a, b):
    try:
        return a / b

    except ZeroDivisionError:
        print("Erro: divisão por zero!")
        return None

    except TypeError:
        print("Erro: os valores devem ser números!")
        return None
```

Testando:

```python
print(dividir(10, 2))
```

Resultado:

```text
5.0
```

```python
print(dividir(10, 0))
```

Resultado:

```text
Erro: divisão por zero!
```

---

# 🧠 try / except

A estrutura:

```python
try:
    # código que pode gerar erro

except TipoDoErro:
    # tratamento do erro
```

Funciona assim:

```text
try
 ↓
Executa o código
 ↓
Deu erro?
 ├── NÃO → continua
 └── SIM → except
```

---

# 🚨 Erros comuns em Python

|Erro|Significado|
|---|---|
|`NameError`|Variável ou nome não existe|
|`TypeError`|Tipo de dado incompatível|
|`IndexError`|Índice inexistente|
|`KeyError`|Chave inexistente|
|`ZeroDivisionError`|Divisão por zero|
|`ValueError`|Valor inválido|

---

# 🔍 Exemplos rápidos

### NameError

```python
print(nome)
```

Se `nome` nunca foi criada:

```text
NameError
```

---

### TypeError

```python
resultado = "2" + 2
```

Você está tentando combinar tipos incompatíveis.

```text
TypeError
```

---

### IndexError

```python
numeros = [1, 2, 3]

print(numeros[5])
```

A posição `5` não existe.

```text
IndexError
```

---

### KeyError

```python
usuario = {
    "nome": "João"
}

print(usuario["idade"])
```

A chave `idade` não existe.

```text
KeyError
```

---

### ZeroDivisionError

```python
resultado = 10 / 0
```

Resultado:

```text
ZeroDivisionError
```

---

### ValueError

```python
idade = int("abc")
```

O Python não consegue converter `"abc"` para inteiro.

```text
ValueError
```

---

# 🧠 Estratégia para encontrar um bug

Quando algo estiver errado, siga uma ordem:

```text
1. O programa está executando?
        ↓
2. Existe mensagem de erro?
        ↓
3. Qual arquivo e linha?
        ↓
4. Qual é o tipo do erro?
        ↓
5. Qual valor está sendo recebido?
        ↓
6. O resultado esperado é esse?
        ↓
7. Teste com valores menores
        ↓
8. Corrija
        ↓
9. Teste novamente
```

---

# 💡 Dicas importantes

### 🧪 Teste enquanto escreve

Não escreva:

```text
500 linhas
↓
executa tudo
↓
deu erro
```

É muito mais fácil testar:

```text
pequena parte
↓
testa
↓
continua
↓
testa novamente
```

---

### 🏷️ Use nomes claros

Prefira:

```python
calcular_media()
```

em vez de:

```python
cm()
```

Nomes claros ajudam a entender o código durante o debug.

---

### 🧩 Crie funções pequenas

Quanto menor e mais específica for uma função, mais fácil será descobrir onde está o problema.

Em vez de:

```python
def programa():
    # 200 linhas
```

prefira dividir:

```text
ler_dados()
↓
validar_dados()
↓
processar_dados()
↓
mostrar_resultado()
```

---

# 🏆 REGRA DE OURO

> **Debug não é tentar adivinhar o erro. É investigar o que o programa está realmente fazendo.**

Memorize:

```text
Erro de sintaxe
↓
Python não entende o código

Erro de execução
↓
Problema acontece durante a execução

Erro de lógica
↓
O código funciona, mas o resultado está errado
```

E:

```text
🔎 Leia o erro
🧪 Teste
🖨️ Use prints
🧠 Analise os valores
🔧 Corrija
✅ Teste novamente
```

> 💡 **Dica:** quando encontrar um erro, não tente corrigir tudo de uma vez. Descubra primeiro **qual é o problema**, depois altere o menor trecho possível e teste novamente.

---

# 🔗 Próximo assunto

➡️ [[Estruturas de Dados]]