# ms7-ci

CI compartilhado dos projetos MS7 / Marcelo. Contém apenas YAML de workflow reutilizável — **nenhum segredo vive aqui**.

## `notify-telegram.yml`

Workflow reutilizável (`workflow_call`) que avisa o grupo do Telegram sempre que um projeto é entregue: monta o changelog a partir dos commits, anexa o binário/zip quando cabe no limite da Bot API, e cai para link quando não cabe.

### Uso

Chame como um job do mesmo run do build, para que o artifact recém-gerado possa ser baixado:

```yaml
  notify:
    needs: build
    if: github.event_name == 'push' && github.ref_name == 'main'
    uses: victorftrdba/ms7-ci/.github/workflows/notify-telegram.yml@main
    with:
      project_name: Calculadora de Rodadas
      kind: desktop
      artifact_name: CalculadoraRodadas-windows
      artifact_glob: '*.exe'
    secrets: inherit
```

### Inputs

| input | obrigatório | default | o que faz |
|---|---|---|---|
| `project_name` | sim | — | nome do projeto como o cliente conhece (pt-BR) |
| `kind` | não | `web` | `desktop` \| `extension` \| `web` \| `infra` — muda emoji, título e, em `infra`, suprime o changelog |
| `artifact_name` | não | `''` | nome do artifact do **mesmo run** a baixar; vazio = sem anexo |
| `artifact_glob` | não | `*` | glob do arquivo dentro do artifact baixado |
| `link` | não | `''` | URL pública usada quando não há anexo; vazio = link do run |
| `max_attach_mb` | não | `48` | teto de anexo (Bot API corta em 50 MB) |
| `dry_run` | não | `false` | monta e imprime a mensagem no log, não envia |

### Secrets

`secrets: inherit` no chamador. Cada repo precisa de:

- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`

### Comportamento

- **Changelog**: `github.event.before..SHA`; se o range não existir (primeiro push, force-push, branch nova), cai para `última tag..SHA`; se ainda vazio, últimos 20 commits. Dedup, máx. 25 linhas, com `• … e mais N alterações`.
- **Versão**: tag apontando para o commit, senão SHA curto.
- **Anexo**: enviado via `sendDocument` com caption quando a mensagem cabe em 1024 bytes; senão manda `sendMessage` + o arquivo separado. Acima de `max_attach_mb` o anexo é descartado e a mensagem leva link.
- **Escape**: `parse_mode=HTML` com `&`, `<`, `>` escapados — mensagem de commit arbitrária não quebra o envio.
- **Rate limit**: 429 respeita `parameters.retry_after`, até 3 tentativas.
- **Pular**: `[skip notify]` na mensagem do commit head.

### Segurança

Nenhum campo controlável por quem faz commit é interpolado em `run:` — tudo passa por `env:` e é lido como `"$VAR"`. Isso bloqueia script injection via mensagem de commit.
