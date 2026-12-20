<div align="center">

# Thamirys Francisco

**Business Intelligence Analyst** • São Paulo, Brasil

<p>
  <kbd>Power BI</kbd>  
  <kbd>Microsoft Fabric</kbd>  
  <kbd>DAX & Power Query</kbd>  
  <kbd>SQL Server</kbd>  
  <kbd>BigQuery</kbd>  
  <kbd>dbt</kbd>  
  <kbd>Python</kbd>  
  <kbd>Tableau</kbd>  
  <kbd>Git</kbd>
</p>

<p>
  <a href="https://www.linkedin.com/in/thamirys-francisco/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-161B22?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>

</div>

---

### Sobre mim

* **Business Intelligence Analyst na Sephora:** Desenvolvimento de soluções analíticas end-to-end, modelagem dimensional e automação de fluxos de dados para operações de **Varejo, E-commerce, Logística, S&OP e Tesouraria**.
* **Impacto Operacional e Engenharia de Dados:**
  * Consolidação de **+2 milhões de registros** para monitoramento de **+25 mil pedidos em aberto** e indicadores logísticos (**OTIF, OTD, OSA e OLA**).
  * Redução de **95% no tempo de processamento** de dashboards críticos através da reestruturação de pipelines e Dataflows no **Microsoft Fabric**.
  * Economia de **+130 horas/mês** de trabalho manual e antecipação de **6 horas** na entrega de relatórios operacionais via automação de consolidação SAP e modelos semânticos.
* **Formação:** Graduanda em **Engenharia de Produção** (ENIAC), aplicando visão de processos, eficiência operacional e custos na construção de produtos de dados.

---

### Projetos em Destaque

* **[medallion-pipeline](https://github.com/thafrancisco/medallion-pipeline):** Pipeline de engenharia analítica em **Python** e **DuckDB** que consome a API pública do **Banco Central (SGS)** em arquitetura Medalhão (Bronze $\rightarrow$ Silver $\rightarrow$ Gold), com **Gold configurável via YAML** (Jinja2 gera o SQL), **12 testes automatizados** e verificações de qualidade de dados (contrato da API, nulos, duplicidade, faixa e frescor), log de execuções e alertas. Roda todo dia útil via **GitHub Actions** e alimenta um painel em **Power BI (PBIP / TMDL)** que lê a Gold e o histórico de qualidade direto do repositório.
* **[sop-planejamento-estoque](https://github.com/thafrancisco/sop-planejamento-estoque):** Pipeline analítico end-to-end de **S&OP e Gestão de Estoques** estruturado com **Google BigQuery**, **dbt** (arquitetura Medalhão Bronze $\rightarrow$ Silver $\rightarrow$ Gold com 10 testes automatizados de qualidade) e **Power BI (PBIP / TMDL)**. Inclui classificação matricial **ABC-XYZ**, indicadores de **DOI, OSA, MAPE, Bias e OTD**, além de simulador *What-If* de ponto de pedido e investimento de compra.
* **[malha-logistica](https://github.com/thafrancisco/malha-logistica):** Simulador end-to-end de roteirização e análise de fretes combinando **Python** (geocodificação por CEP e índice de sinuosidade), **SQL Server** e **Power BI (PBIP / TMDL / Deneb / Azure Maps)**. Identificou oportunidades de até **36,9% de redução de custo** em rotas metropolitanas mantendo o SLA.
* **[oee-fabrica](https://github.com/thafrancisco/oee-fabrica):** Painel executivo de eficiência industrial (**OEE**) estruturado com **Python**, **SQL (SQLite)** e **Tableau**, quantificando perdas financeiras por indisponibilidade, gargalos em linhas de envase e impacto de setup e refugo por turno.
