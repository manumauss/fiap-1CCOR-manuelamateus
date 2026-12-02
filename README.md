# Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)

**Challenge — Sprint 1 (Motiva + FIAP)**  
**Aluna:** Manuela Mateus — RM 576139 — turma 1CCOR  
**Repositório GitHub:** https://github.com/manumauss/fiap-1CCOR-manuelamateus/tree/challenge-motiva-sprint1

> **Aviso metodológico.** Todos os ativos, identificadores, localizações, registros, medições, pesos, limiares, fatores de criticidade, periodicidades e cenários deste trabalho são **simulados para fins acadêmicos**. Os impactos descritos são riscos possíveis, não incidentes observados. Valores e localizações são exemplos acadêmicos e não representam inventário, ocorrência, SLA, política ou regra oficial da Motiva. Antes de uso operacional, os parâmetros e conversões de telemetria precisam ser calibrados por tipo e fabricante na Sprint 2, com base em dados e políticas autorizados.

## 1. Problema, contexto e objetivo

Equipamentos como câmeras de monitoramento (CFTV), painéis de mensagens variáveis (PMV), sistemas de análise de tráfego (SAT), estações meteorológicas (SCA) e dispositivos de comunicação de emergência (Callbox) apoiam a segurança, a fluidez do tráfego e a continuidade dos serviços rodoviários. Esses ativos geram telemetria, alarmes e históricos de manutenção, mas dados distribuídos em sistemas e planilhas podem dificultar a identificação de degradação e a priorização do atendimento.

A Sprint 1 especifica o **Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)** para reunir registros, calcular um Índice de Saúde do Ativo (ISA), identificar tendências e combinar condição técnica com criticidade operacional. O objetivo é responder à pergunta do Challenge: **como transformar dados de condição em decisões de manutenção preditiva, rastreáveis e orientadas por risco?** Nesta etapa, o foco é especificação e documentação; não se afirma que exista um sistema funcional ou um modelo de IA treinado em produção.

## 2. Frente 1 — equipamentos e manutenção

**Aprofundamentos escolhidos:** A — equipamentos; B — soluções existentes; C — cenários operacionais.

| Ativo | Contribuição | Falhas e sinais | Impacto potencial |
|---|---|---|---|
| **CFTV** | Observação da pista e apoio à identificação de incidentes. | Foco, sensor, encoder ou enlace; stream, pacotes, temperatura e tensão. | Pode reduzir a visibilidade do trecho e atrasar a confirmação. |
| **PMV** | Alertas de obras, clima, bloqueios e desvios. | LED, fonte, aquecimento ou comunicação; pixels, corrente, temperatura e tensão. | Pode reduzir ou impedir a orientação visual ao motorista. |
| **SAT** | Contagem, classificação e velocidade do tráfego. | Descalibração, ruído ou aquisição; leituras válidas, latência, resets e tensão. | Pode prejudicar a leitura do fluxo e o reconhecimento de lentidão. |
| **SCA** | Visibilidade, chuva, vento e condição ambiental. | Obstrução ou descalibração; visibilidade, integridade, bateria e pacotes. | Pode reduzir a antecedência de alertas meteorológicos. |
| **Callbox** | Comunicação de emergência. | Bateria, áudio, sinal ou dano; tensão, RSSI, heartbeat e gabinete. | Pode impedir o contato pelo dispositivo no ponto atendido. |

### 2.1 Estratégias de manutenção

- **Corretiva:** começa após a falha; pode gerar indisponibilidade e atendimento não planejado.
- **Preventiva:** ocorre por calendário, uso ou recomendação técnica; reduz parte das falhas súbitas, mas pode antecipar uma intervenção ou não detectar degradação entre inspeções.
- **Preditiva baseada em condição:** acompanha sinais e tendências para orientar intervenção antes da falha; depende de dados confiáveis, limiares calibrados e revisão humana.

### 2.2 Benchmark de soluções

A comparação resume documentação oficial dos fornecedores. Não houve implantação nem teste nesta Sprint.

