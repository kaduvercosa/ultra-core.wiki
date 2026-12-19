# Módulos

## `ultra_core.ui` e `ultra_core.ui.apresentacao`

O mesmo terminal nos dois programas: caixas coloridas com `accent_color`, árvore de downloads paralelos com bloco atômico e painéis para home, ajuda e `doctor`. É só biblioteca padrão (ANSI à mão, sem colorama nem prompt_toolkit).

A **apresentação unificada** define o desenho de todos os modos: painel com conteúdo e teto de 72 colunas, pares `rótulo: valor` com o rótulo na cor de destaque, legenda de cores, bloco por item com status (`[+]`/`[-]`/`[!]`) e diff por campo, e resumo com conclusão e comando sugerido. O **resumo final de download** (`resumo_download`) mostra os primeiros 5 itens mais `… e mais N faixas` (falhas e puladas sempre todas), qualidade e diagnóstico em frase única e decimais com vírgula.

Peças públicas: `TerminalUI`, `escolher_accent`, `BlocoItem`, `DiffCampo`, `ItemResumo`, `LinhaResumo`.

## `ultra_core.configuracao`

Uma tabela única de chaves do `config.ini`, com migração das chaves antigas dos dois programas. Recebe caminho e seção de quem chama. Credenciais ficam fora da tabela e do `set` genérico.

## `ultra_core.tags`

`gravar_tags`, `ler_tags` e `ler_capa` para FLAC, MP3 e M4A, a partir de um dicionário estilo Vorbis. Capa embutida nos três formatos, USLT com idioma, campos multivalorados (com quebra protegida de nomes com vírgula) e tags de link derivadas do COMMENT.

**Preservação por padrão:** gravar não apaga tags existentes fora do dicionário, nem IDs e links de outro serviço, nem a capa. Limpeza total só com `OpcoesTags(preservar_desconhecidas=False)`.

## `ultra_core.letras`

Cascata de 11 fontes: Qobuz, LrcRed, BetterLyrics, BiniLyrics, Musixmatch, Unison, LyricsPlus, SimpMusic, LRCLIB, KuGou e Megalobiz. Só letra sincronizada é aceita. Inclui traduções TTML (BiniLyrics e afins), tradução do Musixmatch com checagens de completude, versão e idioma, gravação em metadata (preservando o frame `UNSYNCEDLYRICS` de outro programa) e em `.lrc` com pausas `♪ ♪ ♪`, e HTTP resiliente (cooldown de 429, orçamento de espera por fonte).

## `ultra_core.biblioteca`

| Submódulo | O que faz |
|---|---|
| `catalogo.LibraryDB` | `library.db` com schema único v6 (WAL, índices). Bancos Tidal v1 e Qobuz v5 migram sem perda |
| `dedup` | banco de dedup único (`qobuz_dl.db`/`tidal_dl.db`), só `sqlite3` da stdlib |
| `sentinela` | `.streamrip.json` com payload único, compatível com os antigos |
| `nomes` | templates padrão, sanitização fullwidth, reservados do Windows, truncamento, explícito, título base, release type |
| `scan` | varredura disco ⇄ catálogo: ID de tag, UPC, nome, fuzzy para revisão, multi-disco, adoção e reconciliação |

## `ultra_core.qualidade`

Bits, taxa e bitrate só aparecem quando são reais e conhecidos, nunca o teto do nível configurado. `QualidadeReal` traz os rótulos únicos (`rotulo_curto`, `rotulo_longo`, `rotulo_pasta`). `agregar_qualidades` junta álbuns mistos sem mentir e `sondar_qualidade` lê o arquivo real com mutagen (sem ffprobe). O probe nunca deduz Atmos pelo contêiner: `ec-3` volta `EAC3`, e quem sabe pela API constrói `QualidadeReal(atmos=True)`.

## `ultra_core.replaygain`

`analisar_replaygain` mede o arquivo com FFmpeg (EBU R128) sem alterar o áudio: ganho de faixa em relação a -18 LUFS e pico convertido para a escala linear de `REPLAYGAIN_TRACK_PEAK`. O FFmpeg não é dependência. Sem ele, ou sem medidas úteis, devolve `None`. Quem chama decide quando preencher as tags.

## `ultra_core.apple`, `auxiliares` e `musicbrainz`

- `apple`: capa Apple HQ e links do Apple Music, com prova de identidade por UPC/ISRC. Serviço-específico entra por `VocabularioApple`. Pillow é opcional.
- `auxiliares`: `<Álbum> - Tracklist.txt`, `.report.json` + `report.html` e `collection_index.jsonl`.
- `musicbrainz`: IDs do MusicBrainz, opt-in.
