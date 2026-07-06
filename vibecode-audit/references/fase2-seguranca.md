# Fase 2 — Segurança (Módulos S1–S7)

⚠️ ATENÇÃO: Execute estes módulos ANTES de qualquer deploy em produção.
A ordem é obrigatória. Não pule módulos.

Mapeado para o **OWASP Top 10:2025** (lançado em dezembro de 2025):
- A01 Broken Access Control · A02 Security Misconfiguration · A03 Software Supply Chain
- A04 Cryptographic Failures · A05 Injection · A06 Insecure Design
- A07 Authentication Failures · A08 Software/Data Integrity · A09 Logging & Alerting
- A10 Mishandling of Exceptional Conditions

Por que tanto rigor: pesquisas de 2026 mostram que 45–62% do código gerado por IA
contém ao menos uma vulnerabilidade, e a taxa PIORA ~37% após 5 iterações de prompt.
Vibecoding otimiza para "funcionar", não para "estar seguro".

---

## S1 — Secrets & .gitignore

**Risco:** CRÍTICO. Credenciais no repositório = comprometimento irreversível.
**OWASP:** A02 Security Misconfiguration, A04 Cryptographic Failures.
**Quando usar:** Antes de qualquer commit. Primeira verificação de segurança obrigatória.

```
Você é um especialista em segurança auditando vazamento de credenciais neste projeto.

Execute uma varredura completa e verifique:

1. GITIGNORE:
   - O arquivo .gitignore existe?
   - Contém entradas para: .env, .env.local, .env.*.local, .env.development, .env.production?
   - Contém entradas para: *.pem, *.key, *.p12, secrets/, credentials/?
   - O lockfile (package-lock.json/pnpm-lock.yaml) NÃO está no .gitignore? (ele DEVE ser commitado)
   - Se faltar alguma entrada, forneça o bloco completo a adicionar.

2. CREDENCIAIS HARDCODED NO CÓDIGO-FONTE:
   Procure por estes padrões em TODOS os arquivos .ts, .tsx, .js, .jsx, .json (exceto package.json):
   - Strings que parecem API keys (padrões: sk-, pk-, AIza, AKIA, ghp_, eyJ, xoxb-)
   - Senhas atribuídas a variáveis (password =, senha =, secret =, token =)
   - URLs de banco com credenciais embutidas (postgres://user:pass@...)
   - Tokens JWT ou Bearer hardcoded
   - Chaves privadas ou certificados embutidos no código

3. VARIÁVEIS DE AMBIENTE:
   - Existe um .env.example (sem valores reais) documentando as variáveis?
   - Todo acesso a variáveis sensíveis usa process.env.NOME ou import.meta.env.VITE_NOME?
   - ATENÇÃO ESPECIAL: alguma variável SENSÍVEL está prefixada com VITE_ ou NEXT_PUBLIC_?
     Esses prefixos EXPÕEM a variável ao bundle do browser. Chaves secretas NUNCA podem
     ter esses prefixos. Liste cada caso como CRÍTICO.

4. HISTÓRICO DO GIT:
   - Há indícios de que um .env ou credencial já foi commitado no passado?
   - Se sim, alerte que rotacionar a credencial é obrigatório (remover do código não
     basta — ela já está no histórico).

Para cada problema: arquivo, linha, trecho OFUSCADO (nunca repita a credencial real),
severidade (CRÍTICO/ALTO/MÉDIO) e ação corretiva exata.

Ao final, gere um .env.example completo com todas as variáveis usadas, com placeholders.
```

---

## S2 — Exposição de API no Frontend

**Risco:** ALTO. Endpoints internos expostos facilitam reconnaissance e ataques direcionados.
**OWASP:** A01 Broken Access Control, A02 Security Misconfiguration.
**Quando usar:** Após S1. Segunda verificação obrigatória antes de deploy.

