# Módulos

Esta página descreve o que o pacote implementa e o que permanece com quem o integra. Os nomes exportados em cada `__init__.py` e as assinaturas no código são a referência para a API. Exemplos de instalação e configuração estão em [[Instalação e uso]]; decisões de integração estão em [[Adotar em outro serviço]].

## `ultra_core.pool`

Pool de workers fixos com backpressure, o motor dos downloads paralelos dos programas:

```python
from ultra_core.pool import run_pool

resultados = await run_pool(faixas, baixar, workers=8, is_fatal=lambda exc: isinstance(exc, OSError))
```

- Entram os itens (lista ou qualquer iterável, gerador preguiçoso inclusive) + a função `worker(indice, item)`; nunca se cria task/coroutine por item. Em voo há no máximo `workers` em execução, `queue_size` na fila (padrão `workers * 2`) e 1 na mão do produtor — lote de 10 mil faixas não materializa 10 mil coroutines.
- Resultado na ordem original; `Exception` comum de um item volta na posição dele sem cancelar o lote.
- É **fatal** (encerra o lote, para de puxar/começar itens, cancela os em voo uma única vez, aguarda a limpeza assíncrona e propaga como ele mesmo, sem `ExceptionGroup`/`KeyError`/resultado parcial/task órfã): `KeyboardInterrupt`/`SystemExit`/outro `BaseException`, erro do iterável, `CancelledError` espontâneo ou autocancelamento do worker/produtor, e a `Exception` de item que o predicado opcional `is_fatal(excecao)` marcar (ex.: disco cheio, autenticação expirada). O primeiro fatal manda.
- Cancelamento externo propaga como `CancelledError` depois da limpeza, mesmo chegando durante a limpeza de um fatal; cancelamentos repetidos não interrompem a limpeza dos workers. Não capture o `CancelledError` do pool como falha comum: relance-o para o `asyncio.run` traduzir o Ctrl+C em `KeyboardInterrupt` no topo.
- Só biblioteca padrão: Python 3.11+ (a-Shell inclusive) orquestra com `asyncio.TaskGroup`; Python 3.10 cai para o caminho manual equivalente (tasks + `gather`), com o mesmo contrato nos dois. Lote de tamanho conhecido (`list`/`tuple`/`range`) vazio volta sem criar task e não cria consumidores além do número de itens.
- Desempenho medido (`benchmarks/bench_assincrono.py` no repositório, Python 3.12, medianas da fatia de 2026-12-20): 10 mil itens triviais com 8 workers de 38,8 ms para 22,0 ms; álbum de 12 itens ×200 chamadas de 27,4 ms para 20,9 ms; faixa única ×200 de 19,7 ms para 8,7 ms; com I/O simulado (sleep de 1 ms) o tempo é o do I/O e não muda. Em download real quem manda é rede/disco (segundos por faixa): o ganho é overhead de lote, não velocidade de rede. Com vários lotes simultâneos, cada fila controla só o próprio backlog — quem chama mantém também um limite compartilhado entre chamadas se precisar de teto global.

## `ultra_core.orquestrador`

Comando único `udl`/`ultra-dl` (entry point opcional; `python3 -m ultra_core` abre a mesma CLI): roteia URL Qobuz/Tidal para o programa instalado, lote misto, `@lista.txt`, busca (sem `--em`, painel **Buscar onde?** — 1 Qobuz, 2 Tidal, 3 Ambos; termo posicional só ao tidal, nunca ao `search` interativo do qobuz)/comparação, fila unificada, doctor, config/perfis próprios e aviso de programa ausente por dispositivo. É a única parte do núcleo que conhece hosts/nomes de comando dos dois serviços, só para rotear — sem API, sem credencial, sem lógica de download, e sem carregar no `import ultra_core`. Detalhes em [[Orquestrador udl]].

## `ultra_core.ui`

