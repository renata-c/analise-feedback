# Classificação de Sentimento de Feedbacks com LLM

Este projeto realiza a **classificação de sentimento** de feedbacks de clientes utilizando um modelo de linguagem (LLM) via API (Groq).

## Descrição
O notebook implementa um pipeline que:
- Carrega um arquivo `reviews.csv` com feedbacks de clientes
- Verifica a presença de valores nulos ou vazios
- Envia cada feedback ao modelo de linguagem para classificar o sentimento como **Positivo, Negativo ou Neutro**
- Adiciona a classificação como uma nova coluna ao DataFrame
- Salva o DataFrame atualizado em `reviews_com_sentimento.csv`

## Tecnologias utilizadas
- Python
- Jupyter Notebook
- Pandas para manipulação de dados
- LLM via API (Groq) para análise de sentimento
- dotenv para gerenciamento de variáveis de ambiente
