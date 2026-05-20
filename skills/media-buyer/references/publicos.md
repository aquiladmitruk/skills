# Guia Completo de Públicos — Meta Ads

---

## Tipos de Público — Visão Geral

| Tipo | Temperatura | Quando Usar | Tamanho Ideal |
|------|-------------|-------------|---------------|
| Interesse/Comportamento | Frio | Sem histórico de dados | 300k–5M |
| Lookalike 1–3% | Frio-Morno | Com base de clientes | 200k–3M |
| Lookalike 5–10% | Frio | Escala, mais alcance | 1M–10M |
| Público Amplo | Frio | Contas maduras com Pixel | 3M+ |
| Público Personalizado (site) | Morno | Com Pixel ativo | 10k–500k |
| Público Personalizado (lista) | Morno | Com base de clientes | 1k–1M |
| Público de Engajamento | Morno | Com atividade na página | 10k–500k |
| Retargeting de fundo | Quente | Alta intenção | 5k–100k |

---

## 1. Público por Interesse e Comportamento

### Como Funciona
O Meta agrupa usuários por interesses inferidos com base em: páginas que curtiu, posts com que interagiu, sites visitados, apps usados, compras realizadas.

### Boas Práticas

**Tamanho ideal:** 300k a 3 milhões (equilíbrio entre alcance e relevância).

**Pilha de interesses (OR):** Interesses dentro do mesmo campo de segmentação funcionam como "OU" — a pessoa precisa ter pelo menos um. Use para ampliar o público.

**Restrição de interesses (AND):** Clicar em "Restringir Público" e adicionar um segundo campo funciona como "E" — a pessoa precisa ter os dois interesses. Use para refinar qualidade (mas reduz tamanho).

**Interesses que geralmente performam bem:**
- Concorrentes diretos (quando disponíveis)
- Comportamentos de compra online ("Compradores engajados")
- Eventos de vida relevantes (casamento recente, filho recém-nascido, mudança recente)
- Interesses específicos do nicho + interesses de um nível acima

**Exemplo prático (curso de marketing digital):**
```
Interesses (OR): Marketing Digital, Facebook Ads, Google Ads, 
                 Empreendedorismo, Negócios Online
Comportamento:   Compradores engajados
Faixa etária:    25–45 anos
```

---

## 2. Lookalike (Público Semelhante)

### Como Funciona
O algoritmo analisa as características dos usuários na sua base e encontra pessoas semelhantes que ainda não te conhecem.

### Criando um Lookalike de Qualidade

**Regra de ouro:** A qualidade do lookalike depende diretamente da qualidade da base.

**Prioridade de base (melhor ao pior):**
1. Clientes por LTV (valor de vida) alto
2. Compradores (qualquer valor)
3. Leads qualificados que viraram clientes
4. Visitantes de checkout
5. Leads frios
6. Visitantes do site (muito amplo — evite)

**Tamanho mínimo recomendado da base:** 1.000 registros (mais é melhor)
**Tamanho ideal:** 5.000–50.000 para melhor correspondência

### Percentuais e Quando Usar

| Percentual | Característica | Melhor Para |
|------------|---------------|-------------|
| 1% | Mais parecido com a base, menor alcance | Conversões, fundo de funil |
| 1–3% | Equilíbrio qualidade/volume | Campanhas principais |
| 3–5% | Mais alcance, menos preciso | Escala e topo de funil |
| 5–10% | Volume alto, qualidade menor | Awareness, remarketing amplo |

**Estratégia de teste:** Crie conjuntos separados para 1%, 3% e 5% e compare o CPA após 7 dias.

**Sempre exclua a base de origem do lookalike** para evitar mostrar anúncios para quem já é cliente.

---

## 3. Público Personalizado (Custom Audience)

### a) Público do Site (baseado no Pixel)

Cria públicos de quem visitou seu site. Requer Pixel instalado e tráfego ativo.

**Configuração por janela de tempo:**

| Público | Janela | Uso |
|---------|--------|-----|
| Todos visitantes | 180 dias | Lookalike de qualidade |
| Visitantes 30 dias | 30 dias | Retargeting morno |
| Visitantes 7 dias | 7 dias | Retargeting quente |
| Visitou /produto | 14 dias | Alta intenção |
| Visitou /checkout | 7 dias | Mais quente possível |
| Evento Lead | 30 dias | Leads não convertidos |

**Criando público de visitantes de página específica:**
- URL contém: "/produto" ou "/planos" ou "/checkout"
- Exclua: "/obrigado" ou "/confirmacao" (quem já converteu)

### b) Público de Lista (CRM)

Upload de lista de e-mails, telefones ou IDs do Facebook para encontrar os usuários na plataforma.

**Taxa de correspondência típica:**
- E-mail: 40–60%
- Telefone com DDD: 50–70%
- Ambos combinados: 60–80%

**Prepare a lista corretamente:**
- E-mails em minúsculo
- Telefones com código do país (+55) e DDD, sem espaços ou caracteres especiais
- Formato CSV ou TXT, uma entrada por linha

**Usos estratégicos:**
- Fazer lookalike a partir dos melhores clientes
- Excluir clientes ativos das campanhas de prospecção
- Retargeting de leads frios (não compraram)
- Upsell/cross-sell para clientes existentes

### c) Público de Engajamento

