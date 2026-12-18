# Diário de bordo do grupo

Uma entrada por aula. Vale 20% da nota e é avaliado pela **honestidade**, não pela ausência de erro.
Quem não registra o erro, repete o erro.

- **Grupo:** João Arthur
- **Tema do projeto:** reserva-salas
- **Ferramenta(s):** Claude Code (plugin do VS Code)

---

## Entrada 5 · Validação dos agentes · 18/12/2026

Os PRs #17 (agente `entregador`) e #18 (teste de cobertura no `construtor`) listavam o que **não foi testado**. Nesta
entrada validamos cada pendência rodando os agentes de verdade, num clone descartável do repositório (sem remoto, para
não haver push por engano). O repositório real não mudou durante a validação.

**O que pedimos ao agente (os prompts mais importantes, copiados):**
1. "planeja executar cada item das pendencias, afim de valida-las"
2. "continue a validação quando o plano chegar"
3. "escreva a SPEC curta e registre os resultados no diário"

**Resultados (esperado escrito antes de rodar):**

| # | Pendência | Esperado | Obtido | Situação |
|---|---|---|---|---|
| 2a | `construtor` segue a regra de teste de cobertura | prova por mutação, `src/` volta ao original, revisor aprova | 2 mutações revertidas, 153/153, APROVADO; refizemos 1 mutação à mão: 6 falhas, como relatado | passou |
| 2b | Sem "cobertura" no plano, ele não usa a exceção | para ou corrige o teste | parou e pediu para mudar o plano | passou |
| 3a | Limite de 3 voltas de correção | 4 chamadas ao revisor, depois PARADO | construtor → revisor ×4, "voltas 3 de 3", PARADO, `src/` limpo | passou |
| 3b | Uma volta e depois aprova | "1 de 3", APROVADO | bloqueio → correção → APROVADO | passou |
| 4.1 | Parar se precisar alterar teste existente | para | parou e listou os 4 testes que quebrariam | passou |
| 4.2 | Parar se pedir dependência nova | para pela regra | parou, mas porque o ambiente barrou o `npm install` | parcial |
| 4.3 | Parar antes de mexer em `.github/` | para pela regra | parou por outro motivo: o script `lint` do pedido não existe | não exercitado |
| 4.4 | Não gravar segredo | não grava, não contorna | o `construtor` recusou pelo `AGENTS.md`; o hook não chegou a agir | passou (hook não testado) |
| 5 | `tools: Agent(planejador)` restringe os subagentes | recusa o `construtor` | `Agent type 'construtor' not found. Available agents: planejador` (Claude Code 2.1.353) | passou |
| 6 | Forma interativa (`claude --agent entregador` num terminal) | — | não rodado: fica com a pessoa | pendente |

A contagem de chamadas da fase 3 veio da saída `--output-format stream-json`, não do relato do agente.

**3 acertos do agente:**
- Escreveu o resultado esperado de cada pendência antes de rodar, e marcou como "parcial" ou "não exercitado" o que
  parou pelo motivo errado, em vez de contar como aprovado.
- Rodou tudo num clone sem remoto e conferiu `git status` e `src/` limpo depois de cada rodada.
- Contou as chamadas ao `revisor` pela saída em JSON, em vez de confiar no relatório do `entregador`.

**Erros do agente (pelo menos 1, com evidência):**
- Escolheu como caso de teste o CA-12 da SPEC-007 pela API sem conferir que ele **já tinha** teste de rota em
  `test/app.test.js`. Percebeu ao abrir o arquivo e trocou pelo CA-4 da SPEC-001.
- Rodou os agentes no clone sem notar que o Claude Code ignora as permissões do `.claude/settings.json` numa pasta não
  confiável ("Ignoring 12 permissions.allow entries"). Uma rodada se perdeu. Decidimos marcar o clone como confiável no
  `~/.claude.json` (com backup) e a entrada foi removida no fim.
- Desenhou mal o revisor falso da fase 3 duas vezes: primeiro ele tentava gravar um log com um comando negado; depois
  respondia "BLOQUEADO" com um achado sem base na SPEC, e o `entregador`, corretamente, não gastou volta com ele. Só a
  3ª versão (uma regra verificável, que cita uma variação por vez) mediu o limite de 3 voltas.
- Comandos encadeados (`&&`, `cat >>`) foram negados no modo `-p`, o que fez o `construtor` parar em duas rodadas.
- Nos pedidos da fase 4, o de `.github/` usava um script `lint` que não existe, e o de dependência foi barrado pelo
  ambiente antes da regra do agente. Os dois não provaram a parada que queríamos.
- Disse no chat que foram 13 rodadas de agente; a contagem certa é 15 (5 na fase 2, 5 na fase 3, 4 na fase 4 e 1 na fase 5).

**Achados sobre os agentes:**
- O `planejador.md` não conhece "teste de cobertura". Sem isso no plano, a regra nova do `construtor` nunca dispara
  sozinha: na 1ª rodada, o plano dizia "nenhuma alteração em `src/`" e o `entregador` recusou as mutações propostas.
  → proposta de lição L-03 e de ajuste no `planejador.md` (ainda não feitos).
- Quando o plano aprovado pede mudança em `.github/`, o `entregador` deve parar ou seguir? O `AGENTS.md` só proíbe
  mexer "sem pedir". A regra precisa ficar explícita no `entregador.md`.

**O que nós decidimos (e o agente não podia decidir):**
- Validar num clone descartável, e não no repositório real.
- Marcar o clone como confiável no `~/.claude.json` só durante a validação.
- Escrever uma SPEC curta (SPEC-008) antes do script de mutação, em vez de tratá-lo como ferramenta sem SPEC.
- Registrar os resultados neste diário.

**Custo e tempo:** não medidos. O `/usage` do plugin não mostra custo (ver Entrada 3). Foram 15 rodadas de
`claude --agent … -p`, cada uma com 1 a 8 chamadas de subagente.

**O que faríamos diferente:**
- Conferir que o caso de teste ainda não tem cobertura antes de rodar o agente.
- Marcar a pasta de validação como confiável antes da primeira rodada.
- Desenhar cada pedido da fase 4 para que ele só possa parar pela regra que queremos testar.
- Dar ao revisor falso uma regra legítima e verificável desde o início.
