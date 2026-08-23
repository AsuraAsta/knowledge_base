# 🛡️ Servidor — Hardening de SSH e Defesa Ativa (Fail2Ban)

> [!info] A Fortaleza e o Atirador de Elite
> Hardening de SSH fecha a porta de entrada por senha, deixando só chaves criptográficas. Fail2Ban é a defesa ativa que bane automaticamente IPs que insistem em tentar invadir. Juntas, essas duas camadas blindam o servidor Ubuntu deste homelab.

## 🧠 1. O Conceito

Qualquer servidor conectado na internet (ou que um dia será exposto) sofre ataques 24 horas por dia. Bots ficam escaneando IPs aleatórios tentando achar portas abertas para realizar **Ataques de Força Bruta** (*Brute Force*) — chutar usuários e senhas milhares de vezes até acertar.

Duas camadas de defesa se complementam aqui:

- **🔐 Defesa Passiva (O Fim das Senhas)**: Senhas são vulneráveis. Chaves criptográficas não. Desativamos completamente a opção de autenticação por senha (`PasswordAuthentication no`). O servidor não diz mais "senha incorreta" — ele encerra a conexão sem nem oferecer esse caminho.
- **🎯 Defesa Ativa (Fail2Ban)**: Mesmo sem conseguir entrar, bots ficam gerando logs e gastando recursos. O Fail2Ban lê esses logs em tempo real e, ao detectar tentativas repetidas de um mesmo IP, instrui o firewall a bloqueá-lo temporariamente.

## 🏗️ 2. A Arquitetura: Arquivos de Configuração

- **OpenSSH (`sshd_config`)**: define as regras de autenticação do serviço SSH.
- **Fail2Ban (`jail.local`)**: formato INI, organizado em "prisões" (*jails*), como `[sshd]`.
- **UFW**: já configurado neste servidor como firewall front-end — o Fail2Ban precisa ser instruído a atuar **através dele**, não por conta própria.

> [!danger] Regra de ouro do Linux
> **Nunca** edite um arquivo `.conf` original de um pacote — ele é sobrescrito em atualizações. Sempre crie um `.local` correspondente, que atua como camada de override sobre o original.

> [!warning] Sobre copiar o `jail.conf` inteiro
> Uma prática comum, porém **desaconselhada pela própria documentação do Fail2Ban**, é copiar o `jail.conf` inteiro para `jail.local`. Isso transforma o `.local` numa cópia estática que diverge do original a cada atualização do pacote — você perde novos jails, novos parâmetros de segurança e correções que o mantenedor adicionar no futuro. O `jail.local` deve conter **apenas os parâmetros que você está sobrescrevendo**, não o arquivo inteiro.

---

## 🛠️ 3. Tutorial

### Fase 1 — Blindando o SSH (Matando a Senha)

*(Este passo presume que as chaves Ed25519 já foram configuradas e testadas em todos os dispositivos que precisam de acesso.)*

```bash
sudo nano /etc/ssh/sshd_config
```

Localize `#PasswordAuthentication yes` e altere para:

```ini
PasswordAuthentication no
```

> [!danger] Não feche a sessão atual antes de validar
> Antes de reiniciar o serviço, abra um **segundo terminal** e confirme que consegue logar via chave (`ssh -p 49022 usuario@ip`). Só reinicie o SSH depois dessa confirmação. Se a chave falhar e a senha já estiver desativada, o acesso remoto é perdido até intervenção física no servidor.

```bash
sudo systemctl restart ssh
```

### Fase 2 — Instalando o Fail2Ban

```bash
sudo apt update && sudo apt install fail2ban -y
```

Cria o arquivo de override **do zero**, contendo apenas as configurações desejadas — não copie o `jail.conf` original:

```bash
sudo nano /etc/fail2ban/jail.local
```

Conteúdo do arquivo:

```ini
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1 192.168.2.0/24
bantime  = 86400
findtime = 600
maxretry = 3
banaction = ufw
banaction_allports = ufw

[sshd]
enabled = true
port    = 49022
logpath = %(sshd_log)s
backend = %(sshd_backend)s
```

**Tabela de referência dos parâmetros:**

| Parâmetro | Seção | Função |
| :--- | :--- | :--- |
| `ignoreip` | `[DEFAULT]` | IPs/sub-redes que o Fail2Ban nunca bane, mesmo errando o limite — evita autoexclusão durante testes ou uso normal da LAN |
| `banaction` / `banaction_allports` | `[DEFAULT]` | Define que o banimento é feito **via UFW**, e não via `iptables` puro. Sem isso, o Fail2Ban cria regras de firewall paralelas às do UFW, gerando ordenação inconsistente e dificultando auditoria |
| `bantime` | `[DEFAULT]` | Duração da punição em segundos (`86400` = 24h) |
| `findtime` | `[DEFAULT]` | Janela de tempo para contar as tentativas (`600` = 10 min) |
| `maxretry` | `[DEFAULT]` | Tentativas falhas permitidas antes do banimento |
| `enabled` | `[sshd]` | Liga esta prisão específica |
| `port` | `[sshd]` | Porta real do SSH neste servidor — **49022**, não a padrão 22 |
| `logpath` / `backend` | `[sshd]` | Herdam os valores padrão do Fail2Ban (`%(sshd_log)s`, `%(sshd_backend)s`) |

> [!warning] Verificação de log necessária em Ubuntu moderno
> Instalações recentes do Ubuntu podem não manter `/var/log/auth.log` tradicional caso o `rsyslog` não esteja instalado, dependendo apenas do `journald`. Confirme antes de prosseguir:
> ```bash
> test -f /var/log/auth.log && echo "arquivo existe" || echo "usar backend systemd"
> ```
> Se o arquivo não existir, defina `backend = systemd` explicitamente na seção `[sshd]` para que o Fail2Ban leia direto do journal.

### Fase 3 — Aplicando e Auditando

```bash
sudo systemctl enable fail2ban
sudo systemctl restart fail2ban
```

Antes de considerar concluído, valida a sintaxe do arquivo:

```bash
sudo fail2ban-client -d
```

Audita o status geral:

```bash
sudo fail2ban-client status
```

Audita a prisão específica do SSH:

```bash
sudo fail2ban-client status sshd
```

### Fase 4 — Teste Real (Opcional, mas Recomendado)

De outra máquina/rede (não a que está em `ignoreip`), tente conectar via SSH com usuário/senha inválidos repetidamente até ultrapassar `maxretry`. Depois confirme o banimento:

```bash
sudo fail2ban-client status sshd
```

Para reverter um banimento manual (ex.: você mesmo se testou de um IP não protegido por engano):

```bash
sudo fail2ban-client set sshd unbanip <IP_BANIDO>
```

> [!success] Status de Blindagem: Máximo
> Com isso, o servidor opera com autenticação exclusivamente por chave e banimento automático via UFW para tentativas de força bruta — as duas camadas trabalhando de forma coordenada, sem regras de firewall conflitantes.