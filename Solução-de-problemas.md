# Solução de problemas

Diagnóstico rápido do ultra-core e do orquestrador `udl`. Antes de tudo, confira o estado real das versões: a **0.10.6 do PyPI (2026-12-25) é a versão publicada atual** — `udl`/`ultra-dl`, `python3 -m ultra_core`, home com logo, `search` perguntando a plataforma, painel LINKS segmentado, COMMENT destrinchado e com categorias, fila única com retry, aviso de demora, anel do Atalho cumulativo, progresso escalonado e buffer ordenado do Atalho, formato/local das letras com TTML, mix do Tidal, API de FFmpeg, o desempenho novo (executores/relatório/capa dedup), cross-platform, utilidades puras e tradução automática opt-in (veja [[Desenvolvimento e versões]] e [[Cross-platform]]). Versões 0.9.1 e abaixo não trazem o orquestrador. Se um comando abaixo “não existe”, provavelmente é versão antiga ou outro Python.

## `udl: command not found` (ou `ultra-dl` não abre)

1. Tente a mesma CLI sem entry point: `python3 -m ultra_core` (sem argumentos abre a home; `python3 -m ultra_core doctor` diagnostica). Mesmos comandos, flags e códigos de saída do `udl`.
2. Se nem isso abre, o núcleo instalado é 0.9.1 ou anterior (sem orquestrador) ou o pacote não está instalado neste Python; atualize para a 0.10.6 (ou, no mínimo, a 0.9.2, que trouxe o orquestrador). Confira o Python do aparelho (suporte: **3.10 a 3.15**; a-Shell roda 3.13) e instale pelo pip do dispositivo — tabela em [[Instalação e uso]].
3. Instalou e continua sem achar? O script pode estar fora do PATH; o `python3 -m ultra_core` contorna isso enquanto o PATH não é ajustado.

## Programa não instalado (qobuz/tidal)

O `udl` avisa nomeando o programa e o dispositivo detectado, com o comando literal daquele aparelho — no download, na busca, no `udl rotear`, no `udl doctor`, na home e ao adicionar à fila. Um programa ausente **nunca bloqueia o outro**: num lote misto, o grupo instalado baixa e só o grupo ausente falha.

| Dispositivo | Instalar (exemplo qobuz; para o tidal, troque por `tidal-dl-ultra`) |
|---|---|
| iOS/iPadOS (a-Shell) | `pip install -U qobuz-dl-ultra` |
| Android (Termux) | `pkg install python`, depois `pip install -U qobuz-dl-ultra` |
| Windows | `py -m pip install -U qobuz-dl-ultra` |
| macOS | `python3 -m pip install -U qobuz-dl-ultra` |
| Linux | `python3 -m pip install --user -U qobuz-dl-ultra` (ou `pipx install qobuz-dl-ultra`) |

Depois de instalar, confira com `udl doctor`. Se o programa já existe mas fora do PATH, aponte o executável: `udl config set executavel_qobuz <caminho>` (ou `executavel_tidal`). A ordem de procura é: config (`executavel_*`) → ambiente (`ULTRA_DL_QOBUZ_CMD`/`ULTRA_DL_TIDAL_CMD`) → `qdl`/`qobuz-dl` ou `tdl`/`tidal-dl` no PATH → módulo Python instalado (`python -m qobuz_dl`/`tidal_dl`, o caminho do a-Shell).

## Programa instalado, mas quebrado

Se o programa está instalado mas falha ao importar (dessincronia com o ultra-core, em modo editável ou não), o `udl` avisa nomeando o erro e como atualizar os dois juntos, sem traceback cru e sem bloquear o outro programa no lote misto. O `udl doctor` mostra esse estado. Atualize núcleo e programa juntos — os consumidores declaram faixa compatível com a série publicada que usam e misturar `master` de um com PyPI antigo do outro é a causa típica. O reparo sugerido pelo `udl` mira o Python do venv do programa irmão; se o comando sugerido apontar para outro Python, confira com `udl doctor` qual executável foi resolvido.

