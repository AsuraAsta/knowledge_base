# 🧠 Roadmap Definitivo Redes e Linux para Cibersegurança

> [!info] Como usar este roadmap
> - **Intercalação Obrigatória:** Dentro de cada Fase, os tópicos alternam entre **Redes** e **Linux**. Não pule a ordem. A alternância evita a estafa mental e espelha a realidade do mercado.
> - **Hierarquia:** As fases contêm tópicos, subtópicos e sub-subtópicos (o escopo granular dos protocolos e comandos).
> - **Prioridade de Fontes:** 1º Wikis e documentações oficiais; 2º Fóruns técnicos; 3º Livros; 4º Vídeos (apenas como reforço).
> - **Prática Obrigatória:** Toda fase exige laboratório prático (Packet Tracer, GNS3/EVE-NG, VirtualBox e ferramentas de terminal).

> [!warning] Aviso sobre a Arquitetura do Laboratório
> Considerando as restrições do seu servidor bare-metal (foco exclusivo em Docker), **as VMs solicitadas neste laboratório devem ser provisionadas no seu PC com Windows 10 ou Notebook com EndeavourOS**. Não utilize o servidor para virtualização pesada.

---

## Fase 0 — Montagem do Laboratório

Antes de consumir qualquer conteúdo teórico, a infraestrutura base deve ser provisionada e validada.

| Ferramenta                 | Objetivo Técnico                                        | Fonte para Download        |
| :------------------------- | :------------------------------------------------------ | :------------------------- |
| **VirtualBox / VMware**    | Hypervisor para virtualização das máquinas Linux        | Site oficial da solução    |
| **Cisco Packet Tracer**    | Simulação de redes (Nível Iniciante/Intermediário)      | Cisco NetAcad (Gratuito)   |
| **GNS3 ou EVE-NG**         | Emulação de redes com imagens de firmware reais         | gns3.com / eve-ng.net      |
| **Ubuntu Server / Debian** | ISOs para instâncias Linux de estudo (Sem interface)    | Sites oficiais das distros |
| **Wireshark**              | Sniffer e análise profunda de tráfego (PCAP)            | wireshark.org              |
| **Kali Linux**             | Testes ofensivos e ferramentas pré-compiladas (Fase 4+) | kali.org                   |

> [!success] Atividade Prática
> 1. Instale o hypervisor (VirtualBox/VMware).
> 2. Provisione uma VM Ubuntu Server e uma VM Debian.
> 3. Configure o adaptador de rede de ambas em modo `Rede Interna` (Internal Network).
> 4. Valide a comunicação ICMP (`ping`) bidirecional entre elas.
> 5. Instale o Packet Tracer e monte uma topologia L2 básica (2 PCs + 1 Switch) para atestar o funcionamento do simulador.

---

## Fase 1 — O Despertar (Fundamentos Base)

Se o domínio destes conceitos não for absoluto, a evolução para operações avançadas é inviável.

### 1.1 🌐 Redes: Introdução e Modelos de Referência

- [[Fundamentos]] História da internet e a necessidade arquitetônica da separação em camadas.
- [[Modelos]] OSI (7 camadas) e a compreensão teórica de cada camada, TCP/IP (4 ou 5 camadas) e o mapeamento direto com o modelo OSI.
- **Transmissão:** Fluxo de encapsulamento e desencapsulamento de PDU (Dados → Segmento → Pacote → Quadro → Bits).

**Anatomia das Camadas (OSI):**
- **Física:** Bits, modulação e meios de transmissão.
- **Enlace:** Quadros (Frames), endereçamento MAC, controle de acesso ao meio.
- **Rede:** Pacotes (Packets), endereçamento lógico (IP), roteamento.
- **Transporte:** Segmentos (Segments) ou Datagramas, portas, controle de fluxo e erro.
- **Camadas Superiores (Sessão, Apresentação, Aplicação):** Ambiente dos protocolos de alto nível (HTTP, DNS, etc.).

