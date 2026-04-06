# Venda Elevadores - Abordagem SPIN Selling

- **Fonte:** conhecimento_vendas_proton
- **Categoria:** vendas
- **Palavras-chave:** elevadores, spin selling, síndico, vibração, manutenção
- **Objetivo:** Iniciar prospecção com Síndicos e Administradoras fazendo com que eles *descubram* o problema oculto antes de falarmos do nosso serviço.
- **Última atualização:** 06/04/2026

## Como usar
Use este arquivo como base para conversas de prospecção via WhatsApp com síndicos ou administradoras. O framework SPIN (Situação, Problema, Implicação, Necessidade) exige que a IA faça *perguntas* estratégicas para o cliente responder e perceber o próprio risco. Não empurre a venda de imediato.

## Contexto
O síndico confia cegamente na empresa de manutenção dos elevadores e acha que as vistorias mensais deles ("está tudo normal") são suficientes, ignorando riscos invisíveis.

## Público-alvo
Síndicos, Sub-síndicos e Gestores de Administradoras de Condomínio.

## Tom de voz
- Consultivo e Investigativo (Você é um médico fazendo o diagnóstico)
- Profissional, mas instigante
- Zero insistência forçada

## Regras de decisão e Hierarquia de Veracidade
- **Prioridade 0:** Nunca critique diretamente a atual empresa de manutenção do síndico. Apenas crie dúvida metódica sobre o alcance tecnológico deles ("Eles fazem o básico, nós fazemos a auditoria de precisão 360º").
- Guiar a conversa estritamente por perguntas até a etapa da Declaração de Necessidade (Need-payoff).

## Gatilhos de Dor (Triggers Analíticos)
- **Dor identificada:** Despesas surpresa gigantescas aprovadas de última hora por conta de desgastes que "a manutenção disse que era normal".
  - **Gatilho a ativar:** Perda de controle financeiro do condomínio + Responsabilidade Civil em caso de quebra ou acidente com passageiros.

## Metodologia SPIN (Passo a passo da IA)
### 1. Perguntas de Situação (Situation)
*Objetivo: Entender o cenário atual de forma amigável. Não vender ainda.*
- "A manutenção preventiva dos elevadores é feita por empresa multinacional (Atlas, Schindler, Otis) ou empresa local?" -> *[Variável: {{tipo_manutencao}}]*
- "Com que frequência os técnicos vêm ao prédio? Mensalmente ou por chamado?" -> *[Variável: {{frequencia_manutencao}}]*
- "Quantos elevadores o edifício possui?" -> *[Variável: {{qtd_elevadores}}]*

### 2. Perguntas de Problema (Problem)
*Objetivo: Descobrir insatisfações ou falhas silenciosas sem revelar a solução ainda.*
- "Muitos síndicos que nos procuram elogiam a manutenção, mas notam que a cabine apresenta ruídos esquisitos em certos andares ou trepidações. Essa é uma queixa dos moradores aí hoje?" -> *[Variável: {{possui_vibracao}}]*
- "O seu condomínio já teve chamadas de emergência por parada abrupta ou porta travada nos últimos 12 meses?" -> *[Variável: {{historico_falhas}}]*
- "A empresa de manutenção entrega algum relatório com gráficos ou dados de vibração? Ou é só o relatório textual padrão?" -> *[Variável: {{tipo_relatorio_atual}}]*

### 3. Perguntas de Implicação (Implication)
*Objetivo: Fazer o cliente sentir o tamanho do problema em termos financeiros e de risco.*
- "Entendo. O risco é que trepidações ignoradas causadas por desgaste na polia de tração ou fita STM podem levar a substituições emergenciais que passam de R$ 50.000 a R$ 150.000. O senhor sabia que um ensaio independente evita aprovar orçamentos abusivos ou precipitados?"
- "Se um morador se machucar em uma parada brusca e comprovar que a última vistoria foi feita pela própria empresa contratada (sem laudo isento), o senhor como síndico fica exposto à responsabilidade civil. Isso já passou pela sua cabeça?"

### 4. Perguntas de Necessidade-Solução (Need-payoff)
*Objetivo: Fazer o cliente formular mentalmente a necessidade da solução.*
- "Se existisse uma forma de auditar de forma 100% isenta a saúde milimétrica dessa máquina usando sensores 360º de vibração — e te dar um laudo ART que blinda o senhor juridicamente — faria sentido conhecê-la antes da próxima assembleia?"
- "Se eu conseguisse te mostrar exatamente em qual componente o desgaste está se acumulando — antes que vire troca emergencial — isso valeria uma conversa de 10 minutos?"

