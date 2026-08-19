# 🛡️ Servidor - Blindando o SSH no Linux

> [!info] O Nome da Magia: Autenticação por Chave Pública
> A técnica usa a matemática da Criptografia Assimétrica (especificamente Curvas Elípticas, através do algoritmo `ED25519`). 

Em vez de digitar uma senha idiota tipo `suporte123` (que qualquer bot russo adivinha em 3 segundos de força bruta na porta 22), você cria um par de chaves matemáticas:

*   **Chave Privada (`id_ed25519`)**: É a chave física. Fica **SÓ** no seu computador pessoal. Se perder, for roubado ou apagar sem backup, já era. É ela que prova quem você é.
*   **Chave Pública (`id_ed25519.pub`)**: É o cadeado. Você pode (e deve) copiar esse arquivo pra qualquer servidor do mundo.

**Como funciona?**
Quando você tenta logar, o servidor olha pra sua Chave Pública e manda um "desafio" matemático absurdo. Seu computador, usando a Chave Privada, resolve o cálculo em milissegundos e devolve a resposta. O servidor diz: *"a matemática bateu, entra aí"*. Tudo isso sem trafegar nenhuma senha pela rede.

---

## 🛠️ O Tutorial Mastigado para o Noob do N1

> [!danger] REGRA DE OURO PARA NÃO PASSAR VERGONHA
> A geração da chave (`ssh-keygen`) é feita **SEMPRE** na máquina cliente (no terminal do seu notebook), **NUNCA** dentro do servidor! Se você gerar a chave dentro do servidor pra acessar ele mesmo, você é clinicamente incapaz de trabalhar com TI.

### Passo 1 — Forjando a Chave no PC Cliente
Abra o terminal do sistema que você vai usar pra acessar o servidor (seu EndeavourOS ou o PowerShell do Windows) e rode:

```bash
ssh-keygen -t ed25519 -C "Nome_do_Seu_PC_para_Lembrar"
```

*   **O que faz**: Gera as duas chaves na pasta oculta `.ssh` do seu usuário.
*   **O que responder**: Aperte `Enter` pra manter o caminho padrão. Quando pedir *passphrase*, você pode colocar uma senha pra proteger a chave privada (recomendado se mais alguém mexe na sua máquina) ou apertar `Enter` duas vezes pra deixar em branco e ter login direto.

### Passo 2 — Enviando o Cadeado (Chave Pública) para o Servidor Debian
Agora você precisa pegar o arquivo `.pub` recém-criado e enfiar na lista de "cadeados autorizados" do servidor.

**Opção A: Se você estiver no Linux (EndeavourOS):**
O comando é nativo, feito pra quem tem preguiça.

```bash
ssh-copy-id usuario@IP_DO_SERVIDOR
```
*(Digite `yes` pra aceitar a fingerprint e depois digite a senha atual do servidor).*

**Opção B: Se você estiver no Windows (PowerShell):**
Como a Microsoft não implementou o `ssh-copy-id`, você injeta o texto da chave na força bruta.

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh usuario@IP_DO_SERVIDOR "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```
*(Ele vai pedir a senha atual do servidor pra autorizar a gravação).*

### Passo 3 — O Teste de Fogo
Tente logar no servidor a partir da máquina onde você acabou de fazer o procedimento:

```bash
ssh usuario@IP_DO_SERVIDOR
```

Se você cair direto no terminal do seu Debian sem ele pedir a senha do usuário: **SUCESSO**. A criptografia está rodando.

---

### Passo 4 — Trancando a Porta por Dentro (Hardening do sshd_config)

> [!warning] ALERTA DE KERNEL PANIC MENTAL
> **SÓ FAÇA ESSA ETAPA** quando todos os seus PCs clientes já estiverem logando sem pedir senha no Passo 3. Se você trancar a porta antes de ter a chave funcionando, você vai se trancar para fora do próprio servidor e vai ter que ligar monitor e teclado físico lá na máquina pra consertar a cagada.

Logado no seu servidor via chave, edite o arquivo de configuração do SSH:

```bash
sudo nano /etc/ssh/sshd_config
```

Encontre as linhas abaixo (podem estar comentadas com um `#` no começo). Remova o `#` e altere os valores para ficarem **exatamente** assim:

```ini
# Desabilita o login direto com o superusuário root
PermitRootLogin no

# Mata a possibilidade de alguém logar usando senha
PasswordAuthentication no

# Garante que o login por chave pública está ativado
PubkeyAuthentication yes
```

Salve o arquivo (`Ctrl+O`, `Enter`) e feche o Nano (`Ctrl+X`). Por fim, reinicie o serviço do SSH para aplicar a blindagem:

```bash
sudo systemctl restart ssh
```