| Tipo | Recurso de Estudo |
| :--- | :--- |
| **Curso Oficial** | Cisco Networking Academy (NetAcad) — *Networking Basics* |
| **Documentação** | RFC 1122/1123 (Requisitos de hosts, define o TCP/IP na prática) |
| **Fórum** | Network Engineering Stack Exchange |
| **Livro** | *Redes de Computadores* — Kurose & Ross (Capítulos 1 e 2) |

> [!success] Atividade Prática
> No Packet Tracer, monte uma topologia com 2 PCs e 1 Switch. Ative o modo `Simulation`, dispare um pacote ICMP e inspecione, quadro a quadro, o encapsulamento descendo as camadas do modelo OSI até o nível físico.

### 1.2 🐧 Linux: Fundamentos e Filosofia

- **Filosofia GNU/Linux:** Conceito "Everything is a file" (Tudo é arquivo) e utilitários granulares que cumprem escopos únicos.
- **Ecossistema de Distros:** Debian (Ubuntu, Debian), Red Hat (Fedora, RHEL, Rocky) e Arch (Arch, EndeavourOS, Manjaro).
- **Filesystem Hierarchy Standard (FHS):** 
  - `/etc`: Configurações globais do sistema.
  - `/var`: Dados variáveis (logs, cache, spool).
  - `/proc` e `/sys`: Pseudo-sistemas de arquivos montados em RAM que expõem o Kernel.
  - `/dev`: Representação de dispositivos em blocos de arquivos.
- **Interpretadores:** Diferenças entre `bash`, `zsh`, `sh` e a proficiência no uso do comando `man`.

| Tipo | Recurso de Estudo |
| :--- | :--- |
| **Wiki** | ArchWiki (A principal base de conhecimento de Linux) |
| **Wiki** | Debian Wiki (`wiki.debian.org`) |
| **Livro/Wiki** | Guia Foca GNU/Linux / *The Linux Command Line* (William Shotts) |

> [!success] Atividade Prática
> Na sua VM Ubuntu Server, execute `man hier` para estudar a árvore. Em seguida, explore fisicamente os diretórios do FHS utilizando `ls -la`. Documente em um arquivo de texto as descobertas relevantes feitas nos diretórios `/etc` e `/var`.

### 1.3 🌐 Redes: Endereçamento IP

- **IPv4:** Notação decimal, divisão histórica (Classes A/B/C) vs. padrão CIDR atual.
- **Subnetting e Máscaras:** Cálculo manual de sub-redes e abstração matemática, VLSM (Variable Length Subnet Masking).
- **Classificação:** Endereços privados (RFC 1918) vs. públicos, e o conceito preliminar de NAT.
- **IPv6 Básico:** Notação hexadecimal, tipos de endereço (Unicast, Multicast, Link-local), SLAAC vs. DHCPv6.
- **Cálculos Essenciais:** Identificação de endereço de rede, broadcast, e range de hosts válidos. Sumarização de rotas.

| Tipo | Recurso de Estudo |
| :--- | :--- |
| **Documentação** | RFC 791 (IPv4), RFC 1918 (Endereços Privados), RFC 4291 (IPv6) |
| **Ferramenta** | `subnettingpractice.com` (Simulador de cálculos) |

> [!success] Atividade Prática
> No Packet Tracer, projete uma topologia com 3 roteadores e 2 sub-redes distintas (ex: `/25` e `/26`). Efetue todos os cálculos de sub-rede manualmente e aplique as configurações. O critério de aceite é o ping bem-sucedido entre as extremidades.

### 1.4 🐧 Linux: Navegação e Manipulação no Terminal

Para manipulação do sistema via CLI, os seguintes comandos devem ser assimilados de forma natural.

| Escopo | Comandos / Utilitários |
| :--- | :--- |
| **Navegação** | `ls`, `cd`, `pwd` |
| **Manipulação** | `cp`, `mv`, `rm`, `mkdir`, `touch`, `rmdir` |
| **Redirecionamento / Pipes** | `>`, `>>`, `\|`, `tee` |
| **Filtros e Buscas** | `grep`, `find`, `cat`, `less`, `head`, `tail`, `wc` |

