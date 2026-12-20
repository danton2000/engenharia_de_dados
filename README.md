# Engenharia de Dados

Laboratórios e exercícios de engenharia de dados.

## Conteúdo
- `Pandas.ipynb` e `Movies.ipynb`: análise e manipulação de dados com Pandas.
- `extratacao_github_mongodb.py`: extração de repositórios via API do GitHub para MongoDB e transferência para MySQL.
- `transfer_mongodb_mysql.py`: transferência de documentos entre MongoDB e MySQL.
- `request.py`: exemplo de API Flask lendo documentos do MongoDB.
- `lab-docker-airflow/`: ambiente Docker com Airflow, MinIO e Trino para orquestração e lakehouse local.
- `docker-tutorial.md`, `passo-a-passo-docker.md`, `exercicio1MongoDB.md`: anotações de estudo.

## Stack
Python, Pandas, PyMongo, MySQL Connector, Flask, Docker, Airflow, MinIO, Trino.

## Como rodar
Configure as variáveis a partir de `.env.example` (`MONGODB_URI`, `MYSQL_HOST`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`) e execute o script desejado com Python. O laboratório de Airflow fica em `lab-docker-airflow/` e sobe com Docker Compose.

## Aprendizados
Ingestão via API, movimentação entre bancos relacionais e NoSQL, containerização e primeiros passos de orquestração de pipelines.

## Segurança
Credenciais ficam em variáveis de ambiente, nunca no código versionado.
