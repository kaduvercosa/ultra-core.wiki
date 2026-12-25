# Adotar em outro serviço

O ultra-core não conhece nenhum serviço de streaming nem busca credenciais — a única exceção estreita é `ultra_core.orquestrador`, que conhece hosts/nomes de comando do Qobuz/Tidal só para rotear pela URL chamando o programa instalado (veja [[Orquestrador udl]]); um serviço novo não entra nesse roteamento sem código novo no orquestrador. O programa consumidor resolve autenticação, lê sua API e converte os dados para os contratos neutros do núcleo. O núcleo executa apenas as operações pedidas com as opções e caminhos recebidos. Para instalação e defaults comuns, veja [[Instalação e uso]]; para limites de cada módulo, veja [[Módulos]].

## Descreva o vocabulário do serviço

| Área | Contrato | Dados que o consumidor fornece |
|---|---|---|
| Tags | `ultra_core.tags.VocabularioServico` | Nome da fonte, nomes das tags de IDs e linhas/campos de link. |
| Biblioteca | `ultra_core.biblioteca.VocabularioBiblioteca` | Valor de `source`, tags com ID de álbum e nome do banco de dedup. |
| Capa Apple | `ultra_core.apple.VocabularioApple` | Nome e concordância do serviço, nomes de variáveis de ambiente, pasta do diário e montagem do título completo da faixa. |

Exemplo de configuração da biblioteca:

```python
from ultra_core.biblioteca import LibraryDB, VocabularioBiblioteca, run_scan

vocabulario = VocabularioBiblioteca(
    source="meuservico",
    chaves_id_album=("MEUSERVICOALBUMID",),
    nome_arquivo_dedup="meuservico_dl.db",
)
lib = LibraryDB("library.db", vocabulario)
relatorio = await run_scan(lib, diretorio_de_musica, vocabulario=vocabulario)
```

O caminho é entregue pelo consumidor. A mesma regra vale para o banco, arquivos de áudio, relatórios e capas: o núcleo não escolhe a pasta nem cria uma política de organização fora das funções chamadas.

## Entregue opções e dados já resolvidos

