# Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)

## Challenge 2026 — Motiva + FIAP | Sprint 1 — Pesquisa e documentação



# 1. Identificação da equipe
### Integrantes
Equipe:Nexus

-Eduarda Queiroz Vila — rm575068 - 1CCOR

-João Lino Santos Braga — rm575103 - 1CCOR

-Daniel da Silva Nogueira — rm575468 - 1CCOS

-Cassiane Maria Andrade Bezerra — rm574274 - 1CCOS

**Desafio:** Challenge 2026 — Motiva + FIAP  


---

# 2. Resumo executivo

A operação de uma rodovia depende de diversos ativos tecnológicos que precisam funcionar de forma coordenada. Câmeras de CFTV (Circuito Fechado de Televisão) permitem observar o tráfego e ocorrências; painéis de mensagens variáveis (PMV) divulgam alertas aos motoristas; sensores de tráfego (SAT) fornecem dados de volume e velocidade; estações meteorológicas acompanham condições ambientais; e dispositivos de comunicação de emergência aproximam o usuário do Centro de Controle Operacional (CCO).

O problema que orienta este trabalho não é apenas a existência de alarmes. É a dificuldade de transformar registros dispersos em uma leitura confiável da condição dos equipamentos e, principalmente, em uma ordem de atendimento coerente com o risco operacional. Um equipamento pode gerar muitos avisos de baixa gravidade e continuar operando; outro pode apresentar poucos alarmes, mas estar degradando em um ponto sem redundância e com grande impacto para a segurança viária.

A equipe propõe o **Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)** como uma camada de integração, análise e apoio à decisão. A plataforma reuniria o cadastro dos ativos, dados de funcionamento, alarmes, inspeções, intervenções e contexto operacional. A partir dessas informações, calcularia um Índice de Saúde do Ativo (ISA), classificaria a condição em normal, atenção ou crítica, estimaria a tendência de degradação e ordenaria as recomendações de manutenção por risco.

A proposta parte de fontes públicas verificáveis. A ANTT disponibiliza cadastros de CFTV, PMV, SAT e equipamentos de detecção de altura/estações meteorológicas, além de dados de acidentes e tráfego. A Resolução ANTT nº 6.000/2022 descreve requisitos e funções de sistemas de sensoriamento de tráfego, painéis, monitoramento meteorológico e CFTV. Essas referências ajudam a definir quais informações são relevantes para o CMA. 

**Limite importante da pesquisa:** os cadastros públicos identificam equipamentos e suas características de localização ou situação, mas não equivalem a uma base completa de telemetria em tempo real, falhas, alarmes, disponibilidade ou ordens de serviço de cada ativo. Por isso, os exemplos de alarmes, horas de funcionamento, notas de saúde e históricos mensais apresentados neste documento são **simulados**, criados exclusivamente para demonstrar o funcionamento da proposta.

# 3. Contexto, problema e oportunidade

### - Por que a condição dos ativos importa

Uma rodovia concedida é uma operação distribuída geograficamente, sujeita a variação de tráfego, clima, topografia, condições de energia e comunicação. A infraestrutura tecnológica precisa continuar disponível mesmo quando há chuva intensa, neblina, acidentes, obras, interrupções de energia ou falhas de telecomunicação.

A Resolução ANTT nº 6.000/2022 estabelece, entre outros pontos, que o sensoriamento de tráfego deve fornecer informações como contagem, velocidade, classificação e densidade veicular; que PMVs devem orientar usuários sobre emergências, incidentes e condições do trajeto; que as mensagens devem ser coordenadas pelo CCO e podem considerar imagens de CFTV, telefonia de emergência e inspeções; e que, quando previsto no contrato, o sensoriamento meteorológico deve monitorar variáveis como temperatura, precipitação, umidade e visibilidade. O regulamento também descreve requisitos para câmeras conectadas ao sistema operacional da rodovia. A equipe deve conferir o contrato de concessão aplicável e as disposições transitórias do regulamento antes de transformar esses pontos em requisitos obrigatórios de um trecho específico. [1]

Essas funções deixam claro que os equipamentos não são itens isolados de informática. Eles compõem uma cadeia operacional. Uma falha em câmera pode reduzir a capacidade de confirmar um incidente; a indisponibilidade de um PMV pode impedir a divulgação de um alerta; a falha de um sensor pode prejudicar a leitura de fluxo; e uma estação meteorológica sem comunicação pode deixar o CCO sem dados locais relevantes para a tomada de decisão.

### - Evidências públicas que confirmam o problema

O Boletim Anual de Sinistros de Trânsito da ANTT informa que, em 2024, as rodovias federais concedidas registraram **86.553 sinistros**, **2.090 mortes**, **33.731 sinistros com vítimas feridas** e **51.030 sem vítimas**. O mesmo boletim registra aumento de **76.627 sinistros em 2023 para 86.553 em 2024** — crescimento aproximado de 12,95%. O volume de tráfego nas praças de pedágio passou de 802 milhões em 2023 para 872 milhões em 2024, crescimento divulgado de 8,66%. [6]

Na classificação por rodovia, a BR-101/SC aparece com 9.826 sinistros em 2024, sendo 104 com óbito, 3.743 com vítimas feridas e 5.979 sem vítimas. A informação não demonstra que falhas de equipamentos tenham causado esses eventos; ela mostra a dimensão do contexto de segurança no qual os ativos de monitoramento e comunicação operam. [6]

A Motiva mantém uma página de divulgação de dados e movimentação de suas concessões, com séries mensais e arquivos de períodos recentes. Esses materiais podem complementar a contextualização da operação, desde que a equipe confira a definição e a unidade de cada série antes de utilizá-la; não devem ser tratados automaticamente como contagem por trecho nem como telemetria dos equipamentos. [8]

| Evidência pública | Valor divulgado | Como pode ser usada no CMA | O que não permite concluir |
|---|---:|---|---|
| Sinistros nas rodovias federais concedidas em 2024 | 86.553 | Contextualizar a relevância de monitoramento e resposta a incidentes | Não identifica a causa de cada sinistro nem atribui causalidade a um ativo |
| Mortes em sinistros em 2024 | 2.090 | Reforçar a dimensão de segurança ao definir criticidade | Não mede desempenho de CFTV, PMV ou SAT |
| Tráfego em praças de pedágio | 872 milhões em 2024 | Contextualizar exposição e volume de utilização | Não é contagem de todos os trechos nem telemetria dos equipamentos |
| Sinistros na BR-101/SC | 9.826 em 2024 | Exemplo público de trecho com demanda operacional relevante | Não é base de manutenção preditiva de equipamentos |

### - Problema central formulado pela equipe

O desafio é criar uma visão única e rastreável da condição dos ativos. Para isso, o CMA precisa responder, no mínimo, às seguintes perguntas:

1. **Qual é o ativo?** Tipo, identificação, localização, concessionária, fabricante, modelo, idade, firmware e configuração.
2. **Como ele está operando?** Disponibilidade, dados recebidos, alarmes, parâmetros, comunicação e última inspeção.
3. **Como sua condição está mudando?** Tendência do índice de saúde, reincidência de alarmes e tempo desde a última falha ou manutenção.
4. **Qual é a consequência de uma falha?** Criticidade do trecho, existência de redundância, impacto para segurança e continuidade do serviço.
5. **O que deve ser feito primeiro?** Monitorar, inspecionar, programar uma intervenção ou priorizar atendimento imediato, com justificativa registrada.

A proposta segue uma visão de gestão de ativos ao longo do ciclo de vida, alinhada ao propósito geral da série ISO 55000: conectar decisões sobre os ativos aos objetivos da organização, considerando desempenho, risco e valor ao longo do ciclo de vida. [9]


# 4. Contextualizando o problema

## - Principais equipamentos rodoviários:

## 4.1 Frente 1 — Opção A: Análise de equipamentos rodoviários

**Função operacional.** Captar imagens do trecho, permitir acompanhamento visual do fluxo, apoiar a confirmação de acidentes, veículos parados, objetos na pista, obras, filas e outras ocorrências. As imagens são encaminhadas ao CCO para avaliação e resposta. A Resolução ANTT nº 6.000/2022 descreve o sistema de CFTV conectado ao sistema operacional da rodovia e estabelece características mínimas para as câmeras previstas na norma, incluindo alta definição, operação noturna e movimentação de visualização. [1]

