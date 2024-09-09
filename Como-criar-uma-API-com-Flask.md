# Primeiros passos
## Criando um ambiente virtual (venv)
Um ambiente virtual permite que você tenha um espaço separado para as bibliotecas e pacotes do seu projeto, evitando conflitos entre diferentes projetos que possam exigir versões diferentes das mesmas bibliotecas.

Para criar um venv, navegue até o diretório do seu projeto e execute o seguinte comando no terminal:
```bash
python -m venv .venv
```

Para ativar o   ambiente virtual será necessário executar os seguintes comandos no terminal

No windows: 
```bash
.venv\Scripts\activate
```

No linux:
```bash
source nome_do_ambiente/bin/activate
```

Para desativar o venv, quando terminar de trabalhar, use o seguinte comando:
```bash
deactivate
```

## Arquivo requirements.txt
Ao usar um venv, você pode criar um arquivo requirements.txt que lista todas as dependências do seu projeto. Isso facilita a instalação dessas dependências em outra máquina ou ambiente.

Para esse projeto será necessário incluir as seguintes dependencias no requirements.txt:
```txt
flask
python-dotenv
psycopg2-binary
flask_cors
```
(Basta copiar exatamente como o exemplo acima e colar no arquivo)

Se você precisar instalar todas as dependências listadas no requirements.txt, faça isso com:

```bash
pip install -r requirements.txt
```

## Arquivo .env
O uso de um arquivo .env permite que você mantenha informações sensíveis seguras, facilite a configuração e gestão do ambiente da sua aplicação e siga boas práticas de desenvolvimento. Nesse projeto, ele servirá para manter as credenciais do banco de dados seguras.

No seu arquivo .env insira a URL do banco de dados conforme o exemplo abaixo:
```env
DATABASE_URL=postgresql://postgres:.....@mainly-flashy-elephant.data-1.use1.tembo.io:5432/postgres
```
OBS1: na URL onde estão localizados os pontos "....." deve ser colocada a senha do banco 

OBS2: Para a criação do banco de dados consulte o tópico "Banco de dados PostgreSQL para testes" dessa documentação

# Desenvolvimento da API
## Importando as dependencias
Inicie criando um arquivo app.py e inclua as dependencias abaixo:
```python
from flask import Flask, request, jsonify
from flask_cors import CORS
from dotenv import load_dotenv
import os
import psycopg2
```
### Explicação
**Flask**: Cria e gerencia a aplicação web.

**request**: Acessa dados da requisição HTTP.

**jsonify**: Converte dados Python para JSON em respostas da API.

**CORS**: Permite acesso à API de origens externas.

**load_dotenv**: Carrega variáveis de ambiente do arquivo .env.

**os**: Acessa variáveis de ambiente e outras funções do sistema operacional.

**psycopg2**: Conecta e interage com o banco de dados PostgreSQL.

## Configurações iniciais
Inclua ó código abaixo para o funcionamento correto da aplicação:

1. Carregar variáveis de ambiente do arquivo .env para o ambiente de execução do Python.
    ```python
    load_dotenv()   
    ```
2. Criar uma nova instância da aplicação Flask.
   ```python
   app = Flask(__name__)
   ```
3. Configurar o suporte a CORS (Cross-Origin Resource Sharing) para a aplicação Flask, permitindo que recursos da API sejam acessados a partir de origens específicas.
   ```python
   CORS(app, resources={r"/api/*": {"origins": "http://localhost:5173"}})
   ```
   **Obs**: em "http://localhost:5173" insira a URL do front-end que irá consumir a API

4. Recuperar o valor da variável de ambiente DATABASE_URL e o armazena na variável url.
   ```python
   url = os.getenv("DATABASE_URL")
   ```
5. Estabelecer uma conexão com o banco de dados PostgreSQL usando a URL de conexão fornecida.
   ```python
   connection = psycopg2.connect(url)
   ```

## Comandos SQL com o psycopg2
A biblioteca psycopg2 é uma ferramenta poderosa para interagir com bancos de dados PostgreSQL a partir de Python. Ela permite executar comandos SQL e gerenciar conexões de banco de dados de maneira eficiente.

Para essa API vamos utilizar os comandos abaixo:
```python
CREATE_PROJECTS_TABLE = (
    "CREATE TABLE IF NOT EXISTS projects (id SERIAL PRIMARY KEY, name TEXT, info TEXT)"
)

INSERT_PROJECT = (
    "INSERT INTO projects (name, info) VALUES (%s, %s) RETURNING id"
)

RETURN_ALL = (
    "SELECT * FROM projects"
)
```

## Criação de uma rota GET
```python
@app.get("/api/projectlist")
def returnAll():
    with connection:
        with connection.cursor() as cursor:
            cursor.execute(RETURN_ALL)
            projects = cursor.fetchall()
            
            # Transformar a lista de listas em uma lista de dicionários
            formatted_projects = [
                {"id": str(project[0]), "name": project[1], "info": project[2]}
                for project in projects
            ]
            
            return jsonify(formatted_projects)  # Retornar diretamente a lista de projetos
```

O código define uma rota GET /api/projectlist que:

1. Conecta ao banco de dados usando o contexto de gerenciamento de conexão.
2. Cria um cursor para executar uma consulta SQL que seleciona todos os registros da tabela projects.
3. Obtém todos os registros retornados pela consulta.
4. Formata os registros de uma lista de tuplas para uma lista de dicionários com chaves significativas.
5. Retorna os dados formatados como uma resposta JSON ao cliente.

## Criação de uma rota POST
```python
@app.post("/api/project")
def create_project():
    data = request.get_json()
    name = data["name"]
    info = data["info"]
    with connection:
        with connection.cursor() as cursor:
            cursor.execute(CREATE_PROJECTS_TABLE)
            cursor.execute(INSERT_PROJECT, (name, info))
            project_id = cursor.fetchone()[0]
        return {"id": project_id, "message": f"Projeto {name} criado. Descrição: ({info})"}, 201
```
O código define uma rota POST /api/project que:

1. Recebe dados JSON do cliente contendo o nome e as informações do projeto.
2. Cria ou garante a existência da tabela projects no banco de dados.
3. Insere um novo projeto na tabela usando os dados recebidos.
4. Recupera o ID do novo projeto.
5. Retorna uma resposta JSON com o ID do projeto e uma mensagem de confirmação, com o código de status 201.

# Banco de dados PostgreSQL para testes

Para os testes da API, foi utilizado uma plataforma que permite a hospedagem gratuíta de bancos PostgreSQL: [Tembo](https://tembo.io/).

Após criar a conta escolha a instancia "standart" conforme a imagem abaixo.
<p align="center">
    <img src="./assets/tembo-standart.png" width="500">
</p>

Para acessar a URL do banco clique no botão "Show connection strings" dentro da instancia do banco de dados.

# Referências
[Build your first REST API with Flask and PostgreSQL](https:/www.youtube.com/watch?v=DlNIXC9SaF4)

