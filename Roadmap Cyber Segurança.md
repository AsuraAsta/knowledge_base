

# 🌐 1. Redes de Computadores (O Pilar Principal)

## 🔌 1.1 Fundamentos Físicos e Comunicação Básica

- **1.1.1 O que é uma rede e transmissão de dados:** Entenda como informações são transformadas em bits (0 e 1) e trafegam via cabos de cobre, fibra óptica ou ondas de rádio.
- **1.1.2 Dispositivos essenciais de rede:** Diferencie exatamente o papel da placa de rede (NIC), switch (rede local), roteador (interligação de redes) e ponto de acesso (Wi-Fi).
- **1.1.3 Endereço físico (MAC) e tipos de rede:** Aprenda o que é o endereço MAC gravado no hardware e a diferença estrutural entre LAN (rede local) e WAN (internet).

## 🧩 1.2 Arquitetura de Rede: Modelos OSI e TCP/IP

- **1.2.1 O Modelo OSI (7 camadas):** Compreenda a função de cada camada (Física, Enlace, Rede, Transporte, Sessão, Apresentação e Aplicação) como mapa mental para diagnóstico e ataque.
- **1.2.2 O Modelo TCP/IP (4 camadas):** Entenda como a internet realmente opera na prática (Acesso à Rede, Internet, Transporte e Aplicação) e como ela se mapeia ao OSI.
- **1.2.3 Encapsulamento e desencapsulamento:** Acompanhe passo a passo como um dado recebe cabeçalhos (segmento, pacote, quadro) ao sair do ponto A e os perde ao chegar no ponto B.

## 🌐 1.3 Endereçamento IP e Sub-redes (CIDR)

- **1.3.1 Binário e estrutura do IPv4:** Aprenda a converter decimal para binário e entenda os 4 octetos (32 bits) que compõem um endereço IPv4.
- **1.3.2 IPs privados, públicos e reservados:** Diferencie faixas locais (RFC 1918: `10.x`, `172.16.x`, `192.168.x`), endereços roteáveis na internet e o endereço de loopback (`127.0.0.1`).
- **1.3.3 Máscara de sub-rede e notação CIDR:** Calcule na mão o endereço de rede, broadcast e faixa de hosts úteis usando prefixos como `/24`, `/16` e `/28`.

## 🔄 1.4 Camada de Transporte e Protocolos Essenciais

- **1.4.1 Portas lógicas e Sockets:** Entenda como um único IP executa múltiplos serviços simultâneos usando portas (0 a 65535) e decore as portas críticas (22, 53, 80, 443, 445, 3389).
- **1.4.2 TCP vs. UDP:** Domine o _Three-Way Handshake_ (`SYN`, `SYN-ACK`, `ACK`), controle de fluxo e flags do TCP em contraste com a velocidade sem conexão do UDP.
- **1.4.3 ARP e DHCP (A rede local funcionando):** Veja como o ARP traduz IP em MAC na LAN e como o processo DORA do DHCP entrega IP, máscara, gateway e DNS automaticamente.
- **1.4.4 DNS (A agenda da internet):** Entenda a resolução recursiva e iterativa, servidores autoritativos e os registros principais (`A`, `AAAA`, `CNAME`, `MX`, `TXT`, `PTR`).
- **1.4.5 HTTP e HTTPS:** Analise a anatomia real de requisições e respostas web (métodos `GET`/`POST`, cabeçalhos, cookies, corpo e códigos de status como `200`, `301`, `403`, `404`, `500`).
- **1.4.6 ICMP:** Entenda como mensagens de diagnóstico funcionam por trás dos comandos `ping` e `traceroute`.

## 🧭 1.5 Roteamento, NAT e VPNs

