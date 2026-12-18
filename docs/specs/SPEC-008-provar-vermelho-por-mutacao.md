# SPEC-008 · Provar o vermelho de um teste por mutação, com um script

- **Situação:** rascunho
- **Dono:** grupo do projeto (a confirmar)

## Problema
Quando o código já cumpre um critério, o teste novo nasce verde (teste de cobertura) e o `revisor` só vê que ele passa,
não que falharia. Hoje a prova do vermelho é manual: alguém estraga uma linha de `src/`, roda `npm test` e reverte.
No PR #16 o `construtor` relatou 3 mutações e só uma foi refeita por uma pessoa; na validação dos agentes (diário,
18/12/2026) a prova continuou sendo relato. Uma mutação esquecida em `src/` também pode entrar num commit.

## Quem usa
O grupo e o agente `construtor`, ao entregar teste de cobertura (regra do `construtor.md`). Poucas vezes por semana.

## Critérios de aceite
Uma **mutação** é `{ arquivo, de, para, descricao }`: troca o trecho `de` por `para` em `arquivo`, dentro de `src/`.
O comando é `npm run mutacao -- <lista.json>`, onde a lista é um arquivo JSON com as mutações.
- **CA-1** · Dado uma mutação que derruba pelo menos um teste, quando rodo o script, então a saída mostra a mutação
  (`descricao`, arquivo) com o nome de cada teste que falhou, e o script termina com código 0.
- **CA-2** · Dado uma mutação que não derruba nenhum teste, quando rodo o script, então a saída mostra
  `Mutação não provou nada: nenhum teste falhou com "<descricao>". Revise o teste ou escolha uma linha que o critério protege.`,
  as demais mutações da lista continuam rodando, e o script termina com código 1.
- **CA-3** · Dado qualquer mutação da lista, quando ela termina (derrubando testes ou não), então o arquivo volta byte a
  byte ao conteúdo de antes, e ao fim do script `git status --porcelain -- src/` está vazio.
- **CA-4** · Dado uma mutação aplicada, quando o processo recebe Ctrl+C (SIGINT) durante os testes, então o arquivo
  volta ao conteúdo de antes antes de o script sair.
- **CA-5** · Dado uma mutação cujo `de` não aparece no arquivo, quando rodo o script, então nada é alterado, a saída mostra
  `Mutação não aplicada: o texto "<de>" não aparece em <arquivo>. Copie o trecho exato do arquivo.` e o script termina
  com código 2.
- **CA-6** · Dado uma mutação cujo `de` aparece mais de uma vez no arquivo, quando rodo o script, então nada é alterado,
  a saída mostra `Mutação não aplicada: o texto "<de>" aparece <n> vezes em <arquivo>. Use um trecho maior, que apareça uma vez só.`
  e o script termina com código 2.
- **CA-7** · Dado `src/` com alterações sem commit, quando rodo o script, então nenhuma mutação é aplicada, a saída mostra
  `Mutação não iniciada: src/ tem alterações sem commit. Faça o commit ou guarde as alterações (git stash) antes de rodar.`
  e o script termina com código 2.
- **CA-8** · Dado uma mutação com `arquivo` fora de `src/` (ex.: `test/app.test.js`), quando rodo o script, então nada é
  alterado, a saída mostra `Mutação não aplicada: <arquivo> está fora de src/. Mutações só valem para o código, não para os testes.`
  e o script termina com código 2.

## Fora de escopo
Gerar mutações automaticamente, rodar no CI, medir cobertura ou "pontuação de mutação", mutar arquivos de `test/`,
rodar mutações em paralelo, ferramenta externa (ex.: Stryker: o projeto não tem dependências).

## Riscos e perguntas
- **Recursão nos testes do próprio script (decidir antes do CA-1).** `test/mutacao.test.js` não pode chamar o script sobre
  o projeto real: o `node --test` do script rodaria o próprio `test/mutacao.test.js` de novo. Proposta: os testes do
  script usam um projeto mínimo de exemplo numa pasta temporária, e o script recebe o comando de teste por parâmetro
  (padrão `node --test`).
- **Onde fica a lista das mutações?** Proposta: um JSON por entrega, citado no PR, sem lista fixa no repositório. As 3
  mutações do PR #16 viram o exemplo `docs/mutacoes-exemplo.json`.
- **Formato da saída.** Proposta: uma tabela em Markdown (mutação, arquivo, testes que falharam), pronta para colar no
  PR, que é a tabela que o `construtor.md` já pede.
- **CA-4 pode ser instável no teste** (depende do momento do Ctrl+C). Proposta: o teste espera o arquivo mudar antes de
  mandar o sinal.
- **O `construtor.md` passa a citar `npm run mutacao`?** Fica para depois do merge do PR #18 e desta SPEC.

---
Conferência antes de aprovar (ou rode `/revisar-spec` no Claude Code):
- [ ] Todo critério vira um teste automático sem interpretação
- [x] Há pelo menos um caso de erro e um caso de borda
- [x] "Fora de escopo" tem pelo menos um item
- [ ] Nenhuma pergunta aberta bloqueia o primeiro critério (a da recursão bloqueia)