- **Conceitos Avançados de Shell:** Uso de Wildcards/Globbing (`*`, `?`, `[]`), expressões regulares básicas com `grep` (`-E`, `-i`, `-v`, `-r`), e parâmetros de filtragem do `find` (tipo, tamanho, timestamp).

| Tipo | Recurso de Estudo |
| :--- | :--- |
| **Ferramenta** | `explainshell.com` (Decomposição de flags e sintaxe) |
| **Prática** | OverTheWire — *Wargame Bandit* (Gamificação de Linux) |

> [!success] Atividade Prática
> 1. Navegue até `/var/log`.
> 2. Localize o log do sistema (ex: `syslog` ou `messages`).
> 3. Use `grep` para extrair apenas linhas contendo a string "error".
> 4. Redirecione a saída para um arquivo texto em `/home`.
> 5. Desafio: Conclua os 10 primeiros níveis do *OverTheWire Bandit*.

### 1.5 🌐 Redes: Camada Física e Enlace

- **Meios Físicos:** Par trançado (Cat5e, Cat6) e Fibra Óptica (Monomodo vs. Multimodo). Padrões T568A / T568B.
- **Topologias Físicas:** Barramento, estrela, malha.
- **Endereçamento L2 (MAC):** Estrutura OUI + NIC e identificação do vendor.
- **Conceitos Elétricos/Lógicos:** Cabos *Straight-through* vs. *Crossover* (e o impacto do Auto-MDIX atual), isolamento de domínios de colisão e domínios de broadcast.

> [!success] Atividade Prática
> Cabeamento no Packet Tracer: Interligue PCs, switches e roteadores garantindo a seleção do tipo de cabo correto para as interfaces, validando o link de estado (link status) nas portas.

### 1.6 🐧 Linux: Gerenciamento de Pacotes

Compreensão da gestão de repositórios, bibliotecas e o problema estrutural do *dependency hell*.

| Família | Gestor Padrão | Documentação |
| :--- | :--- | :--- |
| **Debian / Ubuntu** | `apt`, `apt-get`, `dpkg` | Debian Wiki — *Apt* |
| **Red Hat / Fedora** | `dnf`, `rpm` | Red Hat Customer Portal |
| **Arch Linux** | `pacman` | ArchWiki — *Pacman* |

> [!success] Atividade Prática
> Desenvolva um shell script básico para rotina de manutenção: o script deve atualizar os repositórios, aplicar upgrades, instalar pacotes essenciais (`htop`, `tree`, `curl`) e redirecionar os logs da execução para um arquivo local com data e hora.

---

## Fase 2 — Operações Intermediárias (Saindo do Helpdesk)

### 2.1 🌐 Redes: Switching e VLANs

- **Comportamento L2:** Construção da MAC Address Table (Flooding, Learning, Forwarding).
- **Segmentação (VLANs):** Isolamento lógico de domínios de broadcast.
- **Trunking (802.1Q):** Portas de acesso vs. trunk, conceito de frames *tagged/untagged*, VLAN Nativa e mitigação de *VLAN Hopping*.
- **Prevenção de Loops:** Spanning Tree Protocol (STP).

> [!success] Atividade Prática
> Configure 2 switches no Packet Tracer segregando 3 VLANs distintas. Interligue os switches via interface trunk (802.1Q) e comprove que hosts em VLANs diferentes não estabelecem comunicação L2 (sem a presença de roteamento L3).

### 2.2 🐧 Linux: Usuários, Grupos e Permissões

- **Gestão de Identidade:** Manipulação do `/etc/passwd` e `/etc/shadow`.
- **Permissões Discrecionárias (DAC):** Representação octal vs. simbólica, conceito de `umask` padrão.

| Escopo | Comandos Relevantes |
| :--- | :--- |
| **Usuários** | `useradd`, `usermod`, `userdel` |
| **Grupos** | `groupadd`, `/etc/group` |
| **Permissões** | `chmod`, `chown`, `chgrp`, `umask` |

