# 🎓 Análise Estatística e Modelagem Preditiva do Desempenho Escolar

Este projeto apresenta uma análise estatística completa do desempenho de alunos do ensino secundário português, utilizando técnicas de estatística descritiva, testes de hipótese e modelos de aprendizado supervisionado.

O objetivo principal é investigar quais fatores influenciam a nota final (`g3`) dos estudantes e avaliar a capacidade preditiva de diferentes modelos estatísticos e de machine learning.

---

## 📂 Dataset

Fonte oficial:  
UCI Machine Learning Repository  

Dataset:  
Student Performance Dataset  

Autores:  
Paulo Cortez  
Alice Silva  

O dataset contém informações acadêmicas, sociais e comportamentais de 395 alunos, incluindo:

- Notas do 1º período (`g1`)
- Notas do 2º período (`g2`)
- Nota final (`g3`)
- Faltas (`absences`)
- Reprovações anteriores (`failures`)
- Tempo de estudo
- Apoio familiar
- Consumo de álcool
- Relações familiares
- Entre outras variáveis

---

## 📊 Estatística Descritiva

Foram realizados:

- Cálculo de média, mediana e moda
- Variância e desvio padrão
- Tabelas de frequência
- Histogramas
- Boxplots
- Tabelas cruzadas
- Teste Qui-Quadrado
- Teste de Correlação de Pearson

### 🔎 Principais achados

- Correlação forte entre `g2` e `g3` (r ≈ 0,90)
- Maioria dos alunos apresenta nota próxima ao limite mínimo de aprovação (10)
- Faltas apresentam alta dispersão, especialmente entre alunos da zona rural

---

## 📈 Regressão Linear

Modelos ajustados:

- `g3 ~ g1`
- `g3 ~ g2`

Foi aplicado o Teste de Breusch-Pagan, identificando heterocedasticidade nos modelos.

Após ajuste por ponderação:

- Relação positiva forte entre notas anteriores e nota final
- Coeficientes próximos de 1,1
- Correção aumentou a confiabilidade das estimativas

---

## 📉 Regressão Logística

Objetivo: prever probabilidade de aprovação (`g3 ≥ 10`).

Principais variáveis significativas:

- `failures` → OR = 0,46 (redução significativa da chance de aprovação)
- `absences` → efeito negativo relevante
- `schoolsup` → associado a alunos com dificuldades

O modelo apresentou:

- Redução da deviance (389,7 → 326,7)
- AIC = 344,75
- Boa capacidade explicativa

---

## 🤖 K-Nearest Neighbors (KNN)

Variáveis utilizadas:

- `g1`
- `g2`
- `absences`
- `studytime`
- `failures`

Resultados:

- Melhor k = 5
- Acurácia ≈ 92%
- Sensibilidade alta para ambas as classes
- Excelente capacidade preditiva

---

## 🌳 Árvore de Decisão

Variáveis analisadas:

- `absences`
- `studytime`
- `goout`

Principais conclusões:

- `absences` foi o principal fator preditivo
- Maior complexidade do modelo aumentou risco de overfitting
- Faltas e alta frequência de vida social impactam negativamente o desempenho

---

## 🛠 Tecnologias Utilizadas

- R
- Regressão Linear (`lm`)
- Regressão Logística
- KNN
- Árvore de Decisão
- Teste Qui-Quadrado
- Teste de Breusch-Pagan
- Correlação de Pearson

---

## 📌 Conclusão Geral

O desempenho acadêmico final está fortemente associado ao desempenho anterior (`g1`, `g2`), número de reprovações e faltas.

Os modelos supervisionados apresentaram alta capacidade preditiva, com destaque para o KNN, que atingiu acurácia superior a 92%.

Os resultados reforçam a importância do acompanhamento contínuo do desempenho escolar ao longo do período letivo.

---

## 👩‍💻 Autoria

Projeto desenvolvido por Ellen Ozores e Mel Yukari como parte da disciplina de Teoria do Aprendizado Estatístico.