| Solução | Capacidades e indicadores | Vantagem | Limitação |
|---|---|---|---|
| **AWS IoT SiteWise** | Modelagem de propriedades: atributos, medições, transformações e métricas agregadas. | Padroniza telemetria e métricas calculadas por ativo. | Exige integração, governança e fluxo de manutenção próprio; não entrega o ISA proposto pronto. |
| **IBM Maximo APM** | Condição, saúde, desempenho, previsão e ciclo de vida. | Aproxima condição, risco e manutenção. | Requer configuração, integração, licenciamento e calibração. |
| **SAP APM** | Saúde, risco, estratégia e desempenho de ativos. | Conecta análise de risco e planejamento. | Depende de cadastro/histórico consistentes e adaptação ao contexto. |

### 2.3 Cenários simulados

| Estado | Ativo e dados simulados | Leitura e ação |
|---|---|---|
| **Normal** | `CFTV-BR116-KM142`: 12,2 V; 31 °C; perda 0,2%; 0 alarmes; 25 dias; 99,8%. | Sinais estáveis. **Monitorar** e manter histórico. |
| **Atenção** | `SAT-SP348-KM058`: 12,0 V; 38 °C; perda 6,5%; 14 alarmes; 110 dias; 97,5%. | Degradação moderada. **Inspecionar** e programar verificação do enlace. |
| **Crítico** | `PMV-BR116-KM215`: 11,4 V; 58 °C; 18% pixels inoperantes; 2 alarmes; 210 dias; 91,0%. | Estresse térmico/elétrico e baixa legibilidade. **Priorizar** com validação humana. |

*Nota: Os impactos são riscos possíveis, não incidentes observados. Valores e localizações são exemplos acadêmicos; as conversões de telemetria devem ser calibradas por tipo e fabricante na Sprint 2.*

## 3. Frente 2 — dados e algoritmos

**Aprofundamentos escolhidos:** A — estruturação; B — algoritmo de classificação; C — modelagem do ISA.

### 3.1 Cadastro e histórico

| Grupo | Campos essenciais | Uso |
|---|---|---|
| **Identificação** | ID, tipo e fabricante/modelo quando disponível | Chave única e características técnicas. |
| **Localização** | Rodovia, km, sentido e coordenadas | Mapa e possível roteamento futuro. |
| **Condição** | Estado, ISA, disponibilidade e atualização | Situação corrente e rastreabilidade. |
| **Telemetria** | Métricas, unidade e qualidade | Penalidades e desvios por família. |
| **Ocorrências** | Alarmes, severidade, início/fim e confirmação | Diagnóstico sem equiparar todo alarme a falha. |
| **Manutenção** | Inspeções, serviço e referência preventiva | Histórico e penalidade de manutenção. |
| **Criticidade** | Nível 1–3 e justificativa | Impacto operacional simulado. |
| **Histórico** | Leituras, ISA, classe e recomendação datada | Auditoria e tendência. |

Exemplo de estrutura de registro simulado (JSON):

```json
{
  "id_ativo": "PMV-BR116-KM215",
  "tipo": "PMV",
  "localizacao_simulada": {"rodovia": "BR-116", "km": 215},
  "condicao": "critico",
  "criticidade": {"nivel": 3, "justificativa": "cenário acadêmico de trecho sensível"},
  "telemetria": {"tensao_v": 11.4, "temperatura_c": 58.0, "pixels_inoperantes_pct": 18.0},
  "ocorrencias_24h": [{"tipo": "alerta", "quantidade": 2}],
  "manutencao": {"dias_desde_preventiva": 210, "prazo_simulado_dias": 180},
  "disponibilidade_30d_pct": 91.0,
  "historico_isa": [82.0, 74.0, 65.0, 54.0, 43.0, 31.5]
}
```

Um dicionário por `id_ativo` permite consulta e atualização média **$O(1)$**; listas guardam séries e ocorrências; a fila é ordenada em **$O(n \log n)$** [4]. Grafo e Dijkstra são extensão opcional de roteamento. Cada leitura deve ter unidade, horário e qualidade validados; o estado anterior permanece no histórico.

### 3.2 Processamento rastreável

```text
para cada ativo no cadastro:
    isa = calcular_isa(ativo)
    se falha_critica ou isa < 50:
        estado = CRÍTICO
    senão se isa < 80 ou alarmes_recorrentes ou manutencao_vencida:
        estado = ATENÇÃO
    senão:
        estado = NORMAL
    epd = (100 - isa) * fator_criticidade(ativo)
    adicionar (ativo, isa, estado, epd) à fila
ordenar fila por EPD decrescente
```