```
Você é um especialista em segurança de API auditando o código frontend deste projeto.

Analise todos os arquivos JavaScript/TypeScript do lado do cliente e identifique:

1. ENDPOINTS HARDCODED NO CLIENT:
   - URLs de API internas escritas diretamente no frontend
   - Endereços IP internos ou hostnames de servidores expostos
   - Portas internas expostas (ex: :3001, :8080, :5432)

2. CHAVES DE API NO CLIENT:
   - API keys de terceiros (Stripe, SendGrid, OpenAI, etc.) no código frontend
   - Tokens de autenticação hardcoded em chamadas fetch/axios
   - Bearer tokens ou API keys em headers definidos no frontend
   Para cada caso: mostre o trecho (chave ofuscada) e como mover para o backend.

3. LÓGICA SENSÍVEL NO FRONTEND:
   - Validações de permissão/autorização executadas APENAS no frontend
   - Regras de negócio críticas que deveriam estar no servidor
   - Sobre-fetching: dados sensíveis retornados pela API mas nunca exibidos

4. SEGREDOS EM RESPOSTAS DA API:
   - Endpoints que retornam campos sensíveis (password hash, tokens internos,
     chaves) no JSON de resposta, mesmo que a UI não os use
   - (Este é um padrão recorrente comprovado em apps gerados por IA)

5. CHAMADAS DIRETAS A BANCO DE DADOS DO FRONTEND:
   - Supabase client com service_role_key no browser
   - Firebase admin SDK no client
   - Queries SQL diretamente do client

Para cada vulnerabilidade: arquivo, linha, nível de risco (CRÍTICO/ALTO/MÉDIO),
impacto em caso de exploração, e solução arquitetural concreta (o que mover para onde).
```

---

## S3 — Vulnerabilidades Web (OWASP Top 10:2025)

**Risco:** CRÍTICO. Cobre as vulnerabilidades mais exploradas em aplicações web.
**OWASP:** A01, A05, A04, A02 (cobertura ampla).
**Quando usar:** Após S1 e S2. Auditoria completa OWASP 2025.

