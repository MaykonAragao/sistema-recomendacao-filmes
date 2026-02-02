# 🎬 CineMatch: Sistema de Recomendação de Filmes

## 📋 Sobre o Projeto
Motor de recomendação desenvolvido para solucionar o "Cold Start" e o "Paradoxo da Escolha" em plataformas de streaming. Utiliza **Filtragem Colaborativa (Item-Item)** para sugerir novos títulos baseados na similaridade de avaliação dos usuários.

**Dataset:** [MovieLens Small (Kaggle)](https://www.kaggle.com/datasets/shubhammehta21/movie-lens-small-latest-dataset)

## 🛠 Tecnologias
*   **Python 3.x**
*   **Pandas:** Pivot Tables e manipulação matricial.
*   **Estatística:** Correlação de Pearson.

## ⚙️ Como Funciona
1.  **Matriz Usuário-Item:** Criação de uma tabela dinâmica cruzando 600+ usuários com 9.000+ filmes.
2.  **Cálculo de Similaridade:** Uso de correlação linear para encontrar filmes que "caminham juntos" nas notas.
3.  **Filtro de Relevância:** Remoção de filmes com menos de 100 votos para garantir confiança estatística.

## 📊 Exemplos de Resultados
*   **Input:** "Toy Story (1995)"
*   **Recomendações:** *The Incredibles, Finding Nemo, Aladdin*.

## 🚀 Como Executar
1. Clone o repositório.
2. Instale as dependências: `pip install pandas numpy`.
3. Execute o notebook `01_collaborative_filtering.ipynb`.

---
*Desenvolvido durante Mentoria de Machine Learning Prático.*
