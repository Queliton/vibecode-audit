# VibecodeAudit 🛡️

Suite de auditoria e blindagem de segurança para apps **React/TypeScript/Node**
desenvolvidos em **vibecoding**, alinhada ao **OWASP Top 10:2025**.

Construída sobre um fato incômodo: 45–62% do código gerado por IA contém
vulnerabilidades, e a taxa piora a cada iteração de prompt. A IA otimiza para
*funcionar*, não para *estar seguro*. Esta skill fecha essa lacuna.

São **16 módulos** organizados em fases, um **checklist pré-deploy** e um **loop de
rechecagem com notas** que refaz módulos fracos até atingir média mínima de 8/10.

---

## 📦 O que tem aqui

```
vibecode-audit/
├── SKILL.md                          # Orquestrador principal + prompt de audit completo
└── references/
    ├── fase1-qualidade.md            # Q1–Q7: dead code, DRY, perf, erros, tipos, hooks
    ├── fase2-seguranca.md            # S1–S7: secrets, API, OWASP 2025, RLS, supply chain, IA
    ├── fase3-arquitetura.md          # A1–A2: observabilidade, microservices
    ├── checklist-pre-deploy.md       # Portão final antes de produção
    ├── validacao-modular.md          # Portão de regressão: valida que a mudança não quebra o módulo
    ├── loop-rechecagem.md            # Loop de notas (rubrica + scorecard + trava de regressão)
    └── fontes.md                     # Fontes oficiais (OWASP, CISA, estudos)

vibecode-audit.skill                  # Skill empacotada, pronta para instalar
```

---

## 🚀 Instalação

A skill vem empacotada no arquivo `vibecode-audit.skill`. Instale conforme sua ferramenta:

- **Claude Code / Cowork:** Settings → Skills → instalar a partir do arquivo `.skill`
- **Manual:** descompacte a pasta `vibecode-audit/` no diretório de skills da sua ferramenta

Os prompts dentro de `references/` também funcionam soltos — você pode copiar qualquer
módulo direto para Cursor, Windsurf ou outro agent, sem instalar a skill.

---

## 🆕 Uso em PROJETOS NOVOS (do zero)

Em projeto novo, segurança é mais barata: você previne em vez de remediar.

1. **Antes de gerar features**, cole no seu agent as REGRAS dos módulos de segurança
   como guardrails permanentes (em `CLAUDE.md`, `.cursorrules` ou system prompt):
   - S1 (sem secrets hardcoded), S5 (RLS desde a primeira tabela),
     S6 (lockfile + npm ci), S7 (tratar código IA como não confiável).

2. **A cada feature gerada**, rode os módulos de segurança relevantes àquele trecho
   (não o projeto todo — só o que mudou). Ex: criou uma rota nova → rode S2 e S3.

3. **Antes do primeiro deploy**, rode a **suite completa com loop** (ver abaixo) e o
   **Checklist Pré-Deploy**.

> Regra de ouro para projeto novo: nunca deixe uma tabela Supabase sem RLS e nunca
> commite sem rodar S1. Foi exatamente isso que vazou 1.5M de tokens no caso Moltbook.

---

## 🔧 Uso em PROJETOS EXISTENTES (já em andamento)

Aqui o foco é encontrar o que já está quebrado. Não tente arrumar tudo de uma vez.

1. **Comece pela Fase 2 (Segurança), não pela Fase 1.** Em código existente, uma
   credencial exposta é mais urgente que código duplicado. Rode S1 → S2 primeiro.

2. **Rode os módulos em ordem**, aplicando correções e commitando ao fim de cada fase:
   ```
   Fase 2 (S1→S7)  →  Fase 1 (Q1→Q5)  →  Fase 3 (A1)
   ```
   (Sim, segurança antes de qualidade em projeto legado — inverte a ordem padrão.)

3. **Valide cada módulo alterado** (baseline antes, revalidação depois) e, ao terminar,
   rode o **Loop de Rechecagem** para garantir que as correções ficaram boas (média ≥ 8)
   **e não quebraram nada** (sem regressões).

4. **Rode o Checklist Pré-Deploy** antes de subir qualquer correção para produção.

> Em projeto grande, audite por módulo/diretório em vez do repositório inteiro de uma
> vez — o agent perde precisão analisando codebase gigante de uma só vez.

---

## 🔁 Como funciona o LOOP DE RECHECAGEM

O diferencial da skill. Depois de executar os módulos, o agent **não encerra**: ele
re-audita o próprio trabalho, dá notas e refaz o que ficou fraco.

