# Endpoint de Classificação e Visualização de Melhorias de Feedback

## Objetivo

A funcionalidade proposta tem como objetivo melhorar a análise das sugestões de melhorias feitas pelos usuários na aplicação **AluMind**. A partir dos feedbacks armazenados em duas tabelas no banco de dados (feedback e melhorias_feedback), o sistema será capaz de:

1. Classificar as sugestões de melhorias por semelhança.
2. Ordenar as melhorias por frequência, para identificar os problemas mais recorrentes.
3. Gerar gráficos visualizando essas informações, ajudando o time de desenvolvimento a priorizar as melhorias a serem implementadas.

## Estrutura de Dados

### Tabelas no Banco de Dados

1. **Tabela: `feedback`**
   - **Objetivo**: Armazenar o feedback puro dos usuários.
   - **Campos**:
     - `id`: Identificador único do feedback.
     - `sentiment`: Classificação do feedback (POSITIVO, NEGATIVO, etc.).
     - `feedbackText`: Texto do feedback.

2. **Tabela: `melhorias_feedback`**
   - **Objetivo**: Armazenar as sugestões de melhorias e suas tags.
   - **Campos**:
     - `id`: Identificador único da sugestão de melhoria.
     - `code`: Tag associada à melhoria (ex: "EDITAR_PERFIL", "ADICIONAR_TUTORIAL").
     - `reason`: Descrição do que deve ser feito.
     - `feedbackId`: ID do feedback ao qual a melhoria está associada.

## Fluxo da Funcionalidade

### 1. Obtenção das Sugestões de Melhorias

- O sistema fará uma consulta ao banco de dados para recuperar todas as melhorias armazenadas na tabela `melhorias_feedback`.
- As melhorias serão extraídas juntamente com as tags (códigos) associadas, que podem indicar o tipo da melhoria.

### 2. Classificação das Melhorias por Semelhança

- Utilizando técnicas de **Processamento de Linguagem Natural (NLP)**, as melhorias serão classificadas por semelhança.
- Após a classificação, as melhorias serão agrupadas em categorias similares (ex: melhorias relacionadas ao perfil do usuário, melhorias de interface, etc).

### 3. Ordenação por Frequência

- As sugestões de melhorias serão ordenadas por frequência, de forma que as melhorias mais recorrentes (ou mais solicitadas) apareçam em primeiro lugar. Isso ajudará o time de desenvolvimento a identificar quais melhorias são mais urgentes e populares entre os usuários.
- A contagem de frequência será baseada nas tags associadas a cada melhoria.

### 4. Geração de Gráficos

- Para facilitar a visualização e análise das melhorias, o sistema poderá gerar gráficos através de bibliotecas para esse propósito, como **Matplotlib** ou **Seaborn**.
- Gráficos de barras ou nuvem de palavras podem ser usados para mostrar as tags mais frequentes e as categorias de melhorias mais populares.
- A visualização dos dados pode ser útil para pessoas não técnicas da equipe, para entender de forma rápida as prioridades.