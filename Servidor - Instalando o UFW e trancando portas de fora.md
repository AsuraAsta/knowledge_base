
## 03. Arquitetura — O que cada um dos 5 comandos faz no Kernel

### 1. `sudo ufw default deny incoming` — Bloqueio total de entrada

Define a política padrão para tráfego que chega (incoming) como negar. Qualquer pacote de fora tentando iniciar conexão com o servidor é descartado silenciosamente, a menos que exista uma regra explícita permitindo.

### 2. `sudo ufw default allow outgoing` — Saída livre

Permite que o próprio servidor inicie conexões para fora (baixar pacotes com apt, puxar imagens Docker no Docker Hub, sincronizar relógio NTP e manter o túnel do Tailscale vivo).

### 3. `sudo ufw allow in on tailscale0` — Passe livre na VPN

Libera todo tráfego de entrada que vier especificamente pela placa de rede virtual tailscale0. Como só os seus dispositivos autenticados na sua conta têm acesso a essa interface, você consegue acessar SSH (porta 2244), CasaOS (80), Samba (445) e Jellyfin (8096) remotamente sem abrir porta por porta.

### 4. `sudo ufw allow from 192.168.0.0/16` — Acesso livre na sua LAN

Libera conexões vindas de qualquer dispositivo dentro da faixa privada da sua rede doméstica (192.168.0.0 até 192.168.255.255). É isso que garante que seu PC Windows, CachyOS e TV consigam usar o Samba e o CasaOS em velocidade máxima dentro de casa sem passar pela VPN. (Nota: o SSH continua inacessível na LAN porque ele nem sequer escuta no IP local — lembra do ListenAddress?)

### 5. `sudo ufw enable` — Ativação em tempo real

Carrega todas essas regras no kernel e configura o serviço para iniciar automaticamente toda vez que o servidor reiniciar.




# 🛡️ UFW — Configuração de Firewall e Hardening no Debian

## 01. O que fizemos (Resumo Rápido)

Instalamos o **UFW** (*Uncomplicated Firewall*) e trancamos todas as portas de entrada do servidor por padrão. Em seguida, abrimos passe livre apenas para conexões vindas da sua VPN (**Tailscale**) e da sua rede doméstica (**LAN**), bloqueando qualquer tentativa externa indesejada.

## 02. Passo a Passo para Replicar

### 1. Instale o pacote do UFW

*(Necessário porque instalações enxutas do Debian não trazem ele pré-instalado)*:

```bash
sudo apt update && sudo apt install -y ufw
```

### 2. Defina as regras padrão (Bloqueia entrada, libera saída)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

- **`deny incoming`:** Corta qualquer tentativa de conexão chegando de fora no servidor.
- **`allow outgoing`:** Permite que o servidor acesse a internet para baixar atualizações e imagens Docker.

### 3. Libere as interfaces confiáveis (Tailscale e Rede Local)

```bash
sudo ufw allow in on tailscale0
sudo ufw allow from 192.168.0.0/16
```

- **`in on tailscale0`:** Libera acesso total para seus dispositivos autenticados na VPN (SSH na porta `2244`, Samba, CasaOS, Jellyfin).
- **`from 192.168.0.0/16`:** Libera o tráfego interno da sua casa para usar pastas compartilhadas e painéis web em velocidade máxima sem passar pela VPN.

### 4. Ative o firewall e confira o status

```bash
sudo ufw enable
sudo ufw status verbose
```

*(Confirme com `y` quando solicitado).*

- **Resultado esperado:** A saída deve exibir `Status: active`, `Default: deny (incoming), allow (outgoing)` e as regras de `ALLOW IN` para `tailscale0` e `192.168.0.0/16`.