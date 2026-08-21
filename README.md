# 📊 Projeto 4.1 – Primeiros Passos com Power BI
# 🌟 Modelagem Dimensional: Star Schema (Financial Sample)

## 🎯 Objetivo e Visão Geral

Este projeto demonstra a aplicação prática de técnicas de transformação de dados e modelagem para reorganizar uma base de dados relacional plana (tabela única) em um **esquema estrela (Star Schema)** centrado na entidade Produto. Todo o processo de ETL e modelagem foi desenvolvido utilizando o **Power Query** e a linguagem **DAX** dentro do Power BI Desktop.

## 📊 Fonte de Dados e Ferramentas

* **Base de Dados:** *Financial Sample* (fornecida pela Microsoft).
* **Volume:** 700 registros.
* **Atributos Originais:** `Segment`, `Country`, `Product`, `Discount Band`, `Units Sold`, `Manufacturing Price`, `Sale Price`, `Gross Sales`, `Discounts`, `Sales`, `COGS`, `Profit`, `Date`, `Month Number`, `Month Name` e `Year`.
* **Ferramentas Utilizadas:** 
  * **Power BI Desktop** (Power Query para ETL e DAX para modelagem).
  * **DBeaver** (para consultas exploratórias iniciais na base).

---

## 🧩 Estrutura do Modelo

### 🗄️ Tabela Base (Staging)
* **`Financials_origem`**: Referência oculta da tabela original. Atua como backup e fonte única da verdade (*Single Source of Truth*) para todas as demais *queries*. A carga no relatório é desabilitada e ela não possui relacionamentos no modelo.

### 📌 Tabela Fato
* **`F_Vendas`**: Tabela fato central, configurada no grão de uma linha por transação (700 linhas).
  * **Colunas:** `SK_ID` (Índice), `ID_Produto` (Condicional), `Product`, `Units Sold`, `Sale Price`, `Discount Band`, `Segment`, `Country`, `Profit`, `Date`.

### 📦 Tabelas Dimensão

**1. `D_Produtos`** (6 linhas - uma por produto)
Dimensão agregada a partir da `Financials_origem`.
| Coluna | Origem / Transformação |
|---|---|
| `ID_Produto` | Coluna condicional mapeando cada `Product` para um inteiro (0 a 5) |
| `Product` | Atributo descritivo original |
| `Média de Unidades Vendidas` | Agrupamento (Média de `Units Sold`) |
| `Média do valor de vendas` | Agrupamento (Média de `Sale Price`) |
| `Mediana do valor de vendas` | Agrupamento (Mediana de `Sale Price`) |
| `Valor máximo de Venda` | Agrupamento (Máx. de `Sale Price`) |
| `Valor mínimo de Venda` | Agrupamento (Mín. de `Sale Price`) |

**2. `D_Produtos_Detalhes`** (700 linhas)
Detalhe transacional por produto, referenciando a origem sem agregação.
| Coluna | Origem / Transformação |
|---|---|
| `SK_ID` | Coluna de índice (mesma ordem de linhas da Fato) |
| `ID_Produtos` | Coluna condicional (mesma lógica de `D_Produtos`) |
| `Discount Band`, `Sale Price`, `Manufacturing Price` | Colunas originais |

**3. `D_Descontos`** (4 linhas - High, Medium, Low, None)
Dimensão de faixa de desconto, agregada por `Discount Band`.
| Coluna | Origem / Transformação |
|---|---|
| `Discount Band` | Agrupamento (valores nulos tratados como "None") |
| `Discount` | Agrupamento (Média de `Discounts`) |

**4. `D_Detalhes`** (700 linhas)
Cobre os atributos descritivos que não fazem parte das demais dimensões.
| Coluna | Origem / Transformação |
|---|---|
| `SK_Detalhes` | Coluna de índice (mesma ordem de linhas da Fato) |
| `Segment`, `Country`, `Gross Sales`, `COGS`, `Month Name`, `Year` | Colunas originais |

### 📅 Tabela de Calendário (`D_Calendario`)
Tabela de datas criada via **DAX**, cobrindo dinamicamente o intervalo de datas da base (Setembro/2013 a Dezembro/2014). Foi marcada como "Tabela de Data" no Power BI.

