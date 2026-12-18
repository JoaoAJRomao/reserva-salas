# Diário de bordo do grupo

Uma entrada por aula. Vale 20% da nota e é avaliado pela **honestidade**, não pela ausência de erro.
Quem não registra o erro, repete o erro.

- **Grupo:** João Arthur
- **Tema do projeto:** reserva-salas
- **Ferramenta(s):** Claude Code

---

## Entrada 3 · Aula 3 · 18/12/2026

Desafio fácil "O 409 pela API" (`docs/desafios.md`): teste de rota HTTP em `test/app.test.js` que prova o
conflito de horário de ponta a ponta (SPEC-001, CA-2).

**O que pedimos ao agente (os prompts mais importantes):**
1. "Escreva o teste HTTP do 409. Mostre falhando primeiro." (pedido inicial do desafio)
2. Aprovação do plano de 3 testes (conflito, horário encostado e outra sala), com a ressalva de que o teste novo nasceria verde e o vermelho seria provado por mutação.

**3 acertos do agente:**
- Viu antes de codar que a rota já cumpria o CA-2, então "mostrar falhando primeiro" não se aplicava ao pé da letra, e propôs provar o vermelho por mutação temporária em `src/`.
- Reaproveitou os helpers `comReserva` e `semMudanca`, sem criar helper novo e sem tocar em nenhum teste existente.
- Cada mutação foi revertida com `git checkout -- src/` e conferida com `git status`: `src/` terminou sem mudança.

**Prova de que os testes pegam o defeito (mutações temporárias em `src/`):**
- `reservas.js`: `if (conflito)` virou `if (false && conflito)`. Falhou o teste do 409 (10 falhas no total, com os testes de regra do CA-2).
- `reservas.js`: `<` e `>` viraram `<=` e `>=`. Falhou o teste do horário encostado (27 falhas no total); o teste do 409 e o da outra sala continuaram passando, como esperado.
- `app.js`: `reservas.push` comentado. Falharam os 3 testes novos (29 falhas no total).
- Resultado final: 152 de 152 passam (149 antigos e 3 novos), e `src/` sem diferença no git.

**Erros do agente (pelo menos 1, com evidência):**
- Na primeira rodada, o agente não conseguiu gravar nada: o `construtor` teve a escrita em `test/app.test.js` recusada (tanto por `Edit` quanto por `cat >>`), porque a sessão rodava sem tela para pedir permissão (`claude -p`). Ele parou sem contornar e o repositório ficou intacto. Na segunda rodada, liberamos a edição de arquivos e alguns comandos (`npm test`, `git checkout -- src/`, `git status`, `git diff`, `git log`) e o fluxo completou.
- Não houve teste que passasse por engano nem teste existente alterado. Outros erros: a pessoa registra, se vir algum.

**O que nós decidimos (e o agente não podia decidir):**
- Aceitar que o teste novo nasça verde, em vez de quebrar o código de propósito para vê-lo falhar.
- Os pedidos serem da Ana e a reserva existente do Carlos, para não cair na regra das 4 horas em sequência.
- A mensagem do 409 ser conferida por igualdade exata.
- Não deixar o `entregador` fazer commit, push nem PR: isso ficou para a skill `/entregar`, com confirmação a cada etapa. O `entregador.md` ficou fora desta entrega.

**Custo e tempo:**
- **Custo:** não conseguimos medir. Usamos o Claude Code pelo plugin do editor, e o comando `/usage` não mostra informações de custo. Ao consultar pelo prompt, o valor apontado foi US$ 0,0, que não é confiável: houve várias chamadas de agentes (planejador, construtor, revisor e o entregador). Registramos como "não medido".
- **Tempo:** o da sessão atual do Claude Code, sem cronômetro: não anotamos a hora de início e de fim.

**O que faríamos diferente:**
- **Liberar as permissões antes de rodar o agente sem tela.** O `entregador` rodou duas vezes por causa disso: na primeira, o `construtor` não pôde gravar. Na próxima, liberamos a edição e os comandos necessários antes, ou rodamos num terminal interativo e aprovamos cada gravação.
- **Ajustar o `construtor.md` para teste de cobertura.** A regra dele diz que teste que passa sem código novo "está errado", e neste desafio o teste nasce verde por definição. Passamos a exceção no pedido; o melhor é escrevê-la no agente: teste que nasce verde é aceito se o vermelho for provado por mutação.
- **Deixar a prova do vermelho no repositório.** O revisor só vê que os testes passam, não que eles falhariam, então a prova ficou só como relato neste diário. Transformar a mutação em um script repetível (hoje ela é manual) e citar o resultado no PR.
- **Entregar o plano completo ao agente na segunda rodada.** O `entregador` não guardou o texto do planejador entre uma execução e outra, e recebeu só as cinco decisões e um resumo. O plano precisa ficar salvo (por exemplo, em um arquivo) para a retomada.
- **Escolher como medir o custo antes de começar a sessão**, em vez de descobrir no fim que o plugin não mostra.
