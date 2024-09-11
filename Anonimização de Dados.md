# Anonimização de Dados

**Relatório de atividades e pesquisa**

| Autores |
| ------- |
| Henrique Façanha Dutra |
| Rafael da Silva Albuquerque |

Data: 30/08/24

# Resumo

Frente à demanda de anonimizar dados de forma fácil para uso seguro com o ChatGPT, iniciamos nossos estudos sobre as técnicas de anonimização de dados e os cuidados que devem ser tomados para alcançar uma anonimização segura e confiável.

Ao fim, produzimos:

- Um [script para anonimização de dados tabulares](https://github.com/TRE-LIODS-UNIFOR/anonimizacao);

- Um [resumo sobre anonimização de dados](https://github.com/rafaelsalb/anotacoes-liods/blob/main/Anonimiza%C3%A7%C3%A3o%20de%20Dados.md);

O projeto acabou sendo pausado.

# Estudo

O primeiro passo foi entender mais sobre o que é anonimização de dados e como executá-la. Para isso, fizemos algumas leituras:

*   [Estudo técnico sobre anonimização de dados na LGPD: Uma Visão de Processo Baseado em Risco e Técnicas Computacionais](https://www.gov.br/anpd/pt-br/documentos-e-publicacoes/documentos-de-publicacoes/estudo_tecnico_sobre_anonimizacao_de_dados_na_lgpd_uma_visao_de_processo_baseado_em_risco_e_tecnicas_computacionais.pdf), da ANPD;
*   [Guide to Basic Anonymisation](https://www.pdpc.gov.sg/-/media/files/pdpc/pdf-files/advisory-guidelines/guide-to-basic-anonymisation-(updated-24-july-2024).pdf), da PDPC (Singapura).

# Aplicação

Em resumo, a aplicação dos estudos foi feita por meio de scripts em Python para tratamento de dados tabulares.

## Tecnologias usadas

-   Python
-   Pandas
-   Numpy
-   Matplotlib

## Repositório

O código está disponível em https://github.com/TRE-LIODS-UNIFOR/anonimizacao. A ausência de um README compreensivo se explica pela priorização de demandas.

# Por que anonimizar?

Proteger dados sensíveis que identificam pessoas.

Por conta disso, a principal preocupação é o **Risco de Reidentificação**.

# Técnicas de anonimização

Várias técnicas de anonimização existem, cada uma adequada para contextos e tipos de dados diferentes. Algumas delas são:

1.  **Máscara**: substituir uma parcela dos caracteres de um campo por um caratere. Ex:

```mermaid
flowchart TD
    A["João da Silva"] -->|Máscara| B("**********lva");
```

2.  **Generalização**: substituir números por amplitudes.
Ex:

```mermaid
flowchart TD
    A["8"] --> B("6-10");
    C["2"] --> D("0-5");
```

3.  **Perturbação**: adicionar ruído aos números.
Ex:

```mermaid
flowchart TD
    A["1.9"] --> B("1.8754");
    C["-2.0"] --> D("-1.955584");
```

Para mais informações, veja a seção de Referências Adicionais.

# Referências Adicionais

-   [Anonimização de Dados](https://github.com/TRE-LIODS-UNIFOR/Documentos/wiki/assets/Anonimiza%C3%A7%C3%A3o%20de%20Dados.pdf)
