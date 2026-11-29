# Regras para agentes de IA

## Antes de alterar

- Ler o `README.md` e o `docs/decisoes.md`.
- Conferir o estado do repositório com `git status` e `git log`.
- Editar apenas os arquivos necessários para a tarefa.

## Dados e privacidade

- Nunca usar dados reais: apenas assets fictícios.
- Nunca colocar nome de empresa, caminho do computador, e-mail pessoal ou
  qualquer dado real em código, documentação, commits ou assets.
- Não adicionar bibliotecas além de ExcelJS e JSZip (em `vendor/`).

## Commits

- Um commit por problema, com `npm test` passando antes de cada commit.
- Usar Conventional Commits em português, com até 72 caracteres no assunto.
  Tipos usados no projeto: `feat`, `fix`, `docs`, `test`, `chore`, `ci`.
  Exemplos:
  - `feat: adiciona reordenação por arrastar e soltar`
  - `fix: corrige validação do nome no Windows`
  - `docs: atualiza o guia de uso`
- Proibido: `git push`, reescrever histórico, `git add .` e `git add -f`.
- Não editar o `SPEC.md`.

## Dúvidas

- Em caso de dúvida sobre medidas, células, nomes de campos ou escopo, parar e
  perguntar.