![Fluxograma de processamento e classificação do CMA](docs/imagens/fluxograma_classificacao_cma.jpeg)

*Figura 1 — Processamento e classificação. Fonte: elaboração da aluna com dados e critérios simulados.*

### 3.3 Modelo matemático

$$\text{ISA} = \max(0, 100 - (0,35 \cdot P_{\text{tel}} + 0,25 \cdot P_{\text{alm}} + 0,25 \cdot P_{\text{man}} + 0,15 \cdot P_{\text{disp}}))$$

As penalidades variam de $0$ a $100$. $P_{\text{tel}}$ já é normalizada; a conversão por fabricante fica pendente. Nos exemplos:
- $P_{\text{alm}} = \min(100, \text{alarmes} \times 4)$
- $P_{\text{man}} = \min(100, \text{dias} / \text{prazo\_simulado} \times 100)$
- $P_{\text{disp}} = \min(100, (100 - \text{disponibilidade}) \times 10)$

Pesos, multiplicadores e prazo de 180 dias são hipóteses simuladas.

| Ativo | Penalidades (`tel; alm; man; disp`) | Cálculo resumido | ISA / classe |
|---|---|---|---|
| `CFTV-BR116-KM142` | `0,67; 0; 13,89; 2` | `100 − (0,35×0,67 + 0 + 0,25×13,89 + 0,15×2)` | **95,99 / Normal** |
| `SAT-SP348-KM058` | `15; 56; 61,11; 25` | `100 − (0,35×15 + 0,25×56 + 0,25×61,11 + 0,15×25)` | **61,72 / Atenção** |
| `PMV-BR116-KM215` | `80; 8; 100; 90` | `100 − (0,35×80 + 0,25×8 + 0,25×100 + 0,15×90)` | **31,50 / Crítico** |

Limites simulados: **Normal $\ge 80$**; **Atenção entre $50$ e $79,99$**; **Crítico $< 50$**. Falha crítica confirmada também pode forçar a classe Crítico.

## 4. Frente 3 — arquitetura e decisão

**Aprofundamentos escolhidos:** A — regras/priorização; B — tendência; C — arquitetura.

![Arquitetura conceitual do CMA](docs/imagens/arquitetura_cma.jpeg)

*Figura 2 — Arquitetura em quatro camadas. Fonte: elaboração da aluna com dados e critérios simulados.*

1. **Camada 1 — Aquisição:** recebe telemetria (CFTV, PMV, SAT, SCA, Callbox) e históricos autorizados (alarmes, ocorrências e manutenção).
2. **Camada 2 — Organização e Persistência:** valida e estrutura cadastro mestre, séries e ocorrências, parâmetros versionados e controle de qualidade/histórico.
3. **Camada 3 — Análise e Diagnóstico:** calcula o ISA ($0\text{–}100$), aplica regras rastreáveis, projeta tendência linear (experimento Sprint 2) e calcula prioridade (EPD).
4. **Camada 4 — Painel e Apoio à Decisão:** apresenta KPIs, tendência, localização por rodovia/km e fila rastreável para decisão humana.

### 4.1 Regras e prioridade

As recomendações são **monitorar**, **inspecionar**, **programar manutenção** ou **priorizar atendimento**. Elas não definem prazo ou SLA oficial. O Escore de Prioridade de Despacho (EPD) apenas ordena a fila:

$$\text{EPD} = (100 - \text{ISA}) \times \text{fator de criticidade}$$

Com fatores simulados de `1,0` (nível 1), `1,3` (nível 2) e `1,6` (nível 3).

| Ativo | ISA | Nível | EPD | Recomendação |
|---|---:|---:|---:|---|
| `CFTV-BR116-KM142` | 95,99 | 2 | **5,21** | Monitorar |
| `SAT-SP348-KM058` | 61,72 | 2 | **49,76** | Inspecionar e programar verificação |
| `PMV-BR116-KM215` | 31,50 | 3 | **109,60** | Priorizar atendimento |

A decisão exige verificar qualidade do dado, falha confirmada e contexto. O Callbox não é ranqueado porque seu ISA não foi calculado.

