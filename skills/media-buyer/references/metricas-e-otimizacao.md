# Métricas, Diagnóstico e Otimização — Meta Ads

---

## Painel de Métricas — O Que Monitorar e Por Quê

### Métricas Primárias por Objetivo

| Objetivo | Métrica #1 | Métrica #2 | Métrica #3 |
|----------|-----------|-----------|-----------|
| Vendas/Conversões | CPA | ROAS | Taxa de conversão LP |
| Leads | CPL | Volume de leads | Qualidade do lead (% → venda) |
| Tráfego | CPC (link) | CTR (link) | Visualizações de página |
| Reconhecimento | CPM | Alcance | Lembrança estimada |
| Engajamento | CPE | Alcance | Frequência |
| Vídeo | Custo/ThruPlay | Hook Rate | Hold Rate |
| Mensagens | Custo/mensagem | Taxa resposta→venda | — |

---

## Glossário de Métricas Nativas do Gerenciador

| Métrica | Fórmula | O que indica |
|---------|---------|-------------|
| CPM | (Gasto ÷ Impressões) × 1.000 | Custo do leilão |
| CPC (link) | Gasto ÷ Cliques no link | Eficiência do criativo em gerar cliques |
| CTR (link) | (Cliques ÷ Impressões) × 100 | Relevância do criativo para o público |
| CPA | Gasto ÷ Conversões | Eficiência global da campanha |
| CPL | Gasto ÷ Leads | Eficiência em geração de contatos |
| ROAS | Valor de conversão ÷ Gasto | Retorno direto na plataforma |
| Frequência | Impressões ÷ Alcance | Saturação do público |
| Hook Rate | Visualizações 3s ÷ Impressões | Força do hook do vídeo |
| Hold Rate | Visualizações completas ÷ Visualizações 3s | Retenção ao longo do vídeo |
| ThruPlay | Vídeos assistidos 15s+ | Engajamento qualificado com vídeo |
| Custo/ThruPlay | Gasto ÷ ThruPlays | Eficiência de distribuição do vídeo |

---

## Benchmarks por Segmento (Brasil, referência 2024–2025)

> ⚠️ Esses números são referências — variam por nicho, sazonalidade, qualidade da conta e oferta.

### CPM (Custo por Mil Impressões)

| Segmento | CPM Médio |
|----------|-----------|
| E-commerce geral | R$ 15–30 |
| Infoproduto / educação | R$ 20–45 |
| Serviços locais (saúde, beleza) | R$ 12–25 |
| Imóveis | R$ 25–55 |
| SaaS / B2B | R$ 35–80 |
| Finanças / investimentos | R$ 40–100 |
| Alta temporada (Nov–Dez) | +30–60% acima da média |

### CTR (Taxa de Cliques — link)

| Desempenho | CTR |
|------------|-----|
| Abaixo da média | < 0,5% |
| Médio | 0,5–1% |
| Bom | 1–2% |
| Excelente | > 2% |

### CPA / CPL (referência relativa ao ticket)

| Ticket do Produto | CPA Saudável (estimativa) |
|-------------------|--------------------------|
| Até R$100 | Máximo 30–50% do ticket |
| R$100–500 | Máximo 15–25% do ticket |
| R$500–2.000 | Máximo 10–15% do ticket |
| Acima de R$2.000 | Máximo 5–10% do ticket |

**Regra prática:** Se o CPA for maior que 30% do preço de venda e a margem for padrão (40–60%), a campanha está no prejuízo ou no break-even. Calcule sempre com base na margem, não no ticket.

---

## Diagnóstico Completo — Árvore de Decisão

### O CPA está alto

```
CPA ALTO
│
├── CTR abaixo de 1%?
│   └── SIM → Problema no criativo (hook, ângulo, formato)
│       → Ação: Testar novos ganchos e conceitos
│
├── CTR ok (>1%) mas poucas conversões?
│   └── Conferir taxa de conversão da landing page
│       ├── Taxa < 2%? → Problema na LP (oferta, copy, velocidade, mobile)
│       │   → Ação: Revisar LP antes de alterar anúncio
│       └── Taxa ok (>2%)? → Problema no público
│           → Ação: Testar lookalike diferente ou segmentação nova
│
├── CPM muito alto?
│   ├── Público < 100k? → Ampliar segmentação
│   ├── Frequência > 3? → Fadiga criativa → renovar assets
│   └── Alta temporada? → Normal, aguardar ou ajustar lance
│
├── Fase de aprendizado?
│   └── SIM → Não julgue, aguarde 50 conversões ou 7 dias
│
└── Tudo parece normal mas CPA ainda alto?
    └── Checar qualidade da conversão (leads qualificados? compras reais?)
        e atribuição (comparar com CRM e GA4)
```

