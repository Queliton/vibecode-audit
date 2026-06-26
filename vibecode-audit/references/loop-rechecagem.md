# Loop de Rechecagem e Pontuação

Este é o mecanismo de garantia de qualidade da skill. Após executar os módulos
selecionados, o agent NÃO encerra: ele re-audita o próprio trabalho, atribui notas
objetivas por módulo, e refaz os módulos fracos até atingir a média mínima de 8,0
ou esgotar 4 iterações.

---

## Regras do loop (resumo)

1. Execute todos os módulos do escopo escolhido (rodada de implementação)
2. **RECHECAGEM**: re-audite cada módulo e atribua nota de 0 a 10 usando a rubrica abaixo
3. Calcule a **média final** = soma das notas ÷ quantidade de módulos
4. **Condição de aceite**: média final ≥ 8,0 → loop encerra como CONCLUÍDO
5. Se a média < 8,0: refaça APENAS os módulos com nota individual < 8, ajustando
   os pontos que derrubaram a nota
6. Recalcule a média e repita
7. **Limite rígido**: no máximo 4 iterações. Ao terminar a 4ª iteração, o loop para
   automaticamente e entrega o estado atual (com as últimas melhorias aplicadas),
   mesmo que a média ainda esteja abaixo de 8,0 — neste caso, sinalize claramente
   quais módulos ficaram abaixo do alvo.

---

## Rubrica de Pontuação (0 a 10) — OBJETIVA

A nota NÃO é subjetiva. Use a severidade dos problemas encontrados na rechecagem.
Classifique cada achado como CRÍTICO, ALTO, MÉDIO ou BAIXO (use a severidade já
definida em cada módulo). Então aplique:

| Nota | Critério objetivo |
|------|-------------------|
| 10 | Zero achados em qualquer severidade. Módulo limpo e verificado. |
| 9 | Apenas 1–2 achados BAIXOS (cosméticos). Nenhum MÉDIO ou acima. |
| 8 | Somente achados BAIXOS (qualquer quantidade) ou no máx. 1 MÉDIO. |
| 6–7 | 1 ou mais MÉDIOS pendentes. Nenhum ALTO ou CRÍTICO. |
| 4–5 | 1 ou mais ALTOS pendentes. Nenhum CRÍTICO. |
| 1–3 | 1 ou mais CRÍTICOS pendentes. |
| 0 | Módulo não executado ou recheck impossível. |

**Trava de segurança (override):** Em qualquer módulo de SEGURANÇA (S1–S7), um único
achado CRÍTICO não resolvido limita a nota a no máximo 3, independentemente do resto.
Segurança não admite média — uma credencial exposta não é "compensada" por bom código
em outra área. Por isso a trava por módulo (<8 refaz) existe além da média.

---

## Formato do Scorecard

Ao final de cada iteração, o agent DEVE emitir este scorecard antes de decidir se
continua ou encerra:

```
╔══════════════════════════════════════════════════════════════╗
║  SCORECARD — Iteração N de 4                                   ║
╠══════════════════════════════════════════════════════════════╣
║  Módulo                          │ Nota │ Achados pendentes    ║
║  ────────────────────────────────┼──────┼───────────────────── ║
║  Q1 Dead Code                    │ 9.0  │ 1 baixo              ║
║  Q2 Duplicação                   │ 8.0  │ 1 médio              ║
║  ...                             │ ...  │ ...                  ║
║  S5 Supabase RLS                 │ 3.0  │ 1 CRÍTICO (RLS off)  ║
║  ────────────────────────────────┼──────┼───────────────────── ║
║  MÉDIA FINAL                     │ 7.4  │                      ║
╠══════════════════════════════════════════════════════════════╣
║  Status: ABAIXO DO ALVO (8.0)                                  ║
║  Módulos a refazer nesta rodada: S5 (e qualquer outro < 8)    ║
║  Iterações restantes: 3                                        ║
╚══════════════════════════════════════════════════════════════╝
```

---

## Pseudocódigo do Loop

```
iteracao = 1
executar_todos_os_modulos_do_escopo()

enquanto iteracao <= 4:
    notas = {}
    para cada modulo no escopo:
        achados = rechecar(modulo)          # re-audita o trabalho feito
        notas[modulo] = pontuar(achados)    # aplica a rubrica objetiva

    media = soma(notas.valores) / quantidade(notas)
    emitir_scorecard(notas, media, iteracao)

    se media >= 8.0:
        encerrar("CONCLUÍDO — média " + media)
        parar

    modulos_fracos = [m para m em notas se notas[m] < 8.0]

    se iteracao == 4:
        encerrar("LIMITE DE 4 ITERAÇÕES ATINGIDO — entregando estado atual")
        listar_modulos_abaixo_do_alvo(modulos_fracos)
        parar

    # refaz só os fracos, ajustando o que derrubou a nota
    para cada modulo em modulos_fracos:
        ajustar(modulo, foco=achados_pendentes_do_modulo)

    iteracao = iteracao + 1
```

---

## Prompt do Loop (cole no agent após a execução dos módulos)

```
Você acabou de executar os módulos de auditoria. Agora entre no LOOP DE RECHECAGEM.

REGRAS:
1. Re-audite cada módulo que você executou (não confie no trabalho anterior —
   verifique o estado ATUAL do código após suas correções).
2. Para cada módulo, classifique os achados pendentes por severidade
   (CRÍTICO/ALTO/MÉDIO/BAIXO) e atribua nota de 0 a 10 usando esta rubrica:
   - 10: zero achados
   - 9: só 1-2 achados BAIXOS
   - 8: só BAIXOS, ou no máximo 1 MÉDIO
   - 6-7: 1+ MÉDIOS pendentes
   - 4-5: 1+ ALTOS pendentes
   - 1-3: 1+ CRÍTICOS pendentes
   TRAVA: em módulos de segurança, 1 CRÍTICO pendente limita a nota a no máximo 3.
3. Calcule a MÉDIA FINAL = soma das notas ÷ número de módulos.
4. Emita o SCORECARD completo (tabela com módulo, nota e achados pendentes + média).
5. DECISÃO:
   - Se média >= 8.0: declare CONCLUÍDO e pare.
   - Se média < 8.0 e ainda há iterações (máx 4): refaça SOMENTE os módulos com
     nota < 8, corrigindo especificamente os achados que derrubaram a nota. Depois
     volte ao passo 1 (nova rechecagem).
   - Se já completou 4 iterações: PARE automaticamente, entregue o estado atual com
     as últimas melhorias, e liste explicitamente quais módulos ficaram abaixo de 8
     e por quê (para decisão humana).

Comece a rechecagem agora. Seja rigoroso: o objetivo é segurança de produção real,
não passar no próprio teste.
```

---

## Nota importante sobre honestidade da auto-avaliação

Modelos de IA tendem a ser otimistas ao avaliar o próprio trabalho (automation
complacency). Para combater isso, a rechecagem deve:

- Re-ler o código REAL após as correções, não a descrição do que foi feito
- Tratar a ausência de evidência como achado pendente, não como "resolvido"
- Em segurança, assumir que o problema persiste até prova explícita do contrário
- Nunca arredondar nota para cima para encerrar o loop mais cedo

Se após 4 iterações um módulo de segurança ainda tiver CRÍTICO pendente, isso é um
sinal de que o problema exige intervenção humana ou ferramenta especializada — e o
agent deve dizer isso claramente, não mascarar com uma nota inflada.
