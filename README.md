# Predição de Risco de Saúde Materna

## 📋 Visão Geral do Projeto

Este projeto, desenvolvido como parte do Tech Challenge da Fase 1 da Pós-Graduação, tem como objetivo principal a criação de um sistema inteligente capaz de prever o nível de risco de saúde em pacientes gestantes. Utilizando técnicas de Machine Learning, o sistema analisa indicadores vitais para classificar o risco em três categorias: Baixo, Médio e Alto. A identificação precoce desses riscos é crucial para o manejo adequado da gravidez e para a prevenção de complicações, contribuindo significativamente para a saúde materna.

## 💡 Contexto e Motivação

A saúde materna é uma área de grande importância na medicina, onde a capacidade de prever e mitigar riscos pode ter um impacto profundo. Este projeto busca aplicar a inteligência artificial para auxiliar profissionais de saúde na triagem e tomada de decisões, fornecendo uma ferramenta de apoio baseada em dados clínicos. O dataset utilizado foi coletado de diversas instituições de saúde, incluindo hospitais e clínicas comunitárias, através de um sistema de monitoramento de risco baseado em IoT.

## 🏗 Estrutura do Projeto

```
projeto_saude_materna/
├── data/
│   └── Maternal_Health_Risk_Data_Set.csv  # Dataset de Risco de Saúde Materna
├── Maternal_Health_EDA.ipynb              # Notebook de Análise Exploratória de Dados (EDA)
├── Maternal_Health_Risk_Project.ipynb     # Notebook principal com Modelagem de Machine Learning
├── requirements.txt                       # Dependências do projeto
└── README.md                              # Este arquivo
```

## 🚀 Tecnologias Utilizadas

- **Python 3.11**: Linguagem de programação principal.
- **Pandas**: Para manipulação e análise de dados.
- **NumPy**: Para operações numéricas de alta performance.
- **Matplotlib** e **Seaborn**: Para visualização e exploração gráfica dos dados.
- **Scikit-learn**: Biblioteca essencial para Machine Learning, utilizada na implementação dos modelos e métricas de avaliação.
- **Jupyter Notebook**: Ambiente interativo para desenvolvimento, documentação e apresentação do código e resultados.

## 📊 Notebooks do Projeto

Este projeto é composto por dois notebooks Jupyter principais, cada um com um foco específico:

1.  **`Maternal_Health_EDA.ipynb` - Análise Exploratória de Dados (EDA)**:
    *   **Objetivo**: Realizar uma investigação aprofundada do dataset para entender a distribuição das variáveis, identificar padrões, detectar anomalias e visualizar as relações entre os indicadores de saúde e o nível de risco materno. Este notebook é fundamental para a fase de compreensão dos dados e para embasar as decisões de pré-processamento e modelagem.
    *   **Conteúdo**: Inclui estatísticas descritivas, gráficos de distribuição (histogramas, boxplots, violin plots), análises de correlação (matriz de calor) e visualizações específicas que comparam os sinais vitais (Glicemia, Pressão Arterial, Frequência Cardíaca, etc.) com os diferentes níveis de risco.

2.  **`Maternal_Health_Risk_Project.ipynb` - Modelagem de Machine Learning**:
    *   **Objetivo**: Implementar o pipeline completo de Machine Learning para a predição do risco de saúde materna. Isso envolve desde o pré-processamento final dos dados até o treinamento, avaliação e comparação de múltiplos modelos de classificação.
    *   **Conteúdo**: Abrange etapas como tratamento de valores ausentes, codificação de variáveis categóricas, normalização/escalonamento de features, divisão dos dados em conjuntos de treino e teste, implementação de três modelos de classificação (Regressão Logística, Random Forest e Support Vector Machine), avaliação de desempenho com métricas como `classification_report`, `accuracy_score` e `f1_score`, e análise da importância das features.

## 🧠 Modelagem Preditiva

O projeto implementa e avalia três modelos de classificação amplamente utilizados na área médica:

1.  **Regressão Logística**: Um modelo linear robusto, utilizado como baseline para classificação multiclasse. É valorizado por sua interpretabilidade.
2.  **Random Forest**: Um algoritmo de ensemble baseado em árvores de decisão, conhecido por sua alta precisão e capacidade de lidar com relações não-lineares e identificar a importância das features.
3.  **Support Vector Machine (SVM)**: Eficaz em encontrar fronteiras de decisão complexas, especialmente útil em datasets com múltiplas dimensões e um número limitado de amostras.

Os modelos foram treinados e avaliados utilizando métricas como Acurácia e F1-Score (ponderado), com foco na capacidade de identificar corretamente os diferentes níveis de risco.

## 📈 Resultados e Conclusões

Os modelos demonstraram boa capacidade de prever o nível de risco de saúde materna. O **Random Forest** destacou-se pelo seu desempenho geral, oferecendo uma boa combinação de precisão e capacidade de generalização. A análise de importância de features revelou que a **Glicemia (BS)** e a **Pressão Arterial Sistólica (SystolicBP)** são os fatores mais determinantes para a classificação do risco.

Este sistema serve como uma ferramenta de **apoio à decisão clínica**, não substituindo o julgamento e a expertise de profissionais de saúde qualificados. Ele pode otimizar a triagem de pacientes, direcionando recursos e atenção para os casos mais críticos.

## 🛠️ Como Executar o Projeto

Para replicar e explorar este projeto, siga os passos abaixo:

1.  **Clone o Repositório**:
    ```bash
    git clone <URL_DO_SEU_REPOSITORIO>
    cd <NOME_DO_SEU_REPOSITORIO>
    ```
2.  **Crie um Ambiente Virtual (Recomendado)**:
    ```bash
    python -m venv env
    source env/bin/activate  # No Windows: .\env\Scripts\activate
    ```
3.  **Instale as Dependências**:
    ```bash
    pip install -r requirements.txt
    ```
4.  **Inicie o Jupyter Notebook**:
    ```bash
    jupyter notebook
    ```
    Seu navegador abrirá uma interface onde você poderá navegar até os notebooks `Maternal_Health_Risk_Project.ipynb` e `Maternal_Health_EDA.ipynb` e executá-los célula por célula.

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues para sugestões ou melhorias, ou enviar pull requests com novas funcionalidades ou correções.

## 📄 Licença

Este projeto está licenciado sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 🙏 Agradecimentos

À equipe da Pós-Graduação pelo desafio e à comunidade de Machine Learning pelo contínuo desenvolvimento de ferramentas e recursos que tornam projetos como este possíveis.
