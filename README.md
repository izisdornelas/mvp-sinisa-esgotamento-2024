# MVP de Análise de Dados e Boas Práticas — esgotamento sanitário nos municípios brasileiros

Projeto individual desenvolvido no Google Colab para a pós-graduação em Ciência de Dados e Analytics da PUC-Rio. O trabalho utiliza as planilhas públicas do [Sistema Nacional de Informações em Saneamento Básico (SINISA) 2025](https://www.gov.br/cidades/pt-br/acesso-a-informacao/acoes-e-programas/saneamento/sinisa/resultados-sinisa/resultados-sinisa-2025), disponibilizadas pelo Ministério das Cidades, com dados de referência de 2024.

O objetivo é analisar como o atendimento pela rede coletora de esgoto varia entre as macrorregiões brasileiras e como ele se relaciona com o indicador de tratamento, com um recorte complementar de Maricá, Niterói e Saquarema. A base principal reúne 2.749 municípios participantes e 52 variáveis. A análise é descritiva e considera os dados indisponíveis e os limites das comparações.

[Abrir no Google Colab](https://colab.research.google.com/drive/1JAdhki7gGOnityQETaOe53XeNRqM7Kfi?usp=sharing) · [Ver notebook no GitHub](MVP_SINISA.ipynb) · [Consultar a fonte oficial](https://www.gov.br/cidades/pt-br/acesso-a-informacao/acoes-e-programas/saneamento/sinisa/resultados-sinisa/resultados-sinisa-2025)

## Principais resultados

| Pergunta | Resultado |
|---|---|
| **H1. Como o atendimento pela rede coletora varia entre as macrorregiões?** | Entre os 2.728 municípios com dados disponíveis, a maior diferença entre as medianas regionais foi de **52,74 pontos percentuais**, entre Sudeste (**77,91%**) e Norte (**25,17%**). |
| **H2. Como o atendimento pela rede se relaciona com o indicador de tratamento?** | Nos 2.721 municípios com dados para os dois indicadores, a associação foi negativa e muito fraca (**Spearman = −0,109**). O valor permaneceu igual, com três casas decimais, no teste sem os cinco casos de IES2004 acima de 100%. |

### Recorte fluminense

Maricá registrou **12,47% de atendimento pela rede coletora**, **55,48 pontos percentuais abaixo** da mediana dos municípios fluminenses com dados disponíveis (**67,95%**). O notebook compara Maricá com Niterói e Saquarema e apresenta o atendimento pela rede e o tratamento em painéis separados, pois os indicadores usam denominadores distintos.

## Como a análise foi conduzida

- **Análise exploratória:** diagnóstico de qualidade, estatísticas descritivas e três figuras para examinar as diferenças regionais, a associação entre os indicadores e o recorte fluminense.
- **Pré-processamento:** separação de zeros informados e mensagens de indisponibilidade (D1), comparação dos critérios de inclusão em H1 e H2 (D2) e auditoria dos cinco valores de IES2004 acima de 100% com a planilha técnica (D3).
- **Limites:** o estudo descreve os municípios participantes com dados disponíveis em 2024. As medianas atribuem o mesmo peso a cada município. A análise não estabelece causalidade nem mostra evolução temporal.

## Dados e arquivos

A fonte original é o [SINISA 2025, módulo de Esgotamento Sanitário](https://www.gov.br/cidades/pt-br/acesso-a-informacao/acoes-e-programas/saneamento/sinisa/resultados-sinisa/resultados-sinisa-2025), publicado pelo Ministério das Cidades, com ano de referência **2024**. As planilhas foram extraídas do pacote oficial sem alterações. O [glossário de indicadores](https://www.gov.br/cidades/pt-br/acesso-a-informacao/acoes-e-programas/saneamento/sinisa/resultados-sinisa/GlossrioIndicadores_ESGOTO_2024.pdf) documenta a fórmula usada na D3.

| Arquivo | Finalidade |
|---|---|
| [MVP_SINISA.ipynb](MVP_SINISA.ipynb) | Relatório completo com análise, código, conclusão, declaração de uso de IA e checklist de entrega. |
| [Indicadores municipais](sinisa_esgoto_indicadores_municipais_2024.xlsx) | Base principal da análise. |
| [Gestão Técnica de Esgoto](sinisa_esgoto_gestao_tecnica_municipal_2024.xlsx) | Componentes usados no recálculo do IES2004. |

## Como reproduzir no Colab

1. Abra o [notebook de entrega](https://colab.research.google.com/drive/1JAdhki7gGOnityQETaOe53XeNRqM7Kfi?usp=sharing).
2. Em uma sessão nova, selecione **Ambiente de execução → Executar tudo**. O código baixa os dois arquivos pelas URLs raw do repositório e verifica sua integridade. Não é necessário enviar planilhas manualmente.
3. Confira a leitura de **2.749 municípios e 52 colunas**, as **três figuras** e os **cinco casos auditados** na D3.

**Versões registradas na execução publicada:** Python 3.13.18, pandas 2.2.3, openpyxl 3.1.5, Matplotlib 3.10.0 e SciPy 1.16.3.
