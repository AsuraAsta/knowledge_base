
# 🖥️ Acesso Remoto - Como rodar VNC no Linux Mint (x11vnc)

> [!info] O Refúgio da Interface Gráfica
> Tutorial para instalar e configurar o `x11vnc` no Linux Mint e acessar a área de trabalho remotamente pelo Windows. Útil para quando o SSH não basta e você precisa mexer no ambiente visual.

## 📦 Fase 1 — Instalação do Pacote
Instale o servidor VNC no seu Mint:
```bash
sudo apt install x11vnc -y
```

---

## 🏃‍♂️ Fase 2 — O Teste Rápido (A Gambiarra do Nohup)
Se você quer subir o VNC só rapidinho, em segundo plano, sem prender o terminal (e sem configurar serviço definitivo), use o `nohup`. 

```bash
nohup x11vnc -display :0 -passwd SUA_SENHA_AQUI -forever > /dev/null 2>&1 &
```
*(Ele vai rodar na porta padrão `5900`).*

> [!warning] PARE ANTES DE CONTINUAR
> Se você rodou o comando acima, o VNC já está ocupando a porta 5900. Se você for configurar a Fase 4 (Systemd) agora, você **TEM QUE MATAR** esse processo provisório, senão o Systemd vai dar conflito de porta e pular pra `5901`. 
> Mate com: `killall x11vnc`

---

## 🛡️ Fase 3 — O Firewall (UFW)
O VNC padrão roda na porta `5900`. Libere a entrada no firewall do Linux Mint:
```bash
sudo ufw allow 5900/tcp
```

---

## ⚙️ Fase 4 — A Solução Definitiva (Serviço Systemd)
Para o VNC subir sozinho toda vez que o Linux Mint ligar, você cria um *daemon* (serviço).

> [!danger] RISCO DE SEGURANÇA (SENHA EM TEXTO PLANO)
> Neste exemplo básico, a senha fica exposta no arquivo de configuração. O jeito Sysadmin correto seria gerar um arquivo criptografado com `x11vnc -storepasswd`, mas para laboratório isolado, a configuração abaixo funciona.

Crie o arquivo de serviço do sistema:
```bash
sudo nano /etc/systemd/system/x11vnc.service
```

Cole a configuração abaixo (troque `SUA_SENHA` pela senha real):
```ini
[Unit]
Description=x11vnc VNC Server
After=display-manager.service
Requires=display-manager.service

[Service]
ExecStart=/usr/bin/x11vnc -display :0 -auth guess -passwd SUA_SENHA -forever -loop -noxdamage
Restart=on-failure
RestartSec=5

[Install]
WantedBy=graphical.target
```

Salve (`Ctrl+O`, `Enter`) e feche (`Ctrl+X`). Agora, ative e inicie o motor:
```bash
sudo systemctl daemon-reload
sudo systemctl enable x11vnc
sudo systemctl start x11vnc
```

Verifique se a bolinha está verde (*active/running*):
```bash
sudo systemctl status x11vnc
```

---

## 💻 Fase 5 — Conectando pelo Windows (Client)

1. **Baixe um Client VNC** no Windows: Recomendo o *UltraVNC Viewer* ou *TigerVNC Viewer*.
2. **Descubra o IP** do seu Linux Mint:
```bash
hostname -I
```
3. **Dados de conexão no Viewer**:
   * **Endereço**: `IP_DO_MINT::5900` (Exemplo: `192.168.2.139::5900`)
   * **Senha**: A mesma que você cravou no arquivo de configuração.

---

## 🧰 Fase 6 — Comandos de Sobrevivência (Troubleshooting)

Tabela rápida para quando a conexão falhar e você precisar investigar:

| Comando | O que faz na prática |
| :--- | :--- |
| `pgrep -a x11vnc` | Verifica se o processo do VNC está realmente rodando e mostra os parâmetros ativos. |
| `ss -tlnp \| grep 5900` | Verifica se a porta `5900` está aberta e quem está escutando nela. |
| `kill $(pgrep x11vnc)` | Dá um tiro na cabeça do processo se ele travar ou ficar zumbi. |
| `sudo ufw status` | Confere se você não esqueceu de liberar a porra da porta no firewall. |