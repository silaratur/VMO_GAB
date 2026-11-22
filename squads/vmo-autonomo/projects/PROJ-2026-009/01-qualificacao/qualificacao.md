ANÁLISE DE QUALIFICAÇÃO DE DEMANDA
ID: DEM-2026-009 | Data: 2026-11-22
Analista: Felipe Filtro (VMO Autônomo)

RESUMO:
Juliana Barcelos (RH) solicita uma implantação integrada única no sistema LG — módulo de requisição de pessoas, ATS com workflow e módulo de organograma — motivada pela perda de integrações de RH após a troca do sistema de folha de pagamento. A demanda tem a menor maturidade do histórico do squad: fonte única (ligação de 5,5 min, encerrada antecipadamente pela entrevistada), sem sponsor, orçamento, prazo ou aprovações de Diretoria/TI. O sizing do Rafael Requisito não consegue classificar o esforço com confiança (150-360h, atravessando o limiar de Projeto formal). Decisão: EM ESPERA — não por mérito insuficiente, mas por ausência de informação essencial em múltiplos critérios.

---

## Claims de Alto Risco Identificados

| Claim | Evidência disponível | Impacto na análise |
|-------|----------------------|---------------------|
| "É importante" (urgência) | PARCIAL — declarado, sem data nem consequência financeira quantificada | Critério 4 com teto de 4/10 aplicado (regra: urgência sem data real) |
| "Perdi TODAS as integrações" dos processos de RH com o sistema Metadados | PARCIAL — afirmação forte e absoluta ("todas"), não quantificada nem detalhada (quantas integrações, quais sistemas) | Critério 2 (Viabilidade) e Critério 7 (Esforço) tratados com cautela — "todas" pode estar superestimado (afirmação totalizante sem inventário) ou subestimado (se realmente for total, o esforço de reconstrução é maior do que uma leitura literal sugere). Ambas as leituras exigem verificação, não aceitação literal. |
| Fluxo automatizado "conforme o fornecedor tem nos apresentado" | NÃO — é uma apresentação comercial do fornecedor, não uma confirmação técnica de escopo ou esforço | Critério 2 (Viabilidade) rebaixado — não há validação técnica independente de que o fluxo apresentado pelo fornecedor cobre o que a entrevistada descreve |

---

## Critérios de Qualificação

1. Alinhamento Estratégico      4/10
   Evidência disponível: PARCIAL
   A demanda se conecta a uma iniciativa maior (troca do sistema principal de folha de pagamento), mas nenhum OKR, objetivo estratégico ou documento de planejamento foi citado. Confiança: BAIXA.
   Para revisar esta nota: confirmar se a migração de folha é uma iniciativa corporativa formal com objetivos documentados.

2. Viabilidade Técnica          4/10
   Evidência disponível: PARCIAL
   O sizing não conseguiu determinar se o fluxo do LG é majoritariamente configuração de produto (hipótese da entrevistada, não confirmada tecnicamente) ou exige desenvolvimento customizado para reconstruir as integrações perdidas. Claim de "fornecedor já apresentou o fluxo" não é evidência técnica de viabilidade. Confiança: BAIXA.
   Para revisar esta nota: levantamento técnico mínimo com TI/fornecedor sobre o real nível de customização necessário.

3. Retorno sobre Investimento   2/10
   Evidência disponível: NÃO
   Nenhum benefício foi quantificado (nem mesmo em horas), e nenhum orçamento foi sinalizado — diferente de demandas anteriores do squad, aqui não há nem um valor "a confirmar". Nota reflete ausência total de dado, não pessimismo sobre o valor do projeto.
   Para revisar esta nota: quantificar ao menos o custo de erro humano atual (ex: retrabalho em folha de pagamento por dados incorretos) e obter uma estimativa preliminar de orçamento.

4. Urgência                     3/10
   Evidência disponível: PARCIAL
   "É importante porque impacta folha de pagamento e quesitos legais" — declaração qualitativa, sem data-alvo nem consequência financeira ou legal quantificada. Teto de 4/10 não plenamente atingido por não haver nem uma data aproximada mencionada.

5. Maturidade da Demanda        2/10
   Evidência disponível: NÃO
   Levantamento baseado em uma única ligação de 5,5 minutos, encerrada voluntariamente pela entrevistada antes de cobrir o roteiro padrão (sponsor, orçamento, prazo, critérios de sucesso não discutidos). Nenhuma sessão de continuação foi agendada. Esta é a demanda menos madura do histórico do squad.

6. Disponibilidade de Recursos  1/10
   Evidência disponível: NÃO
   Nenhuma menção a orçamento (nem sinalizado informalmente), nenhuma confirmação de disponibilidade de equipe de TI ou do fornecedor LG. Nota mais baixa já registrada no squad para este critério.

7. Esforço Estimado             5/10
   Evidência disponível: PARCIAL
   Sizing.md (Rafael Requisito): 150h–360h, faixa que atravessa o limiar de 160h entre Melhoria Evolutiva complexa e Projeto formal. A variável decisiva (configuração-padrão vs. desenvolvimento customizado) não pode ser resolvida com os dados disponíveis. Confiança: BAIXA — nota reflete que existe uma estimativa fundamentada (não é "EM ESPERA" por ausência total), mas sua indeterminação é maior que em qualquer sizing anterior do squad.