**Falhas e degradações possíveis.** Perda de alimentação elétrica, falha de fonte ou nobreak, perda de comunicação, lente suja ou embaçada, imagem escura ou desfocada, falha de infravermelho, travamento do equipamento, falha de rotação ou zoom em câmeras móveis, entrada de água, superaquecimento, corrupção de gravação ou indisponibilidade do armazenamento.

**Dados úteis para monitorar.** Estado de conexão, disponibilidade do fluxo de vídeo, latência, perda de pacotes, taxa de quadros, resolução, qualidade ou contraste da imagem, temperatura interna, tensão de alimentação, resposta aos comandos PTZ, falhas de gravação, reinicializações, alarmes e resultados de inspeção.

**Impacto de uma falha.** A equipe do CCO pode perder visibilidade de um ponto específico, demorar mais para confirmar uma ocorrência ou depender de fontes alternativas, como inspeção de tráfego e comunicação de usuários. O impacto cresce quando a câmera cobre um trecho de alta exposição, ponto de conflito ou área sem cobertura redundante.

### 4.2 Painéis de Mensagens Variáveis (PMV)

**Função operacional.** Exibir orientações e alertas aos condutores sobre acidentes, obras, bloqueios, condições do trajeto e emergências. O CCO programa as mensagens com base em informações de CFTV, telefonia de emergência, inspeção de tráfego ou fontes externas, conforme descrito no art. 182 da Resolução ANTT nº 6.000/2022. [1]

**Falhas e degradações possíveis.** Módulos de LED apagados, pixels defeituosos, brilho insuficiente, controlador travado, falha de comunicação, mensagem não confirmada pelo equipamento, fonte de alimentação instável, falha de ventilação, infiltração, erros de configuração ou exibição de conteúdo desatualizado.

**Dados úteis para monitorar.** Percentual de módulos funcionais, brilho, temperatura do gabinete, tensão e corrente, estado do controlador, conectividade, horário da última mensagem, confirmação de publicação, tempo de resposta, quantidade de reinicializações, falhas por módulo e inspeções.

**Impacto de uma falha.** A concessionária pode perder um canal importante de comunicação com o usuário. Em um evento real, a falha pode atrasar a divulgação de orientação sobre redução de velocidade, interdição ou desvio. O efeito depende do posicionamento do PMV e da existência de sinalização ou canais alternativos.

### 4.3 Sistema de Análise de Tráfego (SAT)

**Função operacional.** Medir o comportamento do fluxo veicular. A norma da ANTT lista, entre as informações esperadas do sensoriamento, contagem, velocidade, classificação, intervalo entre veículos, comprimento e densidade por intervalo de tempo. [1]

**Falhas e degradações possíveis.** Sensor desalinhado, laço indutivo rompido; radar obstruído, erro de calibração, contagem duplicada ou ausente, classificação incorreta, falha de sincronização do relógio, perda de comunicação ou alimentação, interferência ambiental, firmware desatualizado.

**Dados úteis para monitorar.** Contagem por intervalo, velocidade média, classificação veicular, densidade, taxa de perda de leituras, divergência entre sensores próximos, estado de comunicação, data da calibração, versão de firmware e histórico de manutenção.

**Impacto de uma falha.** Indicadores de fluxo podem ficar incompletos ou enviesados. Isso prejudica o acompanhamento da operação e reduz a qualidade de análises realizadas pelo CCO. Uma leitura incoerente pode levar a decisões inadequadas se não houver validação ou comparação com fontes independentes.

### 4.4 Sistema de sensoriamento meteorológico (SCA)

**Função operacional.** Registrar condições ambientais relevantes para a operação, como temperatura, precipitação, umidade e visibilidade. A Resolução ANTT nº 6.000/2022 prevê, quando aplicável ao contrato, sensores de temperatura, precipitação, umidade relativa e condições de nevoeiro, além da transmissão dos dados ao CCO em tempo real. [1]

**Falhas e degradações possíveis.** Sensor fora de calibração, pluviômetro obstruído, sensor de visibilidade contaminado, abrigo danificado, falha de alimentação ou bateria, falha de transmissão, deriva das mediçõeelógio incorreto; corrosão ou dano por intempéries.

**Dados úteis para monitorar.** Temperatura, umidade, precipitação, visibilidade, velocidade e direção do vento quand, qualidade e intervalo de amostragem, estado de bateria, tensão, data de calibração e comparação com estação próxima ou fonte meteorológica de referência.

**Impacto de uma falha.** O CCO pode deixar de receber uma indicação local importante sobre chuva intensa, neblina ou baixa visibilidade. Isso reduz a qualidade da avaliação ambiental e pode comprometer a rapidez da comunicação preventiva, principalmente em trechos com histórico de condições meteorológicas adversas.

### 4.5 Dispositivos de comunicação de emergência (Callbox)

**Função operacional.** Permitir que o usuário solicite ajuda diretamente à concessionária a partir de um ponto da rodovia. Um Programa de Exploração da Rodovia publicado no portal da ANTT exemplifica caixas de chamada distribuídas ao longo do trecho, comunicação com a mesa de atendimento do CCO e transporte da comunicação por infraestrutura de telecomunicações. É uma referência de especificação contratual, não uma afirmação de que todos os contratos adotem exatamente a mesma solução. [10]

**Falhas e degradações possíveis.** Botão de chamada sem resposta, falha de áudio, microfone ou alto-falante danificado, perda de linha ou conexão IP, falha da bateria, gabinete danificado ou falha de roteamento para o CCO.

**Dados úteis para monitorar.** Testes periódicos de chamada, taxa de chamadas completadas, tempo de estabelecimento, qualidade de áudio,inspeções físicas, chamados atendidos e tempo até atendimento.

**Impacto de uma falha.** Um usuário pode não conseguir solicitar apoio por aquele dispositivo. Como o equipamento está associado à comunicação de emergência, sua importância é de alta relevância e deve considerar a distância até o próximo ponto funcional, cobertura de telefonia móvel, fluxo do trecho e alternativas existentes.

## 4.2 Comparação entre os equipamentos

| Equipamento | Sinal de degradação relevante | Dado prioritário | Impacto potencial | Ação inicial sugerida |
|---|---|---|---|---|
| CFTV | Vídeo indisponível, baixa qualidade ou PTZ sem resposta | Disponibilidade do stream, latência e qualidade de imagem | Perda de visibilidade do trecho | Verificar energia, rede, lente e câmera; confirmar cobertura alternativa |
| PMV | Módulos apagados ou mensagem sem confirmação | Percentual de módulos funcionais e ACK da mensagem | Perda de comunicação ativa com motoristas | Testar controlador, módulos, alimentação e comunicação |
| SAT | Leituras ausentes ou incoerentes | Taxa de amostras válidas e divergência de contagem | Indicadores de tráfego imprecisos | Comparar com fonte adjacente e verificar sensor/calibração |
| SCA | Leitura constante, fora de faixa ou sem atualização | Última amostra válida e desvio em relação à referência | CCO sem informação meteorológica local confiável | Verificar sensor, energia, transmissão e calibração |
| Callbox | Teste de chamada não completado | Taxa de sucesso e tempo de estabelecimento | Canal de pedido de socorro indisponível | Priorizar teste de campo e restabelecer rota alternativa de atendimento |

## 4.3 Manutenção corretiva, preventiva e preditiva

| Estratégia | Quando ocorre | Exemplo rodoviário | Vantagem | Limitação |
|---|---|---|---|---|
| Corretiva | Depois que a falha acontece | Substituir fonte de alimentação de um PMV que parou de funcionar | Simples de entender e necessária para reparar falhas imprevistas | A indisponibilidade já ocorreu; pode gerar urgência, deslocamento emergencial e impacto operacional |
| Preventiva | Em intervalo definido por tempo, uso ou calendário | Limpar lentes de câmeras, testar callboxes e calibrar sensores em periodicidade definida | Reduz falhas relacionadas a desgaste e permite planejar recursos | Pode gerar intervenções antes da necessidade real e não detecta necessariamente uma degradação inesperada entre inspeções |
| Preditiva / baseada em condição | Conforme evidências e tendência da condição do ativo | Identificar aumento de reinicializações, queda na qualidade de vídeo ou deriva de sensor antes da falha total | Direciona a intervenção para o ativo que apresenta sinais de degradação; favorece o planejamento | Exige dados confiáveis, histórico suficiente, limites técnicos e validação das previsões |

