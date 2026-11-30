# 🔒 SSH — Hardening e Acesso Exclusivo via Tailscale

## 01. O que fizemos (Resumo Rápido)

Tiramos o SSH da porta padrão (`22`), jogamos para a porta `2244`, proibimos login direto como `root` e amarramos o serviço para responder **somente** pelo IP privado da sua VPN (`100.111.169.84`). Assim, ninguém na rede local ou na internet consegue sequer enxergar a porta do SSH aberta.

## 02. Passo a Passo para Replicar

### 1. Crie um backup da configuração original

Antes de alterar qualquer arquivo do sistema, salve uma cópia de segurança:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

### 2. Abra o arquivo de configuração do SSH no `nano`

```bash
sudo nano /etc/ssh/sshd_config
```

### 3. Altere e ative as diretivas de segurança

Localize estas linhas (tire o `#` da frente para ativar) ou adicione no final do arquivo:

```ini
Port 2244
ListenAddress 100.111.169.84
PermitRootLogin no
MaxAuthTries 3
LoginGraceTime 30
```

**O que cada linha faz:**

- `Port 2244`: muda a porta padrão para fugir de varreduras automáticas.
- `ListenAddress 100.111.169.84`: obriga o SSH a funcionar apenas dentro do túnel do Tailscale.
- `PermitRootLogin no`: bloqueia acesso direto na conta `root` pela rede.
- `MaxAuthTries 3`: derruba a conexão após 3 erros de senha.
- `LoginGraceTime 30`: encerra a sessão se ninguém digitar a senha em 30 segundos.

### 4. Salve o arquivo no `nano`

- Pressione **`Ctrl + O`** e depois **`Enter`** para salvar.
- Pressione **`Ctrl + X`** para sair do editor.

### 5. Teste a sintaxe antes de reiniciar

Rode o verificador para ter certeza de que não há nenhum erro de digitação:

```bash
sudo sshd -t
```

*(Se não aparecer nenhuma mensagem de erro na tela, está tudo certo).*

### 6. Reinicie o serviço e confira se aplicou

```bash
sudo systemctl restart ssh
sudo ss -tulpn | grep ssh
```

- **Resultado esperado:** A tela deve mostrar `100.111.169.84:2244` em estado `LISTEN`.

## 03. Como Conectar Agora

Sempre que for acessar o servidor pelo PC ou celular (Termius):

- **Ligue o Tailscale** primeiro.
- Conecte usando o IP **`100.111.169.84`** na porta **`2244`** (no terminal: `ssh asta@100.111.169.84 -p 2244`).