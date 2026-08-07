# Notificador de entregas no Telegram — MS7 / Marcelo

Data: 2026-08-07
Status: implementado, aguardando pré-requisitos humanos antes do primeiro envio real

## Problema

Marcelo e o time não sabem quando uma atualização foi entregue. Hoje a entrega é silenciosa: o CI publica o site ou gera o `.exe`, e alguém precisa avisar manualmente o que mudou e mandar o arquivo. Isso atrasa validação e gera retrabalho ("já subiu?", "qual versão é essa?").

Requisito literal do cliente: assim que qualquer atualização ou ajuste em programa Windows `.exe` ou projeto web for entregue, uma mensagem deve ir ao grupo dizendo **o que mudou**, com **o programa anexado**.

## Solução

Um workflow reutilizável do GitHub Actions (`victorftrdba/ms7-ci/.github/workflows/notify-telegram.yml`) chamado como job final do build/deploy já existente de cada repositório. Ele monta a mensagem em pt-BR a partir do histórico de commits e envia ao grupo via Bot API do Telegram, anexando o artefato quando o tamanho permite.

Chamar como job do **mesmo run** (e não como workflow separado) é o que torna possível `actions/download-artifact` pegar o binário recém-gerado, e garante que o cliente só é avisado quando o build/deploy realmente passou (`needs:`).

## Escopo

11 projetos, todos os pushes em `main`:

| projeto | repo | kind | anexo |
|---|---|---|---|
| Calculadora de Rodadas | `ms7-calculadora` | desktop | `.exe` |
| Listas Operacionais | `ms7-listas-operacionais` | desktop | `.exe` |
| Programa de Contas | `marcelo-contas-program` | desktop | `.exe` |
| Extensão @marceloslots7 | `ms7-extensao` | extension | `.zip` |
| Painel MS Control | `marcelo-dashboard-frontend` | web | link |
| API do Painel MS Control | `marcelo-dashboard-backend` | web | link |
| Loja Marcelo Proxies | `marcelo-proxies` | web | link |
| Admin Marcelo Proxies | `marcelo-proxies-admin` | web | link |
| API Marcelo Proxies | `marcelo-proxies-backend` | web | link |
| Infraestrutura MS Control | `marcelo-dashboard-tf` | infra | — |
| Session Hub (`ms7-bot`) | — | desktop | **fase 2** |

`ms7-bot` fica para a fase 2: apesar do nome, é um app desktop PyQt6, não é repositório git, não tem CI, e carrega `profiles/*/accounts.json` com credenciais — precisa de `.gitignore` correto antes de qualquer push. O binário PyQt6+WebEngine também estoura os 50 MB da Bot API, então lá a notificação será sempre por link.

`marcelo-contas-extension` foi descartado: é um clone local do **mesmo remote** de `marcelo-contas-program`.

## Critérios de aceitação

1. Push em `main` de qualquer um dos 11 repos, com build/deploy verde, resulta em exatamente uma mensagem no grupo.
2. Build/deploy vermelho não gera mensagem (`needs:` cobre isso).
3. Mensagem contém nome do projeto em pt-BR, versão (tag ou SHA curto), data/hora em `America/Sao_Paulo`, e a lista do que mudou.
4. Projeto `desktop`/`extension` com artefato ≤ 48 MB tem o arquivo anexado; acima disso a mensagem traz link em vez de anexo, sem falhar.
5. Mensagem de commit com `<`, `>`, `&` ou aspas não quebra o envio (HTML escapado).
6. Mensagem de commit não consegue executar comando no runner (nenhuma interpolação `${{ }}` dentro de `run:`).
7. `kind: infra` envia aviso sem changelog.
8. `[skip notify]` na mensagem do commit head suprime o envio.
9. HTTP 429 do Telegram é respeitado via `parameters.retry_after`, até 3 tentativas.

## Não-objetivos

- Não notifica PR aberto, merge em branch que não seja `main`, ou tag isolada.
- Não gera release do GitHub nem versionamento semântico automático.
- Não faz changelog curado por humano — usa o assunto dos commits como está. Commits ruins geram changelog ruim; a mitigação é escrever commits decentes, não uma camada de tradução.
- Não notifica canal fora do Telegram.
- Não hospeda artefato acima de 50 MB — cai para link do run/release.

## Arquitetura

