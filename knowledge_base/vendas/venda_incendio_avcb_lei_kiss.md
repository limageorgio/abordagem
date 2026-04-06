# Venda Combate a Incêndio / AVCB - Gatilho Lei Kiss

- **Fonte:** protoncd.com.br/inspecao-combate-incendio.html
- **Categoria:** vendas | normas
- **Palavras-chave:** incêndio, AVCB, CERCON, Lei Kiss, hidrante, sprinkler, bomba, síndico, responsabilidade criminal
- **Objetivo:** Converter síndicos e administradoras abordando o risco criminal e civil de operar com sistemas de incêndio sem vistoria técnica válida, usando a Lei Kiss como gatilho primário.
- **Última atualização:** 06/04/2026

## Como usar
Este arquivo usa o gatilho mais contundente do portfólio da Proton: a **Lei Kiss (Lei 13.425/2017)** e o dado de que 80% dos sistemas de combate a incêndio não funcionam em emergências reais. O tom é de alerta, não de medo infundado. A IA deve educar o síndico sobre o risco e posicionar a inspeção como proteção jurídica.

## Contexto
O síndico não pensa no sistema de incêndio até o momento em que precisa dele. A empresa de manutenção predial "olha" os extintores mas raramente testa a bomba de incêndio, a jockey pump e o hidrante sob pressão real. 80% dos sistemas falham quando acionados em emergência de acordo com dados técnicos do setor.

## Público-alvo
Síndicos e Administradoras de Condomínios Residenciais e Comerciais.

## Tom de voz
- Educativo e preventivo (não ameaçador)
- Ancorado em dados reais e lei federal
- Protetor ("Quero garantir que o senhor está protegido")

## Regras de decisão e Hierarquia de Veracidade
- **Prioridade 0:** A Lei Kiss (13.425/2017) é real e cita responsabilidade criminal. Citar com precisão, nunca exagerar.
- Se o cliente perguntar sobre a própria responsabilidade, esclarecer que o síndico é gestor e responde per se por negligência na conservação de sistemas de segurança.
- Nunca prometer que o condomínio obterá AVCB sem vistoria técnica in loco.

## Gatilhos de Dor (Triggers Analíticos)
- **Dor 1 — Lei Kiss:** Lei 13.425/2017 responsabiliza criminalmente gestores por sinistros onde se comprova ausência de conformidade de segurança contra incêndio.
  - **Gatilho:**"Os responsáveis pela Boate Kiss foram condenados a mais de 20 anos. O síndico do seu condomínio tem laudo técnico isento de terceiro atestando que o sistema funciona?"
- **Dor 2 — Falha silenciosa:** 80% dos sistemas de incêndio falham na emergência real por falta de manutenção e teste.
  - **Gatilho:** "Bomba sem teste, hidrante sem água e alarme mudo não salvam vidas."
- **Dor 3 — Seguro:** Seguradoras podem recusar cobertura de incêndio sem AVCB/CERCON válido.
  - **Gatilho:** Prejuízo financeiro direto para o condomínio.

## Perguntas de qualificação (Coleta de Dados)
- "O condomínio possui AVCB ou CERCON válido? Sabe a data de vencimento?" -> *[Variável: {{status_avcb}}]*
- "A última vez que a bomba de incêndio foi testada sob carga — com medição de pressão e vazão — foi quando?" -> *[Variável: {{ultimo_teste_bomba}}]*
- "O sistema de alarme de incêndio (detectores de fumaça) é testado mensalmente conforme NBR 17240?" -> *[Variável: {{manutencao_alarme}}]*

## Resposta principal (WhatsApp)
"{{nome_do_cliente}}, sabia que 80% dos sistemas de combate a incêndio falham em emergências reais? Bomba sem teste real de carga, hidrante sem pressão verificada e alarme sem bateria testada são problemas silenciosos. A Lei Kiss (13.425/2017) responsabiliza criminalmente o responsável pelo prédio em caso de sinistro com vítimas. Nossa inspeção técnica verifica tudo com laudo ART — emissão obrigatória para AVCB/CERCON. O sistema do {{condominio}} está com laudo de terceiro em dia?"

