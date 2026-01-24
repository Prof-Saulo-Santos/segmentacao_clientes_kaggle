# MBA: Machine Learning in Production - ITI UFSCar

## Segmentação de Clientes (Mall Customers - Kaggle)

Este projeto aplica técnicas de Aprendizado de Máquina Não Supervisionado para segmentar clientes de um shopping center com base em seus dados demográficos e comportamentais.

## 🎯 Objetivo
Identificar grupos (clusters) de clientes com perfis semelhantes utilizando dados como idade, gênero, renda anual e score de gastos, permitindo estratégias de marketing mais direcionadas.

## 📊 Dataset
O conjunto de dados utilizado é o **Mall Customer Segmentation Data** (disponível no Kaggle).

### Dicionário de Dados:
- **CustomerID:** ID único do cliente (removido da análise).
- **Gender:** Gênero do cliente (Male/Female).
- **Age:** Idade do cliente.
- **Annual Income (k$):** Renda anual em milhares de dólares.
- **Spending Score (1-100):** Pontuação atribuída pelo shopping baseada no comportamento e gastos do cliente.

## 🛠️ Tecnologias e Bibliotecas
- **Linguagem:** Python
- **Bibliotecas:**
  - `pandas`, `numpy`: Manipulação de dados.
  - `matplotlib`: Visualização de dados.
  - `sklearn`: Algoritmos de clustering (KMeans, DBSCAN, AgglomerativeClustering) e métricas.
  - `scipy`: Clusterização hierárquica (Dendograma).
  - `yellowbrick`: Visualização de métricas de cluster (Elbow, Silhouette).

## 🚀 Metodologia

O notebook explora diferentes abordagens de pré-processamento e configurações para o algoritmo K-Means.

### Pré-processamento
1.  **Limpeza:** Remoção da coluna `CustomerID` (não relevante para agrupamento).
2.  **Codificação:** Conversão da variável `Gender` para numérica (Male=1, Female=0).
3.  **Escalonamento:** Testes comparativos entre `MinMaxScaler` (preserva distribuição original) e `StandardScaler` (padronização).

### Experimentos Realizados
Foram executados 4 cenários de teste para o K-Means:
1.  **Teste 1:** Todas as features (incluindo Gender) + MinMaxScaler.
2.  **Teste 2:** Todas as features (incluindo Gender) + StandardScaler.
3.  **Teste 3:** Sem a feature `Gender` + MinMaxScaler.
4.  **Teste 4:** Sem a feature `Gender` + StandardScaler.

### Métricas de Avaliação
Para determinar a qualidade dos clusters e o número ideal ($k$), foram utilizados:
- **Método do Cotovelo (Inércia)**
- **Silhouette Score**
- **Calinski-Harabasz Score**
- **Davies-Bouldin Score**

## 📈 Resultados
Os testes indicaram diferentes números ótimos de clusters dependendo da normalização utilizada. A análise visual e métrica sugere que:
- O **Teste 4 (StandardScaler sem Gender)** obteve bons índices de separação com $k=6$, com Silhouette Score de ~0.4284 e Davies-Bouldin Score de ~0.8254.
- O **Teste 2 (StandardScaler com Gender)** sugeriu $k=7$ pelo método do cotovelo.

A análise visual (Silhouette Plots e Elbow Method) foi fundamental para validar a estabilidade dos grupos encontrados.

## 🔮 Estudos Futuros
- Aplicação de **Gaussian Mixture Models (GMM)** para comparação.
- Aprofundamento na análise com **DBSCAN** e **Clusterização Hierárquica**.

---

**Saulo Santos**  
Professor universitário e desenvolvedor  
30+ anos de experiência em programação  
Especialista em Machine Learning 
