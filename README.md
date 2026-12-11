# Relatório 08 — Strings na Higienização de Dados da LEMA 🔤

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626.svg?&logo=Jupyter&logoColor=white)

| Campo | Informação |
|---|---|
| **Aluno(a)** | Rodrigo Massao Yoshihara de Albuquerque Melo |
| **Matrícula** | 20261002321 |
| **Disciplina** | Programação e Análise de Dados com Python — PPGE/UFPB |
| **Professor** | Prof. Dr. Hilton Ramalho |

## 📌 Sobre
Este repositório contém a resolução das 10 questões referentes ao **Relatório 08**, com foco na estrutura de dados de strings (`str`), abordando indexação, fatiamento, imutabilidade, codificação de caracteres, métodos nativos de limpeza, busca, validação, *parsing* (`split`/`partition`/`join`) e formatação com *f-strings*. Os exercícios simulam a rotina de higienização de dados na *LEMA Consultoria Econômica*, transformando textos brutos e inconsistentes em dados confiáveis em problemas de cadastro, codificação, extração de códigos e tickers, documentos fiscais (CNPJ), transações, padronização de municípios e preços, leitura de comunicados, validação cadastral (CPF), arquivos de parâmetros, *parsing* de extratos bancários e análise de frequência de termos em atas do COPOM.

### 🎯 Objetivos de Aprendizagem
- Criar e inspecionar strings com diferentes delimitadores, validar campos preenchidos (`.strip()` e avaliação booleana) e trabalhar com codificação Unicode (`ord()`, `chr()`), sequências de escape e *raw strings*.
- Extrair, fatiar e inverter cadeias de caracteres (`[início:fim:passo]`, `[::-1]`), respeitando o princípio da imutabilidade das strings e aplicando operadores e iteração com `for` e `enumerate`.
- Higienizar, padronizar, buscar e validar dados textuais utilizando métodos nativos (`.upper()`, `.lower()`, `.title()`, `.strip()`, `.count()`, `.find()`, `.index()`, `.replace()`, `.isdigit()`, `.isalpha()`, `.startswith()`, `.endswith()` e `.zfill()`).
- Realizar *parsing* e remontagem de linhas de texto e CSVs com `.split()`, `.partition()` e `.join()`, além de formatar tabelas com *f-strings* e contabilizar frequências de termos em textos econômicos.

## 📂 Arquivos
- `relatorio-08-rodrigo-melo.ipynb`: Notebook principal contendo todo o código-fonte, comentários explicativos, justificativas teóricas e as saídas das execuções.

## 🚀 Como visualizar e executar

Você pode interagir com este projeto de três formas:

### 1. Visualização Rápida (GitHub)
Basta clicar no arquivo `.ipynb` na lista de arquivos acima. O próprio GitHub renderizará o notebook com as saídas estáticas.

### 2. Execução Interativa (Google Colab)
Para rodar e modificar os códigos na nuvem, sem precisar instalar nada, clique no botão abaixo:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rodrimelo/ppge-pad-relatorio-08-rodrigo-melo/blob/main/relatorio-08-rodrigo-melo.ipynb)

### 3. Execução Local
Caso prefira rodar localmente na sua máquina:
1. Clone este repositório:
   ```bash
   git clone https://github.com/rodrimelo/ppge-pad-relatorio-08-rodrigo-melo.git
   ```
2. Acesse a pasta do projeto e abra o arquivo no Jupyter Notebook ou VS Code:
   ```bash
   cd ppge-pad-relatorio-08-rodrigo-melo
   jupyter notebook relatorio-08-rodrigo-melo.ipynb
   ```