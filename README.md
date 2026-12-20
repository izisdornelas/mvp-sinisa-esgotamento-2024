# MVP de Análise de Dados e Boas Práticas - Atendimento e tratamento de esgoto nos municípios participantes do SINISA em 2024

MVP de Análise de Dados e Boas Práticas da pós-graduação em Ciência de Dados e Analytics da PUC-Rio.

## Objetivo

Descrever como o atendimento da população pela rede coletora varia entre as macrorregiões brasileiras (H1) e analisar sua associação com o indicador de esgoto tratado referido ao esgoto coletado (H2). A análise inclui um recorte de Maricá, Niterói e Saquarema. Cada linha da base principal representa um município participante no ano de referência de 2024.

## Arquivos e fonte

| Arquivo | Conteúdo |
|---|---|
| [MVP_SINISA.ipynb](MVP_SINISA.ipynb) | Notebook com diagnóstico, gráficos, decisões de pré-processamento, conclusão e checklist. |
| [Indicadores municipais](sinisa_esgoto_indicadores_municipais_2024.xlsx) | Base principal de indicadores de esgotamento sanitário. |
| [Gestão Técnica de Esgoto](sinisa_esgoto_gestao_tecnica_municipal_2024.xlsx) | Planilha complementar usada para auditar o indicador IES2004. |

**Fonte dos dados:** Ministério das Cidades, [Resultados SINISA 2025](https://www.gov.br/cidades/pt-br/acesso-a-informacao/acoes-e-programas/saneamento/sinisa/resultados-sinisa/resultados-sinisa-2025), módulo de Esgotamento Sanitário, ano de referência 2024. As duas planilhas foram extraídas do pacote oficial sem alterações.

## Como reproduzir

1. Abra a versão de entrega no [Google Colab](https://colab.research.google.com/drive/1EXrKc2uiO38bv2cO6TrI-jlVLfhUwNKC).
2. Em **Ambiente de execução**, selecione **Executar tudo**. O notebook baixa as planilhas pelas URLs raw deste repositório e verifica a integridade dos arquivos. Não é necessário enviar arquivos manualmente nem montar o Google Drive.
3. Confira a leitura de 2.749 municípios e 52 colunas, as três figuras e os cinco registros auditados na decisão D3.

A seção 3 do notebook registra as versões do Python, pandas e openpyxl. As versões de Matplotlib e SciPy são registradas na célula de visualização. A análise é descritiva e não treina modelos.

## Escopo dos resultados

As comparações se referem aos municípios com dados disponíveis no SINISA em 2024. As medianas atribuem o mesmo peso a cada município, e a correlação de Spearman é interpretada de forma descritiva. A declaração de uso de IA está no notebook.
