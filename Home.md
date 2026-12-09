# PS Impacta · Trilha Engenharia

Crédito rural e desmatamento na Amazônia Legal, 2013 a 2023.

Este projeto faz uma análise descritiva da exposição do crédito rural do Sicor (BCB) ao desmatamento recente medido pelo Prodes (INPE), nos municípios da Amazônia Legal. A medida descreve uma associação e não indica causalidade.

## Resultado principal

| Indicador | Valor |
| --- | --- |
| Crédito analisável, 2013 a 2023 (valor nominal) | R$ 192,6 bi em 773 municípios |
| Parcela exposta pela regra principal (A-área) | 76,2% |
| Parcela exposta pelo limiar absoluto de 1 km² | 92,2% |
| Cobertura em relação à MDCR das nove UFs | 43,8% |

A regra principal considera exposto o crédito contratado em município com pelo menos 1 km² de perda de vegetação por 1.000 km² de área no ciclo Prodes anterior. Os detalhes estão em [[08 Resultados da ouro]].

## Painéis publicados

| Painel | Link | Alimentado por |
| --- | --- | --- |
| Principal | [abrir](https://1e749734-f8cf-49fe-bdbc-ad0adf9467a8.plotly.app) | GitHub Actions, branch `data-view` |
| Rota Databricks | [abrir](https://55a02199-1295-4b54-8dd8-14b48331e5f2.plotly.app) | Job do Databricks, branch `dataview-databricks` |

## Três formas de executar

| Forma | Quando roda | Onde grava |
| --- | --- | --- |
| Contêiner local (Docker com Airflow) | Sob demanda ou pela DAG diária | Pastas locais e painel em `localhost:8050` |
| GitHub Actions (`dados.yml`) | Todo dia às 03h (Brasília) | Branch `data-view` |
| Databricks | Job às 02h e busca do resultado às 03h30 | Tabelas Delta e branch `dataview-databricks` |

O passo a passo de cada forma, com as animações, está no [README](https://github.com/perrijuan/ps-impacta-trilha-engenharia#três-formas-de-executar-contêiner-github-actions-e-databricks).

## Páginas desta wiki

- **Projeto:** [[Uso de IA]], [[Agentes]], [[Calendario de tarefas]]
- **Relatórios:** [[00 Relatorio de atividades]], [[01 Plano da trilha Engenharia]], [[02 Base de conhecimento da pesquisa]], [[03 Estrutura dos datasets]], [[04 Guia das bases]], [[05 DuckDB vs PySpark]], [[07 Fontes, cobertura e decisoes]], [[08 Resultados da ouro]]
- **Pipeline:** [[Coleta]], [[Coletor hibrido GCP e origem]], [[ETL]], [[Executar notebooks]], [[Boas praticas do pipeline]], [[Pipeline automatizado]]
- **Painel:** [[Painel e data-view]]

As páginas são cópias dos arquivos em `wiki-conhecimento/` e na raiz do repositório. A versão de referência é sempre a da branch `main`.
