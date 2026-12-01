## Tema 06 — Serviço Meteorológico (Rede Internacional)

- **Arquivos:** `estacoes.csv` (10.050 linhas) e `leituras.csv` (62.000 linhas)
- **Chave de ligação (FK):** `estacao_id`
- **Cenário de negócio:** Uma rede internacional de monitoramento climático precisa gerar um boletim estatístico para calibrar alertas de eventos extremos (calor/frio, chuva forte e rajadas de vento) em 15 países.

### Missão do Participante
1. **Raio-X e Qualidade dos Dados:**
   - Carregue `estacoes.csv` e `leituras.csv`, confira tipos, nulos e integridade de `estacao_id`.
   - Verifique as faixas de valores de `temperatura_c`, `umidade_pct`, `precipitacao_mm`, `velocidade_vento_kmh` e `pressao_hpa` para checar se há valores fisicamente impossíveis ou outliers extremos.
2. **Análise Estatística (Tendência Central + Dispersão):**
   - Calcule **média, mediana, moda, desvio padrão, variância e amplitude** para `temperatura_c`, `precipitacao_mm`, `velocidade_vento_kmh` e `pressao_hpa`.
   - Investigue `precipitacao_mm`: compare as estatísticas considerando **todas as leituras** vs. **apenas leituras com chuva (`precipitacao_mm > 0`)**.
   - Faça o *merge* com `estacoes.csv` por `estacao_id` e compare a média e o desvio padrão de `temperatura_c` por `pais` e por faixa de latitude (ex.: tropical `|latitude| <= 23.5` vs. temperada/alta `|latitude| > 23.5`).
3. **Insights e Recomendações de Decisão:**
   - A mediana de `precipitacao_mm` é **0,0 mm**, enquanto o máximo chega a **58,4 mm**. Por que um alerta de enchente ou dimensionamento de drenagem nunca poderia ser baseado na média ou mediana geral de chuva?
   - Conectando com a aula: quais países ou faixas de latitude apresentam maior **desvio padrão** de temperatura ou maiores rajadas de `velocidade_vento_kmh` (máx 97,7 km/h)? Que recomendação operacional você faria para alertas meteorológicos ou manutenção de sensores?
   - Redija **pelo menos 3 insights com recomendação prática**.
4. **Diferencial (Gráfico):** Histograma de `velocidade_vento_kmh` (evidenciando a cauda de rajadas) ou boxplot de `temperatura_c` por faixa de latitude / país.

> [!NOTE]
> **Cola rápida do instrutor (Tema 06):** `precipitacao_mm` é 0,0 em ~88% das linhas (mediana 0,0, média 0,72, dp 2,85, máx 58,4 mm). `temperatura_c` varia de -9,2 °C a 39,7 °C (média 16,09 °C, dp 8,13 °C) e tem relação direta com `|latitude|`, hora do dia e sazonalidade. `velocidade_vento_kmh` tem média 11,97, mediana 10,10 e máx 97,7 km/h.

