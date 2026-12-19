# Adotar em outro serviço

O núcleo não conhece nenhum serviço de streaming. Para usá-lo num programa novo, você descreve o vocabulário do seu serviço e entrega ao núcleo as faixas já traduzidas.

## 1. Descreva o seu serviço

| O quê | Classe | Exemplo |
|---|---|---|
| tags e links | `ultra_core.tags.VocabularioServico` | nome da fonte, chave de ID da faixa, links |
| biblioteca em disco | `ultra_core.biblioteca.VocabularioBiblioteca` | `source`, chaves de ID de álbum, nome do arquivo de dedup |
| capa Apple | `VocabularioApple` | nome nas mensagens, variáveis de ambiente, pasta do diário de erros |

```python
from ultra_core.biblioteca import LibraryDB, VocabularioBiblioteca, run_scan

vocabulario = VocabularioBiblioteca(
    source="meuservico",
    chaves_id_album=("MEUSERVICOALBUMID",),
    nome_arquivo_dedup="meuservico_dl.db",
)
lib = LibraryDB("library.db", vocabulario)
relatorio = await run_scan(lib, "~/Musica", vocabulario=vocabulario)
```

## 2. Entregue as opções prontas

- **Letras:** `OpcoesLetra` aceita qualquer objeto com `lyrics_providers`, `lyrics_word_sync` e `lyrics_translation_lang`. Quem chama traduz suas faixas e resolve a própria configuração.
- **Configuração:** passe caminho e seção para `ler_config` e `ler_valores`. O núcleo não lê credenciais.
- **Terminal:** o que é específico do serviço (nome do programa, comandos, qualidade, métricas) entra como parâmetro do `TerminalUI`. Para o seletor de cores, o tema sai como dict e você monta o `Style` do prompt_toolkit.

## 3. Respeite as regras

- Dependências só Python puro, para continuar instalando no a-Shell.
- Nada de ler `config.ini` ou credenciais dentro do núcleo.
- Testes sem rede real.

A API pública completa está em `ultra_core/biblioteca/__init__.py` (`__all__`) e nos docstrings de cada módulo.
