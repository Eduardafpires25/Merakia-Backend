# MeraKia • Backend

API REST do marketplace de personalizados, com FastAPI, PostgreSQL e migrações Alembic. O frontend React roda separadamente.

## Execução local com Docker Compose

1. Copie `.env.example` para `.env`. Preencha os dados do PostgreSQL, defina uma SECRET_KEY própria e configure os serviços externos que pretende usar. Mantenha as credenciais fora do Git.
2. Execute `docker compose up --build` nesta pasta. A API tenta aplicar as migrações ao iniciar. Verifique o log antes de testar.
3. Abra http://localhost:8000/docs e inicie o frontend em outro terminal. O endereço base da API é http://localhost:8000/api/v1.

Para encerrar, execute `docker compose down`. O volume do PostgreSQL deste projeto é independente do original.

## Código

As rotas ficam em `src/api`, a persistência em `src/database` e os arquivos em `src/storage`. Para executar os testes com Python 3.12 e uv, configure o ambiente de testes e rode `uv run --extra test pytest`.

Origem da separação [MeraKia](https://github.com/Eduardafpires25/Merakia/tree/a2e85d4206c1fab0b21482d8e19ee142cb31db50).
