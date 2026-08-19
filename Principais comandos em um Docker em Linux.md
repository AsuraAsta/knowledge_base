# 🐳 Principais comandos em um Docker em Linux

> [!danger] Atenção
> O Canivete Suíço do Sysadmin — os comandos que você vai usar 99% do tempo. Decore essa porcaria.

## 1️⃣ A Auditoria — "O que está acontecendo?"
O primeiro instinto de um Sysadmin ao entrar num servidor é olhar quem está vivo.

`docker ps`
Lista apenas os contêineres que estão vivos e rodando agora. Mostra o ID, o nome, o tempo de atividade e, crucialmente, as portas expostas (aonde você errou feio ontem).

`docker ps -a`
O "a" é de All. Mostra tudo: os vivos, os mortos, os que travaram e os que você parou. É o necrotério do servidor.

`docker images`
Lista todas as imagens (as fôrmas de bolo) que estão baixadas e ocupando espaço no seu minúsculo SSD de 480GB.

## 2️⃣ O Troubleshooting — "Por que essa bosta não funciona?"
Quando um serviço dá erro, um N1 chora e formata. Um Sysadmin investiga.

`docker logs NOME_DO_CONTEINER`
Cospe na tela todo o texto que o aplicativo gerou. Se o seu banco de dados não sobe, roda isso aqui para ler a mensagem de erro (tipo "senha errada" ou "porta em uso").

`docker exec -it NOME_DO_CONTEINER /bin/bash`
Isso aqui é magia negra. O `-it` cria um terminal interativo. Esse comando arromba a porta do contêiner rodando e te joga lá para dentro — útil para rodar comandos internos (tipo um ping, ou editar um arquivo de configuração específico) dentro do mundo isolado do aplicativo. Para sair, basta digitar `exit`.

> [!tip] Dica de Ouro
> Use `docker logs -f NOME`. O `-f` significa follow. A tela fica presa acompanhando os logs em tempo real, igual filme de hacker.

## 3️⃣ A Faxina — O Abatedouro
No mundo do Docker, a gente não conserta serviço doente. A gente mata e clona.

`docker stop NOME_DO_CONTEINER`
Pede educadamente para o aplicativo fechar as conexões e desligar. É o jeito gentil de parar o serviço.

`docker rm -f NOME_DO_CONTEINER`
O Tiro na Nuca. O `-f` (Force) ignora qualquer regra e aniquila o contêiner instantaneamente, esteja ele rodando ou não.

`docker rmi NOME_DA_IMAGEM`
Deleta a Imagem (a fôrma do bolo). Se você baixou uma versão velha do Ubuntu e não usa mais, use isso para liberar espaço no HD.

`docker system prune`
O Lança-chamas. Apaga todos os contêineres parados, todas as redes virtuais sem uso e todas as imagens abandonadas. Roda isso de vez em quando para limpar o lixo que você deixa para trás.

## 4️⃣ O Maestro — Docker Compose
Ficar digitando `docker run` na mão é coisa de noob. Você deve sempre usar arquivos `docker-compose.yml` (Infraestrutura como Código).

`docker compose up -d`
Lê a planta baixa da pasta onde você está, constrói a rede, cria os volumes e sobe os contêineres em segundo plano (o `-d` de detached).

`docker compose down`
O botão de desfazer. Não apenas para os contêineres daquela pasta, mas destrói eles e apaga a rede virtual temporária, deixando o servidor limpo.