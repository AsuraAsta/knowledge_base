
# 🔌 Terminal - Como Instalar e Configurar o SSH 

> [!info] A Porta de Entrada
> SSH (*Secure Shell*) é o protocolo de rede absoluto que permite acesso remoto seguro a sistemas Linux via terminal. Sem isso aqui, você é obrigado a plugar teclado e monitor físico no servidor toda vez que der merda.

## 📦 1. Instalando o Motor (OpenSSH)
A instalação varia de acordo com o gerenciador de pacotes do seu sistema operacional.

**Para o seu Servidor (Debian/Ubuntu):**
```bash
sudo apt update
sudo apt install openssh-server -y
```

**Para o seu Notebook (EndeavourOS / Arch Linux):**
```bash
sudo pacman -S openssh
```

**Verificando a versão instalada:**
```bash
ssh -V
```

---

## ⚙️ 2. Ativando e Automatizando o Serviço
Não basta instalar, tem que mandar o sistema operacional ligar a porra do serviço e garantir que ele suba no boot.

**Ligar o serviço agora:**
```bash
sudo systemctl start ssh
```
*(Nota: No EndeavourOS/Arch, o serviço geralmente se chama `sshd` em vez de `ssh`).*

**Verificar se está rodando (busque o `active (running)`):**
```bash
sudo systemctl status ssh
```

**Criar o atalho para iniciar no boot (A prova de quedas de energia):**
```bash
sudo systemctl enable ssh
```

---

## 💻 3. O Teste de Fogo (Conexão)

Para descobrir o IP da máquina que vai ser acessada, rode `hostname -I` nela.
Vá para outro computador, abra o terminal e conecte:

```bash
ssh usuario@ip-do-servidor
```
*(Exemplo prático: `ssh joao@192.168.2.138`)*

---

## 🛠️ 4. Configurações Básicas do SSH (`sshd_config`)
O arquivo que dita as leis de quem entra e quem sai fica na pasta `/etc`.
```bash
sudo nano /etc/ssh/sshd_config