```
Você é um especialista em segurança web (OWASP Top 10:2025) auditando esta aplicação
React/Node. Examine o código e identifique vulnerabilidades nestas categorias:

1. BROKEN ACCESS CONTROL (A01 — #1 do OWASP 2025):
   - Endpoints sem verificação de autorização (qualquer usuário acessa qualquer rota)
   - Broken Object Level Authorization (BOLA): usuário acessa dados de outro usuário
     trocando um ID na URL/payload (ex: /api/user/123 → /api/user/124)
   - Falta de controle role-based (usuário comum acessa rotas de admin)
   - Server-Side Request Forgery (SSRF): backend faz requisições a URLs controladas
     pelo usuário sem validação (agora parte de A01 no OWASP 2025)
   - Verificação de permissão feita só no frontend
   Para cada caso: mostre o endpoint vulnerável e a correção com checagem de auth.uid()
   ou middleware de autorização no servidor.

   CORREÇÃO OBRIGATÓRIA PARA IDOR/BOLA (não basta identificar — aplique):
   - Mapeie todo endpoint que recebe um ID como parâmetro (ex: /users/:id, /orders/:id)
     e confirme se a query busca o registro SÓ pelo ID do recurso — essa é a causa raiz.
   - Corrija a query (SQL/ORM) para buscar SEMPRE pelo ID do recurso E TAMBÉM pelo ID
     do usuário autenticado no token (ex: WHERE id = :resourceId AND user_id = :authUserId).
   - Quando o recurso pertencer a outro usuário, faça early return com 403 Forbidden
     antes de tocar no dado — nunca deixe a checagem para depois da leitura/escrita.
   - Para recursos sensíveis com ID sequencial (1, 2, 3...), sugira migrar para UUID v4
     como camada extra contra adivinhação de recursos (defesa em profundidade — não
     substitui a checagem de dono acima, é complementar).

2. INJECTION (A05):
   - SQL Injection: queries construídas por concatenação de string ou template literals
     com input do usuário (ex: `SELECT * FROM users WHERE id = ${userId}`)
   - XSS: dangerouslySetInnerHTML sem sanitização, innerHTML com dados externos
   - Command Injection: exec/spawn com input do usuário
   - Log Injection: dados do usuário escritos em logs sem sanitização
     (86% do código IA falha em XSS e 88% em log injection — verifique com rigor)
   Para cada caso: query/código vulnerável + versão corrigida (parametrizada/sanitizada).

3. CRYPTOGRAPHIC FAILURES (A04):
   - Senhas armazenadas sem hash forte (use bcrypt/argon2, nunca MD5/SHA1)
   - Dados sensíveis trafegando sem HTTPS
   - Uso de algoritmos criptográficos fracos ou obsoletos
   - Tokens/secrets gerados com Math.random() em vez de crypto seguro

4. SECURITY MISCONFIGURATION (A02 — subiu para #2 no OWASP 2025):
   Verifique os headers de segurança no servidor/middleware:
   - Content-Security-Policy (CSP) — sem 'unsafe-inline'/'unsafe-eval'
   - X-Frame-Options · X-Content-Type-Options: nosniff
   - Strict-Transport-Security (HSTS) · Referrer-Policy · Permissions-Policy
   - X-XSS-Protection: NÃO recomende habilitá-lo — é obsoleto (Chrome/Edge removeram o
     suporte) e em alguns casos histórico chegou a introduzir vulnerabilidade própria.
     Se encontrado no código, não é achado (não atrapalha), mas a defesa real contra XSS
     é a CSP acima, não este header.
   Verifique também: endpoints de debug habilitados em produção, mensagens de erro
   verbosas vazando stack trace ao cliente, CORS permissivo demais (Access-Control-
   Allow-Origin: *), credenciais default não alteradas.
   Se ausentes, forneça a configuração completa para Express/Fastify/Next.js/Nginx.

5. VALIDAÇÃO DE INPUT (defesa em A05 e A10):
   - Campos sem validação no frontend E no backend (nunca confie só no frontend)
   - Dados usados sem sanitização (trim, tipo, tamanho, formato)
   - Upload de arquivos sem validação de tipo MIME e tamanho
   - VALIDAÇÃO ABSOLUTA NO BACKEND: todo campo (ex: CPF, nome, e-mail) deve ter
     comprimento máximo, tipo e formato validados no controller/model da API, mesmo
     que o frontend já valide (maxlength de HTML é cosmético — qualquer requisição
     direta via curl/Postman/script ignora o frontend inteiro).
   - ESGOTAMENTO DE RECURSOS (buffer overflow / travamento de banco): teste o envio
     de payloads massivos (ex: string de 50.000 caracteres num campo de nome/CPF) e
     confirme que a API rejeita ANTES de processar ou gravar. Configure limite de
     tamanho do corpo da requisição no servidor (ex: express.json({ limit: '100kb' }))
     além do limite por campo no schema de validação — são duas camadas, não uma só.
   Forneça schema de validação (ex: Zod/Joi) com os limites de tamanho explícitos por
   campo, e contraste um endpoint "ingênuo" (confia no maxlength do frontend) com a
   versão "blindada" (valida absoluto no backend) para pelo menos um caso real do projeto.

6. CONFORMIDADE DE DADOS PESSOAIS (LGPD — minimização):
   - Formulários que capturam PII (CPF, nome, e-mail, MAC address — comum em Captive
     Portal e autenticação de rede) coletam SÓ os campos com finalidade declarada?
   - A validação de formato correta (e-mail bem-formado, CPF com dígitos válidos)
     evita persistir dado inválido — que é achado de segurança E de conformidade ao
     mesmo tempo.
   - Isto não é auditoria jurídica de LGPD — é a camada técnica: dado errado ou além
     do necessário é dado mal tratado nos dois sentidos.

Para cada vulnerabilidade: arquivo, linha, categoria OWASP 2025, severidade
(CRÍTICO/ALTO/MÉDIO), vetor de ataque em português, e código corrigido completo.
```

---

## S4 — Proteção Avançada React/Node

**Risco:** ALTO. Proteção em profundidade além do básico OWASP.
**OWASP:** A02, A05, A07.
**Quando usar:** Após S3. Segurança em camadas.

