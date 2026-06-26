# Fase 1 — Qualidade de Código (Módulos Q1–Q7)

---

## Q1 — Dead Code & Código Morto

**Quando usar:** Antes de qualquer refatoração. Elimine o lixo primeiro.

```
Você é um engenheiro sênior fazendo auditoria de código morto neste projeto.

Analise o projeto completo e identifique:
1. Componentes React criados mas nunca renderizados em nenhuma rota ou componente pai
2. Funções declaradas mas nunca chamadas em nenhum lugar do código
3. Importações não utilizadas em todos os arquivos
4. Variáveis de estado (useState) que nunca são atualizadas ou nunca são lidas
5. Blocos de código comentados sem explicação do motivo

Para cada item encontrado:
- Informe o arquivo e a linha exata
- Confirme que não há referência dinâmica (ex: via string ou reflection) antes de marcar como morto
- Classifique como REMOVER (seguro deletar) ou INVESTIGAR (pode ter uso não óbvio)

Ao final, gere uma lista de tarefas numeradas com subtarefas para remoção segura, na ordem
de menor para maior risco. Inclua um checklist de verificação pós-remoção.
```

---

## Q2 — Duplicação de Código (DRY)

**Quando usar:** Após Q1. Procure duplicação no código que sobrou.

```
Você é um engenheiro sênior aplicando o princípio DRY (Don't Repeat Yourself) neste projeto.

Analise o projeto e identifique padrões de código duplicados:
1. Componentes React com estrutura JSX praticamente idêntica em arquivos diferentes
2. Funções que executam a mesma lógica com nomes diferentes
3. Blocos de código copiados com pequenas variações (parâmetros diferentes, mas mesma estrutura)
4. Lógica de fetch/chamada de API repetida em múltiplos componentes
5. Estilos CSS/Tailwind idênticos aplicados em múltiplos lugares sem abstração

Para cada duplicação encontrada:
- Mostre os dois (ou mais) trechos lado a lado
- Proponha a abstração: componente reutilizável, hook personalizado ou função utilitária
- Forneça o código da abstração proposta, completo e pronto para implementar
- Mostre como cada lugar do código ficaria após usar a abstração

Priorize por impacto: quantas instâncias elimina × complexidade da refatoração.
```

---

## Q3 — Performance React

**Quando usar:** Após Q1 e Q2. Otimize somente o código que ficará.

```
Você é um engenheiro de performance frontend analisando este projeto React.

Identifique todos os problemas de performance e oportunidades de otimização:

1. REACT.MEMO: Componentes que recebem as mesmas props com frequência e re-renderizam
   desnecessariamente. Identifique o componente, mostre quantas vezes re-renderiza e
   forneça a implementação com React.memo()

2. USECALLBACK: Funções criadas dentro de componentes que são passadas como props para
   componentes filhos e causam re-render desnecessário. Mostre antes e depois com useCallback()

3. USEMEMO: Cálculos pesados ou transformações de dados executados a cada render.
   Mostre o cálculo, estime o custo e forneça implementação com useMemo()

4. VIRTUALIZAÇÃO: Listas com mais de 100 itens renderizadas sem virtualização.
   Indique o componente e sugira implementação com react-window ou react-virtual

5. IMAGENS: Imagens sem lazy loading, sem dimensões definidas, sem formato WebP ou
   sem compressão. Liste cada imagem e forneça as correções de atributos HTML/CSS

Para cada problema: arquivo, linha, impacto estimado (baixo/médio/alto) e código corrigido.
```

---

## Q4 — Tratamento de Erros

**Quando usar:** Antes de qualquer teste de integração ou QA.

```
Você é um engenheiro sênior auditando a resiliência desta aplicação a falhas.

Analise o projeto e identifique todos os problemas de tratamento de erros:

1. CHAMADAS DE API: Funções fetch/axios/query sem bloco try/catch ou sem .catch().
   Liste cada chamada descoberta, o arquivo e a linha.

2. OPERAÇÕES ASSÍNCRONAS SILENCIOSAS: Promises que podem rejeitar sem qualquer tratamento.
   Procure por async/await sem try/catch e .then() sem .catch().

3. FEEDBACK AO USUÁRIO: Fluxos onde um erro ocorre mas o usuário não recebe nenhuma
   mensagem (toast, alert, estado de erro visual). Liste os casos.

4. ERROS NO CONSOLE SEM TRATAMENTO: console.error() que não têm uma ação de recuperação
   associada — apenas logam e continuam.

Para cada problema encontrado:
- Forneça o código corrigido com try/catch adequado
- Sugira onde implementar React Error Boundaries (componentes de alto nível críticos)
- Forneça um template de Error Boundary pronto para usar no projeto
- Sugira uma estratégia de feedback ao usuário (toast library, componente de erro inline)
```

