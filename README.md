# Telco Customer Churn Prediction

## 📌 Visão Geral do Projeto
Este projeto tem como objetivo prever o cancelamento (Churn) de clientes de uma empresa de telecomunicações. A capacidade de identificar clientes propensos a cancelar permite que a empresa tome ações preventivas de retenção, otimizando a receita e reduzindo o custo de aquisição de novos clientes.

## 📊 Insights de Negócio
Após a análise exploratória e o treinamento do modelo, identificamos que os principais fatores que influenciam o cancelamento são:
1. **Tenure (Tempo de casa):** Clientes com pouco tempo de contrato são significativamente mais propensos a cancelar.
2. **Total Charges (Cobrança Total):** Está diretamente correlacionado ao tempo de casa e ao valor mensal.
3. **Tipo de Contrato:** Contratos mensais (Month-to-month) apresentam a maior taxa de churn.

## 🛠️ Stack Tecnológica
- **Linguagem:** Python 3.11
- **Manipulação de Dados:** Pandas, NumPy
- **Visualização:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn (Random Forest)
- **Ambiente:** Jupyter Notebook (VS Code)

## 📁 Estrutura do Projeto
```text
Project_01_Telco_Churn/
├── data/
│   ── raw/
│       └── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── models/
│   └── modelo_churn_rf.pkl
├── notebooks/
│   └── 01_EDA_and_cleaning.ipynb
└── README.md
```

## 📈 Resultados do Modelo
O modelo utilizado foi o **Random Forest Classifier**, com ajuste de pesos para lidar com o desbalanceamento das classes (`class_weight='balanced'`).
- **Acurácia Geral:** 79%
- **Recall (Classe 1 - Churn):** 65%
*(O foco foi maximizar o Recall para minimizar os Falsos Negativos, garantindo que a maior parte dos clientes em risco seja identificada).*

## 🚀 Como Rodar o Projeto
1. Clone este repositório.
2. Crie um ambiente virtual e instale as dependências:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Abra o notebook `01_EDA_and_cleaning.ipynb` e execute as células em ordem.