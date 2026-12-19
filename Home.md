# ULTRA-CORE

O **núcleo compartilhado** do [qobuz-dl-ultra](https://github.com/kaduvercosa/qobuz-dl-ultra) e do [tidal-dl-ultra](https://github.com/kaduvercosa/tidal-dl-ultra): o código que os dois programas têm em comum, num pacote só, para parar de portar melhorias à mão de um para o outro.

```bash
pip install ultra-core
```

Requer Python 3.10 ou superior. Licença GPL-3.0-or-later.

## O que tem aqui

| Módulo | Responsabilidade |
|---|---|
| `ultra_core.ui` | terminal compartilhado: caixas coloridas, árvore de downloads, painéis, resumos |
| `ultra_core.configuracao` | tabela única de chaves do `config.ini`, com migração das chaves antigas |
| `ultra_core.tags` | gravar e ler tags e capa em FLAC, MP3 e M4A |
| `ultra_core.letras` | cascata de 11 provedores de letras sincronizadas |
| `ultra_core.biblioteca` | catálogo, dedup, sentinela, nomes de pasta e scan |
| `ultra_core.qualidade` | qualidade real do conteúdo e agregação para pastas mistas |
| `ultra_core.replaygain` | análise local de ReplayGain com FFmpeg |
| `ultra_core.apple` | capa Apple HQ e links do Apple Music |
| `ultra_core.auxiliares` | `Tracklist.txt`, `.report.json`/`report.html`, `collection_index.jsonl` |
| `ultra_core.musicbrainz` | IDs do MusicBrainz (opt-in) |

## Princípios

- **Só Python puro:** `httpx`, `mutagen` e `tqdm`. Instala no a-Shell (iOS/iPadOS) sem compilar nada.
- **Não conhece nenhum serviço de streaming.** O que é de cada serviço (nome, chaves de ID, links) entra como parâmetro, por vocabulário.
- **Não lê `config.ini` nem credenciais por conta própria.** Quem chama passa o caminho e a seção.
- **Os testes nunca tocam a rede real.**
- **Nomes históricos preservados** (`LibraryDB`, `run_scan`, `build_payload`...): adotar o núcleo é trocar o import.

## Páginas da Wiki

- [[Instalação e uso]]
- [[Módulos]]
- [[Adotar em outro serviço]]
- [[Desenvolvimento e versões]]