O Departamento de Energia dos Estados Unidos resume essas abordagens como reparo após a quebra (corretiva), ações em intervalos de tempo (preventiva) e intervenção antes da quebra a partir de sinais de condição (preditiva). O órgão também destaca que a manutenção centrada em confiabilidade combina estratégias de acordo com o perfil de risco e a função do sistema. [11]

A manutenção preditiva não deve ser tratada como substituta universal da preventiva ou corretiva. Em equipamentos simples, baratos ou sem sensores, a manutenção preventiva pode continuar sendo a alternativa mais racional. Para ativos críticos, monitoráveis e com custo de falha elevado, a manutenção baseada em condição pode acrescentar valor. O CMA deve apoiar a seleção da estratégia, e não assumir que todo alerta exige uma intervenção.

## 4.4 Frente 1 — Opção B: pesquisa de soluções existentes

Foram avaliadas três soluções comerciais de gestão de desempenho de ativos e manutenção preditiva. Elas não são apresentadas como produtos específicos já utilizados pela Motiva. A comparação serve para identificar funcionalidades que podem orientar o desenho do CMA.

### Solução 1 — IBM Maximo Application Suite / Asset Performance Management

A IBM descreve o Maximo APM como uma extensão de gestão de ativos que reúne monitoramento de saúde, engenharia de confiabilidade, análise preditiva e apoio à decisão com IA. A solução associa dados operacionais, IoT, inspeções, manutenção e qualidade para consolidar indicadores de saúde e priorizar ações. Também apresenta recursos relacionados à manutenção baseada em condição, preditiva e centrada em confiabilidade. [12]

- **Funcionalidades relevantes:** cadastro e gestão de ativos, monitoramento de condição, análise de tendências, conexão com histórico de trabalho, insights de alertas e recomendações.
- **Indicadores/entradas típicas:** disponibilidade, parâmetros operacionais, alarmes, históricos de manutenção, medições de sensores e tendências.
- **Vantagens para o problema:** integração entre diagnóstico e execução da manutenção, visão de saúde do ativo, capacidade de cruzar condição, risco e histórico.
- **Pontos de atenção para um CMA:** implantação e integração precisam ser dimensionadas para os sistemas já existentes; licenciamento e custo total devem ser avaliados; os modelos dependem da qualidade e do contexto dos dados. Percentuais de ganhos divulgados pelo fornecedor são resultados de materiais comerciais e não devem ser tratados como garantia para uma operação rodoviária específica.

### Solução 2 — Schneider Electric EcoStruxure Asset Advisor

A Schneider Electric apresenta o EcoStruxure Asset Advisor como uma solução de monitoramento remoto de ativos, com alarmes inteligentes, suporte remoto, acesso a dados em tempo real por dispositivos móveis e notificações por canais como e-mail, push e telefone. A página também descreve serviços com acompanhamento de especialistas e recomendações para a estratégia de manutenção. [13]

- **Funcionalidades relevantes:** Possui monitoramento remoto acompanhamento de alarmes, diagnóstico especializado, alertas, visualização de dados e suporte para decisões de manutenção.
- **Indicadores/entradas típicas:** dados de sensores, condição de dispositivos, eventos, alarmes e parâmetros específicos do ativo.
- **Vantagens para o problema:** comunicação rápida de eventos e possibilidade de suporte especializado, abordagem adequada a ativos críticos que precisam de acompanhamento contínuo.
- **Pontos de atenção para um CMA:** verificar compatibilidade com equipamentos de diferentes fabricantes e protocolos, avaliar quais tipos de ativos rodoviários podem ser efetivamente integrados, definir quem valida alertas e executa a manutenção em campo.

### Solução 3 — Siemens Senseye Predictive Maintenance

A Siemens descreve o Senseye como uma solução de manutenção preditiva apoiada por IA industrial, voltada à identificação de sinais precoces de falha, visualização da saúde dos ativos e priorização do trabalho de manutenção. A documentação de produto também cita a integração de dados como vibração, corrente, torque e temperatura para análise da condição. [14]

- **Funcionalidades relevantes:** análise de condição em escala, identificação de padrões de degradação, alertas e priorização, integração com fontes de dados industriais.
- **Indicadores/entradas típicas:** sinais operacionais e séries históricas, como vibração, corrente, torque e temperatura, além de padrões de comportamento dos ativos.
- **Vantagens para o problema:** abordagem orientada à tendência e à priorização, em vez de apenas acumular alarmes; escalabilidade da análise para grandes conjuntos de ativos.
- **Pontos de atenção para um CMA:** sensores e variáveis industriais precisam ser adaptados ao contexto de CFTV, PMV, SAT, SCA e callbox; é necessário avaliar custo, conectividade, governança de dados e explicabilidade das recomendações.

### Síntese comparativa

| Critério | IBM Maximo APM | Schneider EcoStruxure Asset Advisor | Siemens Senseye |
|---|---|---|---|
| Foco evidenciado pelo fornecedor | Gestão de desempenho e ciclo de vida de ativos | Monitoramento remoto e suporte especializado | Manutenção preditiva com IA industrial |
| Monitoramento de condição | Sim | Sim | Sim |
| Alertas e notificações | Insights de alertas e integração à manutenção | Alarmes inteligentes e notificações multicanal | Alertas e priorização de riscos |
| Análise de tendência/predição | Sim | Recursos analíticos e recomendações preditivas, conforme oferta | Sim |
| Integração com manutenção | Forte ligação com gestão de ativos e ordens de trabalho | Acompanhamento e orientação de manutenção | Integração com fluxos de manutenção |
| Questão a investigar antes de adotar | Integrações, licenças e custo de implantação | Cobertura de fabricantes/protocolos e serviços | Adequação aos equipamentos rodoviários e transparência dos modelos |

**Conclusão da pesquisa:** as três soluções apontam para o mesmo princípio: dados de condição ganham valor quando são contextualizados com histórico, criticidade e fluxo de trabalho de manutenção. Para o CMA, a equipe propõe começar com regras transparentes e indicadores auditáveis, deixando a adoção de modelos mais avançados para depois que houver histórico suficiente e validação operacional.

---

# 5. Frente 2 — Base técnica e organização dos dados

## 5.1 Frente 2 — Opção A: Estruturação dos dados

O cadastro deve separar informações relativamente estáveis do equipamento dos registros que mudam ao longo do tempo. Fabricante, modelo e localização pertencem ao cadastro; alarmes, leituras e ordens de serviço pertencem ao histórico. Essa separação evita sobrescrever eventos antigos e permite reconstruir a condição do ativo em qualquer data.

A proposta é utilizar uma base relacional para os dados cadastrais e transacionais, com tabelas de séries temporais para medições. Em uma primeira versão, PostgreSQL pode atender ao cadastro, alarmes, intervenções e leituras em volume moderado. Caso o volume e a frequência de telemetria cresçam, uma extensão de séries temporais ou um armazenamento especializado poderá ser avaliado.

### 5.1.1 Estrutura sugerida do cadastro

| Grupo de atributos | Campos propostos | Justificativa |
|---|---|---|
| Identificação | `asset_id`, código patrimonial, nome, tipo, fabricante, modelo, número de série | Identificar sem ambiguidade e relacionar o equipamento às informações do fabricante |
| Localização | concessionária, rodovia, UF, município, km, sentido, pista, latitude, longitude | Localizar no mapa, associar ao trecho e orientar equipes de campo |
| Instalação | data de instalação, data de ativação, vida útil prevista, firmware, versão de configuração | Avaliar idade, obsolescência e necessidade de atualização |
| Operação | estado atual, disponibilidade, última comunicação, última leitura válida, fonte de energia, conectividade | Identificar indisponibilidade e problema de comunicação |
| Criticidade | nota de criticidade, justificativa, redundância, função operacional, exposição do trecho | Diferenciar o impacto de falhas em equipamentos semelhantes |
| Manutenção | última inspeção, próxima inspeção, plano preventivo, garantia, fornecedor responsável | Apoiar planejamento e rastreabilidade |
| Governança | origem dos dados, data de importação, responsável pela atualização, status de validação | Permitir auditoria e identificar dados desatualizados |

A ANTT oferece uma base útil para iniciar o inventário geográfico: os recursos de CFTV e SAT apresentam campos como concessionária, rodovia, UF, quilômetro, município, tipo de pista, sentido, situação e coordenadas; o conjunto de equipamentos de detecção de altura/estação meteorológica também registra tipo de equipamento e localização. [2], [4], [5]

### 5.1.2 Tabelas históricas

