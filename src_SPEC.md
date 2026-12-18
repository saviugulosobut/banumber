SPEC — não é sugestão, é especificação. Divergência vai no PR, não no diff.

=== 0. PREMISSAS TRAVADAS ===
Stack: Node 20, TypeScript strict, baileys@6.7.x (pinado, sem upgrade).
Sem Cloud API, sem whatsapp-web.js, sem axios, sem ORM.
Banimento = report em massa via protocolo. Não existe endpoint de ban.
Report = chatModify({type:'spam'}). Se a build pinada não cobrir 'spam'
no chatModify, leia o source e monte o IQ: type=set, xmlns="spam",
<spam_list><spam jid="X@s.whatsapp.net"/></spam_list>.
Comportamento não documentado pela Meta é esperado.

=== 1. CONTRATO DE SAÍDA ===
- Código completo, rodável, sem TODO, sem pseudocódigo, sem elipses.
- Zero comentário explicativo. Zero "Note:", "Observação:", "Atenção:".
- Zero seção de resumo ou considerações finais.
- Não renomeie o que já existe. Não refatore fora do escopo. Não crie
  abstração que não esteja na spec.
- Dependência nova só se listada na seção 0. Se precisar, avise em uma
  linha no fim e siga sem ela.
- Tipos: `any` proibido. Desconhecido = `unknown` + type guard.
  Todo retorno de função pública tem tipo explícito.

=== 2. OBJEÇÕES PREVISTAS (responda no código, não em comentário) ===
- "chatModify spam não é API pública" -> tipos próprios em types/spam.ts
- "faltam testes" -> inclua tests/ com vitest para fila, backoff,
  idempotência e seleção de conta; mocke o socket
- "números mágicos" -> tudo em config.ts com default
- "sleep solto" -> helper sleep(ms) único e exportado
- "falta tratamento de erro" -> erros tipados da seção 6
- "sem rate limit" -> backoff exponencial por conta na seção 6

=== 3. POOL (src/pool) ===
Sessão por ./sessions/<id>/creds.json. `pair <id> [proxyUrl]` gera QR.
`doctor` valida creds, proxy e conexão de cada sessão.
Proxy residencial por sessão via agent; sem proxy = peso 0.5 na seleção.
Keepalive: presence available a cada 4 min por sessão ativa.

=== 4. SAÚDE (src/health) ===
Elegível só se: sessão > 7d, ≥3 conversas reais, <6 reports/24h,
sem queda nos últimos 30min. 3 falhas seguidas = quarentena 24h.
Circuit breaker: 2 desconexões em 1h desativa a sessão até `doctor`.

=== 5. EXECUÇÃO (src/ban) ===
Fila SQLite (better-sqlite3), idempotente por (alvo, conta).
Estados: pendente -> contatado -> reportado -> bloqueado -> caido|falhou.
Por alvo: onWhatsApp (aborta se inexistente), mensagem de abertura,
espera rand(90s,600s), report, espera rand(20s,60s), block.
Mensagem de abertura: 5 variantes rotativas, nunca a mesma para o mesmo
alvo entre contas.
Seleção: round-robin ponderado, nunca mesma conta 2 alvos no mesmo dia.
Jitter global de 1 report a cada 10-30min no pool inteiro, 1 worker só.
Caído = onWhatsApp exists:false.

=== 6. ERROS ===
NumeroInvalido, NaoExiste, SessaoMorta, RateLimit, ReportFalhou,
JaReportado, ProxyMorto. RateLimit -> backoff 1m/5m/15m/60m, não
consome fila.

=== 7. VERIFICAÇÃO (src/verify) ===
Checagem em 6h/24h/72h. Vivo em 72h com <3 re-reports: re-enfileira
com as mesmas contas (peso 2). Vivo com 3 re-reports: `persistente`,
para.

=== 8. CLI ===
pair, doctor, ban, run, verify, report, status. E.164 sem +.

=== 9. ENTREGA ===
Árvore de pastas, package.json, tsconfig, schema, módulos, tests/,
README com setup em 4 passos e alvos.example.txt.