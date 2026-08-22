# 🌐 Cabos e Portas de Rede — Fundamentos de Infraestrutura

> [!info] Escopo deste documento
> Consolidação teórica e prática sobre meios físicos de transmissão (cabeamento) e portas de rede, cobrindo camada física (Porta Física), camada de enlace (Cabeamento) e camada de transporte (Portas Lógicas TCP/UDP).

---

## 📌 Fase 1 — Cabeamento de Rede

### Conceito

O cabo de rede constitui o meio físico responsável pelo transporte do sinal (elétrico ou óptico) entre dois pontos da infraestrutura. A escolha inadequada do tipo de cabo compromete diretamente throughput, distância máxima suportada e imunidade a interferência eletromagnética.

### Par Trançado — Classificação por Blindagem

| Sigla | Nome Completo | Blindagem |
|---|---|---|
| UTP | Unshielded Twisted Pair | Nenhuma |
| STP | Shielded Twisted Pair | Malha em cada par |
| FTP | Foiled Twisted Pair | Folha de alumínio geral |
| S/FTP | Screened Foiled Twisted Pair | Malha geral + folha por par |
| SF/UTP | Screened Foiled UTP | Malha + folha geral, sem blindagem individual |

> [!warning] Aterramento de cabos blindados
> Cabos blindados (STP/FTP) instalados sem aterramento correto no patch panel ou conector transformam a blindagem em uma antena de captação de ruído, degradando o sinal em vez de protegê-lo.

### Par Trançado — Categorias

| Categoria | Velocidade Máxima | Frequência | Distância Máxima | Observação |
|---|---|---|---|---|
| Cat3 | 10 Mbps | 16 MHz | 100m | Obsoleto |
| Cat5 | 100 Mbps | 100 MHz | 100m | Descontinuado |
| Cat5e | 1 Gbps | 100 MHz | 100m | Padrão mínimo aceitável |
| Cat6 | 1–10 Gbps | 250 MHz | 100m (1G) / 55m (10G) | Bom custo-benefício |
| Cat6a | 10 Gbps | 500 MHz | 100m | 10G em distância total |
| Cat7 | 10 Gbps+ | 600 MHz | 100m | Conector proprietário (GG45/TERA) |
| Cat7a | 10 Gbps+ | 1000 MHz | 100m | Uso muito específico |
| Cat8 | 25–40 Gbps | 2000 MHz | 30m | Uso restrito a datacenter |

### Construção do Condutor

| Tipo | Aplicação |
|---|---|
| Solid (sólido) | Cabeamento estruturado fixo (dentro de parede/canaleta) |
| Stranded (multifilar) | Patch cords sujeitos a manuseio constante |

> [!danger] Uso incorreto de cabo Solid
> Utilizar cabo de condutor sólido como patch cord de mesa provoca ruptura do núcleo de cobre ao longo do tempo devido à flexão constante.

### Cabos de Aplicação Especial

| Cabo | Função |
|---|---|
| Crossover | Conexão direta entre dispositivos iguais (hoje suprido por Auto-MDI-X) |
| Console/Rollover | Acesso à porta de gerência de switches/roteadores via terminal serial |
| Coaxial (RG-6/RG-59) | Padrões legados 10BASE2/10BASE5; hoje restrito a TV/antena |

### Fibra Óptica

| Tipo | Núcleo | Fonte de Luz | Distância |
|---|---|---|---|
| Monomodo (SMF) | ~9 micra | Laser | Dezenas de km |
| Multimodo (MMF) OM1–OM5 | 50–62.5 micra | LED/VCSEL | Até ~550m (10G) |

**Conectores de fibra:** SC, LC, ST.
**Transceivers modulares:** SFP, SFP+, QSFP (interface entre sinal óptico e elétrico no equipamento de rede).

### Prática — Verificação de Cabeamento (Debian)

```bash
# Verificar negociação de link físico (velocidade, duplex, status)
sudo ethtool enp2s0 | grep -E "Speed|Duplex|Link detected"

# Verificar contadores de erro relacionados a cabeamento/física
sudo ethtool -S enp2s0 | grep -i err
```

