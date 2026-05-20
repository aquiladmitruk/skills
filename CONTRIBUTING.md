# Guia de Contribuição

Obrigado por considerar contribuir para este projeto! Este documento fornece diretrizes para adicionar ou melhorar skills.

## Como Contribuir

### Reportando Bugs ou Sugerindo Melhorias

1. Verifique se já existe uma issue sobre o tópico
2. Abra uma nova issue com uma descrição clara
3. Inclua exemplos quando possível

### Adicionando uma Nova Skill

1. Fork o repositório
2. Crie uma branch para sua skill: `git checkout -b skill/nome-da-skill`
3. Crie um diretório em `skills/` com o nome da skill
4. Adicione o arquivo `SKILL.md` seguindo a especificação
5. Teste a skill com um agente de IA
6. Faça commit das mudanças
7. Abra um Pull Request

## Estrutura de uma Skill

Cada skill deve seguir a [especificação Agent Skills](https://agentskills.io/specification):

```
skills/
└── nome-da-skill/
    ├── SKILL.md          # Obrigatório: metadados + instruções
    ├── scripts/          # Opcional: código executável
    ├── references/       # Opcional: documentação adicional
    └── assets/           # Opcional: templates, recursos
```

## Formato do SKILL.md

O arquivo `SKILL.md` deve conter frontmatter YAML seguido de conteúdo Markdown:

```markdown
---
name: nome-da-skill
description: Uma descrição clara do que a skill faz e quando usá-la. Inclua palavras-chave específicas que ajudem agentes a identificar tarefas relevantes.
license: MIT
metadata:
  author: seu-nome
  version: "1.0"
---

# Nome da Skill

## Quando Usar Esta Skill

Descreva claramente quando esta skill deve ser ativada.

## Instruções Passo a Passo

1. Primeiro passo
2. Segundo passo
3. Terceiro passo

## Exemplos

Forneça exemplos práticos de uso.

## Skills Relacionadas

Liste outras skills que se relacionam com esta.

## Recursos Adicionais

Links para documentação ou referências úteis.
```

## Regras para o Campo `name`

- Deve ter 1-64 caracteres
- Apenas letras minúsculas, números e hífens
- Não pode começar ou terminar com hífen
- Não pode conter hífens consecutivos
- Deve corresponder ao nome do diretório pai

## Regras para o Campo `description`

- Deve ter 1-1024 caracteres
- Deve descrever o que a skill faz E quando usá-la
- Deve incluir palavras-chave específicas para ajudar agentes a identificar tarefas relevantes

## Boas Práticas

1. **Seja Específico**: Instruções claras e específicas funcionam melhor que descrições vagas
2. **Inclua Exemplos**: Mostre entradas e saídas esperadas
3. **Mantenha Conciso**: O SKILL.md principal deve ter menos de 500 linhas
4. **Use Divulgação Progressiva**: Mova documentação detalhada para arquivos separados em `references/`
5. **Teste Completamente**: Teste sua skill com diferentes agentes de IA antes de submeter
6. **Documente Dependências**: Se sua skill requer ferramentas específicas, documente no campo `compatibility`

## Validação

Valide sua skill antes de submeter:

```bash
skills-ref validate ./skills/nome-da-skill
```

## Processo de Review

1. Todas as contribuições passam por code review
2. As skills devem seguir a especificação Agent Skills
3. As skills devem ser testadas e funcionais
4. A documentação deve estar clara e completa

## Código de Conduta

- Seja respeitoso e construtivo
- Foque em melhorar as skills
- Ajude outros contribuidores
- Mantenha discussões profissionais

## Dúvidas?

Abra uma issue ou entre em contato através do repositório.

Obrigado por contribuir! 🎉
