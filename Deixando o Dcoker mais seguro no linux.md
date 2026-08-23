# 🔒 Servidor - Docker e UFW Trabalhando Juntos (Guia Detalhado)

> [!info] Para quem é este guia
> Este documento explica, do absoluto zero, três coisas: por que o Docker ignora o firewall (UFW), como corrigir isso, e como organizar as pastas dos serviços que serão instalados. Cada termo técnico é explicado na primeira vez que aparece.

---

## 🧠 Parte 1 — Entendendo o Problema (Antes de Mexer em Qualquer Coisa)

### O que é o `iptables`

Todo sistema Linux tem, dentro do kernel (o núcleo do sistema operacional), um sistema de filtragem de rede chamado **`iptables`**. Ele é quem decide, pacote por pacote, o que entra, o que sai e o que é bloqueado na rede do computador. Nenhum programa "vê" a rede diretamente — tudo passa pelo `iptables` primeiro.

### O que é o UFW

O UFW (`Uncomplicated Firewall`) **não é um firewall de verdade por si só** — ele é uma ferramenta que **facilita escrever regras para o `iptables`**, porque escrever regras de `iptables` na mão é complicado e cheio de sintaxe difícil. Quando você roda `sudo ufw allow 49022/tcp`, por trás dos panos o UFW traduz isso para uma regra de `iptables` de verdade.

### O que é uma "chain" (cadeia)

Dentro do `iptables`, as regras são organizadas em grupos chamados **chains** (cadeias). Cada chain é responsável por um tipo específico de tráfego. As duas que importam aqui:

- **`INPUT`**: tráfego que tem como destino final o próprio servidor (ex.: alguém tentando conectar via SSH na porta 49022).
- **`FORWARD`**: tráfego que o servidor está **repassando/roteando** para outro lugar (ex.: tráfego que entra no servidor mas o destino final é um container Docker rodando dentro dele).

> [!warning] O ponto central de tudo isso
> O UFW, por padrão, só escreve regras na chain `INPUT`. O Docker, quando você publica uma porta de um container, escreve regras **na chain `FORWARD`**, usando suas próprias sub-chains chamadas `DOCKER` e `DOCKER-USER`. Ou seja: **UFW e Docker mexem em partes diferentes do mesmo sistema, sem nunca se cruzarem**. Por isso, mesmo com o UFW ativo e "bloqueando tudo", uma porta publicada por um container fica acessível de fora normalmente — o UFW nunca chega a ver esse tráfego.

### Por que isso importa na prática

Se você, no futuro, subir um banco de dados em container e publicar a porta dele assim:

```yaml
ports:
  - "5432:5432"
```

Esse banco de dados fica **acessível pela internet inteira**, mesmo que o `sudo ufw status` mostre só a porta SSH liberada. O firewall que você configurou com tanto cuidado simplesmente não se aplica a essa porta.

---

## 🛠️ Parte 2 — Corrigindo: A Chain `DOCKER-USER`

O próprio Docker criou, de propósito, uma chain vazia chamada **`DOCKER-USER`** — ela é avaliada **antes** das regras automáticas que o Docker cria para os containers. É o único lugar onde você, como administrador, consegue interceptar esse tráfego antes que ele chegue no container.

### Passo 1 — Descobrir o nome da sua interface de rede

**Interface de rede** é o nome que o Linux dá para a "porta física" por onde o tráfego de internet entra no servidor (parecido com o nome de uma placa de rede).

```bash
ip a
```

Procure na saída por algo parecido com `2: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP>`. O nome depois do número (`eno1`, no caso deste servidor) é o que você vai usar no próximo passo. Se aparecer diferente, anote o nome certo antes de continuar.

### Passo 2 — Abrir o arquivo de regras extras do UFW

```bash
sudo nano /etc/ufw/after.rules
```

Isso abre, dentro do editor de texto `nano`, um arquivo que o UFW **já possui por padrão** — ele existe justamente para você adicionar regras extras sem mexer nos arquivos principais do UFW.

### Passo 3 — Encontrar o final do arquivo

Use as setas do teclado (ou `Ctrl + _` seguido de `Ctrl + V` no nano, ou simplesmente role com a seta para baixo) até chegar na **última linha do arquivo**. Ela deve ser exatamente a palavra:

```
COMMIT
```

Essa palavra `COMMIT` **precisa continuar sendo a última linha do arquivo** depois da sua edição — ela é o que diz ao sistema "aplique tudo que veio antes".

### Passo 4 — Adicionar as novas regras ANTES do `COMMIT`

Posicione o cursor **na linha imediatamente acima** de `COMMIT` e cole este bloco:

```ini
# --- Regra DOCKER-USER: restringe tráfego roteado para containers ---
*filter
:DOCKER-USER - [0:0]

-A DOCKER-USER -i eno1 ! -s 192.168.2.0/24 -j DROP
-A DOCKER-USER -j RETURN

COMMIT
```

> [!warning] Atenção ao duplicar a palavra COMMIT
> Se o arquivo já tinha um `COMMIT` no final e você colou o bloco acima (que também termina em `COMMIT`) sem apagar o antigo, vai sobrar dois `COMMIT` seguidos. Isso quebra o arquivo. Depois de colar, role o arquivo inteiro e confirme que existe **apenas um** `COMMIT`, no finalzinho de tudo.

**Traduzindo cada linha do bloco, uma por uma:**

