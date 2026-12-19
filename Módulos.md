# Módulos

Esta página descreve o que o pacote implementa e o que permanece com quem o integra. Os nomes exportados em cada `__init__.py` e as assinaturas no código são a referência para a API. Exemplos de instalação e configuração estão em [[Instalação e uso]]; decisões de integração estão em [[Adotar em outro serviço]].

## `ultra_core.ui`

A interface de terminal é uma biblioteca reutilizável, não uma CLI pronta. `TerminalUI` oferece mensagens de status, caixas, cabeçalhos, painéis, resumos, formatação de bytes/tempo/velocidade e uma árvore de progresso sequencial ou paralela. O ramo paralelo é escrito como bloco atômico; o contexto por tarefa mantém o índice da faixa. A instância aceita parâmetros de saída, largura, cor, Unicode, `quiet`, `verbose`, estilo e teto da caixa. Uma fachada de módulo mantém nomes históricos por `configure()`.

`Accent` e `escolher_accent()` cuidam da cor `R;G;B`, presets, RGB personalizado e preview claro/escuro. A detecção de cor considera `NO_COLOR`, `--no-color`, `FORCE_COLOR`, `TERM` e TTY; entradas externas podem ser injetadas. Os estilos de caixa são `round`, `square`, `double`, `heavy` e `ascii`; sem Unicode há fallback ASCII. A medição e quebra de texto são por células visíveis, ignorando sequências ANSI e considerando caracteres largos.

`ultra_core.ui.apresentacao` fornece `Apresentacao`, `Par`, `LinhaResumo`, `BlocoItem`, `DiffCampo` e `ItemResumo`. Seus renderizadores devolvem linhas para o chamador compor ou emitir. O desenho de operação tem teto de 72 colunas e encolhe em terminais estreitos. Painéis sem corpo não desenham caixa vazia. `resumo_download()` resume itens bem-sucedidos, mas mantém todas as falhas e itens pulados.

`ultra_core.ui.paineis` gera texto para home, ajuda de comando, doctor e aviso de atualização. A largura máxima declarada é 110 colunas. Quem chama fornece nome do programa, versão, comandos, flags, dicas, verificações e código de saída; o núcleo não executa diagnósticos do consumidor.

`ultra_core.ui.seletor` contém ordenação, layouts de tabela/cartão/compacto, fragmentos de linha, detalhes, temas em `dict` e histórico puro de busca. Não inclui `prompt_toolkit`, key bindings nem a tela navegável. O aplicativo consumidor constrói a interface interativa.

## `ultra_core.configuracao`

`ler_config()` lê INI sem interpolação; `ler_valores()` retorna valores tipados usando seção, extras e defaults fornecidos. `obter()`, `definir()`, `completar()` e `dados_visiveis()` apoiam leitura e edição. `ErroConfig` identifica opções ou valores inválidos. O núcleo não descobre sozinho caminho, seção, defaults de pasta/qualidade nem configurações de cada serviço.

A tabela `CHAVES_COMUNS` unifica opções compartilhadas, incluindo `accent_color`, `interactive_layout`, `directory`, `quality`, `allow_quality_fallback`, `max_workers`, `delay`, `retries`, `requests_per_minute`, formatos de pasta/faixa/playlist, opções de capa, `lyrics`, `save_lrc`, `lyrics_providers`, `lyrics_word_sync`, `lyrics_translation_lang`, `musicbrainz`, `no_credits`, `no_database`, `write_sentinel` e `disable_keyring`. `directory` e `quality` não têm default próprio do núcleo. `extras` permite que o consumidor acrescente opções próprias.

A leitura migra aliases históricos quando a chave nova não existe. A chave nova tem precedência; algumas migrações invertem valores negativos, e `fetch_lyrics` + `embed_lyrics` são consolidados em `lyrics`. A edição preserva comentários e ordem do INI e grava atomicamente com modo `0600` em POSIX. Credenciais são excluídas da tabela comum, mascaradas na leitura visível e recusadas por `definir()` genérico.

## `ultra_core.tags`

`gravar_tags()`, `ler_tags()` e `ler_capa()` suportam arquivos `.flac`, `.mp3`, `.m4a` e `.mp4`, com mapeamentos próprios de Vorbis comments, ID3 e átomos MP4. Extensão não suportada gera `ValueError`. A entrada de gravação é um dicionário estilo Vorbis; quem chama deve preparar os valores e os bytes da capa.

