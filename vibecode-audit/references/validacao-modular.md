# Validação Modular Pós-Alteração (Portão de Regressão)

Este é o mecanismo que impede a skill de **quebrar o que já funcionava**. A rubrica de
notas mede *postura de segurança/qualidade* — ela não percebe quando uma correção
"perfeita" derruba o login, o salvamento ou o carregamento de um asset. Uma mudança pode
tirar **10/10 em segurança e ainda assim quebrar a aplicação**.

Por isso, toda alteração feita pela skill passa por um **portão de regressão por módulo**:
antes de aceitar a mudança, prova-se que os fluxos que funcionavam **continuam funcionando**.

> Regra de ouro: **segurança não vale nota se o módulo parou de funcionar.**
> Regressão funcional é tratada como achado **CRÍTICO** — trava a nota e bloqueia o loop,
> exatamente como uma credencial exposta.

---

## Por que isso é necessário (casos reais)

Mudanças de hardening que aumentam a nota mas quebram o app em produção:

| Mudança de segurança | O que melhora | O que quebrou |
|----------------------|---------------|---------------|
| `ValidationPipe forbidNonWhitelisted: true` | rejeita campos não declarados | todo form que reenvia o objeto inteiro (id, createdAt…) passa a receber **400** |
| Novo middleware CSRF global | proteção double-submit | todo POST/PUT/PATCH passa a receber **invalid csrf token** se o front não envia o token |
| `connect-src 'self'` no CSP + API em host/porta diferente | restringe origens | navegador bloqueia toda chamada de API (**mixed content** / cross-origin) |
| `location /uploads/ { internal; }` no Nginx | bloqueia acesso direto | logos/assets públicos param de carregar |
| Bump major de dependência (ex.: `serve-static`, `multer`, `path-to-regexp`) | corrige CVE | quebra de API interna / `TypeError` em runtime |
| Troca de `NEXT_PUBLIC_API_URL` p/ HTTPS sem rebuild | tira mixed content | bundle antigo continua apontando p/ URL velha |
| Limite de tamanho do corpo da requisição muito baixo (ex.: `express.json({ limit: '10kb' })`) | bloqueia payload massivo | upload legítimo em base64 / CSV bulk / formulário grande passa a receber **413** |

Todas passariam despercebidas por uma rubrica que só olha severidade de vulnerabilidade.
O portão de regressão existe para pegá-las **no módulo, na hora**, e não em produção.

---

## Conceito: "módulo afetado" e "contrato funcional"

- **Módulo afetado** = qualquer módulo funcional cujos arquivos, dependências, configuração
  (env, proxy reverso, pipe global, middleware) foram tocados pela skill — direta ou
  indiretamente. Mudança em arquivo *global* (ex.: `main.ts`, `ValidationPipe`, Nginx, CSP,
  `package.json`) marca **TODOS** os módulos que dependem dele como afetados.
- **Contrato funcional** = os fluxos felizes (happy paths) que o módulo já entregava antes
  da alteração: login, criar/editar/salvar, listar, upload/download, navegação.

O portão valida o contrato funcional de cada módulo afetado **antes e depois** da mudança.

---

## O ciclo: BASELINE → ALTERAR → REVALIDAR

Para cada módulo (ou lote de módulos) antes de aplicar correções:

### 1. BASELINE (captura o que funciona)
Antes de mudar qualquer coisa, identifique e registre os fluxos críticos do módulo e
prove que passam **agora**. Ex.: para um módulo de CRUD, autentique e rode
`POST/GET/PUT/DELETE` do recurso; guarde status e formato de resposta.

```
[BASELINE] modulo=<nome>
  fluxo: POST /api/v1/<rec>            -> 201 {success:true}
  fluxo: GET  /api/v1/<rec>            -> 200 lista
  fluxo: PUT  /api/v1/<rec>/:id (full) -> 200   # reenvia objeto inteiro, como o front faz
  fluxo: login happy-path              -> 200 token
```

Se um fluxo **já falha no baseline**, anote: ele não conta como regressão (não estava
funcionando), mas vale reportar.

### 2. ALTERAR (aplica as correções do módulo de auditoria)
Aplique as correções normalmente (Q*/S*/A*).

### 3. REVALIDAR (prova que o contrato continua de pé)
Rode **exatamente os mesmos** fluxos do baseline.

```
[REVALIDA] modulo=<nome>
  fluxo: POST /api/v1/<rec>            -> 201 ✅ (era 201)
  fluxo: PUT  /api/v1/<rec>/:id (full) -> 400 ❌ REGRESSÃO (era 200)  <-- BLOQUEIA
```

- **Todos os fluxos do baseline continuam passando** → módulo aprovado no portão.
- **Qualquer fluxo que passava agora falha** → **REGRESSÃO = CRÍTICO**. Conserte antes de
  prosseguir. Se a correção de segurança e o contrato funcional forem inconciliáveis,
  **reverta a alteração** e registre como "requer decisão humana" — nunca entregue quebrado.

> Importante: rode a revalidação contra o **artefato real em execução** (serviço
> reiniciado, frontend reconstruído). Mudança em `.env`/URL/CSP só vale após rebuild +
> restart. Validar o código-fonte não prova que o bundle/servidor no ar mudou.