A interface de terminal é uma biblioteca reutilizável, não uma CLI pronta. `TerminalUI` oferece mensagens de status, caixas, cabeçalhos, painéis, resumos, formatação de bytes/tempo/velocidade e uma árvore de progresso sequencial ou paralela. O ramo paralelo é escrito como bloco atômico; o contexto por tarefa mantém o índice da faixa. A instância aceita parâmetros de saída, largura, cor, Unicode, `quiet`, `verbose`, estilo e teto da caixa. Uma fachada de módulo mantém nomes históricos por `configure()`.

`Accent` e `escolher_accent()` cuidam da cor `R;G;B`, presets, RGB personalizado e preview claro/escuro. A detecção de cor considera `NO_COLOR`, `--no-color`, `FORCE_COLOR`, `TERM` e TTY; entradas externas podem ser injetadas. Os estilos de caixa são `round`, `square`, `double`, `heavy` e `ascii`; sem Unicode há fallback ASCII. A medição e quebra de texto são por células visíveis, ignorando sequências ANSI e considerando caracteres largos — em tempo linear, com a mesma saída visual de antes.

`ultra_core.ui.apresentacao` fornece `Apresentacao`, `Par`, `LinhaResumo`, `BlocoItem`, `DiffCampo` e `ItemResumo`. Seus renderizadores devolvem linhas para o chamador compor ou emitir. O desenho de operação tem teto de 72 colunas e encolhe em terminais estreitos. Painéis sem corpo não desenham caixa vazia. `resumo_download()` resume itens bem-sucedidos, mas mantém todas as falhas e itens pulados.

### Inspect, COMMENT e links segmentados

`Apresentacao.painel_links` (com `LinkPainel`/`hiperlink`) desenha o painel LINKS dos programas na largura única do painel, sem alargar o retângulo para caber a URL: rótulo legível em `accent_color` e, abaixo dele, cada URL **dentro** da caixa. Com clique (cor/TTY, fora do espelho do Atalho), a URL quebra só visualmente em segmentos que cabem na largura interna e cada segmento fecha/reabre o OSC 8 (terminador ST) com a URI **inteira** e o mesmo `id` derivado da URL — um link só, bordas intactas, sem vazar do retângulo; tocar qualquer trecho, inclusive a continuação no iPhone estreito, abre o endereço completo, e concatenar os trechos devolve a URL exata. Sem clique (`NO_COLOR`/sem TTY/`--no-color`/espelho) não há retângulo nem ANSI nenhum e a URL vai pura e íntegra numa linha só, fora da caixa, pronta para copiar. Esquema não-web nunca vira clique; escape/controle vindo da plataforma é removido da URL e espaço cru vira `%20`. Matriz de testes em terminal de 40/72/80 colunas; a confirmação do clique no aparelho fica para o uso real.

O COMMENT técnico não sai agarrado numa massa: o parser `partes_comentario` (linhas `Rótulo: valor`, lista multi-valor, massa juntada com ` / ` e separador legado ` | ` do MP3 antigo, sem partir o ` / `/` | ` de dentro de um valor) + `Apresentacao.linhas_comentario` mostram cada parte (`Fonte:`/`Qualidade:`/`Máx. no Tidal:`/`Trk ID:`/links/`Letra:`) na própria linha, rótulo em `accent_color` e valor na cor padrão — no painel de pares, no `Painel.kv` do inspect (OUTRAS TAGS) e no diff de tags. Link do COMMENT segue a mesma regra de segmentos do painel LINKS. São primitivas: quem monta o inspect e decide o que mostrar é o programa consumidor.

