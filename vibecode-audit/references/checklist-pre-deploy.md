# Checklist Pré-Deploy de Produção — Portão Final

Use este checklist como o ÚLTIMO portão antes de qualquer deploy em produção.
Não é um módulo de auditoria profunda — é a verificação rápida de "não esqueci o
essencial". Se qualquer item CRÍTICO falhar, NÃO faça deploy.

Os itens estão marcados por severidade: 🔴 CRÍTICO (bloqueia deploy) ·
🟡 ALTO (corrija antes de usuários reais) · 🟢 RECOMENDADO.

```
SEGREDOS E CREDENCIAIS
[ ] 🔴 Nenhuma credencial/API key hardcoded no código
[ ] 🔴 .env e variantes estão no .gitignore
[ ] 🔴 Nenhuma variável secreta com prefixo VITE_ / NEXT_PUBLIC_
[ ] 🔴 service_role_key (Supabase) NÃO está no frontend
[ ] 🟡 .env.example existe e está atualizado
[ ] 🟡 Credenciais que já foram commitadas no histórico foram rotacionadas

CONTROLE DE ACESSO (OWASP A01 — #1)
[ ] 🔴 Todo endpoint que lê/modifica dados valida autenticação no servidor
[ ] 🔴 Usuário só acessa os próprios dados (sem BOLA / troca de ID)
[ ] 🔴 Rotas de admin exigem role de admin
[ ] 🟡 Validação de permissão existe no backend (não só no frontend)
[ ] 🟡 Nenhum endpoint órfão ativo (features removidas da UI)

BANCO DE DADOS
[ ] 🔴 RLS ativado em todas as tabelas (se Supabase)
[ ] 🔴 Nenhuma policy "allow all" / true para anônimos
[ ] 🔴 Queries parametrizadas/ORM (sem concatenação de string em SQL)

INJECTION E RENDERIZAÇÃO (OWASP A05)
[ ] 🔴 Input do usuário sanitizado antes de renderizar (XSS)
[ ] 🔴 dangerouslySetInnerHTML usa DOMPurify (se usado)
[ ] 🔴 Limite de tamanho do corpo da requisição configurado no servidor (anti payload
    massivo / esgotamento de recursos)
[ ] 🟡 Sem eval() / Function() / pickle com dados não confiáveis
[ ] 🟡 Validação de input no frontend E no backend (Zod/Joi)
[ ] 🟡 Todo campo tem limite máximo de tamanho validado no backend (não só maxlength HTML)

DADOS PESSOAIS (LGPD — minimização)
[ ] 🟡 Formulário coleta só os campos com finalidade declarada (sem excesso de PII)
[ ] 🟢 Campos de PII (CPF, e-mail, MAC address) validam formato antes de persistir

CONFIGURAÇÃO E HEADERS (OWASP A02 — #2)
[ ] 🔴 HTTPS forçado em produção
[ ] 🟡 Headers de segurança: CSP, X-Frame-Options, X-Content-Type-Options, HSTS
[ ] 🟡 CSP sem 'unsafe-inline' / 'unsafe-eval'
[ ] 🟡 CORS não está como Access-Control-Allow-Origin: *
[ ] 🟡 Debug/verbose errors desligados em produção
[ ] 🟡 Mensagens de erro ao cliente não vazam stack trace

AUTENTICAÇÃO (OWASP A07)
[ ] 🔴 Senhas com hash forte (bcrypt/argon2, nunca MD5/SHA1)
[ ] 🟡 Rate limiting em login/register/password-reset
[ ] 🟡 Rate limit global por IP configurado (anti-DoS, não só nas rotas de auth)
[ ] 🟡 Tokens/sessões expiram
[ ] 🟡 Token de sessão em Cookie HttpOnly + Secure + SameSite (não em LocalStorage/SessionStorage)
[ ] 🟢 MFA disponível para contas sensíveis

SUPPLY CHAIN (OWASP A03 — NOVO)
[ ] 🔴 Toda dependência existe oficialmente (sem slopsquatting)
[ ] 🔴 Lockfile commitado no repositório
[ ] 🟡 CI usa npm ci / --frozen-lockfile
[ ] 🟡 npm audit --audit-level=high passa no CI
[ ] 🟡 Cooldown de pacotes novos configurado (min-release-age 7d)
[ ] 🟢 SBOM gerado (CycloneDX/SPDX)
[ ] 🟢 Base images Docker pinadas por digest

TRATAMENTO DE ERROS (OWASP A10 — NOVO)
[ ] 🟡 Chamadas de API têm try/catch
[ ] 🟡 Erros não falham abrindo acesso (sem fail-open)
[ ] 🟡 React Error Boundaries em componentes críticos
[ ] 🟡 Usuário recebe feedback quando algo falha

OBSERVABILIDADE (OWASP A09)
[ ] 🟡 Logs estruturados (JSON) com Request ID
[ ] 🟡 Health check endpoint funcional
[ ] 🟢 Alertas configurados (não só logs)
[ ] 🟢 Plano de rollback testado

QUALIDADE (pré-requisito de manutenção)
[ ] 🟢 Sem código morto / imports não usados
[ ] 🟢 Sem uso excessivo de 'any' (TypeScript)
[ ] 🟢 Build de produção passa sem warnings críticos
```

---

## Prompt do Checklist (cole no agent)

```
Você é um engenheiro de release fazendo o portão final antes de produção.
Percorra o Checklist Pré-Deploy item por item contra o estado ATUAL do código.
Para cada item, marque: ✅ OK · ❌ FALHA · ⚠️ N/A (justifique).
Liste primeiro todos os ❌ CRÍTICOS (🔴) — se houver QUALQUER um, declare
"DEPLOY BLOQUEADO" e pare, listando o que corrigir. Se não houver crítico em falha,
liste os 🟡 ALTOS pendentes e declare "DEPLOY LIBERADO COM RESSALVAS" ou
"DEPLOY LIBERADO" se tudo estiver OK. Seja honesto: marcar item como OK sem
verificar o código real é uma falha de segurança.
```
