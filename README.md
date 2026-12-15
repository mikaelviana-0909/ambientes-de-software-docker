# Aula 05 — Respostas

## Missão: teste de persistência

Containers de pé (`api`, `db` e `adminer`):

![docker ps](prints/01-docker-ps.png)

**Antes:** contagem em 5 visitas.

![Visitas antes](prints/02-visitas-antes.png)

3. Depois de `docker rm -f db`, `/visitas` dá erro 500: a API continua de pé, mas o banco não existe mais, então a conexão com `db:5432` falha.

![Erro 500](prints/03-erro-500.png)

4. Depois de recriar o banco com o mesmo comando (mesmo volume `dados-db`), a contagem continua: {"visitas": 6}. Sem o `-v`, os dados ficariam na camada gravável do container, que some com o `docker rm`. O número seria 1.

![Visitas depois](prints/04-visitas-depois.png)

## Desafio 1: Adminer

* O Adminer precisou de `-p` (8082:8080), porque o usuário o acessa pelo navegador.
* O banco não precisou de `-p`: só quem está dentro da `rede-api` fala com ele.
* O servidor é `db` e não `localhost` porque, dentro do container do Adminer, `localhost` é o próprio Adminer. Na rede criada, o nome do container (`db`) funciona como endereço.

Saída do `docker network inspect rede-api`, com `api`, `db` e `adminer` na mesma rede:

![Network inspect, início](prints/05a-network-inspect-inicio.png)

![Network inspect, containers](prints/05b-network-inspect-containers.png)

## Desafio 2: Investigando problemas

**Situação A — `DATABASE_URL` com `localhost`**

* Problema: dentro do container da API, `localhost` é a própria API, onde não existe banco (Connection refused).
* Correção: trocar `localhost` por `db`: `postgresql://postgres:senha123@db:5432/postgres` e recriar a API (`docker rm -f api` e `docker run ...` de novo com a URL certa).

**Situação B — banco recriado sem `--network rede-api`**

* Problema: o `db` ficou na rede padrão (bridge), onde nomes não são resolvidos. Por isso "Name or service not known".
* Correção: remover e recriar o banco com `--network rede-api` (mesmo comando do Passo 1). Alternativa: `docker network connect rede-api db`.

**Situação C — `-v dados_db:...` 

* Problema: `dados_db` e `dados-db` são volumes diferentes. O Docker criou um volume novo e vazio, então a contagem voltou para 1.
* Correção: usar o nome exato `dados-db` (hífen) e recriar o banco. Os dados antigos ainda estão no volume `dados-db`.

## Questão final

`docker rm -f db` remove o container do banco (e a camada gravável dele), mas o volume `dados-db` continua existindo. Ao recriar o container montando o mesmo volume, a contagem de visitas continua de onde parou.

`docker volume rm dados-db` apaga o volume e todos os dados dentro dele (não existe lixeira). No meu projeto, isso zeraria a contagem de visitas para sempre. O Docker só deixa remover se nenhum container o estiver usando.

Resumindo: remover o container é seguro para os dados; remover o volume apaga os dados.