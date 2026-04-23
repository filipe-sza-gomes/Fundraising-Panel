# 📊 Fundraising Panel — Análise de Captação, Inadimplência e Cancelamento
## 1. Visão Geral

Este projeto consiste no desenvolvimento de um modelo de Business Intelligence (BI) completo para monitoramento da performance de captação de recursos. O modelo foi estruturado com foco na análise de inadimplência e cancelamento de doadores, bem como na compreensão do perfil da base, permitindo identificar padrões de comportamento e orientar a otimização dos canais de captação. A partir das análises, é possível direcionar estratégias para aquisição de doadores com menor propensão ao churn e maior tempo de permanência.

O estudo foi desenvolvido a partir de uma demanda real de negócio, com o objetivo de:

- Identificar padrões de comportamento de doadores
- Entender os principais fatores associados à inadimplência
- Analisar os drivers de cancelamento
- Definir o perfil do “doador ideal” (alta retenção e baixo risco)

## 2. Problema de Negócio

A organização apresentava:

- Altos níveis de inadimplência
- Crescimento no volume de cancelamentos
- Baixa visibilidade sobre perfil e comportamento dos doadores

A principal pergunta orientadora do projeto foi:

    Quais características estão associadas a doadores com maior retenção e menor risco de inadimplência e cancelamento?

## 3. Abordagem Analítica

O projeto foi estruturado em três pilares:

1. Análise de comportamento
    - Evolução da base de doadores ativos
    - Dinâmica de entrada (recrutamento) e saída (cancelamento)
2. Segmentação de doadores
    - Faixa etária
    - Região geográfica
    - Canal de captação
    - Forma de pagamento
3. Identificação de padrões de risco
    - Taxa de inadimplência por segmento
    - Taxa de cancelamento por perfil
    - Tempo médio de permanência

## 4. Arquitetura do Projeto

- Python (ETL + Anonimização)

- MySQL (Armazenamento relacional)

- Power BI (Visualização e análise)

### 4.1. Modelagem de dados

Estrutura em modelo estrela:

- Tabelas fato:
    - ft_contratos (eventos de entrada/saída)
    - ft_titulos (pagamentos e inadimplência)
    - ft_escadinha (resumo dos eventos de entrado/saída)
- Tabelas dimensão:
    - dm_canal_recrutamento
    - dm_codigo_ufs
    - calendario
- Tabelas auxiliares:
    - Medidas
    - KPIs
    - Meta_colunas
    - Meta_medida
    - Meta_relacionamentos
    - Meta_tabelas

## 5. Tratamento de Dados Sensíveis

Os dados utilizados neste projeto foram **anonimizados** para fins de portfólio.

Foram aplicadas técnicas como:

- Substituição de identificadores (IDs e nomes)
- Ajuste proporcional de valores financeiros
- Deslocamento aleatório de datas
- Generalização de categorias sensíveis

**A estrutura analítica e os padrões estatísticos foram preservados.**

## 6. Estrutura do Dashboard

O dashboard foi dividido em 4 seções principais, totalizando 8 painéis:

### 6.1. Overview

Visão executiva com os principais KPIs:

- Número de doadores
- Doadores recrutados
- Cancelamentos
- Ticket médio
- Tempo médio de contrato
- Taxa de inadimplência

Inclui:

- Evolução de doadores ativos
- Relação entre recrutamento e cancelamento
- Tendência de inadimplência

![alt text](image.png)

### 6.2. Perfil do Doador

Análise demográfica e comportamental:

- Distribuição por região e município
- Faixa etária
- Canal de captação
- Forma de pagamento
- Tempo médio de permanência

Objetivo:

**Identificar o perfil de doadores mais estáveis e longevos**

![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)

### 6.3. Cancelamentos

Análise aprofundada dos cancelamentos:

- Volume e taxa de cancelamento ao longo do tempo
- Principais motivos de cancelamento
- Cancelamento por:
    - faixa etária
    - canal
    - forma de pagamento

Inclui também:

- Tempo médio até cancelamento
- Análise por coorte (ano de entrada)

![alt text](image-5.png)
![alt text](image-6.png)

### 6.4. Performance de Captação

Avaliação dos canais de aquisição:

- Volume de doadores recrutados por canal
- Participação percentual por canal
- Comparação entre canais ao longo do tempo

Objetivo:

**Entender eficiência e qualidade dos canais de captação**

![alt text](image-7.png)

## 7. Principais Insights

1. Canais de captação apresentam diferenças relevantes na qualidade dos doadores, não apenas no volume

2. Determinadas faixas etárias possuem maior tempo médio de permanência

3. A inadimplência varia significativamente por:
    - forma de pagamento
    - canal de aquisição
4. Existe um perfil consistente de “doador ideal”, caracterizado por:
    - maior longevidade
    - menor probabilidade de inadimplência
    - menor taxa de cancelamento

## 8. Impacto do Projeto

O dashboard permite:

1. Melhor direcionamento de campanhas de captação
2. Otimização de canais com maior retenção
3. Redução de risco financeiro (inadimplência)
4. Apoio à tomada de decisão estratégica

## 9. Tecnologias Utilizadas

- **Python (Pandas, NumPy)** → ETL e anonimização
- **MySQL** → armazenamento relacional
- **Power BI** → visualização e análise
- **SQL** → manipulação e estruturação dos dados

## 10. Observações

1. Projeto desenvolvido com base em caso real de negócio
2. Dados foram tratados para garantir privacidade e conformidade
3. Estrutura pensada para simular um ambiente profissional de dados

## 👨‍💻 Autor

**Filipe Gomes**

Cientista de Dados em formação | Foco em análise de negócio e tomada de decisão orientada por dados