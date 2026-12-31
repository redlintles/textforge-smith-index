# textforge-smith-index

Índice de pipelines do [TextForge](https://crates.io/crates/textforge). Quem os baixa, executa e publica é o `txfs`, do [textforge-smith](https://github.com/redlintles/textforge-smith).

## Usar um pipeline

```sh
txfs list --remote                     # o que existe aqui
txfs info demo_slug                    # detalhes, com o modo de leitura e as limitações
txfs info demo_slug --readme           # a explicação completa
echo "banana" | txfs exec -p demo_slug # baixa, se preciso, e executa
```

Um pipeline pode ler e gravar arquivos no seu computador. Antes de executar um de alguém que você não conhece, leia o `pipeline.tft` dele.

## Contribuir

Pipelines novos e versões novas entram só por pull request, que o `txfs` abre por você.

1. Crie uma pasta com o `meta.toml`, o `README.md`, o `pipeline.tft` e o `tests.json`, como descrito abaixo.
2. Confira tudo sem enviar nada:

   ```sh
   txfs upload meu_pipeline --dry-run
   ```

3. Abra o pull request:

   ```sh
   txfs upload meu_pipeline
   ```

O `txfs` gera o `pipeline.tfb`, roda os testes e mostra o link do pull request. Se você não pode escrever neste repositório, ele usa um fork na sua conta. A versão fica disponível para todos quando o pull request é revisado e aceito.

## Formato

```text
pipelines/<nome>/
  meta.toml       descrição, limitações e dependências
  README.md       explicação para quem vai usar
  pipeline.tft    a versão em texto
  pipeline.tfb    o bytecode, gerado pelo txfs upload
  tests.json      os testes
```

```toml
name = "meu_pipeline"        # igual ao nome da pasta
version = "0.1.0"            # aumenta a cada mudança
author = "seu_usuario"
description = "O que o pipeline faz"
min_version = "0.4.0"        # TextForge mais antigo que o executa
read_mode = "line"           # como o texto é entregue ao pipeline
limitations = [              # avisos curtos; [] se não houver
  "só reconhece datas no formato dd/mm/aaaa",
]

[dependencies]               # só se ele usar ppjn
outro_pipeline = "^1.0.0"
```

| `read_mode` | O pipeline roda |
|---|---|
| `all` | uma vez, com o arquivo inteiro |
| `line` | uma vez por linha |
| `chunk-N` | uma vez a cada N caracteres, como `chunk-4096` |

Escolha o modo para o qual o pipeline foi feito: o mesmo pipeline pode dar outro resultado em outro modo.

O `txfs` mostra as `limitations` a cada execução, então ponha ali o que pode dar um resultado inesperado. O `README.md` explica o pipeline por inteiro, com um exemplo de entrada e saída. O [demo_slug](pipelines/demo_slug) serve de modelo.

Para usar outro pipeline do índice, escreva `ppjn ../outro_pipeline/pipeline.tfb;` e declare-o em `[dependencies]`.

O `tests.json` tem ao menos um teste, e o resultado precisa ser idêntico a `expected`:

```json
[
  { "start": "banana", "expected": "Banana!" }
]
```

As regras completas estão em [docs/formato.md](https://github.com/redlintles/textforge-smith/blob/main/docs/formato.md) do textforge-smith.

## Para quem mantém o índice

As versões antigas de um pipeline ficam só no histórico do git, e o `txfs` as procura ali. Por isso:

- não reescreva o histórico da `main` (`push --force`);
- não altere um pipeline sem aumentar o `version`;
- não junte duas versões do mesmo pipeline num só commit.