`Apresentacao.painel_opcao_alterada` é o recibo do `config set` (pares `Opção`/`Antes`/`Agora`, rótulo em accent, valor vazio como `(vazio)` e valor exato com espaços internos preservados). `ultra_core.ui.paineis` gera texto para home, ajuda de comando, doctor e aviso de atualização; a largura máxima declarada é 110 colunas. Quem chama fornece nome do programa, versão, comandos, flags, dicas, verificações e código de saída; o núcleo não executa diagnósticos do consumidor. Na home (`render_home`), só comandos, logo e rótulos curtos antes de `:` levam `accent_color`; explicações, bordas e títulos ficam na cor padrão e a versão, logo abaixo do logo, sai em cinza (`versao` como `<programa> <versao>`, ou `texto_versao` com a linha pronta quando o logo tem outro nome que o do uso — é o caso do `udl`, com logo `ULTRA`/`CORE` em bloco e `Uso: udl ...`; `descricao_ajuda` evita anunciar ajuda por comando onde ela não existe; ver [[Orquestrador udl]]).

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

A pilha normaliza traduções TTML do BiniLyrics e de fontes afins, e combina traduções por linha. A tradução do Musixmatch é opcional e só entra quando passa verificações de idioma, completude e compatibilidade com a letra original. Uma tradução recusada não descarta a letra sincronizada original. Desde a 0.9.3, a tradução automática é opt-in e vem desligada (`lyrics_auto_translation=false` na tabela comum e em `OpcoesLetra`): ligada pelo usuário, só entra no ponto de entrega quando nenhuma fonte trouxe tradução humana (humana sempre vence, sem chamar o Google), usando o Google Tradutor web **não oficial** com as linhas da letra enviadas ao Google; original e tradução vão no mesmo timestamp, música já no idioma de destino não duplica, o COMMENT nomeia `tradução automática`, a automática não ganha o rank da humana (o retroativo pode trocá-la por uma humana depois) e qualquer falha/429 mantém só a original, sem travar o download. A sincronização por palavra é usada apenas quando solicitada; nem todos os players entendem LRC estendido.

Formato e local são independentes (0.10.6): `lyrics_format=lrc|ttml|ambos` e `lyrics_location=embutida|arquivo|ambos`, padrão `lrc`+`embutida`; `lyrics_word_sync` é independente e `lyrics_ttml=true` legado migra para ambos/ambos. LRC embutida é a principal intercalada (original/tradução no mesmo timestamp) + campo `LYRICS-<LANG>` só da tradução; TTML embutido vai em `LYRICS_TTML` com tradução `xml:lang` no `<head>`; arquivo é sidecar `.lrc`/`.ttml`. Destino fora da matriz nunca apaga o existente, e o retroativo `aplicar_derivados_letra(formato=..., local=...)` só acrescenta o que falta, sem rede. Em MP3, substitui USLT alvo sem apagar o frame `UNSYNCEDLYRICS`. Ele não cria a pasta de downloads nem escolhe onde ela fica. Ver [[Instalação e uso]] para variáveis de ambiente e [[Adotar em outro serviço]] para o contrato de integração.

## `ultra_core.http_resiliente`

`http_resiliente` aplica retry apenas a GET/HEAD e falhas transitórias, com cooldown compartilhado para determinados status e orçamento de espera opcional. O módulo HTTP não cria nem reconfigura clientes. A busca de letras impõe um limite próprio de espera por fonte quando o consumidor define `network_budget`.

## `ultra_core.biblioteca`

O pacote reúne cinco responsabilidades. O vocabulário de serviço (`VocabularioBiblioteca`) define `source`, chaves de ID de álbum e nome do banco de dedup.

