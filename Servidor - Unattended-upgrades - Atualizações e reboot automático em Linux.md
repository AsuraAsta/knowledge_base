
# ⚙️ Servidor - Unattended-upgrades e Resumo da Fortaleza

> [!info] O Fim da Linha (Por enquanto)
> Este é o resumo da jornada completa do homelab: de uma "casa de campo" aberta a qualquer um, para uma Fortaleza de Engenharia — com isolamento, segurança de acesso, defesa ativa e resiliência automática.

## 🧠 Resumo Conceitual
Transformamos a máquina Debian (que antes era uma porta aberta para qualquer bot chinês) em uma fortaleza. A lógica aplicada aqui se chama **Hardening (Endurecimento)**.

Não focamos apenas em "fazer funcionar" (coisa de estagiário de suporte). Focamos em Segurança, Persistência e Manutenibilidade:

*   **Isolamento via Docker**: Paramos de sujar o sistema operacional com binários espalhados. Tudo o que roda, roda em contêineres efêmeros. O Debian base agora só serve para rodar o motor do Docker.
*   **Segurança de Acesso (SSH Hardening)**: Cortamos a possibilidade de invasão por força bruta removendo a autenticação por senha, forçando o uso de chaves criptográficas assimétricas.
*   **Defesa Ativa (Fail2Ban)**: Instalamos um segurança que vigia os logs em tempo real e bane automaticamente qualquer IP que tente forçar a porta.
*   **Resiliência (Auto-Update)**: Configuramos um "mecânico" invisível que cuida da saúde do sistema, baixando vacinas de segurança e reiniciando o servidor de madrugada, sem você precisar se preocupar com vulnerabilidades Zero-Day.

---

## 🏗️ Tutorial Passo a Passo (O Guia Definitivo)

### 1. Hardening do SSH (O Fim das Senhas)
> [!target] Objetivo
> Bloquear tentativas de login por senha e forçar uso de chaves.

Edite a diretiva `PasswordAuthentication` para `no`:
```bash
sudo nano /etc/ssh/sshd_config
```

Aplique a nova regra de segurança proibindo logins por senha:
```bash
sudo systemctl restart ssh
```

### 2. Defesa Ativa com Fail2Ban
> [!target] Objetivo
> Banir automaticamente IPs que tentam força bruta na porta SSH.

Instale o atirador de elite no servidor:
```bash
sudo apt update && sudo apt install fail2ban -y
```

Crie o arquivo de configuração seguro e persistente:
```bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

Configure a seção `[sshd]` com a sua porta customizada e as regras de banimento (`maxretry`, `bantime`):
```bash
sudo nano /etc/fail2ban/jail.local
```

Ative e automatize o serviço para ligar junto com o servidor no boot:
```bash
sudo systemctl restart fail2ban && sudo systemctl enable fail2ban
```

> [!link] Nota Relacionada
> Para os detalhes e a tabela de munição completa: [[Servidor - Segurança: Hardening de SSH e Defesa Ativa (Fail2Ban)]]

### 3. Automação de Segurança (Unattended-Upgrades)
> [!target] Objetivo
> Instalar patches de segurança e reiniciar automaticamente às 03h00.

Instale o mecânico de atualizações automáticas:
```bash
sudo apt install unattended-upgrades apt-listchanges -y
```

Conceda permissão de administrador ao serviço para rodar atualizações:
```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```

Ative `Automatic-Reboot "true"` e defina o horário em `Automatic-Reboot-Time "03:00"`:
```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

### 4. Deploy de Banco de Dados (Docker Compose Seguro)
> [!target] Objetivo
> Subir o PostgreSQL isolado na rede e com persistência de dados.

Entre no diretório do projeto:
```bash
cd ~/docker/postgres
```

Orquestre o contêiner, mapeando o IP da LAN (Bind) e o volume persistente para evitar perda de dados:
```bash
docker compose up -d
```

> [!success] STATUS: INFRAESTRUTURA DE AÇO
> Homelab isolado em contêineres, sem login por senha, com banimento automático de invasores e patches de segurança instalando sozinhos de madrugada.