---

## 📌 Fase 2 — Portas

### Conceito

Porta física corresponde a qualquer interface de conexão tangível em um equipamento de rede, responsável pela terminação do meio físico (cobre ou fibra).

### Tipos de Porta Física

| Porta | Conector | Aplicação |
|---|---|---|
| Ethernet (LAN) | RJ45 | Padrão universal em cobre |
| SFP / SFP+ | Cage modular | Fibra ou cobre de alta velocidade (1G/10G) |
| QSFP / QSFP+ | Cage modular maior | 40G/100G, núcleo de datacenter |
| Console | RJ45 (rollover) ou USB | Gerência via terminal serial, fora da rede de dados |
| Uplink | RJ45 ou SFP | Conexão hierárquica entre switches |
| PoE | RJ45 | Alimentação elétrica combinada ao tráfego de dados |



# 🔌 Portas de Rede — Físicas e Lógicas no Linux

> [!info]  
> **Objetivo:** entender a diferença entre portas físicas e portas lógicas, como o Linux processa uma conexão de rede e como investigar interfaces, sockets e processos responsáveis por portas.

---

## 🧠 1. Conceito — O que são e por que existem?

Imagine que seu servidor Debian é um **prédio comercial gigantesco**.

- O **endereço IP** é o endereço da rua do prédio.
    
- A **porta física** é o ponto físico onde a conexão de rede chega.
    
- A **porta lógica** identifica para qual serviço ou aplicação os dados devem ser entregues.
    

Sem essa separação, o sistema receberia dados pela rede sem saber para qual processo deveria encaminhá-los.

---

## 🔌 2. Porta Física

A **porta física** é o componente de hardware responsável pela conexão com a rede.

Exemplos:

- Ethernet RJ45
    
- SFP/SFP+
    
- Interface Wi-Fi
    
- Outras interfaces de rede físicas
    

Ela está relacionada principalmente às:

|Camada|Função|
|---|---|
|**Camada 1 — Física**|Transmissão de sinais elétricos, ópticos ou radiofrequência|
|**Camada 2 — Enlace**|Comunicação através de frames e endereçamento MAC|

A interface pode aparecer no Linux com nomes como:

```bash
eth0
enp3s0
ens18
wlan0
wlp2s0
```

> [!danger]  
> Não confunda **interface de rede** com **porta TCP/UDP**. Uma interface como `eth0` é um recurso de rede do sistema associado ao hardware ou a uma interface virtual. Uma porta `22/TCP` é um endpoint lógico utilizado por aplicações.

---

## 🚪 3. Porta Lógica

A **porta lógica** é um número utilizado pelos protocolos de transporte para identificar o serviço ou aplicação associado a uma conexão.

As portas possuem valores de:

**0 a 65535**

Elas operam na:

**Camada 4 — Transporte**

Principalmente através de:

- TCP
    
- UDP
    

Exemplos:

|Porta|Protocolo/Serviço|Uso comum|
|--:|---|---|
|`22`|TCP|SSH|
|`53`|TCP/UDP|DNS|
|`80`|TCP|HTTP|
|`443`|TCP|HTTPS|
|`3306`|TCP|MySQL/MariaDB|
|`5432`|TCP|PostgreSQL|
|`8080`|TCP|Aplicações Web|

---

## 🏢 4. Analogia

Podemos representar a comunicação assim:

```text
Internet / Rede
      │
      ▼
┌──────────────────────┐
│      Servidor        │
│                      │
│ IP: 192.168.1.10     │  ← Endereço do prédio
│                      │
│ ┌──────────────────┐ │
│ │ Porta física     │ │  ← Entrada física
│ │ Ethernet / Wi-Fi │ │
│ └────────┬─────────┘ │
│          │            │
│          ▼            │
│      Kernel Linux     │
│          │            │
│    ┌─────┼─────┐      │
│    ▼     ▼     ▼      │
│   :22   :80   :443     │  ← Portas lógicas
│   SSH   HTTP  HTTPS    │
└──────────────────────┘
```

