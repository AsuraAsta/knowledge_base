
# 🎛️ Servidor - Instalação e Uso do Cockpit (Debian/Ubuntu)

> [!info] O Painel de Controle do Sysadmin
> O Cockpit é uma interface web oficial e levíssima para gerenciar servidores Linux de forma visual e remota. Ideal para quem trabalha com suporte, administração de sistemas e quer um dashboard em tempo real sem precisar instalar o monstro do Zabbix no homelab.

## 📦 Fase 1 — Instalação e Ativação do Serviço

Atualize os repositórios do seu Debian/Ubuntu e instale o pacote principal:
```bash
sudo apt update
sudo apt install cockpit -y
```

Inicie e habilite o serviço:
```bash
sudo systemctl enable --now cockpit.socket
```
*(O atalho `--now` é coisa linda de Sysadmin preguiçoso: ele já dá o `start` no serviço agora e ao mesmo tempo dá o `enable` pra garantir que o Cockpit suba automaticamente quando o servidor for reiniciado).*

---

## 🛡️ Fase 2 — Liberando a Parede de Fogo
O Cockpit utiliza a porta `9090`. Precisamos abrir a porta no UFW para aceitar conexões TCP:
```bash
sudo ufw allow 9090/tcp