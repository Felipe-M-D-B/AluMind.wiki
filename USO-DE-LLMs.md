# Integração do Azure OpenAI na Aplicação

## Objetivo

Criei uma conta no **Microsoft Azure** e utilizei o serviço **Azure OpenAI** para configurar e implementar uma instância de um modelo de linguagem GPT. Esta integração tem como objetivo fornecer funcionalidades de interpretação e análise de feedbacks dos usuários na aplicação, como, por exemplo, a classificação de sentimentos e sugestões de melhorias.

## Passos Seguidos

### 1. Criação da Conta no Azure

A primeira etapa foi a criação de uma conta na **Microsoft Azure**. Para isso, segui os seguintes passos:

- Acesse [Azure Portal](https://portal.azure.com).
- Complete o cadastro, fornecendo os dados necessários (e-mail, informações de pagamento, etc.).
- Após a criação da conta, obtive acesso ao **Azure Dashboard**, onde posso gerenciar todos os serviços da minha conta.

### 2. Ativação do Serviço Azure OpenAI

Uma vez com a conta configurada, ativei o serviço **Azure OpenAI**:

- No **Azure Portal**, pesquisei por "Azure OpenAI".
- Criei um **recurso do Azure OpenAI**, fornecendo um nome único para a instância e selecionando a região.
- Após a criação, recebi uma **chave de API** que seria usada para fazer chamadas ao serviço de modelos OpenAI, como o GPT.

### 3. Configuração do GPT

Com o recurso do **Azure OpenAI** configurado, selecionei o modelo desejado do GPT para integração com minha aplicação. Escolhi um modelo que fosse eficaz para a classificação de feedbacks e sugestões de melhorias e ao mesmo tempo gratuito, o que limitou um pouco a qualidade das respostas

Modelos do tipo GPT-4 gratuitos possuem tempo de resposta longo e um limite menor de **TOKENS** por minuto.

### 4. Integração com a Aplicação

A integração do modelo GPT na aplicação foi realizada através da seguinte abordagem:

- Utilizei a **API do Azure OpenAI** para enviar prompts e receber respostas processadas pelo modelo GPT.
- A aplicação foi configurada para fazer chamadas à API usando a **chave de API** obtida anteriormente.
- O modelo GPT foi utilizado para interpretar os feedbacks, classificando-os como **positivos**, **negativos**, **inconclusivos** ou **spam** e gerando sugestões de melhorias, quando necessário.

### 5. Exemplos de Uso

A aplicação envia os textos dos feedbacks para a API do Azure OpenAI com um prompt específico para cada tipo de análise. O modelo processa o feedback e retorna uma resposta com a classificação e sugestões de melhorias.

### 6. Segurança 

- A chave de acesso e todas as informações necessárias tiveram que ser disponibilizadas via Google Drive para facilitar análise do projeto.