
# 💾 Servidor - Backups Automáticos (Cron e Tar)

> [!info] A Última Camada de Defesa
> Firewall, chaves SSH, Fail2Ban e atualizações automáticas protegem contra invasores de fora — mas não te protegem contra o SSD vagabundo que queima ou contra o seu próprio dedo digitando um comando de deleção na pasta errada. Backup é a Camada 3. É a garantia de sobrevivência.

## 🧠 1. O Conceito: O Dia do Juízo Final

Mesmo com firewalls (UFW), controle de acessos (SSH keys + Fail2Ban) e atualizações automáticas (Unattended-Upgrades), o servidor ainda tem dois pontos fracos fatais: o hardware e a burrice humana. 

Backup não é "um arquivo que você copia para um pendrive quando lembra". Backup corporativo e de Cibersegurança precisa atender a três regras inflexíveis:

*   **Automático**: Acontece sem intervenção humana. Se depende de você lembrar, vai dar merda.
*   **Versionado**: Guarda o estado de dias diferentes. Se você dropar uma tabela no banco de dados hoje e só perceber amanhã, você precisa do backup de anteontem.
*   **Autolimpante**: Um servidor não tem espaço infinito. Backups velhos devem ser destruídos automaticamente para dar espaço aos novos.

Alcançamos isso usando a tríade sagrada do Unix: `bash` (scripting), `tar` (empacotamento) e `cron` (agendamento).

---

## 🏗️ 2. A Arquitetura: Dissecando as Ferramentas

### 📦 O Empacotador (`tar` — Tape Archive)
Criado na década de 70 (quando os backups eram feitos em fitas magnéticas), o `tar` não apenas junta arquivos numa pasta só — ele **preserva as permissões** dos usuários do Linux. Se você usasse um "zip" de Windows, na hora de restaurar os arquivos, o contêiner do Docker não conseguiria ler o banco de dados por erro de permissão (um inferno de *chown* pra consertar depois).

**Dissecando as flags `-czvf`:**
| Flag | Significado | O que faz na prática |
| :---: | :--- | :--- |
| **-c** | *Create* | Cria um arquivo de pacote novo. |
| **-z** | *Zip* | Comprime o pacote usando `Gzip` para poupar vida útil e espaço do SSD. |
| **-v** | *Verbose* | Mostra na tela tudo o que está empacotando (bom para testar na mão). |
| **-f** | *File* | Diz qual será o nome do arquivo final cuspido no disco. |

### ⏰ O Relógio Biológico (`cron`)
É um serviço fantasma (*daemon*) que acorda a cada 60 segundos, olha para uma tabela (a `crontab`) e verifica se é hora de executar alguma coisa. Usa a matriz de asteriscos `* * * * *` (Minuto, Hora, Dia, Mês, Dia da Semana). 
Ao travar `0 4 * * *`, mandamos o servidor rodar o backup religiosamente às 04h00 da madrugada, longe do horário em que você está usando o laboratório.

### 🧹 O Faxineiro Implacável (`find`)
Se fizermos um arquivo de 100MB por dia, em um ano teremos dezenas de GBs de lixo morto no HD. O comando `find` entra na pasta, procura por tudo que foi modificado há mais de 7 dias (`-mtime +7`) e passa a lista direto para a guilhotina (`-exec rm {} \;`). É a reciclagem perfeita do sistema de arquivos.

---

## 🛠️ 3. O Tutorial Passo a Passo (Mão na Massa)

### Fase 1 — Preparando o Terreno e o Script

Crie o diretório isolado onde os pacotes comprimidos vão morar:
```bash
mkdir -p ~/backups
```

Abra o editor para criar o roteiro de automação (*Shell Script*):
```bash
nano ~/backup_homelab.sh
```

Cole o código abaixo e salve. Este script extrai a data atual, faz o backup da pasta dos seus contêineres e limpa a sujeira velha:
```bash
#!/bin/bash
# Captura a data no formato YYYY-MM-DD
DATA=$(date +%F)

# Empacota o diretório do Docker
tar -czvf /home/asta/backups/docker_backup_$DATA.tar.gz /home/asta/docker

# Acha backups com mais de 7 dias e apaga
find /home/asta/backups/ -type f -name "*.tar.gz" -mtime +7 -exec rm {} \;
```

Torne o script um arquivo executável (avisa o sistema que isso não é só um texto, é um programa):
```bash
chmod +x ~/backup_homelab.sh
```

### Fase 2 — O Agendamento no Senhor do Tempo

Abra a agenda do sistema atrelada ao seu usuário:
```bash
crontab -e
```

Vá para a última linha e cole a regra de execução:
```bash
0 4 * * * /home/asta/backup_homelab.sh
```
*(Tradução: às 04:00 da manhã, todos os dias, execute silenciosamente o arquivo de backup).*

> [!success] STATUS: CAMADA 3 CONCLUÍDA
> Todo dia às 4h da manhã, o `tar` empacota o `/home/asta/docker` preservando todas as permissões, o `cron` dispara a ação sem você ter que apertar nenhum botão, e o `find` fuzila qualquer arquivo com mais de 7 dias. Resiliência de verdade, zero intervenção humana.