```
Você é um especialista em segurança de aplicações React/Node.js.
Aplique proteção em profundidade verificando:

1. CONTENT SECURITY POLICY (CSP) DETALHADA:
   - A CSP bloqueia scripts inline não autorizados?
   - Há uso de 'unsafe-inline' ou 'unsafe-eval'? (devem ser eliminados)
   - Fontes externas (CDNs, APIs) estão allowlistadas?
   - Há Subresource Integrity (SRI) nos scripts de CDN? (defesa contra CDN comprometido)
   Forneça uma CSP restritiva adequada a este projeto.

2. SANITIZAÇÃO DE HTML:
   - Todo dangerouslySetInnerHTML usa DOMPurify.sanitize() antes?
   - Conteúdo gerado por usuário é sanitizado ao salvar E ao renderizar?
   Forneça os pontos onde falta sanitização e o código corrigido.

3. CSRF EM REQUISIÇÕES STATE-CHANGING:
   - Rotas POST/PUT/PATCH/DELETE validam um CSRF token?
   - O token é por sessão (não previsível)?
   - O header Origin/Referer é validado como segunda linha de defesa?
   Forneça implementação completa de CSRF protection para o framework do projeto.

4. AUTHENTICATION FAILURES (A07):
   - Senhas têm política mínima (tamanho, não estar em listas de vazamento)?
   - Proteção contra enumeração de usuários (respostas idênticas para user inválido
     e senha errada)?
   - Sessões/tokens JWT expiram? Há refresh token rotation?
   - MFA disponível para contas sensíveis?

   RATE LIMITING (força bruta, credential stuffing, abuso de recursos):
   - Identifique as rotas públicas mais críticas (login, reset de senha, criação de
     conta, envio de e-mail) e também o volume global da API.
   - Implemente com Redis quando houver múltiplas instâncias (ambiente distribuído),
     ou em memória para instância única.
   - Regra de login: máx. 5 tentativas erradas por IP em 15 minutos (bloqueio
     temporário). Regra global: máx. 100 requisições por minuto por IP (anti-DoS).
   - Ao exceder o limite, responda HTTP 429 Too Many Requests com os headers
     X-RateLimit-Limit, X-RateLimit-Remaining e Retry-After.

   ARMAZENAMENTO DE TOKEN — HttpOnly Cookie vs LocalStorage (defesa contra XSS):
   - Token de sessão salvo em LocalStorage/SessionStorage é legível por qualquer script
     injetado via XSS — trate como achado se encontrado (identifique onde o frontend
     salva o token hoje e a rota de login/renovação no backend).
   - A rota de login deve setar o token em Cookie HttpOnly + Secure + SameSite=Strict
     (o JavaScript do client nunca acessa o valor diretamente).
   - Configure CORS para aceitar credenciais (credentials: true) com origin explícito
     (nunca Access-Control-Allow-Origin: * combinado com credentials: true).
   - Logout deve destruir o cookie no servidor (Set-Cookie com Max-Age=0), não apenas
     limpar estado no client.
   - No frontend, remova qualquer manipulação de token via LocalStorage/SessionStorage
     e configure o cliente HTTP (Axios/Fetch) para enviar cookies automaticamente
     (withCredentials: true / credentials: 'include').

   Forneça a implementação completa de rate limiting e a migração de autenticação para
   cookies HttpOnly.

5. HEADERS COMPLEMENTARES:
   - X-Content-Type-Options: nosniff ativo?
   - Helmet.js (ou equivalente) configurado?
   Forneça a configuração completa do middleware de headers.

Para cada item: status (OK/VULNERÁVEL/AUSENTE), impacto e implementação corrigida.
```

---

## S5 — Supabase RLS & Segurança de Banco de Dados

**Risco:** CRÍTICO. RLS desativado = qualquer usuário lê dados de todos os outros.
**OWASP:** A01 Broken Access Control.
**Quando usar:** Para projetos com Supabase. OBRIGATÓRIO antes de produção.

> Contexto real: ~70% dos apps gerados por IA com Supabase têm RLS desativado. O caso
> Moltbook (jan/2026) vazou 1.5 milhão de tokens de autenticação e 35 mil e-mails
> exatamente por isso — banco scaffoldado pela IA com permissões públicas e deployado
> sem revisão. Este módulo existe para impedir que isso aconteça com você.

