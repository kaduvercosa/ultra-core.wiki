# Instalação e uso

Se você quer baixar música, instale o programa do serviço (`qobuz-dl-ultra` ou `tidal-dl-ultra`), que declara o ultra-core como dependência — é por ela que o comando único `udl`/`ultra-dl` chega junto, sem pacote novo, quando o núcleo instalado já o traz (veja [[Orquestrador udl]]). Instalar `ultra-core` sozinho disponibiliza a biblioteca Python, mas não um downloader. Atenção ao estado real: a **0.10.6 do PyPI (2026-12-25) traz o orquestrador, o cross-platform, a fila única, o aviso de demora, o progresso escalonado e o buffer ordenado do Atalho e o formato/local das letras independentes (LRC/TTML embutida ou arquivo)** ([[Cross-platform]]) — `udl`/`ultra-dl` e `python3 -m ultra_core` vêm com `pip install ultra-core` (o orquestrador desde a 0.9.2; versões 0.9.1 e abaixo não o trazem). Com o orquestrador presente e sem os programas irmãos instalados, o `udl` só avisa como baixar cada um no seu dispositivo.

```bash
python -m pip install ultra-core
```

O pacote requer **Python 3.10 a 3.15** (no iPhone/iPad, o a-Shell roda Python 3.13). As dependências obrigatórias declaradas são `httpx[http2,socks]>=0.24`, `aiolimiter>=1.1`, `filelock>=3.13`, `wcwidth>=0.2.5`, `mutagen>=1.45` e `tqdm>=4.62` (declaradas desde a 0.9.3 publicada; a 0.9.2 declarava só `httpx`, `mutagen` e `tqdm`). Elas são pacotes Python, sem etapa de compilação exigida pelo projeto.

## Extras opcionais

```bash
python -m pip install "ultra-core[covers]"  # Pillow: comparação visual de capas Apple
python -m pip install "ultra-core[speed]"   # rapidfuzz: acelera fuzzy do scan
python -m pip install "ultra-core[all]"     # covers + speed
```

Sem Pillow, a imagem da capa Apple não tem prova visual; as verificações de texto e metadados permanecem. Sem `rapidfuzz`, o scan usa `difflib`. FFmpeg não é extra nem dependência Python: é necessário apenas para a análise de ReplayGain e deve estar disponível no `PATH` ou ser passado à função.

O `pyproject.toml` declara Python 3.10–3.15 e classifica o pacote como independente de sistema operacional. O workflow `tests.yml` executa Linux/Ubuntu na matriz Python 3.10, 3.11, 3.12, 3.13, 3.14 e 3.15, e o `tests-crossplatform.yml` executa Windows em push/PR e macOS arm64 só no semanal/manual, em Python 3.10 e 3.13. A compatibilidade com a-Shell em iOS/iPadOS é decisão de projeto (dependências Python puro, caminhos em `Documents`, `asyncio.TaskGroup` no 3.13 do aparelho e caminho manual equivalente no 3.10); não há matriz de testes no aparelho iOS nem no Termux — validação nesses ambientes é no aparelho real.

## Instalação por dispositivo

Os programas ultra (e o núcleo junto) instalam por pip em todos os aparelhos. O `udl doctor` detecta o dispositivo e mostra o comando certo quando um programa falta:

| Dispositivo | Instalar (exemplo qobuz; troque o pacote para o tidal) |
|---|---|
| iOS/iPadOS (a-Shell) | `pip install -U qobuz-dl-ultra` |
| Android (Termux) | `pkg install python`, depois `pip install -U qobuz-dl-ultra` |
| Windows | `py -m pip install -U qobuz-dl-ultra` |
| macOS | `python3 -m pip install -U qobuz-dl-ultra` |
| Linux | `python3 -m pip install --user -U qobuz-dl-ultra` (ou `pipx install qobuz-dl-ultra`) |

Depois de instalar, confira com `udl doctor` (ou `python3 -m ultra_core doctor`, quando o entry point ainda não está no PATH). Se o programa já estiver instalado fora do PATH, aponte com `udl config set executavel_qobuz <caminho>` (ou `executavel_tidal`). No a-Shell, a config do orquestrador mora em `Documents/.ultra-dl/config.ini`; fora dele, desde a 0.9.3 publicada, ela mora na pasta nativa de cada sistema (`%APPDATA%` no Windows, Application Support no macOS, XDG no Linux, HOME do app no Termux), com migração do legado sem apagar a origem — veja [[Cross-platform]]. Quem escolhe pasta de downloads e config de cada serviço é o programa irmão — o núcleo recebe os caminhos de quem o chama (veja [[Adotar em outro serviço]]).