---

### O CTR está baixo

| Causa Provável | Diagnóstico | Solução |
|----------------|-------------|---------|
| Hook fraco | Vídeo: Hook Rate < 20% | Testar 3–5 hooks diferentes |
| Público errado | Alto CPM + baixo engajamento | Revisar segmentação |
| Fadiga | Frequência acima de 3 | Renovar criativo |
| Formato errado | Imagem quando deveria ser vídeo | Testar outros formatos |
| Mensagem genérica | Copy não fala especificamente com o público | Personalizar por ICP |

---

### O CPM está subindo

| Causa | Verificação | Ação |
|-------|-------------|------|
| Público pequeno | < 100k usuários | Ampliar segmentação |
| Concorrência alta | Período sazonal | Aguardar ou pausar |
| Baixa qualidade | Diagnóstico de relevância "abaixo da média" | Melhorar criativo |
| Sobreposição de públicos | Ferramenta de sobreposição | Excluir ou fundir conjuntos |
| Conta com baixo score | Muitos anúncios reprovados no histórico | Revisar e melhorar a conta |

---

### A frequência está alta

**Referência:**
- Público frio (prospecção): problema acima de 3–4
- Público morno (retargeting): tolerável até 5–7
- Público quente (carrinho/checkout): tolerável até 8–10

**Ações em ordem de prioridade:**
1. Adicionar novos criativos ao conjunto (sem pausar os atuais)
2. Expandir o público (aumentar tamanho ou adicionar segmento)
3. Pausar anúncios com piores taxas de engajamento relativo
4. Se a frequência for muito alta e o CPA ainda ok, é sinal de que o público está respondendo bem — considere antes de agir

---

## Framework de Otimização Semanal

### Segunda-feira — Revisão da semana anterior (15–20 min)

1. Compare gasto total vs. meta de orçamento (está dentro do planejado?)
2. Verifique CPA/CPL vs. meta — acima, dentro ou abaixo?
3. Liste os 3 melhores e os 3 piores anúncios (por CPA com gasto suficiente)
4. Verifique frequência de todos os conjuntos ativos
5. Identifique algum conjunto em fase de aprendizado (não mexa)

**Critério para pausar anúncio:**
- CPA acima de 2x a meta E gasto acima de 3x o CPA alvo E frequência não está alta (se frequência alta, pode ser fadiga — aguarde criativo novo)

### Quarta-feira — Ajustes táticos (10 min)

1. Aumente orçamento dos conjuntos com CPA 20%+ abaixo da meta (máximo +20–25%)
2. Pause anúncios ruins identificados na segunda (se ainda não foram pausados)
3. Verifique aprovação de novos anúncios criados

### Sexta-feira — Preparação da próxima semana (20 min)

1. Liste quais criativos estão com fadiga e precisam de renovação
2. Brainstorm de novos ângulos ou hooks para a próxima semana
3. Documente os aprendizados da semana (o que funcionou, o que não funcionou)
4. Planeje os testes da próxima semana (máximo 2–3 variáveis simultâneas)

---

## Teste A/B Estruturado

### O que Testar (por ordem de impacto)

1. **Conceito/Ângulo do criativo** (maior impacto — ex: dor vs. aspiração)
2. **Hook** (primeiros 3 segundos ou frase de abertura)
3. **Formato** (vídeo vs. imagem vs. carrossel)
4. **Público** (interesse vs. lookalike)
5. **Copy do texto principal**
6. **Headline**
7. **CTA**

### Como Fazer um Teste Válido