| Tabela | Campos essenciais | função |
|---|---|---|
| `ativos` | `asset_id`, tipo, identificação, localização, criticidade, estado | Um registro por ativo |
| `leituras` | `reading_id`, `asset_id`, variável, valor, unidade, instante, origem, qualidade | Um ativo possui muitas leituras |
| `alarmes` | `alarm_id`, `asset_id`, código, severidade, início, fim, reconhecimento, descrição | Um ativo possui muitos alarmes |
| `inspecoes` | `inspection_id`, `asset_id`, data, checklist, resultado, responsável, evidência | Um ativo possui muitas inspeções |
| `ordens_manutencao` | `work_order_id`, `asset_id`, tipo, abertura, conclusão, diagnóstico, ação, peças, duração de indisponibilidade | Histórico de intervenções |
| `avaliacoes_saude` | `asset_id`, data de cálculo, subíndices, ISA, classe, versão da regra | Permite comparar a evolução e reproduzir cálculos |
| `recomendacoes` | `recommendation_id`, ativo, risco, ação, motivo, data, responsável, status | Rastreia a decisão sugerida e seu aceite/rejeição |

**Relacionamentos essenciais:** um ativo pode ter muitas leituras, alarmes, inspeções, ordens de manutenção, avaliações de saúde e recomendações. Cada registro histórico deve manter `asset_id` e carimbo de data e hora. Quando uma localização ou classificação mudar, a alteração deve ser registrada com data de vigência, preservando o histórico anterior.

### 5.1.3 Exemplo de registros simulados

Os três registros abaixo são **exemplos fictícios**, utilizados para testar o modelo. Os nomes de trecho e os valores não representam um inventário real da Motiva ou da ANTT.

| ID simulado | Tipo | Localização ilustrativa | Disponibilidade | Parâmetros | Alarmes | Comunicação | Manutenção em dia | Criticidade |
|---|---|---|---:|---:|---:|---:|---:|---:|
| CAM-SIM-001 | CFTV | Trecho simulado A | 88 | 80 | 70 | 85 | 60 | 5 |
| PMV-SIM-002 | PMV | Trecho simulado B | 94 | 90 | 88 | 90 | 85 | 4 |
| SCA-SIM-003 | Estação meteorológica | Trecho simulado C | 45 | 40 | 35 | 50 | 30 | 5 |

## 5.2 Consulta, busca e ordenação

Para um conjunto pequeno de registros em memória, um dicionário (mapa hash) indexado por `asset_id` permite localizar diretamente o cadastro do equipamento. Para o volume persistente, a consulta deve ocorrer no banco de dados, utilizando índices sobre chaves e campos usados nos filtros.

Consultas previstas:

- localizar um ativo pelo identificador único;
- listar equipamentos por rodovia, concessionária, tipo, município ou situação;
- consultar os últimos alarmes de um equipamento em determinado intervalo;
- recuperar a série histórica do ISA;
- localizar ordens de serviço abertas e atrasadas;
- listar os ativos críticos por maior risco estimado.

**Índices sugeridos no banco:** `asset_id`, (`rodovia`, `km_m`), (`tipo`, `situacao`), `timestamp` das leituras, (`severidade`, `status`) dos alarmes e `status` das ordens de manutenção. Para consultas geográficas, pode-se utilizar PostGIS e índice espacial.

**Ordenação:** para priorizar os atendimentos, a lista pode ser ordenada por risco, criticidade, tendência de degradação e tempo de indisponibilidade. Algoritmos de ordenação eficientes, como Timsort (utilizado pela ordenação nativa do Python) ou ordenação no próprio banco, são adequados. Em termos gerais, algoritmos eficientes de comparação apresentam custo médio da ordem de `O(n log n)`, enquanto uma ordenação simples por inserção pode chegar a `O(n²)` em conjuntos grandes.

A ordenação final não deve considerar apenas o menor ISA. Um equipamento com ISA 70 em trecho crítico e sem redundância pode exigir atendimento antes de outro com ISA 50 instalado em local de baixo impacto e com equipamento reserva. Por isso, a ordenação combina condição com criticidade e risco.

## 5.3 Indicadores operacionais e de manutenção

| Indicador | Fórmula proposta | Interpretação |
|---|---|---|
| Disponibilidade (%) | `(tempo previsto - tempo indisponível) / tempo previsto × 100` | Percentual do período em que o ativo esteve disponível |
| MTTR | `soma do tempo de reparo / número de reparos` | Tempo médio para restaurar o serviço |
| MTBF | `tempo de operação / número de falhas` | Intervalo médio entre falhas, quando houver histórico consistente |
| Taxa de alarmes | `número de alarmes / ativo / período` | Frequência de alertas; deve ser ponderada pela severidade e pelo contexto |
| Reincidência | `alarmes repetidos do mesmo código / total de alarmes × 100` | Sinal de que uma intervenção anterior pode não ter eliminado a causa |
| Cumprimento preventivo (%) | `intervenções preventivas realizadas no prazo / preventivas planejadas × 100` | Aderência ao plano de manutenção |
| Índice de Saúde do Ativo (ISA) | Média ponderada de subíndices normalizados | Síntese da condição observada, sem substituir o diagnóstico técnico |

O indicador de acidentes por quilômetro da ANTT é um exemplo de como dados operacionais podem ser normalizados pela extensão de um trecho. O boletim define o índice de sinistros por quilômetro como número de sinistros dividido pela extensão do trecho. Embora esse indicador não seja um índice de saúde de equipamento, sua lógica de normalização ajuda a comparar trechos de extensões diferentes. [6]

## 5.4 Frente 2 — Opção B: algoritmo de classificação

### 5.4.1 Variáveis utilizadas

| Variável | Tipo | Faixa/unidade | Significado |
|---|---|---|---|
| `disponibilidade` | numérica | 0–100 (%) | Percentual de tempo disponível no período |
| `parametros` | numérica | 0–100 | Conformidade das medições com limites técnicos |
| `score_alarmes` | numérica | 0–100 | Pontuação inversa de alarmes ponderados por severidade; maior é melhor |
| `comunicacao` | numérica | 0–100 (%) | Percentual de comunicações/heartbeats válidos |
| `manutencao` | numérica | 0–100 | Aderência ao plano de inspeção e manutenção |
| `isa` | numérica | 0–100 | Índice calculado de saúde do ativo |
| `criticidade` | inteira | 1–5 | Consequência operacional potencial de uma falha |
| `slope_isa` | numérica | pontos/mês | Inclinação da tendência do ISA estimada por regressão |
| `alarme_critico` | booleana | verdadeiro/falso | Indica um evento cuja severidade exige ação imediata |
| `dados_validos` | booleana | verdadeiro/falso | Indica se os registros necessários são completos, recentes e coerentes |

### 5.4.2 Índice de Saúde do Ativo (ISA)

A equipe propõe uma escala de 0 a 100, em que 100 representa condição observada muito boa e 0 representa condição extremamente degradada. Para uma primeira versão, o índice será uma média ponderada de cinco subíndices, todos normalizados entre 0 e 100:

**ISA = 0,30D + 0,25P + 0,20A + 0,15C + 0,10M**

Onde:

- `D` = disponibilidade operacional;
- `P` = conformidade dos parâmetros medidos com as faixas técnicas do equipamento;
- `A` = pontuação de alarmes, calculada de forma inversa e ponderada pela severidade;
- `C` = qualidade/disponibilidade da comunicação;
- `M` = cumprimento de inspeções e manutenção planejada.

A disponibilidade recebe peso de 30% por representar a capacidade de o ativo cumprir sua função; parâmetros recebem 25% porque podem revelar degradação mesmo com o equipamento ainda conectado; alarmes recebem 20%; comunicação recebe 15%; e manutenção recebe 10%. Esses pesos são **hipóteses iniciais do projeto**, não valores prescritos pela ANTT ou pelos fabricantes. Devem ser calibrados com histórico real, análise de falhas e validação da equipe de manutenção.

**Cuidados de cálculo:** cada subíndice precisa ser normalizado segundo o tipo de equipamento. Uma leitura de temperatura considerada normal para um gabinete pode não ser normal para outro modelo. Os limites devem vir do fabricante, de normas técnicas aplicáveis ou de uma linha de base validada. A ausência de dados não deve gerar nota alta por padrão: dados insuficientes devem resultar em estado `INDETERMINADO`/`DADO DESATUALIZADO`, com abertura de verificação.

