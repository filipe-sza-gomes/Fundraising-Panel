# Dicionário de Dados — Fundraising Panel

## 1. Informações gerais
- **Projeto**: Este projeto consiste no desenvolvimento de um modelo de Business Intelligence (BI) completo para monitoramento da performance de captação de recursos. O modelo foi estruturado com foco na análise de inadimplência e cancelamento de doadores, bem como na compreensão do perfil da base, permitindo identificar padrões de comportamento e orientar a otimização dos canais de captação. A partir das análises, é possível direcionar estratégias para aquisição de doadores com menor propensão ao churn e maior tempo de permanência.
- **Autor: `Filipe de Souza Almeida Gomes`**

    🔗 https://www.linkedin.com/in/filipe-de-souza-almeida-gomes/
- **Ferramentas**: Power BI, SQL, Python, Excel
- **Última atualização**: 23/04/2026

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

O grupo de tabelas fato do modelo está dividido em três partes:

- (1) tabela *ft_contratos*
- (2) tabela *ft_titulos*
- (3) tabela *ft_escadinha*

### 3.1. Tabela *ft_contratos*

| Tabela       | Coluna                  |           Tipo | Papel                 | Descrição                                           | Regra/Observação                                                                                                       |
| ------------ | ----------------------- | -------------: | --------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| ft_contratos | id                      |        Inteiro | Identificador         | Identificador do contrato/doador na base analítica. | Usado em contagens distintas de doadores.                                                                              |
| ft_contratos | DATA                    |           Data | Tempo                 | Data de referência do registro do contrato.         | Suporta análises temporais da base.                                                                                    |
| ft_contratos | status_contrato         |          Texto | Atributo de negócio   | Situação do contrato, como vigente ou cancelado.    | Campo central para KPIs de ativos e cancelamentos.                                                                     |
| ft_contratos | sexo                    |          Texto | Atributo demográfico  | Sexo do doador.                                     | Usado em segmentações demográficas.                                                                                    |
| ft_contratos | idade                   |        Inteiro | Atributo demográfico  | Idade do doador.                                    | Base para faixa etária e análises de perfil.                                                                           |
| ft_contratos | municipio               |          Texto | Atributo geográfico   | Município do doador.                                | Usado em análises territoriais.                                                                                        |
| ft_contratos | uf                      |          Texto | Atributo geográfico   | Unidade federativa do doador.                       | Pode se relacionar à dimensão geográfica.                                                                              |
| ft_contratos | forma_pagamento         |          Texto | Atributo de negócio   | Forma de pagamento cadastrada no contrato.          | Relevante para análise de inadimplência e cancelamento.                                                                |
| ft_contratos | periodicidade_pagamento |          Texto | Atributo de negócio   | Frequência da doação.                               | Doações únicas são excluídas de algumas métricas.                                                                      |
| ft_contratos | dia_pagamento           |        Inteiro | Atributo operacional  | Dia previsto para pagamento.                        | Útil para análise de vencimento e inadimplência.                                                                       |
| ft_contratos | motivo_cancelamento     |          Texto | Atributo de negócio   | Motivo informado para o cancelamento do contrato.   | Preenchido para contratos cancelados.                                                                                  |
| ft_contratos | canal_de_captacao       |          Texto | Atributo de aquisição | Canal pelo qual o doador foi captado.               | Ex.: TV, redes sociais, abordagem presencial.                                                                          |
| ft_contratos | canal_cancelamento      |          Texto | Atributo operacional  | Canal pelo qual o cancelamento foi registrado.      | Usado em análises do processo de cancelamento.                                                                         |
| ft_contratos | valor_doacao            |          Moeda | Métrica base          | Valor da doação contratada.                         | Base para ticket médio e faixas de doação.                                                                             |
| ft_contratos | n_titulos               | Moeda/Numérico | Métrica base          | Quantidade total de títulos associados ao contrato. | Usado no cálculo de inadimplência.                                                                                     |
| ft_contratos | valor_titulos           |          Moeda | Métrica financeira    | Valor total dos títulos gerados para o contrato.    | Mede potencial financeiro emitido.                                                                                     |
| ft_contratos | n_titulos_pagos         | Moeda/Numérico | Métrica financeira    | Quantidade de títulos pagos.                        | Permite comparar adimplência e inadimplência.                                                                          |
| ft_contratos | valor_pago              |          Moeda | Métrica financeira    | Valor efetivamente pago no contrato.                | Usado em receita realizada e comparações financeiras.                                                                  |
| ft_contratos | n_titulos_inadimplentes | Moeda/Numérico | Métrica financeira    | Quantidade de títulos inadimplentes.                | Campo central para taxa de inadimplência.                                                                              |
| ft_contratos | data_vigencia           |           Data | Tempo                 | Data de início de vigência do contrato.             | Base para coortes e tempo de permanência.                                                                              |
| ft_contratos | data_cancelamento       |           Data | Tempo                 | Data em que o contrato foi cancelado.               | Nula para contratos vigentes.                                                                                          |
| ft_contratos | Ano                     |        Inteiro | Tempo                 | Ano associado ao registro do contrato.              | Facilita agregações anuais.                                                                                            |
| ft_contratos | Mês                     |        Inteiro | Tempo                 | Mês associado ao registro do contrato.              | Facilita agregações mensais.                                                                                           |
| ft_contratos | tempo_de_contrato       |         Número | Coluna calculada      | Tempo acumulado de permanência do contrato em anos. | Calculado como diferença entre data de vigência e data de cancelamento; se não houver cancelamento, usa a data atual.  |
| ft_contratos | faixa_etaria            |          Texto | Coluna calculada      | Classificação do doador em faixa etária.            | Derivada da idade: 18–24, 25–34, 35–44, 45–54, 55–64, 65+ e desconhecida.                                              |
| ft_contratos | faixa_doacao            |          Texto | Coluna calculada      | Classificação do valor de doação em faixas.         | Derivada de `valor_doacao`; ordenada por `ordem_faixa`.                                                                |
| ft_contratos | ordem_faixa             |        Inteiro | Coluna calculada      | Ordenação numérica das faixas de doação.            | Garante ordenação correta da coluna `faixa_doacao`.                                                                    |

