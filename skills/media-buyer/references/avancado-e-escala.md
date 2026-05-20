# Estratégias Avançadas e Escala — Meta Ads

> Para quem já tem campanhas rodando e quer ir além: estruturas avançadas, escala agressiva, testes de incrementalidade e otimização de leilão.

---

## CBO vs. ABO — Quando Usar Cada Um

### ABO (Ad Set Budget Optimization — Orçamento por Conjunto)
Você define quanto cada conjunto de anúncios gasta por dia.

**Use ABO quando:**
- Está testando novos públicos ou criativos (controle total sobre quanto cada teste recebe)
- Tem públicos de tamanhos muito diferentes (o algoritmo tenderia a favorecer o maior)
- Quer garantir que um conjunto específico receba verba (ex: retargeting que você não quer sacrificar)
- Está na fase de testes e aprendizado

**Estrutura típica ABO:**
```
Campanha (sem orçamento)
├── Conjunto A — R$50/dia — Lookalike 1%
├── Conjunto B — R$50/dia — Interesse X
└── Conjunto C — R$30/dia — Retargeting 30d
```

---

### CBO (Campaign Budget Optimization — Orçamento por Campanha)
Você define o orçamento na campanha e o algoritmo distribui entre os conjuntos conforme o desempenho.

**Use CBO quando:**
- Já testou e identificou os melhores públicos
- Tem múltiplos conjuntos bem configurados e quer o algoritmo otimizar
- Está escalando campanhas maduras
- Quer menos gestão manual

**Estrutura típica CBO:**
```
Campanha — R$300/dia (CBO)
├── Conjunto A — Lookalike 1-2% (vencedor dos testes)
├── Conjunto B — Lookalike 3-5%
└── Conjunto C — Público Amplo
```

**Atenção com CBO:** Defina gastos mínimos por conjunto (no nível do conjunto) se não quiser que o algoritmo abandone um conjunto estratégico (ex: retargeting).

---

## Estrutura de Conta Madura (R$10k+/mês)

```
CONTA DE ANÚNCIOS
│
├── CAMPANHA ALWAYS-ON — Conversões (CBO)
│   ├── Conjuntos: Lookalike 1%, 3%, Público Amplo
│   └── Objetivo: vendas/leads contínuos
│
├── CAMPANHA RETARGETING — Conversões (ABO)
│   ├── Conjunto: Visitantes 7d (exceto compradores)
│   ├── Conjunto: Visitantes 30d (exceto 7d)
│   └── Conjunto: Leads frios (não compraram em 30d)
│
├── CAMPANHA TOPO — Reconhecimento/Vídeo (CBO)
│   └── Objetivo: alimentar pixel e criar audiências
│
├── CAMPANHA TESTE — ABO (isolado)
│   ├── Teste de novo criativo
│   ├── Teste de novo público
│   └── Teste de nova oferta
│
└── CAMPANHA ADVANTAGE+ SHOPPING (e-commerce)
    └── Combina prospecção + retargeting automaticamente
```

---

## Estratégias de Lance Avançadas

### 1. Menor Custo (sem limite)
- Padrão do Meta
- Algoritmo busca os resultados mais baratos
- Use na fase de aprendizado e no início

### 2. Cost Cap (Limite de Custo)
- Você define um custo médio alvo por resultado
- O algoritmo pode gastar mais ou menos por resultado individual, mas mantém a média
- Use quando tem um CPA/CPL alvo claro e histórico de dados (mínimo 50 conversões/semana)
- Se o Cost Cap for muito baixo, a entrega pode ser limitada — comece 20–30% acima do CPA atual

### 3. Bid Cap (Limite de Lance)
- Limita o quanto o Meta paga em cada leilão individual
- Mais restritivo: se o leilão exige mais, o anúncio não é exibido
- Use para controlar CPM e alcançar públicos específicos de forma eficiente
- Risco: pode limitar demais a entrega

### 4. ROAS Target (Meta de ROAS)
- Para e-commerce com catálogo
- Define o ROAS mínimo que o algoritmo deve buscar
- Requer histórico robusto de purchase events

### Progressão Recomendada
```
Menor Custo → (após 50+ conv/semana) → Cost Cap → (após estabilização) → ROAS Target
```

---

## Escala Agressiva — Playbook Completo

### Escala Vertical (Mais Dinheiro no Que Já Funciona)

**Regra de ouro:** Nunca aumente mais de 20–30% de uma vez.

