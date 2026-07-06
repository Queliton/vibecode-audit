---
name: vibecode-audit
description: >
  Suite completa de auditoria e blindagem de segurança para apps React/TypeScript/Node
  desenvolvidos em vibecoding. Use quando quiser auditar qualidade, segurança, performance
  ou arquitetura de um projeto, ou tornar um app gerado por IA seguro para produção.
  Acione para revisões de código, antes de deploys, ao identificar bugs ou vulnerabilidades,
  ao refatorar, ou quando um app desenvolvido com IA precisar de revisão criteriosa.
  Contém 16 módulos em fases (Qualidade → Segurança → Arquitetura), alinhados ao OWASP
  Top 10:2025, mais um checklist pré-deploy e um LOOP de rechecagem com notas que refaz
  módulos fracos até atingir média mínima 8/10. Use um módulo isolado ou a suite completa.
---

# VibecodeAudit — Suite de Auditoria e Segurança para Apps com IA

Suite de 16 módulos de revisão para projetos React/TypeScript/Node gerados em vibecoding,
alinhada ao **OWASP Top 10:2025**. Construída sobre um fato: 45–62% do código gerado por
IA contém vulnerabilidades, e a taxa piora a cada iteração de prompt. A IA otimiza para
"funcionar", não para "estar seguro" — esta skill fecha essa lacuna.

Ordem das fases: **Qualidade → Segurança → Arquitetura → Checklist → Loop de Rechecagem.**
Nunca pule para Arquitetura antes de resolver Segurança.

---

## Como usar esta skill

1. Escolha um módulo, uma fase, ou declare "AUDIT COMPLETO COM LOOP"
2. Cole o prompt do módulo no seu agent (Cursor, Windsurf, Claude Code, etc.)
3. **Capture o BASELINE** do módulo (o que já funciona) antes de mudar — ver `validacao-modular.md`
4. Aplique as correções, faça commit ao fim de cada fase
5. **REVALIDE o módulo** (portão de regressão): prove que os fluxos do baseline continuam
   passando. Regressão funcional = bloqueio, não importa a nota de segurança.
6. Ao terminar os módulos, **execute sempre o Loop de Rechecagem** (garante média ≥ 8)
7. Antes do deploy, rode o **Checklist Pré-Deploy** como portão final

Arquivos de referência (leia conforme a fase):
- `references/fase1-qualidade.md` — Módulos Q1 a Q7
- `references/fase2-seguranca.md` — Módulos S1 a S7 (OWASP 2025)
- `references/fase3-arquitetura.md` — Módulos A1, A2
- `references/checklist-pre-deploy.md` — Portão final antes de produção
- `references/validacao-modular.md` — Portão de regressão por módulo (OBRIGATÓRIO a cada alteração)
- `references/loop-rechecagem.md` — Loop de notas e rechecagem (OBRIGATÓRIO ao final)
- `references/fontes.md` — Fontes oficiais verificáveis (OWASP, CISA, estudos)

---

## Mapa de Módulos

| # | Código | Nome | Fase | OWASP 2025 |
|---|--------|------|------|------------|
| 1 | Q1 | Dead Code & Código Morto | Qualidade | — |
| 2 | Q2 | Duplicação & DRY | Qualidade | — |
| 3 | Q3 | Performance React | Qualidade | — |
| 4 | Q4 | Tratamento de Erros | Qualidade | A10 |
| 5 | Q5 | Separação de Responsabilidades | Qualidade | — |
| 6 | Q6 | TypeScript & Tipos | Qualidade | — |
| 7 | Q7 | React Hooks | Qualidade | — |
| 8 | S1 | Secrets & .gitignore | Segurança | A02, A04 |
| 9 | S2 | Exposição de API no Frontend | Segurança | A01, A02 |
| 10 | S3 | Vulnerabilidades Web | Segurança | A01, A04, A05, A02 |
| 11 | S4 | Proteção Avançada React/Node | Segurança | A02, A05, A07 |
| 12 | S5 | Supabase RLS & Database | Segurança | A01 |
| 13 | S6 | Software Supply Chain | Segurança | **A03 (novo)** |
| 14 | S7 | Riscos de Código Gerado por IA | Segurança | transversal |
| 15 | A1 | Logging, Alerting & Observabilidade | Arquitetura | A09 |
| 16 | A2 | Microservices (opcional) | Arquitetura | A06 |

