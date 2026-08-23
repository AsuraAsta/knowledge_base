# 🏰 Servidor Homelab — Hardening Completo e Resumo da Fortaleza

> [!info] O Fim da Linha (Por Enquanto)
> Este documento resume a jornada completa de hardening do homelab: de uma máquina exposta a qualquer bot na internet, para uma infraestrutura com isolamento, segurança de acesso, defesa ativa e resiliência automática. Serve como índice de referência — os detalhes completos de cada etapa estão nas notas vinculadas.

## 🧠 Resumo Conceitual

O servidor Ubuntu 26.04 deste homelab passou por um processo de **Hardening** (Endurecimento), não apenas configuração básica. O foco não foi "fazer funcionar", mas sim três pilares:

- **Segurança**: reduzir a superfície de ataque exposta.
- **Persistência**: garantir que a configuração sobreviva a reinicializações e atualizações.
- **Manutenibilidade**: manter tudo documentado e passível de auditoria.

| Camada | O que resolve |
|---|---|
| Isolamento via Docker | Serviços rodam em contêineres efêmeros; o sistema operacional base fica limpo, servindo apenas como host do Docker |
| Segurança de Acesso (SSH Hardening) | Elimina autenticação por senha, forçando chaves criptográficas assimétricas (Ed25519) |
| Defesa Ativa (Fail2Ban) | Monitora logs em tempo real e bane automaticamente IPs que tentam força bruta |
| Resiliência (Auto-Update) | Aplica patches de segurança e reinicia o sistema em horário programado, sem intervenção manual |

---

## 🏗️ Tutorial Passo a Passo



### 1. Automação de Segurança (Unattended-Upgrades)

**Objetivo:** instalar patches de segurança automaticamente e reiniciar em horário programado.

```bash
sudo apt install unattended-upgrades apt-listchanges -y
```

Abre o assistente interativo que gera a configuração de ativação periódica (`/etc/apt/apt.conf.d/20auto-upgrades`):

```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```

Confirma que a ativação foi gravada corretamente:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Deve exibir:

```ini
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Edite o arquivo principal de comportamento:

```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

Localize e ajuste (removendo o `//` de comentário):

```ini
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "03:00";
```

> [!warning] Limpeza de kernels antigos
> Já que o SSD deste servidor tem histórico de ficar cheio, aproveite para garantir que essas duas linhas também estejam ativas no mesmo arquivo — elas removem kernels e dependências obsoletas automaticamente após cada atualização, evitando acúmulo silencioso de espaço em disco:
> ```ini
> Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
> Unattended-Upgrade::Remove-Unused-Dependencies "true";
> ```

> [!danger] Reboot automático e contêineres Docker
> Se `Automatic-Reboot` está ativo, o servidor **vai reiniciar sozinho** às 03h00 quando houver atualização que exija isso — e, junto, o daemon do Docker e todos os contêineres em execução também caem. Para que os serviços voltem sozinhos após o reboot, cada contêiner precisa ter a política de reinício configurada no `docker-compose.yml`:
> ```yaml
> restart: unless-stopped
> ```
> Sem isso, o servidor volta saudável às 03h00, mas todos os serviços em contêiner ficam parados até alguém notar e subir manualmente.

Teste manual (sem aplicar de verdade, só simulação):

```bash
sudo unattended-upgrade --dry-run --debug
```


> [!info] Sobre o bind de porta
> Fazer bind explícito no IP da LAN (`192.168.2.139:5432:5432`) em vez de deixar padrão (`5432:5432`, que equivale a `0.0.0.0:5432`) evita que o PostgreSQL fique acessível pela internet caso o UFW seja desativado por engano no futuro — é uma camada de defesa adicional, redundante com o firewall, não um substituto dele. A senha do banco deve vir de um arquivo `.env` fora do controle de versão (`.gitignore`), nunca hardcoded no `docker-compose.yml`.

---

## ✅ Status Atual da Infraestrutura

> [!success] Infraestrutura de Aço
> Homelab isolado em contêineres, sem login por senha, com banimento automático de invasores via Fail2Ban + UFW, e patches de segurança instalando-se sozinhos de madrugada com limpeza automática de kernels antigos.

## Próximos Passos Sugeridos

- Configurar timezone e sincronização NTP (`timedatectl`)
- Limite de tamanho do journald (`SystemMaxUse`)
- Monitoramento de saúde do SSD (`smartmontools`)