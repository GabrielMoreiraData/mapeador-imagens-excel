# Changelog

Todas as mudanças notáveis deste projeto são documentadas aqui. O formato segue
o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o projeto adere
ao [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [0.1.0] - 2026-11-29

Primeira versão funcional do gerador de relatório de ensaio com fotos.

### Adicionado

- Leitura e validação do modelo `.xlsx`, exigindo a aba **"Relatório de
  ensaio"**.
- Carregamento de 1 a 8 fotos JPG, PNG ou WEBP, com contadores e mensagens de
  validação.
- Posições **Capa** e **Registros 1 a 7**, com reordenação pelas setas e
  remoção individual.
- Correção da orientação EXIF e rotação manual, com fallback para imagens sem
  metadados.
- Inserção das fotos nas 8 áreas do modelo, com âncora e medidas reais da
  grade da planilha.
- Geração e download do `.xlsx` com barra de progresso e confirmação visual.
- Nome do arquivo de saída baseado no nome do modelo, editável no card
  **Gerar**, com extensão `.xlsx` fixa e validação de nomes do Windows.
- Interface em página única, sem instalação e sem build, com funcionamento
  offline.
- Testes automatizados com Vitest para layout, grade, nome do arquivo,
  ordenação, rotação e preservação do modelo.
- CI que roda `npm ci` e `npm test` a cada push.
- Publicação da demo no GitHub Pages por GitHub Actions, com caminhos
  relativos e sem cargas externas.

### Alterado

- As fotos passam a preencher a área disponível, esticando quando necessário.
  A mudança de proporção é uma decisão de projeto.
- Projeto renomeado para `relatorio-ensaio-fotos`.
- Metadados do `package.json` completados (licença, repositório, engines e
  homepage).
- README reescrito para refletir o estado real do projeto.

### Corrigido

- Centralização das fotos dentro das áreas do modelo.
- Preservação das partes não padrão de modelos exportados do Google Sheets
  durante a geração do arquivo.

### Documentação

- Licença MIT e créditos das bibliotecas ExcelJS e JSZip.
- Regras de commits, privacidade e proibições para agentes em `AGENTS.md`.
- Registro cronológico de decisões técnicas em `docs/decisoes.md`.
