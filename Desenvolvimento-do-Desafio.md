# Desafio de Classificação de Feedbacks com Large Language Models (LLMs)

## Objetivo

Este desafio tem como propósito desenvolver uma solução para classificar e interpretar feedbacks dos usuários da AluMind, uma aplicação focada em bem-estar e saúde mental. A classificação dos feedbacks será realizada utilizando modelos de linguagem de grande escala (LLMs) para assegurar precisão e consistência nas respostas e sugestões de melhorias.

## Requisitos de Classificação

Os feedbacks dos usuários devem ser analisados e classificados de acordo com os seguintes critérios:

- **Classificações:**
  - **POSITIVO:** Indica feedbacks com percepções favoráveis sobre o aplicativo ou suas funcionalidades.
  - **NEGATIVO:** Refere-se a feedbacks com críticas ou insatisfações expressas pelos usuários.
  - **NEUTRO:** Feedbacks que apresentam opiniões ou observações sem um tom claramente positivo ou negativo.
  - **SPAM:** Feedbacks irrelevantes, agressivos ou sem contexto com a proposta de saúde mental e bem-estar do aplicativo. 

- **Processamento de Feedbacks Classificados como SPAM:** 
  - Feedbacks identificados como **SPAM** devem ser descartados.

## Interpretação e Segmentação de Sugestões de Funcionalidades

Para os feedbacks classificados como **POSITIVO**, **NEGATIVO** ou **NEUTRO**, o modelo de LLM deve identificar possíveis sugestões de melhorias e críticas construtivas. As sugestões extraídas devem ser:

- **Segmentadas por Funcionalidade:** Cada sugestão de melhoria deve estar associada a uma funcionalidade específica que o usuário deseja aprimorar.
- **Identificadas por Tags:** Cada melhoria proposta deve conter uma tag, ou seja, um código que representa a melhoria de forma resumida e permite identificar rapidamente a área de aprimoramento.


## Exemplos de Classificação e Sugestão

Suponha que o feedback seja:

> "O AluMind tem me ajudado muito, mas sinto falta de uma forma fácil de editar meu perfil."

Neste caso, o modelo poderia classificar o feedback como **POSITIVO** e extrair a seguinte sugestão de melhoria:

- **Tag:** `EDITOR_PERFIL`
- **Sugestão de Melhoria:** "Adicionar funcionalidade para edição de perfil."

Entretanto, caso o feedback seja:

> "Pão, queijo, haambúrger, alface e molho especial".

Muito provavelmente, o modelo classificará como **SPAM** e o feedback deve ser descartado.

## Funcionalidade Extra: Respostas Personalizadas para Feedbacks

Foi desenvolvida uma funcionalidade extra para gerar respostas personalizadas aos feedbacks dos usuários, utilizando o modelo LLM. Esta funcionalidade analisa o sentimento identificado em cada feedback (positivo, negativo, neutro) e considera as sugestões de melhorias oferecidas para criar uma mensagem de retorno apropriada. 

Por exemplo, um feedback positivo que sugere melhorias na usabilidade do perfil do usuário pode receber uma resposta automática de agradecimento, com uma menção específica de que a sugestão será considerada para futuras atualizações.


## Links para Documentação das Camadas do Projeto

- **Controller**: [Detalhes sobre a camada Controller](https://github.com/FelipeMDB-UNESP/AluMind/wiki/Controller) - Explicação sobre a implementação das rotas e endpoints para manipulação de feedbacks e resposta aos usuários.
- **Service**: [Documentação da camada Service](https://github.com/FelipeMDB-UNESP/AluMind/wiki/Service) - Informações sobre a lógica de negócios e o uso do modelo de LLM para classificação e resposta de feedbacks.
- **Repository/Banco de Dados**: [Guia da camada Repository e Banco de Dados](https://github.com/FelipeMDB-UNESP/AluMind/wiki/Repository) - Descrição da camada de persistência, incluindo as configurações de acesso ao banco de dados e mapeamento das entidades.