- **Configuração:** passe caminho, seção, extras e defaults específicos do programa a `ler_config()`/`ler_valores()`. Credenciais não pertencem à tabela comum nem ao `definir()` genérico.
- **Letras:** forneça `OpcoesLetra` ou objeto equivalente com `lyrics_providers`, `lyrics_word_sync`, `lyrics_translation_lang` e, desde a 0.10.6 publicada, `lyrics_format=lrc|ttml|ambos`/`lyrics_location=embutida|arquivo|ambos` independentes (padrão `lrc`+`embutida`; TTML embutido em `LYRICS_TTML`, arquivo sidecar, campo `LYRICS-<LANG>` só da tradução). O consumidor monta a consulta da faixa e decide `embed_lyrics`, `save_lrc`, ISRC, UPC, duração e `video_id` quando disponíveis.
- **Tags:** monte o dicionário estilo Vorbis com os dados obtidos pela API e passe bytes da capa e `VocabularioServico`. A biblioteca não busca metadados de serviço.
- **Aviso de demora (desde a 0.10.0 publicada):** configure a superfície uma vez com `configurar_demora(...)` e envolva esperas próprias com `vigiar(...)`/`vigiar_async(...)` de `ultra_core.demora`, para nenhuma espera do seu serviço ficar muda; ver [Módulos](/kaduvercosa/ultra-core/wiki/Módulos#ultra_coredemora).
- **Terminal/inspect:** passe nome, comandos, estado e métricas de serviço à `TerminalUI`/renderizadores. Para inspect, use as primitivas prontas — `Apresentacao.painel_links` (URL segmentada clicável dentro do retângulo; sem clique, URL pura fora da caixa), `partes_comentario`/`Apresentacao.linhas_comentario` (COMMENT destrinchado, cada parte na própria linha, inclusive no `Painel.kv`) e `render_home` (logo em accent, versão em cinza logo abaixo) — em vez de redesenhar caixa/link à mão; ver [Inspect, COMMENT e links segmentados](/kaduvercosa/ultra-core/wiki/Módulos#inspect-comment-e-links-segmentados). A base do seletor produz dados e tema; key bindings e navegação interativa ficam no consumidor.
- **Downloads paralelos:** use `ultra_core.pool.run_pool(items, worker, workers=..., is_fatal=...)` em vez de criar task por item: backpressure, ordem original, exceção por item sem cancelar o lote e contrato fechado de fatal/cancelamento (veja [Pool](/kaduvercosa/ultra-core/wiki/Módulos#ultra_corepool)). Quem grava arquivo trata `CancelledError` sem concluir a gravação e relança. O trabalho síncrono do núcleo (relatório, scan, SQLite, assinatura de capa) roda nos executores dedicados `disco`/`sqlite`/`cpu`, fora do executor padrão do seu programa — não espere, de dentro de um deles, outra tarefa do mesmo executor.
- **Capa e MusicBrainz:** chame explicitamente as APIs quando a opção do aplicativo permitir. Elas fazem requisições externas; o pacote não habilita recursos por conta própria. Na capa Apple, pedidos idênticos em voo já deduplicam e o resultado fica em cache limitado por sessão (álbum/playlist reutiliza sem repetir a busca por faixa); chame `limpar_cache_capa()` ao trocar de sessão/conta. Relatório concorrente na mesma pasta coalesce sozinho, com fsync antes de cada chamada retornar.

## Armazenamento e iCloud

O ultra-core não escolhe entre iCloud e armazenamento do dispositivo, não acessa APIs do iCloud e não sincroniza arquivos. Ele recebe caminhos locais e trabalha com eles por meio de APIs Python/SQLite. Se um caminho pertence a uma pasta sincronizada, a decisão e o comportamento de disponibilidade/sincronização pertencem ao aplicativo consumidor e ao sistema operacional. A API de preflight abaixo apenas verifica os caminhos que o consumidor já resolveu; não conhece defaults, configuração, iOS, iCloud nem runtime.

## Preflight do diretório de downloads

`ultra_core.auxiliares.destinos` oferece uma checagem reutilizável de gravação. O consumidor escolhe o caminho preferido e calcula o fallback apropriado para seu aplicativo e runtime antes de chamar o core. O core cria diretórios ausentes, grava e remove um arquivo temporário exclusivo no destino para testar a operação real, e só tenta o fallback se o preferido não puder ser preparado.

```python
from ultra_core.auxiliares.destinos import (
    DownloadDirectoryUnavailableError,
    prepare_download_directory,
)

# Resolver ambos no aplicativo; nenhum deles é escolhido pelo core.
preferido = caminho_resolvido_pelo_aplicativo
fallback = fallback_escolhido_para_este_runtime

try:
    destino = prepare_download_directory(preferido, fallback)
except DownloadDirectoryUnavailableError as erro:
    # erro.preferred_error e erro.fallback_error preservam as duas causas.
    raise RuntimeError(f"Nenhum destino de download disponível: {erro}") from erro

diretorio_efetivo = destino.path
if destino.fallback_used:
    registrar_aviso("Destino preferido indisponível", destino.reason)
```

`DownloadDirectory` informa o caminho efetivo em `path`, se houve fallback em `fallback_used` e o motivo da falha do preferido em `reason`. Se o aplicativo não conseguiu resolver o preferido antes de obter um caminho, pode passar `preferred=None` e a exceção original em `preferred_error`; o caminho de fallback continua sendo obrigatório. Se preferido e fallback forem iguais, o destino é testado uma vez.

Os testes em `tests/test_auxiliares_destinos.py` verificam escrita real e limpeza do arquivo temporário, criação de pasta, fallback com preservação de `reason`, exposição das causas quando ambos falham e concorrência no mesmo diretório. Eles usam diretórios temporários locais e não testam disponibilidade de iCloud ou de plataformas específicas.

## Dependências e limites de integração

As dependências obrigatórias são `httpx[http2,socks]`, `aiolimiter`, `filelock`, `wcwidth`, `mutagen` e `tqdm`, todas Python puro (declaradas desde a 0.9.3 publicada; a 0.9.2 declarava só `httpx`, `mutagen` e `tqdm`). A versão publicada atual é a **0.10.6** (2026-12-25, release `v0.10.6`, formato/local das letras independentes com TTML; a `master` traz o mesmo código, só com documentação pós-release depois da tag). Pillow (`covers`) e `rapidfuzz` (`speed`) são extras opcionais com fallback; FFmpeg só é necessário para ReplayGain e não é instalado pelo pacote. O projeto requer Python 3.10 a 3.15; o CI testa Ubuntu em toda essa matriz, Windows em 3.10/3.13 em push/PR e macOS arm64 em 3.10/3.13 só no semanal/manual. Funcionar no a-Shell/iOS/iPadOS e no Termux é decisão de projeto (Python 3.13 no aparelho), não matriz de testes no dispositivo.

As interfaces do pacote ainda estão na série 0.x: consumidores declaram faixa compatível com a série publicada que usam e conferem a versão publicada no PyPI antes de atualizar. A `master` pode estar à frente do publicado em código ainda não lançado — hoje não está: ela traz o mesmo código da 0.10.6 publicada; veja [[Desenvolvimento e versões]].

## Verifique comportamentos que pertencem ao consumidor

A integração deve decidir o que o núcleo não pode inferir: nomes e IDs vindos da API, autenticação, flags, quando buscar capa Apple/MusicBrainz, quando gravar tags, qual diretório usar e como tratar um retorno `None` ou erro. O núcleo não substitui o downloader nem garante disponibilidade de provedores externos.

Não importe opções ou vocabulários dos programas Qobuz/Tidal para representar um novo serviço sem revisar os campos. Use os contratos neutros exportados em `ultra_core.tags`, `ultra_core.biblioteca`, `ultra_core.apple` e `ultra_core.letras`. A API pública da biblioteca está em `ultra_core/biblioteca/__init__.py`; as outras exportações estão nos `__init__.py` dos respectivos subpacotes.