```dax
D_Calendario = 
CALENDAR(
    MIN(Financials_origem[Date]),
    MAX(Financials_origem[Date])
)
```
**Colunas calculadas adicionadas:**
```dax
Ano = YEAR(D_Calendario[Date])
Mes = FORMAT(D_Calendario[Date], "MMMM")
NumeroMes = MONTH(D_Calendario[Date])
Trimestre = "T" & FORMAT(D_Calendario[Date], "Q")
```

---

## 🔗 Relacionamentos do Modelo

| Relação | Cardinalidade | Direção do Filtro |
|---|:---:|:---:|
| `D_Produtos[ID_Produto]` → `F_Vendas[ID_Produto]` | 1:N (Um para Muitos) | Único |
| `D_Descontos[Discount Band]` → `F_Vendas[Discount Band]` | 1:N (Um para Muitos) | Único |
| `D_Calendario[Date]` → `F_Vendas[Date]` | 1:N (Um para Muitos) | Único |
| `D_Produtos_Detalhes[SK_ID]` ↔ `F_Vendas[SK_ID]` | 1:1 (Um para Um) | Único |
| `D_Detalhes[SK_Detalhes]` ↔ `F_Vendas[SK_ID]` | 1:1 (Um para Um) | Único |

*(Insira a imagem do diagrama aqui)*
![Diagrama do Modelo](starschema.png)

---

## 💡 Decisões de Modelagem (Trade-offs)

* **Uso de Surrogate Keys (SK_ID):** As tabelas `D_Produtos_Detalhes` e `D_Detalhes` utilizam `SK_ID` em vez de `ID_Produto` para o relacionamento com a `F_Vendas`. Como o ID do Produto se repete (uma linha por transação e não por produto), relacionar por ele geraria uma cardinalidade de *Muitos para Muitos (N:N)*, causando ambiguidade na filtragem.
* **Agrupamento de Descontos:** A `D_Descontos` foi agrupada exclusivamente por `Discount Band`. O `ID_Produto` foi removido dessa dimensão porque o valor do desconto varia por transação, mesmo dentro da mesma combinação de produto e faixa. Mantê-lo geraria duplicidade, inviabilizando o lado "1" do relacionamento.
* **Otimização de Carga:** A query bruta original (`financials`) teve sua carga para o modelo desabilitada, evitando o consumo desnecessário de memória e a duplicação dos 700 registros que já baseiam a `Financials_origem`.

---

## 🚀 Como Reproduzir este Projeto

1. Faça o download e importe o arquivo `Financial_Sample.xlsx` no Power BI Desktop.
2. No Power Query, crie uma referência da consulta original, renomeie para `Financials_origem` e desabilite sua carga.
3. A partir de `Financials_origem`, crie as *queries* `D_Produtos`, `D_Produtos_Detalhes`, `D_Descontos`, `D_Detalhes` e `F_Vendas`, aplicando as transformações (agrupamentos, colunas condicionais e índices) descritas acima.
4. Feche e aplique o Power Query. No Power BI, crie a tabela `D_Calendario` utilizando DAX e marque-a como "Tabela de Data".
5. Na visualização de Modelo, ajuste os relacionamentos conforme a tabela de cardinalidade fornecida.

---

## 📂 Arquivos do Repositório

```text
.
├── README.md                              # Documentação do projeto
├── star_schema_financial_sample.pbix      # Arquivo completo do Power BI
└── diagrama_modelo.png                    # Imagem do esquema estrela
```

## 📚 Sobre o Bootcamp

Este projeto faz parte do **Bootcamp Universia – Primeiros Passos em Power BI**, oferecido pela **DIO (Digital Innovation One)**, cujo objetivo é desenvolver fundamentos de Business Intelligence por meio de atividades práticas utilizando o Microsoft Power BI.

---

## 👨‍💻 Autor

**Guilherme Polato**

Graduado em Análise e Desenvolvimento de Sistemas, com foco em Análise de Dados e Business Intelligence.

---