**Frequência segura:**
- Aguarde 3–5 dias após cada aumento
- Se o CPA subir mais de 25%, estabilize antes de continuar
- Não escale durante a fase de aprendizado

**Por que não aumentar 100% de uma vez?**
O algoritmo recalibra quando o orçamento muda muito rápido — ele reinicia o aprendizado, o que geralmente piora os resultados temporariamente.

**Método alternativo para escala rápida:**
- Duplique o conjunto vencedor em uma nova campanha com orçamento maior
- O conjunto original continua rodando normalmente
- A cópia começa com orçamento mais alto desde o início

---

### Escala Horizontal (Mais Volume com Mais Conjuntos)

**Estratégia 1 — Variar o público, manter o criativo:**
```
Conjunto A (vencedor): Lookalike 1% compradores → R$100/dia
Conjunto B (novo):     Lookalike 3% compradores → R$50/dia
Conjunto C (novo):     Interesse amplo → R$50/dia
```

**Estratégia 2 — Variar o criativo, manter o público:**
```
Conjunto A: Lookalike 1% + Criativo 1 (vencedor)
Conjunto B: Lookalike 1% + Criativo 2 (novo ângulo)
Conjunto C: Lookalike 1% + Criativo 3 (novo formato)
```

**Estratégia 3 — Expandir para novos países/regiões**
- Se o produto permite, teste mercados adjacentes (ex: Portugal, países da América Latina)
- Crie conjuntos separados por país para análise isolada

---

## Advantage+ (Automatização Avançada do Meta)

### Advantage+ Shopping Campaign (ASC)
Campanha para e-commerce que combina prospecção e retargeting automaticamente. O algoritmo decide a proporção de cada um conforme o desempenho.

**Quando usar:** Contas com histórico de purchase events (mínimo 500+ compras nos últimos 60 dias). Recomendada para quem já tem campanhas de conversão funcionando.

**Configuração:**
- Defina um orçamento único
- Faça upload de todos os criativos (o algoritmo testa e otimiza)
- Você pode definir um percentual máximo para retargeting (ex: máximo 30% do budget)

**Resultado esperado:** Redução de CPA de 10–30% em contas com dados suficientes.

---

### Advantage+ Audience
Permite ao algoritmo expandir o público além da segmentação definida, se identificar pessoas mais propensas a converter fora do público original.

**Como usar:** Ative a opção "Advantage+ Audience" no conjunto de anúncios e forneça uma segmentação como "sugestão" (não como limitação). O algoritmo usa como ponto de partida, mas pode ir além.

**Quando é útil:** Quando você está com CPM alto em público fechado — o algoritmo pode encontrar conversões mais baratas em segmentos que você não havia considerado.

---

## Testes de Incrementalidade (Lift Tests)

### O que é

A atribuição padrão do Meta (por clique ou visualização) superestima o impacto dos anúncios — porque parte das conversões teria acontecido de qualquer forma (usuários que já iam comprar, independente do anúncio).

O Lift Test mede o impacto **incremental** real: quantas conversões a mais ocorreram por causa dos anúncios.

### Como Funciona

O Meta divide seu público em dois grupos aleatórios:
- **Grupo de teste:** recebe o anúncio
- **Grupo de controle:** não recebe o anúncio (vê algo neutro)

Após o período do teste, a diferença nas conversões entre os grupos é o "lift" — o impacto real.

### Quando Usar

- Quando a atribuição parece muito alta vs. dados do CRM/GA4
- Para justificar investimento em campanhas de awareness
- Para separar o impacto de campanhas de branding vs. performance
- Contas com R$20k+/mês de investimento (abaixo disso, o poder estatístico é baixo)

### Como Configurar

Business Manager → Gerenciador de Anúncios → Medição → Teste A/B → "Teste de Lift de Conversão"

---

## Análise de Leilão e Diagnóstico Avançado

### Por que o CPM sobe?

O CPM é determinado por um leilão em tempo real. Fatores que aumentam o CPM:
1. **Maior concorrência:** mais anunciantes disputando o mesmo público (Black Friday, Natal, eleições)
2. **Público pequeno:** menos oportunidades no leilão = mais caro
3. **Baixa qualidade do anúncio:** Meta penaliza anúncios com baixo engajamento relativo
4. **Histórico negativo da conta:** muitos anúncios reprovados, feedback negativo dos usuários
5. **iOS e limitações de privacidade:** redução de sinais = decisões menos precisas = ineficiência

### Índice de Qualidade do Anúncio