- **1.5.1 Roteamento e Gateway Padrão:** Entenda como uma máquina consulta a tabela de roteamento para decidir se entrega o pacote direto na LAN ou envia ao roteador (salto a salto com TTL).
- **1.5.2 NAT e PAT (Port Forwarding):** Compreenda como dezenas de dispositivos privados compartilham um único IP público e como o redirecionamento de portas expõe serviços internos.
- **1.5.3 VPNs e Tunelamento:** Aprenda como túneis criptografados (WireGuard, OpenVPN, IPsec) encapsulam pacotes para criar redes privadas sobre a internet pública.

## 🔍 1.6 Análise Prática de Tráfego e Pacotes

- **1.6.1 Captura no terminal com `tcpdump`:** Aprenda a capturar tráfego em interfaces específicas, filtrar por IP/porta/protocolo e salvar arquivos `.pcap`.
- **1.6.2 Inspeção visual com Wireshark:** Domine filtros de exibição (`ip.addr`, `tcp.port`, `dns`, `http`), reconstrução de fluxos (_Follow TCP Stream_) e identificação de tráfego em texto claro.

## 📚 Aprofundamento e Prática

1. **Materiais gratuitos:**
    - **YouTube (PT-BR):** _Curso em Vídeo — Redes de Computadores_ (Gustavo Guanabara) para sair do zero absoluto.
    - **YouTube (EN):** _Professor Messer — CompTIA Network+ (N10-009)_ para profundidade técnica sem enrolação; playlist _You Suck at Subnetting_ (NetworkChuck) para destravar CIDR; canal _Chris Greer_ para leitura prática de Wireshark.
    - **Guias e Documentação:** _Beej's Guide to Network Concepts_ e a documentação oficial de _Display Filters_ do Wireshark.
2. **Exercício prático (Homelab / Educacional):**
    - Suba um container Nginx simples com Docker Compose no seu Homelab expondo a porta HTTP local. Acesse o serviço pelo navegador enquanto captura o tráfego na interface de rede com `tcpdump -i any port 80 -w captura.pcap`. Abra o `.pcap` no Wireshark, localize o _3-Way Handshake_ do TCP, a requisição `GET /` em texto claro e o fechamento `FIN-ACK`. Em paralelo, conclua o módulo gratuito _Network Fundamentals_ na trilha _Pre Security_ do TryHackMe.

---

# 🖥️ 2. Sistemas Operacionais (Linux e Windows)

## ⚙️ 2.1 Fundamentos de Sistemas Operacionais (Do Zero)

- **2.1.1 O que é um Sistema Operacional:** Entenda como o SO gerencia CPU, memória RAM, disco e periféricos como intermediário entre hardware e programas.
- **2.1.2 Kernel Space vs. User Space:** Compreenda a divisão de privilégios entre o núcleo do sistema (Kernel) e as aplicações comuns, e o que são chamadas de sistema (_syscalls_).
- **2.1.3 Processos, Threads e Serviços:** Aprenda o que é um processo em execução (PID), como programas ficam rodando em segundo plano (_daemons_/serviços) e o conceito de virtualização vs. containers.

## 🐧 2.2 Linux para Infraestrutura e Segurança

