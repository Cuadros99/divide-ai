# Pagador da despesa no Tricount, por lista

**Status:** implementado (2026-12-16), não commitado.

## Problema

O envio ao Tricount usava sempre a `Pessoa` com `is_dono=True` como pagador. Quando outra
pessoa pagou a compra, a despesa saía com o pagador errado e precisava ser corrigida à mão
no app do Tricount.

## Decisões

| Tema | Decisão | Alternativas e por que não |
|---|---|---|
| Modelo | `Lista.pagador_id: Optional[int]` (FK `pessoa.id`); `NULL` = o dono | Gravar o id do dono em toda lista: exigiria backfill e congelaria o dono de hoje. Env var/config global: não resolve "cada compra tem um pagador". |
| Regra num lugar só | `pagador_efetivo(session, lista)` em `app/tricount/service.py`, usada pelo envio e pela tela | Resolver no template/router: duas cópias da regra divergindo. |
| Escolher o dono grava `NULL` | segue o `is_dono` se o dono mudar | Gravar o id: congela a pessoa. |
| Migração | passo idempotente em `init_db`: `PRAGMA table_info(lista)` e `ALTER TABLE lista ADD COLUMN pagador_id INTEGER REFERENCES pessoa(id)` só se faltar; tolera a corrida de duas instâncias subindo juntas | Alembic: dependência, pasta de versions e passo de deploy para uma coluna nullable. O custo da escolha: a próxima mudança de schema repete o padrão; mudança não-aditiva (renomear, NOT NULL) já justifica o Alembic. |
| UI | card "Quem pagou (Tricount)" em `split.html`, **fora** do `#rateio-container`; `<select>` com htmx (`hx-post` no `change`, swap outerHTML do partial `_tricount_pagador.html`); dono marcado "(padrão)"; aviso quando o pagador não tem vínculo | Dentro do `#rateio-container`: todo toggle de participante pagaria 2 RTTs a mais no Turso (envio + vínculo) sem que o pagador dependa disso. Form comum + 303: funciona, mas destoa dos toggles htmx da mesma tela. |
| Edição | livre até o envio dar certo; com envio `ok` ou em voo (`enviando` dentro do grace) o select fica `disabled` e o POST é recusado com mensagem (200 + partial, porque o htmx não faz swap em 4xx). Vale mesmo após reabrir a lista (a linha `ok` continua lá) | Permitir e editar a despesa no Tricount: fase 2, depende de update na API não-oficial. Permitir e não refletir: o app mentiria sobre quem pagou. |
| Reenviar | `_enviar` relê o pagador a cada tentativa (nada fica em cache em `ListaTricount`), então trocar após `erro` vale para o "Reenviar" | — |
| `rateio_hash` | **inalterado**: o pagador não entra no hash | Incluí-lo mudaria o formato e faria toda lista já lançada parecer "divisão mudou". Como o pagador trava depois do `ok`, não há o que detectar. |
| Excluir pessoa pagadora | `UPDATE lista SET pagador_id = NULL` (volta ao dono) | Bloquear a exclusão: `pessoas.excluir` nunca bloqueia, limpa cada referência à mão (ItemParticipante, ListaPessoa, PessoaTricount); seguir o mesmo padrão. Custo: numa lista já lançada a tela passa a mostrar o dono, embora a despesa no Tricount continue com o pagador original. |

## Arquivos

- `app/models.py` — campo `Lista.pagador_id`.
- `app/db.py` — `_adicionar_coluna_se_faltar` chamado em `init_db`.
- `app/tricount/service.py` — `pagador_efetivo`, `pagador_travado`; passo 5 do envio usa o pagador da lista.
- `app/routers/listas.py` — `_pagador_context`, `POST /listas/{id}/tricount/pagador`.
- `app/routers/pessoas.py` — zera `pagador_id` ao excluir pessoa.
- `app/templates/_tricount_pagador.html` (novo), `app/templates/split.html`.

## Verificação

Script em scratchpad (`verif_pagador/verif.py`) contra uma **cópia** de `data/listadivide.db`,
`TRICOUNT_PROVIDER=fake`: migração adiciona a coluna e o 2º `init_db` é no-op; `NULL` → uuid do
dono; outra pessoa vinculada → uuid dela; pagador sem vínculo → `Sem vínculo no Tricount: X
(pagador)`; troca recusada após `ok` (inclusive após reabrir); troca após `erro` + Reenviar usa
o novo pagador; tela renderiza o select; excluir pessoa pagadora zera o campo.

## Em produção (Turso)

O `ALTER TABLE` roda sozinho no primeiro boot da nova revisão. Nada a fazer à mão.