`OpcoesTags` controla campos multivalorados, nomes que contêm vírgula, idioma USLT, preservação, remoções pontuais, tags de link e versão ID3. Por padrão, chaves ausentes permanecem intactas, inclusive tags desconhecidas e IDs/links de outro serviço. Valor vazio remove a chave indicada; chave ausente não a remove. A capa existente é mantida quando nenhuma nova é fornecida. `preservar_desconhecidas=False` limpa tags existentes; sem capa nova, também remove a capa. O frame MP3 `UNSYNCEDLYRICS` é preservado ao substituir letras USLT comuns.

`VocabularioServico` descreve IDs e links de um serviço; apenas os próprios campos de link são sincronizados a partir de `COMMENT`. Campos de artista/compositor e outros configurados podem ser multivalorados. `TRACKNUMBER`/`TRACKTOTAL` e disco/faixa preservam o lado não informado. MP3 e M4A têm mapeamentos específicos e campos desconhecidos seguem convenções de TXXX/freeform. `image_mime()`, `dimensoes_imagem()` e `imagem_quadrada()` tratam MIME e cabeçalho de JPEG, PNG, GIF e WebP sem exigir Pillow.

## `ultra_core.letras`

`LyricsEngine` recebe uma consulta já montada pelo consumidor, opções (ou objeto duck-typed com `lyrics_providers`, `lyrics_word_sync` e `lyrics_translation_lang`), `user_agent`, sessão HTTP síncrona e terminal opcionais. Sem sessão, cria e fecha sua própria sessão; não fecha sessão injetada. `fetch_and_inject()` aceita dados da faixa, respostas de letra/tradução do Qobuz, ISRC/UPC/duração e `video_id`, e informa o resultado em um dicionário. `dry_run` não grava no disco.

A ordem de busca implementada é Qobuz, LrcRed, BetterLyrics, BiniLyrics, Musixmatch, Unison, LyricsPlus, SimpMusic, LRCLIB, KuGou e Megalobiz. `lyrics_providers` restringe as fontes, mas a ordem relativa da cascata é preservada. A barreira final aceita somente letras com timestamps LRC; letra plana é descartada. Falhas de fonte levam à próxima tentativa. As fontes e APIs externas podem mudar ou ficar indisponíveis.

A pilha normaliza traduções TTML do BiniLyrics e de fontes afins, e combina traduções por linha. A tradução do Musixmatch é opcional e só entra quando passa verificações de idioma, completude e compatibilidade com a letra original. Uma tradução recusada não descarta a letra sincronizada original. A sincronização por palavra é usada apenas quando solicitada; nem todos os players entendem LRC estendido.

O motor pode embutir letra no metadata FLAC/MP3 ou gravar arquivo `.lrc` ao lado do áudio, conforme os argumentos `embed_lyrics` e `save_lrc`. Em MP3, substitui USLT alvo sem apagar o frame `UNSYNCEDLYRICS`. Ele não cria a pasta de downloads nem escolhe onde ela fica. Ver [[Instalação e uso]] para variáveis de ambiente e [[Adotar em outro serviço]] para o contrato de integração.

`http_resiliente` aplica retry apenas a GET/HEAD e falhas transitórias, com cooldown compartilhado para determinados status e orçamento de espera opcional. O módulo HTTP não cria nem reconfigura clientes. A busca de letras impõe um limite próprio de espera por fonte quando o consumidor define `network_budget`.

## `ultra_core.biblioteca`

O pacote reúne cinco responsabilidades. O vocabulário de serviço (`VocabularioBiblioteca`) define `source`, chaves de ID de álbum e nome do banco de dedup.

