<p align="right"><a href="README.md">中文</a> | <a href="README.en.md">English</a> | <a href="README.ja.md">日本語</a> | <a href="README.es.md">Español</a> | <a href="README.fr.md">Français</a> | <a href="README.de.md">Deutsch</a> | <a href="README.ru.md">Русский</a> | <a href="README.pt.md">Português</a></p>

# Gerenciamento de Skills do DSH

Um plugin da barra lateral do DSH para gerenciar Skills locais. A interface usa os tokens de tema do DSH, não incorpora um iframe e mantém a entrada `Gerenciamento de Skills`.

O diretório global `~/.agents/skills` não entra no catálogo de Skills do modelo. Apenas os Skills sincronizados explicitamente são adicionados ao DSH.

## Recursos

- Pesquisar, criar, editar, ativar, desativar e excluir Skills de usuário e de projeto.
- Ocultar o diretório Agent global do catálogo do modelo e sincronizar apenas os Skills escolhidos.
- Sincronização por link simbólico ou cópia, exibição do modo, prévia e backup antes de substituir.
- Seleção múltipla com caixas de seleção e exclusão em lote.
- Importar pacotes de Skill `.zip` arrastando e soltando ou escolhendo um arquivo.
- Atualização automática para instalações npm e notas do GitHub Releases.

## Instalação

```bash
dsh plugin --profile desktop add dsh-capability-switch
```

Para instalar a partir do código, clone o repositório, execute `npm install --ignore-scripts` e selecione o diretório em DSH em **Plugins → Adicionar plugin**. A versão atual é verificada no DSH `0.4.0-alpha.1`.

## Idiomas

A interface segue **Configurações do DSH → Geral → Idioma** e oferece os oito idiomas `zh`, `en`, `ja`, `es`, `fr`, `de`, `ru` e `pt`. Ao trocar o idioma, a interface é atualizada automaticamente.

A lista de Skills não é traduzida. Nomes, descrições e conteúdo do SKILL.md permanecem no idioma original.

## Dados e permissões

Acessa arquivos locais em `~/.dsh/skills`, `~/.agents/skills` e `~/.dsh/capability-switch`. O acesso à rede é limitado ao registro npm (atualização automática) e à API do GitHub Releases (notas de versão). Não envia Skills nem credenciais.

## Documentação

A documentação completa está disponível em [English](README.en.md) ou [中文](README.md).

## Licença

[MIT](LICENSE)
