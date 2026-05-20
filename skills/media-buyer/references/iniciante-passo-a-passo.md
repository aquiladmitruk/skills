# Guia do Iniciante — Do Zero à Primeira Campanha no Meta Ads

> Este guia foi escrito para quem nunca anunciou no Meta ou está começando do zero. Cada etapa é explicada de forma simples, sem pressupor conhecimento prévio.

---

## O que você vai precisar

Antes de começar, tenha em mãos:
- Uma conta pessoal no Facebook (real, não falsa — o Meta verifica)
- Uma Página do Facebook para o seu negócio (não pode anunciar por perfil pessoal)
- Um perfil no Instagram (opcional, mas recomendado)
- Um site ou página de destino (para campanhas de tráfego e conversão)
- Um cartão de crédito ou débito para pagar os anúncios
- Pelo menos R$300–500 de verba para os primeiros testes

---

## Passo 1 — Criar o Business Manager (Meta Business Suite)

O Business Manager é o "escritório central" onde você gerencia tudo: páginas, contas de anúncios, Pixel e equipe.

1. Acesse: **business.facebook.com**
2. Clique em "Criar Conta"
3. Preencha: nome do negócio, seu nome e e-mail comercial
4. Confirme o e-mail recebido
5. Dentro do Business Manager:
   - Vá em "Páginas" → Adicione sua Página do Facebook
   - Vá em "Contas de Anúncios" → Crie uma nova conta de anúncios
   - Dê um nome à conta, selecione o país (Brasil) e a moeda (BRL)

**Por que criar o Business Manager?**
Sem ele, você anuncia pela conta pessoal. Isso é arriscado: se sua conta pessoal for bloqueada, você perde tudo. O Business Manager separa o profissional do pessoal e permite gerenciar múltiplos clientes/contas.

---

## Passo 2 — Instalar o Pixel da Meta no seu Site

O Pixel é um código que você coloca no seu site para rastrear as visitas e ações dos usuários. Sem ele, o algoritmo do Meta "atira no escuro".

### Como criar o Pixel:
1. Dentro do Business Manager, vá em "Fontes de Dados" → "Pixels"
2. Clique em "Adicionar" → dê um nome (ex: "Pixel [Nome da Empresa]")
3. Escolha como instalar:
   - **Manualmente:** copie o código e cole entre as tags `<head>` de todas as páginas do site
   - **Via parceiro:** se usa WordPress, clique em "Usar uma Integração de Parceiro" → escolha "WordPress" e instale o plugin oficial
   - **Via Google Tag Manager:** adicione via tag no GTM (recomendado para quem usa GTM)

### Como verificar se está funcionando:
1. Instale a extensão "Meta Pixel Helper" no Chrome
2. Acesse seu site
3. Clique no ícone da extensão — ela mostrará se o Pixel está ativo e quais eventos estão disparando

### Evento mínimo que você precisa configurar:
- **PageView** (automático com a instalação base)
- **Lead** (na página de confirmação de cadastro) OU
- **Purchase** (na página de confirmação de compra)

---

## Passo 3 — Entender o Gerenciador de Anúncios

Acesse: **business.facebook.com/adsmanager**

A interface tem 3 abas principais:
- **Campanhas:** visão geral de todas as suas campanhas (nível mais alto)
- **Conjuntos de Anúncios:** onde você define público e orçamento
- **Anúncios:** onde você vê e gerencia os criativos

**A hierarquia é sempre:**
```
Campanha → Conjunto de Anúncios → Anúncio
```

---

## Passo 4 — Criar sua Primeira Campanha

### Qual objetivo escolher como iniciante?

Se você tem site mas sem histórico de conversões → **Tráfego** (opção mais segura para começar)
Se quer capturar e-mails/telefones → **Geração de Cadastros**
Se quer vender diretamente → **Vendas** (mas precisa do Pixel configurado)

Para este guia, vamos usar **Tráfego** como exemplo.

---

### Configuração da Campanha (Nível 1)

1. Clique em "Criar" no Gerenciador
2. Selecione o objetivo: **Tráfego**
3. Dê um nome: ex. `TRAFEGO_Blog_Artigo-X_Mai25`
4. Orçamento da campanha (CBO): ative se quiser que o Meta distribua o orçamento automaticamente entre conjuntos. Para iniciantes com 1 conjunto, deixe desativado.
5. Clique em "Próximo"

---

### Configuração do Conjunto de Anúncios (Nível 2)

**Conversão:** Selecione "Site"

**Orçamento:**
- Diário: quanto você quer gastar por dia (ex: R$20/dia)
- Recomendado para iniciantes: orçamento diário (mais previsível)

**Público:**

*Localização:* escolha onde estão seus clientes (cidade, estado ou Brasil)

*Idade e gênero:* só restrinja se realmente necessário (ex: produto exclusivo para mulheres acima de 35). Quanto mais você restringe, mais caro fica.

*Segmentação detalhada (Interesses):*
- Digite interesses relacionados ao seu produto/nicho
- Exemplo para academia: "musculação", "fitness", "alimentação saudável", "academia"
- Tamanho ideal para começar: 300k a 2 milhões de pessoas

*Dica iniciante:* O Meta cada vez mais recomenda público amplo (sem interesses), pois o algoritmo já sabe quem tem mais chance de converter. Teste as duas abordagens.