| Linha | O que significa, em português simples |
| :--- | :--- |
| `*filter` | Avisa ao sistema: "as regras a seguir pertencem à tabela de filtragem" (é só uma formalidade de sintaxe do `iptables`, sempre necessária aqui) |
| `:DOCKER-USER - [0:0]` | Declara que a chain `DOCKER-USER` existe e começa zerada (o Docker também usa essa chain, então isso não cria nada nem apaga nada dele, só declara) |
| `-A DOCKER-USER -i eno1 ! -s 192.168.2.0/24 -j DROP` | "Adicione uma regra: qualquer tráfego chegando pela interface `eno1` (sua rede física) que **NÃO** (`!`) venha do bloco de endereços `192.168.2.0/24` (sua rede local/LAN) deve ser **derrubado** (`DROP`, ou seja, descartado sem resposta)" |
| `-A DOCKER-USER -j RETURN` | "Qualquer tráfego que sobreviveu à regra anterior (ou seja, veio da sua LAN) deve **voltar** (`RETURN`) para o fluxo normal do Docker, que vai decidir se aquele tráfego realmente deve chegar no container" |

Em outras palavras: **por padrão, nenhum container é acessível pela internet — só pela sua rede local**. Mesmo que você publique uma porta sem querer com `0.0.0.0`, essa regra funciona como uma segunda trava de segurança.

### Passo 5 — Salvar o arquivo

No `nano`:
1. Aperte `Ctrl + O` (a letra O, de "output", não o número zero) — isso significa "salvar"
2. Aperte `Enter` para confirmar o nome do arquivo
3. Aperte `Ctrl + X` para sair do editor

### Passo 6 — Aplicar a mudança

```bash
sudo ufw reload
```

Esse comando recarrega todas as regras do UFW, incluindo o arquivo que você acabou de editar, sem precisar desativar e reativar o firewall inteiro.

### Passo 7 — Confirmar que a regra existe de verdade

```bash
sudo iptables -L DOCKER-USER -n -v
```

Deve aparecer uma listagem mostrando a regra `DROP` que você criou. Se aparecer "chain vazia" ou erro, algo não foi salvo corretamente — volte ao Passo 4.

---

## 🌐 Parte 3 — Onde Publicar as Portas dos Serviços (Bind de Portas)

Quando você escreve a seção `ports:` de um `docker-compose.yml`, existem três formas de "abrir" uma porta, e cada uma tem um significado completamente diferente de quem consegue acessar.

| Forma de escrever | O que significa | Quem consegue acessar |
| :--- | :--- | :--- |
| `"5432:5432"` | Não especifica endereço — o Docker assume `0.0.0.0` (todos os endereços) | **Qualquer computador**, incluindo a internet inteira (mitigado pela regra da Parte 2, mas ainda assim não recomendado) |
| `"192.168.2.139:5432:5432"` | Publica só no IP da rede local do servidor | Só dispositivos **dentro da sua rede local (LAN)** |
| `"127.0.0.1:5432:5432"` | Publica só no "loopback" — o próprio servidor conversando consigo mesmo | **Só programas rodando dentro do próprio servidor** (nem a sua LAN alcança) |

> [!info] O que é "127.0.0.1"?
> É um endereço especial que **todo computador usa para se referir a si mesmo**. Quando um serviço só escuta em `127.0.0.1`, isso significa que somente processos rodando na própria máquina conseguem se conectar a ele — nem outro computador da mesma rede local consegue alcançar.

### Regra prática para decidir qual usar

- Um banco de dados que **só** outro container (ex.: uma aplicação web) precisa acessar → `127.0.0.1`, ou nem publicar porta nenhuma (containers na mesma rede Docker já se enxergam entre si sem precisar publicar porta para o host)
- Um serviço que você quer acessar de outros dispositivos da sua casa (ex.: um painel administrativo, o Samba) → IP da LAN (`192.168.2.139`)
- Um serviço que realmente precisa ser acessível pela internet (ex.: um site público) → `0.0.0.0`, mas idealmente atrás de um proxy reverso dedicado, não exposto diretamente

---

## 📁 Parte 4 — Estrutura de Pastas para os Serviços

Antes de instalar o primeiro serviço, vale organizar onde cada `docker-compose.yml` vai morar, para não virar bagunça conforme mais serviços forem adicionados.

```bash
mkdir -p ~/docker
```

Dentro dela, cada serviço ganha sua própria pasta:

```
/home/asta/docker/
├── postgres/
│   ├── docker-compose.yml
│   └── .env
├── samba/
│   ├── docker-compose.yml
│   └── .env
└── (futuros serviços aqui)
```

Comando para criar essa estrutura inicial (ajuste os nomes conforme os serviços que pretende instalar):

```bash
mkdir -p ~/docker/postgres ~/docker/samba
```

> [!info] Por que uma pasta por serviço, e não um `docker-compose.yml` gigante
> Manter cada serviço isolado em sua própria pasta facilita subir, parar ou remover um serviço específico sem afetar os outros (`cd ~/docker/postgres && docker compose down`, por exemplo), além de deixar claro onde cada configuração e cada senha (`.env`) está guardada.

> [!warning] Sobre o arquivo `.env`
> Senhas e dados sensíveis (como senha de banco de dados) nunca devem ficar escritos diretamente dentro do `docker-compose.yml`. Eles devem ficar em um arquivo `.env` separado, na mesma pasta, referenciado pelo `docker-compose.yml`. Isso facilita, no futuro, excluir esse arquivo específico de backups compartilhados ou de controle de versão (Git), sem precisar reescrever o resto da configuração.

---

## ✅ Status

> [!success] Ambiente Docker Preparado para Receber Serviços
> Chain `DOCKER-USER` configurada restringindo tráfego roteado a apenas a rede local, política de bind de portas definida por caso de uso, e estrutura de pastas criada para organizar os serviços que serão implantados.