# Painel de Gestão de Treinamentos Corporativos

Dashboard em Power BI para acompanhamento de treinamentos corporativos: volume de inscrições e presença, avaliações de qualidade e alertas de unidades abaixo da meta.

> **Todos os dados deste repositório são sintéticos.** Foram gerados exclusivamente para fins de portfólio e não representam nenhuma empresa, pessoa ou treinamento real.

## Visão geral

O painel foi construído para responder duas perguntas centrais da área de Treinamentos:

1. **Volume e participação** — quantos inscritos, presentes, taxa de presença, quantidade de treinamentos, turmas e horas realizadas.
2. **Qualidade e alerta** — como os treinamentos, facilitadores e unidades estão sendo avaliados, e quais unidades estão abaixo da meta de presença.

## Páginas do dashboard

| Página | Conteúdo |
|---|---|
| **Home** | Visão de entrada e navegação |
| **Sumário** | Leitura geral dos indicadores e como interpretar o painel |
| **Indicadores Cursos** | Métricas de volume, participação e desempenho por curso |
| **Análise de Alertas** | Unidades com taxa de presença abaixo da meta e pontos de atenção |

## Dados

Os dados fictícios usados como fonte estão na pasta do projeto:

- `Base_Participacao_Treinamentos_FICTICIA.xlsx` — inscrições e participações
- `Base_Avaliacoes_Treinamentos_FICTICIA.xlsx` — avaliações de treinamentos
- `Catalogo_Treinamentos_FICTICIO.xlsx` — catálogo de treinamentos

Nenhum dado real de empresa, pessoa ou e-mail está presente.

## Tecnologias

- Power BI (modelo de dados, DAX, Power Query/M)
- Excel (fontes de dados)

## Como abrir

1. Baixe `BI_Gestao_Treinamentos_White_Label.pbix`.
2. Abra no Power BI Desktop.
3. Se necessário, atualize os dados (**Página Inicial > Atualizar**).
