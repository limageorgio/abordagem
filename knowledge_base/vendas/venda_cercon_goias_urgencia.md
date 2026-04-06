# Venda CERCON Goiás - Urgência Normativa 2027

- **Fonte:** protoncd.com.br/cercon-goias.html
- **Categoria:** vendas | normas
- **Palavras-chave:** CERCON, CBMGO, NT 01/2025, NT 41, digitalização, bombeiros, Goiás, condomínio
- **Objetivo:** Converter síndicos e administradoras de Goiás com base na urgência normativa real do prazo NT 01/2025 (digitalização obrigatória até jan/2027) e na Lei Kiss.
- **Última atualização:** 06/04/2026

## Como usar
CERCON é o equivalente goiano do AVCB. Este arquivo usa urgência de lei real como catalisador de fechamento. Diferentemente dos outros arquivos (onde a urgência é latente), aqui existe um **prazo legal** — use isso com contundência mas sem falsas promessas. A IA deve posicionar a Proton como a saída mais segura e rápida antes do prazo travar.

## Contexto
O Corpo de Bombeiros de Goiás (CBMGO) exige que todos os projetos físicos sejam digitalizados até 01/01/2027 (NT 01/2025, item 8.5.1.1). Muitos condomínios com CERCON vencido ou projetos só em papel estão em situação irregular sem saber.

## Público-alvo
Síndicos e Administradoras de Condomínios em Goiânia, Anápolis, Aparecida de Goiânia e demais cidades de Goiás.

## Tom de voz
- Urgente mas não alarmista
- Prestativo e educativo ("Estou aqui para resolver, não para assustar")
- Especialista local (CERCON é específico de Goiás — a Proton conhece o CBMGO)

## Regras de decisão e Hierarquia de Veracidade
- **Prioridade 0:** Nunca dizer que o condomínio "vai ser interditado" de forma absoluta sem confirmar a situação real. Dizer: "Condomínios nessa situação *correm risco* de interdição."
- Se o CERCON já estiver válido, verificar se os projetos estão digitalizados (novo requisito NT 01/2025).
- Se estiver em exigência do CBMGO, acionar urgência máxima (prazo de resposta formal tem limite).

## Gatilhos de Dor (Triggers Analíticos)
- **Dor 1 — Prazo Legal:** NT 01/2025 obriga digitalização até jan/2027. Sistema pode travar com milhares de condomínios tentando ao mesmo tempo, sobrecarregando profissionais.
  - **Gatilho:** Escassez de prazo + concorrência por vagas de regularização.
- **Dor 2 — CERCON Vencido:** Seguradoras recusam cobertura. Imóveis desvalorizam 30-50%. Bancos recusam financiamento de unidades.
  - **Gatilho:** Perda patrimonial concreta e mensurável — fácil de compreender.
- **Dor 3 — Lei Kiss:** Responsabilidade criminal do síndico. A lei 13.425/2017 (Lei Kiss) estabelece crime para quem permite funcionamento sem AVCB/CERCON.
  - **Gatilho:** Medo de responsabilidade pessoal — o síndico responde com o próprio nome.

## Perguntas de qualificação (Coleta de Dados)
- "O {{condominio}} possui CERCON vigente? Se sim, sabe a data de vencimento?" -> *[Variável: {{status_cercon}}]*
- "Os projetos de incêndio e pânico do prédio estão em formato digital (DWG/PDF) ou apenas em papel?" -> *[Variável: {{formato_projeto}}]*
- "O condomínio recebeu alguma exigência ou notificação do CBMGO recentemente?" -> *[Variável: {{exigencia_cbmgo}}]*

## Resposta principal (WhatsApp — 1ª mensagem)
"Olá {{nome_do_cliente}}, Georgio da Proton Engenharia. Você sabia que a partir de jan/2027 o CBMGO não aceita mais projetos de incêndio só em papel? A NT 01/2025 obriga a digitalização de todos os condomínios de Goiás. Em 2024 o sistema já ficou travado por sobrecarga — quem deixar para a última hora pode ficar sem atendimento. O CERCON do {{condominio}} está regularizado e com projetos digitalizados?"

