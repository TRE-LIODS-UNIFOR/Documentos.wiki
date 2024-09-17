# LLaMa 3.1 com LangChain

Data: 09/09/2024 - aberto

Demanda: estudar o LLM LLaMa 3.1 para entender suas funcionalidades e descobrir oportunidades de inovação

## Primeiro contato

Produzi um utilitário de linha de comando para comunicação com um servidor Ollama remoto em modos ```generate``` ‒ para prompts únicos ‒ e ```chat``` ‒ para múltiplos prompts com contexto (o que exige 'memória'). Notei que embora o ollama apresente uma API amigável e útil, muito trabalho manual estava envolvido.

Desse trabalho, saiu o seguinte repositório:

[https://github.com/rafaelsalb/ollama-client](https://github.com/rafaelsalb/ollama-client)

## LangChain

Existe uma ferramenta construída para remover o trabalho manual envolvido na comunicação com LLMs, a biblioteca **LangChain**. Essa ferramenta inclui utilitários para casos de uso que vão de um simples prompt a técnicas mais avançadas como Retrieval Augmented Generation (Geração Aprimorada por Recuperação, em tradução livre) ‒ que consiste na adição de documentos ao contexto de forma que o LLM pode recuperar dados de forma eficiente ‒ o que a torna um meio poderoso para o posterior desenvolvimento.

> O LangChain foi também uma indicação do colega Henrique.

Comecei então a produzir código que pode ser encontrado no seguinte repositório:

[https://github.com/rafaelsalb/langchain-study](https://github.com/rafaelsalb/langchain-study)

Me baseei em um projeto open source que encontrei em minhas pesquisas. O projeto é um chatbot baseado em ollama e aplica RAG. Após uma tarde estudando o código, percebi que, em geral, RAG funciona da seguinte maneira:

<center>

```mermaid
flowchart TD
    A(Carregar documentos para a memória com um DocumentLoader)
    B(Separar documentos em chunks com um TextSplitter)
    C(Transformar conteúdo em Tokens de contexto com um modelo embarcado)
    D(Armazenar tokens de contexto em um Vectorstore)
    E("Fornecer um recuperador de contexto (Retriever) ao LLM")
    F(Criar uma cadeia de prompts)
    G(Executar cadeia de prompts para gerar um resultado)

    A --> B --> C --> D --> E --> F --> G
```

</center>
<br>

Como anteriormente estudei a simplificação de documentos com o ChatGPT, decidi usar o novo estudo nessa mesma aplicação, a fim de poder comparar os resultados. E aqui está uma comparação:

-   **ChatGPT**: [Acórdão Simplificado](assets/acordao_chatgpt.md)
-   **LLaMa 3.1**: [Acórdão Simplificado](assets/acordao_llama31.md)

O principal diferencial do LLaMa 3.1 é que, por ser um modelo open source, há muitas possibilidades a mais quando comparado ao ChatGPT, que é closed source e pago.
