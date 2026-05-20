# Professional Skills for AI Agents

Uma coleção de skills para agentes de IA focadas em habilidades profissionais. Construído para profissionais que desejam que agentes de IA os ajudem com suas tarefas especializadas. Funciona com Claude Code, OpenAI Codex, Cursor, Windsurf e qualquer agente que suporte a [especificação Agent Skills](https://agentskills.io/).

## O que são Skills?

Skills são arquivos markdown que fornecem aos agentes de IA conhecimento especializado e fluxos de trabalho para tarefas específicas. Quando você adiciona estas skills ao seu projeto, seu agente pode reconhecer quando você está trabalhando em uma tarefa específica e aplicar os frameworks e melhores práticas corretas.

## Como as Skills Funcionam Juntas

As skills se referenciam mutuamente e constroem sobre contexto compartilhado. Cada skill pode verificar outras skills relacionadas para entender melhor o contexto antes de executar qualquer ação.

## Skills Disponíveis

| Skill | Descrição |
|-------|-----------|
| *Em construção* | Adicione suas skills aqui |

## Instalação

### Opção 1: CLI Install (Recomendado)

Use [npx skills](https://github.com/vercel-labs/skills) para instalar skills diretamente:

```bash
# Instalar todas as skills
npx skills add [seu-usuario]/[nome-do-repo]

# Instalar skills específicas
npx skills add [seu-usuario]/[nome-do-repo] --skill skill-name

# Listar skills disponíveis
npx skills add [seu-usuario]/[nome-do-repo] --list
```

Isso instala automaticamente no diretório `.agents/skills/` (e cria symlinks em `.claude/skills/` para compatibilidade com Claude Code).

### Opção 2: Clone e Copie

Clone o repositório inteiro e copie a pasta skills:

```bash
git clone https://github.com/[seu-usuario]/[nome-do-repo].git
cp -r [nome-do-repo]/skills/* .agents/skills/
```

### Opção 3: Git Submodule

Adicione como um submódulo para atualizações fáceis:

```bash
git submodule add https://github.com/[seu-usuario]/[nome-do-repo].git .agents/[nome-do-repo]
```

Depois referencie as skills de `.agents/[nome-do-repo]/skills/`.

### Opção 4: Fork e Customize

1. Faça fork deste repositório
2. Customize as skills para suas necessidades específicas
3. Clone seu fork nos seus projetos

## Uso

Uma vez instaladas, apenas peça ao seu agente para ajudar com suas tarefas:

```
"Me ajude com [tarefa específica]"
→ Usa a skill apropriada

"Crie [deliverable específico]"
→ Usa a skill de criação

"Analise [item específico]"
→ Usa a skill de análise
```

Você também pode invocar skills diretamente:

```
/skill-name
```

## Categorias de Skills

### [Categoria 1]
• `skill-1` - Descrição breve
• `skill-2` - Descrição breve

### [Categoria 2]
• `skill-3` - Descrição breve
• `skill-4` - Descrição breve

## Contribuindo

Encontrou uma forma de melhorar uma skill? Tem uma nova skill para sugerir? PRs e issues são bem-vindos!

Veja [CONTRIBUTING.md](CONTRIBUTING.md) para diretrizes sobre como adicionar ou melhorar skills.

## Licença

[MIT](LICENSE) - Use como quiser.

## Sobre

Skills profissionais para agentes de IA.

### Recursos

- [Documentação](https://agentskills.io/)
- [Especificação](https://agentskills.io/specification)
