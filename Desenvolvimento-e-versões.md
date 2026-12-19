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

Os testes ficam em `tests/` e são offline; o projeto marca testes unitários sem rede real. `pyproject.toml` configura pytest, Ruff com `E9,F` e limite de linha 110, mypy com Python 3.10 e baseline parcial, e Vulture. `ultra_core.letras.engine`, `ultra_core.letras.provedores_extra` e `ultra_core.http_resiliente` estão atualmente na lista `ignore_errors` do mypy. No workflow `qualidade.yml`, mypy e Vulture são `continue-on-error`; o Ruff é etapa bloqueante.

Para rodar isoladamente os testes do preflight de diretórios, use `python -m pytest -q tests/test_auxiliares_destinos.py`. Eles exercitam criação e escrita real no destino, remoção do arquivo temporário, fallback e motivo, causas de falha e chamadas concorrentes no mesmo diretório.

## CI, plataformas e publicação

O workflow `tests.yml` roda em Ubuntu para Python 3.10, 3.11, 3.12 e 3.13 em pushes, pull requests e execução manual. Há também `workflow_call` para outros workflows. `qualidade.yml` roda em pushes e pull requests para `main`/`master`, semanalmente e manualmente. `pypi.yml` publica após release publicada ou execução manual, em `ubuntu-latest` com Python 3.12 e trusted publishing; os testes são executados antes da publicação.

O metadado do pacote marca o sistema operacional como independente, mas os workflows não testam Windows, macOS, iOS ou iPadOS. O código inclui tratamento para alguns detalhes POSIX/Windows e tem como objetivo funcionar no a-Shell, porém esse objetivo não é uma matriz de compatibilidade validada. Consulte [[Instalação e uso]] para dependências e extras.

## Estado das versões

No checkout auditado, `ultra_core.__version__` declara `0.8.4`, e o README associa o preflight `ultra_core.auxiliares.destinos` a essa versão. A tag Git mais recente disponível localmente é `v0.8.3`; o CHANGELOG tem entradas de release até `0.8.2` e não descreve uma seção de release para `0.8.3` ou `0.8.4`. A versão do código e o README não confirmam que `0.8.4` tenha sido publicada no PyPI. Verifique o PyPI antes de anunciar publicação.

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

Este é o histórico que o CHANGELOG registra, não uma reconstrução de notas ausentes da tag 0.8.3. As alterações ainda não lançadas estão sob “Em desenvolvimento” no `CHANGELOG.md`.

## Fluxo ao alterar

1. Atualize testes para cobrir o comportamento alterado sem depender de rede real.
2. Atualize `README.md`, `CHANGELOG.md` e as páginas de wiki afetadas sem contradizer o código.
3. Execute as verificações configuradas no `pyproject.toml` e confira os workflows aplicáveis.
4. Publique uma release somente depois de validar a versão e as notas dessa release.

O pacote inclui `ultra_core/py.typed`. A licença declarada é GPL-3.0-or-later; consulte `LICENSE` para o texto aplicável.