- **2.2.1 Fundamentos do Terminal e Shell:** Aprenda a navegar sem interface gráfica (`pwd`, `ls`, `cd`, `cp`, `mv`, `rm`), ler arquivos (`cat`, `less`, `head`, `tail`) e usar redirecionamentos (`|`, `>`, `>>`).
- **2.2.2 Hierarquia do Sistema de Arquivos (FHS):** Saiba exatamente o que vive em `/etc` (configurações), `/var` (logs/dados variáveis), `/home`, `/root`, `/bin`, `/tmp` e `/proc` (estado do kernel/processos).
- **2.2.3 Usuários, Grupos e Permissões:** Domine `/etc/passwd`, `/etc/shadow`, permissões `rwx` (notação simbólica e octal), `chmod`, `chown`, `sudo` e permissões especiais (`SUID`, `SGID`, `Sticky Bit`).
- **2.2.4 Gerenciamento de Processos e Recursos:** Monitore e controle o sistema em tempo real usando `ps aux`, `top`/`htop`, `ss -tulpn` (portas abertas) e envio de sinais com `kill`.
- **2.2.5 Gerenciamento de Serviços com `systemd`:** Controle serviços (`start`, `stop`, `enable`, `status`), entenda arquivos `.service` e consulte eventos do sistema com `journalctl`.
- **2.2.6 Localização e Leitura de Logs:** Aprenda a auditar `/var/log/auth.log` (autenticações e SSH), `/var/log/syslog`, logs de servidores web e `dmesg` (mensagens do kernel).
- **2.2.7 Fundamentos de Bash Scripting:** Crie rotinas simples combinando comandos do shell, variáveis, argumentos (`$1`), estruturas de decisão e execução via `chmod +x`.
- **2.2.8 Firewall no Linux (`ufw`, `iptables` e `nftables`):** Entenda cadeias (`INPUT`, `OUTPUT`, `FORWARD`), políticas padrão (_default deny_) e crie regras filtrando tráfego por IP, porta e estado da conexão.
- **Gerenciamento de Pacotes e Discos no Linux:** Inclua **`apt`/`pacman`**, **`df -h`, `du -sh`, `lsblk` e `mount`** (para você não formatar o SSD errado de novo quando for montar partição no Mint).

## 🪟 2.3 Windows em Ambiente Corporativo

- **2.3.1 Arquitetura Básica do Windows:** Entenda o sistema de arquivos NTFS, permissões ACL (listas de controle de acesso), Gerenciador de Serviços (`services.msc`) e o Visualizador de Eventos (_Event Viewer_ — logs de Security, System e Application).
- **2.3.2 Active Directory (AD) do Zero:** Compreenda o modelo de rede corporativa centralizada: Controladores de Domínio (DC), Domínios, Florestas, Unidades Organizacionais (OUs), usuários, grupos e o protocolo LDAP.
- **2.3.3 GPOs (Group Policy Objects):** Entenda como administradores aplicam configurações de segurança, bloqueios e scripts em massa para centenas de máquinas simultaneamente e como funciona a herança de políticas.
- **2.3.4 Autenticação Windows (Kerberos e NTLM):** Aprenda passo a passo a emissão de tickets no Kerberos (AS-REQ, TGT, TGS) e entenda por que o NTLM (autenticação desafio-resposta baseada em hash) é legado e alvo frequente de ataques.
- **2.3.5 Registro do Windows:** Navegue pelas colmeias principais (`HKLM`, `HKCU`) para entender onde configurações do sistema e chaves de inicialização automática (usadas em persistência) são armazenadas.
- **2.3.6 Fundamentos de PowerShell:** Domine a estrutura Verbo-Substantivo dos cmdlets (`Get-Process`, `Get-Service`, `Get-WinEvent`, `Get-NetTCPConnection`), o pipeline baseado em objetos e políticas de execução (_ExecutionPolicy_).

## 📚 Aprofundamento e Prática

1. **Materiais gratuitos:**
    - **Linux:** _Linux Journey_ (guia interativo do zero), _OverTheWire: Bandit_ (wargame obrigatório de terminal), canal _DebXP_ (Blau Araujo) no YouTube e _Arch Wiki_ (referência técnica definitiva para `systemd` e firewalls).
    - **Windows e AD:** Canal _John Savill's Technical Training_ no YouTube (vídeos conceituais de Active Directory, Kerberos e PowerShell), documentação oficial no _Microsoft Learn_ e salas _Windows Fundamentals_ e _Active Directory Basics_ no TryHackMe.
