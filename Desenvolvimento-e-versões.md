# Desenvolvimento e versões

Clone o repositório e instale o pacote em modo editável com as ferramentas de desenvolvimento:

```bash
git clone https://github.com/kaduvercosa/ultra-core.git
cd ultra-core
python -m pip install -e ".[dev]"
python -m pytest -q
ruff check .
ruff format --check .
mypy ultra_core
vulture ultra_core --min-confidence 80
```

Os testes ficam em `tests/` e são offline, sem rede real. `pyproject.toml` configura pytest com cobertura sempre medida e piso de 74% (cair abaixo derruba a suíte), Ruff `E,W,F,I,B,SIM,C4,RET,PIE,RUF,UP,PLW1514` (a `PLW1514` barra `open`/`read_text`/`write_text` sem encoding explícito — antes do Python 3.15 o padrão é o locale, cp1252 no Windows) com limite de linha 110, mypy com alvo Python 3.10 e baseline parcial (`ultra_core.letras.engine`, `ultra_core.letras.provedores_extra` e `ultra_core.http_resiliente` em `ignore_errors` até serem tipados; Pillow/rapidfuzz opcionais com `ignore_missing_imports`) e Vulture `--min-confidence 80`. O Ruff mora num workflow só (`ruff.yml`, ver abaixo); no `qualidade.yml`, mypy e Vulture são **bloqueantes**. Há ainda teste de sincronia de versão (`__version__` × README × CHANGELOG × SKILL.md) e o benchmark reproduzível dos caminhos assíncronos em `benchmarks/bench_assincrono.py` (`python benchmarks/bench_assincrono.py`).

Para rodar isoladamente os testes do preflight de diretórios, use `python -m pytest -q tests/test_auxiliares_destinos.py`. Eles exercitam criação e escrita real no destino, remoção do arquivo temporário, fallback e motivo, causas de falha e chamadas concorrentes no mesmo diretório.

## CI, plataformas e publicação

O workflow `tests.yml` roda em Ubuntu na matriz **Python 3.10, 3.11, 3.12, 3.13, 3.14 e 3.15** em pushes, pull requests, execução manual e `workflow_call`, gerando JUnit XML como artefato por versão. O `tests-crossplatform.yml` roda a suíte em **Windows em push/PR e macOS arm64 (`macos-latest`) só no semanal (segunda 06:00 UTC) e no botão manual, Python 3.10 e 3.13**, também com JUnit por job — macOS em PR ficava na fila do GitHub e cancelava sem rodar; o modelo dele mora em `docs/ci-colavel/` e a cópia ativa em `.github/workflows/` — os dois devem ficar sincronizados. `publicar-wiki.yml` é manual (`workflow_dispatch`): publica as páginas da branch temporária `wiki-publicacao-temp` (`wiki-temp/`, sparse checkout) na wiki com `rsync --delete` e apaga a branch após publicar com sucesso (mantém se falhar); foi o último workflow a sair do `actions/checkout@v4` — desde 2026-12-24 todos usam **`actions/checkout@v7`**, com modelo idêntico em `docs/ci-colavel/publicar-wiki.yml`. `ruff.yml` é o **Ruff unificado num workflow só** (modelo idêntico em `docs/ci-colavel/ruff.yml`): job `conferir` em push/PR na `master`, semanal e manual sem `corrigir`, com `ruff check .` + `ruff format --check .` no repositório inteiro; job `corrigir` só manual com `corrigir: true`, rodando `ruff check --select I --fix`, `ruff check . --fix` e `ruff format .` com commit automático e redisparo da validação. `qualidade.yml` (mypy + Vulture bloqueantes, sem Ruff) roda em pushes, pull requests, semanalmente e manualmente. `pypi.yml` publica após release publicada ou execução manual, com trusted publishing, e **falha antes do build se a tag não for `v<__version__>`**. `changelog.yml` gera as notas da release pelo changelog automático do GitHub e publica o resultado como artifact `changelog-<tag>` com um único `changelog.md` integral — release nova nasce com corpo vazio e só recebe esse texto, sem descrição manual (provado nas releases `v0.10.2` a `v0.10.6`, com o corpo editado só depois do workflow, pelo artifact integral). A branch padrão é **`master`** (triggers dos workflows só em `master` e badge do Codecov em `master`); a `main` antiga ainda existe, sem commits únicos contra a `master` (0 à frente), mantida até haver prova específica de referências/default para apagá-la sem risco. `.github/dependabot.yml` mantém dependências (pip + github-actions, semanal) e etiqueta os PRs com os labels **`dependencies`/`github-actions`/`python`**; PR do Dependabot passa pelos mesmos portões, sem auto-merge.

