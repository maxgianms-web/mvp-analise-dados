# MVP — Análise de Dados e Boas Práticas

**CDI e uma meta atuarial de referência: frequência de superação e cenários macroeconômicos (1995–2026)**

Aluno: Max Gian Martins dos Santos
Curso: Pós-graduação em Ciência de Dados e Analytics — PUC-Rio

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/maxgianms-web/mvp-analise-dados/blob/main/MVP_Analise_de_Dados_Max_Martins.ipynb)

## Objetivo

Compara o CDI mensal com uma meta atuarial hipotética de **IPCA + 5% ao ano** e descreve **com que frequência o CDI ficou acima da meta** e **em quais cenários macroeconômicos** isso ocorreu. A análise é descritiva: não há modelo preditivo nem variável-alvo. Cada linha da base é um mês.

**Hipóteses:**

- **H1:** o CDI superou a meta com mais frequência em meses de Selic alta do que nos demais.
- **H2:** os meses em que o CDI ficou abaixo da meta se concentram em períodos de IPCA elevado.

**Limites:** os 5% ao ano são uma premissa de estudo, não a meta oficial de um regime específico. O CDI não inclui taxas nem impostos e não representa a carteira de nenhuma entidade. A análise descreve associações, não causas.

## Conteúdo do repositório

| Arquivo | Para que serve |
|---|---|
| `MVP_Analise_de_Dados_Max_Martins.ipynb` | Notebook principal: problema, dados, análise exploratória, pré-processamento e conclusão |
| `coleta_dados.ipynb` | Consulta a API do SGS do Banco Central e gera o `dados_bcb.csv` |
| `dados_bcb.csv` | Base usada na análise: 382 meses (jan/1995 a out/2026) e 9 séries |

## Dados

- **Fonte:** Banco Central do Brasil, Sistema Gerenciador de Séries Temporais (SGS) — https://dadosabertos.bcb.gov.br
- **Séries (código SGS):** IPCA (433), INPC (188), IGP-M (189), CDI acumulado no mês (4391), Selic acumulada no mês anualizada (4189), dólar de venda, média mensal (3698), IBC-Br com ajuste sazonal (24364), taxa de desocupação (24369) e dívida líquida do setor público em % do PIB (4513).
- **Período:** janeiro de 1995 a outubro de 2026. O início em 1995 evita a hiperinflação anterior ao Plano Real.
- **Data da coleta:** 20/12/2026.
- **Ausências:** `ibcbr` (96), `desocupacao` (206) e `dlsp_pib` (83) têm ausências porque essas séries começam depois de 1995 (dívida em 2001, IBC-Br em 2003, desocupação em 2012).
- **Licença:** dados abertos do Banco Central, sob a Open Data Commons Open Database License (ODbL). A fonte é citada no notebook.

## Como o notebook está organizado

1. **Problema e perguntas** — contexto, objetivo, H1 e H2.
2. **Fonte e significado dos dados** — proveniência, dicionário das variáveis.
3. **Ambiente e carregamento** — versões das bibliotecas e leitura do `dados_bcb.csv` pelo endereço Raw do GitHub.
4. **Análise exploratória** — dimensões, tipos, ausências e valores extremos (regra 1,5 × IQR), estatísticas descritivas e cinco figuras: CDI e meta em 12 meses, distribuição do excesso mensal, frequência de superação por regime de Selic (H1), IPCA em 12 meses nos dois grupos (H2) e mapa de correlação de Spearman.
5. **Pré-processamento e decisões** — preserva a base original e testa quatro decisões, cada uma com alternativas, resultado e limitação:
   - **D1:** horizonte de comparação (mensal ou 12 meses);
   - **D2:** definição de Selic alta (mediana ou limite fixo de 10% ao ano);
   - **D3:** tratamento dos valores extremos do IPCA (manter ou excluir);
   - **D4:** ausências estruturais (período completo ou janela comum a todas as séries, desde março de 2012).
6. **Respostas e conclusão** — respostas a H1 e H2, limites e próximos passos.
7. **Checklist de entrega** — onde cada item do enunciado está no notebook.
8. **Referências e declaração de uso de IA.**

### Variáveis derivadas

- `meta` = (1 + IPCA) × (1,05)^(1/12) − 1, em % ao mês
- `excesso` = CDI − meta
- `superou` = "sim" quando o excesso é positivo
- `cdi_12m`, `meta_12m`, `ipca_12m` = acumulados em 12 meses
- `regime_selic` = "alta" quando a Selic está acima da mediana do período (13,65% ao ano)

## Principais resultados

- O CDI superou a meta de IPCA + 5% ao ano em **63,4% dos 382 meses**.
- **H1 (sustentada de forma descritiva):** o CDI superou a meta em 88,8% dos meses de Selic alta (n = 179) e em 40,9% dos demais (n = 203). O sentido se manteve com o limite fixo de 10% ao ano (76,1% contra cerca de 21%) e na janela comum, desde 2012 (74,3% contra 36,2%), com diferença menor no período recente. A correlação de Spearman entre o excesso e a Selic é 0,74.
- **H2 (não sustentada como formulada):** o IPCA em 12 meses é parecido nos dois grupos, com caixas muito sobrepostas. Anos de inflação alta vieram junto com Selic muito alta, o que pode esconder o efeito.
- As decisões D1 a D4 não mudam o sentido das conclusões.

## Limitações

- Não houve teste estatístico, e a associação não prova causa.
- O IPCA entra no cálculo da meta, então parte da relação testada em H2 é mecânica. O CDI acompanha a Selic de perto, o que também explica parte do resultado de H1.
- Os limiares de "Selic alta" são arbitrários e a Selic alta se concentra em poucas fases.
- Não se sabe se o resultado se mantém com outra taxa real ou em outro período.

## Como executar

1. Abra o notebook principal pelo botão **Abrir no Colab**, no topo deste README.
2. Execute as células em ordem: *Ambiente de execução → Executar tudo*.
3. O notebook lê os dados direto deste repositório:
   `https://raw.githubusercontent.com/maxgianms-web/mvp-analise-dados/refs/heads/main/dados_bcb.csv`
4. Para refazer a coleta, abra `coleta_dados.ipynb` no Colab e execute. Ele consulta a API do Banco Central e gera um novo `dados_bcb.csv`; o último passo baixa o arquivo para o seu computador.

Dependências (já presentes no Colab): `pandas`, `numpy`, `matplotlib`, `seaborn` e `requests` (esta, só na coleta). As versões usadas estão impressas na seção 3 do notebook.

## Uso de inteligência artificial

Foi utilizada IA como apoio para estruturar o notebook, analisar as hipóteses, redigir a descrição do problema e o dicionário e auxiliar na programação da coleta, do tratamento e dos gráficos. A análise dos resultados e as conclusões são do autor, que responde por todo o conteúdo. A declaração completa está na seção 8 do notebook.
