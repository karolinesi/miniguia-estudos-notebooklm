# 🤖 IA aplicada à Análise Exploratória de Dados (EDA)

## 📌 Contexto

A Análise Exploratória de Dados (EDA) é uma etapa fundamental no processo analítico, responsável por identificar padrões, inconsistências e gerar hipóteses iniciais.

Com o avanço de modelos de linguagem (LLMs), surge a possibilidade de **acelerar e potencializar o processo de EDA**, automatizando interpretações, levantando hipóteses e auxiliando na geração de insights.

No entanto, o uso de IA nesse contexto traz desafios importantes, como:

* superficialidade das análises
* respostas genéricas
* risco de interpretações incorretas

---

## 🎯 Objetivos

Este projeto tem como objetivo:

* Avaliar como a IA pode apoiar a análise exploratória de dados (EDA)
* Identificar limites e riscos no uso de LLMs para análise de dados
* Desenvolver prompts mais eficientes para extrair insights relevantes
* Criar um mini guia prático de uso de IA em EDA

---

## 📚 Curadoria de Fontes

As seguintes fontes foram utilizadas e inseridas no NotebookLM:

1. "An Introduction to Statistical Learning"
   Link: https://www.statlearning.com/

2. "Python Data Science Handbook" — Jake VanderPlas
   Link: https://jakevdp.github.io/PythonDataScienceHandbook/

3. "Pandas Documentation – Exploratory Data Analysis"
   Link: https://pandas.pydata.org/docs/

4. "Google Data Analytics Professional Certificate (materiais públicos)"
   Link: https://www.coursera.org/professional-certificates/google-data-analytics

5. Artigo: "Exploratory Data Analysis (EDA) Techniques"
   Link: https://towardsdatascience.com/

---

## 🧪 Engenharia de Prompts e Cicatrizes

### 🔹 Prompt 1 (Inicial – Genérico)

**Pergunta:**
"Analise esse dataset e me diga insights importantes"

**Problema encontrado:**

* Respostas superficiais
* Insights genéricos
* Falta de direcionamento

---

### 🔹 Prompt 2 (Com contexto)

**Pergunta:**
"Considere um dataset de vendas com colunas: data, produto, região, valor. Quais análises exploratórias são mais relevantes?"

**Melhoria:**

* Respostas mais estruturadas
* Sugestão de métricas úteis

**Limitação:**

* Ainda pouco específico
* Não prioriza decisões

---

### 🔹 Prompt 3 (Orientado a negócio)

**Pergunta:**
"Você é um analista de dados. Analise um dataset de vendas e identifique:

* padrões de crescimento
* sazonalidade
* possíveis problemas operacionais
* oportunidades de negócio"

**Resultado:**

* Insights mais acionáveis
* Melhor estrutura de resposta

---

### 🔹 Prompt 4 (Refinado – Melhor resultado)

**Pergunta:**
"Atue como analista sênior. Com base em um dataset de vendas contendo data, produto, região e faturamento:

1. Identifique padrões relevantes
2. Aponte anomalias
3. Sugira hipóteses de causa
4. Indique possíveis decisões de negócio"

**Resultado:**

* Respostas mais profundas
* Melhor conexão com tomada de decisão

---

### ⚠️ Principais Cicatrizes (Aprendizados)

* IA sem contexto → respostas genéricas
* IA não substitui análise crítica
* Bons prompts precisam:

  * contexto
  * objetivo claro
  * direcionamento para decisão

---

## 📘 Mini Guia de Estudo

### 📌 O que é EDA?

Processo de análise inicial dos dados com foco em:

* entender estrutura
* identificar padrões
* detectar anomalias
* gerar hipóteses

---

### 📊 Principais Técnicas

* Estatísticas descritivas
* Distribuição de variáveis
* Correlação
* Análise temporal
* Detecção de outliers

---

### 📖 Glossário

* **EDA**: Análise exploratória de dados
* **Outlier**: valor fora do padrão
* **Feature**: variável do dataset
* **Correlação**: relação entre variáveis
* **Sazonalidade**: padrões que se repetem no tempo

---

### 🤖 Prompts Reutilizáveis

1.

"Quais análises exploratórias são essenciais para entender este dataset?"

2.

"Identifique padrões, anomalias e possíveis explicações neste conjunto de dados"

3.

"Quais insights podem apoiar decisões estratégicas com base nesses dados?"

4.

"Quais perguntas eu deveria fazer sobre esse dataset?"

---

## 🚀 Conclusão

O uso de IA na análise exploratória de dados pode acelerar o processo analítico e ampliar a geração de insights.

Porém, seu uso eficaz depende diretamente da qualidade dos prompts e da capacidade crítica do analista.

A IA deve ser vista como **ferramenta de apoio**, e não como substituta da análise humana.

---

## 🔗 Entrega

Repositório criado para documentar experimentos com IA aplicada à análise de dados e engenharia de prompts no contexto de EDA.

---

## 🧠 NotebookLM – Caderno de Estudo

Para apoiar este projeto, foi utilizado o NotebookLM como ferramenta de organização e exploração das fontes.

O caderno contém:
- Materiais base utilizados
- Perguntas exploratórias
- Resumos gerados com apoio de IA
- Testes de prompts e variações

🔗 Acesse o caderno:
https://notebooklm.google.com/notebook/ce83a6a7-89b3-494f-aa94-0587f61e3a73