### Só o núcleo, por dispositivo

Para usar a biblioteca (e o `udl`) sem um downloader, o comando é o mesmo pip do aparelho, trocando o pacote para `ultra-core`: a-Shell `pip install -U ultra-core`; Termux `pip install -U ultra-core` (após `pkg install python`); Windows `py -m pip install -U ultra-core`; macOS/Linux `python3 -m pip install -U ultra-core` (Linux também aceita `--user` ou `pipx`). Isso **não** instala qobuz/tidal: sem eles, o `udl` avisa o comando de instalação de cada um para o dispositivo detectado, sem bloquear o outro programa.

## Uso das APIs

O núcleo fornece funções e classes que o consumidor chama; a maior parte dos módulos não tem comandos próprios. Exemplos mínimos:

### Terminal e configuração

```python
from ultra_core.configuracao import ler_config, ler_valores
from ultra_core.ui import TerminalUI

valores = ler_valores(ler_config("config.ini"), "meuservico")
ui = TerminalUI(accent=valores["accent_color"], estilo_caixa="round")
ui.header("ÁLBUM", [("Título", titulo), ("Qualidade", qualidade)])
```

O chamador escolhe o arquivo e a seção. Para ler ou editar opções sem importar lógica específica de serviço, use `ler_config()`, `ler_valores()`, `obter()`, `definir()` e `completar()`. Erros de tipo ou faixa são reportados por `ErroConfig`; as opções específicas do aplicativo entram como `extras`.

### Gravar tags

```python
from ultra_core.tags import OpcoesTags, VocabularioServico, gravar_tags

vocabulario = VocabularioServico(
    nome_fonte="MeuServico",
    chave_id_faixa="MEUSERVICOTRACKID",
    links=(("Faixa MeuServico:", "MEUSERVICO_TRACK_URL", "MeuServico (faixa)"),),
)
gravar_tags(
    "faixa.flac",
    {"TITLE": "Faixa", "ARTIST": "A, B"},
    capa=bytes_da_capa,
    opcoes=OpcoesTags(idioma_uslt="pt"),
    vocabulario=vocabulario,
)
```

