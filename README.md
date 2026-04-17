# 🤖 Modelo Preditivo - E-commerce

## 📌 Objetivo

Desenvolver um modelo de Machine Learning para prever padrões de compra em um dataset de e-commerce, aplicando boas práticas de tratamento de dados, modelagem e avaliação.

---

## 🛠️ Tecnologias Utilizadas

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Jupyter Notebook

---

## 📂 Estrutura do Projeto

```
ml-ecommerce/
 ├── modelo_preditivo.ipynb
 ├── data.xlsx
 ├── images/
 │   ├── data_leakage_exemplo.jpeg
 │   ├── modelo_corrigido.jpeg
 │   └── resultado_modelo.jpeg
 └── README.md
```

---

## 🧹 Tratamento de Dados

* Remoção de valores nulos na coluna **Description**
* Exclusão de devoluções (Quantity < 0)
* Criação da variável **Revenue (Receita)**

---

## ⚠️ Problema Identificado: Data Leakage

Durante o desenvolvimento inicial, o modelo apresentou **100% de acurácia**, o que indicou um problema.

Isso ocorreu porque as variáveis utilizadas como entrada (**Quantity** e **UnitPrice**) estavam diretamente relacionadas à variável alvo (**Revenue**), permitindo previsões triviais.

### 📸 Exemplo do problema

![Data Leakage](images/data_leakage_exemplo.jpeg)

---

## 🔧 Correção Aplicada

O problema foi reformulado para evitar vazamento de dados:

* Nova variável alvo: **HighQuantity**
* Objetivo: prever se um produto será comprado em grande quantidade
* Uso de variáveis independentes adequadas

---

## 📊 Resultado do Modelo

Após a correção, o modelo apresentou:

* **Accuracy ~ 70%**
* Resultado mais realista e aplicável

### 📸 Resultado do modelo

![Resultado](images/modelo_corrigido.jpeg)

---

## 🧠 Interpretação dos Resultados

* O modelo consegue identificar padrões de compra com desempenho razoável
* Há diferença entre precisão e recall entre as classes
* O modelo tende a identificar melhor compras em maior volume
* Existe espaço para melhorias com novas variáveis

---

## 📌 Principais Aprendizados

* Nem toda alta acurácia representa um bom modelo
* Data Leakage pode comprometer completamente o resultado
* A escolha das variáveis é essencial
* Métricas como precision e recall são fundamentais para avaliação

---

## 🚀 Possíveis Melhorias

* Adicionar mais variáveis (ex: país, categoria de produto)
* Testar outros modelos de Machine Learning
* Aplicar validação cruzada
* Ajustar hiperparâmetros

---

## 👨‍💻 Autor

Gabriel Faria
