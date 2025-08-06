# Análise de Fatores de Rotatividade de Funcionários (RH) com Power BI

## Resumo Executivo do Projeto

Este projeto de análise de dados foi desenvolvido para fornecer uma visão estratégica e aprofundada sobre a rotatividade de funcionários de uma empresa. O objetivo principal é identificar os fatores-chave que influenciam a saída de colaboradores, auxiliando a equipe de Recursos Humanos na tomada de decisões informadas para otimizar a retenção de talentos e aprimorar a satisfação no ambiente de trabalho.

O dashboard analítico, construído em Power BI, permite uma exploração interativa das métricas de rotatividade, segmentando-as por departamento, estado civil, nível de satisfação e tempo de empresa.

## Metodologia e Implementação Técnica

O desenvolvimento deste projeto seguiu uma metodologia rigorosa, utilizando as melhores práticas para garantir a robustez e a confiabilidade da análise:

* **ETL (Extract, Transform, Load)**: O arquivo `DatasetRH.csv` foi processado no Power Query. As etapas de preparação de dados incluíram a limpeza, a padronização de valores e a validação de tipos de dados para assegurar a qualidade do conjunto de dados.
* **Modelagem de Dados**: O modelo de dados foi estruturado de forma a ser intuitivo e eficiente, com a tabela principal atuando como a base para a criação de todas as visualizações e métricas.
* **Análise com DAX (Data Analysis Expressions)**: Medidas e colunas calculadas foram criadas em DAX para desenvolver métricas precisas, como o `Percentual de Rotatividade`, que é a métrica central para a análise em cada segmento do negócio.

## Análise e Conclusões Estratégicas

A análise detalhada do dashboard resultou nos seguintes insights e conclusões estratégicas:

### Fatores Críticos de Rotatividade
* **Nível de Satisfação**: Há uma clara correlação entre o nível de satisfação no trabalho e a rotatividade. Os funcionários que reportam um baixo `Nível de Satisfação` (avaliações 1 e 2) apresentam as maiores taxas de saída.
* **Viagem a Trabalho**: O grupo de funcionários que **viaja com frequência** exibe uma taxa de rotatividade significativamente mais alta, indicando que este pode ser um fator de insatisfação relevante a ser investigado.
* **Tempo de Empresa**: O `Percentual de Rotatividade` é mais elevado nos estágios iniciais da jornada do colaborador na empresa. Isso aponta para oportunidades de melhoria nos processos de integração e nos programas de acompanhamento nos primeiros anos.

### Análise Demográfica e por Departamento
* **Rotatividade por Departamento**: O departamento de **Data Science** registra uma das taxas de rotatividade mais elevadas, sugerindo a necessidade de uma análise aprofundada sobre as causas específicas de saída neste setor.
* **Idade e Estado Civil**: A rotatividade é mais alta entre funcionários mais jovens e com o estado civil **"Solteiro"**, o que indica a necessidade de segmentar as estratégias de retenção por perfil demográfico.

## Conclusão e Próximos Passos

Este projeto demonstra como a análise de dados pode gerar inteligência de negócio valiosa para a gestão de Recursos Humanos. As conclusões estratégicas podem ser utilizadas para:

* Desenvolver programas de retenção direcionados aos departamentos e perfis mais suscetíveis à rotatividade.
* Implementar pesquisas de satisfação e clima para identificar e endereçar problemas específicos.
* Otimizar o processo de integração e o acompanhamento de novos colaboradores para aumentar a retenção.

## Autor
Este projeto foi desenvolvido por **Obede Vieira dos Santos**.

* **LinkedIn**: [https://www.linkedin.com/in/obede-vieira-dos-santos-981303324](https://www.linkedin.com/in/obede-vieira-dos-santos-981303324)