### 5.4.3 Faixas de classificação

| ISA | Classificação | Interpretação inicial | Ação recomendada |
|---:|---|---|---|
| 85 a 100 | **Normal** | Sem evidência relevante de degradação no período | Manter monitoramento e plano preventivo |
| 60 a 84,99 | **Atenção** | Há sinais que precisam de acompanhamento ou inspeção | Verificar alarmes/parâmetros e programar inspeção conforme risco |
| 0 a 59,99 | **Crítica** | Condição degradada, falha importante ou risco elevado | Priorizar validação operacional e intervenção de manutenção |

**Regras de sobreposição:** um alarme de segurança definido como crítico pode classificar o ativo como crítico independentemente da média ponderada. Também é necessário tratar separadamente dados ausentes ou desatualizados. O CMA não pode interpretar falta de telemetria como funcionamento normal. Os limites acima são parâmetros iniciais para o protótipo e não substituem limites específicos de engenharia.

### 5.4.4 Demonstração com três equipamentos simulados

| Ativo | D (30%) | P (25%) | A (20%) | C (15%) | M (10%) | Cálculo | ISA | Classe |
|---|---:|---:|---:|---:|---:|---|---:|---|
| CFTV CAM-SIM-001 | 88 | 80 | 70 | 85 | 60 | `0,30×88 + 0,25×80 + 0,20×70 + 0,15×85 + 0,10×60` | **79,15** | Atenção |
| PMV PMV-SIM-002 | 94 | 90 | 88 | 90 | 85 | `0,30×94 + 0,25×90 + 0,20×88 + 0,15×90 + 0,10×85` | **90,30** | Normal |
| SCA SCA-SIM-003 | 45 | 40 | 35 | 50 | 30 | `0,30×45 + 0,25×40 + 0,20×35 + 0,15×50 + 0,10×30` | **41,00** | Crítica |

Os valores da tabela foram criados para testar a fórmula. Eles não são medições de equipamentos reais. Os exemplos também demonstram por que a quantidade de alarmes, isoladamente, não é suficiente: o PMV simulado permanece em condição normal apesar de possuir algum nível de alerta, enquanto a estação meteorológica apresenta baixa pontuação em vários componentes.

### 5.4.5 Fluxograma de processamento
Abaixo segue o fluxograma criado para a resolução do problema

A sequência proposta é:

1. receber leituras, alarmes, cadastro e histórico;
2. verificar campos obrigatórios, data/hora, coerência e atualidade;
3. marcar dados insuficientes como indeterminados, sem atribuir condição normal;
4. calcular os cinco subíndices e o ISA;
5. aplicar regras de alarme crítico e faixas do ISA;
6. combinar a classificação com tendência e criticidade;
7. gerar recomendação explicável e registrar a versão da regra, os dados utilizados e a decisão do responsável.

A imagem que identifica pode ser visualizada abaixo:

![Fluxograma de classificação dos equipamentos](docs/diagramas/fluxograma-classificacao.png)

### 5.4.6 Pseudocódigo da classificação

```text
FUNÇÃO avaliar_ativo(ativo, leituras, alarmes, historico):
    SE cadastro_incompleto(ativo) OU dados_desatualizados(leituras):
        RETORNAR status = "INDETERMINADO",
                 acao = "VALIDAR E INSPECIONAR TELEMETRIA"

    subindices = normalizar_por_tipo_de_ativo(leituras, alarmes, historico)
    isa = 0.30 * D + 0.25 * P + 0.20 * A + 0.15 * C + 0.10 * M

    SE existe_alarme_de_seguranca_critico(alarmes):
        classe = "CRITICA"
    SENAO SE isa < 60:
        classe = "CRITICA"
    SENAO SE isa < 85:
        classe = "ATENCAO"
    SENAO:
        classe = "NORMAL"

    tendencia = calcular_regressao(historico.isa)
    probabilidade = classificar_probabilidade(isa, tendencia, alarmes)
    risco = probabilidade * ativo.criticidade
    acao = recomendar_acao(classe, risco, tendencia)

    salvar_avaliacao(isa, classe, tendencia, risco, acao, dados_de_origem)
    RETORNAR avaliacao
```

Esse pseudocódigo descreve a lógica conceitual de forma resumida da questão apresentada.

---

# 6. Frente 3 — Arquitetura e inteligência de decisão

## 6.1 Camadas do CMA

A arquitetura proposta separa aquisição, qualidade, armazenamento, processamento e apresentação. Essa divisão permite substituir uma fonte de dados sem reescrever todo o sistema e facilita a auditoria das decisões.

### 6.1.1 Representação visual da arquitetura

A Figura 1 apresenta a arquitetura proposta para o Centro de
Monitoramento e Avaliação (CMA), demonstrando o fluxo de informações
desde a aquisição dos dados dos equipamentos rodoviários até a geração
de indicadores, classificações e recomendações de manutenção.

![Arquitetura do CMA](docs/diagramas/arquitetura-cma.png)


### Camada 1 — Aquisição e integração

Recebe informações de CFTV, PMV, SAT, SCA, callboxes, sistemas de manutenção, inspeções e fontes públicas de contexto. A integração pode ocorrer por API REST, arquivos CSV/JSON, gateways de telemetria ou conectores fornecidos pelo fabricante. O método real dependerá dos protocolos e permissões de cada concessionária.

### Camada 2 — Validação e padronização

Converte datas, unidades e códigos para um padrão comum; verifica campos obrigatórios; identifica leituras duplicadas; verifica intervalos de atualização; associa cada registro ao `asset_id`; e registra a fonte e o momento da coleta. Leituras inválidas não devem alimentar o índice como se fossem medições válidas.

### Camada 3 — Repositório e histórico

Armazena o cadastro mestre, leituras, alarmes, inspeções, ordens de manutenção, avaliações de saúde e recomendações. Cada avaliação precisa guardar a versão da fórmula, os valores usados e a data do cálculo, permitindo reproduzir posteriormente o resultado.

### Camada 4 — Motor analítico

Calcula subíndices, ISA, tendências, reincidência de alarmes e indicadores de disponibilidade. Aplica regras de diagnóstico e identifica situações que exigem verificação. Na primeira versão, o motor será determinístico e explicável; modelos estatísticos serão adicionados gradualmente.

### Camada 5 — Priorização e fluxo de manutenção

Combina condição, probabilidade estimada de falha e criticidade. Gera recomendações como monitorar, inspecionar, programar manutenção ou priorizar atendimento. A recomendação deve conter motivo, evidências, nível de confiança e dados que a sustentam. A decisão final deve continuar sob responsabilidade da equipe operacional.

### Camada 6 — Painel operacional

Apresenta indicadores consolidados, mapa, tendências, alarmes, fila de atendimento e histórico do ativo. A interface deve permitir que um gestor saia da visão geral e chegue ao detalhe de um equipamento em poucos passos.

### Segurança e governança transversal

O CMA deve ser projetado com autenticação, autorização por perfil, registro de auditoria, criptografia em trânsito, gestão de segredos, cópias de segurança e segmentação de rede. Como os ativos de campo se relacionam com tecnologia operacional (OT), a integração deve privilegiar leitura controlada e não criar comandos de controle remoto sem análise de segurança e autorização formal. O NIST destaca que sistemas OT possuem requisitos próprios de desempenho, confiabilidade e segurança física, e recomenda considerar riscos específicos desse ambiente. [15]

## 6.2 Regras de diagnóstico e priorização

### 6.2.1 Criticidade operacional

A criticidade é uma característica do contexto do ativo, não apenas da sua condição atual. Propõe-se uma escala de 1 a 5:

| Nível | Descrição | Exemplo de interpretação |
|---:|---|---|
| 1 — Baixa | Falha com efeito local pequeno e alternativas disponíveis | Equipamento complementar em área com cobertura redundante |
| 2 — Moderada | Interrupção limitada, com recuperação simples | Ativo de apoio, sem consequência imediata relevante |
| 3 — Importante | Prejudica parte da operação e exige ação planejada | Sensor que cobre segmento com alternativa parcial |
| 4 — Alta | Reduz capacidade operacional ou comunicação em ponto importante | PMV estratégico ou câmera de trecho com pouca redundância |
| 5 — Essencial | Falha pode comprometer resposta a emergência ou segurança em trecho crítico | Callbox sem alternativa próxima, CFTV de ponto crítico ou estação essencial para um alerta meteorológico local |

