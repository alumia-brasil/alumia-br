# Evolução da Alumia: Rust + Iced

A **versão disponível para instalar continua sendo a 0.1.0**, com interface
Electron e linguagem implementada em C. Ela inclui executor e compilador offline.

Estamos preparando uma nova implementação em Rust, com Iced para a interface
desktop. O objetivo continua sendo aprender programação em português, com
programas `.br`, projetos web e ferramentas incluídas no aplicativo.

## O que está em desenvolvimento

O núcleo experimental já reúne análise da linguagem, interpretação, CLI,
serviços de documentos e projetos, formatação BR e preferências. A validação
dos backends nativos está concentrada no macOS Apple Silicon.

Ainda faltam a interface Iced integrada, acessibilidade, geração de executáveis
nativos, importação das configurações antigas e validação nos outros sistemas.
Não há instalador Rust disponível nem data de lançamento definida.

## O que muda para quem usa a IDE hoje

- Continue usando os [downloads da versão 0.1.0](https://github.com/alumia-brasil/alumia-br/releases/tag/v0.1.0).
- O cask `alumia` do Homebrew continua instalando essa versão. Não existe um
  segundo comando para instalar a migração.
- Os [exemplos e guias](../README.md) descrevem a versão distribuída.
- Prévias internas de desenvolvimento não substituem uma versão pronta para uso.

## Onde fica cada material

Este repositório público reúne downloads, documentação e exemplos. O código da
linguagem e da IDE permanece em um repositório privado da organização. O
[tap do Homebrew](https://github.com/JuanFontes/homebrew-tap) contém o cask público.

A troca dos downloads ocorrerá depois da validação dos pacotes em cada plataforma.
Até lá, não é necessário reinstalar a Alumia por causa da migração.