### 3.2. Tabela *ft_titulos*

| Tabela     | Coluna            |    Tipo | Papel                 | Descrição                                               | Regra/Observação                                               |
| ---------- | ----------------- | ------: | --------------------- | ------------------------------------------------------- | -------------------------------------------------------------- |
| ft_titulos | id_titulo         | Inteiro | Identificador         | Identificador do título financeiro.                     | Chave operacional do registro de cobrança/pagamento.           |
| ft_titulos | id_doador         | Inteiro | Chave de ligação      | Identificador do doador/contrato relacionado ao título. | Usado para ligação analítica com a base de contratos.          |
| ft_titulos | status_pagamento  |   Texto | Atributo financeiro   | Situação do pagamento do título.                        | Permite distinguir títulos pagos, pendentes ou inadimplentes.  |
| ft_titulos | status_contrato   |   Texto | Atributo de contexto  | Situação do contrato associada ao título.               | Complementa análises financeiras por status.                   |
| ft_titulos | forma_pagamento   |   Texto | Atributo financeiro   | Meio de pagamento associado ao título.                  | Usado em análises de inadimplência por meio de pagamento.      |
| ft_titulos | canal_de_captacao |   Texto | Atributo de aquisição | Canal de origem do doador associado ao título.          | Permite cruzar receita e inadimplência por canal.              |
| ft_titulos | valor_liquido     |   Moeda | Métrica financeira    | Valor líquido do título.                                | Considera efeitos de desconto e acréscimo.                     |
| ft_titulos | desconto          |   Moeda | Métrica financeira    | Valor de desconto aplicado ao título.                   | Útil para análise financeira detalhada.                        |
| ft_titulos | acrescimo         |   Moeda | Métrica financeira    | Valor adicional cobrado no título.                      | Complementa análise do valor líquido.                          |
| ft_titulos | valor_pago        |   Moeda | Métrica financeira    | Valor efetivamente pago no título.                      | Base da receita recebida.                                      |
| ft_titulos | saldo             |   Moeda | Métrica financeira    | Saldo pendente do título.                               | Útil para acompanhamento de cobrança.                          |
| ft_titulos | valor_doacao      |   Moeda | Métrica financeira    | Valor nominal da doação associada ao título.            | Permite comparar valor contratado e pago.                      |
| ft_titulos | data_referencia   |    Data | Tempo                 | Data de referência analítica do título.                 | Usada para recortes temporais do financeiro.                   |
| ft_titulos | data_vencimento   |    Data | Tempo                 | Data de vencimento do título.                           | Base para análise de atraso e inadimplência.                   |
| ft_titulos | data_baixa        |    Data | Tempo                 | Data em que o título foi liquidado/baixado.             | Permite identificar pagamentos efetivados.                     |
| ft_titulos | data_credito      |    Data | Tempo                 | Data em que o valor foi creditado.                      | Útil para análises de fluxo financeiro.                        |
| ft_titulos | Mês               | Inteiro | Tempo                 | Mês associado ao título.                                | Facilita agregações mensais.                                   |
| ft_titulos | Ano               | Inteiro | Tempo                 | Ano associado ao título.                                | Facilita agregações anuais.                                    |