## Detalhamento
O CERCON (Certificado de Conformidade) é o documento do CBMGO equivalente ao AVCB de São Paulo. A NT 01/2025 trouxe um novo requisito: além de renovar o CERCON, os projetos físicos (em papel) devem ser convertidos para formato digital (DWG/PDF) e reprotocolados no sistema e-CBMGO obrigatoriamente até 01/01/2027. Edificações que operam sem CERCON válido estão sujeitas a: multas do CBMGO, interdição, negativa de seguro, desvalorização de 30-50% dos imóveis e responsabilidade criminal do síndico (Lei Kiss, Art. 3º).

## Base Técnica (Norma e item)
- **Norma:** NT 01/2025 do CBMGO, item 8.5.1.1
- **Norma:** NT 41 do CBMGO (Edificações Existentes sem projeto aprovado — prazo de 1 ano)
- **Lei:** Lei nº 13.425/2017 — Lei Kiss (responsabilidade criminal por operar sem AVCB/CERCON)
- **Observação:** CERCON é exclusivo de Goiás. AVCB é de SP. CLCB é de MG e outros estados. Não confundir quando falar com público de outros estados.

## Objeções comuns e respostas
### Objeção: "Nosso CERCON ainda está dentro da validade."
**Resposta:** "Ótimo, {{nome_do_cliente}}! Mas precisamos verificar um ponto novo da NT 01/2025: mesmo com o CERCON vigente, os projetos físicos precisam ser digitalizados até jan/2027. Se o prédio tem projetos só em papel, já está em processo de irregularidade futura — e o prazo para digitalizar pode acabar com fila enorme, como aconteceu no último ciclo do sistema. Posso verificar com o senhor qual o status atual dos seus projetos?"

### Objeção: "Não sei nem se temos o projeto do prédio."
**Resposta (Reversão de Sandler combinada):** "Entendo, e isso é mais comum do que parece. Edificações mais antigas frequentemente têm projetos perdidos ou apenas em papel. Existe um procedimento específico na NT 41 do CBMGO para regularizar isso, com prazo de 1 ano — a Proton faz o levantamento completo, elabora o projeto e protocola. Podemos ao menos fazer uma verificação gratuita do status no sistema e-CBMGO do seu condomínio?"

## Call to action (Próximo Passo)
"Posso fazer uma verificação rápida do status do CERCON do {{condominio}} no sistema do CBMGO. Preciso do CNPJ ou endereço completo. Quanto antes verificarmos, mais tempo teremos para regularizar sem pressa e sem fila."

## Exemplos de mensagens
### Exemplo 1: Abordagem de urgência (WhatsApp)
"{{nome_do_cliente}}, projetos físicos de incêndio precisam ser digitalizados até jan/2027 — é lei (NT 01/2025 do CBMGO). Em 2024 o sistema travou com sobrecarga. A Proton atua em Goiânia há +10 anos com renovação de CERCON e digitalização de projetos. Quer que eu verifique o status do {{condominio}} agora?"

### Exemplo 2: Follow-up após o síndico dizer que vai verificar depois
"{{nome_do_cliente}}, para sua segurança: CERCON vencido pode resultar em negativa de seguro, dificuldade na venda de unidades e responsabilidade civil do síndico (Lei Kiss, 2017). Não precisa decidir agora — posso enviar uma checklist gratuita para o senhor verificar a situação internamente antes de qualquer compromisso?"

## O que evitar
- Dizer "seu condomínio vai ser interditado" sem saber a situação real.
- Oferecer um prazo de regularização sem conhecer o status atual do e-CBMGO.
- Confundir CERCON com AVCB (são equivalentes regionais, não iguais).

## Referências
- NT 01/2025 — CBMGO (Digitalização obrigatória itemn 8.5.1.1)
- NT 41 — CBMGO (Edificações Existentes)
- Lei nº 13.425/2017 — Lei Kiss
- www.protoncd.com.br/cercon-goias.html

## Notas Operacionais
- **Este arquivo é exclusivo para Goiás.** Não usar para SP, RJ, DF (onde o equivalente é AVCB/CLCB).
- Se o síndico mencionar que recebeu "protocolo em exigência" do CBMGO, elevar urgência: existe prazo para resposta formal.
- Abordagem de administradoras: oferecer verificação em massa de todos os condomínios da carteira.
