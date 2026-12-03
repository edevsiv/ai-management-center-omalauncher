# Contributor and agent notes

## English

- This repository contains an Omalauncher OWL face. Keep the interface and user-facing copy in Brazilian Portuguese unless the project owner asks otherwise.
- Read the Omalauncher widget-language documentation before changing OWL syntax; do not assume it is JavaScript or QML.
- Keep package requirements in the face's `requires { pacman: [...] }` declaration in sync with commands it invokes.
- Validate changes with `owl-check ai-management-center.owl` when Omalauncher is available. Check its preview image for layout issues.
- Never commit credentials, tokens, personal database contents, or private session data. Screenshots are illustrative; replace them only with sanitized captures.

## Português (Brasil)

- Este repositório contém uma face OWL do Omalauncher. Mantenha a interface e os textos voltados ao usuário em português brasileiro, salvo orientação diferente do responsável pelo projeto.
- Consulte a documentação da linguagem de widgets do Omalauncher antes de alterar a sintaxe OWL; não presuma que seja JavaScript ou QML.
- Mantenha os pacotes em `requires { pacman: [...] }` sincronizados com os comandos executados pelo arquivo.
- Valide alterações com `owl-check ai-management-center.owl` quando o Omalauncher estiver disponível e confira a imagem de prévia.
- Nunca publique credenciais, tokens, bancos de dados pessoais ou dados privados de sessões. As capturas são ilustrativas; só as substitua por imagens sanitizadas.