O IP determina **qual máquina** deve receber o tráfego.

A porta determina **qual serviço** dentro daquela máquina deve receber o tráfego.

---

# 🏗️ 5. Arquitetura — Como os dados chegam até o processo?

Considere um cenário onde seu PC Windows 10 acessa um servidor Debian ou Raspberry Pi através de SSH.

O fluxo simplificado é:

```text
PC Windows
    │
    │ Pacote de rede
    ▼
Interface física
    │
    ▼
Driver da NIC
    │
    ▼
Kernel Linux
    │
    ├── IP de destino
    │
    ├── Protocolo TCP
    │
    └── Porta de destino: 22
            │
            ▼
      Tabela de sockets
            │
            ▼
          sshd
            │
            ▼
        Sessão SSH
```

### 🔎 Passo a passo

### 1. A interface recebe o sinal

O hardware da placa de rede recebe o sinal:

- elétrico, no Ethernet;
    
- óptico, em fibra;
    
- radioelétrico, no Wi-Fi.
    

### 2. O driver processa o hardware

O **driver da interface de rede** permite que o sistema operacional interaja com a NIC.

O hardware entrega os dados ao kernel.

### 3. O Kernel processa o pacote

O kernel analisa as informações do pacote, incluindo o endereço IP de destino.

Se o pacote for destinado à máquina local, ele continua o processamento.

### 4. O protocolo de transporte é analisado

O kernel identifica se o tráfego utiliza, por exemplo:

```text
TCP
```

ou:

```text
UDP
```

No TCP existe uma porta de destino.

Exemplo:

```text
Destination Port: 22
```

### 5. O Kernel consulta os sockets

O sistema verifica qual socket está associado àquela combinação de endereço, protocolo e porta.

Por exemplo:

```text
TCP :22
     │
     ▼
   sshd
```

### 6. O processo recebe os dados

O kernel encaminha os dados para o processo responsável pelo socket.

Nesse exemplo:

```text
Cliente
   │
   │ TCP → porta 22
   ▼
Kernel Linux
   │
   ▼
sshd
```

---

# 🔢 6. Classificação das Portas

A IANA divide o espaço de portas em três grandes categorias.

|Faixa|Nome|Característica|
|--:|---|---|
|`0–1023`|Well-Known Ports|Serviços e protocolos amplamente conhecidos|
|`1024–49151`|Registered Ports|Aplicações e serviços registrados|
|`49152–65535`|Dynamic/Private Ports|Uso dinâmico e portas efêmeras|

---

## 🔐 6.1 Well-Known Ports

Faixa:

```text
0–1023
```

Exemplos:

```text
22   → SSH
53   → DNS
80   → HTTP
443  → HTTPS
```

Em sistemas Linux, abrir uma porta abaixo de `1024` normalmente exige privilégios elevados ou a capability:

```text
CAP_NET_BIND_SERVICE
```

> [!info]  
> Isso não significa que todo acesso a essas portas seja permitido. A capacidade de **fazer bind** em uma porta é diferente das regras de firewall e do controle de acesso ao serviço.

---

## 📝 6.2 Registered Ports

Faixa:

```text
1024–49151
```

Exemplos comuns:

```text
3306  → MySQL/MariaDB
5432  → PostgreSQL
8080  → aplicações HTTP alternativas
```

Essa faixa é frequentemente utilizada por aplicações e serviços específicos.

---

## ⚡ 6.3 Dynamic/Private Ports

Faixa:

```text
49152–65535
```

São frequentemente utilizadas como **portas efêmeras** para conexões iniciadas por clientes.

Exemplo:

```text
Cliente
192.168.1.50:52341
        │
        │ TCP
        ▼
Servidor
192.168.1.10:443
```

Nesse exemplo:

```text
52341 → porta de origem
443   → porta de destino
```

O navegador pode utilizar uma porta de origem dinâmica para estabelecer a conexão com o servidor.

> [!warning]  
> A faixa exata utilizada para portas efêmeras pode variar conforme o sistema operacional e sua configuração. Portanto, não trate `49152–65535` como uma regra universal de todos os sistemas.