Pessoas que interagiram com seus conteúdos no Meta.

| Tipo de Engajamento | Configuração |
|---------------------|-------------|
| Interagiu com página | "Pessoas que interagiram com a sua Página" — 30/60/90/365 dias |
| Assistiu vídeo 25% | Visualizações de vídeo — 25% |
| Assistiu vídeo 50% | Visualizações de vídeo — 50% (morno) |
| Assistiu vídeo 95% | Visualizações de vídeo — 95% (muito quente) |
| Abriu formulário | Formulário de leads — Abriu mas não enviou (retargeting) |
| Enviou formulário | Formulário de leads — Enviou (nutrição pós-lead) |
| Mensagem no Instagram | Enviou mensagem via DM |

**Estratégia de vídeo para retargeting barato:**
1. Rode campanha de Visualizações de Vídeo com CPM baixo (topo de funil)
2. Crie público personalizado de quem assistiu 50% ou 75%
3. Faça retargeting desse público com oferta direta
4. CPA final geralmente 40–60% menor que conversão direto para frio

---

## 4. Público Amplo (sem Segmentação Detalhada)

### Quando Usar
Contas com histórico robusto de conversões (500+ eventos de conversão nos últimos 30 dias). O algoritmo já aprendeu quem converte e não precisa de segmentação para encontrar.

### Como Configurar
- Localização + faixa etária + gênero (se relevante para o produto)
- Nenhum interesse ou comportamento
- Deixe "Vantagem de Público Detalhado" ativada (Advantage Detailed Targeting)

### Por Que Funciona
O Pixel acumulou dados suficientes para o algoritmo identificar padrões comportamentais dos compradores — ele otimiza para esses perfis sem precisar de restrições manuais. Forçar segmentação pode na verdade limitar o alcance de boas oportunidades.

---

## 5. Exclusões — Configuração Essencial

Exclusões mal configuradas desperdiçam verba mostrando anúncios para as pessoas erradas.

### Exclusões Obrigatórias

| O Que Excluir | Tipo | Janela | Motivo |
|---------------|------|--------|--------|
| Clientes atuais | Lista ou evento Purchase | Permanente / 180d | Não gastar com quem já comprou |
| Conversores recentes | Evento de conversão | 7–14 dias | Evitar anúncio logo após compra |
| Leads recentes (campanha ativa) | Evento Lead | 7 dias | Não saturar quem acabou de entrar no funil |
| Visitantes de páginas irrelevantes | URL | Permanente | Carreiras, política de privacidade, suporte |

### Como Adicionar Exclusões
No nível do Conjunto de Anúncios → Seção "Públicos" → "Excluir" → selecione o público personalizado

---

## 6. Sobreposição de Públicos

### O Problema
Quando dois conjuntos têm o mesmo público (ou sobreposição alta), eles competem entre si no leilão — aumentando CPM de ambos sem benefício.

### Como Verificar
Gerenciador de Anúncios → Públicos → Selecionar dois públicos → Ações → "Mostrar Sobreposição de Público"

**Sobreposição acima de 20–30%: tome ação.**

### Como Resolver
1. **Fundir os conjuntos** em um único
2. **Exclusão mútua:** no conjunto A, exclua o público do conjunto B e vice-versa
3. **Usar CBO** e deixar o algoritmo decidir qual entrega (ele deduplicará automaticamente)

---

## 7. Estratégia Completa de Públicos por Funil

### Topo (Frio)
```
Conjunto 1: Interesse [nicho principal] — 500k a 2M
Conjunto 2: Lookalike 1-3% de compradores
Conjunto 3: Lookalike 5-10% (escala)
Conjunto 4: Público Amplo (contas maduras)

Exclusões: Clientes, Leads últimos 30d, Visitantes site 30d
```

### Meio (Morno)
```
Conjunto 1: Visitantes do site últimos 30d (exceto 7d)
Conjunto 2: Engajamento com página 90d
Conjunto 3: Assistiu 50%+ do vídeo últimos 60d

Exclusões: Clientes, Leads últimos 7d
```

### Fundo (Quente)
```
Conjunto 1: Visitou página de produto últimos 7d
Conjunto 2: Iniciou checkout / adicionou ao carrinho últimos 7d
Conjunto 3: Leads não convertidos últimos 30d

Exclusões: Compradores últimos 30d
```

---

## 8. Dicas Avançadas de Público

**Stacking de lookalikes:**
Crie lookalikes de diferentes bases e coloque em conjuntos separados dentro de um CBO. O algoritmo descobre qual base gera os melhores lookalikes em tempo real.

**Lookalike de valor (Value-Based Lookalike):**
Ao criar o lookalike, em vez de só enviar a lista, inclua uma coluna de "valor" (LTV ou valor médio de compra por cliente). O Meta usará essa informação para priorizar pessoas parecidas com seus clientes de maior valor — não apenas com clientes genéricos.

**Retargeting por engajamento negativo:**
Crie um público de pessoas que clicaram em "Ocultar anúncio" ou deram feedback negativo. Exclua esse público de todas as campanhas. Isso melhora o índice de qualidade e reduz CPM.

**Teste de público neutro:**
Periodicamente, teste seu melhor criativo em um público totalmente novo (diferente segmentação) para descobrir novos segmentos rentáveis que você não havia explorado.
