# Orquestrador udl

O `udl` (também `ultra-dl`) é o comando único dos programas ultra: ele reconhece pela URL qual programa usar — Qobuz ou Tidal — e repassa comandos e flags fiéis ao programa instalado. Ele **não baixa nada por conta própria**: quem baixa continua sendo o `qobuz-dl-ultra` ou o `tidal-dl-ultra`, com login, config e biblioteca próprios.

O comando mora no ultra-core como entry point opcional: os dois programas já dependem do núcleo, então o `udl` chega junto com ele, sem pacote novo. Importar a biblioteca (`import ultra_core`) não carrega a CLI. Sem o entry point no PATH (por exemplo, no a-Shell antes de reinstalar o pacote editável), `python3 -m ultra_core` abre a mesma CLI, com os mesmos comandos, flags e códigos de saída.

> Estado: o orquestrador está **publicado** desde a 0.9.2 do PyPI (2026-12-21); a versão publicada atual é a **0.10.6** (2026-12-25, release `v0.10.6`; a `master` traz o mesmo código, só com documentação pós-release depois da tag). A 0.10.0 reuniu fila única/retry/Atalho de 32 caracteres com resumo total único/COMMENT com categorias/aviso de demora; a 0.10.1 trouxe a API de FFmpeg; a 0.10.2, o mix do Tidal; a 0.10.3, o anel do Atalho cumulativo; a 0.10.4, o progresso escalonado do Atalho; a 0.10.5, o buffer ordenado do Atalho; a 0.10.6, o formato/local das letras independentes com TTML — veja [[Fila-compartilhada]], [[Cross-platform]] e [[Desenvolvimento e versões]].

## Home inicial

Sem argumentos ou com `--help`/`-h` (`udl`, `ultra-dl` e `python3 -m ultra_core`), abre a mesma tela inicial dos programas irmãos: logo em bloco `ULTRA`/`CORE` em `accent_color`, a versão (`ultra-core vX.Y.Z`) em cinza logo abaixo, `Uso: udl [FLAGS] COMANDO [ARGUMENTOS]...`, o painel **Início rápido** (`udl dl <url>` reconhecendo Qobuz/Tidal pela URL, `udl doctor`, `udl rotear <url>` e `udl search <termo>`), os **Comandos**, as **Flags globais** e as **Dicas** — onde entra o estado dos dois programas (instalado/não instalado), o perfil ativo quando há um e o caminho `python3 -m ultra_core`.

Só comandos e rótulos antes de `:` levam `accent_color` (o logo é a marca); explicações, bordas e títulos ficam na cor padrão do terminal. Com `NO_COLOR` ou saída sem TTY não sai ANSI nenhum e o texto continua legível. Em terminal estreito (40 colunas inclusive; testado em 40/72/80) o logo em bloco ainda cabe e os painéis quebram dentro da largura; abaixo disso o logo degrada para o texto `ULTRA-CORE` e, sem Unicode, `#` entra no lugar de `█`. Nos comandos próprios do orquestrador (`rotear`, `doctor`, `config`, `fila`, `completion`, `update`), `-h`/`--help` também abre esta home em vez de executar a ação — pedir ajuda nunca apaga a fila; argumento inesperado em `fila listar|rodar|limpar` é erro de uso, sem gravar nada. `--help` como **valor** de `config`/`fila` é dado, não pedido de ajuda. Nos comandos de repasse/compartilhados, `--help` é do programa irmão e vai fiel.

## Comandos

