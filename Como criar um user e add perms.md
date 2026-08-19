
# 🛡️ Servidor - Gerenciamento de Usuários (Debian/Ubuntu)

> [!info] O Básico do Sysadmin
> Este guia prático ensina como criar um novo usuário e conceder permissões de administrador (`sudo`) de forma segura. Se você errar isso aqui, você dá a chave do servidor pro estagiário destruir o seu sistema.

## 👤 1. Criando o Novo Usuário
O comando `adduser` é o mais recomendado (em vez do `useradd` cru) porque ele cria automaticamente a pasta pessoal (`/home/usuario`) e solicita a definição de senha de forma interativa e amigável.

```bash
sudo adduser nome_do_usuario
```
*(Durante a criação, o sistema pedirá informações inúteis de RH como "Nome Completo" e "Telefone". Apenas esmague a tecla `Enter` em todas para deixar em branco).*

## 👑 2. Concedendo Poderes de Administrador (Sudo)
Para que o usuário possa instalar programas, mexer no firewall e editar arquivos vitais do sistema, precisamos adicioná-lo ao grupo `sudo`.

```bash
sudo usermod -aG sudo nome_do_usuario
```

**Dissecando as flags:**
*   **`-a` (Append)**: Adiciona o usuário ao grupo **sem** removê-lo dos grupos em que ele já está. Se você esquecer a porra dessa letra `a`, vai deletar o usuário de todos os outros grupos e quebrar o sistema dele.
*   **`-G` (Groups)**: Especifica qual é o grupo alvo (neste caso, o `sudo`).

## 🔍 3. Verificando as Permissões (Testando a Cagada)
É fundamental testar se o upgrade funcionou antes de entregar a conta e achar que o trabalho terminou.

**Passo A: Verifique os grupos do usuário**
```bash
groups nome_do_usuario
```
*(O retorno no terminal deve conter a palavra `sudo`).*

**Passo B: O Teste de Fogo (Troca de Usuário)**
Troque para a conta do novato e tente rodar um comando de admin:
```bash
su - nome_do_usuario
sudo whoami
```
*(Se o terminal responder `root`, a missão foi cumprida com sucesso).*

> [!warning] O EFEITO DO LOGIN E A SESSÃO
> O Linux carrega os privilégios de grupo **APENAS** no início da sessão. Se o usuário já estiver logado no momento em que você deu o comando de Admin pra ele, as permissões de `sudo` só funcionarão após ele deslogar e logar novamente.

---

## 🧰 4. Canivete Suíço de Usuários (Comandos Úteis)

Uma colinha rápida para não ter que caçar no Google na hora do desespero ou de demitir alguém:

| Comando | O que faz na prática |
| :--- | :--- |
| `sudo -i -u usuario` | Força a troca para outro usuário carregando todo o ambiente dele (pasta `/home/` e variáveis), usando os SEUS poderes de `sudo` (não exige a senha do alvo). |
| `who` | Mostra quem está logado no servidor **neste exato momento**. O cagueta de sessão. |
| `passwd usuario` | Altera a senha de um usuário existente. |
| `sudo deluser --remove-home usuario` | O botão do pânico. Deleta o usuário e **apaga absolutamente tudo** da pasta pessoal dele. Sem choro nem lixeira. |