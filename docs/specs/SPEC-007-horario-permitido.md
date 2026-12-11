# SPEC-007 · Limitar o horário das reservas

- **Situação:** aprovada
- **Dono:** coordenação do curso

## Problema
Não há pessoas na escola/faculdade entre a meia-noite e as 06:00, e o local fica fechado nesse período. Mesmo assim, o
sistema aceita reservas de sala nesse intervalo, num horário incompatível com o atendimento: o professor reserva uma sala
que ninguém vai abrir. Fonte: informado por João Arthur (em 2026-12-10); a coordenação do curso ainda confirma.
A regra pedida é: a reserva só começa a partir das 06:00 e não passa da meia-noite.

## Quem usa
Professores (fazem a reserva) e secretaria (consulta a agenda). Cerca de 80 professores, 3 salas.

## Critérios de aceite
O pedido é `POST /reservas` com o corpo `{"sala": "...", "inicio": "...", "fim": "...", "responsavel": "..."}`.
Salvo indicação, agora é `2026-11-30T08:00:00-03:00`, não há reservas, a sala é `lab-1` e o `responsavel` é `Ana`.

- **Mensagem C:** `Reserva fora do horário permitido. Escolha um início a partir das 06:00 e um fim até a meia-noite (-03:00).`

"Criada" quer dizer resposta 201, e `GET /reservas` devolve uma reserva com o `id` da resposta, a mesma sala, o mesmo
responsável e os mesmos instantes de início e fim. "Recusada" quer dizer que a resposta tem o
status indicado com o corpo `{"erro": "<mensagem>"}`, e `GET /reservas` devolve o mesmo que antes do pedido.

- **CA-1** · Dado o lab-1 livre, quando peço de `2026-12-01T06:00:00-03:00` a `2026-12-01T08:00:00-03:00`,
  então a reserva é criada.
- **CA-2** · Dado o lab-1 livre, quando peço de `2026-12-01T05:59:59.999-03:00` a `2026-12-01T08:00:00-03:00`,
  então é recusada com 400 e a mensagem C.
- **CA-3** · Dado o lab-1 livre, quando peço de `2026-12-01T00:00:00-03:00` a `2026-12-01T02:00:00-03:00`,
  então é recusada com 400 e a mensagem C.
- **CA-4** · Dado o lab-1 livre, quando peço de `2026-12-01T21:00:00-03:00` a `2026-12-02T00:00:00-03:00`
  (termina exatamente à meia-noite), então a reserva é criada.
- **CA-5** · Dado o lab-1 livre, quando peço de `2026-12-01T22:00:00-03:00` a `2026-12-02T00:00:00.001-03:00`
  (1 milissegundo depois da meia-noite), então é recusada com 400 e a mensagem C.
- **CA-6** · Dado o lab-1 livre, quando peço de `2026-12-01T22:00:00-03:00` a `2026-12-02T02:00:00-03:00`
  (4h cruzando a meia-noite), então é recusada com 400 e a mensagem C.
- **CA-7** · Dado o lab-1 livre, quando peço de `2026-12-01T09:00:00Z` a `2026-12-01T11:00:00Z`
  (das 06:00 às 08:00 em `-03:00`), então a reserva é criada.
- **CA-8** · Dado o lab-1 livre, quando peço de `2026-12-01T08:00:00Z` a `2026-12-01T10:00:00Z`
  (das 05:00 às 07:00 em `-03:00`), então é recusada com 400 e a mensagem C.
- **CA-9** · Dado o lab-1 livre, quando peço de `2026-12-02T01:00:00Z` a `2026-12-02T03:00:00Z`
  (das 22:00 à meia-noite de 01/12 em `-03:00`), então a reserva é criada.
- **CA-10** · Dado o lab-1 livre, quando peço de `2026-12-01T22:00:00-03:00` a `2026-12-02T03:00:00-03:00`
  (acima de 4h e fora do horário), então é recusada com 400 e a mensagem
  `Reserva não realizada por período acima de 4 horas` (SPEC-005), e não a C.
- **CA-11** · Dado que agora é `2026-12-01T09:00:00-03:00`, quando peço de `2026-12-01T05:00:00-03:00` a
  `2026-12-01T07:00:00-03:00` (no passado e fora do horário), então é recusada com 400 e a mensagem
  `A reserva não pode começar no passado: agora são 2026-12-01T09:00:00-03:00. Escolha um início a partir deste horário.`
  (SPEC-001, CA-3), e não a C.
- **CA-12** · Dado uma reserva de `Ana` no lab-1 das `2026-12-01T06:00:00-03:00` às `2026-12-01T07:00:00-03:00`,
  quando `Bruno` pede de `2026-12-01T05:00:00-03:00` a `2026-12-01T07:00:00-03:00` (fora do horário e sobreposto),
  então é recusada com 400 e a mensagem C, e não 409.
- **CA-13** · Dado uma reserva de `Ana` no lab-1 das `2026-12-01T21:00:00-03:00` às `2026-12-02T00:00:00-03:00`,
  quando `Ana` pede de `2026-12-02T00:00:00-03:00` a `2026-12-02T02:00:00-03:00` (encostada e fora do horário),
  então é recusada com 400 e a mensagem C, e não a mensagem B da SPEC-005.
- **CA-14** · Dado o lab-1 livre, quando peço de `2026-12-01T22:00:00-03:00` a `2026-12-02T00:00:00.0001-03:00`
  (fração abaixo de 1 milissegundo, ignorada como na SPEC-005, então o fim é lido como meia-noite exata),
  então a reserva é criada.

## Fora de escopo
Horário diferente por sala, perfil ou dia da semana, feriados, horário configurável, exceções para a secretaria
e listagem das reservas de um dia (SPEC-006).

## Riscos e perguntas
Decididas:
- A reserva começa a partir das 06:00 (06:00 exatas valem) e termina até a meia-noite (meia-noite exata vale).
- O horário e o dia são os do fuso da faculdade (`-03:00`), qualquer que seja o fuso escrito no pedido.
- Com `D` igual ao dia do início em `-03:00`, a reserva é aceita se o início for a partir das 06:00 de `D` e o fim
  for até a meia-noite que encerra `D`.
- Ordem das checagens: validações que já existem, na ordem atual; depois passado, duração (SPEC-005), **horário**,
  sobreposição (SPEC-001) e reserva encostada (SPEC-005).
- Não há reservas antigas fora do horário a tratar, **desde que** esta regra entre antes da persistência (SPEC-003)
  ou junto com ela.
- Precisão: como na SPEC-005, o horário é medido em milissegundos, e frações menores são ignoradas.

Mudanças na SPEC-005, aplicadas quando esta SPEC for aprovada:
- O CA-5 da SPEC-005 (201 cruzando a meia-noite) é substituído pelo CA-6 desta SPEC.
- O CA-26 da SPEC-005 (409 com a mensagem B na virada do dia) é substituído pelo CA-13 desta SPEC.
- A ordem das checagens ganha a etapa de horário.

Perguntas que bloqueiam a aprovação:
Nenhuma. A pergunta 1 (qual problema a regra resolve) foi respondida: o local está fechado entre a meia-noite e as 06:00.
---
Conferência antes de aprovar (ou rode `/revisar-spec` no Claude Code):
- [x] Todo critério vira um teste automático sem interpretação
- [x] Há pelo menos um caso de erro e um caso de borda
- [x] "Fora de escopo" tem pelo menos um item
- [x] Nenhuma pergunta aberta bloqueia o primeiro critério