- `catalogo.LibraryDB` administra `library.db`, schema v6, com catálogo de álbuns, sincronizações e dados de artistas seguidos/releases. Abre/migra os esquemas legados documentados do Qobuz v5 e Tidal v1 de forma aditiva. `upsert_album` evita substituir valores existentes por campos omitidos. Estados `queued`/`downloading` são reiniciados como não baixados após interrupção. Usa `sqlite3` da biblioteca padrão.
- `dedup` administra o banco de downloads separado, com chave composta `(id, media_type, quality)`, consultas, marcação, remoção, estatísticas e compatibilidade com APIs antigas. Migra os formatos históricos; antes de migração pode criar backup `.bak`. O nome do arquivo é configurado pelo vocabulário e fica separado por programa.
- `sentinela` lê e grava `.streamrip.json`, normaliza payloads e descobre/valida sentinelas em pastas. Aceita formatos antigos e mantém chaves desconhecidas ao normalizar.
- `nomes` valida templates/placeholders, renderiza pastas e faixas, sanitiza componentes, controla nomes reservados do Windows e caracteres de controle, trunca nomes e formata release type, explícito e sufixo de qualidade. Templates padrão incluem pasta de álbum, faixa, múltiplos discos e playlist.
- `scan` inspeciona pastas e tags e classifica candidatos por ID de serviço, UPC, nome e fuzzy. A similaridade fuzzy vai para revisão, não marca automaticamente. Mais de um candidato ou inconsistência de profundidade/contagem também impede marcação automática. Faixas em subpastas `CD N` são agrupadas como álbum; pastas `[INCOMPLETE]` e `[IN PROGRESS]` não são tratadas como concluídas. Pastas identificadas por tag, mas fora dos favoritos, podem ser adotadas no catálogo.

O scan é assíncrono (`run_scan`). `rapidfuzz` é opcional para acelerar fuzzy; sem ele usa `difflib`. A variável `ULTRA_CORE_SQLITE_WAL=0` desliga WAL para os bancos de biblioteca e dedup; `QOBUZ_DL_SQLITE_WAL` é aceita como nome legado. WAL fica ligado por padrão quando não desativado.

## `ultra_core.qualidade`

`QualidadeReal` normaliza formato, bits, taxa de amostragem, bitrate e indicação de Atmos. Rótulos distinguem terminal, metadata e nome de pasta. Valores desconhecidos ou parciais não são completados por inferência. Formatos com perda não recebem profundidade PCM; dados redundantes são normalizados.

`sondar_qualidade()` usa mutagen para ler o arquivo real. FLAC fornece bits/taxa; MP3, bitrate; MP4/M4A pode identificar AAC, ALAC ou EAC3. Arquivo ausente, ilegível ou sem trilha reconhecida retorna `None`. O probe não usa `ffprobe` e não deduz Atmos a partir de `ec-3`: esse codec também pode representar Dolby Digital Plus sem Atmos. `agregar_qualidades()` agrupa álbuns/pastas mistas e só declara qualidade uniforme quando não há diferenças nem itens desconhecidos.

## `ultra_core.replaygain`

`analisar_replaygain()` chama FFmpeg, se disponível, com filtro EBU R128. Retorna `AnaliseReplayGain` com ganho relativo a -18 LUFS por padrão e pico linear para ReplayGain. Não altera o arquivo nem grava tags. `calcular_replaygain()` oferece o cálculo puro a partir de loudness e pico já medidos.

FFmpeg é um executável externo e não é dependência Python. Sem executável, arquivo válido ou medidas finitas, o retorno é `None`; timeout também não produz medição. `ffmpeg`, `timeout`, `referencia_lufs`, `on_error` e a tentativa tolerante opcional podem ser informados pelo chamador. A segunda tentativa tolerante pode produzir medida aproximada, identificada por `medicao_tolerante=True`. A integração das tags cabe ao programa consumidor.

## `ultra_core.apple`

`get_apple_hq_cover()` consulta Apple/iTunes e retorna URL, fonte e motivo. A busca aceita dados de identificação, países, ISRC/UPC, duração, posição, contagem de faixas e arte de referência; pode procurar primeiro nas lojas BR/US e, se solicitado, em lojas de fallback. O modo estrito é o padrão e compara título/edição/artista, além de vetar divergências de duração, posição ou quantidade de faixas. ISRC e UPC ajudam a localizar, mas outras regras ainda evitam trocar por edição incorreta. O consumidor decide se substitui a capa atual.

`VocabularioApple` injeta o nome do serviço, callbacks e nomes de variáveis de ambiente. O pacote também normaliza links Apple Music, registra temporariamente os resultados e deriva links de faixa/álbum para COMMENT e tags `APPLE_MUSIC_*_URL`/`COVER_SOURCE`. A linha de faixa só é criada quando a correspondência por título, posição e duração é suficiente.