```
Você é um engenheiro cloud e DBA especializado em Supabase auditando a segurança
do banco de dados desta aplicação.

Analise a comunicação frontend↔banco e o schema do projeto:

1. ROW LEVEL SECURITY (RLS) DESATIVADO:
   - Liste TODAS as tabelas com RLS desativado
   - Para cada uma: explique o risco (qualquer usuário autenticado lê/modifica dados
     de outros usuários)
   - Gere o SQL para ativar RLS em cada tabela

2. POLICIES EXCESSIVAMENTE PERMISSIVAS:
   - Policies "FOR ALL TO anon USING (true)" ou equivalentes
   - Policies que permitem acesso anônimo onde deveria ser autenticado
   - Policies que não filtram por auth.uid()
   Para cada uma: mostre a policy atual e a versão corrigida.

3. SERVICE_ROLE_KEY NO FRONTEND:
   - A service_role_key (que BYPASSA RLS) está sendo usada no client? (CRÍTICO)
   - O cliente do frontend usa apenas a anon key?
   - Operações que exigem service_role estão em funções serverless/backend?

4. SCRIPTS SQL DE BLINDAGEM:
   Gere scripts SQL completos e prontos para execução que:
   - Ativem RLS em todas as tabelas relevantes
   - Criem policies garantindo:
     * SELECT: auth.uid() = user_id
     * INSERT: auth.uid() = user_id
     * UPDATE: auth.uid() = user_id
     * DELETE: auth.uid() = user_id
   - Criem policies separadas para roles admin quando necessário

5. FUNÇÕES E TRIGGERS:
   - Funções com SECURITY DEFINER sem proteção adequada
   - Triggers exploráveis para escalada de privilégios
   - Funções RPC públicas sem validação de autenticação

Para cada problema: tabela/policy afetada, risco específico, e SQL corrigido pronto
para executar no Supabase SQL Editor.
```

---

## S6 — Software Supply Chain (A03:2025 — NOVO no OWASP)

**Risco:** CRÍTICO. Maior média de exploit/impacto entre todas as categorias OWASP 2025.
**OWASP:** A03 Software Supply Chain Failures (categoria nova).
**Quando usar:** Após adicionar/atualizar dependências. Antes de cada deploy.

> Contexto real: em 2025–2026 o ecossistema npm sofreu ataques massivos — Shai-Hulud
> (worm auto-replicante que comprometeu 500+ pacotes), o comprometimento do Axios
> (70M+ downloads/semana com RAT via post-install), e PackageGate (zero-days nos
> próprios package managers). Código gerado por IA agrava isso com "slopsquatting":
> ~20% das sugestões de pacotes da IA citam libs que não existem, e atacantes registram
> esses nomes como malware esperando você instalar.

```
Você é um especialista em segurança de cadeia de suprimentos de software auditando as
dependências deste projeto Node.

Verifique e corrija:

1. PACOTES INEXISTENTES / SLOPSQUATTING (risco específico de código gerado por IA):
   - Liste TODA dependência em package.json e requirements.txt
   - Para cada uma, confirme que o pacote existe oficialmente no registro (npm/PyPI)
     e tem histórico/downloads consistentes
   - Sinalize pacotes com nome suspeito (typos de libs populares: axois, reactt, lodahs)
   - Sinalize pacotes adicionados recentemente que você não reconhece — antes de
     confiar, peça verificação manual do nome no registro oficial

2. LOCKFILE:
   - Existe package-lock.json / pnpm-lock.yaml / yarn.lock?
   - O lockfile está COMMITADO no repositório (não no .gitignore)?
   - O CI usa `npm ci` / `pnpm --frozen-lockfile` (instalação determinística) em vez
     de `npm install`?
   Se não, forneça os comandos e configs corretos.

3. VERSÕES FLUTUANTES:
   - Há dependências com ranges abertos (^, ~, latest) em libs críticas?
   - Recomende pinar versões exatas de dependências diretas sensíveis

4. INSTALL SCRIPTS MALICIOSOS:
   - Há dependências novas com scripts postinstall/preinstall/install?
   - Recomende `--ignore-scripts` no CI com allow-list de deps nativas legítimas
     (esbuild, sharp, bcrypt) via `npm rebuild`

5. COOLDOWN DE PACOTES NOVOS:
   - Configure min-release-age (npm 11.x: min-release-age no .npmrc; pnpm 10.16+:
     minimumReleaseAge) para rejeitar versões publicadas há menos de 7 dias
   - Configure o mesmo cooldown no Dependabot/Renovate
   Forneça o .npmrc e a config do bot.

6. SCAN DE VULNERABILIDADES CONHECIDAS:
   - Há `npm audit --audit-level=high` (ou `pip-audit`) rodando no CI?
   - Forneça o passo de CI que falha o build em vulnerabilidades altas/críticas

7. SBOM (Software Bill of Materials):
   - O projeto gera um SBOM (CycloneDX/SPDX) para resposta rápida a incidentes?
   - Forneça o comando (`npm sbom --sbom-format cyclonedx` ou Syft)

8. IMAGENS DOCKER (se aplicável):
   - Base images estão pinadas por digest (@sha256:...) em vez de tag mutável (:latest)?

Para cada item: status atual, risco, e a configuração/comando exato para corrigir.
Priorize: lockfile + npm ci + cooldown + audit no CI são as defesas de maior impacto.
```

