
# 🐘 Servidor - Criando um servidor PostgreSQL (Forma Convencional)

> [!warning] ALERTA DE ARQUITETURA
> Esta é a forma convencional (bare-metal), instalando direto no SO. Lembre-se que o padrão ouro da infraestrutura moderna é rodar serviços de banco de dados em **Docker**, para não sujar o seu Debian com dependências. Mas é essencial saber como funciona na unha.

## 🛠️ Fase 1 — Instalação e Preparação

No terminal do seu servidor Debian, atualize as listas e instale o Postgres junto com o pacote de funções extras:
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib -y
```

Verifique se o serviço subiu (a bolinha verde da alegria):
```bash
sudo systemctl status postgresql
```

Crie o "atalho" para o sistema operacional carregar o Postgres automaticamente sempre que o servidor for reiniciado:
```bash
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

---

## 👤 Fase 2 — Criação de Usuário e Banco de Dados
O Postgres não usa "usuários" normais do Linux, ele usa o conceito de *Roles*. 

Entre no console do Postgres usando a conta de mestre administrativa padrão:
```bash
sudo -u postgres psql
```

Dentro do terminal do banco (`postgres=#`), rode os comandos abaixo. 
*(Pelo amor de Deus, troque os valores genéricos pela sua senha de verdade, e pare de deixar senhas escritas na documentação!)*

```sql
-- 1. Criando o usuário com senha criptografada
CREATE USER asta WITH ENCRYPTED PASSWORD 'SuaSenhaForteAqui';

-- 2. Criando o banco de dados que você vai acessar no DBeaver
CREATE DATABASE meu_projeto;

-- 3. Dando permissão no banco para o usuário
GRANT ALL PRIVILEGES ON DATABASE meu_projeto TO asta;
```

> [!danger] A DESCULPA DO PREGUIÇOSO (SUPERUSER)
> Dar poder de `SUPERUSER` para o seu usuário do dia a dia só para não tomar erro de permissão no DBeaver é atestado de incompetência. Mas, se você quer assumir o risco no seu laboratório para criar outros bancos depois:
> `ALTER USER asta WITH SUPERUSER;`
> 
> *Alternativa mais segura (boa prática de verdade):*
> `ALTER USER asta WITH CREATEDB CREATEROLE;`

Para conferir se funcionou e ver a tabela de poderes de cada um, digite:
```sql
\du
```
Para sair do console do banco, digite:
```sql
\q
```

---

## 🌐 Fase 3 — Quebrando as Paredes (Acesso Remoto)
Por padrão, o Postgres é paranoico e só escuta quem está dentro do próprio servidor (`localhost`). Precisamos ensinar ele a ouvir a rede.

### A. O arquivo de escuta (`postgresql.conf`)
Abra o arquivo principal (a versão pode ser 14, 15, 16... ajuste o número no caminho se precisar):
```bash
sudo nano /etc/postgresql/16/main/postgresql.conf
```
Procure por `#listen_addresses = 'localhost'`.
Apague o `#` e mude para um asterisco, avisando o Postgres para ouvir todas as placas de rede:
```ini
listen_addresses = '*'
```

### B. O arquivo de permissão de IP (`pg_hba.conf`)
Abra o arquivo de controle de acesso:
```bash
sudo nano /etc/postgresql/16/main/pg_hba.conf
```
Vá até a última linha. 
**NÃO USE** `0.0.0.0/0` igual um amador (isso libera pro mundo inteiro). Libere **APENAS** para a sua rede local (LAN), substituindo pela sua faixa de IP real (Ex: `192.168.2.0/24`):

```plaintext
# TYPE  DATABASE        USER            ADDRESS                 METHOD
host    all             all             192.168.2.0/24          scram-sha-256
```

---

## 🛡️ Fase 4 — Firewall e Reinicialização

Abra a porta padrão do Postgres (`5432`) no seu UFW:
```bash
sudo ufw allow 5432/tcp
```

Reinicie o serviço inteiro do banco para ele ler os dois arquivos de configuração que você alterou:
```bash
sudo systemctl restart postgresql
```

---

## 🐘 Fase 5 — Conectando no DBeaver (Máquina Cliente)

Vá para a sua máquina (EndeavourOS) ou Windows e crie uma nova conexão no DBeaver:

*   **Tipo**: PostgreSQL
*   **Host**: O IP do seu servidor Debian (Ex: `192.168.2.182`)
*   **Porta**: `5432`
*   **Database**: `meu_projeto` *(Agora sim ele existe!)*
*   **Username**: `asta`
*   **Password**: *A senha que você configurou na Fase 2.*