# demo_slug

Pipeline de demonstração do textforge-smith. Limpa os espaços do texto, põe a primeira letra em maiúscula e acrescenta uma assinatura no fim.

```sh
echo "red   Orange" | txfs exec -p demo_slug
```

```text
Red Orange — processed by TextForge!!
```

## Limitações

- **Junta tudo numa linha só.** Quebras de linha, tabs e espaços repetidos viram um único espaço. Não use num texto cujas linhas importam.
- **Só a primeira letra muda.** As outras palavras ficam como estão, e "ÉLAN" continua "ÉLAN".
- **Uma entrada vazia não fica vazia.** O resultado é só a assinatura.
- **É feito para o modo `all`.** Em `line`, cada linha recebe a sua assinatura, inclusive as vazias.