**Canary:** o ultra-core não tem workflow canary — ele não fala com API de serviço nenhuma. Quem tem canary (alerta quando a API muda) são os programas consumidores, `qobuz-dl-ultra` e `tidal-dl-ultra`, cada um no seu repositório; o do tidal roda sem conta nem secrets de credencial, só com os secrets de e-mail do alerta.

**Merge só com tudo correto:** CI verde em toda a matriz, apontamentos de review (inclusive devin-ai) resolvidos ou provados sem defeito, conflitos resolvidos e revalidados, nada pendente conhecido. Publicação (tag/release/PyPI) é decisão separada do merge, e o número da versão também.

O metadado do pacote marca o sistema operacional como independente. Windows é testado no CI em push/PR (3.10/3.13) e macOS arm64 no semanal/manual (3.10/3.13); iOS/iPadOS (a-Shell) e Termux não têm matriz no CI — funcionar neles é decisão de projeto e a validação é no aparelho real. Consulte [[Cross-platform]] e [[Instalação e uso]]. **Pendência honesta:** a validação da 0.10.6 no aparelho real (iPhone/a-Shell e Termux) e com contas reais nos programas consumidores (qobuz/tidal) é manual e não é provada pelo CI; o núcleo em si não tem conta nem login.

## Estado das versões

Versão publicada no PyPI: **0.10.6** (2026-12-25, release `v0.10.6` com notas integrais do artifact do changelog automático). A `master` traz o mesmo código da 0.10.6 — commits posteriores à tag são só documentação pós-release (README/docs/wiki/CHANGELOG/SKILL), sem nova versão e sem código não lançado; quem instala do PyPI e quem usa a `master` rodam o mesmo núcleo.

- **0.10.6** (2026-12-25): formato/local das letras independentes no papel do núcleo (`lyrics_format=lrc|ttml|ambos`, `lyrics_location=embutida|arquivo|ambos`, padrão `lrc`+`embutida`; TTML embutido em `LYRICS_TTML` com tradução no `<head>`, arquivo sidecar `.lrc`/`.ttml`, campo `LYRICS-<LANG>` só da tradução sem deslocar a principal LRC intercalada, `lyrics_ttml=true` legado migra para ambos/ambos, retroativo sem rede só acrescentando o derivável inequívoco).
- **0.10.5** (2026-12-25): buffer ordenado do Atalho no papel do núcleo (etapas completas de um item antes das do próximo, na ordem total com numeração geral no misto, 1 s por tela, sem intercalar e sem descartar/coalescer etapa; `Pronta ✓`/`Falha` na ordem do item).
- **0.10.4** (2026-12-25): progresso escalonado do Atalho no papel do núcleo (`ultra_core.atalho`: `tela_etapa_escalonada`/`FilaTelasEtapa`/`titulo_andamento`/`etapa_letra`, provedor + sincronia numa tela só, etapa inteira em ≤ 32, Pronta/Falha sem descarte; orquestrador não sobrescreve o andamento nem zera o anel).
- **0.10.3** (2026-12-25): anel do Atalho cumulativo na rodada (fila/direto/retry nunca zeram entre links — era o timeout do álbum pelo Atalho; base ao delegado em `ULTRA_DL_FILA_ANEL`, reserva de denominador estável, piso do já enviado).
- **0.10.2** (2026-12-24): mix do Tidal (`tidal.com/mix/<id>`, `browse/mix`, `listen`/`tidal://`) com paridade de playlist na fila/nome/retry/Atalho/terminal e restauração de handler de sinal sem atropelar troca interna.
- **0.10.1** (2026-12-24): API compartilhada de FFmpeg (`ultra_core.ffmpeg`, descoberta/sonda única com `ffmpeg_location`) e repin do changelog automático para `e83b2578`.
- **0.10.0** (2026-12-24): acumulado desde a 0.9.4 — fila única compartilhada com retry que baixa o que faltou, direto do Atalho com resumo total único, banner de 32 caracteres com nome em qualquer porta, COMMENT com categorias/endereço fixo, aviso de demora, desempenho dos outros modos, cobertura reforçada, canário de Python futuro ativo, artifact do changelog automático, Ruff unificado + pre-commit e modelos coláveis de todos os workflows.
- **0.9.4/0.9.3** (2026-12-22): cross-platform do núcleo, utilidades puras (`httpx[http2,socks]`, `aiolimiter`/`filelock`/`wcwidth`), tradução automática opt-in das letras, raiz do caminho multibyte e contrato de backup sem segredos. **0.9.2** (2026-12-21): orquestrador `udl`/`ultra-dl`.

