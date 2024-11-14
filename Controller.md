# Documentação da Controller - `FeedbackController`

A classe `FeedbackController` é responsável por gerenciar as requisições HTTP relacionadas ao recebimento e processamento de feedbacks dos usuários no aplicativo AluMind. Ela interage com o serviço `FeedbackService`, que realiza a lógica de interpretação e classificação dos feedbacks.

## Endpoints Disponíveis

### 1. `GET /feedbacks`

Este endpoint é utilizado para testar se a API está funcionando corretamente. Ele retorna uma resposta simples de saudação.

#### Exemplo de resposta:
```json
"Hello world!"
```
### 2. `POST /feedbacks`

Este endpoint recebe um feedback enviado pelo usuário, realiza a classificação e interpretação desse feedback e retorna uma resposta estruturada com as sugestões de melhorias, caso existam. Envia também uma resposta personalizada ao feedback do usuário

#### Request:
- **URL:** `/feedbacks`
- **Método:** `POST`
- **Corpo (Body):** O corpo da requisição deve ser um objeto JSON no formato `FeedbackRequest`, contendo o texto do feedback.

#### Exemplo de requisição:
```json
{
  "feedbackText": "Adoro o aplicativo! Acho que poderia ter mais funcionalidades para personalizar o perfil."
}
```
#### Response:
A resposta será um objeto `FeedbackResponse`, que contém:
- A classificação do feedback (`POSITIVO`, `NEGATIVO`, `NEUTRO` ou `SPAM`).
- Uma lista de sugestões de melhorias, com as tags e descrições correspondentes.

#### Exemplo de resposta:
```json
{
    "id": 1,
    "sentiment": "POSITIVO",
    "requestedFeatures": [
        {
            "code": " EDITOR_PERFIL",
            "reason": " Implementar funcionalidade de edição de perfil no aplicativo."
        }
    ],
    "feedbackResponse": "Olá! Agradecemos muito pelo seu feedback positivo e por compartilhar conosco o quanto o Alumind está ajudando você. É ótimo saber que estamos cumprindo nossa missão de proporcionar bem-estar e cuidado com a saúde mental por meio do nosso aplicativo."
}

```

### Dependências:
- **FeedbackService**: A classe de serviço que contém a lógica de negócios para interpretar e classificar os feedbacks dos usuários.
- **FeedbackRequest**: DTO (Data Transfer Object) que representa o feedback enviado pelo usuário.
- **FeedbackResponse**: DTO que representa a resposta estruturada retornada pela API, incluindo a classificação, as melhorias sugeridas e a resposta personalizada.

### Funcionamento:
- Quando um feedback é enviado via `POST`, o `FeedbackController` invoca o método `FeedbackInterpreter` da classe `FeedbackService`.
- O serviço `FeedbackService` classifica o feedback como `POSITIVO`, `NEGATIVO`, `NEUTRO` ou `SPAM`.
- Se o feedback for classificado como `SPAM`, ele será ignorado, sem sugestões de melhorias.
- Caso o feedback seja válido, o serviço também gera sugestões de melhorias, cada uma com uma tag associada que descreve a área de melhoria proposta.

### Considerações Técnicas:
- **Uso do `@RestController`**: A anotação `@RestController` é usada para definir esta classe como um controlador REST, permitindo o retorno direto de dados no formato JSON.
- **Uso do `@RequestMapping`**: A anotação `@RequestMapping("/feedbacks")` define o caminho base para todos os endpoints desta controller.
- **Uso do `@RequiredArgsConstructor`**: Esta anotação do Lombok gera automaticamente o construtor com os campos finais (não-nulos) da classe, simplificando a injeção de dependências.


