# Protótipo incial com Flask-Connexion

O protótipo foi desenvolvido a partir de dois tutorias distintos, um para o funcionamento geral da API e a conexão com o Banco de Dados, e outro para a implementação de um token de autenticação via jason (JWT).

## Localização dos tutoriais

### Tutorial básico - RealPython

Links do tutorial:
- [Python REST APIs With Flask, Connexion, and SQLAlchemy – Part 1](https://realpython.com/flask-connexion-rest-api/)
- [Python REST APIs With Flask, Connexion, and SQLAlchemy – Part 2](https://realpython.com/flask-connexion-rest-api-part-2/)

Esse tutorial possui ainda mais uma parte, mas que não foi necessaria para a realização do protótipo.

### Tutorial token JWT - FreeCodeCamp

Link do tutorial:
- [How to Use JSON Web Tokens for Secure Authentication in Flask Applications](https://www.freecodecamp.org/news/jwt-authentication-in-flask/)

## Documentações relevantes

Lista com as documentações das bibliotécas e frameworks utilizadas no projeto:
- [Flask](https://flask.palletsprojects.com/en/3.0.x/)
- [Connexion](https://connexion.readthedocs.io/en/latest/)
- [Flask-SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/en/3.1.x/)
- [Swagger](https://swagger.io/docs/specification/about/)
- [Flask-Marshmallow](https://flask-marshmallow.readthedocs.io/en/latest/)
- [Flask-JWT-Extended](https://flask-jwt-extended.readthedocs.io/en/stable/index.html)
- [Flask-Bcrypt](https://flask-bcrypt.readthedocs.io/en/1.0.1/index.html#)

## Banco de dados Postsgress

Para o projeto foi utilizado a versão gratuita hospedada em [Tembo](https://tembo.io/). A configuração do tipo de banco foi a standart.

## Criação do ambiente de desenvolvimento

O tutorial disponibilizado pelo RealPython utiliza versões especificas das bibliotecas, visto que esse tutorial foi publicado em 14 de novembro de 2022, algumas atualizações foram disponibilizadas o que tornou algumas configurações levemente diferentes da do tutorial.

### Ambiente virtual

Uma vez criado um novo diretória para o projeto, foi criado um ambiente virtual python utilizando:

```Windows PowerShell
PS > python -m venv venv
PS > .\venv\Scripts\activate
(venv) PS >
```

Ou em sistemas a base de UNIX:
```shell
$ python -m venv venv
$ source venv/bin/activate
(venv) $ 
```

### Flask

Flask é um framework que será responsável por gerar o servidor web do nosso projeto, é a base de todo o protótipo.
```Windows PowerShell
(venv) PS > python -m pip install Flask
```

### Connexion

O Connexion é uma biblioteca responsável por administrar os endpoints de nosso servidor, assim podemos ter todos os endpoints reunidos em um só lugar utilizando o arquivo
<span style="font-family:Courier;  color:cyan;">swagger.yml</span>, ao invés de estarem em decoradores espalhados pelo código.
```Windows PowerShell
(venv) PS > python -m pip install connexion[flask,swagger-ui,uvicorn]
```

### Marshmallow e SQLAlchemy
O SQLAlchemy é uma ORM, ou seja, permite que criemos objetos que representem as tabelas do nosso banco de dados, além de fornecer métodos para a manipulação da base de dados independentemente do tipo de SQL utilizado (oracle, mySQL, Postsgress etc).

O Marshmallow é uma biblioteca para a serializar e deserializar objetos complexos em objetos nativos do python. Foi utilizado no projeto para facilmente gerar dicionários que represente uma linha em uma tabela no banco de dados, e possui métodos prontos para retornar múltiplas linhas como um array de jason.
```Windows PowerShell
(venv) PS > python -m pip install flask-marshmallow[sqlalchemy]
```

### Psycopg2

Esta biblioteca precisou ser instalada para o funcionamento correto do SQLAlchemy com o banco de dados Postgress. Básicamente é utilizada pelo SQLAlchemy por debaixo do panos para se comunicar com um banco do tipo Postgress.

```Windows PowerShell
(venv) PS > python -m pip install psycopg2
```

### Bcrypt

É a bilioteca responsável pela a encriptação dos dados, foi utilizado no projeto para fazer a criptografia das senhas para serem armazenadas no banco de dados.

```Windows PowerShell
(venv) PS > python -m pip install flask-bcrypt
```

### JWT-Extended

É a biblioteca reponsável por gerar o token JWT, que serve para que o servidor identifique o usuário após a realização do login.

```Windows PowerShell
(venv) PS > python -m pip install flask-jwt-extended
```
## Estrutura do projeto

### app.py

O servidor web gerado pelo Flask fica no arquivo
<span style="font-family:Courier;  color:cyan;">app.py</span>. Para executar esse arquivo deve-se utilizar o comando:

```Windows PowerShell
(venv) PS > python app.py
```
Isso se dá porque devido ao uso do Connexion o comando
<span style="font-family:Courier;  color:lightgreen;"> PS > Flask app.py </span> não encontra um objeto tipo Flask, visto que esse objeto foi utilizado internamente para criar um objeto do tipo Connection.

```python
#app.py
from flask import render_template  # Remove:
import config
from database_models.models import Person

app = config.connex_app
app.add_api(config.basedir / "swagger.yml")

@app.route("/")
def home():
    people = Person.query.all()
    return render_template("home.html", people=people)


@app.route("/hello", methods=["GET"])
def hello():
    return "Hello, world!"


if __name__ == "__main__":
    app.run(host="127.0.0.1", port=8000)
```

Apesar de utilizarmos o connexition para definir os demais endepoints da api, ainda é possível definir os endpoints manualmente com os decoradores <span style="font-family:Courier;  color:lightpink;">@app.rout()</span>. No caso temos dois endpoints do tipo GET (caso nenhum método seja especificado no decorador é assumido o tipo GET), um retornando um html e outro uma string. Os detalhes para esse html estão disponíveis em mais detalhes no tutorial do RealPython, como o foco do protótipo é o backend não há necessidade de explicar detalhamente o funcinando desse html dinamico. Apenas basta saber que para o funcionamento correto desse html é necessário que o banco de dados e o acesso a ele esteja de acordo com as configurações expostas no tutorial, pois apenas é exibido em tela os componentes de uma determinada tabela no banco. Caso seja necessário reutilizar esse protótipo em outra aplicação basta remover o retorno desse html ou modificar o próprio arquivo html, o mesmo fica em <span style="font-family:Courier;  color:cyan;"> \templates\home.html</span>.

Em <span style="font-family:Courier;  color:lightpink;">app.run(host="127.0.0.1", port=8000)</span> é possível trocar o endereço e a porta em que o servidor poder ser acessado.

Em <span style="font-family:Courier;  color:lightpink;">app.add_api(config.basedir / "swagger.yml")</span> é carregador para o o servidor o arquivo que define a api, no caso assume-me que o arquivo está na raiz do diretório e se chama <span style="font-family:Courier;  color:cyan;"> swagger.yml</span>. Assim caso se queira se substitituir a api pode-se criar outro arquivo .yml e substitituir seu nome nessa linha do código.

### config.py

Esse aquivo é onde de fato o objeto <span style="font-family:Courier;  color:lightpink;">app</span> é criado e configurado. Aqui além da criação do objeto, são configurados o tonken JWT e o acesso ao banco de dados. Aqui também são criados alguns objetos auxiliares que são utilizados ao longo do projeto, esses são
<span style="font-family:Courier;  color:lightpink;">db</span>,
<span style="font-family:Courier;  color:lightpink;">ma</span>,
<span style="font-family:Courier;  color:lightpink;">jwt</span>, e
<span style="font-family:Courier;  color:lightpink;">bcrypt</span>, responsáveis por manipular o banco de dados, serializar e deserializar, administrar tokens JWT, e encriptação e decriptação respectivamente.

```python
# config.py
import os
import pathlib
import connexion
from dotenv import load_dotenv
from flask_sqlalchemy import SQLAlchemy
from flask_marshmallow import Marshmallow
from flask_jwt_extended import JWTManager
from flask_bcrypt import Bcrypt

basedir = pathlib.Path(__file__).parent.resolve()
connex_app = connexion.App(__name__, specification_dir=basedir)

app = connex_app.app

app.config['SECRET_KEY'] = 'your_strong_secret_key'
app.config["JWT_SECRET_KEY"] = 'your_jwt_secret_key'
app.config['JWT_TOKEN_LOCATION'] = ['headers']

load_dotenv()
db_psw = os.getenv("Postgress_pass")

app.config["SQLALCHEMY_DATABASE_URI"] = f"postgresql://postgres:{db_psw}@lustily-intrepid-goatfish.data-1.use1.tembo.io:5432/postgres"
app.config["SQLALCHEMY_TRACK_MODIFICATIONS"] = False

db = SQLAlchemy(app)
ma = Marshmallow(app)
jwt = JWTManager(app)
bcrypt = Bcrypt(app)
```

As linhas 16 a 18, configuram as senhas de criptografia e do token JWT e defiem que o token deve ser armanezado no header (cabeçalho) da requisição HTTP. Vale ressaltar que essas senhas não devem ser mantidas diretamente no código em um aplicação real, e deve ser senhas fortes geradas por alguma ferramenta adequada. Para os fins desse protótipo são testes locais, essa preocupação com a segurança pode ser ignorada.

As linhas 20-24 configuram o banco de dados, aqui a senha de acesso não foi armazenada diretamente no código pois ela de fato permite acesso a um banco de dados real que pode ser acessado pela web. Então a senha ficou armazenada em um arquivo <span style="font-family:Courier;  color:cyan;">.env</span> que precisa ser carredado com <span style="font-family:Courier;  color:lightpink;">load_dotenv()</span>. Assim foi possível recuperar a senha que estava marcada no arquivo <span style="font-family:Courier;  color:cyan;">.env</span> com o nome "Postgress_pass" e armazena-la na variável <span style="font-family:Courier;  color:lightpink;">db_psw</span>. A linha 23 informa a url do banco de dados, e a linha 24 apenas configura para não retornar as modificações do banco de dados no terminal que executo a servidor web.

### swagger.yml

O arquivo <span style="font-family:Courier;  color:cyan;">swagger.yml</span> é onde os endpoints da API são configurados, assim também como os elementos que podem ser enviados nas requisições e também podem configurar padrões de segurança, mas essa última função não foi utilizada no projeto.

```swagger
# swagger.yml

openapi: 3.0.0
info:
  title: "RP Flask REST API"
  description: "An API about people and notes"
  version: "1.0.0"

servers:
  - url: "/api"

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
  schemas:
    Person:
      type: "object"
      required:
        - lname
      properties:
        fname:
          type: "string"
        lname:
          type: "string"
    Message:
      type: "object"
      required:
        - nick
        - msg
      properties:
        nick:
          type: "string"
        msg:
          type: "string"
    User:
      type: "object"
      required:
        - name
        - password
      properties:
        name:
          type: "string"
        password:
          type: "string"
    Image:
      type: "object"
      required:
        - file
      properties:
        file:
          type: "string"
          format: "binary"

  parameters:
    lname:
      name: "lname"
      description: "Last name of the person to get"
      in: path
      required: True
      schema:
        type: "string"
    nick:
      name: "nick"
      description: "Nickname of a user in the chat"
      in: path
      required: True
      schema:
        type: "string"
    message_id:
      name: "message_id"
      description: "The id of a message in the chat"
      in: path
      required: True
      schema:
        type: "integer"
    username:
      name: "username"
      description: "Username of an user in the database"
      in: path
      required: true
      schema:
        type: "string"
    image_filename:
      name: "image_filename"
      description: "The filename of a message in the database"
      in: path
      required: True
      schema:
        type: "string"

paths:
  /people:
    get:
      operationId: "endpoint_functions.people.read_all"
      tags:
        - "People"
      summary: "Read the list of people"
      responses:
        "200":
          description: "Successfully read people list"
    post:
      operationId: "endpoint_functions.people.create"
      tags:
        - People
      summary: "Create a person"
      requestBody:
        description: "Person to create"
        required: True
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/Person"
      responses:
        "201":
          description: "Successfully created person"
  /people/{lname}:
    get:
      operationId: "endpoint_functions.people.read_one"
      tags:
        - People
      summary: "Read one person"
      parameters:
        - $ref: "#/components/parameters/lname"
      responses:
        "200":
          description: "Successfully read person"
    put:
      tags:
        - People
      operationId: "endpoint_functions.people.update"
      summary: "Update a person"
      parameters:
        - $ref: "#/components/parameters/lname"
      responses:
        "200":
          description: "Successfully updated person"
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/Person"
    delete:
      tags:
        - People
      operationId: "endpoint_functions.people.delete"
      summary: "Delete a person"
      parameters:
        - $ref: "#/components/parameters/lname"
      responses:
        "204":
          description: "Successfully deleted person"
  /chat:
    get:
      tags:
        - Chat
      operationId: "endpoint_functions.chat.show_log"
      summary: "All messages on the database"
      responses:
        "200":
          description: "Successfuly displayed chat"
    post:
      tags:
        - Chat
      operationId: "endpoint_functions.chat.send"
      summary: "Send a new message to the chat"
      requestBody:
        description: "Message to be sent"
        required: True
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/Message"
      responses:
        "201":
          description: "The message was successfully sent"
  /chat/{nick}:
    get:
      operationId: "endpoint_functions.chat.list_messages"
      tags:
        - Chat
      summary: "Read all messages of a person in the chat"
      parameters:
        - $ref: "#/components/parameters/nick"
      responses:
        "200":
          description: "Successfully loaded messages"
  /chat/{message_id}:
    delete:
      operationId: "endpoint_functions.chat.delete_message"
      tags:
        - Chat
      summary: "Deletes a message on the chat based on its id"
      parameters:
        - $ref: "#/components/parameters/message_id"
      responses:
        "200":
          description: "The message was deleted with success"
  /user:
    post:
      operationId: "endpoint_functions.users.login"
      tags:
        - Users
      summary: "Validates login and retrives auth token"
      requestBody:
        description: "Username and password"
        required: True
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/User"
      responses:
        "200":
          description: "The user logged in"
  /user/{username}:
    get:
      operationId: "endpoint_functions.users.hi_auth"
      tags:
        - Users
      summary: "Says hi to an authorized user"
      parameters:
        - $ref: "#/components/parameters/username"
      responses:
        "204":
          description: "User found and saluted"
        "404":
          description: "User not found"
  /image:
    post:
      operationId: "endpoint_functions.images.upload_image"
      tags:
        - Images
      summary: Upload an image
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              $ref: '#/components/schemas/Image'
      responses:
        '201':
          description: Image uploaded successfully
        '400':
          description: No file uploaded
  /image/{image_filename}:
    get:
      operationId: "endpoint_functions.images.get_image"
      tags:
        - Images
      summary: Downloads an image
      parameters:
        - $ref: "#/components/parameters/image_filename"
      responses:
        "204":
          description: "Image downloaded successfully"
        "404":
          description: "Download failed"
```

Evidentemente quando comparado aos outros arquivos do protótipo esse arquivo é bem extenso. Os detalhes de como funcionam cada campo podem ser lidos na documentação. Os elementos disponíveis podem servir de base para novas adicões futuras. Mas alguns campos valem apenas serem destacados.

A parte <span style="font-family:Courier;  color:lightpink;">components</span> define os elementos que devem ser enviados nas requisições. Essa partes estão definadas em duas categorias <span style="font-family:Courier;  color:lightpink;">schemas</span>, onde se definem objetos como arquivos e jasons, e <span style="font-family:Courier;  color:lightpink;">parameters</span> que são campos únicos como uma string ou um número.

A parte <span style="font-family:Courier;  color:lightpink;">path</span> define as URIs que seram utilizadas para consultar a API, além dos métodos e a documentação das respostas. O campo <span style="font-family:Courier;  color:lightpink;">operationId</span> define o qual função é chamada para completar a chamada, caso uma função esteja na raiz basta colocar <span style="font-family:Courier;  color:lightpink;">nome_do_arquivo.nome_da_função</span>, caso esteja em um diretório <span style="font-family:Courier;  color:lightpink;">nome_da_pasta.nome_do_arquivo.nome_da_função</span>.

### \database_models

Nesta pasta ficam os arquivos com os objetos que representam as tabelas do banco de dados e os obsjetos capazes de deserializar os mesmos. Abaixo segue o exemplo do arquivo <span style="font-family:Courier;  color:cyan;">database_models\users.py</span>.

```python
#user.py
from config import db, ma


class User(db.Model):
    __tablename__ = 'users'
    id = db.Column(db.Integer, primary_key=True, autoincrement=True)
    name = db.Column(db.String(), unique=True, nullable=False)
    password = db.Column(db.String(), nullable=False)
    admin = db.Column(db.Boolean(), default=False)


class UserSchema(ma.Schema):
    class Meta:
        model = User
        load_instance = True
        sqla_session = db.session


user_schema = UserSchema()
users_schema = UserSchema(many=True)

```

A clase <span style="font-family:Courier;  color:lightpink;">User</span> representa uma tabela no banco de dados, no caso a tabela "users". Cada atributo representa uma coluna e recebe argumentos como <span style="font-family:Courier;  color:lightpink;">unique</span> e <span style="font-family:Courier;  color:lightpink;">autoincrement</span> que são caracteristicas das colunas em uma tabela SQL. Importante ressaltar que o nome da variável deve ser o mesmo da caluna no banco de dados, assim se uma coluna se chama "id" o atributo no códido deve ser chamado de <span style="font-family:Courier;  color:lightpink;">id</span> e não algo do tipo <span style="font-family:Courier;  color:lightpink;">id_usuario</span>.

A classe <span style="font-family:Courier;  color:lightpink;">UserSchema</span> serve para criar um objeto capaz de retornar um jason que represente um objeto do tipo User. Isso é utilizado para retornar um ou mais dados de usário nas respostas do servidor.
Esses objetos são <span style="font-family:Courier;  color:lightpink;">user_schema</span> que retorna a representação de apenas um objeto do tipo <span style="font-family:Courier;  color:lightpink;">User</span>, e <span style="font-family:Courier;  color:lightpink;">users_schema</span> que retorna a representação de um array de <span style="font-family:Courier;  color:lightpink;">User</span>.

Cada tabela foi tratada em um arquivo separado. O comportamento de cada arquivo é análogo ao de <span style="font-family:Courier;  color:cyan;">user.py</span>. Não foram abordados relações nas entre as tabelas, esse tópico pode ser observado na terceira parta de tutorial do RealPython.

### \endpoint_functions

Neste diretório ficam os aquivos que possuem as funções feitas para tratas as chamadas da API, de acordo como foi definido em <span style="font-family:Courier;  color:cyan;">swagger.yml</span>. Abaixo segue o exemplo do arquivo <span style="font-family:Courier;  color:cyan;">endpoint_functions\users.py</span>.

```python
#endpoint_functions\users.py
from datetime import timedelta
from flask import abort, make_response, request, jsonify
from config import connex_app, bcrypt
from flask_jwt_extended import create_access_token, jwt_required
from database_models.users import User

app = connex_app

def login():
    user = request.get_json()
    username = user.get('name')
    password = user.get('password')

    existing_user = User.query.filter(User.name == username).one_or_none()

    if existing_user is None:
        abort(404,
              "User with that name does not exist.")

    if bcrypt.check_password_hash(existing_user.password, password):
        access_token = create_access_token(identity=existing_user.id, expires_delta=timedelta(minutes=30))
        response = {'access_token': access_token}
        return jsonify(response)
    else:
        abort(401,
              "Wrong password")


@jwt_required()
def hi_auth(username):
    token = request.headers.get('Authorization').split(" ")[1]
    user = User.query.filter(User.name == username).one_or_none()

    if user is None:
        abort(404,
              "User with that name does not exist.")
    else:
        print(user.name)
        return make_response(f"Hello, {user.name}! \n "
                             f"You have the token: {token}", 200)

```

No caso temos duas funções, <span style="font-family:Courier;  color:lightpink;">login()</span> que recebe os dados fornecidos pela requisição e valida o login fornecendo um token de autenticação, e <span style="font-family:Courier;  color:lightpink;">hi_auth()</span> que retorna uma string contendo uma saldação para um usuário caso haja um token JWT na requisição.

Como <span style="font-family:Courier;  color:lightpink;">login()</span> recebe uma requisição com um login, para receber esse jason é preciso utilizar <span style="font-family:Courier;  color:lightpink;">request.get_jason()</span> do pacote <span style="font-family:Courier;  color:lightpink;">request</span> do Flask. A senha fornecida pelo usuário é testadada pelo <span style="font-family:Courier;  color:lightpink;">bcrypt</span> e caso esteja correta,  é retornado um token JWT utilizando o método <span style="font-family:Courier;  color:lightpink;">create_access_token</span> de Flask-JWT-Extended. Importante ressaltar, que está inferido que na criação do usuário no banco de dados a senha tenha sido armazenada já criptografada pelo <span style="font-family:Courier;  color:lightpink;">bcrypt</span>.

O que faz o método <span style="font-family:Courier;  color:lightpink;">hi_auth()</span> depender de um token JWT é o decorador <span style="font-family:Courier;  color:lightpink;">@jwt_required()</span>. Como está definido que esse método recebe um <span style="font-family:Courier;  color:lightpink;">parameter</span> em <span style="font-family:Courier;  color:cyan;">swagger.yml</span>, ele também deve receber esse mesmo parametro na chamada, por isso o argumento <span style="font-family:Courier;  color:lightpink;">username</span> é passado.

### /scripts_database e /scripts_database

Nesse dois diretórios ficaram scripts de suporte para iniciar as tabelas no banco de dados e testar manualmente algum endpoint. Maior parte dos arquivos está comentada para evitar a execução acidental do script.

## Swagger UI e Artefatos prototipados

O protótipo lida com um conjunto de algumas tabelas no banco de dados, essas são a People (seguindo o tutorial da RealPython), Chat, que simula um antigo chat aberto ao público, Users, que modela um usuário com um nível de autoridade, e Image, que são imagens do tipo jpeg.

A ideia seria tratar a tabela chat como um esboço para uma tabela futura que representaria um Artigo no site, a tabela User para modelar os tipos de usuários, e a Images para fornecer as imagens necessárias.

Todos esses elementos podem ser testados a partir da interface gráfica gerada pelo swagger, que fica disponível em <span style="font-family:Courier;  color:cyan;">/api/ui/#</span>. Acessando esse endereço fica aberto para testar todos os endpoints, exceto o de saudar o usuário, pois o token JWT não foi implementado pela configuração do swagger e sim manualmente.

<img src="assets/swagger.JPG" alt="Swagger UI" style="display: block; margin-left: auto; margin-right: auto; width: 75%;" />