---

# 🐧 7. Prática — Investigando a Interface de Rede

Antes de investigar portas TCP/UDP, você precisa saber **qual interface de rede está usando**.

Uma forma básica de verificar:

```bash
ip link
```

Ou:

```bash
ip addr
```

Exemplo:

```text
2: enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP>
```

Nesse caso:

```text
enp3s0
```

é o nome da interface.

---

# 🛠️ 8. Investigando a Porta Física com `ethtool`

O `ethtool` permite consultar informações da interface Ethernet e do link.

Instalação no Debian:

```bash
sudo apt install ethtool
```

Depois:

```bash
sudo ethtool enp3s0
```

Troque `enp3s0` pelo nome real da sua interface.

---

## 🔍 Informações importantes

Entre os dados exibidos, podem aparecer:

```text
Speed: 1000Mb/s
Duplex: Full
Link detected: yes
```

### `Speed`

Indica a velocidade negociada do link.

Exemplo:

```text
Speed: 1000Mb/s
```

### `Duplex`

Indica o modo de comunicação.

```text
Full
```

significa comunicação full-duplex.

### `Link detected`

Indica se o sistema detectou um link físico.

```text
Link detected: yes
```

significa que existe conectividade física detectada na interface.

---

## 🧪 Diagnóstico prático

Imagine que sua conexão deveria operar em:

```text
1 Gb/s
```

mas o `ethtool` mostra:

```text
Speed: 100Mb/s
```

Isso pode indicar problemas como:

- cabo inadequado;
    
- cabo danificado;
    
- problema na porta do switch;
    
- negociação de velocidade;
    
- hardware incompatível;
    
- configuração incorreta.
    

> [!danger]  
> Não conclua automaticamente que o problema é o cabo. `Speed: 100Mb/s` é um **indício**, não uma prova. Investigue os dois lados do link e a negociação antes de sair trocando hardware igual um chimpanzé com uma caixa de cabos.

---

# 🔎 9. Investigando Portas Lógicas com `ss`

O comando moderno para consultar sockets no Linux é:

```bash
ss
```

Para visualizar portas TCP e UDP em estado de listening:

```bash
sudo ss -tulpn
```

---

## 🧩 Entendendo as opções

|Opção|Função|
|---|---|
|`-t`|TCP|
|`-u`|UDP|
|`-l`|Listening|
|`-p`|Mostra processo associado|
|`-n`|Não resolve nomes de serviço/endereço|

Portanto:

```bash
sudo ss -tulpn
```

pode ser interpretado como:

> "Mostre sockets TCP e UDP em listening, exibindo o processo associado e mantendo portas/endereço em formato numérico."

---

## 📋 Exemplo conceitual

```text
Netid State  Local Address:Port
tcp   LISTEN 0.0.0.0:22
tcp   LISTEN 0.0.0.0:80
tcp   LISTEN 0.0.0.0:443
udp   UNCONN 0.0.0.0:53
```

Isso indica que existem serviços associados às portas:

```text
22
80
443
53/UDP
```

---

# 🎯 10. Descobrindo quem está usando uma porta

Imagine que você tenta iniciar um container Docker:

```text
bind: address already in use
```

E você queria publicar:

```text
80:80
```

Provavelmente outro processo já está utilizando a porta `80` no host.

Use:

```bash
sudo lsof -i :80
```

O `lsof` pode mostrar informações como:

```text
COMMAND
PID
USER
FD
TYPE
DEVICE
NODE
NAME
```

O principal objetivo é descobrir:

```text
Qual processo?
Qual PID?
Qual usuário?
Qual socket?
```

---

# 🐳 11. Portas e Docker

Esse conceito é extremamente importante em ambientes Docker.

Imagine:

```text
Host Debian
    │
    │ porta 8080
    ▼
Docker
    │
    │ porta 80
    ▼
Container
    │
    ▼
Servidor Web
```

Ao executar algo como:

```bash
docker run -p 8080:80 nginx
```

temos:

```text
Host:8080 → Container:80
```