A avaliação deve considerar, no mínimo: consequência para segurança, impacto na continuidade do serviço, volume/exposição do tráfego, possibilidade de redundância e tempo esperado para restabelecer a função. A nota precisa ter justificativa registrada e revisão periódica.

### 6.2.2 Probabilidade estimada e risco

Para uma versão inicial, propõe-se uma pontuação de probabilidade de falha (`P`) entre 1 e 5, derivada da classe do ISA, da inclinação da tendência e da presença de alarmes relevantes. A criticidade do ativo (`K`) também varia de 1 a 5. O índice simples de prioridade será:

$$
R = P \times K
$$

O resultado varia de 1 a 25. É um modelo de triagem, não uma probabilidade estatística calibrada. Para converter `R` em probabilidade real de falha, será necessário histórico rotulado de falhas e exposição operacional suficiente.

A pontuação `P` será atribuída por regras iniciais explícitas, passíveis de calibração: **P=1** quando ISA ≥ 85, inclinação maior que −0,5 ponto/mês e sem alarme relevante; **P=2** quando ISA ≥ 85, mas houver queda moderada ou reincidência de alarmes; **P=3** para ISA entre 60 e 84,99 sem queda acelerada; **P=4** para ISA entre 60 e 84,99 com queda igual ou inferior a −2 pontos/mês ou alarmes importantes recorrentes; **P=5** para ISA inferior a 60 ou alarme crítico de segurança. Os limiares de tendência devem ser ajustados por família de equipamento e periodicidade de medição.

| Risco R | Faixa | Tratamento proposto |
|---:|---|---|
| 1–4 | Rotina | Manter monitoramento e manutenção programada |
| 5–9 | Programável | Incluir em rota de inspeção ou janela de manutenção próxima |
| 10–15 | Alto | Inspeção prioritária e análise da causa; programar intervenção em prazo curto |
| 16–25 | Imediato | Validação pelo CCO e prioridade máxima de atendimento, adotando contingência quando necessária |

**Regras de segurança:** um evento crítico relacionado à segurança ou a perda de uma função essencial sem redundância pode elevar a prioridade independentemente do resultado médio. A equipe deve definir os códigos de alarme que provocam esse tratamento com base nos manuais e procedimentos operacionais.

### 6.2.3 Exemplo integrado de diagnóstico

| Ativo simulado | ISA | Tendência (pontos/mês) | Criticidade K | P estimada | R=P×K | Leitura operacional |
|---|---:|---:|---:|---:|---:|---|
| CFTV CAM-SIM-001 | 79,15 | -3,00 | 5 | 4 | **20 — Imediato** | Ainda está em atenção, mas a queda rápida e a localização essencial justificam inspeção prioritária |
| PMV PMV-SIM-002 | 90,30 | -0,34 | 4 | 1 | **4 — Rotina** | Condição estável; manter acompanhamento e manutenção programada |
| SCA SCA-SIM-003 | 41,00 | -3,37 | 5 | 5 | **25 — Imediato** | Condição crítica e deterioração acentuada; validar dados e priorizar atendimento |

O primeiro caso ilustra a questão central do desafio: não basta ordenar pelo valor atual do ISA. Embora o CFTV não esteja na faixa crítica, sua tendência negativa e a alta criticidade fazem com que a recomendação seja mais urgente do que a de um ativo saudável. Já o PMV apresenta um ISA alto e inclinação pequena, portanto não deve ocupar o topo da fila apenas por possuir alarmes isolados de baixa severidade.

### 6.2.4 Recomendações geradas pelo CMA

| Condição + risco | Recomendação | Evidência que deve acompanhar a recomendação |
|---|---|---|
| Normal + rotina | Monitorar e manter plano preventivo | ISA, ausência de alarmes críticos, tendência estável e data da última inspeção |
| Atenção + programável | Aumentar frequência de monitoramento e incluir em inspeção | Subíndice com pior nota, códigos de alarme, reincidência e tendência |
| Atenção + alto | Inspeção prioritária e avaliação de contingência | ISA, criticidade, queda mensal, falta de redundância e impacto do trecho |
| Crítica + qualquer risco | Validar no CCO e abrir atendimento de manutenção | Alarme crítico, parâmetro fora de limite, indisponibilidade e histórico |
| Dados insuficientes | Não classificar como normal; verificar telemetria e confirmar condição em campo | Horário da última leitura, campos ausentes e origem do dado |

## 6.3 Frente 3 — Opção B: regressão linear simples para análise de tendências

### 6.3.1 Objetivo

A regressão linear simples pode estimar a direção e a velocidade de mudança do ISA ao longo do tempo. Ela não prova que o equipamento irá falhar em uma data específica; oferece um sinal quantitativo para que a equipe observe degradação e decida quando inspecionar.

A variável independente `x` representa o tempo (por exemplo, mês 1, mês 2, ...), e a variável dependente `y` representa o ISA calculado em cada período. A reta estimada tem a forma:

$$
\hat{y} = a + bx
$$

O coeficiente angular `b` indica a variação média estimada do ISA por período. Se `b` for negativo, o índice tende a cair; se estiver próximo de zero, não há tendência linear relevante; se for positivo, o índice tende a melhorar. A estimativa por mínimos quadrados busca minimizar a soma dos quadrados dos resíduos entre valores observados e estimados. [16]

$$
b = \frac{\sum (x_i-\bar{x})(y_i-\bar{y})}{\sum (x_i-\bar{x})^2}
$$

$$
a = \bar{y} - b\bar{x}
$$

### 6.3.2 Dados simulados de seis meses

Os valores seguintes são uma série sintética construída para o estudo. Não foram extraídos de telemetria da Motiva ou da ANTT.

| Mês | CFTV CAM-SIM-001 | PMV PMV-SIM-002 | SCA SCA-SIM-003 |
|---:|---:|---:|---:|
| 1 | 94 | 92 | 58 |
| 2 | 91 | 91 | 54 |
| 3 | 88 | 92 | 50 |
| 4 | 85 | 90 | 47 |
| 5 | 82 | 91 | 44 |
| 6 | 79 | 90 | 41 |

### 6.3.3 Resultados da regressão

| Ativo | Equação estimada | Inclinação b | R² ilustrativo | Previsão mês 7 | Previsão mês 8 |
|---|---|---:|---:|---:|---:|
| CFTV CAM-SIM-001 | `ISA = 97,00 − 3,00x` | -3,000 | 1,000 | 76,00 | 73,00 |
| PMV PMV-SIM-002 | `ISA = 92,20 − 0,343x` | -0,343 | 0,514 | 89,80 | 89,46 |
| SCA SCA-SIM-003 | `ISA = 60,80 − 3,371x` | -3,371 | 0,995 | 37,20 | 33,83 |

**Interpretação:**

- O CFTV cai aproximadamente 3 pontos por mês. Mesmo que a última nota ainda esteja na faixa de atenção, a velocidade de deterioração justifica investigação da causa.
- O PMV apresenta oscilação pequena e inclinação próxima de zero. O R² menor mostra que uma reta explica apenas parte da variação; a equipe não deve usar essa previsão isoladamente para justificar uma intervenção.
- A estação meteorológica apresenta queda acentuada e consistente na série simulada. A previsão de dois períodos reforça a necessidade de inspeção e verificação dos sensores, energia e comunicação.

### 6.3.4 Como usar a previsão sem exagerar sua precisão

A regressão deve ser aplicada sobre uma janela definida e dados de qualidade conhecida. Antes de recomendar uma intervenção, o CMA deve verificar:

1. se há quantidade suficiente de observações e frequência regular;
2. se o ISA foi calculado com a mesma versão de fórmula ao longo da série;
3. se houve manutenção, troca de componente ou recalibração que explique uma mudança brusca;
4. se há sazonalidade, variação climática ou mudança de uso que torne a reta inadequada;
5. se os resíduos e a qualidade do ajuste são aceitáveis;
6. se a projeção está limitada a um horizonte curto e compatível com o comportamento observado.

Uma previsão linear não deve ser extrapolada por muitos meses como se fosse certeza. O modelo não conhece automaticamente a causa física da degradação e pode projetar valores fora da escala de 0 a 100. Na implementação, as previsões serão limitadas ao intervalo válido e acompanhadas de um aviso quando a qualidade do ajuste for baixa. A confirmação de uma falha e a decisão de manutenção continuam dependendo de diagnóstico técnico.

---

# 7. Proposta do painel operacional