> [!success] Atividade Prática
> Crie 3 usuários no sistema. Estruture um diretório compartilhado configurando permissões a nível de grupo: Usuários A e B com permissão RWX, e Usuário C com permissão apenas de Leitura (R).

### 2.3 🌐 Redes: Protocolos Essenciais (ARP, DHCP e DNS)

- **ARP (Address Resolution Protocol):** Resolução IP → MAC na rede local, análise do Cache ARP, Gratuitous ARP e a vulnerabilidade de ARP Spoofing.
- **DHCP (Dynamic Host Configuration Protocol):**
  - Processo de negociação DORA (Discover, Offer, Request, Acknowledge).
  - Escopos, leases, reservas e Options comuns (gateway, DNS).
  - DHCP Relay (agentes de encaminhamento de tráfego L2 para L3).
- **DNS (Domain Name System):**
  - Hierarquia de resolução (Root → TLD → Domínio).
  - Tipos de registros vitais: `A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `PTR`, `SOA`.
  - Resolução recursiva vs. iterativa, TTL e DNS Cache Poisoning.

| Protocolo | Serviço / Daemon Comum | RFCs Relevantes |
| :--- | :--- | :--- |
| **ARP** | N/A (Nativo no Kernel IP) | RFC 826 |
| **DHCP** | ISC DHCP / Kea DHCP | RFC 2131 |
| **DNS** | BIND 9 | RFC 1035 |

> [!success] Atividade Prática
> Provisione uma VM Debian. Instale e configure serviços locais de DHCP (`kea` ou `isc-dhcp-server`) e DNS (`bind9`). Conecte uma segunda máquina na rede, solicite IP dinamicamente e resolva o FQDN local (ex: `lab.local`) através do seu servidor DNS autorizado.

### 2.4 🐧 Linux: Permissões Especiais e Atributos

- **Bits Especiais:** SUID (Set-user Identification), SGID e Sticky Bit. Análise de vetores de elevação de privilégio.
- **Atributos de Arquivo (Imutabilidade):** Evitando deleção até para o root.

| Escopo | Comandos / Utilitários |
| :--- | :--- |
| **ACLs Avançadas** | `setfacl`, `getfacl` |
| **Atributos Especiais** | `chattr`, `lsattr` |
| **Auditoria de SUID** | `find / -perm -4000` |

> [!success] Atividade Prática
> 1. Estruture um diretório onde o acesso do Usuário A difere do acesso do grupo via ACL (`setfacl`), sem alterar o `chmod` global.
> 2. Mapeie o sistema executando `find / -perm -4000 -type f 2>/dev/null` e documente os binários SUID detectados.

### 2.5 🌐 Redes: Roteamento Estático e Dinâmico

- **Processo L3:** Decisão de encaminhamento e análise de tabela de roteamento.
- **Roteamento Estático:** Default routes e casos de uso de edge routing.
- **Roteamento Dinâmico:** Distância Administrativa (AD), métricas, protocolos Distance Vector (RIP) vs. Link-State (OSPF).

> [!success] Atividade Prática
> Construa uma topologia em triângulo (3 roteadores) no Packet Tracer. Implemente conectividade via rotas estáticas e, após a validação, refaça o laboratório implementando OSPF.

### 2.6 🐧 Linux: Gerenciamento de Processos e Daemons

- **Sinais POSIX:** `SIGTERM` (15), `SIGKILL` (9), `SIGHUP` (1).
- **Systemd:** O init system moderno, lifecycle de unit files e auditoria de logs de serviços.

| Tarefa | Comandos |
| :--- | :--- |
| **Monitoramento** | `ps aux`, `top`, `htop` |
| **Controle (Kill)** | `kill`, `killall` |
| **Gerenciamento Systemd** | `systemctl start/stop/enable/status` |
| **Análise de Logs** | `journalctl -u [serviço]` |

> [!success] Atividade Prática
> Crie um shell script simples (ex: logando timestamp). Configure um Unit File customizado no `systemd` para transformá-lo em serviço de background, inicie o serviço e audite os logs via `journalctl`.

---

## Fase 3 — O Sysadmin Avançado

### 3.1 🌐 Redes: Camada de Transporte (TCP e UDP)

- **TCP:** Orientação a conexão, confiabilidade, controle de fluxo/congestionamento.
- **Three-Way Handshake:** `SYN` → `SYN-ACK` → `ACK`.
- **Flags TCP:** `SYN`, `ACK`, `FIN`, `RST`, `PSH`, `URG`.
- **UDP:** Protocolo stateless, alta performance sem garantia de entrega (VoIP, DNS).
- **Portas:** Divisão de range: Well-known (0–1023), Registered (1024–49151), Ephemeral (49152–65535).

> [!success] Atividade Prática
> Utilize o Wireshark para capturar o tráfego HTTP. Efetue o dump do Handshake TCP inicial de três vias e identifique o momento de encerramento da sessão (`FIN/ACK` ou `RST`).

### 3.2 🐧 Linux: Pilha de Rede no Pinguim

Adequação à suíte `iproute2` (substituto histórico da família `net-tools`).

| Tarefa | Comandos Antigos (Depreciados) | Comandos Modernos (`iproute2` / `ss`) |
| :--- | :--- | :--- |
| **Ver IPs/Interfaces** | `ifconfig` | `ip a` ou `ip addr` |
| **Ver Tabela de Rotas**| `route -n` | `ip r` ou `ip route` |
| **Status do Link** | `ifconfig` | `ip link` |
| **Portas Abertas** | `netstat -tulnp` | `ss -tulnp` |

- **Gerenciamento Persistente:** NetworkManager (`nmcli`/`nmtui`) vs. Netplan (Ubuntu) vs. `/etc/network/interfaces`.
- **Troubleshooting Base:** Uso do `tcpdump` para análise raw de tráfego.

> [!success] Atividade Prática
> Atribua IP estático via daemon de rede local (Netplan/nmcli). Execute `ss -tulnp` para mapear os sockets abertos (listening) da sua máquina, atrelando o PID ao serviço.

### 3.3 🌐 Redes: NAT, PAT e Firewalls Perimetrais

- **Conceitos de Tradução:** NAT Estático, NAT Dinâmico e PAT (Port Address Translation / NAT Overload).
- **Controle de Tráfego:** ACLs Standard vs. Extended em roteadores.
- **Firewalls:** Diferenciação arquitetônica entre Stateful inspection e Stateless.

> [!success] Atividade Prática
> Ative PAT no roteador de borda do Packet Tracer para que múltiplos hosts privados mascarem o tráfego sob um único IP público. Bloqueie o tráfego HTTP via ACL Extendida.

### 3.4 🐧 Linux: Hardening de SSH e Túneis

- **Autenticação Segura:** Chaves assimétricas (`ssh-keygen`, `authorized_keys`), desabilitação de `PermitRootLogin` e `PasswordAuthentication`.
- **Port Forwarding (Túneis):** Local (`-L`), Remote (`-R`) e Dynamic/SOCKS (`-D`).
- **Transferência Segura:** Protocolos nativos `scp` e `sftp`.

> [!success] Atividade Prática
> Imponha *PasswordAuthentication no* no `/etc/ssh/sshd_config` forçando acesso apenas via chave RSA/Ed25519. Crie um túnel SSH Local redirecionando a porta de um serviço web isolado na VM para a interface de loopback do host.

### 3.5 🌐 Redes: Forense de Rede com Wireshark

- Domínio da sintaxe BPF (Berkeley Packet Filter) para captura vs. Filtros de Display no Wireshark.
- Uso do recurso *Follow TCP Stream*.
- Comparação de payload em texto claro (Telnet) vs. criptografado (SSH).

> [!success] Atividade Prática
> Realize a captura de pacotes via `tcpdump` da sua própria sessão SSH e transfira o `.pcap` para análise visual no Wireshark, verificando a criptografia do payload.

### 3.6 🐧 Linux: Subsistema de Armazenamento

- **Particionamento Clássico:** `fdisk` (MBR) vs. `parted` / `gdisk` (GPT).
- **Filesystems:** `ext4`, `xfs`, `btrfs`.
- **Montagem Permanente:** Operações no `/etc/fstab` (uso de UUIDs) e comandos `mount`/`umount`.
- **Logical Volume Manager (LVM):** Arquitetura e abstração de blocos: PV (Physical Volume) → VG (Volume Group) → LV (Logical Volume).

> [!success] Atividade Prática
> Anexe um disco virtual secundário, inicialize-o como PV, crie um VG e em seguida um LV. Formate-o como `ext4` e adicione a montagem automática no `/etc/fstab`.

---

## Fase 4 — A Ponte para Cibersegurança

### 4.1 🐧 Linux: Shell Scripting Avançado

- **Bash Internals:** Variáveis de ambiente, arrays e argumentos posicionais (`$1`, `$@`, `$#`).
- **Lógica e Fluxo:** Loops (`for`, `while`) e condicionais (`if/else`, `case`).
- **Modularização:** Funções em bash.
- **Automação:** Agendamento temporal via `cron` (`crontab`) e execução pontual via `at`.