- Altere **apenas uma variável** por vez
- Garanta que cada variação receba orçamento suficiente (mínimo R$50–100 por variação)
- Aguarde **pelo menos 7 dias** antes de avaliar (dados de menos de 3 dias são instáveis)
- Compare pela métrica que importa para o objetivo (CPA, não CTR, se o objetivo é venda)
- Tamanho mínimo de amostra para confiança estatística: 30–50 conversões por variação

---

## Atribuição e Interpretação de Dados

### O Problema da Atribuição Inflada

O Meta atribui conversões a qualquer pessoa que clicou no anúncio nos últimos 7 dias OU visualizou nos últimos 1 dia. Isso significa que parte das "conversões" teria ocorrido mesmo sem o anúncio.

**Como verificar inflação:**
- Compare Conversões no Meta vs. Conversões no GA4 (canal Paid Social)
- Compare Conversões no Meta vs. Vendas no CRM
- Se Meta reporta 2–3x mais que GA4, a atribuição está inflada

### Visão Mais Honesta do ROAS

```
ROAS reportado pelo Meta: 4x
Receita real atribuível (via CRM): 2,5x
Outros custos (produto, operação, equipe): 40%
ROAS real líquido: ~1,5x
```

**Implicação:** ROAS de 3x no Meta pode ser lucrativo ou não — depende da margem.

### Janela de Atribuição Recomendada

Configure no nível da campanha:
- **Produto de compra impulsiva (e-commerce):** 1 dia após clique
- **Ciclo médio (7–14 dias):** 7 dias após clique
- **Alto ticket / B2B:** 28 dias após clique + 1 dia após visualização

---

## Relatório de Performance — Modelo Completo

```markdown
## Relatório Semanal — Meta Ads
**Período:** [DD/MM] a [DD/MM/AAAA]
**Responsável:** [Nome]

---

### Resumo Executivo

| Métrica | Realizado | Meta | Status |
|---------|-----------|------|--------|
| Investimento total | R$ | R$ | ✅/❌ |
| Conversões/Leads | | | ✅/❌ |
| CPA/CPL médio | R$ | R$ | ✅/❌ |
| ROAS (se e-commerce) | x | x | ✅/❌ |

---

### Top 3 Anúncios (Melhores)

1. [Nome] — CPA: R$X — Conversões: X — CTR: X%
2. [Nome] — CPA: R$X — Conversões: X — CTR: X%
3. [Nome] — CPA: R$X — Conversões: X — CTR: X%

### Bottom 3 Anúncios (Piores — ação tomada)

1. [Nome] — CPA: R$X — Ação: Pausado / Em teste
2. [Nome] — CPA: R$X — Ação: Pausado / Substituído
3. [Nome] — CPA: R$X — Ação: Aguardando mais dados

---

### Desempenho por Conjunto de Anúncios

| Conjunto | Gasto | CPA/CPL | Conversões | Frequência | Ação |
|----------|-------|---------|------------|------------|------|
| [Nome A] | R$ | R$ | | | Manter |
| [Nome B] | R$ | R$ | | | Aumentar orçamento |
| [Nome C] | R$ | R$ | | | Pausar |

---

### Aprendizados da Semana

**O que funcionou:**
- [insight 1]
- [insight 2]

**O que não funcionou:**
- [insight 1]

---

### Plano para Próxima Semana

- [ ] [Ação 1: ex. Criar 3 novas variações de hook]
- [ ] [Ação 2: ex. Testar público de lookalike 3%]
- [ ] [Ação 3: ex. Revisar LP com baixa taxa de conversão]
```

---

## Indicadores de Saúde da Conta

Use como checklist mensal:

| Indicador | Saudável | Atenção | Crítico |
|-----------|----------|---------|---------|
| CPA vs. meta | Dentro ou abaixo | 10–30% acima | > 30% acima |
| CTR (link) | > 1% | 0,5–1% | < 0,5% |
| Frequência (prospecção) | < 3 | 3–5 | > 5 |
| Taxa de conversão LP | > 3% | 1–3% | < 1% |
| Correspondência de eventos (CAPI) | > 7.0 | 5–7 | < 5 |
| % de anúncios ativos com dados | > 50% | 30–50% | < 30% |
| Fase de aprendizado (% de conjuntos) | < 20% | 20–50% | > 50% |