Confira sempre o PyPI antes de anunciar publicação.

As APIs estão na série 0.x e podem mudar entre versões menores. Consumidores devem declarar uma faixa compatível e conferir a versão publicada antes de atualizar.

## Histórico funcional registrado

| Versão no CHANGELOG | Recurso principal |
|---|---|
| 0.2.0 | Tags e metadados FLAC, MP3 e M4A. |
| 0.3.0 | Biblioteca local: catálogo, dedup, sentinela, nomes e scan. |
| 0.4.0–0.4.1 | Terminal/UI, base comum de configuração e ajustes de cores nos painéis. |
| 0.5.0 | Capa Apple, arquivos auxiliares e MusicBrainz opt-in. |
| 0.6.0 | Primitivas compartilhadas de apresentação. |
| 0.7.0 | Resumo estruturado de download e preservação do `UNSYNCEDLYRICS`. |
| 0.8.0 | Qualidade real e agregação de itens mistos. |
| 0.8.2 | Análise local de ReplayGain com FFmpeg opcional. |
| 0.8.3–0.8.4 | Letras bilíngues e preflight neutro de diretórios de download. |
| 0.9.0–0.9.1 | Pool de workers com backpressure (`run_pool`), TaskGroup no 3.11+ e caminho manual no 3.10, contrato fechado de erro fatal/cancelamento e `is_fatal`. |
| 0.9.2 | Orquestrador `udl` com home de logo/versão cinza e `search` perguntando a plataforma, accent nomeado, painel LINKS segmentado + COMMENT destrinchado + OPÇÃO ALTERADA, desempenho medido (pool, executores dedicados, relatório cache/coalescência, capa dedup/cache/streaming, SQLite/scan/texto), portões bloqueantes, matriz CI Python 3.10–3.15. |
| 0.9.3 | Cross-platform (Windows/macOS/Linux/iOS/Termux): `ultra_core.plataforma`, pastas nativas com migração, `ultra_core.cache`, `doctor --json`/`completion powershell`/`config backup`/`fila --tentativas`, CI Windows em push/PR e macOS só semanal/manual; caça a bugs do orquestrador/plataforma; utilidades puras (`httpx[http2,socks]`, `aiolimiter`/`filelock`/`wcwidth`); tradução automática opt-in das letras. |

| 0.9.4 | Correção da raiz do `ajustar_caminho_total` multibyte (sem laço infinito; extensão curta preservada) e do contrato de backup sem segredos (`config.ini.backup.ini`, sufixo ` (2)` sem sobrescrever, proxy/webhook/ntfy e continuação multilinha redigidos); `definir_no_texto`, `resolver_colisao` (255 bytes com sufixo) e truncadores corrigidos na mesma classe. |
| 0.10.0 | Fila única compartilhada + retry que baixa o que faltou, direto do Atalho com resumo total único, banner de 32 caracteres com nome em qualquer porta, COMMENT com categorias, aviso de demora, desempenho, canário de Python futuro, artifact do changelog, Ruff unificado + pre-commit, modelos de workflows. |
| 0.10.1 | API compartilhada de FFmpeg (`ultra_core.ffmpeg`) e repin do changelog automático (`e83b2578`). |
| 0.10.2 | Mix do Tidal com paridade de playlist e restauração de handler de sinal sem atropelar troca interna. |
| 0.10.3 | Anel do Atalho cumulativo na rodada (timeout do álbum pelo Atalho). |
| 0.10.4 | Progresso escalonado do Atalho no papel do núcleo (`ultra_core.atalho`). |
| 0.10.5 | Buffer ordenado do Atalho no papel do núcleo (etapas por item na ordem total, sem intercalar/descartar). |
| 0.10.6 | Formato/local das letras independentes (`lyrics_format`/`lyrics_location`), TTML embutido/arquivo e campo `LYRICS-<LANG>` só da tradução. |

As alterações de cada versão estão nas seções datadas do `CHANGELOG.md`, que é a fonte detalhada; esta tabela é o resumo.

## Fluxo ao alterar

1. Atualize testes para cobrir o comportamento alterado sem depender de rede real.
2. Atualize `README.md`, `CHANGELOG.md` e as páginas de wiki afetadas sem contradizer o código.
3. Execute as verificações configuradas no `pyproject.toml` e confira os workflows aplicáveis.
4. Publique uma release somente depois de validar a versão e as notas dessa release.

O pacote inclui `ultra_core/py.typed`. A licença declarada é GPL-3.0-or-later; consulte `LICENSE` para o texto aplicável.
