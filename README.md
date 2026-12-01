# Serviço Meteorológico — Rede Internacional

Análise estatística e auditoria de qualidade de dados sobre **62.000 leituras climáticas** distribuídas em **10.050 estações** de **15 países** (2025–2026), com o objetivo de calibrar alertas de eventos extremos (calor, frio, chuva forte e rajadas de vento) e orientar a manutenção preventiva de sensores.

> Projeto desenvolvido como solução para o desafio prático **Tema 06 — Serviço Meteorológico**, proposto pela **Generation Brasil**.

## Problema de Negócio

Uma rede internacional de monitoramento climático precisa definir regras confiáveis para disparo de alertas operacionais. O principal risco técnico está no uso de métricas globais (média e mediana gerais) sobre variáveis climáticas assimétricas — o que pode mascarar tempestades severas, gerar fadiga de alertas ou subdimensionar projetos de drenagem.

## Principais Achados

* **O "Paradoxo dos Zeros" na precipitação:** `88,17%` das leituras (54.668 registros) registram `0,0 mm`. Isso puxa a mediana geral para `0,00 mm` e a média geral para `0,72 mm`. Ao isolar apenas eventos chuvosos (`> 0 mm`), a média salta **8,4x** para `6,07 mm`, o P95 atinge `17,90 mm`, o P99 chega a `28,40 mm` e o pico alcança `58,40 mm` (mais de 80x acima da média geral).

* **Latitude governa o risco térmico:** a zona **Temperada/Alta (`|latitude| > 23,5°`)** tem média de `12,14 °C`, maior desvio padrão (`6,70 °C`) e concentra **100% das 1.485 leituras de congelamento (`<= 0 °C`)**. Já a zona **Tropical (`|latitude| <= 23,5°`)** registra média de `22,22 °C` e concentra **100% das 279 leituras de calor extremo (`>= 35 °C`)**.

* **Ciclos temporais:** a temperatura média oscila `10,0 °C` dentro de 24 horas (piso às `04h` com `11,06 °C`; pico às `15h` com `21,10 °C`) e `11,5 °C` ao longo do ano (pico em março/abril `~20,7 °C`; vale em setembro/outubro `~9,2 °C`).

* **Cauda longa de rajadas de vento:** embora a mediana seja `10,1 km/h`, há **124 rajadas `>= 50 km/h`** (61,3% em latitudes `> 23,5°`), com picos na **Argentina (`97,7 km/h`)**, **Brasil (`88,9 km/h`)** e **França (`77,0 km/h`)**.

* **Auditoria da rede de sensores:** integridade referencial de `100%` (zero nulos, zero duplicatas e zero leituras órfãs), porém foram identificadas **18 estações silenciosas** cadastradas sem nenhuma leitura no período (8 no Brasil, 3 nos EUA, 2 na Argentina, 2 no México, 1 no Chile, 1 no Canadá e 1 no Japão).

## Entregável de Negócio: Semáforo Operacional de Alertas

Com base nos percentis extremos empíricos (`P95` e `P99`), foi proposta a seguinte matriz de calibração:

| Evento Monitorado | Escopo / Segmentação | Atenção (Amarelo) | Emergência (Vermelho) | Extremo Histórico | 
| ----- | ----- | ----- | ----- | ----- | 
| **Chuva Forte (`> 0 mm`)** | Rede Global | `>= 17,9 mm` (P95) | `>= 28,4 mm` (P99) | `58,4 mm` | 
| **Rajadas de Vento** | Rede Global (foco AR, BR, FR) | `>= 28,5 km/h` (P95) | `>= 39,8 km/h` (P99)\* | `97,7 km/h` | 
| **Calor Extremo** | Tropical (`|lat| <= 23,5°`) | `>= 32,0 °C` (P95) | `>= 35,1 °C` (P99) | `39,7 °C` | 
| **Frio / Congelamento** | Temperada/Alta (`|lat| > 23,5°`) | `<= 0,8 °C` (P05) | `<= -3,2 °C` (P01) | `-9,2 °C` | 

*\*Complementarmente ao P99, recomenda-se protocolo específico de vendaval severo a partir de `50,0 km/h`.*

## Nota Técnica de Auditoria

Durante o cruzamento entre `pais` e `latitude`, verificou-se que a atribuição de coordenadas na base é sintética e independente das fronteiras políticas reais dos 15 países. Por esse motivo, a modelagem de risco térmico e a segmentação dos alertas foram ancoradas em `|latitude|`, garantindo consistência física às recomendações. Além disso, os outliers detectados via método IQR (como as rajadas extremas de vento e tempestades) foram mantidos integralmente, pois representam os próprios eventos extremos alvo do monitoramento.

## Ferramentas e Tecnologias Utilizadas

| Categoria | Ferramenta / Biblioteca | Aplicação no Projeto | 
| ----- | ----- | ----- | 
| **Linguagem** | Python 3 | Desenvolvimento completo do pipeline de auditoria, estatística e visualização. | 
| **Manipulação e Estatística** | Pandas | Ingestão dos CSVs, tipagem temporal (`to_datetime`), cruzamento de bases (`merge`), agregações (`groupby`), segmentação por faixas (`cut`), cálculo de percentis (`quantile`) e detecção de outliers (IQR). | 
| **Visualização de Dados** | Plotly (`graph_objects` e `subplots`) | Criação de gráficos interativos com padrão executivo (histograma de rajadas, boxplot por zonas climáticas, barras comparativas, lollipop chart e painéis temporais). | 
| **IA Generativa (Copiloto Técnico)** | Engenharia de Prompt e Assistência por IA | Apoio estruturado na prototipação e refinamento visual dos gráficos em Plotly, revisão de qualidade de código e organização da documentação executiva, mantendo validação integral de todas as métricas diretamente em Pandas. | 
| **Ambiente de Execução** | Google Colab | Execução em nuvem com leitura direta dos arquivos via link `raw` do GitHub, garantindo reprodutibilidade sem necessidade de upload local. | 
| **Versionamento e Documentação** | Git, GitHub e Markdown | Organização da estrutura de diretórios, controle de versão e entrega de laudo técnico executivo. | 

## Estrutura do Repositório

```
servico_meteorologico_rede_internacional/
├── data/
│   ├── estacoes.csv                                        # Cadastro das 10.050 estações (chave: estacao_id)
│   └── leituras.csv                                        # Série histórica com 62.000 leituras climáticas
├── docs/
│   ├── Laudo Técnico — Boletim Estatístico Meteorológico   # Relatório executivo completo em formato de laudo
│   └── challenge_script.md                                 # Escopo e critérios técnicos do desafio
├── notebook/
│   └── sv_meteorologico_rede_internacional.ipynb           # Código completo de auditoria, estatística e gráficos
└── README.md
```

## Como Executar

1. Abra o arquivo `notebook/sv_meteorologico_rede_internacional.ipynb` diretamente no **Google Colab** ou em ambiente Jupyter local.

2. Execute as células em sequência (`Reiniciar sessão e executar tudo`). Os datasets são carregados automaticamente a partir da pasta `data/` deste repositório.

3. Para consultar a síntese executiva sem abrir o código, acesse o laudo técnico na pasta `docs/`.

## Autoria

**Nathalia Jacome**

Projeto desenvolvido para o desafio prático de Análise de Dados da **Generation Brasil**.
