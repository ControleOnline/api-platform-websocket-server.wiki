# Websocket — ownership único da porta 8080

Documentação técnica do módulo `api-platform-websocket-server` sobre o bind de produção em `0.0.0.0:8080` e a prevenção de instâncias duplicadas.

## Contexto

Em produção o comando `websocket:start` escuta em `tcp://0.0.0.0:8080`. Apenas **uma** instância pode fazer bind nessa porta. Múltiplos lançamentos concorrentes geram `EADDRINUSE` (`Address already in use`).

Incidente típico (sanitizado):

- Processo websocket válido já em execução.
- Entrada **direta** de `websocket:start` no crontab do usuário, em paralelo ao cron central `app:cron:run`.
- Resultado: `console.CRITICAL` a cada minuto com `Failed to listen on "tcp://0.0.0.0:8080": Address already in use (EADDRINUSE)`.

## Ownership correto em produção

| Camada | Responsabilidade | Deve iniciar `websocket:start`? |
| --- | --- | --- |
| Crontab do usuário (LaveGo / cPanel) | Apenas `app:cron:run --env=prod --no-debug` (e demais jobs de tenant/messenger/import/maintenance) | **Não** |
| `app:cron:run` → `CronJobService` (`api-platform-common`) | Catálogo de jobs; **ignora** `command === 'websocket:start'` | **Não** (skip explícito) |
| Deploy workflows LaveGo (`api-community`) | Garante `CRON_LINES` sem `websocket:start` e faz `grep -vF 'websocket:start'` no crontab atual antes de gravar | **Não** |
| Processo long-running já ativo | Único listener na 8080 (iniciado por mecanismo único de processo — supervisor/systemd/cPanel ou start manual controlado) | **Sim** (única instância) |

Regra canônica: **um único mecanismo** de ownership do processo websocket. O crontab **não** relança bind a cada minuto.

## Comportamento do código (módulo)

### Comando

- Nome: `websocket:start`
- Opções: `--port` / `-p` (default `8080`), `--bind` / `-b` (default `0.0.0.0`)
- Classe: `ControleOnline\Command\WebSocketServerCommand`
- Usa lock Symfony antes de chamar o server.

### Bind e EADDRINUSE

Em `ControleOnline\Service\Server\WebsocketServer::init`:

1. Tenta `new SocketServer($bind . ':' . $port, [], $loop)`.
2. Se a mensagem de exceção contém `Address already in use` ou `EADDRINUSE`:
   - registra **info** (não CRITICAL): *WebSocket já escuta em {bind}:{port}; instância extra ignorada (pid …)*
   - retorna sem relançar
3. Qualquer outro erro de bind continua sendo relançado.

Efeito operacional: uma segunda invocação de `websocket:start` (cron residual, deploy, script manual) **não** derruba o listener existente e **não** polui o log com CRITICAL.

### Cron central

Em `api-platform-common` / `CronJobService`, jobs com `command === 'websocket:start'` são **ignorados** no loop de execução. O cron central não tenta relançar o bind.

## Deploy LaveGo (`api-community`)

Workflows afetados (master):

- `.github/workflows/deploy-api-lavego-master.yml`
- `.github/workflows/deploy-apinew-lavego-master.yml`

Comportamento:

1. `CRON_LINES` inclui somente a linha central de cron da API (`app:cron:run --env=prod --no-debug`) e jobs de tenant/messenger/import/maintenance — **sem** `websocket:start`.
2. Antes de gravar o crontab: `CURRENT_CRON=$(… | grep -vF 'websocket:start' || true)` remove linhas residuais de bind direto.
3. Próximo deploy limpa qualquer entrada legada de `websocket:start` no crontab do usuário.

## Validação pós-correção

Checklist operacional (sem secrets):

1. `crontab -l` do usuário de deploy **não** contém `websocket:start`.
2. Há **exatamente um** processo escutando na 8080 (`ss -lntp | grep 8080` ou equivalente).
3. Logs do canal `websocket` **não** registram `console.CRITICAL` / EADDRINUSE a cada minuto.
4. Se uma segunda invocação ocorrer, o log deve mostrar apenas a mensagem **info** de instância extra ignorada e exit gracioso.

## O que este módulo faz e não faz

- **Faz:** servidor WebSocket ReactPHP, handshake, mensagens, integração com eventos de domínio; tratamento defensivo de bind duplicado.
- **Não faz:** orquestração de processo em produção (supervisor/systemd); definição do crontab do host (isso é do deploy do pai `api-community`); UI ou fluxos de APP_TYPE (MANAGER/CRM/POS etc.).

## Referências

| Destino | Link |
| --- | --- |
| Repositório do módulo | https://github.com/ControleOnline/api-platform-websocket-server |
| Commit de tratamento EADDRINUSE | https://github.com/ControleOnline/api-platform-websocket-server/commit/71c72e5 |
| Wiki do módulo (Home) | https://github.com/ControleOnline/api-platform-websocket-server/wiki |
| Wiki API (pai) | https://github.com/ControleOnline/api-community/wiki |
| Página correspondente no pai | https://github.com/ControleOnline/api-community/wiki/Websocket-Ownership-Porta-8080 |
| Issue | https://github.com/ControleOnline/api-community/issues/84 |
| CronJobService (skip) | https://github.com/ControleOnline/api-platform-common (CronJobService) |

## Issue de origem

- `ControleOnline/api-community#84` — Hotfix: evitar duplicidade do websocket na porta 8080