---

## FASE 1 — QUALIDADE DE CÓDIGO

Leia `references/fase1-qualidade.md` para os prompts completos (Q1–Q7).
**Ordem:** Q1 → Q2 → Q6 → Q7 → Q3 → Q4 → Q5
Elimine código morto e duplicatas antes de otimizar. Corrija tipos antes de hooks.

## FASE 2 — SEGURANÇA (OWASP Top 10:2025)

Leia `references/fase2-seguranca.md` para os prompts completos (S1–S7).
**Ordem obrigatória:** S1 → S2 → S3 → S4 → S5 → S6 → S7

⚠️ NUNCA faça deploy sem executar todos os módulos desta fase.
S1 e S2 são pré-requisitos absolutos. S7 (riscos de IA) vai por último porque pega o
que os outros deixaram passar por serem específicos de vibecoding.

## FASE 3 — ARQUITETURA

Leia `references/fase3-arquitetura.md` (A1, A2). Execute só após Fases 1 e 2.

## PORTÃO FINAL — Checklist Pré-Deploy

Leia `references/checklist-pre-deploy.md`. Rode imediatamente antes de cada deploy.
Qualquer item 🔴 CRÍTICO em falha = DEPLOY BLOQUEADO.

---

## PORTÃO DE REGRESSÃO (obrigatório a cada alteração)

A rubrica de notas mede *postura de segurança*, não se a mudança **quebrou o que já
funcionava**. Uma correção pode tirar 10/10 em segurança e ainda derrubar login, save ou
o carregamento de um asset. Por isso, **toda alteração passa por validação modular**:

1. **BASELINE** — antes de mudar um módulo, registre e prove os fluxos felizes que ele já
   entrega (login, criar/salvar reenviando o objeto inteiro, listar, upload/download).
2. **ALTERAR** — aplique as correções (Q*/S*/A*). Mudança em arquivo global
   (`main.ts`/ValidationPipe, middleware, CSP, Nginx, `package.json`) marca **todos** os
   módulos dependentes como afetados.
3. **REVALIDAR** — rode os mesmos fluxos do baseline contra o **artefato em execução**
   (serviço reiniciado, frontend reconstruído). Qualquer fluxo que passava e agora falha é
   **REGRESSÃO = CRÍTICO**: conserte ou reverta antes de prosseguir.

Mudanças de alto risco que **exigem** revalidação (as que mais quebram apps): pipe de
validação global, novo middleware (CSRF/auth/CORS), CSP/origens, proxy reverso/assets,
env/URLs de API, bump major de dependência, auth/sessão, limite de tamanho do corpo da
requisição. Detalhes, receitas de smoke test e o override de nota em
`references/validacao-modular.md`.

> Segurança não vale nota se o módulo parou de funcionar. O loop **não encerra** enquanto
> houver qualquer REGRESSÃO aberta, mesmo com média ≥ 8,0.

---

## LOOP DE RECHECAGEM (obrigatório ao final)

Após executar os módulos, o agent NÃO encerra. Ele re-audita o próprio trabalho,
dá notas objetivas por módulo, e refaz os fracos até a média ≥ 8,0 ou 4 iterações.

**Regras:**
- Nota 0–10 por módulo, via rubrica objetiva por severidade (ver `loop-rechecagem.md`)
- Média final = soma das notas ÷ nº de módulos
- Aceite quando média ≥ 8,0
- A cada rodada, refaz SÓ os módulos com nota < 8, corrigindo o que derrubou a nota
- Máximo de 4 iterações — depois para automaticamente com as últimas melhorias aplicadas
- Trava de segurança: 1 CRÍTICO pendente em módulo de segurança limita a nota a ≤ 3