---

## Checklist de Mudanças de Alto Risco (gatilhos de revalidação obrigatória)

Se a skill aplicou qualquer um destes, a revalidação do(s) módulo(s) afetado(s) é
**obrigatória** — são as classes de mudança que mais quebram apps:

- [ ] **Pipe de validação global** (`whitelist`, `forbidNonWhitelisted`, `transform`):
      teste salvar reenviando o objeto **completo** (com id/createdAt/campos extras), que é
      como os formulários costumam enviar. Esperado: extras **removidos**, não **rejeitados**.
- [ ] **Novo middleware** (CSRF, auth, rate-limit, helmet, CORS): teste um POST/PUT
      autenticado de cada módulo afetado. CSRF/cookie em SPA com JWT Bearer normalmente
      **não** se aplica — verifique se o front realmente envia o token antes de exigir.
- [ ] **CSP / CORS / origens** (`connect-src`, `ALLOWED_ORIGINS`): teste uma chamada de API
      real **do navegador** na origem de produção (http**s**, domínio público), não só `curl`
      no localhost. Cuidado com mixed content e host/porta divergentes.
- [ ] **Proxy reverso / assets** (`internal`, `alias`, `location`): teste o carregamento
      direto dos assets públicos que o app referencia (logo, imagens, uploads públicos).
- [ ] **Variáveis de ambiente / URLs de API**: após mudar, **rebuild + restart** e confirme
      que o artefato em execução usa o novo valor (grep no bundle / health-check).
- [ ] **Bump major de dependência**: suba o serviço e exercite o caminho que usa a lib
      (upload, e-mail, parsing, rotas). Major bump pode quebrar API interna em runtime.
- [ ] **Auth / sessão / hashing**: teste login fim-a-fim e uma rota protegida após a mudança.
- [ ] **Limite de tamanho do corpo da requisição** (body-parser/`express.json` limit):
      teste o maior payload **legítimo** que o app já aceita hoje (upload em base64, CSV
      bulk, formulário grande) — não só o ataque que você quer bloquear.

---

## Integração com a rubrica de notas (override de regressão)

Some este override à pontuação do Loop de Rechecagem (`loop-rechecagem.md`):

> **Trava de Regressão (override):** se a revalidação de um módulo mostrar que um fluxo
> que passava no BASELINE agora falha, esse módulo recebe **nota máxima 3** e é marcado
> como **REGRESSÃO**, independentemente da postura de segurança. O loop **não pode ser
> declarado CONCLUÍDO** enquanto existir qualquer REGRESSÃO aberta — nem que a média ≥ 8,0.

Isso coloca regressão funcional no mesmo patamar de um CRÍTICO de segurança: a média não
"compensa" um módulo que parou de funcionar.

### Linha no scorecard
Acrescente uma coluna de regressão ao scorecard:

```
║  Módulo            │ Nota │ Regressão │ Achados pendentes      ║
║  ──────────────────┼──────┼───────────┼───────────────────────║
║  Settings/Branding │ 3.0  │ SIM ❌    │ PUT full -> 400        ║
║  ROPA              │ 9.0  │ não       │ 1 baixo                ║
```

Regra de decisão atualizada do loop:
```
se media >= 8.0 E nenhuma_regressao_aberta:
    encerrar("CONCLUÍDO")
senão se ha_regressao_aberta:
    refazer_modulos_com_regressao()   # prioridade máxima, antes de qualquer outro <8
```

---

## Receita prática de smoke test por tipo de módulo

Adapte ao stack do projeto. O objetivo é o **happy path**, barato e repetível.

- **Auth:** login com credencial válida → 200 + token; rota protegida com o token → 200;
  login inválido → 401 (e não 500).
- **CRUD (REST):** create → 201/200; list → 200; update reenviando **objeto inteiro** →
  200; delete → 200. Limpe os registros de teste ao final.
- **Upload/assets:** upload → 200 + caminho; GET do asset pela URL pública → 200 +
  content-type correto.
- **Config/Settings:** salvar o formulário completo (todos os campos que a tela envia) → 200.
- **Frontend:** a página carrega (200), o bundle aponta para a URL/þenv corretos, e uma
  ação real (salvar/login) completa sem erro de console/rede.

> Sempre **limpe** dados de teste criados durante a validação (DELETE dos registros de
> smoke), e **nunca** rode os testes destrutivos contra dados reais sem isolá-los.

---

## Resumo do fluxo com o portão

```
para cada modulo no escopo:
    baseline = smoke_test(modulo)         # antes de mudar — registra o que funciona
    aplicar_correcoes(modulo)             # Q*/S*/A*
    rebuild_e_restart_se_necessario()
    depois = smoke_test(modulo)           # mesmos fluxos do baseline
    regressoes = [f para f em baseline if f.passou and depois[f].falhou]
    se regressoes:
        marcar_regressao(modulo, regressoes)   # nota <= 3, bloqueia loop
        corrigir_ou_reverter(modulo)
    senao:
        aprovar_no_portao(modulo)
```
