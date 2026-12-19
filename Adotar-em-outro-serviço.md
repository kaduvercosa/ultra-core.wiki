# Adotar em outro serviço

O ultra-core não conhece nenhum serviço de streaming nem busca credenciais. O programa consumidor resolve autenticação, lê sua API e converte os dados para os contratos neutros do núcleo. O núcleo executa apenas as operações pedidas com as opções e caminhos recebidos. Para instalação e defaults comuns, veja [[Instalação e uso]]; para limites de cada módulo, veja [[Módulos]].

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
- **Letras:** forneça `OpcoesLetra` ou objeto equivalente com `lyrics_providers`, `lyrics_word_sync` e `lyrics_translation_lang`. O consumidor monta a consulta da faixa e decide `embed_lyrics`, `save_lrc`, ISRC, UPC, duração e `video_id` quando disponíveis.
- **Tags:** monte o dicionário estilo Vorbis com os dados obtidos pela API e passe bytes da capa e `VocabularioServico`. A biblioteca não busca metadados de serviço.
- **Terminal:** passe nome, comandos, estado e métricas de serviço à `TerminalUI`/renderizadores. A base do seletor produz dados e tema; key bindings e navegação interativa ficam no consumidor.
- **Capa e MusicBrainz:** chame explicitamente as APIs quando a opção do aplicativo permitir. Elas fazem requisições externas; o pacote não habilita recursos por conta própria.

## Armazenamento e iCloud

O ultra-core não escolhe entre iCloud e armazenamento do dispositivo, não acessa APIs do iCloud e não sincroniza arquivos. Ele recebe caminhos locais e trabalha com eles por meio de APIs Python/SQLite. Se um caminho pertence a uma pasta sincronizada, a decisão e o comportamento de disponibilidade/sincronização pertencem ao aplicativo consumidor e ao sistema operacional. A API de preflight abaixo apenas verifica os caminhos que o consumidor já resolveu; não conhece defaults, configuração, iOS, iCloud nem runtime.

## Preflight do diretório de downloads

Desde a API descrita no README como parte da versão 0.8.4, `ultra_core.auxiliares.destinos` oferece uma checagem reutilizável de gravação. O consumidor escolhe o caminho preferido e calcula o fallback apropriado para seu aplicativo e runtime antes de chamar o core. O core cria diretórios ausentes, grava e remove um arquivo temporário exclusivo no destino para testar a operação real, e só tenta o fallback se o preferido não puder ser preparado.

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

As dependências obrigatórias são `httpx`, `mutagen` e `tqdm`, todas empacotadas como dependências Python. Pillow (`covers`) e `rapidfuzz` (`speed`) são extras opcionais com fallback; FFmpeg só é necessário para ReplayGain e não é instalado pelo pacote. O projeto requer Python 3.10+. CI testa Ubuntu com Python 3.10–3.13; a intenção de funcionar no a-Shell/iOS/iPadOS não constitui teste nesses dispositivos.

As interfaces do pacote ainda estão na série 0.x. O checkout auditado declara `__version__` como `0.8.4`, enquanto a tag Git mais recente disponível localmente é `v0.8.3` e o CHANGELOG não tem seção de release para `0.8.4`. Esses dados não confirmam publicação no PyPI. Confira [[Desenvolvimento e versões]] e a página do PyPI antes de comunicar uma release publicada.

## Verifique comportamentos que pertencem ao consumidor

A integração deve decidir o que o núcleo não pode inferir: nomes e IDs vindos da API, autenticação, flags, quando buscar capa Apple/MusicBrainz, quando gravar tags, qual diretório usar e como tratar um retorno `None` ou erro. O núcleo não substitui o downloader nem garante disponibilidade de provedores externos.

Não importe opções ou vocabulários dos programas Qobuz/Tidal para representar um novo serviço sem revisar os campos. Use os contratos neutros exportados em `ultra_core.tags`, `ultra_core.biblioteca`, `ultra_core.apple` e `ultra_core.letras`. A API pública da biblioteca está em `ultra_core/biblioteca/__init__.py`; as outras exportações estão nos `__init__.py` dos respectivos subpacotes.