- `catalogo.LibraryDB` administra `library.db`, schema v6, com catálogo de álbuns, sincronizações e dados de artistas seguidos/releases. Abre/migra os esquemas legados documentados do Qobuz v5 e Tidal v1 de forma aditiva. `upsert_album` evita substituir valores existentes por campos omitidos e `upsert_albums` grava o lote de álbuns de uma vez (sem um upsert por álbum). Estados `queued`/`downloading` são reiniciados como não baixados após interrupção. Usa `sqlite3` da biblioteca padrão.
- `dedup` administra o banco de downloads separado, com chave composta `(id, media_type, quality)`, consultas, marcação, remoção, estatísticas e compatibilidade com APIs antigas. Migra os formatos históricos; antes de migração pode criar backup `.bak`. O banco não é reinicializado a cada faixa consultada/marcada. O nome do arquivo é configurado pelo vocabulário e fica separado por programa.
- `sentinela` lê e grava `.streamrip.json`, normaliza payloads e descobre/valida sentinelas em pastas. Aceita formatos antigos e mantém chaves desconhecidas ao normalizar.
- `nomes` valida templates/placeholders, renderiza pastas e faixas, sanitiza componentes, controla nomes reservados do Windows e caracteres de controle, trunca nomes e formata release type, explícito e sufixo de qualidade. Templates padrão incluem pasta de álbum, faixa, múltiplos discos e playlist.
- `scan` inspeciona pastas e tags e classifica candidatos por ID de serviço, UPC, nome e fuzzy. A similaridade fuzzy vai para revisão, não marca automaticamente. Mais de um candidato ou inconsistência de profundidade/contagem também impede marcação automática. Faixas em subpastas `CD N` são agrupadas como álbum; pastas `[INCOMPLETE]` e `[IN PROGRESS]` não são tratadas como concluídas. Pastas identificadas por tag, mas fora dos favoritos, podem ser adotadas no catálogo.

O scan é assíncrono (`run_scan`): sentinela e metadados de cada pasta são lidos num hop de thread só (executor `disco`), com `scandir` sem stat por filho e sem abertura dupla de FLAC, e a classificação/aplicação segue em ordem (escrita no catálogo não é paralelizada). `rapidfuzz` é opcional para acelerar fuzzy; sem ele usa `difflib`, com a resolução do opcional cacheada (sem o pacote, o import falho a cada chamada era o custo dominante). A variável `ULTRA_CORE_SQLITE_WAL=0` desliga WAL para os bancos de biblioteca e dedup; `QOBUZ_DL_SQLITE_WAL` é aceita como nome legado. WAL fica ligado por padrão quando não desativado.

## `ultra_core.qualidade`

`QualidadeReal` normaliza formato, bits, taxa de amostragem, bitrate e indicação de Atmos. Rótulos distinguem terminal, metadata e nome de pasta. Valores desconhecidos ou parciais não são completados por inferência. Formatos com perda não recebem profundidade PCM; dados redundantes são normalizados.

`sondar_qualidade()` usa mutagen para ler o arquivo real. FLAC fornece bits/taxa; MP3, bitrate; MP4/M4A pode identificar AAC, ALAC ou EAC3. Arquivo ausente, ilegível ou sem trilha reconhecida retorna `None`. O probe não usa `ffprobe` e não deduz Atmos a partir de `ec-3`: esse codec também pode representar Dolby Digital Plus sem Atmos. `agregar_qualidades()` agrupa álbuns/pastas mistas e só declara qualidade uniforme quando não há diferenças nem itens desconhecidos.

## `ultra_core.replaygain`

`analisar_replaygain()` chama FFmpeg, se disponível, com filtro EBU R128. Retorna `AnaliseReplayGain` com ganho relativo a -18 LUFS por padrão e pico linear para ReplayGain. Não altera o arquivo nem grava tags. `calcular_replaygain()` oferece o cálculo puro a partir de loudness e pico já medidos.

FFmpeg é um executável externo e não é dependência Python. Sem executável, arquivo válido ou medidas finitas, o retorno é `None`; timeout também não produz medição. `ffmpeg`, `timeout`, `referencia_lufs`, `on_error` e a tentativa tolerante opcional podem ser informados pelo chamador. A segunda tentativa tolerante pode produzir medida aproximada, identificada por `medicao_tolerante=True`. A integração das tags cabe ao programa consumidor.

## `ultra_core.apple`

`get_apple_hq_cover()` consulta Apple/iTunes e retorna URL, fonte e motivo. A busca aceita dados de identificação, países, ISRC/UPC, duração, posição, contagem de faixas e arte de referência; pode procurar primeiro nas lojas BR/US e, se solicitado, em lojas de fallback. O modo estrito é o padrão e compara título/edição/artista, além de vetar divergências de duração, posição ou quantidade de faixas. ISRC e UPC ajudam a localizar, mas outras regras ainda evitam trocar por edição incorreta. O consumidor decide se substitui a capa atual.