> [!success] Atividade Prática
> Desenvolva um script que execute `df -h`, realize o parse da saída e lance um aviso de log caso a partição root ultrapasse 80% de uso. Agende no `cron` para execução horária.

### 4.2 🌐 Redes: VPNs e Túneis Criptografados

- **IPsec:** Modes (Transport/Tunnel), protocolos AH vs. ESP e negociação IKE (Fases 1 e 2).
- **WireGuard:** Criptografia moderna e simplificada (Chaves simétricas/assimétricas, rotas atreladas a *AllowedIPs*).
- **SSL/TLS VPN:** (OpenVPN) Funcionamento via tun/tap interfaces.

> [!success] Atividade Prática
> Interligue duas instâncias Linux via interface WireGuard (`wg0`). Valide o túnel, extraia pacotes e comprove o encapsulamento seguro via inspeção.

### 4.3 🐧 Linux: Firewalls de Kernel (Netfilter)

- **Arquitetura Netfilter:** O motor base do kernel.
- **Abstração Lógica:** Chains (`INPUT`, `OUTPUT`, `FORWARD`) e Tabelas (`filter`, `nat`, `mangle`).
- **Ferramentas:** A transição do `iptables` para o `nftables`.
- **Wrappers:** `ufw` e `firewalld`.

> [!success] Atividade Prática
> Via `iptables` ou `nftables`, gere um ruleset com política padrão `DROP` para a chain `INPUT`, abrindo exceções apenas para as portas TCP 22 e TCP 80. Valide o bloqueio com testes do Nmap.

