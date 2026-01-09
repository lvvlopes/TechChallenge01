# Predição de Risco de Saúde Materna - Tech Challenge

Este repositório contém o projeto desenvolvido para a Fase 1 do Tech Challenge da Pós-Graduação. O projeto utiliza Machine Learning para classificar o nível de risco de saúde em pacientes gestantes com base em indicadores vitais.

## 📋 Visão Geral do Projeto

A saúde materna é uma prioridade global, e a identificação precoce de riscos durante a gravidez pode salvar vidas. Este projeto implementa um sistema de classificação que analisa sinais vitais (pressão arterial, glicemia, batimentos cardíacos, etc.) para categorizar o risco em Baixo, Médio ou Alto.

## 🚀 Tecnologias Utilizadas

- **Python 3.11**
- **Pandas & NumPy**: Manipulação e análise de dados.
- **Matplotlib & Seaborn**: Visualização de dados.
- **Scikit-Learn**: Implementação dos modelos de Machine Learning (Regressão Logística, Random Forest, SVM).
- **Jupyter Notebook**: Ambiente de desenvolvimento e documentação detalhada.

## 📂 Estrutura do Repositório

- `Maternal_Health_Risk_Project.ipynb`: Notebook principal com análise, código e documentação em Markdown.
- `data/`: Diretório contendo o dataset `Maternal_Health_Risk_Data_Set.csv`.
- `requirements.txt`: Lista de dependências para execução do projeto.
- `README.md`: Este arquivo com informações sobre o projeto.

## 🧠 Modelos Implementados

Foram utilizados três modelos clássicos para análise médica multiclasse:

1.  **Regressão Logística**: Modelo base para classificação.
2.  **Random Forest**: Algoritmo de conjunto que oferece alta precisão e identifica os principais fatores de risco.
3.  **Support Vector Machine (SVM)**: Eficaz para encontrar fronteiras de decisão em dados clínicos.

## 🛠️ Como Executar

1.  Instale as dependências:
    ```bash
    pip install -r requirements.txt
    ```
2.  Abra o Jupyter Notebook:
    ```bash
    jupyter notebook Maternal_Health_Risk_Project.ipynb
    ```

## 📊 Resultados

O projeto destaca a importância de indicadores como glicemia e pressão arterial na determinação do risco gestacional, fornecendo uma ferramenta de apoio à decisão clínica.

---
*Desenvolvido como parte do trabalho de Pós-Graduação.*
