# ULTRA-CORE

O **ultra-core** é a biblioteca compartilhada dos programas ultra de download de música — `qobuz-dl-ultra` e `tidal-dl-ultra`. Ela concentra o que os programas têm em comum: letras sincronizadas, tags/metadados, biblioteca local, UI/terminal, configuração, qualidade real do conteúdo, capa Apple, arquivos auxiliares, pool de downloads paralelos com backpressure e o orquestrador `udl`/`ultra-dl`, que reconhece Qobuz/Tidal pela URL e repassa o comando ao programa instalado.

O núcleo **não baixa nada por conta própria** e não contém login nem lógica de API dos serviços: quem baixa, autentica e conversa com cada plataforma é o programa consumidor. A única exceção estreita é o subpacote `ultra_core.orquestrador`, que conhece hosts e nomes de comando do Qobuz/Tidal só para rotear pela URL chamando o programa instalado como subprocesso.

```bash
pip install ultra-core
```

Requer **Python 3.10 a 3.15** (a-Shell no iPhone/iPad roda 3.13; o CI testa toda a matriz 3.10–3.15 em Ubuntu, 3.10/3.13 em Windows em push/PR e macOS arm64 só no semanal/manual). Versão publicada no PyPI: **0.10.6** (2026-12-25, release `v0.10.6` com notas integrais do changelog automático) — é ela que `pip install ultra-core` entrega hoje. A `master` traz o mesmo código da 0.10.6; commits posteriores à tag são só documentação pós-release.

A **0.10.6** traz **formato/local das letras independentes** (`lyrics_format=lrc|ttml|ambos`, `lyrics_location=embutida|arquivo|ambos`, padrão `lrc`+`embutida`; TTML embutido em `LYRICS_TTML`, arquivo sidecar, campo `LYRICS-<LANG>` só da tradução, principal LRC intercalada com timestamps iguais). A **0.10.5** trouxe o **buffer ordenado do Atalho**. A **0.10.4** trouxe o **progresso escalonado do Atalho no papel do núcleo** (`[01/10] Nome - Download/Capa/Letra/LRCRED - sincronizada/Tags/Pronta ✓`, provedor + sincronia numa tela só, nome cortado com `…`, etapa inteira, ≤ 32 caracteres, um evento real por vez sem descartar Pronta/Falha; quem emite é o programa dono, inclusive delegado, e o núcleo não sobrescreve o andamento nem zera o anel — primitivas em `ultra_core.atalho`). A **0.10.3** (2026-12-25) trouxe o **anel do Atalho cumulativo na rodada** (fila/direto/retry não zeram o anel entre links — era o timeout do álbum pelo Atalho). A **0.10.2** (2026-12-24) trouxe o **mix do Tidal** (`tidal.com/mix/<id>` e `tidal.com/browse/mix/<id>`) com paridade de playlist e a restauração de handler de sinal sem atropelar troca feita dentro do bloco. A **0.10.1** (2026-12-24) trouxe a **API compartilhada de FFmpeg** (`ultra_core.ffmpeg`) e o repin do changelog automático. A **0.10.0** (2026-12-24) reuniu o acumulado desde a 0.9.4: fila única compartilhada com retry que baixa o que faltou, download direto do Atalho com resumo total único sem consumir a fila, banner do Atalho em 32 caracteres com nome em qualquer porta, COMMENT com categorias e endereço fixo, desempenho dos outros modos, cobertura reforçada, canário de Python futuro ativo, artifact do changelog automático, Ruff unificado + pre-commit, modelos coláveis de todos os workflows e o **aviso de demora**. Antes: 0.9.4/0.9.3 em 2026-12-22 (cross-platform, utilidades puras, tradução automática opt-in, raiz do caminho multibyte/backup sem segredos), 0.9.2 em 2026-12-21 (orquestrador `udl`) — veja [[Desenvolvimento e versões]]. Licença GPL-3.0-or-later.