Pillow é extra opcional `covers`: permite comparar a imagem por hash/cor. Sem Pillow, a imagem fica sem verificação visual; as outras verificações por texto e metadados continuam aplicáveis. `ULTRA_APPLE_COVER_MATCH` é o nome de ambiente padrão do vocabulário neutro para desligar o modo estrito (`normal`); `ULTRA_APPLE_COVER_ERROS` controla o diário padrão. Consumidores podem fornecer outros nomes pelo vocabulário. A busca requer rede e acesso ao catálogo Apple.

## `ultra_core.musicbrainz`

A busca é opt-in no aplicativo consumidor. `lookup_by_isrc()` encontra IDs por ISRC; `lookup_matching()` só devolve correspondência quando título, versão, álbum e artistas batem com os dados da faixa. O UPC pode identificar a edição; divergências ou resultados ambíguos não produzem associação. A consulta usa a API pública, exige User-Agent identificável, permite injetar cliente/fábrica HTTP e impõe uma requisição por segundo com cache em memória. Falhas viram ausência de resultado; a biblioteca não ativa a opção por conta própria nem escreve tags no arquivo.

## `ultra_core.http_cliente`

`make_sync_client()` e `make_async_client()` criam clientes HTTPX padrão para consumidores que não injetam a própria sessão. O cliente síncrono usa timeout de 30 segundos. O assíncrono usa timeout de 60 segundos, conexão de 10 segundos, redirects e pool limitado; HTTP/2 é ativado quando `h2` está instalado. O consumidor ainda pode fornecer cliente ou fábrica próprios para configurar proxy, sessão e demais políticas.

## `ultra_core.auxiliares`

`tracklist` gera `<Álbum> - Tracklist.txt` e pode anexar letras sincronizadas. A configuração comum `no_credits` é interpretada pelo consumidor para decidir se chama essa geração.

`relatorio` mantém `.report.json` como fonte de estado, atualiza status de faixa e progresso e pode produzir `report.html` ao finalizar. O HTML é uma visualização; falha ao gerá-lo é registrada sem interromper o fluxo de download. `report_viewer` também pode ser executado com `python -m ultra_core.auxiliares.report_viewer` para renderizar um JSON existente. A página gerada é offline, com CSS/SVG embutidos e sem JavaScript.

`collection_index.jsonl` registra itens da coleção. `eventos` pode ser injetado para evitar duplicar eventos emitidos pelo consumidor. `arquivos` fornece escrita atômica de texto, bytes e JSON, substituição atômica e remoção segura. Esses módulos recebem diretórios e dados do consumidor; não escolhem o destino nem sincronizam arquivos com nuvem. Os relatórios são gerados quando as funções correspondentes são chamadas pelo aplicativo.

`destinos` oferece `ensure_writable_directory()` e `prepare_download_directory()` para validar destinos de download já resolvidos pelo consumidor. A validação cria a pasta se necessário e faz uma escrita real em arquivo temporário exclusivo dentro dela; depois fecha e remove o arquivo. Não usa `os.access()` como substituto para escrita real. `prepare_download_directory()` tenta primeiro `preferred` e usa o `fallback` fornecido pelo aplicativo somente se o primeiro caminho falhar. Retorna `DownloadDirectory(path, fallback_used, reason)`; se nenhum caminho puder ser preparado, lança `DownloadDirectoryUnavailableError`, com as duas causas disponíveis.

O núcleo não escolhe defaults, não lê configuração e não decide entre iOS, iCloud ou outro runtime. O consumidor resolve os caminhos e a política de fallback. Se a resolução do caminho preferido falhou antes de produzir um caminho, o consumidor pode passar `preferred=None` e a exceção em `preferred_error`; ainda fornece explicitamente o fallback. Veja o exemplo de integração em [[Adotar em outro serviço#preflight-do-diretório-de-downloads|preflight do diretório de downloads]]. Os testes offline em `tests/test_auxiliares_destinos.py` cobrem criação do destino, fallback e `reason`, causas de erro e remoção dos arquivos temporários, inclusive em chamadas concorrentes.
