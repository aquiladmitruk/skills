# Agent Skills — Biblioteca de Skills para Agentes de IA

Repositório de **Agent Skills** prontas para uso com agentes de IA como Claude, Cursor, Windsurf e qualquer plataforma compatível com a [especificação Agent Skills](https://agentskills.io/specification).

Cada skill é um conjunto de instruções estruturadas que ensina um agente de IA a executar tarefas especializadas com profundidade e consistência — desde auxiliar iniciantes até servir de segunda opinião para especialistas.

---

## Skills Disponíveis

### 🎯 [media-buyer](skills/media-buyer/SKILL.md)
**Gestão de tráfego pago no Meta Ads (Facebook e Instagram)**

A skill mais completa sobre Meta Ads disponível neste repositório. Cobre desde a criação da primeira campanha do zero até estratégias avançadas de escala, diagnóstico de contas maduras e otimização de leilão.

**Ativa quando o usuário mencionar:** Meta Ads, Facebook Ads, Instagram Ads, tráfego pago, gestor de tráfego, CPA, CPL, ROAS, pixel da meta, lookalike, retargeting, escalar campanha, e muito mais.

**Inclui:**
- Guia passo a passo para iniciantes (Business Manager → primeira campanha)
- Glossário completo com +60 termos (CPA, CPL, CTR, CTO, CTA, ROAS, ROI, Pixel, Lookalike…)
- Todos os 9 objetivos de campanha do Meta Ads detalhados
- Estrutura de funil completo (topo, meio e fundo)
- Templates de copy e roteiros de vídeo
- Configuração de públicos: interesses, lookalike, personalizado, retargeting
- Pixel da Meta + API de Conversões (CAPI) + UTMs
- Estratégias avançadas: CBO, ABO, Advantage+, Cost Cap, Bid Cap, escala agressiva
- Framework de otimização semanal e diagnóstico de campanha
- Modelo de relatório de performance

---

## Como Usar

### Com Claude (Cowork / Claude Code)

As skills são carregadas automaticamente quando presentes no diretório do projeto. O agente identifica palavras-chave na conversa e ativa a skill correspondente.

```bash
# Clone o repositório na sua pasta de skills
git clone https://github.com/seu-usuario/seu-repositorio.git
```

### Com Outros Agentes

Qualquer agente compatível com a [especificação Agent Skills](https://agentskills.io/specification) pode usar este repositório. Aponte o agente para o diretório `skills/` e ele descobrirá as skills disponíveis automaticamente.

---

## Estrutura do Repositório

```
/
├── README.md              # Este arquivo
├── AGENTS.md              # Guia específico para agentes de IA
├── CONTRIBUTING.md        # Como contribuir com novas skills
├── VERSIONS.md            # Histórico de versões
├── LICENSE                # Licença MIT
└── skills/
    ├── media-buyer/       # Gestão de tráfego Meta Ads
    │   ├── SKILL.md
    │   └── references/
    │       ├── glossario.md
    │       ├── iniciante-passo-a-passo.md
    │       ├── publicos.md
    │       ├── criativos.md
    │       ├── copy-templates.md
    │       ├── pixel-e-rastreamento.md
    │       ├── metricas-e-otimizacao.md
    │       └── avancado-e-escala.md
    └── exemplo-skill/     # Template para novas skills
        └── SKILL.md
```

---

## Como Criar uma Nova Skill

1. Fork este repositório
2. Crie um diretório em `skills/` com o nome da sua skill
3. Adicione o arquivo `SKILL.md` seguindo o formato abaixo
4. Teste com um agente de IA
5. Abra um Pull Request

**Formato mínimo do `SKILL.md`:**

```markdown
---
name: nome-da-skill
description: O que a skill faz e quando deve ser ativada. Inclua palavras-chave específicas.
---

# Título da Skill

## Instruções
...
```

Consulte [CONTRIBUTING.md](CONTRIBUTING.md) para diretrizes completas e [exemplo-skill](skills/exemplo-skill/SKILL.md) como referência.

---

## Especificação

Este repositório segue a [especificação Agent Skills](https://agentskills.io/specification). As skills utilizam divulgação progressiva:

1. **Metadados** (`name` + `description`) — sempre em contexto, ~100 tokens
2. **Corpo do SKILL.md** — carregado quando a skill é ativada
3. **Arquivos de referência** (`references/`) — carregados conforme necessidade

---

## Versão

Veja [VERSIONS.md](VERSIONS.md) para o histórico de atualizações.

**Versão atual:** v1.1.0

---

## Licença

MIT — veja [LICENSE](LICENSE) para detalhes.
