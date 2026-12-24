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

O workflow `tests.yml` roda em Ubuntu na matriz **Python 3.10, 3.11, 3.12, 3.13, 3.14 e 3.15** em pushes, pull requests, execução manual e `workflow_call`, gerando JUnit XML como artefato por versão. O `tests-crossplatform.yml` roda a suíte em **Windows em push/PR e macOS arm64 (`macos-latest`) só no semanal (segunda 06:00 UTC) e no botão manual, Python 3.10 e 3.13**, também com JUnit por job — macOS em PR ficava na fila do GitHub e cancelava sem rodar; o modelo dele mora em `docs/ci-colavel/` e a cópia ativa em `.github/workflows/` — os dois devem ficar sincronizados. `publicar-wiki.yml` é manual (`workflow_dispatch`): publica as páginas da branch temporária `wiki-publicacao-temp` (`wiki-temp/`, sparse checkout) na wiki com `rsync --delete` e apaga a branch após publicar com sucesso (mantém se falhar); foi o último workflow a sair do `actions/checkout@v4` — desde 2026-12-24 todos usam **`actions/checkout@v7`**, com modelo idêntico em `docs/ci-colavel/publicar-wiki.yml`. `ruff.yml` é o **Ruff unificado num workflow só** (modelo idêntico em `docs/ci-colavel/ruff.yml`): job `conferir` em push/PR na `master`, semanal e manual sem `corrigir`, com `ruff check .` + `ruff format --check .` no repositório inteiro; job `corrigir` só manual com `corrigir: true`, rodando `ruff check --select I --fix`, `ruff check . --fix` e `ruff format .` com commit automático e redisparo da validação. `qualidade.yml` (mypy + Vulture bloqueantes, sem Ruff) roda em pushes, pull requests, semanalmente e manualmente. `pypi.yml` publica após release publicada ou execução manual, com trusted publishing, e **falha antes do build se a tag não for `v<__version__>`**. `changelog.yml` gera as notas da release pelo changelog automático do GitHub e publica o resultado como artifact `changelog-<tag>` com um único `changelog.md` integral — release nova nasce com corpo vazio e só recebe esse texto, sem descrição manual (prova real do artifact só na próxima tag). A branch padrão é **`master`** (renomeada de `main`, que foi apagada sem commits únicos; triggers dos workflows só em `master` e badge do Codecov em `master`). `.github/dependabot.yml` mantém dependências (pip + github-actions, semanal) e etiqueta os PRs com os labels **`dependencies`/`github-actions`/`python`**; PR do Dependabot passa pelos mesmos portões, sem auto-merge.

**Canary:** o ultra-core não tem workflow canary — ele não fala com API de serviço nenhuma. Quem tem canary (alerta quando a API muda) são os programas consumidores, `qobuz-dl-ultra` e `tidal-dl-ultra`, cada um no seu repositório; o do tidal roda sem conta nem secrets de credencial, só com os secrets de e-mail do alerta.

**Merge só com tudo correto:** CI verde em toda a matriz, apontamentos de review (inclusive devin-ai) resolvidos ou provados sem defeito, conflitos resolvidos e revalidados, nada pendente conhecido. Publicação (tag/release/PyPI) é decisão separada do merge, e o número da versão também.

O metadado do pacote marca o sistema operacional como independente. Windows é testado no CI em push/PR (3.10/3.13) e macOS arm64 no semanal/manual (3.10/3.13); iOS/iPadOS (a-Shell) e Termux não têm matriz no CI — funcionar neles é decisão de projeto e a validação é no aparelho real. Consulte [[Cross-platform]] e [[Instalação e uso]]. **Pendência honesta:** a validação da 0.9.4 no aparelho real (iPhone/a-Shell e Termux) e com contas reais nos programas consumidores (qobuz/tidal) é manual e não é provada pelo CI; o núcleo em si não tem conta nem login.

## Estado das versões