### 3.3. Tabela *ft_escadinha*

| Tabela       | Coluna                                  |        Tipo | Papel                 | Descrição                                                                                   | Regra/Observação                                                                                         |
| ------------ | --------------------------------------- | ----------: | --------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| ft_escadinha | DATA                                    |        Data | Tempo                 | Data de referência do registro da escadinha.                                                | Base das análises temporais de recrutamento e retenção.                                                  |
| ft_escadinha | canal_captacao                          |       Texto | Atributo de aquisição | Canal de captação associado ao grupo de doadores.                                           | Permite comparar desempenho entre canais.                                                                |
| ft_escadinha | Doadores Recrutados no Mês              |     Inteiro | Métrica de aquisição  | Quantidade de novos doadores recrutados no mês.                                             | Base da medida de recrutamento.                                                                          |
| ft_escadinha | Doadores Cancelados                     |     Inteiro | Métrica de retenção   | Quantidade de doadores cancelados no período.                                               | Usado em análises de churn.                                                                              |
| ft_escadinha | Doadores Ativos                         |     Inteiro | Métrica de base       | Quantidade de doadores ativos no período.                                                   | Permite acompanhar evolução da base.                                                                     |
| ft_escadinha | Doadores Pagantes no Mês 001 a 010      |       Texto | Métrica de retenção   | Quantidade de doadores que permaneceram pagantes ao longo dos meses subsequentes à entrada. | Estrutura de coorte/escadinha; ideal padronizar para formato numérico em versões futuras.                |
| ft_escadinha | Inadimplência no Último Mês da Pesquisa |       Texto | Métrica de risco      | Indicador de inadimplência observado no último mês da análise.                              | Campo de acompanhamento de risco na coorte.                                                              |
| ft_escadinha | Diferencial Pagamento no Mês 002 a 010  |       Texto | Métrica de variação   | Variação do comportamento de pagamento entre meses da coorte.                               | Indica mudança na retenção/pagamento ao longo do tempo.                                                  |
| ft_escadinha | Receitas no Mês 001 a 010               | Texto/Moeda | Métrica financeira    | Receita gerada pelos grupos de doadores ao longo dos meses da escadinha.                    | Indica a receita gerada em cada mês nos primeiros 10 meses de ingresso do doador  |
| ft_escadinha | Receita Acumulada por Grupo de Doadores |       Moeda | Métrica financeira    | Receita acumulada gerada por cada grupo de doadores da escadinha.                           | Útil para análise de valor ao longo do tempo.                                                            |
| ft_escadinha | No Show                                 |      Número | Métrica operacional   | Quantidade de doadores que não converteram ou não permaneceram conforme esperado no fluxo.  | Indicador de perda inicial no funil/coorte.                                                              |
| ft_escadinha | Atrito 1                                |      Número | Métrica operacional   | Primeiro indicador de atrito/perda na jornada do doador.                                    | Complementa a análise de retenção/coorte.                               |
| ft_escadinha | Atrito 2                                |      Número | Métrica operacional   | Segundo indicador de atrito/perda na jornada do doador.                                     | Complementa a análise de retenção/coorte.                                                                |


## 4. Tabelas dimensão

O grupo de tabelas dimensão do modelo está dividido em três partes:

- (1) tabela *calendario*
- (2) tabela *dm_canal_recrutamento*
- (3) tabela *dm_codigo_ufs*

### 4.1. Tabela *calendario*

| Tabela     | Coluna    |    Tipo | Papel                      | Descrição                                                    | Regra/Observação                                                                          |
| ---------- | --------- | ------: | -------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| calendario | DATA      |    Data | Chave temporal             | Data base da dimensão calendário.                            | Coluna principal para relacionamento temporal e inteligência de tempo no modelo.          |
| calendario | Ano       | Inteiro | Atributo temporal          | Ano correspondente à data.                                   | Usado em agregações e filtros anuais.                                                     |
| calendario | MES       |   Texto | Atributo temporal          | Nome do mês correspondente à data.                           | Usado em segmentações mensais; recomenda-se ordenar por número do mês quando necessário.  |
| calendario | Trimestre | Inteiro | Atributo temporal          | Trimestre do ano correspondente à data.                      | Suporta análises trimestrais.                                                             |
| calendario | Dia       | Inteiro | Atributo temporal          | Dia do mês correspondente à data.                            | Pode ser usado em análises diárias.                                                       |
| calendario | AnoMes    |   Texto | Atributo temporal derivado | Representação consolidada de ano e mês no formato `YYYY-MM`. | Facilita filtros, eixos temporais e ordenação cronológica mensal.                         |

