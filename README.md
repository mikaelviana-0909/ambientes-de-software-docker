# Aula 06 — Docker Compose

O `api-banco` da Aula 05 agora sobe inteiro com um único comando, descrito no `compose.yaml` (com Adminer, healthcheck e senha no `.env`).

## Como executar

```bash
cp .env.exemplo .env      # no PowerShell: copy .env.exemplo .env
docker compose up -d --build
```

Acesse `http://localhost:8080/visitas`. O Adminer fica em `http://localhost:8082` (servidor `db`, usuário `postgres`).

## Evidências

### Serviços de pé (`docker compose ps`)

![docker compose ps](prints/01-compose-ps.png)

### Persistência: `/visitas` antes e depois de `down` + `up -d`

**Antes:**

![Visitas antes](prints/02-visitas-antes.png)

**Depois:**

![Visitas depois](prints/03-visitas-depois.png)

### Rota `/sobre` funcionando depois do `--build`

![Rota sobre](prints/04-sobre.png)

### Healthcheck: o `db` fica "Healthy" antes de a `api` subir

![Healthcheck](prints/05-healthcheck.png)

## Respostas

### Missão: persistência e atualização

- **Por que a contagem sobrevive ao `down`, mas não ao `down -v`?** O `docker compose down` remove os containers e a rede, mas mantém o volume, onde o PostgreSQL grava os dados. Ao subir de novo, o banco monta o mesmo volume e a contagem continua (6). O `down -v` também remove o volume, então o banco começa vazio e a contagem volta para 1.
- **Diferença entre `up -d` e `up -d --build` depois de alterar o `app.py`?** Sem `--build`, o Compose vê que a imagem já existe e reaproveita a antiga, então a rota `/sobre` não existe (a imagem é imutável). Com `--build`, a imagem é reconstruída com o código novo e o container da API é recriado, então a rota passa a funcionar.

### Desafio 1: Adminer como terceiro serviço

- **O Adminer precisou de `--network`?** Não. O Compose cria a rede do projeto automaticamente e coloca todos os serviços nela, então o Adminer já enxerga o `db` pelo nome.
- **Quantos comandos para adicionar um container?** Nenhum novo. Bastou acrescentar o serviço `adminer` (só `image` e `ports`) no `compose.yaml` e rodar o mesmo `docker compose up -d`.

### Desafio 2: Healthcheck e `.env`

- O `db` ganhou um `healthcheck` com `pg_isready`, e a `api` passou a depender de `condition: service_healthy`. Assim, a API só sobe quando o banco já aceita conexões.
- A senha saiu do `compose.yaml` e foi para o `.env` (`${POSTGRES_PASSWORD}`). O `.env` está no `.gitignore` e no `.dockerignore`, e o `.env.exemplo` (sem a senha real) vai para o Git.

### Desafio 3: Investigando problemas

**Situação A.** `yaml: line 3: found character that cannot start any token`
- Problema: há um TAB no `compose.yaml`. O YAML aceita só espaços na indentação.
- Correção: trocar o TAB por 2 espaços por nível e validar com `docker compose config`.

**Situação B.** `DATABASE_URL` com `@banco:5432` e erro "Name or service not known"
- Problema: o nome do host na URL tem que ser o nome do **serviço** no `compose.yaml` (`db`), e `banco` não existe na rede.
- Correção: usar `@db:5432` e recriar a API com `docker compose up -d`.

**Situação C.** As visitas estavam em 120 e voltaram para 1 depois de "limpar o ambiente"
- Problema: o colega rodou `docker compose down -v`, e o `-v` apaga o volume com os dados do banco.
- Correção: usar só `docker compose down` para desligar mantendo os dados. O `-v` só deve ser usado quando se quer recomeçar do zero.

### Questão final

**Um colega clonou o repositório. Que arquivos ele precisa e quais comandos roda?**

Arquivos que vêm no repositório: `app.py`, `requirements.txt`, `Dockerfile`, `.dockerignore`, `compose.yaml`, `.env.exemplo` e `.gitignore`. O `.env` com a senha real **não** vai para o Git.

Comandos:

```bash
git clone <url-do-repositorio>
cd api-banco
cp .env.exemplo .env      # e preencher POSTGRES_PASSWORD
docker compose up -d --build
```

Depois é só abrir `http://localhost:8080/visitas`.