Os formatos de tags aceitos são FLAC, MP3 e M4A/MP4. O padrão preserva tags existentes que não foram mencionadas; consulte [Tags](/kaduvercosa/ultra-core/wiki/Módulos#ultra_coretags) para opções de remoção e mapeamentos.

### Letras sincronizadas

```python
from ultra_core.letras import LyricsEngine, OpcoesLetra

engine = LyricsEngine(
    settings=OpcoesLetra(lyrics_translation_lang="pt"),
    user_agent="meu-programa/1.0 (https://exemplo.invalid)",
)
try:
    resultado = engine.fetch_and_inject(
        "faixa.flac", artista, titulo, album,
        save_lrc=True, embed_lyrics=True,
        duration=duracao_segundos, isrc=isrc, upc=upc,
    )
finally:
    engine.close()
```

`LyricsEngine` só aceita letras sincronizadas. O consumidor entrega os dados disponíveis e decide formato e local independentes (desde a 0.10.6 publicada: `lyrics_format=lrc|ttml|ambos`, `lyrics_location=embutida|arquivo|ambos`, padrão `lrc`+`embutida`; TTML embutido em `LYRICS_TTML`, arquivo sidecar `.lrc`/`.ttml`, campo `LYRICS-<LANG>` só da tradução). Uma sessão HTTP externa, se injetada, continua pertencendo ao consumidor. A cascata, fontes e ressalvas estão em [Letras](/kaduvercosa/ultra-core/wiki/Módulos#ultra_coreletras).

### Qualidade medida e ReplayGain

```python
from ultra_core.qualidade import agregar_qualidades, sondar_qualidade
from ultra_core.replaygain import analisar_replaygain

agregado = agregar_qualidades(sondar_qualidade(p) for p in arquivos)
rotulo_pasta = agregado.tag_pasta
medicao = analisar_replaygain("faixa.flac")  # None se não houver medição válida
```

ReplayGain não altera o arquivo nem grava tags. Quem chama decide o uso da medição.

## Opções comuns de configuração

`CHAVES_COMUNS` define tipos, defaults e migrações. `directory` e `quality` são escolhas do programa/serviço e não têm default universal no núcleo. Os principais defaults comuns são:

| Área | Chaves e defaults declarados |
|---|---|
| Interface | `accent_color` aceita nome (`red`, `azul-aço`, `menta`…) ou `R;G;B`; nome normaliza para o RGB canônico e valor inválido degrada para o padrão com aviso, sem bloquear o programa; `interactive_layout=auto`; `interactive_sort_date=false`; `progress_bar=true`; `progress_json=false`. |
| Download/rede | `allow_quality_fallback=true`; `default_limit=500`; `max_workers=3` (limites 1–16); `delay=0`; `retries=5` (limites 1–10); `requests_per_minute=240`. |
| Nomes | `folder_format`, `track_format`, `multiple_disc_track_format` e `playlist_folder` usam os templates publicados no módulo `biblioteca.nomes`. |
| Capas | `embed_art=true`; `save_cover_file=true`; `embedded_art_size=org`; `saved_art_size=org`; `og_cover=true`. |
| Arquivos auxiliares | `no_credits=false`; relatórios JSON/HTML e índice da coleção não têm chave comum para desligá-los. |
| MusicBrainz | `musicbrainz=false`; o consumidor ainda precisa chamar a busca para usar a função. |
| Letras | `lyrics=true`; `save_lrc=true`; `lyrics_providers` vazio (todas as fontes); `lyrics_word_sync=false`; `lyrics_translation_lang=pt`; `lyrics_auto_translation=false` (desde a 0.9.3: tradução automática opt-in via Google Tradutor web não oficial, desligada por padrão). |
| Estado | `no_database=false`; `write_sentinel=true`; `disable_keyring=false`. |

A migração reconhece chaves históricas como `default_quality` → `quality`, `no_fallback` → `allow_quality_fallback`, `fetch_lyrics`/`embed_lyrics` → `lyrics`, `no_lrc_files` → `save_lrc`, `cover_size` → tamanhos de capa embutida e salva e `default_folder` → `directory`. Se a chave nova estiver presente, ela prevalece. Leia `CHAVES_COMUNS` no código para tipos, limites e descrições exatas.

## Variáveis de ambiente reconhecidas pelo núcleo

- `ULTRA_CORE_MXM_TRADUCAO=off` desativa a tradução do Musixmatch, mas não a letra sincronizada original. O nome legado `QOBUZ_DL_MXM_TRADUCAO` continua aceito.
- `ULTRA_CORE_MXM_ISRC=off` impede enviar ISRC ao Musixmatch. `QOBUZ_DL_MXM_ISRC` é o nome legado.
- `ULTRA_CORE_SQLITE_WAL=0` desativa WAL nos bancos da biblioteca. `QOBUZ_DL_SQLITE_WAL` é aceito como nome legado.
- `ULTRA_CORE_DEMORA=off|quiet|json` controla o aviso de demora (`ultra_core.demora`, desde a 0.10.0 publicada; presente na 0.10.6 do PyPI): `off` desliga, `quiet` só avisa a partir de 60 s e `json` manda o evento só pelo canal de eventos, sem tocar o stdout. Sem a variável, o vigia padrão escreve em stderr respeitando `NO_COLOR`. Veja [Módulos](/kaduvercosa/ultra-core/wiki/Módulos#ultra_coredemora).
- Para a busca de capa, `VocabularioApple` fornece nomes de ambiente para modo estrito e diário de erros. O vocabulário neutro usa `ULTRA_APPLE_COVER_MATCH` e `ULTRA_APPLE_COVER_ERROS`; o consumidor pode injetar os nomes próprios.

O núcleo não procura nem interpreta credenciais de conta. Aplicativos consumidores resolvem seus próprios arquivos de configuração e autenticação. Para outros serviços, veja [[Adotar em outro serviço]].

## Armazenamento, iCloud e caminhos

O ultra-core não oferece integração com iCloud, sincronização em nuvem nem seletor de armazenamento do dispositivo. Funções de tags, relatórios, banco e auxiliares recebem um caminho ou diretório do chamador; algumas criam arquivos nesse destino. O aplicativo consumidor e o sistema operacional determinam se o caminho aponta para armazenamento local, pasta sincronizada ou outro volume, além de permissões, disponibilidade e política de sincronização. Não atribua ao núcleo uma escolha de armazenamento feita pelo aplicativo.
