# Dicionário de Dados* — Fundraising Panel

## 1. Informações gerais
- Projeto: Este projeto consiste no desenvolvimento de um dashboard analítico completo para monitoramento da performance de captação de recursos, com foco na redução da inadimplência e dos cancelamentos de doadores.
- Autor: Filipe de Souza Almeida Gomes
- Ferramentas: Power BI, SQL, Python, Excel
- Última atualização: 22/04/2026

*[*Dicionário em atualização*]

## 2. Visão geral do modelo

| Tabela                | Tipo              | Função no modelo                                                                                            |
| --------------------- | ----------------- | ----------------------------------------------------------------------------------------------------------- |
| ft_contratos          | Fato              | Armazena informações dos contratos dos doadores, incluindo status, valor, idade, origem e tempo de contrato |
| ft_titulos            | Fato              | Registra eventos financeiros dos títulos de pagamento, como vencimento, pagamento e inadimplência           |
| ft_escadinha          | Fato              | Armazena dados agregados de recrutamento de doadores ao longo do tempo                                      |
| dm_canal_recrutamento | Dimensão          | Classifica os canais de captação dos doadores                                                               |
| dm_codigo_ufs         | Dimensão          | Fornece informações geográficas como UF e grande região                                                     |
| calendario            | Dimensão de tempo | Suporta análises temporais e inteligência de datas                                                          |
| KPIs                  | Auxiliar          | Organiza medidas principais do modelo                                                                       |
| Medidas               | Auxiliar          | Organiza medidas analíticas gerais                                                                          |
| Medidas (%)           | Auxiliar          | Organiza medidas percentuais                                                                                |
| Meta_tabelas          | Metadado          | Documenta as tabelas do modelo                                                                              |
| Meta_colunas          | Metadado          | Documenta as colunas do modelo                                                                              |
| Meta_relacionamentos  | Metadado          | Documenta os relacionamentos do modelo                                                                      |
| Meta_medidas          | Metadado          | Documenta as medidas do modelo                                                                              |


## 3. Tabelas fato
[*Em atualização*]

## 4. Tabelas dimensão
[*Em atualização*]

## 5. Medidas e KPIs
[*Em atualização*]

## 6. Regras de negócio

| Termo             | Definição                                                                          |
| ----------------- | ---------------------------------------------------------------------------------- |
| Doador ativo      | Doador com contrato vigente e periodicidade diferente de doação única              |
| Cancelamento      | Contrato com status cancelado e data de cancelamento preenchida                    |
| Churn             | Cancelamentos do período divididos pelos doadores ativos do mês anterior           |
| Receita realizada | Soma dos valores efetivamente pagos                                                |
| Grupo bom         | Doadores com maior permanência e perfil associado a menor risco                    |
| Grupo ruim        | Doadores com baixa permanência e maior probabilidade de cancelamento/inadimplência |

## 7. Observações técnicas
- Dados foram anonimizados para fins de portfólio
- Modelo importado no Power BI
- Medidas organizadas em tabelas auxiliares