O painel deve priorizar a tomada de decisão, não apenas apresentar gráficos. O gestor precisa identificar rapidamente quantos ativos exigem atenção, onde estão, por que foram classificados daquela forma e qual ação está pendente.

## 7.1 Visão geral

Indicadores no cabeçalho:

- total de ativos cadastrados;
- ativos normais, em atenção, críticos e com dados insuficientes;
- ISA médio por tipo de equipamento;
- disponibilidade média no período;
- ordens de manutenção abertas, atrasadas e concluídas;
- ativos com tendência de degradação acelerada.

## 7.2 Mapa geográfico

O mapa deverá permitir filtrar por concessionária, rodovia, km, tipo, condição, criticidade e situação de manutenção. O catálogo público da ANTT oferece coordenadas e referências geográficas para conjuntos como CFTV, SAT e PMV; esses dados podem apoiar a montagem de uma camada inicial de inventário, após validação e harmonização dos campos. [2]–[4]

O mapa deve distinguir **localização cadastrada** de **condição operacional**. Um ponto presente no cadastro público não pode ser interpretado automaticamente como ativo em funcionamento naquele instante. A condição só será exibida quando houver leitura recente ou confirmação de inspeção.

## 7.3 Gráficos e tabelas recomendados

| Visualização | O que responde | Interação necessária |
|---|---|---|
| Série temporal do ISA | A saúde está melhorando ou piorando? | Selecionar ativo, período e tipo de indicador |
| Comparação por tipo | Qual categoria concentra mais ativos críticos? | Filtrar por concessionária e trecho |
| Mapa de ativos | Onde estão os pontos críticos? | Abrir detalhe do ativo e rota de inspeção |
| Pareto de alarmes | Quais alarmes mais se repetem? | Filtrar por código, severidade e período |
| Matriz condição × criticidade | Quais ativos combinam pior estado e maior impacto? | Abrir a justificativa da prioridade |
| Fila de manutenção | O que precisa de ação primeiro? | Ordenar por risco, tendência e prazo |
| Linha do tempo do ativo | O que aconteceu antes da degradação? | Consultar leituras, alarmes, inspeções e ordens de serviço |

## 7.4 Detalhe de um ativo

Ao selecionar um equipamento, o painel deverá mostrar identificação, localização, fabricante/modelo, status de comunicação, última leitura válida, ISA atual, evolução histórica, alarmes abertos e reincidentes, ordens de manutenção, criticidade, tendência estimada e recomendação explicável.

A recomendação deve dizer, por exemplo: **“Inspecionar prioritariamente: ISA 79,15 (atenção), tendência de −3 pontos/mês nos últimos seis registros, criticidade 5 e comunicação disponível em 85% do período.”** Esse texto é mais útil do que exibir somente um selo vermelho ou amarelo, pois permite ao gestor entender quais evidências levaram à classificação.

## 7.5 Requisitos de experiência e rastreabilidade

- filtros persistentes e busca por código do ativo;
- tabela ordenável e exportação de resultados;
- legenda consistente para normal, atenção, crítico e indeterminado;
- data/hora da última atualização sempre visível;
- distinção entre recomendação automática e decisão confirmada pelo responsável;
- trilha de auditoria para alterações de dados, pesos, limites e regras;
- layout responsivo e contraste adequado para uso em ambiente operacional.

---

# 8. Papel da análise computacional e da Inteligência Artificial

A análise computacional é necessária para transformar grandes volumes de leituras e eventos em informações comparáveis. Funções calculam indicadores; estruturas condicionais aplicam regras; laços percorrem séries históricas; algoritmos de busca localizam registros; algoritmos de ordenação estruturam prioridades; e métodos estatísticos identificam tendências.

Na primeira versão, a equipe recomenda priorizar **regras transparentes e estatística simples**. O ISA, as faixas de classificação e a pontuação de risco podem ser explicados e reproduzidos. A regressão linear oferece um primeiro sinal de tendência, sem exigir um conjunto de treinamento complexo.

A Inteligência Artificial pode ganhar espaço quando houver dados históricos suficientes e confiáveis, por exemplo para:

- detectar padrões anormais de comportamento que não aparecem em limites simples;
- agrupar alarmes semelhantes e reduzir duplicidade;
- encontrar relações entre clima, tráfego, falhas e indisponibilidade;
- estimar risco de falha por família de equipamento;
- apoiar a análise de causa provável e a priorização;
- produzir resumos operacionais com referência às evidências utilizadas.

**Condição para adoção:** modelos de IA devem ser avaliados por desempenho, taxa de falsos positivos e falsos negativos, estabilidade entre tipos de ativo e explicabilidade. Um alerta falso pode deslocar recursos de uma ocorrência mais importante; um falso negativo pode deixar passar uma falha com impacto à segurança. Por isso, recomendações automáticas devem ser supervisionadas por profissionais do CCO/manutenção.

O CMA não deve usar IA generativa para inventar diagnósticos ou executar comandos em equipamentos rodoviários. Qualquer resumo gerado precisa apontar os dados de origem e deixar claro quando há incerteza. A camada de IA, se implementada, deve ser separada das funções de controle dos dispositivos.

## 8.1 Segurança da tecnologia operacional

Os ativos de campo podem estar conectados a redes e sistemas operacionais. A integração do CMA deve seguir o princípio do menor privilégio: receber dados necessários, evitar comandos de controle na primeira versão, segmentar ambientes, autenticar integrações, registrar acessos e manter tratamento de vulnerabilidades. O guia do NIST sobre segurança de tecnologia operacional observa que sistemas OT precisam preservar desempenho, confiabilidade e segurança física, características que os diferenciam de sistemas corporativos convencionais. [15]

---

# 9. Plano para a Sprint 02

A Sprint 2 deve converter as regras e a arquitetura desta pesquisa em um protótipo funcional de escopo controlado. A equipe não precisa integrar dispositivos reais no primeiro ciclo; pode iniciar com dados públicos de inventário e histórico sintético identificado como tal. Focando na análise e tratamento de dados.

## 9.1 Escopo funcional inicial

1. cadastro, edição e consulta dos ativos;
2. importação de dados geográficos públicos da ANTT para CFTV, PMV e SAT, com registro da fonte e data de extração;
3. carga de exemplos simulados de leituras, alarmes e manutenções;
4. cálculo automático do ISA e classificação normal/atenção/crítica/indeterminado;
5. cálculo da tendência por regressão linear simples;
6. cálculo do risco e ordenação da fila de atendimento;
7. painel com indicadores, gráfico histórico, tabela e mapa;
8. histórico de avaliações e justificativa de cada recomendação.

## 9.2 Sequência de implementação

| Etapa | Entrega | Critério de conclusão |
|---|---|---|
| 1. Preparação | Dicionário de dados, modelo relacional e conjunto de dados de teste | Campos, tipos, unidades e regras documentados |
| 2. Banco e backend | Tabelas de ativos, leituras, alarmes, manutenções e avaliações; API REST | CRUD e consultas básicas testados |
| 3. Importação | Rotina de leitura dos arquivos públicos da ANTT e carga de dados simulados | Registros importados com origem, data e validação |
| 4. Motor de regras | Normalização, ISA, classificação e risco | Testes cobrindo limites, alarmes críticos e ausência de dados |
| 5. Tendência | Regressão linear por ativo | Coeficiente, previsão curta e qualidade do ajuste exibidos |
| 6. Interface | Painel, tabela de prioridades, detalhe e mapa | Usuário consegue filtrar e abrir a justificativa da recomendação |
| 7. Validação | Testes de ponta a ponta, revisão de dados e documentação | Resultados reproduzíveis e limitações visíveis |

## 9.3 Tecnologias propostas

| Componente | Tecnologia sugerida | Motivo |
|---|---|---|
| Linguagem de backend | Python | Boa integração com análise de dados e estatística |
| API | FastAPI | API REST tipada, documentação OpenAPI automática e integração direta com Python |
| Banco de dados | PostgreSQL ou MySQL| Integridade relacional, consultas e índices; permite extensão espacial PostGIS |
| Processamento | Pandas e NumPy | Limpeza, transformação e cálculos numéricos |
| Regressão inicial | Fórmula de mínimos quadrados com NumPy; scikit-learn poderá ser avaliado depois | Simplicidade, reprodutibilidade e validação dos resultados |
| Frontend | React + TypeScript | Interface em componentes e tipagem para reduzir erros |
| Gráficos | Recharts ou Plotly | Séries temporais, comparação e distribuição de indicadores |
| Mapa | Leaflet ou MapLibre | Visualização de ativos georreferenciados |
| Testes | Pytest no backend e Jest no frontend | Testes unitários e de integração |
| Empacotamento | Docker | Ambiente reproduzível para desenvolvimento e implantação |
| Versionamento | Git e GitHub | Histórico de alterações, revisão e colaboração |