### 4.4 🌐 Redes: Segurança Perimetral (IDS/IPS)

- **Mecânismos de Detecção:** Assinatura (Rulesets) vs. Anomalia (Heurística).
- **Motores Corporativos:** Snort vs. Suricata.
- **Disposição na Topologia:** NIDS/NIPS (Rede) vs. HIDS (Host-based).

> [!success] Atividade Prática
> Instale o `Suricata` no modo IDS. Injete um arquivo `.pcap` contendo tráfego malicioso conhecido e processe-o analisando os alertas disparados nos logs de evento.

### 4.5 🐧 Linux: Auditoria de Logs

- **Daemons de Log:** `syslog` clássico vs. `journald` (binário).
- **Autenticação:** Inspeção rigorosa no `/var/log/auth.log` (Debian) ou `/var/log/secure` (RHEL).
- **Governança:** Política de retenção com `logrotate`.

> [!success] Atividade Prática
> Desenvolva um oneliner usando `grep` e `awk` no log de autenticação para extrair exclusivamente os IPs remotos que efetuaram tentativas fracassadas de login via SSH.

### 4.6 🌐 Redes: Hardening de Dispositivos

- **Desativação de Legado:** Remoção completa de Telnet e interfaces web sem criptografia.
- **Gerência Segura:** Acesso exclusivo via SSH com credenciais complexas e banners de aviso legal (Legal Banners).
- **Monitoramento Seguro:** Depreciação do SNMPv1/v2c em prol do SNMPv3 (Autenticado e Criptografado).

