# Trabalho prático 2: exploração e visualização de dados

## Dados Utilizados

Os datasets utilizados neste trabalho estão localizados no diretório `dados/`:

- **Dataset principal**: `dados/dataset_bancomundial.csv`
  - Contém dados do Banco Mundial com indicadores econômicos por país e ano
  - Arquivo local: `./dados/dataset_bancomundial.csv`

- **Dataset de países**: `dados/dataset_bancomundial_paises.csv`
  - Contém informações sobre os países e suas classificações regionais
  - Arquivo local: `./dados/dataset_bancomundial_paises.csv`

## Com base no dataset apresentado nas aulas 17-20, desenvolva as o que é pedido a seguir:

1. Crie um dataset que envolva apenas o indicador GDP ('GDP per capita') e persista em um arquivo, sem as colunas "Indicator Name" e "Indicator Code";

2. Selecione os países da América do Sul e crie um novo dataset, persistindo em arquivo;

3. Crie um único gráfico de dispersão com o GDP para todos os países da América do Sul, juntamente com a média histórica e o desvio padrão do GDP para os países mencionados, no período 1960-2013; no eixo x do gráfico constará o ano (1960-2013) e o eixo y terá a média, o desvio padrão e os valores dos países da América do Sul para o GDP daquele ano;

4. Identifique os anos e os países para os quais o GDP estaria distante da média (valores 'NaN' não devem ser considerados): 

    4.1. Para cada ano, é calculada uma média dos valores de GDP para cada país;

    4.2. A média histórica é calculada com a média dos anos;

    4.3. A distância da média é verificada pelo desvio padrão (DP): o limite superior igual a média mais dois DPs e o limite inferior igual a média menos dois DPs.

5. Considerando os países "Brasil", "Uruguai", "Argentina", "Paraguai" e "Chile", assim denomidados de países do ConeSul, crie um dataset que envolva apenas o indicador GDP e persista em um arquivo.

6. Crie um gráfico que contenha a média histórica de todos os países e também a série histórica para o indicator GDP de cada país do ConeSul;

7. Identifique os anos e os países para os quais o GDP estaria distante da média, tal como o procedimento adotado no item 4;

8. Descreva as estísticas sobre o indicador GDP para os países da América do Sul, com uma tabela que contenha o número de medidas válidas, o número de medidas ausentes, a média, o mínimo, o máximo, a mediana, o desvio padrão e a variância do GDP por país;

9. Construa um boxplot que relacione o indicador GDP no período 1960-2013, para os países do ConeSul, no período 1960-2013.

Apresente como resultado um arquivo em formato de Jupyter Notebook (ipynb), com cada um dos itens de 1-9.