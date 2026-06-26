# Fase 3 — Arquitetura & Infra (Módulo A1)

Execute somente após Fase 1 (Qualidade) e Fase 2 (Segurança) concluídas.

---

## A1 — Logging, Alerting & Observabilidade (OWASP A09:2025)

**Quando usar:** Antes do primeiro deploy em produção. Sem observabilidade, você opera cego.
**OWASP:** A09 Security Logging & Alerting Failures. Nota: o OWASP 2025 renomeou esta
categoria de "Monitoring" para "Alerting" — log sem alerta não detecta incidente. Por
isso o item 8 (alertas) é tão crítico quanto os logs.

```
Você é um DevOps/SRE sênior implementando observabilidade completa nesta aplicação.

Audite o sistema atual e implemente as seguintes capacidades de monitoramento:

1. REQUEST ID ÚNICO POR REQUISIÇÃO:
   - Todos os endpoints geram e propagam um Request ID único (UUID v4)?
   - O Request ID é passado no header de resposta (X-Request-ID)?
   - O Request ID está presente em todos os logs relacionados àquela requisição?
   Se ausente: forneça o middleware completo para Express/Fastify que implementa isso.

2. STACK TRACES COMPLETOS EM ERROS:
   - Erros em produção incluem stack trace completo nos logs (mas NÃO nas respostas ao cliente)?
   - A resposta ao cliente retorna apenas uma mensagem genérica + o Request ID para rastreamento?
   - O erro original é logado com contexto (usuário, rota, payload sanitizado)?
   Forneça o error handler centralizado com estas características.

3. LOGS ESTRUTURADOS EM JSON:
   - Todos os logs são JSON estruturado (não texto livre)?
   - Cada log contém: timestamp ISO 8601, level, requestId, userId (quando disponível),
     service, message, e dados de contexto relevantes?
   - Está usando um logger como Winston, Pino ou equivalente?
   Se não: forneça a configuração completa do logger com estes campos.
   Forneça também o formato exato de cada tipo de log:
   * Log de request recebido
   * Log de resposta enviada (com status e tempo de resposta)
   * Log de erro
   * Log de operação de banco de dados

4. HEALTH CHECKS POR SERVIÇO:
   - Existe endpoint GET /health (ou /healthz) em cada serviço?
   - O health check verifica conexão com banco de dados, cache e serviços externos?
   - Retorna status detalhado: { status, uptime, database, cache, timestamp }?
   Forneça a implementação completa do health check endpoint.

5. QUERY LOGGING COM TEMPO DE EXECUÇÃO:
   - Todo acesso ao banco de dados loga: query (sanitizada), tempo de execução, sucesso/erro?
   - Queries lentas (>500ms) geram log com nível WARN?
   - Queries com erro geram log com nível ERROR + stack trace?
   Forneça o middleware/hook de query logging para o ORM usado no projeto.

6. CACHE HIT/MISS TRACKING:
   - O sistema de cache (Redis, memória, etc.) rastreia hits e misses?
   - A taxa de hit é logada periodicamente ou por requisição?
   Forneça a implementação de cache wrapper com tracking.

7. MÉTRICAS DE PERFORMANCE POR SERVIÇO:
   - Cada endpoint tem métricas de: tempo de resposta (p50/p95/p99), contagem de requests,
     taxa de erros, uso de memória?
   - Está usando Prometheus + Grafana, Datadog, ou equivalente?
   Forneça a configuração básica de métricas com express-prometheus-middleware ou Pino metrics.

8. ALERTAS CONFIGURÁVEIS:
   - Há alertas para: taxa de erro > 5%, tempo de resposta p95 > 2s, uso de CPU > 80%,
     falha de health check?
   Forneça exemplos de regras de alerta para a stack de monitoramento do projeto.

9. ROLLBACK AUTOMÁTICO:
   - O processo de deploy tem health check pós-deploy antes de finalizar?
   - Há script de rollback documentado e testado?
   Forneça um script de deploy com health check e rollback automático.

Para cada item ausente: forneça o código completo de implementação, pronto para integrar
ao projeto. Priorize por impacto na capacidade de debugging em produção.
```

---

## A2 — Microservices (Opcional — apenas se decompondo um monolito)

**Quando usar:** Somente se o projeto for escalar para microservices. Não aplique prematuramente.

```
Você é um Arquiteto de Cloud Sênior decompondo este monolito em microservices.

REGRAS INEGOCIÁVEIS DE MICROSERVICES — aplique todas:
1. Decomponha por domínio de negócio (não por camadas técnicas como "auth-service", "db-service")
2. Cada microservice tem seu próprio banco de dados isolado — zero compartilhamento de schema
3. Comunicação síncrona via REST/gRPC; assíncrona via Message Queue (RabbitMQ/Kafka)
4. NUNCA compartilhe código entre serviços via import direto — use contratos de API
5. API Gateway centraliza roteamento, autenticação e rate limiting
6. Service Discovery para localização dinâmica de serviços
7. Circuit Breaker (Hystrix/Resilience4j) para isolamento de falhas
8. Health checks individuais por serviço com endpoint /health
9. Cada serviço tem seu próprio Dockerfile e pipeline de CI/CD
10. Deploy com estratégia canary ou blue-green — nunca big bang

Analise o monolito atual e:

FASE 1 — MAPEAMENTO DE DOMÍNIOS:
- Identifique os bounded contexts (domínios de negócio distintos) no código atual
- Mapeie as dependências entre domínios
- Identifique o domínio com menor acoplamento para ser o primeiro a extrair

FASE 2 — PLANO DE DECOMPOSIÇÃO:
- Proponha a ordem de extração dos serviços (do menos acoplado ao mais acoplado)
- Para cada serviço proposto: responsabilidades, API (endpoints), banco próprio, consumers
- Identifique os dados que precisam ser migrados e a estratégia (Strangler Fig pattern)

FASE 3 — CONFIGURAÇÃO DE INFRA:
- Forneça docker-compose.yml para desenvolvimento local com todos os serviços
- Forneça estrutura básica de Kubernetes (Deployment, Service, Ingress) para produção
- Forneça configuração do API Gateway (Kong, Traefik ou Nginx)

Apresente um roadmap de migração em sprints, com critérios de rollback para cada etapa.
```
