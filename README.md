# Data Mart Contábil | ERCON Contabilidade

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Banco%20de%20Dados-336791)
![Pentaho](https://img.shields.io/badge/Pentaho-ETL-6A287E)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboards-F58220)

## Sobre o projeto

O Data Mart Contábil é um projeto de Business Intelligence (BI) voltado à integração, organização e análise de informações contábeis, financeiras, tributárias e de departamento pessoal. A solução transforma dados operacionais em indicadores gerenciais para apoiar a tomada de decisões.

## Objetivos

- Centralizar informações empresariais em um banco de dados dimensional.
- Automatizar processos de extração, transformação e carga (ETL).
- Acompanhar receitas, tributos e informações da folha de pagamento.
- Disponibilizar dashboards interativos com filtros por empresa, ano e mês.

## Tecnologias utilizadas


| Microsoft Excel | Fonte de dados |
| Pentaho Data Integration (Spoon) | Processos ETL |
| PostgreSQL | Armazenamento e modelagem dimensional |
| pgAdmin | Administração e consultas SQL |
| Microsoft Power BI | Dashboards e relatórios |
| DAX | Cálculo de indicadores |

## Arquitetura da solução

```mermaid
flowchart LR
    A[Excel] --> B[Pentaho ETL]
    B --> C[PostgreSQL Data Mart]
    C --> D[Power BI]
    D --> E[Dashboards e relatórios]
```

## Modelagem dimensional

O modelo utiliza uma constelação de fatos, com dimensões compartilhadas de empresa e tempo mensal.

### Tabelas dimensão


| `dim_empresa` | Cadastro, atividade, regime tributário e responsáveis |
| `dim_tempo_mensal` | Ano e mês de competência |
| `dim_funcionario` | Cadastro de funcionários e vínculo com a empresa |
| `dim_rubrica` | Rubricas e classificações da folha |
| `dim_tributo_nova` | Tributos e esferas tributárias |

### Tabelas fato


| `fato_receita` | Receita por empresa e competência |
| `fato_folha` | Valores calculados e informados por empresa, competência e rubrica |
| `fato_impostos` | Valores dos tributos por empresa e competência |

```mermaid
erDiagram
    dim_empresa ||--o{ fato_receita : relaciona
    dim_empresa ||--o{ fato_folha : relaciona
    dim_empresa ||--o{ fato_impostos : relaciona
    dim_empresa ||--o{ dim_funcionario : possui
    dim_tempo_mensal ||--o{ fato_receita : competencia
    dim_tempo_mensal ||--o{ fato_folha : competencia
    dim_tempo_mensal ||--o{ fato_impostos : competencia
    dim_rubrica ||--o{ fato_folha : classifica
    dim_tributo_nova ||--o{ fato_impostos : classifica
```

## Processo ETL

1. Extração dos dados das planilhas Excel.
2. Padronização de campos, tipos e competências.
3. Identificação das chaves das dimensões por consultas ao banco.
4. Tratamento de duplicidades conforme a granularidade de cada tabela.
5. Carga das dimensões e, posteriormente, das tabelas fato.
6. Conferência dos registros e atualização do Power BI.

## Dashboards

| Página | Indicadores e análises |
|---|---|
| Visão Geral | Receita, folha calculada, tributos, carga tributária e funcionários cadastrados |
| Faturamento | Receita total, média mensal, variação mensal e receita por empresa |
| Departamento Pessoal | Funcionários cadastrados, folha calculada e informada, encargos e classificação das rubricas |
| Tributário | Total de tributos, tributos federais, ICMS, ISS e evolução mensal |
| Empresas | Quantidade de empresas, faturamento, funcionários e regime tributário |
| Relatórios | Tabela gerencial consolidada com filtros por empresa, ano e mês |

## Principais medidas DAX

```dax
Receita Total = SUM(fato_receita[valor_receita])
```

```dax
Total Impostos = SUM(fato_impostos[valor_imposto])
```

```dax
Folha Calculada =
CALCULATE(
    SUM(fato_folha[valor_folha]),
    fato_folha[tipo_folha] = "CALCULADO"
)
```

```dax
Total Empresas = DISTINCTCOUNT(dim_empresa[id_empresa])
```

```dax
Total Funcionarios = DISTINCTCOUNT(dim_funcionario[id_funcionario])
```

```dax
Carga Tributaria % = DIVIDE([Total Impostos], [Receita Total])
```

## Estrutura sugerida do repositório

```text
datamartcontabil/
├── README.md
├── documentacao/
├── banco_de_dados/
├── etl/
│   ├── dimensoes/
│   └── fatos/
├── power_bi/
├── base_de_dados/
└── imagens/
```

## Como executar

1. Instale PostgreSQL, pgAdmin, Pentaho Data Integration e Power BI Desktop.
2. Crie o banco de dados e execute os scripts de criação das tabelas do projeto, quando disponibilizados.
3. Configure a conexão `PostgreSQL_DataMart` no Pentaho e os caminhos das planilhas.
4. Execute as transformações das dimensões antes das tabelas fato.
5. Abra o projeto Power BI, configure a conexão com o PostgreSQL e atualize os dados.
6. Confira os relacionamentos e utilize os filtros dos dashboards.

## Limitações e cuidados

- A contagem de funcionários e empresas representa cadastros, não necessariamente ativos em cada competência.
- A folha calculada representa a soma das rubricas calculadas, não necessariamente o valor líquido ou custo total com pessoal.
- A carga tributária considera os tributos disponíveis na base: PIS, COFINS, ICMS e ISS.
- A quantidade de empregados por rubrica não deve ser somada indiscriminadamente entre rubricas e competências.
- Não publique credenciais, dados pessoais ou informações confidenciais. Utilize dados fictícios ou anonimizados em demonstrações públicas.

## Resultados esperados

A solução busca melhorar a organização das informações, facilitar a análise gerencial e apoiar decisões baseadas em dados, demonstrando a aplicação prática de modelagem dimensional, SQL, ETL e Business Intelligence na contabilidade.

---

**Data Mart Contábil — ERCON Contabilidade**
