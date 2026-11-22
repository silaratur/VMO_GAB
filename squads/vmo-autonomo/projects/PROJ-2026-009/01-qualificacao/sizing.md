# Sizing Inicial de Escopo
Projeto: PROJ-2026-009
Data: 2026-11-22
Analista: Rafael Requisito
Fase: Pré-qualificação (subsidia critério 7 do Felipe Filtro)

⚠️ **Nota de confiança geral**: esta demanda tem o menor volume de informação do histórico do squad — fonte única, ligação de 5,5 minutos, sem detalhamento técnico de nenhum dos 3 componentes. Todas as estimativas abaixo têm confiança BAIXA e faixas amplas por honestidade metodológica, não por falta de rigor. Qualquer estimativa pontual aqui seria fabricação de precisão inexistente.

## Escopo Preliminar Identificado

| # | Componente | Tipo | Clareza do Escopo |
|---|-----------|------|---------------------|
| 1 | Módulo de requisição de pessoas (expansão/implantação no sistema LG) | Configuração/Desenvolvimento | Incerto — mencionado apenas pelo nome, sem detalhe de campos, regras ou fluxo de aprovação |
| 2 | ATS com workflow (integração com o sistema LG) | Integração/Configuração | Incerto — "conforme o fornecedor tem nos apresentado" sugere fluxo já definido pelo fornecedor, mas nenhum detalhe técnico foi levantado nesta ligação |
| 3 | Módulo de organograma no sistema LG | Configuração | Incerto — mencionado como "necessário" com a chegada do LG, sem estrutura organizacional, nº de níveis/áreas ou regras descritas |
| 4 | Eliminação da transferência manual entre ATS (Empregari) e LG | Integração customizada | Incerto — hoje é feita via planilha/manual; não há detalhe de formato de dados, frequência ou protocolo de integração alvo |
| 5 | Reconstrução das integrações de RH perdidas com a saída do sistema legado "Metadados" | Integração | **Mais incerto de todos** — a entrevistada diz que "perdeu TODAS as integrações" dos processos de RH com o sistema legado, mas não especifica quais processos, quantos sistemas ou qual a superfície real de reconstrução necessária |

**Precedente técnico**: a entrevistada menciona que o fluxo automatizado é "conforme o fornecedor tem nos apresentado" — isso sugere que o sistema LG já tem um fluxo padrão de produto para requisição→ATS→contratação, o que normalmente reduziria esforço de desenvolvimento customizado em favor de configuração-padrão. **Mas isso não foi confirmado tecnicamente nesta ligação** — é uma inferência da fala da entrevistada, não uma confirmação da equipe técnica. Tratar como premissa não validada, não como fator de confiança alta.

## Estimativa de Esforço por Fase

| Fase | Atividades principais | Esforço estimado | Confiança |
|------|----------------------|-------------------|-----------|
| Levantamento de requisitos | Detalhar os 3 módulos (requisição, ATS/workflow, organograma), mapear integrações perdidas do Metadados, levantar fluxo real de aprovação de vaga, estrutura organizacional para o organograma, requisitos legais/folha mencionados mas não especificados | 30–60h | BAIXA — faixa ampla porque nenhum dos 3 componentes tem escopo mínimo detalhado ainda |
| Desenvolvimento/Configuração | Configuração dos 3 módulos no LG (se for majoritariamente configuração-padrão do fornecedor) **ou** desenvolvimento customizado de integrações (se exigir trabalho sob medida) — as duas hipóteses têm esforços muito diferentes | 80–220h | BAIXA — faixa muito ampla; depende inteiramente de quanto do fluxo é produto pronto do fornecedor LG vs. customização necessária para reconectar com ATS Empregari e substituir as integrações do Metadados |
| Testes e homologação | Testes end-to-end do fluxo requisição → ATS → contratação → organograma, incluindo validação de dados que hoje impactam folha de pagamento | 24–48h | BAIXA — sem clareza de volume de vagas/mês ou complexidade de regras de aprovação |
| Go-live e suporte inicial | Treinamento de gestores (responsáveis pela abertura de vaga) e recrutadoras, cutover do processo manual em planilha | 16–32h | BAIXA — número de gestores/recrutadoras não informado |
| **TOTAL** | | **150h–360h** | **BAIXA** |

