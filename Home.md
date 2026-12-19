# ULTRA-CORE

O **ultra-core** é a biblioteca compartilhada que concentra partes reutilizáveis do `qobuz-dl-ultra` e do `tidal-dl-ultra`. Ela fornece APIs Python para metadados, letras sincronizadas, biblioteca local, terminal, configuração, qualidade, capas Apple e arquivos auxiliares. Não é um downloader independente nem contém a lógica de acesso às contas dos aplicativos consumidores.

```bash
pip install ultra-core
```

Requer Python 3.10 ou superior. O pacote declara licença GPL-3.0-or-later. O checkout auditado identifica a versão como `0.8.4`; a tag Git mais recente disponível localmente é `v0.8.3`, e o CHANGELOG não tem seção de release para `0.8.4`. Isso não confirma publicação no PyPI. Consulte [[Desenvolvimento e versões]] para o estado do código e das notas.

## Mapa dos módulos

| Módulo | O que oferece |
|---|---|
| `ultra_core.ui` | Terminal, caixas, progresso, árvore de downloads, painéis e primitivas de apresentação. |
| `ultra_core.configuracao` | Leitura e edição de opções comuns de `config.ini`, com migração de nomes antigos. |
| `ultra_core.tags` | Leitura e gravação de tags e capas em FLAC, MP3 e M4A/MP4. |
| `ultra_core.letras` | Busca em cascata de letras sincronizadas, tradução validada e gravação em tags ou `.lrc`. |
| `ultra_core.biblioteca` | Catálogo SQLite, deduplicação, sentinelas, nomes de arquivos e varredura do disco. |
| `ultra_core.qualidade` | Descrição e agregação de qualidade medida no conteúdo, sem inventar valores. |
| `ultra_core.replaygain` | Análise local EBU R128 com FFmpeg opcional; não altera o áudio. |
| `ultra_core.apple` | Busca de capa Apple/iTunes com regras de identidade e links Apple Music. |
| `ultra_core.musicbrainz` | Busca opcional de IDs MusicBrainz com correspondência estrita. |
| `ultra_core.auxiliares` | Tracklist, relatórios JSON/HTML, índice JSONL, escrita atômica e preflight neutro de diretórios com fallback fornecido pelo consumidor. |
| `ultra_core.http_cliente` e `ultra_core.http_resiliente` | Fábricas de clientes HTTP e repetição seletiva de requisições transitórias. |

A descrição, os limites e as APIs de cada área estão em [[Módulos]]. Para instalar e usar as opções comuns, consulte [[Instalação e uso]]. Para integrar outro aplicativo e definir o que permanece sob seu controle, consulte [[Adotar em outro serviço]].

## Limites do núcleo

O pacote recebe opções, metadados e caminhos de quem o chama. Não lê credenciais nem decide como cada downloader conversa com seu serviço. Recursos específicos do aplicativo, como interface interativa baseada em `prompt_toolkit`, montagem de tags diretamente de APIs de streaming e escolha do destino de arquivos, continuam no consumidor.

`ultra_core.auxiliares.destinos` testa a escrita real e a limpeza no caminho escolhido pelo consumidor; se esse caminho falhar, pode testar o fallback que o consumidor passou. O core não escolhe defaults, nem define caminhos para iOS/iCloud ou outros runtimes. A localização, sincronização, permissões e estratégia de armazenamento são decisões do consumidor e do ambiente em que ele roda. Veja [[Módulos#ultra_coreauxiliares|detalhes da API]] e [[Adotar em outro serviço#preflight-do-diretório-de-downloads|exemplo de integração]].

As dependências obrigatórias são Python puro (`httpx`, `mutagen` e `tqdm`). Pillow e rapidfuzz são opcionais; FFmpeg é um executável opcional para ReplayGain. A intenção de compatibilidade com a-Shell/iOS e iPadOS não equivale a uma matriz de testes nesses sistemas. Os limites de plataforma estão em [[Instalação e uso]].

## Páginas da Wiki

- [[Instalação e uso]]
- [[Módulos]]
- [[Adotar em outro serviço]]
- [[Desenvolvimento e versões]]
