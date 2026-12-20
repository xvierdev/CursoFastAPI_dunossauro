# Curso FastAPI do Zero

Repositório com os exercícios e o projeto desenvolvido durante o curso
[FastAPI do Zero](https://fastapidozero.dunossauro.com/estavel/) do
Dunossauro.

O projeto atual é uma API simples construída com FastAPI. Os dados de usuários
ficam armazenados em memória e incluem operações de criação, listagem,
atualização e remoção.

## Tecnologias

- Python 3.14+
- FastAPI
- Pydantic
- Pytest
- Ruff
- Taskipy
- uv

## Pré-requisitos

- Python 3.14 ou superior
- [uv](https://docs.astral.sh/uv/) instalado

## Como executar

Clone o repositório e instale as dependências:

```bash
git clone <URL_DO_REPOSITORIO>
cd CursoFastAPI_dunossauro
uv sync
```

Inicie a aplicação em modo de desenvolvimento:

```bash
uv run task run
```

A API estará disponível em `http://127.0.0.1:8000` e a documentação interativa
pode ser acessada em:

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

## Endpoints

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/` | Retorna uma mensagem de boas-vindas |
| `GET` | `/html` | Retorna uma página HTML simples |
| `POST` | `/user` | Cadastra um usuário |
| `GET` | `/users` | Lista os usuários cadastrados |
| `PUT` | `/users/{user_id}` | Atualiza um usuário |
| `DELETE` | `/users/{user_id}` | Remove um usuário |

Os usuários têm `username`, `email` e `password` no cadastro. A resposta da API
não inclui a senha.

## Testes e qualidade

Execute a suíte de testes:

```bash
uv run task test
```

Execute a análise estática:

```bash
uv run task lint
```

Execute o formatador:

```bash
uv run task format
```

## Sobre o curso

O curso apresenta os fundamentos do desenvolvimento de APIs com FastAPI e
avança por temas como CRUD, validação de dados, banco de dados, migrações,
testes, autenticação, Docker e deploy.

Material completo: [FastAPI do Zero](https://fastapidozero.dunossauro.com/estavel/)