Leia `references/loop-rechecagem.md` para a rubrica, o scorecard e o prompt do loop.

---

## Prompt de AUDIT COMPLETO COM LOOP

```
Você é um engenheiro sênior conduzindo uma auditoria completa de segurança e qualidade
deste projeto gerado por IA, alinhada ao OWASP Top 10:2025. Trate todo o código como
NÃO CONFIÁVEL até prova de segurança.

ETAPA 1 — EXECUÇÃO. Para cada módulo na ordem abaixo:
  1. Analise o código real do projeto
  2. Liste os problemas com localização exata (arquivo:linha) e severidade
     (CRÍTICO/ALTO/MÉDIO/BAIXO)
  3. Forneça a correção concreta de cada problema
  4. BASELINE: antes de aplicar, registre e prove os fluxos felizes que o módulo já
     entrega (login, criar/salvar com objeto completo, listar, upload/download).
  5. Aplique as correções. Mudança em arquivo global (ValidationPipe, middleware, CSP,
     Nginx, package.json) marca TODOS os módulos dependentes como afetados.
  6. REVALIDE: rode os mesmos fluxos do baseline contra o artefato em execução
     (serviço reiniciado / frontend reconstruído). Se um fluxo que passava agora falha =
     REGRESSÃO: conserte ou reverta antes de prosseguir. Confirme ao terminar o módulo.

ORDEM:
[ ] Q1 Dead Code  [ ] Q2 Duplicação  [ ] Q6 TypeScript  [ ] Q7 Hooks
[ ] Q3 Performance  [ ] Q4 Erros  [ ] Q5 Separação
[ ] S1 Secrets  [ ] S2 Exposição de API  [ ] S3 OWASP Web  [ ] S4 Proteção React/Node
[ ] S5 Supabase RLS  [ ] S6 Supply Chain  [ ] S7 Riscos de IA
[ ] A1 Logging & Alerting

ETAPA 2 — LOOP DE RECHECAGEM (após executar todos os módulos):
  1. Re-audite cada módulo verificando o estado ATUAL do código (não confie no que
     você disse que fez — confira o código).
  2. Dê nota 0–10 por módulo pela rubrica de severidade:
     10=zero achados · 9=só 1-2 BAIXOS · 8=só BAIXOS ou 1 MÉDIO ·
     6-7=MÉDIOS pendentes · 4-5=ALTOS pendentes · 1-3=CRÍTICOS pendentes.
     TRAVA: em módulo de segurança, 1 CRÍTICO pendente limita a nota a no máx 3.
  3. TRAVA DE REGRESSÃO: se a revalidação mostrar um fluxo que passava no baseline e agora
     falha, o módulo recebe nota máx. 3 e é marcado REGRESSÃO — independe da segurança.
  4. Calcule a MÉDIA = soma ÷ nº de módulos. Emita o SCORECARD (tabela módulo|nota|
     regressão|achados + média + iteração atual de 4).
  5. DECISÃO:
     - média ≥ 8,0 E nenhuma REGRESSÃO aberta → declare CONCLUÍDO e pare.
     - houver REGRESSÃO aberta → refaça primeiro os módulos com regressão (prioridade
       máxima), mesmo que a média já seja ≥ 8,0; volte ao passo 1.
     - média < 8,0 e ainda há iterações → refaça SÓ os módulos com nota < 8, corrigindo
       o que derrubou a nota; volte ao passo 1.
     - 4 iterações atingidas → PARE com as últimas melhorias e liste explicitamente
       quais módulos ficaram abaixo de 8 ou com regressão e por quê (para decisão humana).

ETAPA 3 — Rode o Checklist Pré-Deploy como portão final.

Comece pelo Q1. Confirme ao terminar cada módulo antes de prosseguir.
```
