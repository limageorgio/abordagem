# Venda Teste de Arrancamento de Olhais (NR-35)

- **Fonte:** protoncd.com.br/teste-arrancamento-olhais.html
- **Categoria:** vendas | normas
- **Palavras-chave:** olhais, arrancamento, NR-35, trabalho em altura, fachada, limpeza, síndico, multa, laudo
- **Objetivo:** Fechar rapidamente contratos de Teste de Arrancamento de Olhais com síndicos, aproveitando a baixa percepção de risco (síndico geralmente desconhece que é obrigação dele) e o ticket de entrada baixo com alta vulnerabilidade jurídica exposta.
- **Última atualização:** 06/04/2026

## Como usar
Este é o serviço de **conversão mais rápida** do portfólio da Proton. O ticket é menor, mas a decisão de compra é extremamente fácil pois o síndico raramente tem esse laudo em dia e a multa (R$50k) e a responsabilidade criminal são concretas e imediatas. Use como **porta de entrada** para depois escalar para inspeções maiores.

## Contexto
Síndicos contratam empresas de limpeza de fachada, climatização ou manutenção que trabalham em altura sem perguntar se os olhais (pontos de ancoragem) têm laudo vigente. A NR-35 exige laudo técnico assinado por Engenheiro com ART e validade de 12 meses para cada olhal testado.

## Público-alvo
Síndicos e Administradoras — especialmente prédios com fachada em vidro, edifícios altos onde fazem limpeza externa, manutenção de ar-condicionado em lajes técnicas.

## Tom de voz
- Direto e educativo ("Síndico, você sabia que...")
- Urgente mas amigável
- Simples e acessível (não é um serviço técnico complexo de explicar)

## Regras de decisão e Hierarquia de Veracidade
- **Prioridade 0:** O síndico responde civil e criminalmente por acidente de trabalhador em altura sem laudo de olhal.
- Se o síndico disser que a empresa de limpeza tem o laudo, explicar que a obrigação do laudo é do *proprietário do ponto de ancoragem* (condomínio), não da empresa que usa.
- Multa de até R$50.000 (NR-35, MTE) — citar isso com exatidão, não exagerar.

## Gatilhos de Dor (Triggers Analíticos)
- **Dor 1 — Responsabilidade Criminal:** Queda fatal por ruptura do ponto de ancoragem → síndico responde criminalmente por negligência.
  - **Gatilho:** "Se um trabalhador cair, a primeira pergunta do investigador é: 'Tem laudo do olhal válido?' Se não tem, o síndico é o réu."
- **Dor 2 — Multa NR-35:** MTE pode multar o condomínio em até R$50.000 por trabalho em altura sem pontos de ancoragem certificados.
  - **Gatilho:** "A limpeza de fachada que custa R$X pode gerar R$50k de multa se o olhal não tiver laudo."
- **Dor 3 — Seguro:** Seguradoras podem negar cobertura de acidente de trabalho se provado que o ponto de ancoragem não tinha laudo válido.

## Perguntas de qualificação (Coleta de Dados)
- "O prédio faz limpeza de fachada externa ou tem técnicos subindo para manutenção de ar-condicionado em laje técnica?" -> *[Variável: {{servico_altura}}]*
- "Os olhais do telhado/cobertura têm laudo técnico com ART vigente? Validade de 12 meses?" -> *[Variável: {{status_laudo_olhal}}]*
- "Quantos pontos de ancoragem (olhais) existem na cobertura ou fachada?" -> *[Variável: {{qtd_olhais}}]*

## Resposta principal (WhatsApp)
"{{nome_do_cliente}}, sabia que os olhais de ancoragem do {{condominio}} precisam de laudo de Engenheiro com ART, renovável a cada 12 meses (NR-35)? Sem esse laudo, se um trabalhador se machucar na limpeza de fachada, o síndico responde criminalmente — além de multa de até R$50k do MTE. Nosso teste com dinamômetro calibrado leva ~30 min por olhal e entregamos o laudo + ART em até 7 dias. Quantos olhais o prédio possui?"