2. **Exercício prático (Homelab / Educacional):**
    - **Linux:** Zere do nível 0 ao 20 do wargame _OverTheWire: Bandit_ usando apenas terminal SSH. Em seguida, no seu Homelab com Docker Compose, suba um container Ubuntu/Debian, crie dois usuários de grupos diferentes, restrinja diretórios com `chmod`/`chown`, configure um serviço simples e bloqueie portas desnecessárias no host com `ufw` (garantindo que a regra do seu SSH esteja liberada antes de ativar).
    - **Windows/AD:** Execute os laboratórios práticos _Windows Fundamentals 1-3_ e _Active Directory Basics_ no TryHackMe (usando máquinas na nuvem do próprio laboratório para inspecionar Event Viewer, Registro, usuários no AD e comandos PowerShell sem sobrecarregar hardware local com VMs).

---

# 🗄️ 3. Banco de Dados e SQL

## 🗃️ 3.1 Fundamentos de Bancos de Dados Relacionais (Do Zero)

- **3.1.1 O que é um Banco de Dados e um SGBD:** Entenda por que sistemas reais não salvam dados críticos em planilhas ou arquivos de texto e o papel de SGBDs como PostgreSQL e MySQL.
- **3.1.2 Estrutura Relacional:** Domine os conceitos de tabelas, colunas (atributos), linhas (registros) e tipos de dados básicos (inteiros, strings `VARCHAR`, datas e booleanos).
- **3.1.3 Chaves e Relacionamentos:** Entenda como a Chave Primária (`PRIMARY KEY`) identifica unicamente um registro e como a Chave Estrangeira (`FOREIGN KEY`) conecta tabelas (relacionamentos 1:1, 1:N e N:N).

## ⌨️ 3.2 Linguagem SQL na Prática

- **3.2.1 Definição de Estrutura (DDL):** Aprenda a criar, alterar e remover bancos e tabelas com `CREATE`, `ALTER` e `DROP`.
- **3.2.2 Manipulação e Consulta de Dados (DML):** Domine o CRUD essencial (`INSERT`, `SELECT`, `UPDATE`, `DELETE`) e a cláusula `LIMIT`.
- **3.2.3 Filtragem e Lógica Booleana (Base para SQLi):** Use `WHERE`, operadores lógicos (`AND`, `OR`, `NOT`), correspondência de padrões (`LIKE`), ordenação (`ORDER BY`) e comentários SQL (`--`, `/* */`) entendendo como o banco avalia expressões verdadeiras e falsas.
- **3.2.4 Junções e União de Resultados:** Aprenda a cruzar dados entre tabelas com `INNER JOIN`/`LEFT JOIN` e, crucialmente, como o operador `UNION` combina resultados de consultas distintas (exigindo o mesmo número de colunas).
- **3.2.5 Metadados do Banco (`information_schema`):** Descubra onde o próprio banco guarda o catálogo com os nomes de todas as tabelas e colunas existentes.

## 🔐 3.3 Autenticação, Privilégios e Proteção de Dados

- **3.3.1 Usuários, Roles e Controle de Acesso:** Aprenda a criar contas separadas por aplicação e aplicar o Princípio do Menor Privilégio usando `GRANT` e `REVOKE` (nunca conectar a aplicação como `root`/`postgres`).
- **3.3.2 Conexão de Aplicações e Consultas Dinâmicas:** Entenda como um backend (ex.: site em Python/PHP) monta uma consulta SQL a partir do que o usuário digita em um formulário.
- **3.3.3 Prepared Statements (Consultas Parametrizadas):** Compreenda a diferença estrutural entre concatenar texto diretamente na query (vulnerável) e separar código SQL de dados do usuário (seguro).

## 📚 Aprofundamento e Prática

1. **Materiais gratuitos:**
    - **Interativo:** _SQLBolt_ (curso prático gratuito direto no navegador, do zero até `JOIN` e agregações).
    - **YouTube (PT-BR):** _Curso em Vídeo — MySQL_ (Gustavo Guanabara) para fundamentos relacionais e consultas básicas.
    - **Documentação:** Documentação oficial do _PostgreSQL_ (seções _The SQL Language_ e _Database Roles_).
