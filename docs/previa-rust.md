# Experimentar a CLI Rust

A **0.2.0-dev.1** é uma prévia do executor de programas BR para o Terminal.
O pacote disponível roda em **macOS Apple Silicon (ARM64)**. Não inclui janela
Iced, menu Compilar, geração de executáveis ou instalador.

Para aprender pela interface gráfica, use a [IDE 0.1.0](instalacao.md).
Para conhecer as etapas restantes, consulte o [estado da migração](evolucao.md).

## Baixar e conferir

Na [release 0.2.0-dev.1](https://github.com/alumia-brasil/alumia-br/releases/tag/v0.2.0-dev.1),
baixe estes dois arquivos para a mesma pasta:

- `Alumia-CLI-v0.2.0-dev.1-macos-arm64.tar.gz` — aproximadamente 412 KiB.
- `Alumia-CLI-v0.2.0-dev.1-macos-arm64.tar.gz.sha256` — checksum do pacote.

Abra o Terminal nessa pasta e confira o download:

```sh
shasum -a 256 -c Alumia-CLI-v0.2.0-dev.1-macos-arm64.tar.gz.sha256
```

O resultado esperado termina em `OK`. O SHA-256 desta versão é:

```text
14ec7264a3d08116b3c6500dc8c584fa647f4834a91de444fcdd27b6e507a740
```

Extraia e consulte a ajuda:

```sh
tar -xzf Alumia-CLI-v0.2.0-dev.1-macos-arm64.tar.gz
cd Alumia-CLI-v0.2.0-dev.1-macos-arm64
./br-executor --ajuda
```

Não é preciso instalar Rust, C, Node.js ou Electron, nem configurar o PATH.
Guarde a pasta separada da IDE. Este binário ainda não possui notarização da
Apple; o macOS pode bloquear a abertura. Consulte as [orientações da Apple](https://support.apple.com/pt-br/102445)
para avaliar um aplicativo baixado. A prévia não fornece um instalador assinado.

## Primeiro programa

Salve um arquivo UTF-8 chamado `ola.br` na pasta do executor, com este conteúdo:

```br
texto nome = leia("Seu nome: ")
escreval("Olá, ", nome, "!")
escreval(6 * 7)
```

Execute pelo Terminal:

```sh
./br-executor ola.br
```

Digite `Ana` e pressione Enter. O programa mostra `Olá, Ana!` e depois `42`.
Use um editor de texto que salve texto simples, sem formatação de documento.

## Comandos disponíveis

| Quero… | Comando |
| --- | --- |
| Consultar a ajuda | `./br-executor --ajuda` |
| Executar um arquivo | `./br-executor ola.br` |
| Usar um caminho com espaços | `./br-executor "meus programas/ola.br"` |
| Verificar sintaxe e tipos sem executar | `./br-executor --verificar ola.br` |

`--verificar` produz diagnósticos em JSON, um por linha, quando há erros. Não
executa chamadas como `leia()` ou `escreval()`. A CLI também aceita código pela
entrada padrão; prefira um arquivo quando o programa pede respostas ao usuário.

As opções `--interativo` e `--previa-web` são destinadas à integração com o host
da IDE. Não são necessárias para o exemplo acima.

## Limites desta versão

- Só macOS ARM64 tem pacote funcional. As builds para Mac Intel, Windows e
  Linux compilaram, mas falharam na inicialização por falta dos backends nativos.
- A interface Iced e o compilador AOT ainda não foram entregues.
- A implementação HTTP é inicial; os tutoriais de sites e os controles da IDE
  continuam documentando a versão 0.1.0.
- Os cinco testes do pacote cobrem operações básicas da CLI. Não comprovam
  paridade completa da nova IDE ou de todos os exemplos públicos.

Para relatar um problema, informe **CLI Rust 0.2.0-dev.1**, versão do macOS,
comando executado, um `.br` pequeno e a saída completa. [Abrir um relato](https://github.com/alumia-brasil/alumia-br/issues/new/choose).

[Voltar ao projeto](../README.md) · [Todas as releases](https://github.com/alumia-brasil/alumia-br/releases)
