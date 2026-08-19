
# 🔑 Servidor - Adicionando novas chaves SSH em novos dispositivos

> [!info] O Cenário
> Você já fez o *hardening* e fechou a porta. Seu servidor Debian não aceita mais senhas idiotas. Seu notebook (EndeavourOS) já entra como VIP. Agora você comprou um Raspberry Pi novo (ou quer acessar pelo celular, tanto faz) e precisa colocar esse dispositivo pra dentro do servidor.

## 🛠️ O Passo a Passo à Prova de Falhas

### Passo 1 — Forjando a chave no DISPOSITIVO NOVO
Vá na porra do dispositivo **novo**, abra o terminal dele e gere a chave do mesmo jeito de sempre:

```bash
ssh-keygen -t ed25519 -C "PC_NOVO"
```
*(Aperte `Enter` para manter o caminho padrão para tudo e defina uma *passphrase* ou deixe em branco).*

### Passo 2 — Copiando o cadeado (Chave Pública)
Ainda no PC novo, mande o terminal cuspir a chave pública na sua cara:

```bash
cat ~/.ssh/id_ed25519.pub
```
Vai sair aquele texto longo começando com `ssh-ed25519`. Selecione com o mouse e **copie** isso. 
Como você vai mandar esse texto pro seu EndeavourOS? Não me importa. Manda pelo Telegram, envia por email pra você mesmo, salva no Drive, usa sinal de fumaça. Só faz esse texto chegar na máquina que já tem acesso ao servidor.

### Passo 3 — Entrando no servidor pelo notebook (A Máquina VIP)
Vá para o seu notebook EndeavourOS (que já tem a chave configurada e não precisa de senha). Conecte no servidor:

```bash
ssh asta@192.168.2.138
```

### Passo 4 — Abrindo o mural de chaves no Servidor
Agora que você está dentro do seu Debian, abra o arquivo onde ficam os cadeados autorizados usando um editor de texto simples:

```bash
nano ~/.ssh/authorized_keys
```

### Passo 5 — A Cirurgia Segura (Colar e Salvar)
1. Use as setinhas do teclado para ir até a **última linha**, embaixo das chaves que já estão lá (do notebook, do Windows, etc.).
2. Dê um `Enter` para criar uma linha em branco (só por garantia, pra não emendar um texto no outro e foder a chave anterior).
3. **Cole** a chave do PC novo que você mandou pra si mesmo no Passo 2.
4. Aperte `Ctrl + O` (letra O de Orelhudo, não o número zero) e dê `Enter` para salvar o arquivo.
5. Aperte `Ctrl + X` para sair do Nano.

