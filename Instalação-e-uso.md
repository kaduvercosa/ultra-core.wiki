# Instalação e uso

Se você só quer **baixar música**, instale um dos programas: o `ultra-core` vem junto como dependência. Instale o núcleo sozinho se for desenvolver algo em cima dele.

```bash
pip install ultra-core
pip install "ultra-core[covers]"   # Pillow: prova a identidade da capa Apple pela imagem
pip install "ultra-core[speed]"    # rapidfuzz: acelera o fuzzy do scan (sem ele, difflib)
pip install "ultra-core[all]"      # os dois
```

## Exemplos

**Terminal e cabeçalho de download**

```python
from ultra_core.configuracao import ler_config, ler_valores
from ultra_core.ui import TerminalUI

valores = ler_valores(ler_config("config.ini"), "meuservico")
ui = TerminalUI(accent=valores["accent_color"], estilo_caixa="round")
ui.header("ÁLBUM", [("Título", titulo), ("Qualidade", qualidade)])
```

**Gravar tags**

```python
from ultra_core.tags import OpcoesTags, VocabularioServico, gravar_tags

vocabulario = VocabularioServico(
    nome_fonte="MeuServico",
    chave_id_faixa="MEUSERVICOTRACKID",
    links=(("Faixa MeuServico:", "MEUSERVICO_TRACK_URL", "MeuServico (faixa)"),),
)
gravar_tags("faixa.flac", {"TITLE": "Faixa", "ARTIST": "A, B"},
            capa=bytes_da_capa, opcoes=OpcoesTags(idioma_uslt="pt"),
            vocabulario=vocabulario)
```

**Buscar letras**

```python
from ultra_core.letras import LyricsEngine, OpcoesLetra

engine = LyricsEngine(
    settings=OpcoesLetra(lyrics_translation_lang="pt"),
    user_agent="meu-programa/1.0 (https://exemplo.invalid)",
)
```

**Qualidade real e ReplayGain**

```python
from ultra_core.qualidade import agregar_qualidades, sondar_qualidade
from ultra_core.replaygain import analisar_replaygain

agregado = agregar_qualidades(sondar_qualidade(p) for p in arquivos)
pasta = f"{album} {agregado.tag_pasta}"      # "Álbum [FLAC 24/96 · 16/44.1]"
medicao = analisar_replaygain("faixa.flac")  # None se não houver FFmpeg ou medida útil
```

## Variáveis de ambiente

`ULTRA_CORE_MXM_TRADUCAO=off` e `ULTRA_CORE_MXM_ISRC=off` desligam a tradução e o ISRC do Musixmatch. Os nomes antigos `QOBUZ_DL_MXM_*` continuam aceitos.