`VocabularioApple` injeta o nome do serviço, callbacks e nomes de variáveis de ambiente. O pacote também normaliza links Apple Music, registra temporariamente os resultados e deriva links de faixa/álbum para COMMENT e tags `APPLE_MUSIC_*_URL`/`COVER_SOURCE`. A linha de faixa só é criada quando a correspondência por título, posição e duração é suficiente.

Reuso da capa: pedidos idênticos em voo dividem uma busca só (dedup) e o resultado fica em cache limitado por sessão/fábrica — positivo por 6h, negativo definitivo por 15min, erro de rede nunca cacheado; `trace` não reusa, os links são entregues na captura de cada chamador e `limpar_cache_capa()` limpa para testes/troca de sessão. JSON e HEAD da arte têm cache/dedup limitados por sessão (negativo HTTP por 60s) e todas as consultas, busca principal e lookup exato incluídos, passam pelo mesmo caminho. JSON (teto de 16 MiB) e imagem da prova de identidade (4 MiB) são lidos em streaming e abortados ao passar do teto, sem baixar o corpo inteiro; cliente injetado só com `get`/`head` segue pela interface histórica. Na medição offline do benchmark, 12 pedidos idênticos em paralelo caem de 12 GET + 12 HEAD para 1 + 1 — álbum/playlist com a mesma capa não repete a busca por faixa.

Pillow é extra opcional `covers`: permite comparar a imagem por hash/cor (assinatura com dedup em voo, cache positivo/negativo LRU limitado — negativo por 5min — e imagens de referência/Apple comparadas em paralelo, no executor `cpu`). Sem Pillow, a imagem fica sem verificação visual; as outras verificações por texto e metadados continuam aplicáveis. `ULTRA_APPLE_COVER_MATCH` é o nome de ambiente padrão do vocabulário neutro para desligar o modo estrito (`normal`); `ULTRA_APPLE_COVER_ERROS` controla o diário padrão. Consumidores podem fornecer outros nomes pelo vocabulário. A busca requer rede e acesso ao catálogo Apple.

## `ultra_core.musicbrainz`

A busca é opt-in no aplicativo consumidor. `lookup_by_isrc()` encontra IDs por ISRC; `lookup_matching()` só devolve correspondência quando título, versão, álbum e artistas batem com os dados da faixa. O UPC pode identificar a edição; divergências ou resultados ambíguos não produzem associação. A consulta usa a API pública, exige User-Agent identificável, permite injetar cliente/fábrica HTTP e impõe uma requisição por segundo com cache em memória. Falhas viram ausência de resultado; a biblioteca não ativa a opção por conta própria nem escreve tags no arquivo.

## `ultra_core.http_cliente`

`make_sync_client()` e `make_async_client()` criam clientes HTTPX padrão para consumidores que não injetam a própria sessão. O cliente síncrono usa timeout de 30 segundos. O assíncrono usa timeout de 60 segundos, conexão de 10 segundos, redirects e pool limitado; HTTP/2 é ativado quando `h2` está instalado. O consumidor ainda pode fornecer cliente ou fábrica próprios para configurar proxy, sessão e demais políticas.

## `ultra_core.auxiliares`

`tracklist` gera `<Álbum> - Tracklist.txt` e pode anexar letras sincronizadas. A configuração comum `no_credits` é interpretada pelo consumidor para decidir se chama essa geração.