Versão publicada no PyPI: **0.9.4** (2026-12-22, release `v0.9.4`). A 0.9.2 (2026-12-21) reuniu orquestrador `udl`/`ultra-dl` com home de logo/versão cinza e `search` perguntando a plataforma, accent nomeado, painel LINKS segmentado + COMMENT destrinchado + OPÇÃO ALTERADA, desempenho medido (pool, executores dedicados, relatório cache/coalescência, capa dedup/cache/streaming, SQLite/scan/texto), portões bloqueantes e matriz CI Python 3.10–3.15. A **0.9.3 foi publicada** em 2026-12-22 — o acumulado desde a 0.9.2 está fechado na seção `0.9.3` do `CHANGELOG.md`: cross-platform do núcleo (novo `ultra_core.plataforma`, pastas nativas com migração do legado, `ultra_core.cache` com TTL, `udl` com `doctor --json` expandido/`completion powershell`/`hooks exemplos`/`config backup`/`fila rodar --tentativas`, CI Windows/macOS ativo; veja [[Cross-platform]]) caça a bugs do orquestrador/plataforma (dica de reparo editável com o interpretador do dispositivo, arquivo sem extensão não sombreia o `.exe` do `PATHEXT` no Windows, `find_spec` com guarda, filho morto por sinal entrega `128 + sinal`) utilidades puras (`httpx[http2,socks]` declarado; `ultra_core.utilidades` com `aiolimiter` no MusicBrainz, `filelock` na trava do `.report.json` e `wcwidth` na largura da UI, com reserva só-stdlib) e tradução automática opt-in das letras (`lyrics_auto_translation=false` por padrão; sem tradução humana, a melhor letra ganha tradução do Google Tradutor web não oficial, com as linhas enviadas ao Google, COMMENT nomeando `tradução automática` e fail-open total). A **0.9.4** (2026-12-22) corrige a raiz dos contornos dos irmãos: `ajustar_caminho_total` não entra mais em laço infinito com componente multibyte com ponto em base longa (cada passo encolhe em caracteres, extensão curta de verdade como `.flac` continua preservada, sufixo longo depois do ponto é tratado como nome), `backup_sem_segredos` adota o contrato dos programas (`config.ini.backup.ini` ao lado do config, sufixo ` (2)` sem sobrescrever por criação exclusiva, `proxy`/`webhook_url`/`ntfy` redigidos, continuação multilinha virando `<redacted>` legível), `definir_no_texto` não apaga a opção recuada seguinte nem deixa continuação órfã, `resolver_colisao` respeita os 255 bytes com o sufixo ` (2)` e os truncadores respeitam o limite pedido. Confira sempre o PyPI antes de anunciar publicação.

> **Na `master`, ainda não lançado** (conferido em 2026-12-24,
> head `64987b6`, só a branch `master`): **aviso de demora**
> (`ultra_core.demora` — API `configurar_demora`/`vigiar`/
> `vigiar_async`/`postfix_sem_dados`/`tela_espera_atalho`/
> `resumo_esperas`, ambiente `ULTRA_CORE_DEMORA=off|quiet|json`;
> ver [[Módulos#ultra_coredemora|Módulos]]), com isolamento do
> vigia global nos testes (`tests/conftest.py`, fixture autouse
> que reinicia o vigia e tira `ULTRA_CORE_DEMORA` do ambiente
> durante cada teste — produção intacta); fila única
> compartilhada com `adicionar`/`retry`/Atalho em 32 caracteres
> e **resultado do Atalho só o resumo total da fila**
> ([[Fila-compartilhada]]); COMMENT com categorias e endereço
> fixo (`ultra_core.comentario`); desempenho dos outros modos;
> auditoria de Python futuro (3.15t/3.16-dev, canário
> semanal/manual ativo) com encoding UTF-8 de subprocesso; e o
> workflow de changelog publicando artifact `changelog-<tag>`
> com o `changelog.md` integral para a próxima release. No
> repositório (sem efeito no pacote instalado): branch padrão
> `master`, Ruff unificado em `ruff.yml`, `actions/checkout@v7`
> em todos os workflows e labels do Dependabot. Nada disto está
> no PyPI: quem instala recebe a 0.9.4.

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

As alterações da 0.9.3 e da 0.9.4 estão nas seções `0.9.3 - 2026-12-22` e `0.9.4 - 2026-12-22` do `CHANGELOG.md`, que é a fonte detalhada; esta tabela é o resumo.

## Fluxo ao alterar

1. Atualize testes para cobrir o comportamento alterado sem depender de rede real.
2. Atualize `README.md`, `CHANGELOG.md` e as páginas de wiki afetadas sem contradizer o código.
3. Execute as verificações configuradas no `pyproject.toml` e confira os workflows aplicáveis.
4. Publique uma release somente depois de validar a versão e as notas dessa release.

O pacote inclui `ultra_core/py.typed`. A licença declarada é GPL-3.0-or-later; consulte `LICENSE` para o texto aplicável.