---

## Q5 — Separação de Responsabilidades

**Quando usar:** Após Q2 e Q4. Arquitetura limpa sobre código resiliente.

```
Você é um arquiteto frontend analisando a estrutura de componentes deste projeto React.

Identifique onde a separação entre lógica e apresentação pode ser melhorada:

1. COMPONENTES DE UI COM REGRAS DE NEGÓCIO: Componentes visuais (botões, cards, listas)
   que contêm lógica de validação, transformação de dados ou decisões de negócio embutidas.

2. CHAMADAS DE API EM COMPONENTES DE APRESENTAÇÃO: Componentes que deveriam apenas receber
   dados via props mas fazem chamadas diretas a APIs ou serviços.

3. CANDIDATOS AO PADRÃO CONTAINER/PRESENTATIONAL: Componentes grandes que misturam
   busca de dados + estado + lógica + JSX em um único arquivo.

Para cada problema:
- Mostre o componente atual (com o problema identificado)
- Proponha a separação: componente Container (lógica) + componente Presentational (UI)
- Forneça o código de ambos os componentes após a refatoração
- Explique os benefícios em termos de testabilidade e reusabilidade

Ao final, sugira a estrutura de pastas ideal para organizar containers e presentationals
no projeto atual.
```

---

## Q6 — TypeScript & Tipos

**Quando usar:** Antes de Q7 (hooks). Tipos corretos evitam bugs de hooks.

```
Você é um engenheiro TypeScript sênior auditando a segurança de tipos deste projeto.

Examine o uso de tipos e identifique:

1. USO DE 'any': Localize todos os usos de 'any' no código (tipos, parâmetros, retornos).
   Para cada ocorrência, proponha o tipo específico correto ou um tipo genérico apropriado.

2. PROPS SEM TIPAGEM: Componentes React cujas props não têm interface ou type definido.
   Gere a interface Props completa para cada componente identificado.

3. INCONSISTÊNCIA interface vs type: Mapeie onde o projeto usa 'interface' e onde usa 'type'.
   Identifique se a escolha é consistente e proponha um padrão único para o projeto
   (recomendação: interface para objetos/componentes, type para unions e utilitários).

4. TIPOS GENÉRICOS DEMAIS: Tipos que aceitam mais do que deveriam (ex: string quando
   deveria ser um union literal específico, number quando deveria ser um enum).
   Proponha versões mais restritivas.

Para cada problema: arquivo, linha, tipo atual, tipo proposto, e razão para a mudança.
Ao final, gere um arquivo types/index.ts com todos os tipos globais consolidados.
```

---

## Q7 — React Hooks

**Quando usar:** Após Q6. Hooks com tipos corretos = comportamento previsível.

```
Você é um especialista em React Hooks auditando o uso de hooks neste projeto.

Analise todos os hooks e identifique:

1. VIOLAÇÕES DAS REGRAS DE HOOKS:
   - Hooks chamados condicionalmente (dentro de if/else/switch)
   - Hooks chamados dentro de loops (for/while/map)
   - Hooks chamados fora de componentes funcionais ou custom hooks
   Liste cada violação com arquivo, linha e como corrigir.

2. DEPENDÊNCIAS DE USEEFFECT/USEMEMO/USECALLBACK:
   - Dependências ausentes (variáveis usadas dentro mas não listadas no array)
   - Dependências desnecessárias (listadas mas não usadas dentro)
   - useEffect sem array de dependências que deveria ter um
   Para cada caso: mostre o hook atual e a versão corrigida.

3. LÓGICA COMPLEXA PARA EXTRAIR:
   - useEffect com mais de 20 linhas de lógica
   - useState com múltiplos estados interdependentes
   - Lógica de fetch repetida em múltiplos useEffects
   Proponha custom hooks com nome, parâmetros, retorno e implementação completa.

4. USESTATE vs USEREDUCER:
   - Identifique componentes com 3+ useState interdependentes onde useReducer seria
     mais claro. Forneça a migração completa: reducer, actions e dispatch calls.

Para cada problema: arquivo, linha, severidade (regras de hooks = CRÍTICO, resto = MELHORIA).
```
