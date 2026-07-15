# imersao_alura_dados
# Análise Exploratória de Salários na Área de Dados

## 📌 Sobre o projeto

Este projeto apresenta uma análise exploratória de dados utilizando Python e Pandas, com foco em salários de profissionais da área de dados e tecnologia.

A análise foi desenvolvida no Google Colab a partir de um dataset público contendo informações sobre ano de trabalho, nível de experiência, tipo de contratação, cargo, salário, moeda, salário convertido para dólar, localidade do funcionário, modelo de trabalho remoto, localização da empresa e porte da empresa.

O objetivo principal foi praticar etapas iniciais de análise de dados, incluindo carregamento da base, exploração das colunas, renomeação de variáveis, tratamento de categorias, verificação de valores nulos e preparação do dataset para análises futuras.

---

## 🎯 Objetivo

O objetivo deste projeto é realizar uma análise exploratória inicial para entender a estrutura de uma base de salários na área de dados.

Entre os principais objetivos estão:

- Carregar dados externos em um notebook Python;
- Visualizar as primeiras linhas da base;
- Entender a estrutura das colunas;
- Renomear colunas para facilitar a leitura;
- Traduzir códigos categóricos para valores mais claros;
- Verificar a distribuição das principais variáveis;
- Identificar valores nulos;
- Aplicar estratégias simples de tratamento de dados;
- Preparar uma base limpa para análises futuras.

---

## 🗂️ Fonte dos dados

Os dados foram carregados diretamente de um arquivo CSV hospedado no GitHub, utilizando a função `read_csv` do Pandas.

```python
df = pd.read_csv("https://raw.githubusercontent.com/guilhermeonrails/data-jobs/refs/heads/main/salaries.csv")
