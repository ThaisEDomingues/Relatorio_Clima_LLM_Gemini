🌤️ Relatório Climático Inteligente com LLM Gemini
Este projeto demonstra a integração prática entre o consumo de APIs de dados tradicionais e Modelos de Linguagem de Larga Escala (LLMs). A aplicação coleta dados meteorológicos em tempo real a partir de coordenadas geográficas e utiliza a Inteligência Artificial do Google Gemini para gerar um relatório executivo descritivo focado em tomada de decisão agrícola.

🚀 Funcionalidades
Coleta de Dados Climáticos: Integração com a API pública Open-Meteo para extração de dados de temperatura máxima e precipitação com base na latitude, longitude e período informados pelo usuário.

Engenharia de Dados com Pandas: Estruturação dos dados brutos em formato de tabela (DataFrame) e exportação automática para um arquivo consolidado em .csv.

Análise Descritiva com IA (LLM): Envio dos dados tabulares estruturados para o modelo Gemini 2.5 Flash através da nova SDK oficial do Google.

Engenharia de Prompt: Aplicação de técnicas de contextualização de persona (Meteorologista Sênior) para gerar alertas de campo práticos e personalizados.

🛠️ Tecnologias e Ferramentas Utilizadas
Linguagem: Python 3.x

Manipulação de Dados: pandas

Requisições HTTP: requests

Inteligência Artificial: google-genai (SDK Oficial do Google)

Modelo de LLM: gemini-2.5-flash

Fonte de Dados: API Open-Meteo

📋 Como Executar o Projeto
1. Pré-requisitos
Antes de rodar o código, certifique-se de instalar as dependências necessárias no seu ambiente (Terminal, VS Code ou Google Colab) usando o comando de instalação: pip install pandas requests google-genai

2. Obter a Chave de API do Gemini
Para que o modelo de IA funcione, você precisa de uma chave gratuita gerada através do site oficial do Google AI Studio.

3. Execução
Substitua a variável MINHA_API_KEY pela sua chave gerada e execute o script. O programa irá solicitar a Latitude do local desejado, a Longitude do local desejado e a Quantidade de dias para a análise.

📊 Exemplo de Saída (Output)
Ao informar os parâmetros de teste (Latitude: 25, Longitude: 25, Dias: 10), o sistema gera o fluxo completo:

I. DataFrame gerado pelo Pandas e salvo em Clima.csv:
O sistema organiza os dados com as colunas de tempo (time), temperatura máxima (temperature_2m_max) e soma de precipitação (precipitation_sum) de forma tabular e salva o arquivo localmente.

II. Relatório Executivo Gerado pela IA (Gemini):
RESUMO EXECUTIVO METEOROLÓGICO PARA MANEJO AGRÍCOLA
Período Analisado: 01 a 17 de Junho de 2026

Este resumo apresenta uma análise crítica dos dados climáticos observados com foco nas implicações diretas para o manejo agrícola. O cenário geral é de calor extremo e persistente, combinado com uma ausência quase total de precipitação...

ALERTAS PRÁTICOS PARA MANEJO DE CAMPO:

Manejo Hídrico Intensificado: Priorizar a irrigação nas horas mais frescas do dia para minimizar perdas por evaporação.

Proteção contra Estresse Térmico: Evitar operações críticas de campo entre 10h e 16h para proteger as culturas e operadores...

🔒 Boas Práticas de Segurança
Este repositório segue diretrizes de segurança cibernética. A chave de API utilizada para testes locais não foi exposta no código público, sendo tratada via substituição por strings seguras antes do envio para o GitHub.
