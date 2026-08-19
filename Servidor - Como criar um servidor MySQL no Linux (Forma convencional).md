
# 🛢️ Servidor - Criando um servidor MySQL no Linux (Forma Convencional)

> [!warning] ALERTA DE ARQUITETURA
> Assim como no PostgreSQL, rodar banco de dados direto no sistema operacional (bare-metal) é coisa do passado. O ideal é usar contêineres Docker para isolar os dados. Mas como você precisa entender o motor antes de pilotar o carro, segue o guia na unha.

## 🛠️ Fase 1 — Instalação e Preparação do Motor

Atualize as listas do Debian e instale o pacote principal do MySQL:
```bash
sudo apt update
sudo apt install mysql-server -y
```

Ligue o motor e crie o "atalho" (`enable`) para o MySQL iniciar automaticamente sempre que o servidor for reiniciado:
```bash
sudo systemctl start mysql
sudo systemctl enable mysql
```

Verifique se ele está rodando (busque o `active (running)` em verde):
```bash
sudo systemctl status mysql
```

---

## 👤 Fase 2 — O Usuário e os Poderes (Acesso Remoto)
No MySQL, a identidade de um usuário é composta por **USUÁRIO + HOST**. 
*   `asta@localhost`: Só entra se estiver dentro do próprio servidor.
*   `asta@192.168.2.139`: Só entra se a conexão vier exatamente desse IP.
*   `asta@%`: Entra de qualquer lugar (O `%` é um curinga/wildcard).

Entre no console do MySQL como o administrador máximo (`root` do banco):
```bash
sudo mysql -u root -p
```

Dentro do terminal do MySQL (`mysql>`), crie o seu usuário de acesso remoto e dê os poderes de deus para ele. *(Troque a senha por algo que preste!)*
```sql
-- Cria o usuário aceitando conexões de qualquer IP (%)
CREATE USER IF NOT EXISTS 'asta'@'%' IDENTIFIED BY 'SuaSenhaForteAqui';

-- Dá todos os poderes para esse usuário em todos os bancos e tabelas (*.*)
GRANT ALL PRIVILEGES ON *.* TO 'asta'@'%' WITH GRANT OPTION;

-- Aplica as mudanças na memória do servidor
FLUSH PRIVILEGES;

-- Sai do console
exit;
```

---

## 🌐 Fase 3 — O Arquivo de Escuta (`mysqld.cnf`)
O MySQL nasce "tímido" e por padrão só ouve quem está dentro da própria máquina (`127.0.0.1`). Precisamos mandar ele abrir os ouvidos para a rede.

Abra o arquivo de configuração principal:
```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Procure pela linha `bind-address = 127.0.0.1`.
Mude para `0.0.0.0`. Isso diz para o MySQL: *"Aceite conexões vindas de qualquer placa de rede"*.

```ini
bind-address = 0.0.0.0
```
> [!danger] CUIDADO COM O 0.0.0.0
> Liberar para `0.0.0.0` é prático no laboratório, mas em produção, se o firewall falhar, seu banco fica exposto pra internet inteira. O ideal é colocar o IP da sua placa de rede local. Salve e saia (`Ctrl+O`, `Enter`, `Ctrl+X`).

---

## 🛡️ Fase 4 — Firewall e Reinicialização

O seu UFW (Firewall) precisa liberar a entrada na porta padrão do MySQL.
```bash
sudo ufw allow 3306/tcp
```

Para o MySQL ler as alterações que você fez no arquivo `.cnf`, ele precisa de um tranco. Reinicie o serviço:
```bash
sudo systemctl restart mysql
```

---

## 📊 Fase 5 — Resumo da Ópera (MySQL vs PostgreSQL)
Uma tabela rápida de sobrevivência Sysadmin para não confundir os dois motores:

| Recurso | MySQL | PostgreSQL |
| :--- | :--- | :--- |
| **Porta Padrão** | `3306` | `5432` |
| **Escuta de IP** | `bind-address` no arquivo `.cnf` | `listen_addresses` no arquivo `.conf` |
| **Permissão de IP** | Via comando interno SQL (`'user'@'%'`) | Via arquivo externo (`pg_hba.conf`) |
| **Nome do Serviço** | `mysql` | `postgresql` |