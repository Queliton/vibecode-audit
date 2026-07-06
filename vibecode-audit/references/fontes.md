# Fontes e Referências

As recomendações de segurança desta skill são baseadas nas fontes oficiais e estudos
abaixo (verificados em junho de 2026). Audite-as quando quiser confirmar a origem de
qualquer recomendação.

## OWASP Top 10:2025 (oficial)
- Introdução e lista completa: https://owasp.org/Top10/2025/0x00_2025-Introduction/
- A01 Broken Access Control: https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/
- A02 Security Misconfiguration: https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/
- A03 Software Supply Chain Failures: https://owasp.org/Top10/2025/A03_2025-Software_Supply_Chain_Failures/
- A04 Cryptographic Failures: https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/
- A05 Injection: https://owasp.org/Top10/2025/A05_2025-Injection/
- A06 Insecure Design: https://owasp.org/Top10/2025/A06_2025-Insecure_Design/
- A07 Authentication Failures: https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/
- A08 Software or Data Integrity Failures: https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/
- A09 Security Logging & Alerting Failures: https://owasp.org/Top10/2025/A09_2025-Security_Logging_and_Alerting_Failures/
- A10 Mishandling of Exceptional Conditions: https://owasp.org/Top10/2025/A10_2025-Mishandling_of_Exceptional_Conditions/

Mudanças principais vs. 2021: Security Misconfiguration subiu de #5 para #2; Supply
Chain Failures (A03) e Mishandling of Exceptional Conditions (A10) são categorias
novas; SSRF foi consolidado em A01; Injection caiu de #3 para #5.

## LGPD (Lei Geral de Proteção de Dados)
- Texto oficial da Lei 13.709/2018: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
- ANPD (Autoridade Nacional de Proteção de Dados): https://www.gov.br/anpd/pt-br

## Supply Chain / npm
- CISA — alerta de comprometimento do ecossistema npm (Shai-Hulud):
  https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem
- pnpm — mitigação de supply chain: https://pnpm.io/supply-chain-security
- npm security best practices (lirantal): https://github.com/lirantal/npm-security-best-practices

Defesas-chave: commit do lockfile + `npm ci` + cooldown (min-release-age 7d) +
`--ignore-scripts` com allow-list + `npm audit` no CI + SBOM.

## Segurança de código gerado por IA (vibecoding)
- Veracode: ~45% do código IA introduz vulnerabilidade OWASP Top 10 (taxa estável 2025–2026)
- CSA / Georgia Tech "Vibe Security Radar": rastreamento de CVEs atribuíveis a código IA
- Caso Moltbook (jan/2026): RLS desativado vazou 1.5M tokens + 35k e-mails

Dados de contexto: 86% do código IA falhou em defesa XSS; 88% vulnerável a log
injection; segurança degrada ~37% após 5 iterações de prompt; ~20% das sugestões de
pacote da IA citam libs inexistentes (slopsquatting).

> Nota: percentuais vêm de estudos de terceiros (Veracode, CSA, Georgia Tech, Invicti)
> citados na imprensa técnica de 2026. Servem para dimensionar o risco, não como
> garantia estatística sobre o seu projeto específico. A skill foca nas defesas
> concretas, que são consenso independentemente dos números exatos.