```text
udl <url>                        baixa: reconhece Qobuz/Tidal pela URL
udl dl <url> [url...]            lote, inclusive misto dos dois programas
udl dl @lista.txt                lote de arquivo, um link por linha
udl rotear <url|id|isrc>         mostra para qual programa iria, sem baixar
udl search <termo>               pergunta Qobuz, Tidal ou Ambos em painel
udl search <termo> --em tidal    busca direto no Tidal (termo posicional)
udl comparar <termo>             mesma busca nos dois, lado a lado
udl qobuz <comando...>           repasse fiel ao qobuz-dl-ultra (qdl)
udl tidal <comando...>           repasse fiel ao tidal-dl-ultra (tdl)
udl tags [pasta] --em tidal      modo compartilhado no programa escolhido
udl doctor                       diagnóstico dos dois programas e do orquestrador
udl fila adicionar <url>         fila unificada dos dois programas
udl fila listar|rodar|remover N|limpar
udl config show                  configuração e perfis do orquestrador
udl config set <chave> <valor>   grava preferência (nunca credencial)
udl completion bash|zsh|fish     completar comandos no shell
udl update --check               verificar versão nova dos três pacotes
```

Flags depois das URLs são do programa do link e vão repassadas sem interpretação. Flags do orquestrador: `--em qobuz|tidal|ambos`, `--simular` (imprime o comando que rodaria, sem executar) e `--perfil NOME` antes do comando. Depois de `--`, tudo é do programa.

## Busca: pergunta a plataforma

`udl search <termo>` sem `--em`, em terminal interativo, abre o painel **Buscar onde?** com o termo e as opções `1: Qobuz`, `2: Tidal`, `3: Ambos` (também aceita digitar `qobuz`/`tidal`/`ambos`); escolha inválida pede de novo e Ctrl+C/EOF cancela com erro de uso indicando o `--em`. Com `--em qobuz|tidal|ambos` vai direto, sem perguntar. `udl comparar <termo>` busca nos dois direto, e `--simular`/entrada sem TTY também não perguntam (rodam nos dois, para script não travar esperando resposta).

O repasse respeita o que cada programa aceita: o termo vai **posicional ao tidal**; ao qobuz **não vai**, porque o `search` dele é interativo e rejeitava o termo com “Argumentos não reconhecidos” — só as flags que ele aceita (`-l`/`--limit`, `-sd`/`--sort-date`, `-sq`/`--skip-quality`, `--filter-label`) são repassadas, o painel **Buscando no Qobuz** avisa para digitar o termo na tela do Qobuz, e flag exclusiva de um programa não vaza para o outro (`--filter-label`, por exemplo, fica fora do repasse ao tidal).

## Roteamento: só o inequívoco vai sozinho

| Referência | Rota |
|---|---|
| URL `qobuz.com` (incl. `play.`/`open.`/`www.`) | qobuz-dl-ultra |
| URL `tidal.com` (incl. `listen.`/`www.` e sufixo `/u`) | tidal-dl-ultra |
| `qobuz:<id>` / `tidal:<id>` | programa do prefixo, ID repassado pelado |
| ISRC | existe nos dois: pede `--em` ou `isrc_padrao` no config |
| ID pelado | pode ser dos dois: pede prefixo, `--em` ou `id_padrao` |

Nada de chute: referência ambígua é erro claro pedindo a escolha.

## Fila unificada

```text
udl fila adicionar <url> [url...] [flags]
udl fila listar
udl fila rodar        # item que falha continua na fila
udl fila remover 2
udl fila limpar
```

## Configuração e perfis

`Documents/.ultra-dl/config.ini` no iOS/a-Shell; fora dele, pasta nativa de cada sistema desde a 0.9.3 publicada (antes, `~/.config/ultra-dl/config.ini`, migrado automaticamente sem apagar a origem) ([[Cross-platform]]). Só preferências de roteamento, nunca credencial.

```text
udl config show
udl config set isrc_padrao tidal
udl config set programa_padrao qobuz
udl config set flags_tidal --multi-tags
udl config set --perfil casa programa_padrao tidal
udl --perfil casa tags pasta
```

Chaves: `accent_color`, `programa_padrao`, `isrc_padrao`, `id_padrao`, `executavel_qobuz`, `executavel_tidal`, `flags_qobuz`, `flags_tidal` (flags extras anexadas a toda chamada daquele programa).

