# Objetivo
Esse front-end servirá para fazer requisições para a API construída no projeto [Como criar uma API com Flask](https://github.com/TRE-LIODS-UNIFOR/Documentos/wiki/Como-criar-uma-API-com-Flask)

Repositório completo do projeto: [front-end-TRE](https://github.com/TRE-LIODS-UNIFOR/front-end-TRE) 
# Criando um projeto React com Vite

1. Comece criando um novo projeto Vite:
    
    ```bash
    npm create vite@latest
    ```
    
2. Nomeie o projeto como **“first-react-project”**
3. Na parte de framework, selecione **“React”**
4. Na parte de variante, selecione **“JavaScript”**
5. Acesse o diretório criado, instale as dependências e depois abra-o com o VS Code:
    
    ```bash
    cd first-react-project
    npm install
    code .
    ```
    
6. Na pasta “src”, exclua todo o conteúdo e mantenha apenas os arquivos “App.jsx” e “main.jsx” com o seguinte conteúdo:
    
    App.jsx
    
    ```jsx
    export default function App() {
      return (
        <div className="App">
          <h1>Olá, mundo!</h1>
        </div>
      )
    }
    ```
    
    main.jsx
    
    ```jsx
    import React from 'react'
    import ReactDOM from 'react-dom/client'
    import App from './App'
    
    ReactDOM.createRoot(document.getElementById('root')).render(
      <React.StrictMode>
        <App />
      </React.StrictMode>,
    )
    ```
    
    Obs: a TAG <App /> importa o componente App
    
    ![Captura do código](assets/img-1.png)
    
7. Execute o projeto:
    
    ```bash
    npm run dev
    ```
    
8. Acrescente o seguinte código ao componente “App.jsx” e veja o navegador atualizar

# Criação da estrutura para fazer requisições GET
Para mostrar os dados armazenados no DB utilizado no projeto [Como criar uma API com Flask](https://github.com/TRE-LIODS-UNIFOR/Documentos/wiki/Como-criar-uma-API-com-Flask), será necessário realizar requisições GET a partir do front-end. Para isso, será utilizada a biblioteca axios que simplifica o processo de requisições HTTP no React. Além disso, também será necessário a utilização do **useState** e do **useEffect** que já são nativos do framework.

   1. Vamos começar baixando o pacote axios. Execute o comando abaixo no terminal dentro do diretório do seu projeto.
      ```Bash
          npm install axios
      ```
   2. Agora vamos começar importando as dependencias no arquivo **App.jsx**
      ```JavaScript
          import { useState, useEffect } from "react";
          import axios from "axios";
      ```
   3. Vamos criar um estado para armazenar os valores recebidos a partir da requisição e, posteriormente, atualizá-lo sempre que uma nova informação for enviada para o DB
      ```JavaScript
          const [data, setData] = useState([]);
      ```
   
      **Observação:** no React, o "state" (ou estado) é uma maneira de armazenar e gerenciar informações que podem mudar ao longo do tempo em um componente. Por exemplo, pode ser usado para armazenar dados de um formulário, o status de um botão, ou a lista de itens em uma lista. Sempre que o estado muda, o React atualiza automaticamente a interface do usuário para refletir essas mudanças.

   4. Criação da função para buscar os dados via requisição GET
      ```JavaScript
        // Função para buscar dados
        const fetchData = async () => {
          try {
            const response = await axios.get("http://localhost:5000/api/projectlist");
            setData(response.data);
          } catch (error) {
            console.error("Error fetching data:", error);
          }
        };
      ```

      **Observação:** será necesário utilizar o hook **useEffect** para que, quando o componente App for renderizado pela primeira vez, seja feita uma requisição para buscar os dados da API. Para isso, basta utilizar o **useEffect** sem a declaração de dependencias ("[ ]"):
      
      ```JavaScript
        useEffect(() => {
          fetchData();
        }, []);
      ```

   5. Por fim, basta adicionar o HTML necessário para exibir o conteúdo devolvido pela API. Para isso vamos utilizar a função **"map()"**:
      ```HTML
      <div className="dataArea">
            <h2>Projetos</h2>
            <ul>
              {data.map((item) => (
                <div key={item.id}>
                  <h3>{item.name}</h3>
                  <p>{item.info}</p>
                  <br />
                </div>
              ))}
            </ul>
          </div>
        </div>
      ```
# Criação da estrutura para fazer requisições POST
1. Se seguiu os passos anteriores e já possui o axios instalado e as dependencias importadas. Será necessário apenas declarar os estados necessários para executar as requisições POST. 

    Para isso, será necessário o uso de dois estados: um para armazenar o nome do projeto e o outro para armaznar a descrição.
    ```JavaScript
    const [name, setName] = useState("");
    const [info, setInfo] = useState("");
    ```

2. Será necessário criar uma função que irá atualizar os dados do estado "data" (criado no bloco anterior) toda vez que uma requisição POST seja feita. De modo que os dados recém criados sejam exibidos imediatamente. Essa função será chamada dentro da função que ira executar a requisição post.
   
    ```JavaScript
    const handleDataCreated = async () => {
      await fetchData();
    };
    ```
3. Criação da função para buscar os dados via requisição POST
    ```JavaScript
    const createData = async () => {
      if (!name.trim() || !info.trim()) {
        console.error("Nome e descrição presisam ser preenchidos!");
        return;
      }

      const newData = {
        name,
        info,
      };

      try {
        await axios.post("http://localhost:5000/api/project", newData, {
          headers: {
            "Content-Type": "application/json",
          },
        });
        setName("");
        setInfo("");
        handleDataCreated(); // Atualiza a lista de dados
      } catch (error) {
        console.error("Error creating data:", error);
      }
    };
    ```
  4. Por fim, basta adicionar o HTML para permitir que o usuário faça o input dos dados.
      ```JavaScript
      <div className="inputArea">
        <h2>Inserir novo projeto</h2>
        <input
          type="text"
          placeholder="Nome"
          value={name}
          onChange={(e) => setName(e.target.value)}
        />
        <textarea
          placeholder="Descrição"
          value={info}
          onChange={(e) => setInfo(e.target.value)}
        />
        <button onClick={createData}>Inserir</button>
      </div>
      ```
# CSS básico para estilizar a estrutura criada
No arquivo **main.jsx** faça a importaçao do arquivo CSS que será utilizado
```JavaScript
import './globals.css'
```

Em seguida, crie o arquivo **globals.css** e utilize o código abaixo:

```CSS
* {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
    Oxygen, Ubuntu, Cantarell, "Open Sans", "Helvetica Neue", sans-serif;
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.app {
  background-color: #242424;
  display: flex;
  flex-direction: row;
  min-height: 100vh;
}

.inputArea {
  background-color: #808080;
  border-radius: 0.8rem;
  margin: 3rem;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  height: fit-content;
  width: 20rem;

}

.inputArea > h2 {
  margin: 1.2rem;
}

.inputArea > input,
textarea {
  color: #000000;
  background-color: #c0c0c0;
  border: none;
  margin: 0.5rem;
  padding: 0.2rem 1rem;
  border-radius: 0.8rem;
  width: 100%;
  resize: none;
}
.inputArea > button {
  color: #000000;
  background-color: #c0c0c0;
  border: none;
  margin: 1.2rem;
  padding: 0.5rem 1.2rem;
  border-radius: 0.8rem;
  width: fit-content;
  font-weight: 700;

}

.inputArea >button:hover{
    outline: 0.2rem solid #183E0C;
    cursor: pointer;
    
}

.dataArea {
  background-color: #808080;
  border-radius: 0.8rem;
  margin: 3rem;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  align-items: start;
  height: fit-content;
  width: 20rem;
}

.dataArea > h2 {
  margin: 1.2rem;
  align-self: center;
}

.dataArea > h3,
p {
  margin: 0 1.2rem;
}

.errorMessage {
  margin: 0.2rem;
  padding: 0.2rem 1rem;
  border-radius: 0.8rem;
  background-color: #eb3324;
  font-weight: 600;
}

```