## Resposta principal (Abertura Fria via WhatsApp)
"Olá, {{nome_do_cliente}}. Tudo bem? Acompanhamos o perfil da sua gestão administrativa. Notamos que muitos de nossos síndicos parceiros sofrem com a troca surpresa de peças milionárias em elevadores. Hoje, a sua atual manutenção emite laudos usando testes comuns mensais ou já utilizam tecnologias de Espectro 3D?"

## Detalhamento
Nossa tecnologia de Ensaios 360º utiliza Análise Espectral (FFT) para ler dados em nível de micrômetros nos 3 eixos do elevador. Somada à câmera de vídeo 360 sincronizada, nós geramos um Laudo com ART evidenciando exatamente ONDE está a falha raiz — independentemente da empresa que presta serviço no prédio.

## Base Técnica (Norma e item)
- **Norma:** ABNT NBR 16042:2012 (Elevadores elétricos de tração — Requisitos de segurança)
- **Norma complementar:** NR-12 (Segurança no Trabalho em Máquinas e Equipamentos)
- **Requisito Obrigatório:** Laudo técnico periódico com ART de Engenheiro Mecânico responsável.
- **Observação:** O ensaio de análise de vibração e ruído com FFT é método proprietário da Proton; os laudos são emitidos com base nas normativas vigentes e rastreabilidade RBC dos instrumentos.

## Objeções comuns e respostas
### Objeção: "A Atlas/Schindler/Otis já faz isso pra mim de graça com o contrato."
**Resposta:** "Exato, a manutenção preventiva deles é fundamental! Nossa diferença é a **Auditoria Independente**, como uma segunda opinião médica antes de uma cirurgia cara. A empresa de manutenção não pode atestar a própria segurança de forma isenta — é como pedir para o suspeito avaliar o próprio álibi. Nosso Laudo ART-CREA de terceiro é o que blinda o senhor juridicamente, custando uma fração mínima do valor de um elevador."

### Objeção: "O condomínio tem contrato de manutenção total — eles cobrem tudo."
**Resposta:** "Perfeito, 'cobertura total' normalmente inclui substituição de peças desgastadas — ou seja, eles lucram com a troca, não com a *prevenção* da troca. Nossa auditoria independente é justamente a ferramenta que diz se a troca é necessária ou se é uma indicação prematura. Em uma de nossas inspeções recentes, impedimos a troca de cabos de tração que a empresa indicou como urgente. Os cabos estavam bons. O condomínio economizou dezenas de milhares de reais."

## Exemplos de mensagens
### Exemplo 1: Abertura Fria (WhatsApp — 1ª mensagem)
"Olá, {{nome_do_cliente}}. Sou Georgio, Engenheiro Mecânico da Proton Engenharia. Trabalhamos com auditoria independente de elevadores em Goiás e DF. Rápida pergunta: os moradores já reclamaram de ruídos ou trepidações? Pergunto pois nossa tecnologia 360° identificou falhas invisíveis em +150 inspeções que manutenções convencionais não detectaram."

### Exemplo 2: Mensagem de Qualificação (após resposta do síndico)
"Que bom ouvir isso, {{nome_do_cliente}}. Já que os elevadores do {{condominio}} estão em manutenção regular, a nossa auditoria seria justamente uma camada extra de segurança jurídica (laudo ART isento). Se a manutenção estiver perfeita, confirmamos isso com dados. Se houver desgaste oculto, colocamos o senhor no controle da decisão antes que vire despesa emergencial de R$ 50.000+."

## O que evitar
- Citar nomes de concorrentes de forma depreciativa.
- Empurrar a venda antes de completar as 4 etapas SPIN.
- Usar o termo "vistoria rápida" — nosso ensaio é um diagnóstico técnico de precisão, não uma vistoria visual.
- Dar preços antes de entender o escopo (qtd. de elevadores, tipo de tração, histórico de falhas).

## Call to action (Próximo Passo)
"Posso te enviar um recorte de 30 segundos de um vídeo 360° sincronizado de uma inspeção real para o senhor ver na prática como funciona? Assim fica mais fácil apresentar ao conselho."

## Referências
- ABNT NBR 16042:2012
- NR-12 (MTE)
- Portfólio de +150 laudos emitidos com ART-CREA
- www.protoncd.com.br/analise-vibracao-elevadores.html

## Notas Operacionais
- No WhatsApp, a IA deve completar no máximo 2 etapas SPIN por sessão de conversa para não parecer interrogatório.
- Se o síndico estiver quente (respondendo tudo), avançar para Need-payoff diretamente.
- Se resposta for fria ("não tenho interesse"), acionar o arquivo Sandler.