Perfis separam preferências por nome: grave com `udl config set --perfil casa <chave> <valor>` e use com `udl --perfil casa <comando>` (a home mostra o perfil ativo nas Dicas). O `accent_color` do orquestrador aceita nome de cor (`red`/`vermelho`, `azul-marinho`…) ou `R;G;B`; valor inválido degrada para o padrão `95;168;211` com aviso, sem bloquear o comando.

## Como o programa irmão é encontrado

1. `executavel_qobuz`/`executavel_tidal` do config;
2. `ULTRA_DL_QOBUZ_CMD`/`ULTRA_DL_TIDAL_CMD` do ambiente;
3. `qdl`/`qobuz-dl` ou `tdl`/`tidal-dl` no PATH;
4. módulo Python instalado (`python -m qobuz_dl`/`tidal_dl`) — o caminho do a-Shell quando o script de entrada não está no PATH.

## Programa não instalado ou quebrado

Se o programa do link não estiver instalado, o `udl` avisa nomeando o programa e o dispositivo detectado, com o comando literal para baixar naquele aparelho — no download, na busca, no `udl rotear`, no `udl doctor` (com painel de instalação por programa faltante), na home e ao adicionar à fila. Um programa ausente **nunca bloqueia o outro**: num lote misto, o grupo instalado baixa e só o grupo ausente falha, com o aviso.

| Dispositivo | Instalar (exemplo qobuz; para o tidal, troque por `tidal-dl-ultra`) |
|---|---|
| iOS/iPadOS (a-Shell) | `pip install -U qobuz-dl-ultra` |
| Android (Termux) | `pkg install python`, depois `pip install -U qobuz-dl-ultra` |
| Windows | `py -m pip install -U qobuz-dl-ultra` |
| macOS | `python3 -m pip install -U qobuz-dl-ultra` |
| Linux | `python3 -m pip install --user -U qobuz-dl-ultra` (ou `pipx install qobuz-dl-ultra`) |

Depois de instalar, confira com `udl doctor`. Detalhes e extras em [[Instalação e uso]]; diagnóstico passo a passo em [[Solução de problemas]].

Se o programa está instalado mas falha ao importar (dessincronia com o ultra-core, editável ou não), o `udl` avisa nomeando o erro e como atualizar os dois juntos, sem traceback cru e sem bloquear o outro programa; o `udl doctor` mostra esse estado. O reparo sugerido mira o Python do venv do programa irmão (não o do shell) e a sonda `--version` não barra lançador relativo dependente da pasta atual, com cache por caminho/mtime/ambiente que não mascara dessincronia nova.

## Ainda não implementado

- Deduplicar entre catálogos por ISRC na biblioteca comum (`udl sync-favorites --em ambos` já funciona pelo repasse).
- Comparação de qualidade real do mesmo álbum nos dois antes de baixar.
- Histórico unificado de downloads a partir dos `.report.json` dos dois.

## Fila única, adicionar e retry (desde a 0.10.0 publicada)

Desde a 0.10.0 publicada no PyPI (anel cumulativo na 0.10.3 e
progresso escalonado na 0.10.4 e buffer ordenado na 0.10.5, todas publicadas), a fila é
**uma só** para `udl`,
Qobuz e Tidal: qualquer porta (`udl`, `qobuz-dl`, `tidal-dl`,
`python3 -m ultra_core.fila`) adiciona, lista e consome os mesmos
itens, delegando cada link ao programa dono com o perfil gravado.
`udl adicionar "LINK"` é atalho de `fila adicionar` e confirma com
o nome do conteúdo; `udl retry` baixa de novo só o que
faltou/falhou; o resultado do Atalho é **só o resumo total da
fila em texto puro** (sem barra/aviso/log intermediário em
stdout/stderr, qualquer que seja o tipo de conteúdo), em telas
de até 32 caracteres. Detalhes em [[Fila-compartilhada]].
