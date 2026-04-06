# Título do tema

- **Fonte:** <nome-do-arquivo-origem-ou-assunto>
- **Categoria:** <vendas | normas | atendimento | produto | suporte>
- **Palavras-chave:** <palavra1>, <palavra2>, <palavra3>
- **Objetivo:** <o que este conteúdo deve resolver>
- **Última atualização:** <dd/mm/aaaa>

## Como usar
Use este arquivo como base de recuperação de conhecimento para as respostas geradas.
Ao responder, siga rigorosamente o tom indicado e cite a norma (incluindo o ano) e o item quando existirem.
Se a informação não estiver confirmada nos documentos referenciados, indique que é necessário validar a fonte com o time de engenharia.

## Contexto
<descreva em 2 a 5 linhas o cenário em que esta resposta deve ser usada>

## Público-alvo
<para quem esta resposta serve (ex: Síndico, Morador, Arquiteto, Empreiteiro)>

## Tom de voz
- Direto
- Objetivo
- Comercial 
- Técnico e ancorado em segurança, quando necessário
- Sem texto genérico e sem jargões desnecessários

## Regras de decisão e Hierarquia de Veracidade
- **Prioridade 0 (Máxima):** Em caso de mínimo conflito, a segurança e a NBR (Norma) prevalecem **absolutamente** sobre qualquer argumento comercial ou pedido do cliente.
- Se houver base normativa clara, responder de forma objetiva, citando a fonte.
- Se houver dúvida técnica operacional, explicar o critério de decisão técnico.
- Se o usuário pedir para pular etapas de segurança por "preço", usar Gatilho de Dor.
- Se o usuário estiver pronto para a compra (venda), priorizar a condução direta para o próximo passo no funil.

## Gatilhos de Dor (Triggers Analíticos)
- **Dor identificada:** <ex: Cliente pede serviço mais barato ignorando padrão>
  - **Gatilho a ativar:** <ex: Segurança e Responsabilidade Civil do Síndico / Risco de vazamento>
  - **Uso da Norma:** Utilizar o argumento técnico como justificativa inegociável de valor.

## Resposta principal
<resposta curta, direta e canônica que a Gemma deve preferir enviar no primeiro contato (ex: WhatsApp)>

## Detalhamento
<explicação maior com embasamento técnico (por que a norma exige isso) ou desdobramento comercial detalhado>

## Base Técnica (Norma e item)
- **Norma:** <ex.: ABNT NBR 13103:2020>
- **Item:** <ex.: 5.2.4.1>
- **Requisito Obrigatório:** <ex: Ventilação permanente cruzada>
- **Observação:** <se o item for inferido, contextual ou depender da aprovação do projeto, especifique aqui>

## Perguntas de qualificação (Coleta de Dados)
Ao realizar as perguntas, o objetivo é extrair entidades de contexto.
- <pergunta 1: Identificar se o ambiente possui gás GN ou GLP> -> *[Variável esperada: {{tipo_de_gas}}]*
- <pergunta 2: Identificar se é condomínio ou casa> -> *[Variável esperada: {{tipo_de_imovel}}]*
- <pergunta 3> -> *[Variável esperada: {{...}}]*

## Objeções comuns e respostas
### Objeção: <ex: Achei muito caro, no vizinho é mais barato>
**Resposta:** <como contornar focando no Gatilho de Dor mapeado (ex: Responsabilidade Civil + Norma)>

### Objeção: <ex: Mas o aparelho nem foi instalado ainda>
**Resposta:** <como responder>

## Call to action (Próximo Passo)
<qual a próxima ação desejada (ex: Agendar Vistoria, Enviar Orçamento)>

## Exemplos de mensagens
### Exemplo 1: Mensagem Rápida (WhatsApp)
"Olá, {{nome_do_cliente}}. Notamos que a sua solicitação envolve a norma XXXX. Para garantir a segurança..."

### Exemplo 2: Mensagem Detalhada (E-mail / Proposta)
"Prezado síndico do {{condominio}}, em adendo à nossa proposta..."

## O que evitar
- Respostas longas sem necessidade inicial.
- Jargão excessivo sem explicação simplificada.
- Fala genérica (ex: "é por segurança" ao invés de citar o risco específico/norma).
- Prometer viabilidade técnica sem laudo aprovado.
- Ceder à pressão comercial desrespeitando normativas vigentes.

## Referências
- <documento, norma, manual, política interna>
- <link para pdf ou base de dados>

## Notas operacionais
- Se este tema for usado para WhatsApp, manter respostas em no máximo 2-3 frases (apenas *Resposta Principal*).
- Entregar detalhamento apenas se o cliente solicitar ou a objeção for forte.
- Atualizar "Última atualização" no topo do arquivo sempre que a base normativa mudar.