---

## S7 — Riscos Específicos de Código Gerado por IA (Vibecoding)

**Risco:** CRÍTICO. Padrões de falha exclusivos de apps montados por IA.
**OWASP:** transversal (A01, A02, A05, A08).
**Quando usar:** SEMPRE em apps de vibecoding. Execute por último na Fase 2 — é o
módulo que pega o que os anteriores deixaram passar por serem específicos de IA.

> Contexto real: a IA otimiza para "fazer funcionar", não para "estar seguro".
> Veracode mediu que modelos escolhem a opção insegura 45% das vezes quando há escolha.
> Pior: a segurança DEGRADA ao longo das iterações — após 5 rodadas de refinamento por
> prompt, o código tende a ter ~37% mais vulnerabilidades críticas que a versão inicial.
> Funcionalidade que "just works" mascara falhas invisíveis para quem não as procura.

```
Você é um especialista em segurança de aplicações geradas por IA (vibecoding).
Este código foi montado majoritariamente por IA. Trate TODO o código como NÃO CONFIÁVEL
até prova de segurança. Audite especificamente os padrões de falha de vibecoding:

1. AUTORIZAÇÃO ALTERADA/REMOVIDA ENTRE ITERAÇÕES:
   - Procure endpoints onde a checagem de autenticação/autorização parece ter sido
     removida ou enfraquecida (comentada, condicional sempre-true, middleware ausente)
   - Compare endpoints similares: se um valida auth e outro não, o segundo é suspeito
   - Verifique consistência: TODO endpoint que lê/modifica dados de usuário valida o dono?

2. ENDPOINTS ÓRFÃOS:
   - Inventarie TODOS os endpoints/rotas de API ativos no backend
   - Identifique endpoints que não são mais usados por nenhuma tela da UI (features
     removidas do front mas deixadas ativas no back — porta dos fundos)
   - Identifique endpoints não documentados gerados em prompts antigos
   - Liste cada um para revisão: manter (com auth) ou remover

3. SEGREDOS REUTILIZADOS / VAZADOS (padrão sistêmico em vibecoding):
   - Procure secrets compartilhados ou hardcoded que a IA tende a reusar
   - Confirme que chaves server-side não alcançam o frontend
   - Confirme que secrets nunca aparecem em respostas da API
   - Teste integrações de terceiros quanto a vazamento de dados não intencional

4. DESSERIALIZAÇÃO E EXECUÇÃO INSEGURA (A08):
   - Uso de pickle (Python), eval(), Function(), deserialização de objetos não confiáveis
     (a IA frequentemente escolhe pickle/eval por conveniência — risco de RCE)
   - Substitua por JSON e parsing seguro com validação de schema e limite de tamanho

5. DEFAULTS INSEGUROS DE INFRAESTRUTURA:
   - Banco scaffoldado com permissões públicas (ver módulo S5 para Supabase)
   - Buckets de storage públicos por padrão
   - CORS aberto, debug ligado, mensagens de erro verbosas

6. VALIDAÇÃO AUSENTE EM CAMINHOS NÃO-FELIZES:
   - A IA testa o "happy path"; procure o que acontece com input inesperado, vazio,
     enorme, ou malformado (relacionado a A10 Mishandling of Exceptional Conditions)
   - Operações que falham abrindo acesso em vez de negando (fail-open)

7. PACOTES ALUCINADOS:
   - Cruze com o módulo S6: confirme que toda dependência sugerida pela IA existe
     de verdade e não é slopsquatting

Para cada achado: arquivo, linha, padrão de vibecoding identificado, severidade
(CRÍTICO/ALTO/MÉDIO), por que a IA provavelmente o introduziu, e a correção.

IMPORTANTE: ao corrigir, explique a decisão de segurança em comentário no código —
combate o "ownership paradox" (ninguém entende por que o código está daquele jeito).
```
