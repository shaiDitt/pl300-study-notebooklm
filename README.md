# 📊 Estudo Preparatório para Certificação PL-300: Microsoft Power BI Data Analyst com IA

Este repositório apresenta a organização e os artefatos de estudo desenvolvidos para a obtenção da certificação **PL-300 (Microsoft Power BI Data Analyst)**. O projeto destaca a utilização de **Inteligência Artificial** para otimizar o aprendizado técnico, transformando documentação extensa e vídeos em materiais de revisão estruturados.

---

## 🎯 Contexto do Desafio

Este projeto foi desenvolvido como parte de um desafio prático da **DIO (Digital Innovation One)**. O foco principal é aplicar conceitos de **aprendizagem ativa** utilizando ferramentas de IA, indo além da simples leitura de manuais e criando bases de conhecimento personalizadas.

---

## 🚀 Objetivos do Projeto

- **Organização de Conteúdo:** Consolidar múltiplas fontes de estudo (oficiais e comunitárias) em um único ambiente de consulta.
- **Aprendizado Acelerado:** Utilizar IA para gerar resumos executivos de módulos complexos da Microsoft.
- **Preparação Prática:** Criar glossários de termos técnicos e flashcards para fixação de conceitos com maior peso no exame.
- **Curadoria Inteligente:** Filtrar os tópicos mais relevantes com base em simulados e guias de "Cheat Sheet".

---

## 🧠 O que é o NotebookLM?

O **NotebookLM** é uma ferramenta de pesquisa e escrita baseada em IA do Google, projetada para ajudar os usuários a compreender textos complexos. Diferente de outros modelos, ele baseia suas respostas **exclusivamente nas fontes fornecidas pelo usuário**, garantindo maior fidelidade ao conteúdo de estudo e minimizando alucinações.

---

## 📚 Curadoria de Fontes Utilizadas

A base de conhecimento deste projeto foi construída a partir de:

- **Documentação Oficial (Microsoft Learn):** Roteiros de aprendizagem sobre preparação de dados, modelagem semântica, visualização e governança.
- **Vídeos Técnicos (YouTube):** Transcrições de cursos de preparação para o exame PL-300 dos canais *TheDataGuyIsb*, *CertyIQ* e *Analytical Guy*.
- **Simulados e Guias Práticos:** PDFs de exames práticos da *SkillCertPro* e guias de revisão rápida ("Master Cheat Sheet").

---

## 🛠️ Engenharia de Prompts Utilizada

Para extrair o melhor da IA neste estudo, foram aplicadas as seguintes estratégias:

- **Contextualização de Papel:**  
  `"Aja como um instrutor especialista em Power BI e explique a diferença entre medidas implícitas e explícitas com base nas fontes."`

- **Extração Estruturada:**  
  `"Crie uma tabela comparativa entre os modos de armazenamento Import, DirectQuery e Dual Mode."`

- **Criação de Questões:**  
  `"Gere perguntas de múltipla escolha focadas no domínio de 'Modelagem de Dados', que representa 25-30% da prova."`

---

## 🔧 Troubleshooting: Dificuldades e Melhorias

- **Dificuldade:** Respostas muito genéricas que não citavam as fontes.  
  **Melhoria:** Inclusão de restrições de resposta (`"Responda apenas utilizando os documentos fornecidos"`) e solicitações de citações diretas.

- **Dificuldade:** Complexidade excessiva em fórmulas DAX.  
  **Melhoria:** Solicitação de quebra de lógica por partes, explicando cada função (ex.: `CALCULATE`, `FILTER`, `ALL`) separadamente.

---

## 📖 Miniguia de Estudo: Certificação PL-300

O exame é dividido em quatro domínios principais com pesos específicos:

- **Preparar os Dados (25-30%)**  
  Conectar a fontes, limpar e transformar dados via Power Query.

- **Modelar os Dados (25-30%)**  
  Desenvolver modelos semânticos, criar cálculos com DAX e otimizar performance.

- **Visualizar e Analisar os Dados (25-30%)**  
  Criar relatórios, aprimorar a usabilidade e identificar padrões/tendências.

- **Implantar e Manter Ativos (15-20%)**  
  Gerenciar workspaces, dashboards e configurar segurança (RLS/OLS).

**Requisito de aprovação:** Mínimo de 700 pontos em uma escala de 1000.

---

## 📋 Glossário de Principais Conceitos

- **DAX (Data Analysis Expressions):** Linguagem de fórmulas para criar cálculos personalizados e lógica de negócios.  
- **Power Query (M):** Motor de transformação de dados utilizado para extração e limpeza (ETL).  
- **Star Schema (Esquema Estrela):** Design de modelo que separa dados fatos (medidas) de dados dimensão (atributos), otimizando a performance.  
- **RLS (Row-Level Security):** Recurso que restringe o acesso aos dados para usuários específicos com base em filtros lógicos.  
- **DirectQuery:** Modo de conexão que consulta os dados diretamente na fonte em tempo real, sem importação para o Power BI.

---

## 🗂️ Flashcards de Revisão

- **F:** Qual a cardinalidade recomendada em um Star Schema?  
  **V:** Um-para-muitos (1:N), das tabelas dimensão para a tabela fato.

- **F:** O que faz o recurso *Query Folding*?  
  **V:** Empurra as transformações do Power Query de volta para o banco de dados de origem para economizar recursos.

- **F:** Qual a função do *On-premises Data Gateway*?  
  **V:** Atua como uma ponte para permitir que o serviço do Power BI atualize dados de fontes locais.

- **F:** Diferença entre Relatório e Dashboard?  
  **V:** Relatórios têm múltiplas páginas e são interativos; Dashboards são uma página única com visuais fixados de diversos relatórios.

---

## 📝 Prompts Reutilizáveis para Revisão

- `"Resuma os requisitos de segurança do domínio 'Implantar e Manter Ativos' em tópicos."`  
- `"Explique o conceito de transição de contexto no DAX com um exemplo prático presente nos simulados."`  
- `"Liste os passos para configurar uma atualização agendada usando um gateway."`

---

## 🏁 Conclusão

A utilização de IA no aprendizado técnico provou ser um diferencial para a preparação da **PL-300**. Através do **NotebookLM**, foi possível centralizar conhecimentos dispersos em roteiros lógicos, permitindo uma revisão focada onde o estudante assume o controle da informação, gerando materiais úteis tanto para a certificação quanto para o uso profissional diário no **Microsoft Power BI**.

---
