# Desenvolvimento e versões

```bash
git clone https://github.com/kaduvercosa/ultra-core.git
cd ultra-core
pip install -e ".[dev]"
pytest
ruff check .
mypy ultra_core
vulture ultra_core --min-confidence 80
```

Os testes ficam em `tests/` e nunca tocam a rede real. O pacote publica `py.typed`. Alguns módulos ainda estão numa lista de tolerância do mypy (`letras.engine`, `letras.provedores_extra`, `http_resiliente`) e devem ser corrigidos aos poucos.

## Quando o núcleo muda

Os programas fixam uma faixa estreita da versão (o tidal-dl-ultra usa `ultra-core>=0.8.2,<0.9`), porque a API ainda é 0.x. Fluxo sugerido ao lançar uma versão nova:

1. Atualize o `CHANGELOG.md`.
2. Publique no PyPI.
3. Só então suba o piso nos dois programas.

## Histórico dos módulos

| Versão | O que entrou |
|---|---|
| 0.2.0 | `ultra_core.tags` |
| 0.3.0 | `ultra_core.biblioteca` |
| 0.4.0 | UI/terminal compartilhado e base de configuração |
| 0.5.0 | capa Apple HQ e links do Apple Music |
| 0.6.0 | apresentação unificada |
| 0.7.0 | resumo final de download unificado |
| 0.8.0 | qualidade real do conteúdo |
| 0.8.2 | análise local de ReplayGain |

O histórico detalhado está no [`CHANGELOG.md`](https://github.com/kaduvercosa/ultra-core/blob/main/CHANGELOG.md), e o guia geral do projeto no [`SKILL.md`](https://github.com/kaduvercosa/ultra-core/blob/main/SKILL.md).