`relatorio` mantém `.report.json` (oculto, gravado compacto com os mesmos dados; relatório antigo indentado continua legível) como fonte de estado para retomada, atualizado a cada faixa sob lock por pasta (local + interprocesso) com leitura/mutação/gravação inteiros numa thread (`update_track_status`: um hop em vez de dois, mutação fora do event loop; cancelamento durante o trabalho aguarda o fim e propaga, sem liberar o lock com gravação em andamento) e pode produzir `report.html` ao finalizar — a vitrine legível é o HTML. Com cache validado por assinatura do arquivo, serialização incremental byte-idêntica e coalescência de atualizações concorrentes na mesma pasta num lote só (sequencial grava na hora; cada chamada só retorna após a gravação com fsync), registrar 500 faixas caiu de 7,28 s para 1,44 s sequencial e de 6,27 s para 44 ms concorrente na medição offline. O HTML é uma visualização; falha ao gerá-lo é registrada sem interromper o fluxo de download. `report_viewer` também pode ser executado com `python -m ultra_core.auxiliares.report_viewer` para renderizar um JSON existente. A página gerada é offline, com CSS/SVG embutidos e sem JavaScript.

`collection_index.jsonl` registra itens da coleção. `eventos` pode ser injetado para evitar duplicar eventos emitidos pelo consumidor. `arquivos` fornece escrita atômica de texto, bytes e JSON, substituição atômica e remoção segura. Esses módulos recebem diretórios e dados do consumidor; não escolhem o destino nem sincronizam arquivos com nuvem. Os relatórios são gerados quando as funções correspondentes são chamadas pelo aplicativo.

`destinos` oferece `ensure_writable_directory()` e `prepare_download_directory()` para validar destinos de download já resolvidos pelo consumidor. A validação cria a pasta se necessário e faz uma escrita real em arquivo temporário exclusivo dentro dela; depois fecha e remove o arquivo. Não usa `os.access()` como substituto para escrita real. `prepare_download_directory()` tenta primeiro `preferred` e usa o `fallback` fornecido pelo aplicativo somente se o primeiro caminho falhar. Retorna `DownloadDirectory(path, fallback_used, reason)`; se nenhum caminho puder ser preparado, lança `DownloadDirectoryUnavailableError`, com as duas causas disponíveis.

