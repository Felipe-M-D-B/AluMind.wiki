# Documentação do Serviço `FeedbackService`

## Descrição
O serviço `FeedbackService` é responsável por interpretar e processar feedbacks dos usuários, utilizando um modelo de linguagem (via `AzureOpenAiChatModel`) para classificar o sentimento do feedback e sugerir melhorias para o AluMind.

## Dependências
- **AzureOpenAiChatModel**: Modelo de IA usado para processar o feedback e gerar respostas e classificações.
- **FeedbackRepository**: Repositório responsável por persistir os objetos de feedback.
- **MelhoriasFeedbackRepository**: Repositório responsável por persistir as melhorias sugeridas para cada feedback.
- **FeedbackRequest**: DTO que contém o texto do feedback enviado pelo usuário.
- **FeedbackResponse**: DTO retornado ao usuário, que inclui a classificação do feedback e as melhorias sugeridas.

## Funcionalidade

### Método: `FeedbackInterpreter`
O método `FeedbackInterpreter` recebe um objeto `FeedbackRequest` com o texto do feedback e realiza os seguintes passos:

1. **Interpretação do Feedback**: 
   - Gera um *prompt* para enviar ao modelo de IA (OpenAI) utilizando o método `FeedbackInterpreterPromptBuilder`.
   - Chama o modelo de linguagem para processar o feedback e obter a resposta (classificação e sugestões de melhorias).

2. **Classificação do Feedback**:
   - Classifica o feedback como `POSITIVO`, `NEGATIVO`, `INCONCLUSIVO` ou `SPAM`. A classificação é feita com base na resposta gerada pelo modelo de IA.
   - Caso o feedback seja classificado como `SPAM`, o serviço retorna uma resposta vazia sem melhorias sugeridas.

3. **Persistência no Banco de Dados**:
   - Se o feedback for válido, ele é persistido na base de dados (`FeedbackRepository`).
   - As sugestões de melhorias (geradas pelo modelo de IA) são associadas ao feedback e também salvas no banco de dados (`MelhoriasFeedbackRepository`).

4. **Resposta Final**:
   - Retorna um objeto `FeedbackResponse`, que inclui:
     - A classificação do feedback.
     - Uma lista de melhorias sugeridas (`RequestedFeature`).
     - Uma resposta personalizada gerada pelo modelo de IA com base no feedback e nas sugestões de melhorias.

### Método: `FeedbackInterpreterPromptBuilder`
Este método é responsável por construir o prompt que será enviado ao modelo de linguagem. O prompt inclui as instruções para o modelo classificar o feedback e sugerir melhorias de acordo com as classificações.

### Método: `classifyResponse`
Este método é responsável por classificar a resposta do modelo de IA em um dos sentimentos definidos: `POSITIVO`, `NEGATIVO`, `INCONCLUSIVO`, ou `SPAM`.

### Método: `generateFeedbackResponse`
Gera uma resposta personalizada para o usuário, levando em consideração o sentimento do feedback e as melhorias sugeridas. A resposta é gerada com base no texto do feedback e nas melhorias solicitadas, utilizando o modelo de IA.

## Exemplo de Fluxo de Execução

1. O usuário envia um feedback através da API.
2. O `FeedbackController` chama o método `FeedbackInterpreter` do `FeedbackService`.
3. O serviço processa o feedback, classifica o sentimento e gera sugestões de melhorias.
4. O feedback é salvo no banco de dados e a resposta personalizada é gerada e retornada ao usuário.

## Exemplo de Resposta
Se o feedback for classificado como POSITIVO e sugerir melhorias, a resposta será estruturada da seguinte maneira:

```json
{
  "sentiment": "POSITIVO",
  "requestedFeatures": [
    {
      "code": "PERSONALIZACAO_PERFIL",
      "reason": "Adicionar funcionalidades de personalização de perfil."
    }
  ],
  "responseMessage": "Obrigado pelo seu feedback positivo! Ficamos felizes que o Alumind está ajudando você."
}
