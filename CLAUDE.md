# Instruções para o Claude Code

As regras do projeto valem para qualquer agente e estão em AGENTS.md:

@AGENTS.md

## Específico do Claude Code
- Comece tarefas novas no modo de plano (Shift+Tab).
- Subagentes do projeto em `.claude/agents/`: `planejador`, `construtor` e `revisor`. Depois de implementar, chame o `revisor`.
- Agente `entregador` em `.claude/agents/`: orquestra `planejador`, `construtor` e `revisor` para entregar uma SPEC, com a sua aprovação do plano. Rode como agente principal (`claude --agent entregador`): um subagente não consegue chamar outros. Em modo não interativo (`-p`), libere antes a edição de arquivos e os comandos necessários, senão o `construtor` não grava. Ele não faz commit nem PR: isso é da `/entregar`.
- Skill `escrever-teste` em `.claude/skills/`: use sempre que for escrever teste.
- Skill `escrever-mensagem-erro` em `.claude/skills/`: use sempre que for criar, alterar ou revisar mensagem de erro.
- Comando `/revisar-spec <arquivo>` critica uma SPEC antes de virar código.
- Skill `/entregar` organiza os commits, faz o push e abre o PR, com confirmação a cada etapa. Só roda quando a pessoa digita o comando.
- O hook em `.claude/settings.json` bloqueia segredo. Se ele recusar uma escrita, não tente contornar: troque por variável de ambiente.