### 4.2 Regressão linear simples

Para $t = [1, 2, 3, 4, 5, 6]$ e $\text{ISA} = [82; 74; 65; 54; 43; 31,5]$, o ajuste $\text{ISA}(t) = \beta_0 + \beta_1 t$ [5] produz:
- $\beta_0 = 93,90$
- $\beta_1 \approx -10,19$
- $R^2 \approx 0,9955$

As projeções são $\text{ISA}(7) = 22,60$ e $\text{ISA}(8) = 12,41$; o cruzamento de $\text{ISA} = 50$ ocorre em $t \approx 4,31$. $\beta_1$ é taxa média estimada, não medição instantânea nem prova causal.

Quando $\beta_1 < 0$, $\text{TTC} = \max(0, (\text{ISA}_{\text{atual}} - 50) / |\beta_1|)$. Como $\text{ISA}_{\text{atual}} = 31,50$, $\text{TTC}$ futuro $= 0$: o ativo já está crítico. A projeção deve ser refeita após manutenção.

![Projeção de Degradação do Ativo PMV-BR116-KM215](docs/imagens/grafico_projecao_degradacao.jpeg)

*Figura 3 — Histórico e projeção do PMV. Fonte: elaboração da aluna com dados e critérios simulados.*

### 4.3 Painel operacional

O painel reúne:
- **KPIs:** disponibilidade, ISA médio, classes e ocorrências;
- **Tendência:** histórico, limiar e projeção;
- **Comparação/ranking:** ordenação por EPD;
- **Localização:** mapa ou esquema por rodovia/km;
- **Rastreabilidade:** trilha da recomendação com variáveis, qualidade do dado e regra acionada.

### 4.4 Análise computacional e IA

A Sprint 1 especifica cálculos e regras; não executa modelo em produção. Na Sprint 2, modelos simples poderão ser experimentados para anomalias ou risco, com dados adequados e avaliação de erro. IA generativa poderá resumir históricos, mas deve apontar os registros usados, preservar a justificativa matemática e manter a decisão com uma pessoa. Não se alega modelo treinado, acurácia obtida ou automação autônoma.

## 5. Plano para a Sprint 2

| Etapa | Funcionalidades | Tecnologias propostas |
|---|---|---|
| **1. Dados** | Esquema, unidades, importação CSV/JSON e histórico. | Python, `csv`/`json` e pandas. |
| **2. ISA e regras** | Normalização, ISA, classes e testes dos três cenários. | Python, funções, condicionais, laços e testes. |
| **3. Tendência/prioridade** | Regressão, TTC, EPD e fila justificada. | NumPy, pandas e scikit-learn; grafo opcional. |
| **4. Painel** | KPIs, tendência, comparação, mapa e rastreabilidade. | Streamlit e Plotly, após validar cálculos. |

**Antes da ampliação:** confirmar equipe/repositório; calibrar penalidades por tipo e fabricante; validar pesos, limites, criticidade e periodicidades; documentar origem/qualidade; testar casos-limite e revisão humana.

## 6. Pendências explícitas

- Informar nome da equipe e confirmar eventuais outros integrantes com seus RMs.
- Criar o repositório GitHub e inserir a URL pública no TXT definitivo *(repositório já vinculado no cabeçalho deste documento)*.
- Calibrar pesos, limiares, criticidade e periodicidades com dados e políticas autorizados.
- Professor, campus e outros dados não fornecidos foram omitidos para evitar suposição.

## 7. Referências

1. AWS. **AWS IoT SiteWise: Define data properties**. Disponível em: <https://docs.aws.amazon.com/iot-sitewise/latest/userguide/asset-properties.html>.
2. IBM. **Maximo Application Suite: Asset Performance Management**. Disponível em: <https://www.ibm.com/products/maximo/asset-performance-management>.
3. SAP. **SAP Asset Performance Management**. Disponível em: <https://www.sap.com/sea/products/scm/apm.html>.
4. CORMEN, T. H. et al. **Introduction to Algorithms**. 3. ed. MIT Press, 2009.
5. BUSSAB, W. O.; MORETTIN, P. A. **Estatística Básica**. 8. ed. Saraiva, 2015.