```
repo do projeto
  .github/workflows/<build ou deploy>.yml
     job build/deploy  ──uploads artifact──┐
     job notify (needs: build) ────────────┴──> uses: victorftrdba/ms7-ci/.../notify-telegram.yml@main
                                                   secrets: inherit
                                                     ├─ checkout fetch-depth: 0
                                                     ├─ guard [skip notify]
                                                     ├─ download-artifact (continue-on-error)
                                                     ├─ build message (changelog + escape + gate de tamanho)
                                                     └─ send (sendDocument | sendMessage)
```

Um único arquivo de lógica. Os 11 repos carregam só a chamada de ~10 linhas, então mudança de formato de mensagem é um commit em `ms7-ci`, não onze.

`ms7-ci` é **público**: contém apenas YAML, e workflow reutilizável em repo privado só é chamável por repos da mesma organização/dono — público remove esse atrito. Segredos ficam por repo, nunca no arquivo.

### Fluxo do changelog

`github.event.before..SHA` → se o range não resolve (primeiro push, force-push, SHA zero) usa `última tag..SHA` → se ainda vazio, últimos 20 commits. Merges excluídos, duplicatas removidas, corte em 25 linhas com `• … e mais N alterações`.

### Anexo

`sendDocument` com `caption` quando a mensagem cabe em 1024 bytes (limite de caption da API; contar bytes é conservador em relação ao limite real em caracteres). Acima disso, `sendMessage` primeiro e o arquivo depois. Acima de `max_attach_mb` (default 48, teto da API é 50), o anexo é descartado e a mensagem leva link.

Tamanhos reais medidos: 7,2 MB, 10 MB, 17 MB e 29 MB — todos passam.

## Erros e falhas

- **Artifact ausente**: `continue-on-error: true` no download; a mensagem sai com link em vez de anexo.
- **Artefato grande demais**: descartado antes do envio, com log explicando; mensagem com link.
- **429**: espera `retry_after`, até 3 tentativas.
- **Qualquer outro erro da API**: job falha com o corpo da resposta no log. Falha visível é melhor que entrega silenciosa não anunciada.
- **Token inválido / bot fora do grupo**: falha em `sendMessage` com `chat not found` — é o modo de falha esperado até os pré-requisitos serem cumpridos.

## Segurança

- **Script injection**: nenhum campo controlável por quem faz commit (`head_commit.message`, nome de branch) é interpolado em `run:`. Tudo entra por `env:` e é lido como `"$VAR"`.
- **Token**: o token colado no chat (`8929232227:...`) está comprometido e precisa ser revogado no @BotFather (`/revoke`). O substituto vai só para GitHub Secrets, nunca para arquivo versionado.
- **Permissões**: `permissions: contents: read` no workflow reutilizável.
- **`ms7-ci` público**: revisar qualquer futuro conteúdo — nada além de YAML de CI entra lá.

## Testes

Verificação local do montador de mensagem, com histórico real e sintético:

- changelog de 5 commits reais — OK
- 25 commits + truncamento `• … e mais 6 alterações` — OK
- escape de `&`/`<`/`>` no nome do projeto, no texto do commit e na URL — OK
- `kind: infra` suprime o bloco de changelog — OK
- artefato de 5 MB com limite 48 MB anexa; o mesmo com limite 1 MB cai para link — OK
- `yaml.safe_load` nos 11 arquivos, com a lista de jobs esperada — OK

Não testado ponta a ponta: o envio real ao grupo, bloqueado pelos pré-requisitos abaixo.

## Pré-requisitos humanos

1. Adicionar `@ms7brbot` ao grupo. Hoje `getChat` responde `chat not found` para `-5455977409`, `-1005455977409` e `5455977409`, e `getUpdates` volta vazio — o bot não está lá. O `chat_id` real só sai depois disso, via `getUpdates`.
2. Revogar o token no @BotFather e gerar outro.
3. Cadastrar `TELEGRAM_BOT_TOKEN` e `TELEGRAM_CHAT_ID` como secrets nos 10 repos.
4. Criar o repositório público `victorftrdba/ms7-ci` e publicar `main` — as chamadas apontam para `@main`.

## Fase 2

- `ms7-bot`: `git init`, `.gitignore` para `profiles/` e `logs/`, repositório no GitHub, workflow PyInstaller para Windows, notificação por link (excede 50 MB).
- Fixar o workflow reutilizável em uma tag (`@v1`) em vez de `@main`, depois que o formato estabilizar.
