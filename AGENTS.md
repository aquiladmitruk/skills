# Guia para Agentes de IA

Este documento fornece informações específicas para agentes de IA que utilizam estas skills.

## Como Usar Estas Skills

### Descoberta de Skills

1. **Leia o README.md** primeiro para entender o propósito geral do repositório
2. **Consulte a lista de skills disponíveis** na seção "Skills Disponíveis"
3. **Ative a skill apropriada** quando o usuário mencionar palavras-chave relacionadas

### Ativação de Skills

Uma skill deve ser ativada quando:
- O usuário menciona explicitamente a skill pelo nome
- O usuário descreve uma tarefa que corresponde à descrição da skill
- Palavras-chave na descrição da skill aparecem na solicitação do usuário

### Fluxo de Trabalho

```
1. Usuário faz uma solicitação
   ↓
2. Agente identifica palavras-chave
   ↓
3. Agente consulta descrições das skills
   ↓
4. Agente ativa a skill mais relevante
   ↓
5. Agente segue as instruções da skill
   ↓
6. Agente entrega o resultado
```

## Estrutura das Skills

Cada skill segue este padrão:

```markdown
---
name: nome-da-skill
description: O que a skill faz e quando usá-la
---

# Título da Skill

## Quando Usar Esta Skill
Critérios claros de ativação

## Instruções Passo a Passo
Passos específicos a seguir

## Exemplos
Casos de uso práticos

## Skills Relacionadas
Outras skills que podem ser úteis
```

## Divulgação Progressiva

As skills são carregadas progressivamente:

1. **Metadados** (~100 tokens): `name` e `description` carregados na inicialização
2. **Instruções** (<5000 tokens recomendado): Corpo completo do `SKILL.md` carregado quando ativado
3. **Recursos** (conforme necessário): Arquivos em `scripts/`, `references/`, `assets/` carregados apenas quando necessário

## Referências Entre Skills

Skills podem referenciar outras skills:
- Use caminhos relativos: `../outra-skill/SKILL.md`
- Mencione skills relacionadas na seção apropriada
- Evite referências circulares

## Arquivos Adicionais

### scripts/
Contém código executável que pode ser invocado:
```bash
scripts/nome-do-script.py --arg valor
```

### references/
Contém documentação adicional:
```markdown
Veja [referência detalhada](references/REFERENCE.md) para mais informações.
```

### assets/
Contém recursos estáticos:
```markdown
Use o template em [assets/template.txt](assets/template.txt)
```

## Boas Práticas para Agentes

1. **Sempre leia o SKILL.md completo** antes de executar a skill
2. **Siga as instruções na ordem** apresentada
3. **Consulte skills relacionadas** quando mencionadas
4. **Use scripts fornecidos** em vez de recriar funcionalidade
5. **Carregue referências** apenas quando necessário
6. **Forneça feedback claro** ao usuário sobre o que está fazendo

## Tratamento de Erros

Se uma skill não puder ser executada:
1. Informe o usuário claramente
2. Explique o motivo (dependências faltando, informações insuficientes, etc.)
3. Sugira alternativas ou próximos passos
4. Pergunte se o usuário quer tentar uma abordagem diferente

## Compatibilidade

Estas skills são compatíveis com:
- Claude Code
- OpenAI Codex
- Cursor
- Windsurf
- Qualquer agente que suporte a [especificação Agent Skills](https://agentskills.io/)

## Validação

Antes de usar uma skill, verifique:
- [ ] O arquivo SKILL.md existe e é válido
- [ ] O frontmatter YAML está correto
- [ ] As instruções são claras e executáveis
- [ ] Dependências necessárias estão disponíveis

## Feedback e Melhorias

Se você (agente) encontrar:
- Instruções ambíguas
- Passos faltando
- Erros na documentação
- Oportunidades de melhoria

Sugira ao usuário abrir uma issue ou contribuir com melhorias.

## Recursos

- [Especificação Agent Skills](https://agentskills.io/specification)
- [Documentação Completa](https://agentskills.io/)
- [Repositório de Referência](https://github.com/agentskills/agentskills)

---

**Nota para Agentes**: Este documento é atualizado conforme novas skills são adicionadas e melhores práticas são descobertas. Sempre consulte a versão mais recente.