2. **Exercício prático (Homelab):**
    - Suba um container PostgreSQL via Docker Compose no seu Homelab. Conecte-se via `psql`, crie um banco chamado `sistema_loja` com as tabelas `usuarios` (id, username, email, senha_hash) e `pedidos` (id, usuario_id, valor). Popule com dados fictícios, pratique `SELECT` com `WHERE`, `JOIN` e `UNION`, consulte o `information_schema.tables` e, por fim, crie uma role `app_leitura` que tenha permissão estrita apenas de `SELECT` na tabela `pedidos` (validando que `DELETE` e acesso à tabela `usuarios` são negados).

---

# 🧠 4. Lógica de Programação e Scripting

## 💡 4.1 Lógica de Programação (Do Zero Absoluto)

- **4.1.1 Algoritmos e Fluxo de Execução:** Aprenda a quebrar um problema grande em instruções sequenciais, determinísticas e executáveis por um computador.
- **4.1.2 Variáveis e Tipos de Dados:** Entenda como armazenar informações na memória usando strings (texto), inteiros, floats e booleanos (`True`/`False`).
- **4.1.3 Estruturas Condicionais:** Controle decisões no código usando operadores de comparação, operadores lógicos e blocos `if`, `elif` e `else`.
- **4.1.4 Laços de Repetição (Loops):** Automatize tarefas repetitivas percorrendo sequências ou condições com `for` e `while`.
- **4.1.5 Funções e Modularização:** Agrupe blocos de código reutilizáveis recebendo parâmetros de entrada e devolvendo valores de saída (`return`).

## 🐍 4.2 Python Prático para Automação e Segurança

- **4.2.1 Estruturas de Dados Essenciais:** Domine listas, tuplas, conjuntos (_sets_) e dicionários (`chave: valor`) para organizar dados extraídos de logs ou APIs.
- **4.2.2 Manipulação de Arquivos e Tratamento de Erros:** Leia, filtre e escreva arquivos `.txt`, `.csv` e `.json` usando `with open()` e evite que scripts quebrem usando `try`/`except`.
- **4.2.3 Expressões Regulares (`re`):** Extraia padrões específicos de textos caóticos (endereços IP, timestamps, e-mails, URLs) dentro de arquivos de log gigantes.
- **4.2.4 Interação com o Sistema e Rede:** Use os módulos `os`, `sys` e `subprocess` para interagir com o SO, `socket` para conexões TCP/UDP diretas e `requests` para automatizar requisições HTTP/HTTPS.

## ⌨️ 4.3 Scripting de Terminal (Bash e PowerShell)

- **4.3.1 Ferramentas Clássicas de Texto no Linux:** Domine `grep` (busca por padrão), `cut` (recorte de colunas), `awk` (processamento estruturado), `sed` (substituição), `sort` e `uniq -c` (contagem).
- **4.3.2 Automação e Agendamento:** Crie scripts executáveis em Bash (editados no `nano`) e automatize sua execução periódica usando `cron` (ou _Task Scheduler_ / scripts `.ps1` no Windows).

## 📜 4.4 Leitura e Auditoria de Código de Terceiros

- **4.4.1 Anatomia de Scripts e Exploits (PoCs):** Aprenda a ler código escrito por outras pessoas linha por linha para identificar variáveis de alvo (IP/porta), payloads enviados e chamadas perigosas ao sistema.
- **4.4.2 Regra de Segurança Operacional:** Desenvolva o hábito obrigatório de nunca executar um script da internet (GitHub/Exploit-DB) sem antes entender exatamente o que cada função faz.

## 📚 Aprofundamento e Prática

