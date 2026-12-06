# Docker, PostgreSQL e Alembic

Atividade de estudo que monta um ambiente com Docker Compose (PostgreSQL 15 e um contêiner Python) e usa SQLAlchemy com Alembic para versionar o esquema do banco por migrações.

## Conteúdo

Tudo fica na pasta [`atividade/`](atividade):

```text
atividade/
├── docker-compose.yml   # Serviços db (postgres:15) e app (Python)
├── Dockerfile           # python:3.11, instala o requirements.txt
├── requirements.txt     # SQLAlchemy, psycopg2-binary e alembic
├── app/
│   ├── models.py        # Modelo Usuario (tabela usuarios: id, nome)
│   └── db.py            # Engine do SQLAlchemy
├── alembic.ini
└── alembic/
    ├── env.py           # Usa Base.metadata de app.models
    └── versions/        # Migrações
```

- **Serviço `db`**: PostgreSQL 15, banco `atividade`, porta `5432` exposta.
- **Serviço `app`**: imagem construída pelo `Dockerfile`, com o diretório montado em `/app`; o comando é `tail -f /dev/null`, mantendo o contêiner ativo para executar comandos nele.
- **Conexão**: `alembic.ini` e `app/db.py` apontam para o host `db` (o nome do serviço do Compose), portanto os comandos devem ser executados dentro do contêiner `app`.

## Como executar

Requer Docker e Docker Compose.

```bash
cd atividade
docker compose up -d --build
docker compose exec app alembic current
docker compose exec app alembic upgrade head
```

## Observações

- Existem duas revisões do Alembic (`44e3b0ec8682` e `4e7d3bd7d296`, encadeadas) que criam a mesma tabela `usuarios`; aplicar as duas em sequência sobre um banco vazio tende a falhar na segunda, pois a tabela já existirá.
- As credenciais do banco estão escritas diretamente em `docker-compose.yml`, `alembic.ini` e `app/db.py`. É um ambiente de estudo local; não reutilize esses valores em outros ambientes.
- Não há testes automatizados nem licença no repositório.