### 4.2. Tabela *dm_canal_recrutamento*

| Tabela                | Coluna            |    Tipo | Papel               | Descrição                                    | Regra/Observação                                                             |
| --------------------- | ----------------- | ------: | ------------------- | -------------------------------------------- | ---------------------------------------------------------------------------- |
| dm_canal_recrutamento | id_canal_captacao | Inteiro | Chave substituta    | Identificador numérico do canal de captação. | Usada com função de ordenar os canais de recrutamentos.            |
| dm_canal_recrutamento | canal_captacao    |   Texto | Atributo de negócio | Nome do canal de captação de doadores.       | É utilizada como chave de relacionamento com tabelas fato. Campo único na dimensão; usado para análises por origem/canal de aquisição.  |

### 4.3. Tabela *dm_codigo_ufs*

| Tabela        | Coluna        |  Tipo | Papel                 | Descrição                                         | Regra/Observação                                                                 |
| ------------- | ------------- | ----: | --------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------- |
| dm_codigo_ufs | uf            | Texto | Chave de negócio      | Sigla da unidade federativa.                      | Campo único na dimensão; usado para relacionamentos e segmentações geográficas.  |
| dm_codigo_ufs | estado        | Texto | Atributo geográfico   | Nome do estado correspondente à UF.               | Usado em visualizações por estado e detalhamento regional.                       |
| dm_codigo_ufs | grande_regiao | Texto | Atributo geográfico   | Grande região do Brasil à qual o estado pertence. | Permite agregações regionais, como Sudeste, Sul e Nordeste.                      |
| dm_codigo_ufs | id_ibge       | Texto | Identificador externo | Código IBGE associado à UF ou unidade geográfica. | Pode ser usado para padronização geográfica e integração externa.                |
| dm_codigo_ufs | capital       | Texto | Atributo geográfico   | Capital associada à unidade federativa.           | Campo complementar de contexto geográfico.                                       |

## 5. Medidas e KPIs