As tecnologias são uma proposta inicial, sujeita à compatibilidade com o ambiente exigido pela disciplina e às decisões do grupo.

## 9.4 Testes e critérios de aceite

- um equipamento com ISA igual a 85 deve ser classificado como normal, desde que não exista regra de sobreposição;
- um equipamento com ISA igual a 84,99 deve ser classificado como atenção;
- um equipamento com ISA igual a 60 deve ser atenção;
- um equipamento com ISA inferior a 60 deve ser crítico;
- um alarme de segurança marcado como crítico deve prevalecer sobre a média;
- dados vencidos ou incompletos não podem resultar em classe normal;
- toda recomendação deve informar ISA, criticidade, tendência, regra aplicada e data do cálculo;
- a fila deve ordenar corretamente os ativos por risco e permitir desempate por tempo de indisponibilidade;
- a regressão deve ser testada com dados crescentes, decrescentes, constantes e insuficientes;
- os resultados do protótipo devem ser reproduzíveis a partir dos arquivos de teste versionados.

## 9.5 Riscos e medidas de mitigação

| Risco | Consequência | Mitigação proposta |
|---|---|---|
| Dados públicos incompletos ou com atualização não contínua | Falsa impressão de condição operacional | Exibir a data da fonte e não confundir inventário com telemetria |
| Leituras em escalas diferentes | ISA distorcido | Normalizar por tipo/modelo e documentar limites |
| Alarmes duplicados ou ruidosos | Priorização inadequada | Agrupar por código, janela temporal e ativo; ponderar severidade |
| Pouco histórico de falhas | Previsão fraca | Começar com regras explicáveis; expandir somente após coleta e validação |
| Coordenadas ou cadastro incorretos | Equipe enviada ao local errado | Validar georreferenciamento e registrar fonte da localização |
| Acesso indevido a sistemas de campo | Risco cibernético e operacional | Integração inicialmente somente de leitura, segmentação e auditoria |
| Mudança nos pesos sem governança | Comparações históricas inconsistentes | Versionar regras e guardar a versão usada em cada avaliação |

---

# 10. Conclusões da Sprint 1

A pesquisa mostrou que o CMA precisa ser pensado como uma ferramenta de decisão operacional, e não apenas como um painel de alarmes. Os equipamentos rodoviários têm funções distintas, os seus indicadores de condição também são diferentes e o impacto de uma falha depende do local, da redundância e do serviço prestado.

A consulta às bases públicas da ANTT confirmou que já existe material que pode apoiar o inventário e a contextualização geográfica dos ativos, com conjuntos específicos de CFTV, PMV, SAT e equipamentos meteorológicos. A regulamentação também demonstra a integração funcional entre CCO, sensoriamento, câmeras, painéis e comunicação de emergência. Ao mesmo tempo, a pesquisa revelou uma limitação importante: dados públicos de cadastro não substituem telemetria operacional nem histórico de manutenção em nível de ativo sendo necessário o acompanhamento constante dos aparelhos eletrônicos.

Por esse motivo, a proposta da equipe combina três níveis de análise: **condição atual**, representada pelo ISA; **evolução temporal**, representada pela regressão linear; e **consequência da falha**, representada pela criticidade. A recomendação final nasce da combinação desses fatores e fica registrada com justificativa. Esse desenho procura evitar tanto o excesso de alarmes quanto a falsa tranquilidade diante de um ativo que ainda funciona, mas está se degradando rapidamente.

A Sprint 2 deverá validar o modelo com dados simulados, importar informações públicas de inventário e construir um protótipo que permita verificar se as regras são compreensíveis, reproduzíveis e úteis para ordenar ações de manutenção. A calibração final dos pesos e limites exigirá dados reais, manuais dos fabricantes e participação de profissionais responsáveis pela operação rodoviária.

---

# 11. Referências

> **Data de consulta das fontes digitais:** 29 de novembro de 2026.

1. **AGÊNCIA NACIONAL DE TRANSPORTES TERRESTRES (ANTT).** Resolução nº 6.000, de 1º de dezembro de 2022 — Regulamento das Concessões Rodoviárias, especialmente arts. 181 a 186. Disponível em: <https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirTextoAto&cod_menu=5408&cod_modulo=161&numeroAto=00006000&orgao=DG%2FANTT%2FMI&pesquisa=true&seqAto=000&tipo=RES&valorAno=2022>. Acesso em: 29 nov. 2026.
2. **ANTT.** Dados Abertos — CFTV (Circuito Fechado de Televisão). Disponível em: <https://dados.antt.gov.br/dataset/cftv>. Acesso em: 29 nov. 2026.
3. **ANTT.** Dados Abertos — PMV (Painéis de Mensagem Variável). Disponível em: <https://dados.antt.gov.br/dataset/pmv>. Acesso em: 29 nov. 2026.
4. **ANTT.** Dados Abertos — SAT (Contador de Tráfego Veicular). Disponível em: <https://dados.antt.gov.br/dataset/sat>. Acesso em: 29 nov. 2026.
5. **ANTT.** Dados Abertos — Equipamentos de Detecção de Altura / Estação Meteorológica. Disponível em: <https://dados.antt.gov.br/dataset/deteccao-de-altura>. Acesso em: 29 nov. 2026.
6. **ANTT.** Boletim Anual de Sinistros de Trânsito em Rodovias — 2024. Disponível em: <https://www.gov.br/antt/pt-br/assuntos/rodovias/informacoes-gerais/boletim-anual-de-acidentes/boletim_anual_de_acidentes_2024_v6-1_compressed.pdf>. Acesso em: 29 nov. 2026.
7. **ANTT.** Dados Abertos — Acidentes por Quilômetro. Disponível em: <https://dados.antt.gov.br/dataset/acidentes-quilometro-rodovias>. Acesso em: 29 nov. 2026.
8. **MOTIVA.** Dados e Movimentação nas Concessões. Disponível em: <https://ri.motiva.com.br/dados-e-movimentacao-nas-concessoes/>. Acesso em: 29 nov. 2026.
9. **INTERNATIONAL ORGANIZATION FOR STANDARDIZATION (ISO).** ISO 55000:2024 — Asset management: vocabulary, overview and principles. Disponível em: <https://www.iso.org/standard/83053.html>. Acesso em: 29 nov. 2026.
10. **ANTT.** Programa de Exploração da Rodovia — documentação pública de concessão (exemplo de especificação de telefonia de emergência/call boxes). Disponível em: <https://www.gov.br/antt/pt-br/assuntos/rodovias/concessionarias/lista-de-concessoes/eco101/documentos-de-gestao/anexos-do-contrato/per-original.pdf>. Acesso em: 29 nov. 2026.
11. **U.S. DEPARTMENT OF ENERGY.** Operations and Maintenance Challenges and Solutions. Disponível em: <https://www.energy.gov/cmei/femp/operations-and-maintenance-challenges-and-solutions>. Acesso em: 29 nov. 2026.
12. **IBM.** Maximo Application Suite — Asset Performance Management. Disponível em: <https://www.ibm.com/br-pt/products/maximo/asset-performance-management>. Acesso em: 29 nov. 2026.
13. **SCHNEIDER ELECTRIC.** EcoStruxure Asset Advisor. Disponível em: <https://www.se.com/br/pt/product-range/64477-ecostruxure-asset-advisor/>. Acesso em: 29 nov. 2026.
14. **SIEMENS.** Senseye Predictive Maintenance. Disponível em: <https://www.siemens.com/pt-br/products/industrial-digitalization-services/senseye-predictive-maintenance/>. Acesso em: 29 nov. 2026.
15. **NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST).** SP 800-82 Rev. 3 — Guide to Operational Technology (OT) Security. Disponível em: <https://csrc.nist.gov/pubs/sp/800/82/r3/final>. Acesso em: 29 nov. 2026.
16. **PENNSYLVANIA STATE UNIVERSITY.** STAT 501 — Simple Linear Regression. Disponível em: <https://online.stat.psu.edu/stat501/Lesson01>. Acesso em: 29 nov. 2026.

---
