# Finanças Igreja (Backend)

Backend em Python para gestão financeira, cadastral e de escalas de uma igreja, criado para substituir controles manuais em planilhas Excel por um banco relacional em PostgreSQL exposto via API REST.

O frontend foi desenvolvido com apoio de IA e fica em um repositório separado. Este repositório concentra o backend que desenvolvi diretamente: API, modelagem do banco de dados, migrações e scripts de migração/carga (ETL).

## O que o projeto faz

- **Migração de planilhas legadas (ETL):** scripts em `exel_to_sql/` usando Pandas e SQLAlchemy para ler múltiplas abas de planilhas Excel, normalizar colunas em linhas (`pd.melt`), limpar espaços/nulos, padronizar nomes digitados com variações, resolver chaves estrangeiras via `merge` (`LEFT JOIN`) e separar os lançamentos nas tabelas `membros`, `dizimos`, `ofertas` e `despesas`.
- **Modelagem relacional e migrações:** banco PostgreSQL modelado com SQLAlchemy 2.0 e versionado com Alembic (7 migrações), contendo tabelas de `membros`, `dizimos`, `ofertas`, `despesas`, `cargos`, `escala`, `escala_item` (relacionamento N:N com enum de funções) e `users`, além de estrutura preparada para `logs`. Os valores financeiros usam `Numeric(10, 2)` para evitar erros de arredondamento.
- **API REST e segurança:** rotas em FastAPI para cadastro e consulta de membros, movimentações financeiras, cargos e escalas, com autenticação JWT (`HS256`), hash de senhas em Bcrypt, fluxo de aprovação de usuário e controle de perfil administrador.
- **Testes e containerização:** testes unitários e de integração com Pytest (`tests/`), seleção dinâmica de banco local/servidor via variável de ambiente (`DB_TARGET`) e `docker-compose.yaml` para subir PostgreSQL, backend e frontend.

## Tecnologias utilizadas

- **Linguagem:** Python 3
- **Dados e ETL:** Pandas, NumPy, OpenPyXL, SQLAlchemy 2.0, Psycopg2
- **Banco e migrações:** PostgreSQL 16, Alembic
- **API e segurança:** FastAPI, Uvicorn, Pydantic, PyJWT, Passlib (Bcrypt)
- **Testes e ambiente:** Pytest, Docker, Docker Compose

## Principais pastas

- `controller.py` e `router/`: inicialização da API FastAPI, CORS e endpoints REST.
- `connection.py`, `models/` e `migrations/`: conexão com PostgreSQL, modelos ORM e migrações Alembic.
- `exel_to_sql/`: scripts de ETL para carga de planilhas Excel no banco (os dados de exemplo no repositório são fictícios).
- `schemas/`, `security/` e `service/`: validação com Pydantic, autenticação JWT/Bcrypt e regras de banco.
- `tests/`: testes automatizados com Pytest.

## Como rodar localmente

1. Clone o repositório e instale as dependências:
   ```bash
   git clone https://github.com/Aureliano021/back_finan-as_igreja.git
   cd back_finan-as_igreja
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. Crie o arquivo `.env` a partir do `.env.example` e preencha suas credenciais locais.

3. Aplique as migrações do banco:
   ```bash
   alembic upgrade head
   ```

4. Inicie a API:
   ```bash
   uvicorn controller:app --reload
   ```
   A documentação interativa (Swagger) abre em `http://127.0.0.1:8000/docs`.