## Referência ambígua: ISRC ou ID pelado

Nada de chute: ISRC existe nos dois catálogos e ID pelado pode ser dos dois, então o `udl` pede a escolha. Resolva com `--em qobuz|tidal`, com prefixo (`qobuz:<id>`/`tidal:<id>`) ou grave o padrão uma vez: `udl config set isrc_padrao tidal` / `udl config set id_padrao qobuz`. Para só ver para onde iria, sem baixar: `udl rotear <url|id|isrc>`. Com `--simular`, o `udl` imprime o comando que rodaria, sem executar.

## Busca perguntando a plataforma (ou “Argumentos não reconhecidos” no Qobuz)

`udl search <termo>` sem `--em`, em terminal interativo, pergunta **Buscar onde?** (1 Qobuz, 2 Tidal, 3 Ambos) — é o desenho atual, não travamento: responda o número/nome, ou pule a pergunta com `--em qobuz|tidal|ambos`; `udl comparar <termo>` busca nos dois direto e `--simular`/script sem TTY não pergunta. Ao escolher Qobuz, o termo **não** é repassado (o `search` dele é interativo): digite o termo na tela do Qobuz, como o painel avisa. “Argumentos não reconhecidos” ao buscar no Qobuz era o defeito antigo de repassar o termo posicional — atualize núcleo/programas juntos para a `master`/publicação com a pergunta. Detalhes em [Busca: pergunta a plataforma](/kaduvercosa/ultra-core/wiki/Orquestrador-udl#busca-pergunta-a-plataforma).

## Ajuda que não executa (e `--help` como valor)

Nos comandos próprios do orquestrador (`rotear`, `doctor`, `config`, `fila`, `completion`, `update`), `-h`/`--help` abre a home em vez de executar a ação — pedir ajuda nunca apaga a fila (`udl fila limpar --help` só mostra a home). Argumento inesperado em `fila listar|rodar|limpar` é erro de uso e não grava nada. Já `--help` como **valor** de `config`/`fila` é dado, não pedido de ajuda. Nos comandos de repasse/compartilhados, `--help` é do programa irmão e vai fiel.

## Link cortado, fora da caixa ou não clicável no inspect

Desenho atual (publicado): com clique (cor/TTY, fora do espelho do Atalho), a URL fica **dentro** do retângulo do painel LINKS, quebrada só visualmente em segmentos; cada segmento é o mesmo link OSC 8 com a URI inteira — tocar qualquer trecho, inclusive a continuação no iPhone estreito, abre o endereço completo, sem vazar da borda. O COMMENT aparece destrinchado, cada parte na própria linha, e link do COMMENT segue a mesma regra.

- **Sem clique** (`NO_COLOR`, sem TTY, `--no-color` ou espelho do Atalho): não há retângulo nem ANSI e a URL sai pura e íntegra numa linha só, fora da caixa, pronta para copiar. Isso é o comportamento esperado, não defeito.
- **Esquema não-web** nunca vira clique.
- **Link abrindo cortado** era o defeito antigo (URL segmentada resolvida por trecho / linha lógica transbordando o retângulo): atualize núcleo e programa juntos para a `master`/publicação que traz o painel segmentado. A confirmação do clique no aparelho é do uso real — se ainda cortar no seu terminal, anote aparelho, largura e comando ao relatar.

## Cor errada, sem cor ou `accent_color` ignorado

`accent_color` aceita nome de cor em inglês ou pt-BR (`red`/`vermelho`, `azul-marinho`, `salmão`…; sem distinção de caixa/acento/hífen) ou `R;G;B`. Valor inválido **não bloqueia** o programa: degrada para o padrão `95;168;211` com aviso no log. Na home, só logo, comandos e rótulos antes de `:` levam accent; explicações, bordas e títulos ficam na cor padrão e a versão sai em cinza logo abaixo do logo — explicação sem cor é o desenho. Com `NO_COLOR` ou saída sem TTY não sai ANSI nenhum e o texto continua legível. Em terminal muito estreito o logo em bloco degrada para o texto `ULTRA-CORE`; sem Unicode, `#` entra no lugar de `█`.

## Config e perfis do orquestrador

`Documents/.ultra-dl/config.ini` no iOS/a-Shell; fora dele, pasta nativa de cada sistema desde a 0.9.3 publicada (antes, `~/.config/ultra-dl/config.ini`, migrado automaticamente) ([[Cross-platform]]). Só preferências de roteamento, nunca credencial. Chaves: `accent_color`, `programa_padrao`, `isrc_padrao`, `id_padrao`, `executavel_qobuz`, `executavel_tidal`, `flags_qobuz`, `flags_tidal`. Veja com `udl config show`, grave com `udl config set <chave> <valor>`, separe por perfil com `udl config set --perfil casa <chave> <valor>` e use com `udl --perfil casa <comando>` (a home mostra o perfil ativo). Login, pasta de downloads e config de cada serviço são do programa irmão, não do orquestrador.

## Extras e ferramentas opcionais ausentes

- **Sem Pillow** (extra `covers`): a capa Apple fica sem prova visual; verificações de texto/metadados (duração, posição, contagem) continuam vetando troca errada.
- **Sem rapidfuzz** (extra `speed`): o scan da biblioteca usa `difflib` da biblioteca padrão — mais lento, mesmo critério (fuzzy vai para revisão, nunca marca sozinho).
- **Sem FFmpeg**: ReplayGain retorna `None` (sem medição), sem alterar o arquivo. FFmpeg é executável externo opcional, não dependência Python; timeout e medidas inválidas também retornam `None`.

Instale os extras com `python -m pip install "ultra-core[covers]"`, `"ultra-core[speed]"` ou `"ultra-core[all]"`.

## Qualidade “desconhecida”, letra descartada, tag preservada

- **Qualidade:** o núcleo mostra a qualidade **real** do conteúdo, nunca o teto do nível configurado. Sem fonte confiável, sai `qualidade desconhecida` e a pasta não ganha qualidade falsa; álbum/playlist misto é agregado sem declarar uniformidade que não existe.
- **Letras:** só letra **sincronizada** é aceita; letra plana é descartada e a cascata tenta a próxima fonte. Tradução recusada nas checagens não descarta a letra sincronizada original.
- **Tags:** gravar preserva por padrão o que não foi mencionado — inclusive tags desconhecidas, IDs/links de outro serviço e a capa. Valor vazio remove só a chave indicada; limpeza total só com `OpcoesTags(preservar_desconhecidas=False)`.

## Travou sem avisar o motivo? (aviso de demora)

Desde a 0.10.0 publicada (presente na 0.10.6 do PyPI), nenhuma espera possível fica muda: aos 5 s aparece a linha viva com operação/serviço/item/tempo/motivo, espera conhecida de 4 s ou mais avisa de imediato com contagem regressiva, aos 30 s sai a linha permanente `[!]` e depois no máximo uma por minuto. Se o seu núcleo é anterior à 0.10.0, esse aviso ainda não existe — atualize para a 0.10.6 publicada. Com o aviso presente e mesmo assim mudo, confira `ULTRA_CORE_DEMORA` (`off` desliga; `quiet` só a partir de 60 s; `json` manda só pelo canal de eventos) e se a saída não é TTY (sem TTY só saem as permanentes, sem ANSI). No Atalho, o resultado é só o resumo total da fila em texto puro — barra/aviso/log intermediário não volta no resultado, e o progresso ao vivo fica no banner de até 32 caracteres. Detalhes em [Módulos](/kaduvercosa/ultra-core/wiki/Módulos#ultra_coredemora) e [[Fila-compartilhada]].

## Ainda travado?

Rode `udl doctor` e anote: dispositivo, Python, como o núcleo foi instalado (PyPI 0.10.6 ou editável, e a versão exata), comando exato e a mensagem inteira. Sem credencial no relato — o núcleo não lê credenciais e nenhum diagnóstico precisa delas. Referências: [[Orquestrador udl]], [[Instalação e uso]], [[Módulos]] e [[Desenvolvimento e versões]].
