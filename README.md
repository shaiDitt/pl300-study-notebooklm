# 📊 Estudo Preparatório para Certificação PL-300: Microsoft Power BI Data Analyst com IA

Este repositório apresenta a organização e os artefatos de estudo desenvolvidos para a obtenção da certificação **PL-300 (Microsoft Power BI Data Analyst)**. O projeto destaca a utilização de **Inteligência Artificial** para otimizar o aprendizado técnico, transformando documentação extensa e vídeos em materiais de revisão estruturados através do **NotebookLM**.

---

## 🎯 Contexto do Desafio

Este projeto foi desenvolvido como parte de um desafio prático da **DIO (Digital Innovation One)**. O foco principal é aplicar conceitos de **aprendizagem ativa** utilizando ferramentas de IA, indo além da simples leitura de manuais e criando bases de conhecimento personalizadas.

---

## 🚀 Objetivos do Projeto

* **Organização de Conteúdo:** Consolidar múltiplas fontes de estudo (oficiais e comunitárias) em um único ambiente de consulta.
* **Aprendizado Acelerado:** Utilizar IA para gerar resumos executivos de módulos complexos da Microsoft.
* **Preparação Prática:** Criar glossários de termos técnicos e flashcards para fixação de conceitos com maior peso no exame.
* **Curadoria Inteligente:** Filtrar os tópicos mais relevantes com base em simulados e guias oficiais.

---

## 🧠 O que é o NotebookLM?

O **NotebookLM** é uma ferramenta de pesquisa e escrita baseada em IA do Google. Diferente de outros modelos, ele baseia suas respostas **exclusivamente nas fontes fornecidas pelo usuário**, garantindo maior fidelidade ao conteúdo de estudo e minimizando alucinações.

> 🔗 **Acesse meu Caderno de Estudos:** [Visualizar NotebookLM - PL-300](https://notebooklm.google.com/notebook/a4103cd6-8da3-4ba3-9833-66006b26e8b6)

---

## 📚 Curadoria de Fontes Utilizadas

A base de conhecimento deste projeto foi construída a partir da seleção criteriosa das seguintes fontes:

### 📄 Documentação Oficial (Microsoft Learn)
* [Gerenciar e proteger o Power BI](https://learn.microsoft.com/pt-br/training/paths/manage-secure-power-bi/)
* [Modelar dados no Power BI](https://learn.microsoft.com/pt-br/training/paths/model-data-power-bi/)
* [Curso PL-300T00: Microsoft Power BI Data Analyst](https://learn.microsoft.com/pt-br/training/courses/pl-300t00)
* [Criar e usar relatórios eficazes](https://learn.microsoft.com/pt-br/training/paths/power-bi-effective/)

### 🎥 Vídeos e Transcrições (YouTube)
* [PL-300 Full Course - Canal TheDataGuyIsb](https://www.youtube.com/watch?v=9rW8jus9Hl8)
* *Transcrições de aulas selecionadas dos canais CertyIQ e Analytical Guy.*

### 📝 Simulados e Guias Práticos
* [PL-300: Practice Exam 1 (60 questions) – The Data Community](https://thedatacommunity.com/) *(Link exemplo para referência)*
* [PL-300: Practice Exam 2 (60 questions) – The Data Community](https://thedatacommunity.com/) *(Link exemplo para referência)*
* Guia de revisão rápida ("Master Cheat Sheet") em formato PDF.

### 📂 Materiais em PDF (Carregados no NotebookLM)
* PDFs de exames práticos da *SkillCertPro* e guias de revisão rápida ("Master Cheat Sheet").
---

## 🛠️ Engenharia de Prompts Utilizada

Para extrair o melhor da IA neste estudo, utilizei o seguinte **Prompt Mestre**:

> "Com base exclusivamente nas fontes fornecidas, age como um tutor especialista na certificação Microsoft PL-300 e elabora um Miniguia de Estudo Estruturado. O guia deve conter as seguintes secções: Resumo Estruturado por Domínio, Glossário Técnico e Manual de Revisão (Prompts Reutilizáveis)."

---

## ## 📖 Miniguia de Estudo: Certificação PL-300

### 📑 Resumo Estruturado por Domínio

O exame é dividido em quatro áreas principais, fundamentais para o domínio da ferramenta:

**1. Preparar os Dados (25-30%)**
* **Modos de Armazenamento:** Import (performance e cópia local) vs. DirectQuery (consulta em tempo real).
* **Query Folding:** Capacidade do Power Query de empurrar transformações para o banco de dados de origem.
* **Perfil de Dados (Data Profiling):** Identificação de erros e anomalias via *Column Quality* e *Distribution*.

**2. Modelar os Dados (25-30%)**
* **Star Schema (Esquema Estrela):** Design recomendado que separa Tabelas Fato de Tabelas Dimensão.
* **Cardinalidade:** Definição da natureza dos relacionamentos (geralmente 1:N).
* **Contexto de Avaliação:** Entendimento entre Contexto de Filtro e Contexto de Linha no DAX.

**3. Visualizar e Analisar os Dados (25-30%)**
* **Visuais de IA:** *Key Influencers* e *Decomposition Tree* para análise de causa raiz.
* **Bookmarks (Indicadores):** Captura de estados para navegação e storytelling.
* **Sync Slicers:** Sincronização de filtros entre diferentes páginas do relatório.

**4. Implantar e Manter Ativos (15-20%)**
* **Row-Level Security (RLS):** Restrição de acesso aos dados com base no perfil do usuário.
* **Funções de Workspace:** Níveis de permissão (Admin, Member, Contributor e Viewer).
* **Endosso de Conteúdo:** Uso de selos *Promoted* e *Certified* para dados confiáveis.

---

### 📕 Glossário Técnico

* **DAX (Data Analysis Expressions):** Linguagem de fórmulas para cálculos e lógica de negócios.
* **Star Schema:** Modelo de dados otimizado que centraliza fatos e os circunda com dimensões.
* **RLS (Row-Level Security):** Recurso de segurança que filtra linhas conforme o login do usuário.
* **Power Query (M):** Motor de ETL para extração, transformação e carga de dados.
* **Data Gateway:** Ponte de segurança entre o Power BI Service e fontes de dados locais.
* **Medida (Measure):** Cálculo dinâmico em DAX avaliado no momento da consulta.

---

### 📝 Manual de Revisão (Prompts Reutilizáveis)

Utilize estes prompts para simular desafios reais do exame:

1.  **Cenário de Conexão:** *"Um relatório DirectQuery quebra ao ser publicado para uma fonte SQL local. Explique os passos necessários envolvendo o Gateway para corrigir isso."*
2.  **Lógica DAX:** *"Explique a diferença técnica entre usar SUM dentro de uma Medida vs Coluna Calculada em termos de performance."*
3.  **Análise de Desempenho:** *"Simule uma questão sobre relatório lento. Apresente três soluções de otimização mencionadas nos materiais de estudo."*
4.  **Engenharia de Modelagem:** *"Por que transformar Snowflake em Star Schema é benéfico? Use os conceitos de cardinalidade."*
5.  **Segurança Dinâmica:** *"Crie um guia para implementar RLS Dinâmico com a função USERPRINCIPALNAME()."*

---

## 🏁 Conclusão

A utilização de IA no aprendizado técnico provou ser um diferencial para a preparação da **PL-300**. Através do **NotebookLM**, foi possível centralizar conhecimentos dispersos em roteiros lógicos, transformando a documentação passiva em uma ferramenta ativa de estudo.

---
*Projeto desenvolvido para o portfólio de estudos da [DIO](https://www.dio.me/bootcamp/bradesco-genai-dados).*