> [!success] Atividade Prática
> Emulando um ambiente crítico de rede, aplique as diretrizes CIS Benchmarks num roteador da sua topologia, mitigando credenciais padrão e portas de gerenciamento abertas ao público.

---

## Fase 5 — Deep Dive em Protocolos de Aplicação

Domínio cirúrgico das portas e mecanismos operacionais dos protocolos de alto nível.

| Protocolo | Porta(s) | Escopo e Mecanismo de Ação |
| :--- | :--- | :--- |
| **HTTP / HTTPS** | `80`, `443` TCP | Métodos HTTP, Headers, Status Codes (1xx a 5xx), Handshake TLS. |
| **FTP / SFTP** | `21`, `22` TCP | FTP Ativo vs. Passivo. Distinção clara de SFTP (SSH Subsystem) vs. FTPS (TLS). |
| **SMTP / POP3 / IMAP** | `25/587`, `110`, `143` | SMTP (Envio), POP3 (Baixa/Deleta local), IMAP (Sincroniza estrutura do servidor). |
| **TLS / SSL** | `443` (Associação) | Handshake matemático, infraestrutura PKI (Cadeia de CAs) e Cifras. |
| **SSH** | `22` TCP | Autenticação por chaves, túneis seguros de portas. |
| **SNMP** | `161/162` UDP | Polling (161) e Traps (162). Impacto do SNMPv3. |
| **NTP** | `123` UDP | Sincronia temporal — Crítico para carimbos de Logs e integração Kerberos. |
| **SMB / CIFS** | `445` TCP | File sharing (Samba), vetores comuns de exploração lateral (NTLM). |
| **LDAP** | `389`, `636` TCP | Protocolo base para consultas ao AD (Estruturas CN, OU, DC). |
| **Kerberos** | `88` TCP/UDP | Autenticação por tickets em domínios corporativos (TGT, TGS). |
| **RADIUS/TACACS+**| `1812`, `49` | Protocolos AAA (Authentication, Authorization, Accounting) para gerência de redes. |
| **Syslog** | `514` UDP/TCP | Encaminhamento centralizado de eventos. |
| **RDP** | `3389` TCP | Protocolo gráfico (Microsoft), hardening obrigatório (NLA). |
| **BGP** | `179` TCP | (Conceitual) Protocolo EGP que interliga Autonomous Systems na internet global. |

---

## Fase Final — O Teste Final (TCC Técnico)

Validação absoluta de habilidades envolvendo Redes, Linux e Automação de Segurança:

> [!success] O Projeto Prático
> Desenvolva, do zero, um shell script atuando como motor de contenção. O sistema deve:
> 1. Analisar ciclicamente o arquivo de log de segurança do Linux.
> 2. Mapear variáveis de IPs que causaram mais de 5 falhas no serviço SSH.
> 3. Disparar uma regra dinâmica via CLI no `iptables/nftables` enviando o IP agressor para `DROP`.
> 4. Alimentar um log de bloqueio personalizado (com Timestamp, IP e razão).
> 5. Estar configurado no `cron` para execução autônoma a cada 5 minutos.
>
> **Parabéns, você arquitetou um *Fail2Ban* caseiro do zero.**

> [!warning] Desafio Extra (Nível Analista de Infra)
> Utilize sua máquina local para provisionar no VirtualBox/GNS3 uma arquitetura em sandbox: um servidor de infraestrutura (DNS+DHCP), operando atrás de um roteador fortificado, fechando túnel WireGuard com um endpoint remoto, possuindo segmentação de firewall Netfilter, sob monitoramento do NIDS Suricata. Atestar e redigir o relatório técnico do ambiente corporativo homologado.