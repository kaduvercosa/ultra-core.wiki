# Desenvolvimento e versões

Clone o repositório e instale o pacote em modo editável com as ferramentas de desenvolvimento:

```bash
git clone https://github.com/kaduvercosa/ultra-core.git
cd ultra-core
python -m pip install -e ".[dev]"
python -m pytest -q
ruff check .
mypy ultra_core
vulture ultra_core --min-confidence 80
```

Os testes ficam em `tests/` e são offline, sem rede real. `pyproject.toml` configura pytest com cobertura sempre medida e piso de 74% (cair abaixo derruba a suíte), Ruff `E,W,F,I,B,SIM,C4,RET,PIE,RUF,UP` com limite de linha 110, mypy com alvo Python 3.10 e baseline parcial (`ultra_core.letras.engine`, `ultra_core.letras.provedores_extra` e `ultra_core.http_resiliente` em `ignore_errors` até serem tipados; Pillow/rapidfuzz opcionais com `ignore_missing_imports`) e Vulture `--min-confidence 80`. No workflow `qualidade.yml`, Ruff, mypy e Vulture são todos **bloqueantes**. Há ainda teste de sincronia de versão (`__version__` × README × CHANGELOG × SKILL.md) e o benchmark reproduzível dos caminhos assíncronos em `benchmarks/bench_assincrono.py` (`python benchmarks/bench_assincrono.py`).

Para rodar isoladamente os testes do preflight de diretórios, use `python -m pytest -q tests/test_auxiliares_destinos.py`. Eles exercitam criação e escrita real no destino, remoção do arquivo temporário, fallback e motivo, causas de falha e chamadas concorrentes no mesmo diretório.

## CI, plataformas e publicação

O workflow `tests.yml` roda em Ubuntu na matriz **Python 3.10, 3.11, 3.12, 3.13, 3.14 e 3.15** em pushes, pull requests, execução manual e `workflow_call`, gerando JUnit XML como artefato por versão. `qualidade.yml` (Ruff + mypy + Vulture bloqueantes) roda em pushes, pull requests, semanalmente e manualmente. `pypi.yml` publica após release publicada ou execução manual, com trusted publishing, e **falha antes do build se a tag não for `v<__version__>`**. `changelog.yml` gera as notas da release pelo changelog automático do GitHub — release nova não tem descrição manual. `.github/dependabot.yml` mantém dependências; PR do Dependabot passa pelos mesmos portões, sem auto-merge.

**Canary:** o ultra-core não tem workflow canary — ele não fala com API de serviço nenhuma. Quem tem canary (alerta quando a API muda) são os programas consumidores, `qobuz-dl-ultra` e `tidal-dl-ultra`, cada um no seu repositório; o do tidal roda sem conta nem secrets de credencial, só com os secrets de e-mail do alerta.

**Merge só com tudo correto:** CI verde em toda a matriz, apontamentos de review (inclusive devin-ai) resolvidos ou provados sem defeito, conflitos resolvidos e revalidados, nada pendente conhecido. Publicação (tag/release/PyPI) é decisão separada do merge, e o número da versão também.

O metadado do pacote marca o sistema operacional como independente, mas os workflows não testam Windows, macOS, iOS ou iPadOS. O código inclui tratamento para alguns detalhes POSIX/Windows e tem como objetivo funcionar no a-Shell, porém esse objetivo não é uma matriz de compatibilidade validada. Consulte [[Instalação e uso]] para dependências e extras.

## Estado das versões

Versão publicada no PyPI: **0.9.1** (2026-12-20; pool com backpressure e contrato de erro fatal/cancelamento). A branch `main` está à frente do publicado, sem bump — tudo sob “Em desenvolvimento” no `CHANGELOG.md`: orquestrador `udl`/`ultra-dl` com aviso de programa ausente por dispositivo, `python3 -m ultra_core` e home inicial com logo `ULTRA`/`CORE` em accent e versão em cinza (ajuda de comando próprio abre a home sem executar a ação; `--help` como valor é dado); `accent_color` nomeado sem bloquear; painel LINKS com links segmentados clicáveis dentro do retângulo (sem clique, URL pura fora da caixa) e COMMENT destrinchado no inspect/diff; painel OPÇÃO ALTERADA; `udl search` sem `--em` perguntando a plataforma em painel (**Buscar onde?** 1 Qobuz/2 Tidal/3 Ambos, termo posicional só ao tidal) e reparo de programa quebrado mirando o Python do venv do irmão, com sonda `--version` cacheada sem mascarar dessincronia; compatibilidade dos shims/`Optional` e orquestrador sem traceback cru em programa quebrado; portões de qualidade bloqueantes e matriz CI Python 3.10–3.15; e desempenho medido (pool com fila interna; executores dedicados `disco`/`sqlite`/`cpu` fora do executor padrão; relatório com cache/coalescência e fsync por chamada; capa Apple com dedup em voo, cache por sessão e teto em streaming; `upsert_albums` em lote, dedup sem init por faixa, scan sem stat/abertura dupla e texto linear; números no CHANGELOG, em [[Módulos#desempenho|Módulos]] e em `benchmarks/bench_assincrono.py`). Essas fatias só chegam a quem instala do PyPI numa publicação futura; quem usa o núcleo editável já as tem. O README da `main` já descreve esse estado (o título “O que tem aqui (0.9.1)” não significa que tudo ali esteja no 0.9.1 do PyPI). Confira sempre o PyPI antes de anunciar publicação.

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
| main (não publicado) | Orquestrador `udl` com home de logo/versão cinza e `search` perguntando a plataforma, accent nomeado, painel LINKS segmentado + COMMENT destrinchado + OPÇÃO ALTERADA, desempenho medido (pool, executores dedicados, relatório cache/coalescência, capa dedup/cache/streaming, SQLite/scan/texto), portões bloqueantes, matriz CI Python 3.10–3.15. |

As alterações ainda não lançadas estão sob “Em desenvolvimento” no `CHANGELOG.md`, que é a fonte detalhada; esta tabela é o resumo.

## Fluxo ao alterar

1. Atualize testes para cobrir o comportamento alterado sem depender de rede real.
2. Atualize `README.md`, `CHANGELOG.md` e as páginas de wiki afetadas sem contradizer o código.
3. Execute as verificações configuradas no `pyproject.toml` e confira os workflows aplicáveis.
4. Publique uma release somente depois de validar a versão e as notas dessa release.

O pacote inclui `ultra_core/py.typed`. A licença declarada é GPL-3.0-or-later; consulte `LICENSE` para o texto aplicável.