O núcleo não escolhe defaults, não lê configuração e não decide entre iOS, iCloud ou outro runtime. O consumidor resolve os caminhos e a política de fallback. Se a resolução do caminho preferido falhou antes de produzir um caminho, o consumidor pode passar `preferred=None` e a exceção em `preferred_error`; ainda fornece explicitamente o fallback. Veja o exemplo de integração em [preflight do diretório de downloads](/kaduvercosa/ultra-core/wiki/Adotar-em-outro-serviço#preflight-do-diretório-de-downloads). Os testes offline em `tests/test_auxiliares_destinos.py` cobrem criação do destino, fallback e `reason`, causas de erro e remoção dos arquivos temporários, inclusive em chamadas concorrentes.

## `ultra_core.demora`

*(Desde a 0.10.0 publicada no PyPI.)* Nenhuma espera possível fica muda. O vigia do núcleo — sem thread nova: tarefa no laço principal no caminho assíncrono, fatias de sono no síncrono, executor existente para o bloqueante — avisa com operação, serviço, item, tempo decorrido, tentativa, motivo em vocabulário fechado pt-BR e contagem para a próxima tentativa; **nunca** token, URL com código/query ou segredo.

- **0–4 s:** nada. **Aos 5 s:** linha viva sobrescritível em TTY, 1×/s, rótulo em `accent_color` e resto na cor padrão do terminal.
- **Espera conhecida ≥ 4 s** (Retry-After/cooldown/pausa): aviso imediato com contagem regressiva.
- **Aos 30 s:** linha permanente `[!]`; depois no máximo 1/min, com fechamento curto ao terminar e resumo das esperas ≥ 30 s (`resumo_esperas()`).
- **Paralelo:** um aviso agregado, sem repetir por item; barra sem bytes há 5 s ganha `sem dados há Xs` (`postfix_sem_dados(...)`).
- **iPhone/tela estreita (< 60 colunas):** uma linha abreviada. **Não-TTY:** só permanentes, sem ANSI. **JSON:** stdout intocado, evento só no canal de eventos. **`quiet`:** nada até 60 s. **`NO_COLOR`/sem Unicode:** ASCII. **Login/QR:** espera do usuário não é demora incomum — sem permanente, com contagem de validade quando informada. **Atalho:** heartbeat em texto puro de até 32 caracteres (`tela_espera_atalho(...)`), sem linha extra no resultado.

O núcleo já instrumenta o que controla: HTTP resiliente (retry/429/503/cooldown, inclusive letras), busca de capa Apple, semáforo/limitador do MusicBrainz, trava de arquivo, lock do relatório, SQLite da biblioteca, sonda `--version` e update do `udl`, backoff e batimento da fila. Os programas consumidores configuram a superfície uma vez e adaptam os modos deles (download, organize, hooks, watch/sync, login) com a mesma API:

```python
from ultra_core.demora import configurar_demora, vigiar, vigiar_async

configurar_demora(accent=settings.accent_color, quiet=quiet, json_modo=json_modo, eventos=emitir_evento)
async with vigiar_async("buscando capa", servico="Apple", item=album) as espera:
    espera.atualizar(motivo="limite", tentativa=2, total_tentativas=4, proxima_em=30)
with vigiar("executando hook", motivo="hook"):
    ...
```

Sem configurar, o vigia padrão escreve em stderr respeitando `NO_COLOR` e `ULTRA_CORE_DEMORA=off|quiet|json`. Nos testes, uma fixture autouse (`tests/conftest.py`) reinicia o vigia global antes e depois de cada teste e tira `ULTRA_CORE_DEMORA` do ambiente durante o teste — configuração de um teste (Atalho/quiet/JSON, limiar, escrita) não vaza para o seguinte. Quem instala do PyPI (0.10.6 publicada) já tem este módulo.

## `ultra_core.comentario`

*(Desde a 0.10.0 publicada no PyPI.)* COMMENT com categorias e endereço fixo: as informações da faixa ficam em 8 categorias numeradas (01–08), sempre no mesmo lugar a cada atualização — o cabeçalho de categoria aparece só no painel, não é gravado na tag; slot vazio colapsa sem placeholder e as notas do usuário ficam na última categoria (08). A exibição destrinchada continua a de [Inspect, COMMENT e links segmentados](/kaduvercosa/ultra-core/wiki/Módulos#inspect-comment-e-links-segmentados).

## `ultra_core.atalho` e `ultra_core.fila`

*(Fila desde a 0.10.0 publicada; anel cumulativo na 0.10.3, progresso escalonado na 0.10.4 e buffer ordenado na 0.10.5, todas publicadas no PyPI.)* A fila única compartilhada mora em `ultra_core.fila` (uma fila só para `udl`/Qobuz/Tidal, adicionar com nome, retry baixando o que faltou, anel do Atalho cumulativo na rodada sem zerar entre links) e as primitivas de tela do Atalho em `ultra_core.atalho` (telas de até 32 caracteres, progresso escalonado `[01/10] Nome - Etapa` com etapa inteira e Pronta/Falha sem descarte; quem emite é o programa dono, inclusive delegado). Detalhes em [[Fila-compartilhada]].

## `ultra_core.ffmpeg`

*(Desde a 0.10.1 publicada no PyPI.)* Descoberta e sonda únicas de FFmpeg/ffprobe para os três programas: `ffmpeg_location` explícito (pasta ou arquivo) > `ULTRA_CORE_FFMPEG_LOCATION` > `$APPDIR/bin` > PATH seguro (sem cwd implícito nem entradas vazias), sonda de versão/encoders/filtros com cache e aviso nomeando o `~/Documents/bin/ffmpeg.wasm` do a-Shell, invisível para o Python. Falha vira motivo claro, nunca exceção nem "conteúdo corrompido".

## Desempenho

Tudo medido offline e reproduzível em `benchmarks/bench_assincrono.py`; em download real quem manda continua sendo rede/disco — o ganho é overhead de lote, não velocidade de rede.

- **Pool:** fila limitada interna (deque + futures) no lugar de `asyncio.Queue`, mesmos pontos de suspensão/cancelamento e contrato fatal — números na seção [pool](/kaduvercosa/ultra-core/wiki/Módulos#ultra_corepool) acima.
- **Executores dedicados:** o trabalho síncrono do núcleo saiu do executor padrão do asyncio (o mesmo que os programas usam para baixar/gravar) para três executores limitados e nomeados em `ultra_core.executores` — `disco` (4 threads: relatório, pastas do scan, diário da capa), `sqlite` (2: dedup e catálogo) e `cpu` (2: assinatura Pillow) — criados preguiçosamente (importar o núcleo não cria thread), reaproveitados entre event loops e preservando o `contextvars` de quem chama. Regra: função rodando num executor não deve esperar outra do **mesmo** executor.
- **Relatório:** cache validado por assinatura + coalescência concorrente com fsync por chamada — 500 faixas de 7,28 s para 1,44 s sequencial e de 6,27 s para 44 ms concorrente (detalhes em `ultra_core.auxiliares` acima).
- **Capa Apple (dedup):** pedidos idênticos em voo dividem uma busca, cache limitado por sessão, JSON/imagem em streaming com teto — 12 pedidos idênticos em paralelo de 12 GET + 12 HEAD para 1 + 1 (detalhes em `ultra_core.apple` acima).
- **SQLite/scan/texto:** `upsert_albums` em lote, dedup sem reinicializar o banco por faixa, scan sem stat por filho nem abertura dupla de FLAC, medição/quebra de texto linear com saída visual idêntica.

## `ultra_core.utilidades` *(desde a 0.9.3)*

As três primitivas puras compartilhadas, com os nomes que a ponte do qobuz procura (`AsyncLimiter`/`FileLock`/`largura_celulas`): limitador assíncrono de taxa (`aiolimiter`, uso real no MusicBrainz a 1 req/s e nas APIs dos programas), trava de arquivo entre processos (`filelock`, uso real no `.report.json` por pasta — timeout vira `TimeoutError`, arquivo `.lock` órfão de processo morto não bloqueia nem é apagado ao liberar, e sem trava do sistema degrada com aviso para exclusão de thread) e largura de texto em células (`wcwidth`, uso real em painéis/árvore/resumo da UI, com os símbolos do desenho aprovado valendo 2 como sempre). Os três pacotes são Python puro declarados (`httpx[http2,socks]` idem, para HTTP/2 e proxy `socks5://`); sem o pacote instalado, cada primitiva cai para uma reserva equivalente só com a biblioteca padrão.

## `ultra_core.plataforma` e `ultra_core.cache` *(desde a 0.9.3; raiz do caminho multibyte e do backup sem segredos corrigida na 0.9.4)*

Cross-platform do núcleo: comando em texto na regra do Windows (executável/flags sem perder `C:\...`, `PATHEXT` `.exe`/`.bat`/`.cmd`, `.bat` via `cmd /c`), orçamento de caminho total de 260 no Windows e componente em 255 bytes, colisão case-insensitive/NFC-NFD com sufixo, pastas nativas de config/cache/dados por sistema com migração do legado sem perda (a origem fica), Termux detectado com destino `~/storage/shared/Download`, UTF-8 + VT no console do Windows, permissão privada 0600/ACL quando viável e notificação opt-in. `ultra_core.cache` é o cache compartilhado com TTL (chave de credencial recusada). Na 0.9.4, `ajustar_caminho_total` não entra mais em laço infinito com componente multibyte com ponto em base longa (extensão curta de verdade preservada), `backup_sem_segredos` grava `config.ini.backup.ini` ao lado do config com sufixo ` (2)` sem sobrescrever e proxy/webhook/ntfy e continuação multilinha redigidos, `resolver_colisao` respeita os 255 bytes com o sufixo e os truncadores respeitam o limite pedido. Detalhe por sistema em [[Cross-platform]] e em `docs/CROSS-PLATFORM.md` no repositório.