> Se você quer baixar música, instale o programa do serviço (`qobuz-dl-ultra` ou `tidal-dl-ultra`): ele traz o ultra-core como dependência e junto vem o comando único `udl` (desde a 0.9.2 do PyPI). Veja [[Instalação e uso]] e [[Orquestrador udl]].

## Mapa dos módulos

| Módulo | O que oferece |
|---|---|
| `ultra_core.pool` | Pool de workers fixos com backpressure (`run_pool`): downloads paralelos sem task por item, resultado na ordem original, contrato fechado de erro fatal/cancelamento. |
| `ultra_core.orquestrador` | Comando único `udl`/`ultra-dl` (entry point opcional): roteia URL Qobuz/Tidal, lote misto, busca (sem `--em`, pergunta Qobuz/Tidal/Ambos em painel)/comparação, fila unificada, doctor e config próprios. `python3 -m ultra_core` abre a mesma CLI. |
| `ultra_core.ui` | Terminal, caixas, progresso, árvore de downloads e primitivas de apresentação: home com logo em accent e versão em cinza, painel LINKS com URL segmentada clicável (OSC 8, um link só, sem vazar do retângulo), COMMENT destrinchado (`partes_comentario`/`linhas_comentario`, inclusive no `Painel.kv` do inspect) e painel OPÇÃO ALTERADA. |
| `ultra_core.configuracao` | Leitura e edição de opções comuns de `config.ini`, com migração de nomes antigos e `accent_color` nomeado ou `R;G;B`. |
| `ultra_core.tags` | Leitura e gravação de tags e capas em FLAC, MP3 e M4A/MP4, preservando por padrão o que não foi mencionado. |
| `ultra_core.letras` | Busca em cascata de letras sincronizadas, tradução validada (humana sempre vence; automática opt-in via Google Tradutor web não oficial, desligada por padrão) e gravação formato/local independentes (LRC/TTML embutida ou arquivo, desde a 0.10.6). |
| `ultra_core.biblioteca` | Catálogo SQLite (com `upsert_albums` em lote), deduplicação sem reinicializar o banco por faixa, sentinelas, nomes de arquivos e varredura do disco (scan sem stat por filho nem abertura dupla de FLAC). |
| `ultra_core.qualidade` | Qualidade **real** do conteúdo entregue (nunca o teto configurado), com agregação de álbuns/playlists mistos. |
| `ultra_core.replaygain` | Análise local EBU R128 com FFmpeg opcional; não altera o áudio. |
| `ultra_core.apple` | Busca de capa Apple/iTunes com regras de identidade e links Apple Music; pedidos idênticos em voo deduplicam, resultado em cache limitado por sessão e JSON/imagem lidos em streaming com teto. |
| `ultra_core.musicbrainz` | Busca opcional de IDs MusicBrainz com correspondência estrita (1 req/s). |
| `ultra_core.auxiliares` | Tracklist, relatórios `.report.json` (cache validado por assinatura + coalescência de atualizações concorrentes, com fsync por chamada)/`report.html`, índice `collection_index.jsonl`, escrita atômica e preflight de diretórios. |
| `ultra_core.http_cliente`, `ultra_core.http_resiliente` e `ultra_core.http_streaming` | Fábricas de clientes HTTP, repetição seletiva de requisições transitórias e GET com teto de tamanho abortado em streaming. |
| `ultra_core.plataforma` e `ultra_core.cache` | *(desde a 0.9.3; caminho multibyte e backup sem segredos corrigidos na raiz na 0.9.4)* Pastas nativas de config/cache/dados por sistema com migração do legado, orçamento de caminho, colisão case-insensitive/NFC-NFD, Termux, console Windows UTF-8+VT; cache compartilhado com TTL (chave de credencial recusada). Veja [[Cross-platform]]. |
| `ultra_core.demora` | *(desde a 0.10.0 publicada)* Vigia de demora: nenhuma espera possível fica muda — linha viva aos 5 s, espera conhecida ≥ 4 s imediata, permanente `[!]` aos 30 s e no máximo 1/min, `sem dados há Xs` na barra sem bytes, heartbeat do Atalho ≤ 32 caracteres; API `configurar_demora`/`vigiar`/`vigiar_async`/`postfix_sem_dados`/`tela_espera_atalho`/`resumo_esperas`, ambiente `ULTRA_CORE_DEMORA=off|quiet|json`. Veja [detalhes](/kaduvercosa/ultra-core/wiki/Módulos#ultra_coredemora). |
| `ultra_core.comentario` | *(desde a 0.10.0 publicada)* COMMENT com categorias e endereço fixo (01–08): cada informação sempre no mesmo lugar, cabeçalho de categoria só no painel (não gravado na tag), slot vazio colapsa sem placeholder e notas do usuário na última categoria. |
| `ultra_core.fila` e `ultra_core.atalho` | Fila única compartilhada `udl`/Qobuz/Tidal (adicionar com nome, retry baixando o que faltou, anel cumulativo na rodada desde a 0.10.3) e primitivas do Atalho em telas de até 32 caracteres, com progresso escalonado desde a 0.10.4 e buffer ordenado por item desde a 0.10.5, ambas publicadas. Veja [[Fila-compartilhada]]. |
| `ultra_core.ffmpeg` | *(desde a 0.10.1 publicada)* Descoberta/sonda única de FFmpeg/ffprobe para os três programas (`ffmpeg_location` explícito > ambiente > `$APPDIR/bin` > PATH seguro), com aviso do `.wasm` invisível do a-Shell. |
| `ultra_core.executores` | Executores de thread dedicados e limitados (`disco` 4, `sqlite` 2, `cpu` 2) para o trabalho síncrono do núcleo, fora do executor padrão dos programas. |

Descrição, limites e APIs de cada área estão em [[Módulos]] (inclusive pool/backpressure/TaskGroup, [desempenho medido](/kaduvercosa/ultra-core/wiki/Módulos#desempenho) (executores, relatório, capa dedup) e as primitivas de inspect/COMMENT/links). Algo não abriu, não clicou ou não instalou? Veja [[Solução de problemas]]. Instalação por dispositivo e opções de configuração estão em [[Instalação e uso]]. O comando único está em [[Orquestrador udl]]. Para integrar outro aplicativo, veja [[Adotar em outro serviço]].

## Limites do núcleo

O pacote recebe opções, metadados e caminhos de quem o chama. Não lê credenciais nem decide como cada downloader conversa com seu serviço. Interface interativa baseada em `prompt_toolkit`, montagem de tags a partir das APIs de streaming e escolha do destino de arquivos continuam no consumidor. O preflight `ultra_core.auxiliares.destinos` só testa a escrita real (e a limpeza) no caminho já resolvido pelo consumidor, com o fallback que ele passar: não escolhe defaults nem caminhos de iOS/iCloud — localização, sincronização e permissões são do consumidor e do ambiente (veja [detalhes da API](/kaduvercosa/ultra-core/wiki/Módulos#ultra_coreauxiliares) e [exemplo de integração](/kaduvercosa/ultra-core/wiki/Adotar-em-outro-serviço#preflight-do-diretório-de-downloads)).

As dependências obrigatórias são Python puro (`httpx[http2,socks]`, `aiolimiter`, `filelock`, `wcwidth`, `mutagen` e `tqdm`), para instalar no a-Shell sem compilar nada; as três utilidades degradam para reserva só-stdlib quando o pacote falta. Pillow (`covers`) e rapidfuzz (`speed`) são extras opcionais com degradação elegante; FFmpeg é executável opcional só para ReplayGain.

## Páginas da Wiki

- [[Instalação e uso]]
- [[Orquestrador udl]]
- [[Fila-compartilhada]]
- [[Cross-platform]]
- [[Módulos]]
- [[Adotar em outro serviço]]
- [[Solução de problemas]]
- [[Desenvolvimento e versões]]
