# Evolução da Alumia: Rust + Iced

**A IDE completa continua na versão 0.1.0, em C/Electron.** A primeira prévia
Rust, **0.2.0-dev.1**, já pode ser baixada e executada pelo Terminal no macOS
Apple Silicon. Ela ainda não inclui a nova interface Iced.

[Baixar a IDE](https://github.com/alumia-brasil/alumia-br/releases/tag/v0.1.0) ·
[Experimentar a CLI Rust](previa-rust.md) ·
[Todas as releases](https://github.com/alumia-brasil/alumia-br/releases)

## O que existe em cada versão

| Recurso | IDE 0.1.0 | Prévia Rust 0.2.0-dev.1 |
| --- | --- | --- |
| Interface gráfica | Electron, disponível | Iced, ainda pendente |
| Execução de programas BR | Pela IDE e ferramentas incluídas | Pela CLI `br-executor` |
| Geração de executáveis | C e compilador incluído | AOT ainda pendente |
| Documentação integrada e editor web | Disponíveis na IDE | Sem interface para esses fluxos |
| Núcleo de documentos, projetos e preferências | Usado pela IDE | Incrementos implementados; integração Iced pendente |
| Servidor HTTP | Disponível na IDE e programas compilados | Implementação inicial; matriz de ciclo de vida incompleta |
| Instalação por Homebrew | Cask `alumia` | Sem cask próprio; download manual |

O objetivo da migração é usar Rust na linguagem, nos serviços e na interface
desktop com Iced. A nova arquitetura não usa Tauri, Electron ou uma interface
React. Os arquivos de programas continuam com a extensão `.br`.

<a name="plataformas-da-previa"></a>

## Plataformas da prévia

As builds de 2 de dezembro de 2026 usaram o mesmo código em runners nativos:

| Plataforma | Compilou | Executou | Download da prévia |
| --- | --- | --- | --- |
| macOS Apple Silicon (ARM64) | Sim | 5 verificações aprovadas | Disponível |
| macOS Intel (x64) | Sim | Backend nativo indisponível | Não disponível |
| Windows x64 | Sim | Backend nativo indisponível | Não disponível |
| Linux x64 | Sim | Backend nativo indisponível | Não disponível |

Compilar não basta para oferecer um pacote utilizável. Os três destinos
pendentes encerram já na inicialização por falta da implementação nativa.
Por isso, só o pacote ARM64 está anexado à [pré-release pública](https://github.com/alumia-brasil/alumia-br/releases/tag/v0.2.0-dev.1).

O teste do pacote ARM64 verificou ajuda, saída UTF-8, entrada pelo teclado,
código de retorno e diagnóstico JSON, com cópia do binário e PATH vazio.
Depois da publicação, também foram conferidos o download, o checksum e uma
execução após extração. Isso não representa validação de uma IDE Iced.

## Próximas etapas

- Implementar e validar os backends de Windows, Linux e macOS Intel.
- Integrar a interface Iced, incluindo navegação por teclado e acessibilidade.
- Concluir a geração nativa AOT e os instaladores Rust.
- Integrar formatação web e importação das configurações antigas.
- Completar os testes HTTP de porta ocupada, reabertura e encerramento dos processos.
- Validar os pacotes completos antes de substituir a versão estável e o cask.

Não há data de lançamento da nova IDE definida.

## Para quem já usa a Alumia

Continue com a IDE 0.1.0 para estudar, criar sites e compilar programas. O
Homebrew continua instalando essa versão. A CLI experimental pode ficar em uma
pasta separada, sem substituir `Alumia.app` ou importar as preferências dela.

Os [exemplos e guias da IDE](../exemplos/README.md) descrevem a versão 0.1.0.
O [guia da CLI](previa-rust.md) explica o recorte disponível para testes.

## Onde fica cada material

Este repositório público reúne **todas as releases para download**, documentação
e exemplos. O código-fonte da linguagem e da IDE permanece em um repositório
privado da organização. O [tap do Homebrew](https://github.com/JuanFontes/homebrew-tap)
contém o cask público.

Os links automáticos **Source code** nas releases deste repositório baixam os
guias e exemplos públicos; não incluem o código privado da linguagem ou da IDE.
