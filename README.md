### Priorização de Hipóteses e Análise de Teste A/B


## Objetivo do Projeto

O objetivo deste projeto é analisar e priorizar uma lista de hipóteses de melhoria para um website de e-commerce e, em seguida, conduzir uma análise completa de um Teste A/B já realizado. O objetivo final é fornecer recomendações sobre qual hipótese implementar e se o teste A/B deve ser interrompido ou continuado.


## Dados

Foram utilizados três conjuntos de dados:

- hypotheses_us.csv: Contém 9 hipóteses de otimização, com seus respectivos parâmetros de Reach, Impact, Confidence e Effort.

- orders_us.csv: Registros de pedidos, incluindo ID da transação, ID do visitante, data, receita e o grupo (A ou B) do teste.

- visits_us.csv: Registros de visitas por data e grupo do teste.


## Metodologia

O projeto foi dividido em duas partes principais:

1. Priorização de HipótesesAs 9 hipóteses foram priorizadas usando dois frameworks:

- ICE (Impact, Confidence, Effort): Avalia o impacto, a confiança na hipótese e o esforço para implementá-la.

- RICE (Reach, Impact, Confidence, Effort): Adiciona o parâmetro Reach (Alcance), que mede quantos usuários serão afetados pela mudança.


2. Análise do Teste A/B

- O teste A/B foi analisado por meio dos seguintes passos: 

    -> Pré-processamento e Limpeza de Dados: Conversão de tipos de dados (Datas) e remoção de 58 usuários que estavam em ambos os grupos de teste (A e B), o que poderia distorcer os resultados.
    
    -> Análise de Métricas Cumulativas: Construção e plotagem de gráficos de Receita, Taxa de Conversão e Tamanho Médio de Pedido (Average Order Value - AOV).
    
    -> Detecção e Remoção de Outliers: Análise de pedidos e receita para identificar e excluir anomalias que pudessem enviesar os resultados estatísticos. Critérios de Outlier: Qualquer usuário com mais de 2 pedidos ou pedidos com receita muito alta foram considerados anomalias.
    
    -> Significância Estatística: Utilização do teste não paramétrico de Mann-Whitney U para determinar se as diferenças observadas entre os grupos A e B eram estatisticamente significantes.


## Principais resultados 

Priorização: RICE vs. ICE
A priorização resultou em diferentes hipóteses principais, dependendo do critério de alcance (Reach):

- RICE (Priorizando Alcance): A hipótese mais prioritária foi "Add a subscription form to all the main pages." (Adicionar um formulário de assinatura a todas as páginas principais), alcançando uma pontuação de 112.0. Este resultado destaca a importância de implementar mudanças que impactam o maior número de usuários (Reach).

- ICE (Ignorando Alcance): A hipótese de maior prioridade foi "Launch a promotion that gives users discounts..." (Lançar uma promoção com descontos), com uma pontuação de 16.2. Esta hipótese foi classificada no topo devido à sua alta combinação de Impact e Confidence e baixo Effort (Facilidade).


## Recomendação de Priorização: 

O framework RICE é o mais adequado para a priorização, pois considera o número de usuários que a mudança irá afetar. A hipótese de adicionar um formulário de assinatura apresentou a maior pontuação RICE, sendo a principal candidata a ser implementada.


## Conclusão do teste A/B

Com base nos resultados do teste A/B, recomendo encerrar o teste e considerar a variação testada no Grupo B como a vencedora. 

O Grupo B apresentou uma taxa de conversão significativamente maior do que o Grupo A, mesmo após a remoção de outliers. 

Além disso, o tamanho médio dos pedidos não apresentou diferença significativa entre os grupos, garantindo que o aumento de conversão não comprometeu a qualidade ou valor das compras. 

Portanto, a implementação da variação testada no Grupo B é *recomendada* para o ambiente de produção.