1. **Materiais gratuitos:**
    - **YouTube (PT-BR):** _Curso em Vídeo — Python 3 (Mundos 1, 2 e 3)_ para construir lógica de programação sólida do zero.
    - **Livro Online Gratuito:** _Automate the Boring Stuff with Python_ (Al Sweigart) — foco total em leitura de arquivos, regex e automação prática.
    - **Shell / PowerShell:** Playlist de Shell Script do canal _DebXP_ (YouTube) e guia oficial _PowerShell 101_ no Microsoft Learn.
2. **Exercício prático (Homelab):**
    - Crie um analisador de logs de força bruta em duas versões: primeiro uma _one-liner_ em Bash usando `grep`, `awk`, `sort` e `uniq -c` sobre um arquivo de log simulado (ou `/var/log/auth.log`) para listar os IPs com mais falhas de login; depois escreva um script em Python que leia o mesmo arquivo, use regex (`re`) para extrair os IPs, conte as tentativas em um dicionário e gere um relatório `.txt` listando apenas IPs com mais de 5 falhas.

---

# 🛡️ 5. Fundamentos de Segurança, Ataques e Defesas

## 🔰 5.1 Fundamentos de Cibersegurança (Do Zero)

- **5.1.1 Tríade CIA e Conceitos Nucleares:** Entenda Confidencialidade, Integridade e Disponibilidade, e diferencie com precisão ativo, ameaça, vulnerabilidade, exploit e risco.
- **5.1.2 Áreas de Atuação e Mentalidade:** Entenda o papel do **Red Team** (simulação ofensiva), **Blue Team** (detecção, defesa e resposta), **Purple Team** (colaboração) e o conceito de _Defesa em Profundidade_.
- **5.1.3 Metodologia de Ataque (Cyber Kill Chain / MITRE ATT&CK):** Compreenda o ciclo lógico de uma invasão real: reconhecimento, acesso inicial, execução, persistência, escalação de privilégio, movimentação lateral e exfiltração.

## 🔒 5.2 Criptografia Aplicada

- **5.2.1 Encoding vs. Hashing vs. Criptografia:** Nunca mais confunda Base64/Hex (apenas codificação reversível) com Hashing (função de mão única como SHA-256) ou criptografia real.
- **5.2.2 Armazenamento Seguro de Senhas:** Entenda por que MD5/SHA-1 são quebrados rapidamente, e como algoritmos lentos (bcrypt/Argon2) com _Salt_ protegem credenciais contra ataques de dicionário e _Rainbow Tables_.
- **5.2.3 Criptografia Simétrica e Assimétrica:** Diferencie a velocidade da chave única compartilhada (AES) da segurança do par chave pública/privada (RSA/ECC) usado em SSH e assinaturas digitais.
- **5.2.4 Certificados Digitais e Handshake TLS/SSL:** Junte tudo vendo como o navegador valida a identidade de um servidor via Autoridades Certificadoras (CA) e negocia chaves simétricas de sessão para proteger o HTTPS.

## 🪪 5.3 Controle de Acesso e Gestão de Identidades (IAM)

- **5.3.1 Modelo AAA:** Diferencie Autenticação (quem você é), Autorização (o que você pode fazer) e Auditoria/Accounting (o que você fez).
- **5.3.2 Modelos de Permissão e MFA:** Aplique Controle de Acesso Baseado em Função (RBAC), Princípio do Menor Privilégio e entenda como o MFA (TOTP, FIDO2) bloqueia o uso de senhas vazadas.
- **5.3.3 Sessões Web, Cookies e Tokens:** Entenda como aplicações mantêm o usuário logado usando _Session IDs_ (com flags `HttpOnly`, `Secure`, `SameSite`) e tokens JWT (estrutura Header, Payload, Signature).

## 🌍 5.4 Vulnerabilidades Web e Ataques Práticos (OWASP Top 10)

