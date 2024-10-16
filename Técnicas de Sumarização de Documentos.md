# Técnicas de Sumarização de Documentos

Data: Setembro/24 - aberto

Assuntos: Inteligência Artificial, LLMs, Python, LangChain, LLaMa 3.2

## Como sumarizar um documento usando um LLM?

Um dos diferenciais dos LLMs é a capacidade de extrair informações de documentos. Para fazer isso, utilizam-se técnicas de **RAG** (Retrieval-Augmented Generation).

Ao longo desse guia, será usado o modelo LLaMa 3.2 com a biblioteca LangChain, para Python.

# Técnicas de sumarização

## Stuff chain

Uma cadeia de prompts que incluem trechos da fonte.

Por exemplo:

#### Humano
```
Com base nos seguintes trechos de 'Meditações', de Marco Aurélio, responda às perguntas:

\```
Do meu avô Verus, aprendi boas maneiras e a governar meu temperamento.

Da reputação e lembrança do meu pai, a modéstia e um caráter viril.

Da minha mãe, a piedade e a beneficência, e a abstinência, não apenas de ações malignas, mas até mesmo de pensamentos malignos; além disso, a simplicidade em meu modo de viver, bem distante dos hábitos dos ricos.
\```

* De quem Marco Aurélio aprendeu boas maneiras?
* De quem Marco Aurélio aprendeu a modéstia?
* De quem Marco Aurélio aprendeu a piedade e a beneficência?
```

#### LLM
```
Agora que temos os trechos, posso responder às suas perguntas!

De acordo com o trecho, podemos concluir:

1. De quem Marco Aurélio aprendeu boas maneiras?
   - Aprendeu de seu avô Verus.

2. De quem Marco Aurélio aprendeu a modéstia?
   - Aprenderam da reputação e lembrança do seu pai.

3. De quem Marco Aurélio aprendeu a piedade e a beneficência?
   - Aprenderam de sua mãe
```

### Como automatizar

É possível escolher os trechos que serão incluidos no prompt de forma programática, e isso é essencial. Afinal, seria inconveniente procurar todos os trechos relevantes e listá-los para enviar ao LLM. Para isso, existem três componentes no processo de RAG:

1. **Modelo de Embedding**: um modelo que converte texto legível para humanos em vetores de tamanho fixo, com valores de ponto flutuante que representam o valor semântico de palavras ou sentenças. Esses vetores são chamados de _embeddings_.
2. **Vectorstore**: um banco de dados que armazena os _embeddings_.
3. **Retriever**: apresenta uma interface para buscar entradas relevantes no _vectorstore_.

Conhecendo esses três componentes, pode-se construir o seguinte procedimento que será a base das Stuff chains:

#### Construindo base de conhecimento

```mermaid
graph LR
A(Particionar texto original) --> B(Gerar embeddings para cada trecho)
B --> C(Armazenar embeddings no _vectorstore_)
```

##### Exemplo:

```python
from langchain_chroma import Chroma # Chroma é um vectorstore
from langchain_ollama import OllamaEmbeddings # Interface para os modelos de embeddings
from langchain_text_splitters import RecursiveCharacterTextSplitter # Para particionar o texto
from langchain_core.documents import Document
from langchain_core.vectorstores.base import VectorStoreRetriever

from typing import List

# Carregando fonte
documento: Document = Document(page_content="Do meu avô Verus, aprendi boas maneiras e a governar meu temperamento. Da reputação e lembrança do meu pai, a modéstia e um caráter viril. Da minha mãe, a piedade e a beneficência, e a abstinência, não apenas de ações malignas, mas até mesmo de pensamentos malignos; além disso, a simplicidade em meu modo de viver, bem distante dos hábitos dos ricos.")

# Criando particionador
splitter: RecursiveCharacterTextSplitter = RecursiveCharacterTextSplitter(
    chunk_size=64, # tamanho de cada trecho, em tokens
    chunk_overlap=0 # sobreposição de trechos, ajuda a relacionar trechos próximos
)

# Particionando
chunks: List[Document] = splitter.split_documents([documento])

# Criando modelo de embeddings
embeddings_model: OllamaEmbeddings = OllamaEmbeddings(
    base_url='http://localhost:11434',
    model='nomic-embed-text', # pode ser qualquer outro modelo
)

# Criando e populando vectorstore
vectorstore: Chroma = Chroma(
    embedding_function=embeddings_model
)
vectorstore.add_documents(documents=chunks)

# Criando retriever
retriever: VectorStoreRetriever = vectorstore.as_retriever()

# Buscando entradas semelhantes
print(retriever.invoke("Do meu avô"))

'''
[Document(metadata={}, page_content='Do meu avô Verus, aprendi boas maneiras e a governar meu'), Document(metadata={}, page_content='um caráter viril. Da minha mãe, a piedade e a beneficência, e a'), Document(metadata={}, page_content='temperamento. Da reputação e lembrança do meu pai, a modéstia e'), Document(metadata={}, page_content='abstinência, não apenas de ações malignas, mas até mesmo de')]
'''
```

#### Extrair informações

Seja para resumir ou fazer perguntas, o processo é o mesmo, mudando apenas a missão passada ao LLM pelo prompt. O fluxo dessa operação é algo assim:

<center>

```mermaid
graph TD
A(Receber prompt) --> B
B(Gerar embeddings para prompt) --> C
C(Encontrar _k_ entradas mais semelhantes dentro do vectorstore) --> D
D(Incluir entradas no prompt)
```

</center>

##### Exemplo

```python
from langchain.prompts import PromptTemplate
from langchain_ollama import ChatOllama
from langchain_core.runnables.base import Runnable
from langchain_core.messages.ai import AIMessage

# Criando template de prompt
prompt: PromptTemplate = PromptTemplate.from_template(
    """
    Responda à pergunta, com base nos seguintes trechos de "Meditações", de Marco Aurélio. Se não souber a resposta, diga que não sabe.

    ### CONTEXTO
    \```
    {context}
    \```
    ### FIM DO CONTEXTO

    {question}

    Resposta concisa:
    """
)

# Primeira pergunta
pergunta_1 = "De quem Marco Aurélio aprendeu a modéstia?"

# Buscando trechos relevantes da base de conhecimento:
results: List[Document] = retriever.invoke(pergunta_1)
'''
[Document(metadata={}, page_content='temperamento. Da reputação e lembrança do meu pai, a modéstia e'), Document(metadata={}, page_content='pensamentos malignos; além disso, a simplicidade em meu modo de'), Document(metadata={}, page_content='Do meu avô Verus, aprendi boas maneiras e a governar meu'), Document(metadata={}, page_content='abstinência, não apenas de ações malignas, mas até mesmo de')]
'''

relevant: List[str] = [doc.page_content for doc in results[:3]] # selecionando os 3 trechos mais relevantes
context: str = "\n\n".join(relevant)

llm: ChatOllama = ChatOllama(
    base_url='http://localhost:11434',
    model='llama3.2',
)

chain: Runnable = prompt | llm
result: AIMessage = chain.invoke(
    {
        'question': pergunta_1,
        'context': context,
    }
)
print(result.content)
'''
De seu pai.
'''
```
