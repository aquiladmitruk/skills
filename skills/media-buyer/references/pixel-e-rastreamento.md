# Pixel da Meta e Rastreamento — Guia Completo

## O que é o Pixel da Meta

O Pixel é um código JavaScript instalado no seu site que:
- Registra visitas e comportamentos dos usuários
- Alimenta o algoritmo para otimizar para quem tem mais chance de converter
- Permite criar públicos personalizados (remarketing)
- Habilita o uso de lookalikes baseados em comportamento real

Sem o Pixel funcionando, o algoritmo "atira no escuro".

---

## Instalação do Pixel

### Método 1 — Instalação Direta no Código

Adicione o código base entre as tags `<head>` do seu site:

```html
<!-- Meta Pixel Code -->
<script>
!function(f,b,e,v,n,t,s)
{if(f.fbq)return;n=f.fbq=function(){n.callMethod?
n.callMethod.apply(n,arguments):n.queue.push(arguments)};
if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
n.queue=[];t=b.createElement(e);t.async=!0;
t.src=v;s=b.getElementsByTagName(e)[0];
s.parentNode.insertBefore(t,s)}(window, document,'script',
'https://connect.facebook.net/en_US/fbevents.js');
fbq('init', 'SEU_PIXEL_ID');
fbq('track', 'PageView');
</script>
<!-- End Meta Pixel Code -->
```

### Método 2 — Via Google Tag Manager (recomendado)

1. Acesse o GTM → Nova Tag → Meta Pixel
2. Insira o ID do Pixel
3. Configure gatilho: "All Pages" para PageView
4. Publique

### Método 3 — Via Plugin (WordPress/Shopify)

- WordPress: Plugin oficial "Meta Pixel for WordPress"
- Shopify: Configurações → Canais de vendas → Facebook/Instagram

---

## Eventos Essenciais por Tipo de Negócio

### E-commerce

| Evento | Quando Disparar |
|--------|-----------------|
| PageView | Toda página (automático com instalação base) |
| ViewContent | Página de produto |
| AddToCart | Botão "Adicionar ao carrinho" |
| InitiateCheckout | Início do checkout |
| AddPaymentInfo | Inserção de dados de pagamento |
| Purchase | Página de confirmação de pedido |

**Código de exemplo — Purchase:**
```javascript
fbq('track', 'Purchase', {
  value: 99.90,
  currency: 'BRL',
  content_ids: ['SKU123'],
  content_type: 'product'
});
```

---

### Infoproduto / Serviço

| Evento | Quando Disparar |
|--------|-----------------|
| PageView | Todas as páginas |
| Lead | Preenchimento de formulário ou cadastro |
| CompleteRegistration | Confirmação de cadastro |
| Purchase | Confirmação de compra |

---

### Geração de Leads

| Evento | Quando Disparar |
|--------|-----------------|
| PageView | Página de captura |
| Lead | Submissão do formulário |

---

## API de Conversões (CAPI)

A API de Conversões envia eventos diretamente do servidor para a Meta, sem depender do navegador. Isso é essencial porque:

- Bloqueadores de anúncios e iOS 14.5+ impedem o pixel de disparar via browser
- CAPI melhora a qualidade dos dados em 20–40%
- Reduz CPL e CPA ao alimentar o algoritmo com dados mais precisos

**Configuração recomendada:** Pixel no browser + CAPI (configuração dupla com deduplicação).

**Como configurar:** Gerenciador de Eventos → Configurações → API de Conversões → Parceiro de integração (Shopify, WordPress, GTM, etc.)

---

## UTM Parameters — Rastreamento de Links

Use UTMs em todos os links para rastrear no Google Analytics 4 e cruzar com dados do Gerenciador.

### Estrutura Padrão

```
https://seusite.com/pagina?utm_source=facebook&utm_medium=paid&utm_campaign=NOME_CAMPANHA&utm_content=NOME_CRIATIVO&utm_term=PUBLICO
```

### Variáveis Dinâmicas do Meta (auto-preenchimento)

```
utm_campaign={{campaign.name}}
utm_content={{adset.name}}
utm_term={{ad.name}}
```

Use essas variáveis no campo URL do anúncio para preenchimento automático.

---

## Verificação e Diagnóstico

### Ferramentas

- **Meta Pixel Helper** (extensão Chrome): verifica se o pixel está disparando corretamente
- **Gerenciador de Eventos** (Meta Business): veja eventos em tempo real
- **Teste de Eventos**: em Gerenciador de Eventos → Detalhes do Dataset → Testar Eventos

### Checklist de Diagnóstico

- [ ] PageView disparando em todas as páginas?
- [ ] Evento de conversão principal disparando na página certa?
- [ ] Sem eventos duplicados (ex: Purchase disparando 2x)?
- [ ] Valores corretos sendo enviados com Purchase?
- [ ] API de Conversões configurada e deduplicando?
- [ ] UTMs chegando no GA4?

---

## Janela de Atribuição

Configure a janela de atribuição conforme o ciclo de venda:

| Ciclo de Venda | Janela Recomendada |
|----------------|-------------------|
| Compra por impulso (ex: e-commerce) | 1 dia após clique |
| Decisão curta (2–7 dias) | 7 dias após clique |
| Ciclo médio (1–4 semanas) | 28 dias após clique |
| Alto valor (B2B, imóveis) | 28 dias clique + visão |

**Atenção:** A atribuição da Meta é inflada. Compare sempre com GA4 e o CRM para ter uma visão realista do resultado.
