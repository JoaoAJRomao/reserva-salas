# Diário de bordo do grupo

Uma entrada por aula. Vale 20% da nota e é avaliado pela **honestidade**, não pela ausência de erro.
Quem não registra o erro, repete o erro.

- **Grupo:** João Arthur
- **Tema do projeto:** reserva-salas
- **Ferramenta(s):** Claude Code

---

## Entrada 4 · Aula 4 · 17/12/2026

Lab 4: o fluxo da mini-fábrica (`docs/fluxo.yaml`), com a SPEC-002 documentada de forma retroativa, e a lição L-02
virando regra no `planejador.md`. Antes disso, o agente levantou o que já estava feito nos labs e nos desafios, e o
README foi atualizado (PR #14).

**O que pedimos ao agente (os 3 prompts mais importantes, copiados):**
1. "verifca quais laboratorios ainda não foram feitos. Preciso de uma lista de atividades que foram feitas e que não foram"
2. "planeja a implementação do lab4, ultimo laboratorio do trabalho."
3. "retroativo para primeiro ponto. O ANTHROPIC_API_KEY seria para deixar um agente rodando no github. É pago por fora e elevaria os custos para um trabalho de faculdade. Opção cancelada. Usa planejado.md para regra da L-02. Diario da aula 4 após concluir o lab4. O lab4 não entendi: necessita implementar código para esse processo de mini-fábrica?"

**3 acertos do agente:**
- Viu que a SPEC-002 já estava implementada (PR #7, 149 testes verdes) e propôs documentar o fluxo em vez de refazer
  o código, sem tocar em `src/` nem em `test/`.
- Conferiu o PR #7 no GitHub e achou que a revisão por IA não rodou: o job passou, mas os passos "Revisa o diff contra
  as SPECs" e "Comenta no PR" foram pulados. No `fluxo.yaml`, a revisão foi descrita como local, em vez de afirmar
  uma etapa que não acontece.
- Percebeu que o portão das lições estava aberto (a L-01 e a L-02 diziam "Virou regra? não" e nenhum subagente
  mudou desde o commit inicial) e o fechou com a L-02 no passo 2 do `planejador.md`.

**Erros do agente (pelo menos 1, com evidência):**
- Propôs cadastrar a `ANTHROPIC_API_KEY` para provar o portão do PR, sem destacar que a revisão por IA no GitHub é
  cobrada por uso, fora do plano da faculdade. Só dissemos "É pago por fora e elevaria os custos" depois da proposta.
  A opção foi cancelada. → não virou lição
- Afirmou que a revisão por IA do PR #7 "foi pulada" só a partir de checks verdes e 0 comentários, sem abrir o job.
  Conferimos depois (passos pulados no job `revisar`) e estava certo, mas era inferência dita como fato.
  → não virou lição
- O plano não disse logo no início que a mini-fábrica não exige código: ela é o `docs/fluxo.yaml` mais os subagentes
  e o CI que já existem. Só explicou depois que perguntamos "necessita implementar código para esse processo?".
  → não virou lição

**O que nós decidimos (e o agente não podia decidir):**
- Documentar o Lab 4 de forma retroativa sobre a SPEC-002, em vez de refazer o código ou rodar um cartão novo.
- Não cadastrar a `ANTHROPIC_API_KEY`: a revisão por IA no GitHub fica desligada por causa do custo, e o `revisor`
  roda localmente.
- Colocar a regra da L-02 no `planejador.md`, e não no `AGENTS.md` (como a lição sugeria) nem no `revisor.md` (como o
  desafio da Aula 4 pede).
- Escrever o diário da Aula 4 só depois de concluir o Lab 4.

**Custo e tempo:** US$ 0,46 · 23 minutos de sessão (estimado)

**O que faríamos diferente:**
- Esclarecer com o professor o que o Lab 4 exige antes de pedir o plano: só depois de receber o plano perguntamos se
  a mini-fábrica pedia código.