8. Impacto Organizacional        5/10
   Evidência disponível: PARCIAL
   Afeta múltiplos papéis dentro de uma única área (RH): gestores (abertura de vaga), recrutadoras (ATS), e indiretamente folha de pagamento (dados incorretos impactam processamento). É impacto operacional real, mas concentrado em uma área, não multi-divisão como em demandas anteriores do squad.

9. Governança Necessária         5/10
   Evidência disponível: PARCIAL
   A reconstrução de integrações perdidas entre múltiplos sistemas (ASC/ASCII, ATS Empregari, LG, folha de pagamento) e o impacto declarado em folha/legal sugerem necessidade de acompanhamento formal — mas isso não foi confirmado com nenhum dado concreto de complexidade (nº de integrações, nº de sistemas). Correlacionado com a incerteza do critério 7.

10. Impacto Regulatório/Financeiro 4/10
    Evidência disponível: PARCIAL
    "Quesitos legais" e impacto em folha de pagamento foram citados, mas nunca especificados (quais leis, normas ou riscos). Regra do squad: integrações que tocam dados financeiros/folha merecem nota mínima de cautela de 4/10 pelo risco implícito, mesmo sem detalhamento.

---

PONTUAÇÃO: 35/100 (35%)

**CLASSIFICAÇÃO: INDETERMINADA — provisoriamente MELHORIA EVOLUTIVA COMPLEXA, a confirmar como PROJETO**
Nenhum dos critérios 7–10 atinge 7/10 (Esforço 5, Impacto Org. 5, Governança 5, Regulatório 4) — pela régua formal, isso não qualificaria como Projeto. Porém a faixa de esforço do sizing (150-360h) já ultrapassa 160h na maior parte do seu intervalo, o que é incompatível com uma classificação confiante de "melhoria simples". A classificação real só pode ser fechada após resolver a Lacuna #1 do sizing (fluxo LG: configuração vs. customização).

**DECISÃO: EM ESPERA**
Pontuação de 35% está abaixo de 50%, o que indicaria REPROVADO pela régua simples de pontuação. Mas a causa da pontuação baixa não é mérito insuficiente da demanda — é ausência de informação essencial em 5 dos 10 critérios (Alinhamento, ROI, Urgência, Maturidade, Recursos), que não puderam ser avaliados com confiança por falta de dado, não porque a avaliação revelou um problema real. Conforme o Princípio 6 do Felipe Filtro ("perguntas abertas bloqueiam o parecer"), a decisão correta é EM ESPERA, não REPROVADO — a demanda não foi julgada inviável, foi julgada **prematura para decisão**.

---

## Perguntas em Aberto (resposta necessária antes de resubmissão)

- **P-1:** Quem é o sponsor/aprovador formal desta implantação? Precisamos de nome, cargo e confirmação de autoridade (mínimo Diretor+) — responsável: Juliana Barcelos / PMO — prazo: antes de resubmeter.
- **P-2:** Qual o orçamento disponível ou expectativa de investimento? — responsável: Juliana Barcelos / Financeiro da área — prazo: antes de resubmeter.
- **P-3:** Existe uma data-alvo real para a implantação, vinculada a algum evento (ex: prazo contratual com o fornecedor LG, data-limite de descontinuação do Metadados)? — responsável: Juliana Barcelos — prazo: antes de resubmeter.
- **P-4:** O fluxo requisição→ATS→contratação no LG é configuração padrão do fornecedor ou exige desenvolvimento customizado para reconstruir as integrações perdidas do Metadados? — responsável: equipe técnica TI / fornecedor LG — prazo: antes de resubmeter.
- **P-5:** Quais são especificamente os "quesitos legais" impactados pela qualidade dos dados de abertura de vaga? — responsável: Juliana Barcelos / Jurídico ou área de Compliance — prazo: antes de resubmeter.

## Condições Bloqueantes (para quando a demanda for resubmetida)
- **CB-1:** Sponsor formal identificado com evidência documental (Regra GP 2026-05-24).
- **CB-2:** Aprovação de Diretoria da área solicitante e de Gerente de TI (Regra GP 2026-05-24).
- **CB-3:** Orçamento sinalizado ou aprovado.
- **CB-4:** Esclarecimento técnico sobre configuração vs. customização (resolve a ambiguidade do sizing).

## Próximos Passos
| Ação | Responsável | Prazo |
|------|-------------|-------|
| Agendar sessão de continuação com Juliana Barcelos para cobrir P-1 a P-3 e P-5 | PMO (Marcelo Silveira) | Curto prazo |
| Levantamento técnico preliminar com TI/fornecedor LG sobre P-4 | Equipe técnica TI | Curto prazo |
| Resubmeter a demanda para nova qualificação após resposta às 5 perguntas | PMO | Após as 2 ações acima |