**Regras:**
1. Cada módulo recebe nota **0 a 10** por uma rubrica objetiva de severidade
2. **Média final** = soma das notas ÷ número de módulos
3. **Aceite** quando a média ≥ **8,0**
4. A cada rodada, refaz **só os módulos com nota < 8**, corrigindo o que derrubou a nota
5. **Máximo de 4 iterações** — depois para automaticamente com as últimas melhorias
6. **Trava de segurança:** 1 achado CRÍTICO pendente em módulo de segurança limita a
   nota daquele módulo a no máximo 3 (segurança não admite média)
7. **Trava de regressão:** se a validação modular mostrar que um fluxo que funcionava
   parou de funcionar após a correção, o módulo é limitado a no máximo 3 e o loop **não
   encerra** enquanto houver regressão aberta — mesmo com média ≥ 8 (ver abaixo)

**Rubrica de notas:**

| Nota | Critério |
|------|----------|
| 10 | Zero achados |
| 9 | Só 1–2 achados baixos (cosméticos) |
| 8 | Só baixos, ou no máximo 1 médio |
| 6–7 | 1+ médios pendentes |
| 4–5 | 1+ altos pendentes |
| 1–3 | 1+ críticos pendentes · **ou regressão funcional aberta** |

O agent emite um **scorecard** a cada iteração (tabela módulo | nota | regressão | achados
+ média). Veja o prompt pronto do loop em `references/loop-rechecagem.md`.

---

## 🛡️ Portão de Regressão — não quebrar o que já funciona

A rubrica acima mede **postura de segurança**, não se a mudança **quebrou** a aplicação.
Hardening pode tirar 10/10 em segurança e ainda derrubar login, salvamento ou o
carregamento de um asset (já aconteceu: `forbidNonWhitelisted: true`, middleware CSRF
global, `connect-src 'self'` com API em outra origem, `internal` em `/uploads/`).

Por isso, **toda alteração passa por validação modular** antes de ser aceita:

1. **BASELINE** — antes de mudar, prove os fluxos felizes que o módulo já entrega
   (login, criar/salvar reenviando o objeto inteiro, listar, upload/download).
2. **ALTERAR** — aplique as correções. Mudança em arquivo global (ValidationPipe,
   middleware, CSP, Nginx, `package.json`) marca **todos** os módulos dependentes.
3. **REVALIDAR** — rode os mesmos fluxos contra o **artefato em execução** (serviço
   reiniciado, frontend reconstruído). Fluxo que passava e agora falha = **regressão**:
   conserte ou **reverta** antes de prosseguir.

> Segurança não vale nota se o módulo parou de funcionar. Detalhes, checklist de mudanças
> de alto risco e receitas de smoke test em
> [`references/validacao-modular.md`](vibecode-audit/references/validacao-modular.md).

---

## ▶️ Comando rápido — auditoria completa com loop

Cole no seu agent (o prompt completo está em `SKILL.md`):

```
Conduza uma auditoria completa de segurança e qualidade deste projeto alinhada ao
OWASP Top 10:2025. Trate todo o código como não confiável até prova de segurança.
ETAPA 1: execute os módulos Q1–Q7, S1–S7, A1 na ordem. Para cada módulo: capture o
BASELINE (fluxos que já funcionam), aplique as correções e REVALIDE (os fluxos do
baseline continuam passando). Regressão funcional bloqueia — conserte ou reverta.
ETAPA 2: entre no Loop de Rechecagem — dê nota 0–10 por módulo (rubrica de severidade +
trava de regressão), calcule a média, refaça os módulos < 8 e os com regressão, repita
até média ≥ 8 sem regressões ou 4 iterações.
ETAPA 3: rode o Checklist Pré-Deploy como portão final.
```

---

## 🗺️ Os 16 módulos

**Fase 1 — Qualidade:** Q1 Dead Code · Q2 Duplicação/DRY · Q3 Performance · Q4 Erros ·
Q5 Separação de responsabilidades · Q6 TypeScript · Q7 Hooks

**Fase 2 — Segurança (OWASP 2025):** S1 Secrets · S2 Exposição de API · S3 OWASP Web ·
S4 Proteção React/Node · S5 Supabase RLS · S6 Supply Chain · S7 Riscos de código IA

**Fase 3 — Arquitetura:** A1 Logging & Alerting · A2 Microservices (opcional)

---

## 📚 Fontes

Recomendações baseadas no OWASP Top 10:2025 (oficial), alertas da CISA sobre supply
chain npm, estudos de segurança de código gerado por IA (Veracode, CSA, Georgia Tech)
e a LGPD (Lei 13.709/2018) para os pontos de minimização de dados pessoais.
Links verificáveis em [`references/fontes.md`](vibecode-audit/references/fontes.md).

---

## 📄 Licença

Defina a licença do seu jeito (MIT é comum para skills). Substitua este parágrafo.