## Classificação de Esforço
- [ ] < 80h → Melhoria Corretiva/Evolutiva simples
- [X] 80–160h → Melhoria Evolutiva complexa (**piso da faixa**, 150h, cai aqui)
- [X] > 160h → Projeto formal (**maior parte da faixa**, 160-360h, cai aqui)

A faixa estimada (150h–360h) **atravessa o limiar de 160h** — diferente dos projetos anteriores do squad, aqui não é possível declarar uma classificação de esforço única com confiança. O piso (150h) sugeriria Melhoria Evolutiva complexa; o teto (360h) sugeriria Projeto formal. **Esta ambiguidade em si é um dado relevante para Felipe Filtro**: a classificação final (critério 7) depende diretamente de qual das duas hipóteses de desenvolvimento/configuração se confirmar — e isso não pode ser resolvido sem levantamento técnico adicional.

## Fatores de Risco que Afetam o Esforço

| Fator | Impacto se confirmado | Probabilidade |
|-------|----------------------|----------------|
| Fluxo do LG for majoritariamente configuração-padrão de produto (hipótese otimista da entrevistada) | Esforço tende ao piso da faixa (~150-200h) | MÉDIA — depende de confirmação do fornecedor, não validada nesta ligação |
| Reconstrução das integrações perdidas do Metadados exigir desenvolvimento customizado extenso (a entrevistada diz "perdi TODAS as integrações") | Esforço tende ao teto da faixa ou a ultrapassá-lo (+40-80h) | MÉDIA-ALTA — "todas as integrações" é uma afirmação forte, não quantificada |
| Estrutura organizacional (para o módulo de organograma) ser complexa (múltiplas divisões/níveis) | +20-40h | Desconhecida — nenhuma informação sobre a estrutura real |
| Volume de vagas/mês ser alto, exigindo workflow de aprovação mais sofisticado | +15-30h | Desconhecida |
| "Quesitos legais" mencionados (impacto em folha de pagamento) revelarem requisitos de compliance não triviais | +10-25h | Desconhecida — item citado mas nunca detalhado |

## Lacunas de Escopo (para ERF futura)

| # | Lacuna | Por que afeta o esforço |
|---|--------|--------------------------|
| 1 | O fluxo requisição→ATS→contratação do LG é produto pronto (configuração) ou exige desenvolvimento customizado para integrar com ATS Empregari? | Determina se o esforço fica próximo do piso (~150h) ou do teto (~360h) da faixa — é a variável mais decisiva |
| 2 | Quais e quantas integrações de RH foram efetivamente perdidas com a saída do Metadados? | "Todas as integrações" sem quantificação impede estimar o esforço real de reconstrução |
| 3 | Qual a estrutura organizacional a representar no módulo de organograma (nº de níveis, divisões, cargos)? | Organogramas simples vs. complexos têm esforço de configuração muito diferente |
| 4 | Qual o volume médio de vagas/mês e a complexidade das regras de aprovação do workflow? | Afeta o esforço de configuração do ATS/workflow e o escopo dos testes |
| 5 | Quais são os "quesitos legais" especificamente impactados pela qualidade dos dados de abertura de vaga? | Pode introduzir requisitos de compliance/auditoria não dimensionados nesta sizing |

## Nota para Felipe Filtro

Classificação de esforço: **indeterminada entre Melhoria Evolutiva complexa e Projeto formal** — a faixa (150h–360h) atravessa o limiar de 160h, e a variável decisiva (fluxo do LG como produto pronto vs. desenvolvimento customizado) não pode ser resolvida com os dados desta ligação. Diferente de todos os projetos anteriores do squad, aqui o sizing não consegue oferecer uma classificação de confiança — recomendo tratar o critério 7 como **EM ESPERA** até um levantamento técnico mínimo (mesmo que informal, com a equipe de TI ou o fornecedor LG) que esclareça ao menos a Lacuna #1 acima. Isso é coerente com a Regra Metodológica do Felipe Filtro já validada no squad: "Sem sizing confiável, critério 7 = EM ESPERA" — aqui o sizing existe, mas sua confiança é tão baixa que o efeito prático é equivalente.