**Posicionamentos:**
- Selecione "Posicionamentos Advantage+" (automático) — o Meta decide onde exibir para ter melhor resultado
- Se quiser controlar: "Posicionamentos Manuais" → selecione Feed do Facebook e Feed do Instagram como ponto de partida

**Dê um nome ao conjunto:** ex. `TRAFEGO_Interesse-Fitness_Mai25`

---

### Criação do Anúncio (Nível 3)

**Identidade:** selecione sua Página do Facebook e perfil do Instagram

**Formato:**
- Imagem única: mais simples, bom para começar
- Vídeo: mais engajamento, mas exige produção
- Carrossel: múltiplas imagens, bom para produtos

**Mídia:** faça upload da imagem ou vídeo
- Imagem: mínimo 1080x1080 pixels, formato JPG ou PNG
- Fique no mínimo de texto na imagem (menos de 20% da área)

**Texto principal:** O corpo do texto que aparece acima da imagem. Comece com o problema ou benefício. Exemplos:
- "Cansado de [problema]? Descubra como [solução] em [tempo]."
- "Mais de [X] pessoas já conseguiram [resultado] com [produto]."

**Título:** Texto em negrito abaixo da imagem. Seja direto: "[Benefício principal]" ou "[Oferta]".

**CTA (Botão):** escolha o botão mais adequado:
- "Saiba Mais" → conteúdo informativo
- "Comprar Agora" → produto para venda
- "Inscrever-se" → cadastro/lead
- "Enviar Mensagem" → WhatsApp/Messenger

**URL de destino:** cole o link da página para onde o anúncio deve levar

**Dê um nome ao anúncio:** ex. `TRAFEGO_Imagem-Banner-X_Mai25`

---

## Passo 5 — Publicar e Aguardar Aprovação

Clique em "Publicar". O Meta analisa o anúncio antes de veicular — geralmente leva de minutos a 24 horas.

**O anúncio pode ser reprovado se:**
- Contiver promessas exageradas ("ganhe R$10.000 em 7 dias")
- Mencionar características pessoais do usuário ("Você está acima do peso?")
- Usar imagens de antes/depois de forma sensacionalista
- Violar políticas de setores restritos (finanças, saúde, política)

---

## Passo 6 — Monitorar os Primeiros Resultados

**Aguarde pelo menos 3–5 dias** antes de qualquer julgamento. O algoritmo precisa de tempo para aprender.

**Métricas para acompanhar como iniciante:**

| Métrica | O que significa | Como checar |
|---------|-----------------|-------------|
| Alcance | Quantas pessoas viram | Gerenciador → Coluna Alcance |
| Cliques no link | Quantas pessoas clicaram | Gerenciador → Cliques no link |
| CTR | % que clicou vs. viu | Gerenciador → CTR (link) |
| CPM | Custo por 1.000 visualizações | Gerenciador → CPM |
| CPC | Custo por clique | Gerenciador → CPC |
| Valor gasto | Total investido | Gerenciador → Valor usado |

**O que fazer com esses dados:**
- CTR abaixo de 0,5%: o criativo não está chamando atenção → teste novo texto ou imagem
- CPM muito alto para o seu orçamento: o público pode estar muito concorrido → tente ampliar
- Cliques mas sem conversão na página: o problema está na landing page → revise o conteúdo da página

---

## Erros Comuns de Iniciantes

**1. Investir R$5–R$10/dia esperando resultado imediato**
O algoritmo precisa de dados. Com R$5/dia, você gera poucos dados. Prefira R$20–50/dia por 7–14 dias de teste mesmo que por um período curto.

**2. Pausar o anúncio a cada dia ruim**
Desempenho oscila naturalmente. Pausar e reativar reinicia o aprendizado. Dê pelo menos 5–7 dias contínuos antes de intervir.

**3. Testar muita coisa ao mesmo tempo**
Se você muda público E criativo E orçamento de uma vez, não sabe o que causou a mudança. Altere uma variável por vez.

**4. Não ter uma boa página de destino**
O anúncio leva as pessoas até a porta. Quem vende é a landing page. Invista tanto no anúncio quanto na página.

**5. Segmentar demais**
Público muito pequeno (menos de 50k) ou com muitas restrições aumenta o CPM e dificulta o aprendizado. Comece mais amplo.

**6. Ignorar o mobile**
Mais de 80% dos acessos são pelo celular. Verifique sempre como seu anúncio e sua página de destino aparecem no mobile antes de publicar.

---

## Checklist Antes de Publicar (Iniciante)

- [ ] Business Manager criado e página associada
- [ ] Pixel instalado e disparando PageView
- [ ] Evento de conversão configurado e testado
- [ ] Orçamento definido (mínimo R$20/dia recomendado)
- [ ] Público com pelo menos 200k pessoas
- [ ] Imagem/vídeo com boa qualidade e menos de 20% de texto
- [ ] Texto principal claro com benefício ou problema
- [ ] CTA do botão correto para o objetivo
- [ ] URL de destino funcionando e carregando rápido no mobile
- [ ] Anúncio nomeado com padrão consistente

---

## Próximos Passos Após as Primeiras Campanhas

1. **Entenda os resultados** com o Glossário: [glossario.md](glossario.md)
2. **Aprenda a criar públicos melhores:** [publicos.md](publicos.md)
3. **Melhore seus criativos:** [criativos.md](criativos.md)
4. **Otimize com dados:** [metricas-e-otimizacao.md](metricas-e-otimizacao.md)
5. **Quando estiver pronto para escalar:** [avancado-e-escala.md](avancado-e-escala.md)