| Medida                                            | Categoria  | Descrição                                                             | Regra de cálculo                                                      | Interpretação                                 |
| ------------------------------------------------- | ---------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------- |
| Número de doadores ativos                         | KPI        | Quantidade de doadores com contrato vigente, excluindo doações únicas | DISTINCTCOUNT de id com status "Vigente" e exclusão de "Doação Única" | Representa o tamanho da base ativa recorrente |
| Doadores Recrutados                               | Aquisição  | Total de novos doadores no período                                    | Soma dos doadores recrutados na tabela de escadinha                   | Mede crescimento da base                      |
| Taxa de Churn (%)                                 | Retenção   | Percentual de cancelamentos em relação à base ativa do mês anterior   | Cancelamentos ÷ doadores ativos do mês anterior                       | Mede perda relativa da base                   |
| Número de Cancelamentos                           | Retenção   | Quantidade de doadores que cancelaram no período                      | DISTINCTCOUNT de contratos com status "Cancelado"                     | Mede volume absoluto de churn                 |
| Receita Realizada                                 | Financeiro | Total de valores pagos pelos doadores                                 | Soma de valor_pago em títulos                                         | Mede receita efetivamente recebida            |
| Ticket Médio                                      | Financeiro | Valor médio das doações recorrentes                                   | Média do valor de doação de contratos vigentes                        | Mede valor médio por doador                   |
| Taxa de Inadimplência                             | Financeiro | Proporção de títulos não pagos                                        | Média de títulos inadimplentes ÷ média de títulos totais              | Mede risco financeiro da base                 |
| Tempo médio grupo bom                             | Retenção   | Tempo médio de permanência de doadores com alto engajamento           | Média do tempo de contrato com filtros de alta retenção               | Representa benchmark de longevidade           |
| Tempo médio grupo ruim                            | Retenção   | Tempo médio de permanência de doadores com baixo engajamento          | Média do tempo de contrato com filtros de baixa retenção              | Representa grupo de maior risco               |
| Tempo médio grupo restante                        | Retenção   | Tempo médio de permanência de grupo intermediário                     | Média do tempo de contrato para perfis intermediários                 | Representa comportamento médio                |
| Tempo de permanência - contratos cancelados       | Retenção   | Tempo médio até cancelamento                                          | Média do tempo de contrato para contratos cancelados                  | Mede velocidade de churn                      |
| Média Cancelamentos por Dia                       | Retenção   | Média diária de cancelamentos                                         | Cancelamentos ÷ número de dias no período                             | Mede intensidade do churn ao longo do tempo   |
| Tempo médio de permanência_vigentes               | Retenção   | Tempo médio dos contratos ativos                                      | Média do tempo de contrato para contratos vigentes                    | Mede maturidade da base ativa                 |
| Doadores Ativos (último mês filtrado)             | KPI        | Total de doadores ativos no último mês do filtro                      | DISTINCTCOUNT no último mês selecionado                               | Garante consistência temporal na análise      |
| Idade média do doador                             | Perfil     | Idade média dos doadores ativos                                       | Média da idade com filtros válidos                                    | Representa perfil demográfico da base         |
| (%) Cancelamentos por canal de cancelamento       | Retenção   | Distribuição de cancelamentos por canal                               | Cancelamentos por canal ÷ total de cancelamentos                      | Identifica canais críticos de cancelamento    |
| (%) Cancelamentos por ano de vigência de contrato | Retenção   | Distribuição de cancelamentos por ano de entrada                      | Cancelamentos por ano ÷ total de cancelamentos                        | Permite análise de coorte                     |
| (%) Cancelamentos por faixa etária                | Perfil     | Distribuição de cancelamentos por idade                               | Cancelamentos por faixa ÷ total                                       | Identifica perfis mais propensos ao churn     |
| (%) Cancelamentos por origem                      | Aquisição  | Distribuição de cancelamentos por canal de aquisição                  | Cancelamentos por origem ÷ total                                      | Avalia qualidade dos canais                   |
| (%) Doadores por GR/UF                            | Geográfico | Distribuição de doadores por localização                              | Doadores por UF ÷ total                                               | Analisa dispersão geográfica                  |
| (%) Doadores por origem                           | Aquisição  | Distribuição de doadores por canal                                    | Doadores por origem ÷ total                                           | Avalia composição da base                     |
| (%) Doadores por sexo                             | Perfil     | Distribuição por gênero                                               | Doadores por sexo ÷ total                                             | Analisa perfil demográfico                    |
| (%) Doadores por faixa etária                     | Perfil     | Distribuição por faixa etária                                         | Doadores por faixa ÷ total                                            | Segmentação etária                            |
| (%) doadores_início_vigência                      | Temporal   | Distribuição por ano de entrada                                       | Doadores por ano ÷ total                                              | Análise de coorte de entrada                  |
| (%) Doadores por grandes regiões                  | Geográfico | Distribuição por região                                               | Doadores por região ÷ total                                           | Visão macro geográfica                        |
| (%) Cancelamentos por forma de pagamento          | Financeiro | Distribuição de cancelamentos por forma de pagamento                  | Cancelamentos por forma ÷ total                                       | Identifica risco por meio de pagamento        |
| (%) Motivos de cancelamento                       | Retenção   | Distribuição dos motivos de cancelamento                              | Contagem por motivo ÷ total                                           | Ajuda a entender causas de churn              |
| (%) Doadores recrutados                           | Aquisição  | Distribuição de recrutamento por canal                                | Recrutados por canal ÷ total                                          | Mede eficiência de aquisição                  |
| (%) Distribuição do valor de doação               | Financeiro | Distribuição por faixa de valor de doação                             | Contagem por valor ÷ total                                            | Analisa perfil de contribuição                |
| (%) Doadores ativos por forma de pagamento        | Financeiro | Distribuição da base ativa por forma de pagamento                     | Doadores por forma ÷ total                                            | Avalia composição financeira da base          |


## 6. Regras de negócio

| Termo             | Definição                                                                          |
| ----------------- | ---------------------------------------------------------------------------------- |
| Doador ativo      | Doador com contrato vigente e periodicidade diferente de doação única              |
| Cancelamento      | Contrato com status cancelado e data de cancelamento preenchida                    |
| Churn             | Cancelamentos do período divididos pelos doadores ativos do mês anterior           |
| Receita realizada | Soma dos valores efetivamente pagos                                                |
| Grupo bom         | Doadores com maior permanência e perfil associado a menor risco (idade >= 35 anos & tempo de permanência >= 3 anos de contrato)                  |
| Grupo ruim        | Doadores com baixa permanência e maior probabilidade de cancelamento/inadimplência (idade < 35 anos & tempo de permanência < 3 anos de contrato)|

## 7. Observações técnicas
- Os dados utilizados neste projeto foram anonimizados para fins de portfólio. Foram aplicadas técnicas como:
    - Substituição de identificadores (IDs e nomes)
    - Ajuste proporcional de valores financeiros
    - Deslocamento aleatório de datas
    - Generalização de categorias sensíveis