- **5.4.1 Reconhecimento e Proxy Interceptador:** Aprenda a enumerar serviços com `nmap` (entendendo scans TCP SYN/Connect) e interceptar/modificar requisições HTTP em tempo real com o **Burp Suite Community**.
- **5.4.2 Falhas de Injeção (SQLi e Command Injection):** Conecte os Pilares 2 e 3 explorando como entradas não sanitizadas alteram queries SQL (`' OR 1=1--`, `UNION SELECT`) ou executam comandos no SO, e como mitigar com _Prepared Statements_ e validação estrita.
- **5.4.3 Quebra de Controle de Acesso (IDOR e Escalação):** Entenda como manipular IDs ou parâmetros em requisições para acessar dados de outros usuários e como corrigir validando permissões sempre no servidor.
- **5.4.4 Cross-Site Scripting (XSS) e CSRF:** Compreenda a execução de JavaScript malicioso no navegador da vítima (XSS Refletido e Armazenado), o sequestro de ações autenticadas (CSRF) e defesas como _Output Encoding_, CSP e tokens anti-CSRF.
- **5.4.5 Falhas de Autenticação, SSRF e Misconfiguration:** Identifique ataques de força bruta/credential stuffing, manipulação de requisições do servidor (SSRF), painéis expostos e cabeçalhos de segurança ausentes.

## 📊 5.5 Análise de Logs, Monitoramento e Resposta a Incidentes (Blue Team)

- **5.5.1 Correlação de Logs e Telemetria:** Aprenda a cruzar pistas entre logs de firewall, servidor web, Linux (`/var/log`) e Windows (_Event IDs_ críticos como `4624` login com sucesso, `4625` falha de login e `4688` criação de processo).
- **5.5.2 Fundamentos de SIEM e Detecção de Ataques:** Entenda como um SIEM centraliza logs e como reconhecer assinaturas clássicas de ataque: varreduras de porta, ataques de força bruta, payloads de SQLi nos logs HTTP e conexões suspeitas de saída (_Reverse Shells_).
- **5.5.3 Ciclo de Resposta a Incidentes (NIST):** Domine as etapas práticas diante de um comprometimento: Preparação, Detecção e Análise, Contenção (isolar sem destruir evidências), Erradicação, Recuperação e Lições Aprendidas.
- **5.5.4 Hardening Prático:** Aplique defesa proativa fechando portas desnecessárias, desabilitando login `root` e senha no SSH (usando chaves assimétricas), mantendo patches em dia e segmentando redes/containers.

## 📚 Aprofundamento e Prática

1. **Materiais gratuitos:**
    - **Web Security (Padrão Ouro):** _PortSwigger Web Security Academy_ (teoria impecável + dezenas de laboratórios gratuitos interativos cobrindo todo o OWASP Top 10 e Burp Suite).
    - **YouTube (EN):** _Professor Messer — CompTIA Security+ (SY0-701)_ para fundamentos de segurança, IAM e resposta a incidentes; canal _Computerphile_ (vídeos sobre Hashing, Salting, AES, RSA e TLS).
    - **Documentação e Blue Team:** Documentação oficial do _OWASP Top 10_, _MITRE ATT&CK_ e laboratórios gratuitos da _LetsDefend_ / _TryHackMe_ (_Pre Security_, _SOC Level 1_ e _Jr Penetration Tester_).
2. **Exercício prático (Homelab — Ciclo Completo Red + Blue):**
    - Suba o container **OWASP Juice Shop** ou **DVWA** via Docker Compose no seu Homelab (acessível apenas na sua rede local).
    - **Lado Red:** Passe o tráfego pelo Burp Suite Community, identifique um formulário de login ou busca e execute na prática um **SQL Injection** e um **XSS**, observando exatamente o pacote HTTP trafegado.
    - **Lado Blue:** Acesse imediatamente os logs do container (`docker logs`) e do servidor web, identifique o padrão exato do payload que você acabou de disparar, escreva um pequeno script em Python (Pilar 4) para detectar essas tentativas no log e anote a correção exata no código/banco que eliminaria a vulnerabilidade.