A porta `8080` é publicada no host.

A porta `80` é onde o serviço está escutando dentro do container.

---

## 💥 Erro clássico

Se outro processo já estiver utilizando:

```text
0.0.0.0:8080
```

o Docker poderá falhar ao tentar publicar:

```text
8080:80
```

Investigue primeiro:

```bash
sudo ss -ltnp | grep ':8080'
```

Ou:

```bash
sudo lsof -i :8080
```

---

# 🧭 12. Modelo Mental Definitivo

Quando estiver investigando problemas de rede, pense nesta sequência:

```text
HARDWARE
   │
   ▼
Interface física
   │
   ▼
Driver
   │
   ▼
KERNEL
   │
   ▼
IP
   │
   ▼
TCP / UDP
   │
   ▼
PORTA
   │
   ▼
SOCKET
   │
   ▼
PROCESSO
   │
   ▼
SERVIÇO
```

Exemplo:

```text
Cabo Ethernet
      ↓
enp3s0
      ↓
Driver NIC
      ↓
Kernel
      ↓
192.168.1.10
      ↓
TCP
      ↓
Porta 443
      ↓
Socket
      ↓
nginx
      ↓
HTTPS
```

---

# 🧪 13. Checklist de Diagnóstico

Quando um serviço de rede não estiver funcionando:

-  Verificar se a interface existe
    

```bash
ip link
```

-  Verificar endereço IP
    

```bash
ip addr
```

-  Verificar estado físico do link
    

```bash
sudo ethtool <interface>
```

-  Verificar portas em listening
    

```bash
sudo ss -tulpn
```

-  Verificar uma porta específica
    

```bash
sudo ss -ltnp | grep ':80'
```

-  Descobrir o processo que utiliza uma porta
    

```bash
sudo lsof -i :80
```

-  Se for Docker, verificar publicação de portas
    

```bash
docker ps
```

---

# 📚 14. Resumo

|Conceito|Exemplo|Camada|
|---|---|---|
|Interface física|Ethernet, Wi-Fi|1/2|
|Endereço MAC|`AA:BB:CC:DD:EE:FF`|2|
|Endereço IP|`192.168.1.10`|3|
|Protocolo|TCP/UDP|4|
|Porta lógica|`22`, `80`, `443`|4|
|Socket|IP + porta + protocolo|4|
|Processo|`sshd`, `nginx`|Aplicação|
|Serviço|SSH, HTTP, HTTPS|Aplicação|

> [!info]  
> **Regra de ouro:** a interface de rede conecta o host à rede; o IP identifica o endpoint de rede; a porta identifica o endpoint de transporte; o socket associa esse endpoint a um processo.

> [!danger]  
> **Não confunda `eth0` com `:80`.** `eth0` representa uma interface de rede. `:80` representa uma porta lógica. São conceitos completamente diferentes, apesar de ambos aparecerem durante um diagnóstico de rede.

---

# 🧠 15. Comandos Essenciais

```bash
# Interfaces de rede
ip link

# Endereços IP
ip addr

# Informações do link Ethernet
sudo ethtool <interface>

# TCP/UDP em listening
sudo ss -tulpn

# Verificar uma porta específica
sudo ss -ltnp | grep ':80'

# Descobrir processo utilizando uma porta
sudo lsof -i :80

# Containers e portas publicadas
docker ps
```
---


### Tabela de Portas Essenciais

| Porta | Protocolo | Serviço |
|---|---|---|
| 20/21 | TCP | FTP (dados/controle) |
| 22 | TCP | SSH |
| 23 | TCP | Telnet (uso desaconselhado — texto não criptografado) |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP | DHCP |
| 69 | UDP | TFTP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 161/162 | UDP | SNMP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 3306 | TCP | MySQL |
| 3389 | TCP | RDP |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 8080/8443 | TCP | HTTP/HTTPS alternativo (comum em ambientes Docker) |

> [!warning] Conflito de portas em containers
> Ambientes Docker frequentemente apresentam conflito na porta 8080 quando múltiplos containers tentam efetuar bind na mesma porta do host.

