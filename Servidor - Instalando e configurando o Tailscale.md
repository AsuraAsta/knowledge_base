# 🔐 Tailscale — Instalação e Configuração de VPN Privada

## 01. O que é o Tailscale (em 2 linhas)

É uma VPN privada baseada no protocolo **WireGuard** que cria uma rede local virtual (chamada **Tailnet**) entre seus dispositivos. Cada máquina ganha um IP fixo na faixa `100.x.y.z` e conversa de forma criptografada ponto a ponto, sem você precisar abrir portas no roteador ou lidar com IP dinâmico/CGNAT.

## 02. Instalação e Autenticação no Servidor Linux

### 1. Instale o pacote oficial do Tailscale

No terminal do servidor, execute o instalador oficial (ele detecta automaticamente a distribuição baseada em Debian/Ubuntu, configura os repositórios e instala o serviço `tailscaled`):

```
curl -fsSL https://tailscale.com/install.sh | sh
```

### 2. Inicie o daemon e gere o link de login

Suba o serviço de rede do Tailscale para vincular o servidor à sua conta:

```
sudo tailscale up
```

O terminal vai exibir uma URL parecida com `[https://login.tailscale.com/a/xxxxxxxx](https://login.tailscale.com/a/xxxxxxxx)`.

### 3. Autentique o servidor no navegador

- Copie a URL gerada no terminal e abra no navegador do seu computador ou celular.
    
- Faça login com sua conta (Google, GitHub, Microsoft, etc.).
    
- Clique em **Connect** para autorizar a entrada do servidor na sua rede.
    
- Assim que aprovar, o terminal do servidor exibirá `Success.`.
    

### 4. Descubra o IP fixo do servidor na Tailnet

Rode o comando abaixo para ver o IP virtual atribuído à máquina:

```
tailscale ip -4
```

Anote esse endereço (exemplo: `100.111.169.84`). Esse é o IP privado que você sempre usará para acessar o servidor de qualquer lugar do mundo.

## 03. Configuração Obrigatória no Painel Web (Admin Console)

Por medida de segurança padrão, o Tailscale expira o login dos dispositivos a cada **180 dias**. Em um servidor, isso faria você perder o acesso remoto depois de seis meses. Para evitar isso:

1. Acesse [login.tailscale.com/admin/machines](https://login.tailscale.com/admin/machines) no navegador.
    
2. Localize o seu servidor na lista de máquinas.
    
3. Clique no menu de três pontinhos (`**...**`) à direita da linha do servidor.
    
4. Selecione **Disable key expiry** (Desativar expiração de chave).
    

## 04. Conectando seus Dispositivos Clientes (PC e Celular)

Para acessar o servidor a partir de outras máquinas, elas também precisam estar na mesma Tailnet:

- **No Windows / Linux Desktop:** Baixe o instalador oficial em `[tailscale.com/download](https://tailscale.com/download)` (ou via gerenciador de pacotes no Arch/EndeavourOS com `sudo pacman -S tailscale && sudo systemctl enable --now tailscaled`), abra o aplicativo e faça login com a **mesma conta** usada no servidor.
    
- **No iPhone / Android:** Instale o aplicativo **Tailscale** na loja oficial, faça login com a **mesma conta** e ative a chave (toggle) para ligar a VPN.
    

## 05. Como Testar se Funcionou

1. Verifique se o Tailscale está ativo tanto no servidor quanto no dispositivo cliente (celular ou PC).
    
2. No cliente, faça um teste de ping ou conecte via SSH apontando para o **IP do Tailscale** do servidor (e não o IP `192.168.x.x` da rede local):
    

```
ping 100.111.169.84
ssh usuario@100.111.169.84
```

3. _(Opcional, mas recomendado)_ No celular, desligue o Wi-Fi e teste pelo 4G/5G: se o ping ou o SSH responder normalmente, sua VPN está 100% operacional fora da sua rede doméstica.
    

## 06. Comandos Úteis do Dia a Dia no Servidor

| **Comando**                        | **O que faz**                                                                               |
| ---------------------------------- | ------------------------------------------------------------------------------------------- |
| `tailscale status`                 | Lista todos os dispositivos da sua rede, seus IPs `100.x.y.z` e se estão online ou offline. |
| `tailscale ip -4`                  | Mostra apenas o IPv4 do Tailscale da máquina atual.                                         |
| `sudo tailscale down`              | Desconecta o servidor da Tailnet temporariamente sem desinstalar nada.                      |
| `sudo tailscale up`                | Reconecta o servidor à Tailnet.                                                             |
| `sudo systemctl status tailscaled` | Verifica se o serviço de fundo do Tailscale está rodando saudável no Linux.                 |