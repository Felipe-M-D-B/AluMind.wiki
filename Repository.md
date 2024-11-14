# Documentação das Entidades

# Entidade `FeedbackEntity`

### Descrição
A entidade `FeedbackEntity` representa os feedbacks fornecidos pelos usuários no sistema AluMind. Cada feedback contém um texto e uma classificação (sentimento), como POSITIVO, NEGATIVO ou INCONCLUSIVO.

### Atributos

- **id (Long)**: Identificador único do feedback. Este campo é gerado automaticamente pelo banco de dados.
- **sentiment (Sentiment)**: Classificação do feedback, baseada em um `Enum` que pode ser `POSITIVO`, `NEGATIVO`, `INCONCLUSIVO` ou `SPAM`. Este campo é armazenado como uma string no banco de dados.
- **feedbackText (String)**: Texto do feedback fornecido pelo usuário.

### Anotações

- **@Entity**: A entidade está mapeada para uma tabela no banco de dados.
- **@Table(name = "feedback")**: Define o nome da tabela no banco de dados onde os feedbacks serão armazenados.
- **@Id**: Marca o campo `id` como a chave primária da tabela.
- **@GeneratedValue(strategy = GenerationType.IDENTITY)**: Define que o ID será gerado automaticamente pelo banco de dados.
- **@Enumerated(EnumType.STRING)**: A enumeração `Sentiment` será armazenada como uma string no banco de dados.

### Exemplo de uso
```java
FeedbackEntity feedback = new FeedbackEntity();
feedback.setSentiment(Sentiment.POSITIVO);
feedback.setFeedbackText("Estou adorando o app! É muito útil e fácil de usar.");
feedbackRepository.save(feedback);
```

# Entidade `MelhoriasFeedbackEntity`

## Descrição
A entidade `MelhoriasFeedbackEntity` representa as sugestões de melhorias associadas a um feedback. Cada melhoria é identificada por uma tag (`code`) e uma explicação do que deve ser feito (`reason`).

## Atributos

- **id (Long)**: Identificador único da melhoria. Este campo é gerado automaticamente pelo banco de dados.
- **code (String)**: A tag que identifica o tipo da melhoria (por exemplo, `EDITAR_PERFIL`, `ADICIONAR_TUTORIAL`).
- **reason (String)**: Descrição da melhoria sugerida, explicando o que precisa ser feito.
- **feedbackId (Long)**: ID do feedback ao qual esta melhoria está associada.

## Anotações

- **@Entity**: A entidade está mapeada para uma tabela no banco de dados.
- **@Table(name = "melhorias_feedback")**: Define o nome da tabela no banco de dados onde as melhorias serão armazenadas.
- **@Id**: Marca o campo `id` como a chave primária da tabela.
- **@GeneratedValue(strategy = GenerationType.IDENTITY)**: Define que o ID será gerado automaticamente pelo banco de dados.

## Exemplo de Uso

```java
MelhoriasFeedbackEntity melhoria = MelhoriasFeedbackEntity.builder()
        .code("EDITAR_PERFIL")
        .reason("Adicionar funcionalidade de edição de perfil no app.")
        .feedbackId(feedback.getId())
        .build();
melhoriasFeedbackRepository.save(melhoria);