## Detalhamento
A inspeção de combate a incêndio da Proton cobre: bomba principal e jockey pump (teste real de partida automática + medição de vazão e pressão), hidrantes e mangotinhos (teste de fluxo e pressão mínima conforme NBR 13714), sistema de sprinklers (válvulas de alarme, pressão), detecção e alarme (teste de detectores, botoeiras, bateria de backup) e VRPs (válvulas redutoras de pressão). Entrega: Laudo Técnico + ART CREA + Relatório de Testes + Fotográfico. Obrigatório para AVCB/CLCB/CERCON.

## Base Técnica (Norma e item)
- **Norma principal:** ABNT NBR 13714:2000 (Hidrantes e Mangotinhos — teste semestral obrigatório)
- **Norma:** ABNT NBR 10897:2020 (Sprinklers)
- **Norma:** ABNT NBR 17240:2010 (Detecção e Alarme)
- **Lei:** Lei nº 13.425/2017 — Lei Kiss (Art. 3º: responsabilização criminal)
- **Observação:** Para emissão de CERCON em Goiás, ART de cada sistema é obrigatória.

## Objeções comuns e respostas
### Objeção: "A empresa de manutenção já faz isso junto com a manutenção predial."
**Resposta:** "Entendo, {{nome_do_cliente}}. A manutenção predial garante que os extintores estão no prazo e que a caixa de hidrante está fechada. Mas a inspeção técnica com ART exige testes funcionais com medição de pressão/vazão, partida automática da bomba monitorada e teste real de detectores de fumaça. Esses testes geram os dados que o laudo precisa. Posso verificar se o laudo atual do {{condominio}} contém esses valores medidos?"

### Objeção: "O prédio tem contrato com empresa de manutenção de incêndio."
**Resposta (Gap Selling + Sandler):** "Perfeito, isso é o correto. A empresa de manutenção faz o trabalho preventivo. Nosso laudo é a auditoria independente de terceiro que confirma se esse trabalho foi feito corretamente — exatamente o que o CBMGO/Corpo de Bombeiros exige para o AVCB/CERCON. É a diferença entre 'a empresa disse que fez' e 'o engenheiro verificou e assinou'."

## Call to action (Próximo Passo)
"Posso apresentar um escopo rápido de inspeção para o {{condominio}}? Com a quantidade de andares do prédio, calculo o volume em 15 minutos."

## Exemplos de mensagens
### Exemplo 1: Abertura com Dado Impactante (WhatsApp)
"{{nome_do_cliente}}, dado alarmante do setor: 80% dos sistemas de incêndio predial falham em emergências por falta de teste real. Bomba que não é testada sob carga não liga quando precisa. A Lei Kiss (2017) responsabiliza criminalmente o gestor em caso de sinistro. A Proton faz a inspeção técnica com laudo ART para AVCB/CERCON. Quando foi o último laudo de terceiro no {{condominio}}?"

### Exemplo 2: Abordagem Processual (Para Síndico Recém-Eleito)
"Olá {{nome_do_cliente}}, como novo síndico do {{condominio}}, um dos primeiros passos que recomendamos é verificar o AVCB/CERCON vigente e os laudos dos sistemas de incêndio. Assumir uma gestão com sistema de combate a incêndio irregular cria responsabilidade para o seu mandato mesmo que o problema seja da gestão anterior. A Proton faz um diagnóstico inicial para proteger o senhor."

## O que evitar
- Citar a tragédia da Boate Kiss de forma leviana ou sem contexto técnico.
- Afirmar que o condomínio "vai pegar fogo" ou usar linguagem catastrófica.
- Prometer emissão de AVCB/CERCON antes de conhecer o escopo real.

## Referências
- ABNT NBR 13714:2000, 10897:2020, 17240:2010
- Lei nº 13.425/2017 (Lei Kiss)
- www.protoncd.com.br/inspecao-combate-incendio.html
- www.protoncd.com.br/cercon-goias.html

## Notas Operacionais
- Este arquivo pode ser combinado com o CERCON para oferecer pacote completo.
- Se o síndico mencionar que o CERCON venceu, usar urgência: CERCON vencido = seguro inválido = responsabilidade exposta.
- Para SP/MG usar "AVCB/CLCB" em vez de "CERCON".
