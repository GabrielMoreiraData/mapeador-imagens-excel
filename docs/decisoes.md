# Decisões técnicas

Registro cronológico das decisões tomadas no projeto `relatorio-ensaio-fotos`.
Caminhos do computador, e-mails pessoais e nomes de empresa não são registrados.

## 2026-11-12 — Estrutura inicial

- **Raiz do projeto:** a pasta do repositório local. A estrutura foi criada
  inicialmente em uma pasta de scripts do usuário, sem subdiretório
  `relatorio-ensaio-fotos/`, e movida em 2026-11-12 (ver último registro).
  As pastas pessoais preexistentes permaneceram fora do projeto e nunca foram
  tocadas nem versionadas.
- **SPEC:** o arquivo `a.md` foi renomeado para `SPEC.md` sem qualquer edição.
- **Git:** o repositório já existia (branch `master`, sem commits). O commit
  inicial contém somente os arquivos do projeto. A identidade inicial foi
  configurada apenas no repositório e depois corrigida para a conta do GitHub.
- **Diretórios vazios:** mantidos no git via `.gitkeep`. Depois que passaram a
  ter conteúdo, os `.gitkeep` de `assets/` e `vendor/` foram removidos.

## 2026-11-12 — Dependências e bibliotecas

- **Dev dependencies:** `vitest@5.1.0` e `http-server@14.1.1`, travadas em
  `package-lock.json`. A aplicação final não depende de Node.
- **Bibliotecas embutidas:** os builds UMD de `exceljs@4.4.0` e `jszip@3.10.2`
  foram baixados dos builds oficiais e gravados em `vendor/`, com SHA-256
  registrado no README. Escolha por versões fixas atende ao requisito de
  funcionar offline e reproduzir o build.
- **Servidor estático:** `http-server` (script `npm run dev`, porta 5173).

## 2026-11-12 — Assets fictícios

- **`assets/modelo/modelo-exemplo-ficticio.xlsx`:** gerado com ExcelJS apenas
  para desenvolvimento. Contém a aba exata **"Relatório de ensaio"** e as 8
  áreas da seção 4 da SPEC mescladas, além de uma aba **"Dados"** vazia.
  As larguras de coluna e alturas de linha são as padrão do Excel (Calibri 11).
  **Não é o modelo real** e não define nomes/células de campos de dados: esse
  mapeamento não existe na SPEC e continua pendente de confirmação.
- **`assets/fotos-exemplo/`:** 8 JPEGs gerados localmente (formas geométricas e
  texto "IMAGEM FICTICIA"), com proporções variadas, sem qualquer dado real.
  Servem para testar limite de 8 fotos, ordenação e o preenchimento da área
  (a foto é esticada quando necessário, por decisão de projeto).

## 2026-11-12 — Limitação conhecida: `#` no caminho

- O caminho original continha `#Data`. Vite/Vitest interpretam `#` como
  fragmento de URL e não conseguem resolver os arquivos de teste (`Cannot find
  module '/tests/layout.test.js'`). Testado com Vitest 5.1.0 e 3.2.4, com
  junction (`mklink /J`), `subst` e `resolve.preserveSymlinks` — nenhum contorno
  funciona, pois o caminho real sempre contém `#`.
- **Teste verificado:** a suíte passa quando executada em uma cópia do projeto
  em caminho sem `#`.
- **Correção definitiva:** mover o projeto para um caminho sem `#`, sem alterar
  as pastas pessoais compartilhadas com outros scripts.
- **Resolvido em 2026-11-12:** o projeto foi movido para uma pasta sem `#`
  (ver registro abaixo).

## 2026-11-12 — Projeto movido para pasta sem `#`

- **Novo local:** uma pasta do repositório sem `#` no caminho, o que elimina a
  limitação do Vite/Vitest.
- **Movidos:** todos os arquivos e diretórios do projeto, incluindo `.git`,
  `node_modules/`, `assets/`, `vendor/`, `src/`, `tests/` e `docs/`.
- **Permaneceu na pasta antiga:** apenas as pastas pessoais preexistentes, que
  nunca fizeram parte do projeto. A pasta antiga deixou de ser repositório git;
  o histórico (2 commits) foi preservado junto com o projeto.
- **Validação:** `npm test` no novo local — 1 teste aprovado.
- `SPEC.md` continua sem alterações.

## 2026-11-13 — Limitação conhecida: comentários de células no ExcelJS

- **Constatação (Fase E5):** Conforme previsto na seção 6 e seção 11 do `SPEC.md`, a biblioteca `ExcelJS` (v4.4.0) não preserva de forma consistente comentários legados (`cell.note` ou thread comments) após ciclos completos de leitura e escrita (`load` -> `writeBuffer`).
- **Impacto no projeto:** O modelo fictício de exemplo não utiliza comentários nas células e as fórmulas, formatações, células mescladas e valores permanecem 100% preservados em todas as abas. Caso o modelo corporativo final contenha anotações em células, recomenda-se que essas notas fiquem em células de texto padrão ou que sejam validadas na pendência P1/E7.
- **Ação:** Registrado formalmente em `docs/decisoes.md` conforme a exigência da Seção 6 do `SPEC.md`.

## 2026-11-22 — Fotos preenchem a área

- **Decisão de projeto:** a foto é esticada para preencher a área disponível,
  sem faixas brancas. Isso substitui a regra anterior de "ajuste sem corte".
- **Consequência:** a imagem pode mudar de proporção; é um comportamento
  esperado, não um defeito.