O Meta avalia cada anúncio com base em:
- **Qualidade:** percepção da qualidade do conteúdo
- **Taxa de Engajamento:** curtidas, comentários, compartilhamentos
- **Taxa de Conversão:** % de cliques que viraram conversão

Acesse: Gerenciador → coluna "Diagnóstico de Relevância do Anúncio"

Anúncios com avaliação "Abaixo da média" podem estar pagando 30–50% mais caro no leilão.

### Como Reduzir CPM Estruturalmente

1. Melhore a qualidade do criativo (testar até encontrar um com alta taxa de engajamento)
2. Remova anúncios com feedback negativo (oculte comentários negativos)
3. Expanda o público (mais volume = mais oportunidades no leilão)
4. Teste novos posicionamentos (Reels costuma ter CPM mais baixo que Feed)
5. Evite públicos muito sobrepostos (sua conta compete consigo mesma)

---

## Consolidação de Conta (Simplificação para Escala)

Um erro comum de contas avançadas: complexidade demais.

**Sinais de que sua conta está fragmentada:**
- Mais de 10 conjuntos de anúncios ativos com orçamento baixo
- Múltiplas campanhas com o mesmo objetivo e público sobreposto
- Muitos anúncios com poucas impressões (algoritmo não consegue testar)

**Como consolidar:**
- Reduza para 3–5 conjuntos principais por campanha
- Concentre o orçamento nos vencedores
- Use CBO para deixar o algoritmo distribuir
- Mantenha apenas 3–5 anúncios ativos por conjunto (os melhores performers)

**Resultado esperado:** Contas simplificadas geralmente têm CPA 15–25% menor que contas fragmentadas com o mesmo orçamento total.

---

## Automações e Regras Automáticas

Configure regras para que o Meta tome ações automáticas, liberando você de monitorar 24h:

### Regras Recomendadas

**1. Pausar anúncios com CPA muito alto:**
- Condição: CPA > 2x a meta AND Gasto > R$50
- Ação: Pausar o anúncio
- Frequência: Diária

**2. Aumentar orçamento de conjuntos com bom CPA:**
- Condição: CPA < meta × 0,8 AND Gasto > R$100 AND período de 3 dias
- Ação: Aumentar orçamento em 20%
- Frequência: A cada 3 dias

**3. Alerta de frequência alta:**
- Condição: Frequência > 4
- Ação: Notificar por e-mail
- Frequência: Diária

**Como configurar:** Gerenciador de Anúncios → menu lateral → "Regras Automáticas"

---

## Segunda Opinião — Checklist para Contas Existentes

Use este checklist quando o usuário pede revisão de uma conta ativa:

### Estrutura
- [ ] Campanha tem objetivo correto para a meta de negócio?
- [ ] Estrutura é CBO ou ABO? Faz sentido para o estágio da conta?
- [ ] Existem conjuntos com orçamento muito baixo para aprender (menos de R$20/dia)?
- [ ] Há sobreposição de públicos entre conjuntos?
- [ ] Número de campanhas ativas é gerenciável?

### Rastreamento
- [ ] Pixel disparando corretamente?
- [ ] Evento de otimização correto (Purchase, Lead, etc.)?
- [ ] API de Conversões configurada?
- [ ] Taxa de correspondência de eventos acima de 6.0?
- [ ] UTMs em todos os links?

### Públicos
- [ ] Exclusões de clientes ativos configuradas?
- [ ] Lookalike baseado em compradores (não leads)?
- [ ] Públicos de retargeting segmentados por janela de tempo?
- [ ] Algum público abaixo de 50k? (Pode estar limitando a entrega)

### Criativos
- [ ] Cada conjunto tem pelo menos 3 variações?
- [ ] Existe algum criativo com frequência acima de 3?
- [ ] Os hooks estão sendo testados?
- [ ] Há renovação de criativos nos últimos 30 dias?

### Métricas
- [ ] CPA/CPL dentro da meta?
- [ ] CTR acima de 1%?
- [ ] Taxa de conversão da landing page acima de 2%?
- [ ] CPM está dentro do benchmark do nicho?
- [ ] Frequência abaixo de 3–4?

### Resultado do diagnóstico
Após checar, priorize as correções por impacto:
1. Rastreamento quebrado → corrija antes de qualquer outra coisa
2. CPA muito alto → diagnóstico de LP vs. criativo vs. público
3. Fadiga criativa → renovação imediata de assets
4. Estrutura fragmentada → consolidação
5. Estratégia de lance desalinhada com estágio da conta → ajuste
