# Projeto de coleta de dados – Publicações sobre próteses parciais removíveis

**Autor:** Michael Henrique Araújo Monteiro  
**Disciplina:** Introdução à Ciência de Dados – IFSP, Campus Campinas, Polo São Carlos (UAB)  
**Data da coleta:** 2026-12-01 03:14:13 UTC

## 1. Objetivo
Organizar e analisar uma amostra de até 30 publicações sobre próteses parciais removíveis, de 2020 a 2025.

## 2. Fontes de dados
Europe PMC, API pública: https://www.ebi.ac.uk/europepmc/webservices/rest/search

## 3. Metodologia
Busca nos títulos, filtro de ano e fonte MED, ordenação padrão por relevância e coleta de até 30 registros via GET. Consulta: `(TITLE:"removable partial denture" OR TITLE:"removable partial dentures") AND PUB_YEAR:[2020 TO 2025] AND SRC:MED`.
Conversão da resposta JSON em DataFrame, preservação do JSON bruto, conversão de ano e citações para valores numéricos, remoção de duplicidades por PMID e de registros sem campos essenciais. Valores ausentes de DOI ou citações são preservados. Padronização da informação de acesso aberto.

## 4. Dataset final
- Registros brutos recuperados: 30
- Total de registros válidos: 30
- Total de colunas: 7
- Período observado: 2024 a 2025
- Tamanho do CSV: 5.27 KB

| Coluna | Tipo | Descrição |
|---|---|---|
| pmid | texto | Identificador PubMed |
| titulo | texto | Título da publicação |
| ano | inteiro | Ano de publicação |
| periodico | texto | Periódico |
| doi | texto | Identificador digital |
| citacoes | numérico | Citações indexadas no Europe PMC |
| acesso_aberto | texto | Classificação de acesso aberto |

## 5. Análise exploratória
Publicações por ano:

ano
2024     3
2025    27

Estatísticas de citações:

count    30.000000
mean      1.200000
std       1.882771
min       0.000000
25%       0.000000
50%       0.500000
75%       1.000000
max       8.000000

Os gráficos de barras estão no notebook.

## 6. Insights
1. O(s) ano(s) com mais registros na amostra: 2025 (27 publicação(ões) por ano).
2. Periódico(s) mais frequente(s): J Prosthet Dent (4 publicação(ões) por periódico).
3. A média de citações foi de 1.20, considerando 30 registros com informação disponível.

## 7. Limitações
A amostra é limitada a 30 resultados por relevância. A busca por título pode não recuperar toda a literatura. As citações podem mudar e não medem diretamente a qualidade científica.

## 8. Próximos passos
Ampliar os termos de busca, implementar paginação e comparar com outra fonte bibliográfica.

## 9. Código
https://github.com/ei-monteiro/Portfolio-Ciencia-de-Dados-IFSP

## 10. Referências
- https://europepmc.org/RestfulWebService
- https://europepmc.org/searchsyntax