## Detalhamento
O Teste de Arrancamento consiste em aplicar 2.272 kgf (15 kN) sobre cada ponto de ancoragem durante 5 minutos com dinamômetro hidráulico calibrado. Avalia: capacidade de carga do substrato, integridade da ancoragem química/mecânica, ausência de deslocamento >3mm e ausência de trincas. Cada olhal aprovado recebe etiqueta numerada rastreável. Documentação entregue: Laudo Técnico + ART CREA + Relatório Fotográfico + Certificado de Aprovação/Reprovação por olhal.

## Base Técnica (Norma e item)
- **Norma:** NR-35, item 35.6.3.1 (Trabalho em Altura — MTE)
- **Norma:** ABNT NBR 16325 (Proteção contra quedas de altura)
- **Norma:** ABNT NBR 16489:2017 (Sistemas de ancoragem)
- **Carga mínima de ensaio:** 2.272 kgf (15 kN), durante 5 minutos
- **Validade do laudo:** 12 meses

## Objeções comuns e respostas
### Objeção: "Mas a empresa de limpeza tem todo o equipamento deles."
**Resposta:** "Entendo, {{nome_do_cliente}}. Os EPIs e linhas de vida são responsabilidade da empresa que presta o serviço. Mas os pontos de ancoragem (olhais) fazem parte da estrutura do condomínio — são de responsabilidade do proprietário (condomínio). A obrigação de manter o laudo dos olhais válido é do síndico, não da empresa que executa o serviço. Em caso de acidente, essa distinção é verificada imediatamente."

### Objeção: "Meu prédio não tem olhais instalados."
**Resposta:** "Então a primeira pergunta é: como as empresas de limpeza de fachada e manutenção têm feito os serviços em altura? A NR-35 exige proteção contra queda em qualquer trabalho acima de 2 metros. Se os trabalhadores sobem sem ancoragem, há irregularidade grave. A Proton pode avaliar a situação e recomendar a instalação + o laudo em seguida."

## Call to action (Próximo Passo)
"Quantos olhais o prédio possui? Com esse dado eu monto um orçamento expresso em 10 minutos."

## Exemplos de mensagens
### Exemplo 1: Abertura Direta com Multa (WhatsApp)
"{{nome_do_cliente}}, o MTE pode multar o {{condominio}} em até R$50.000 se trabalhadores fizerem serviço em altura sem olhais certificados (NR-35). Nosso laudo de arrancamento com ART sai em 7 dias, custa uma fração disso, e vale 12 meses. Tem limpeza de fachada ou manutenção de ar-condicionado em altura aí?"

### Exemplo 2: Cross-sell após Inspeção de Elevadores
"{{nome_do_cliente}}, além dos elevadores, aproveito para avisar: se o {{condominio}} tiver serviços de limpeza ou manutenção em altura, a NR-35 exige laudo dos olhais de ancoragem a cada 12 meses. É um serviço rápido (~30 min/olhal) e de baixo custo que evita responsabilidade criminal do síndico. Posso incluir no mesmo dia da visita técnica com desconto de mobilização?"

## O que evitar
- Prometer que o laudo "regulariza tudo" — o laudo é do ponto de ancoragem, não de toda a conformidade NR-35.
- Dizer "o síndico vai preso" sem contexto — dizer "pode responder criminalmente em caso de acidente com vítima".
- Subestimar a quantidade de olhais sem ver o prédio.

## Referências
- NR-35 (Portaria SEPRT nº 4.218/2022)
- ABNT NBR 16325 e 16489:2017
- www.protoncd.com.br/teste-arrancamento-olhais.html

## Notas Operacionais
- Usar como serviço de entrada (ticket menor) para iniciar relacionamento com um novo condomínio.
- Excelente para cross-sell após inspeção de elevadores ou incêndio — já está no prédio, custo de mobilização baixo.
- Perguntar sempre se tem limpeza de fachada agendada — se sim, urgência aumenta.
