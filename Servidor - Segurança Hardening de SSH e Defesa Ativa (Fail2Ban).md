
# 🛡️ Servidor - Hardening de SSH e Defesa Ativa (Fail2Ban)

> [!info] A Fortaleza e o Atirador de Elite
> Hardening de SSH fecha a porta de entrada por senha, deixando só chaves criptográficas. Fail2Ban é a defesa ativa que bane automaticamente IPs que insistem em tentar invadir. Juntas, essas duas camadas blindam o seu servidor Debian.

## 🧠 1. O Conceito

Qualquer servidor conectado na internet (ou que um dia será exposto) sofre ataques 24 horas por dia. Robôs chineses e russos ficam escaneando IPs aleatórios tentando achar portas abertas para realizar **Ataques de Força Bruta** (*Brute Force*) — chutar usuários e senhas milhares de vezes por segundo até acertar.

Para defender o servidor, construímos duas camadas impenetráveis:

*   **🔐 Defesa Passiva (O Fim das Senhas)**: Senhas são vulneráveis. Chaves criptográficas não. Vamos ao núcleo do serviço de acesso (SSH) e desativamos completamente a opção de usar senha de texto (`PasswordAuthentication no`). O servidor não diz mais "senha incorreta" — ele encerra a conexão na cara do bot dizendo *"você não tem a chave, vá pro inferno"*.
*   **🎯 Defesa Ativa (Fail2Ban, o Atirador no Telhado)**: Mesmo sem conseguir entrar, os bots ficam batendo na porta, gerando logs inúteis e gastando CPU. O Fail2Ban lê esses logs em tempo real. Se ele vir um IP errar a entrada 3 vezes seguidas, cria uma regra no Firewall bloqueando (`Drop`) aquele IP. O bot toma um ban temporário (ex: 24h) e o servidor tem paz.

## 🏗️ 2. A Arquitetura: Arquivos de Configuração

Sysadmins de verdade não dão cliques em botões. Eles editam arquivos de configuração de *daemons* (serviços de segundo plano).

*   **OpenSSH (`sshd_config`)**: O arquivo que dita as regras de entrada da casa.
*   **Fail2Ban (`jail.local`)**: Trabalha no formato INI, dividindo as configurações em "Prisões" (*Jails*) usando cabeçalhos como `[sshd]`.

> [!danger] REGRA DE OURO DO LINUX
> **NUNCA** edite um arquivo `.conf` original de um pacote — ele será apagado numa atualização do APT. Sempre faça uma cópia e crie um `.local` ou use um diretório `.d/`, que atua como uma "camada superior" que sobrescreve o original com segurança.

---

## 🛠️ 3. O Tutorial para Símios

Copie e cole os comandos no terminal, mas **leia** o que cada um faz para não dar branco na próxima vez.

### Fase 1 — Blindando o SSH (Matando a Senha)
*(Este passo presume que as chaves Ed25519 já foram configuradas e testadas!)*

Abre o arquivo de configuração do mestre do SSH como administrador:
```bash
sudo nano /etc/ssh/sshd_config
```
É aqui que a linha `#PasswordAuthentication yes` vira `PasswordAuthentication no` (remova o `#` para ativar o comando).

Dá um tapa na nuca do serviço para ele ler o arquivo novo:
```bash
sudo systemctl restart ssh
```

### Fase 2 — Recrutando o Fail2Ban (O Atirador)

Atualiza a lista do Debian e instala o Fail2Ban:
```bash
sudo apt update && sudo apt install fail2ban -y
```

Faz a cópia exata do arquivo original para criar o arquivo `.local` seguro:
```bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

Abre o arquivo de prisão customizado para colocar a munição na seção `[sshd]`:
```bash
sudo nano /etc/fail2ban/jail.local
```

**Tabela de Munição (O que colocar dentro de `[sshd]`):**

| Parâmetro | Função |
| :--- | :--- |
| `enabled = true` | Liga esta prisão específica. |
| `port = 49022` | Avisa ao Fail2Ban em qual porta o SSH está rodando (Mude se for a padrão 22). |
| `logpath / backend` | `%(sshd_log)s` e `%(sshd_backend)s` — dizem ao atirador onde ler as fofocas do sistema. |
| `maxretry = 3` | Número de tentativas falhas antes do banimento. |
| `bantime = 86400` | Tempo da punição em segundos (86400 = 24 horas). |
| `findtime = 600` | Janela de tempo em segundos (ex: 3 erros em 10 minutos). |

### Fase 3 — Aplicando e Auditando as Punições

Configura o sistema operacional para ligar o Fail2Ban automaticamente no boot:
```bash
sudo systemctl enable fail2ban
```

Faz o Fail2Ban ler o `.local` novo e posicionar as armas:
```bash
sudo systemctl restart fail2ban
```

Audita o status geral (quantas prisões estão ativas):
```bash
sudo fail2ban-client status
```

Audita a prisão específica do SSH (quantos IPs tentaram entrar e quantos foram banidos pro buraco negro do Firewall):
```bash
sudo fail2ban-client status sshd
```

> [!success] STATUS DE BLINDAGEM: MÁXIMO
> Com isso, o servidor fica com duas camadas: sem senha (só chave) e banimento automático na cara de quem insiste em bater na porta.