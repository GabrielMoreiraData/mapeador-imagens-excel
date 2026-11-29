# Relatório de ensaio com fotos

Aplicação de página única que insere até 8 fotos em um modelo `.xlsx` de
relatório de ensaio, direto no navegador. O usuário arrasta o modelo e as
fotos, confere a prévia e baixa a planilha pronta. Todo o processamento é
local: nenhum arquivo é enviado para servidor.

- **Versão:** 0.1.0 (protótipo funcional)
- **Interface:** português (Brasil)
- **Navegadores:** Chrome e Edge atualizados

## Demo

A versão publicada fica em
<https://gabrielmoreiradata.github.io/mapeador-imagens-excel/>. O workflow
`.github/workflows/pages.yml` publica o `index.html` e as pastas `vendor/` e
`assets/` a cada push na `main`. Todos os caminhos são relativos e nada é
carregado de fora.

## Como usar

1. Abra o `index.html` com duplo clique ou rode um servidor local (veja
   [Como abrir](#como-abrir)).
2. **Modelo:** arraste o `.xlsx` ou clique para escolher. O arquivo precisa
   conter a aba **"Relatório de ensaio"** com as 8 áreas de foto já mescladas.
   O arquivo original nunca é alterado.
3. **Fotos:** arraste de 1 a 8 imagens JPG, PNG ou WEBP. A primeira posição é
   a **Capa** e as demais são os **Registros 1 a 7**.
   - As setas **←** e **→** trocam a foto com a posição vizinha (a seta ← do
     Registro 1 troca com a Capa).
   - **×** remove a foto; as seguintes sobem de posição e o contador é
     atualizado.
   - Posições sem foto continuam vazias e não geram erro.
4. **Nome do arquivo:** o campo no card **Gerar** já vem com o nome do modelo,
   sem a extensão. O texto pode ser editado; a extensão `.xlsx` é fixa. Nomes
   inválidos no Windows (caracteres proibidos, nomes reservados, ponto ou
   espaço no fim) mostram erro e desabilitam o botão.
5. **Gerar:** com o modelo e pelo menos uma foto, clique em **Gerar
   relatório**. O download começa automaticamente, com barra de progresso e
   mensagem de confirmação.

As fotos são **esticadas para preencher a área** disponível, sem faixas
brancas. Isso pode mudar a proporção da imagem: é uma decisão de projeto, não
um defeito. As abas **Dados** e **Formulário**, as fórmulas, os estilos e as
demais partes do arquivo são preservados.

## Como abrir

Não é necessário instalar nada para usar a aplicação.

1. **Direto no navegador:** dê duplo clique em `index.html`.
2. **Servidor estático local** (requer Node.js 20+):
   ```bash
   npm install
   npm run dev
   ```
   Depois acesse <http://localhost:5173>.

As dependências de desenvolvimento ficam em `node_modules/`, que não é
versionado.

## Privacidade

- A aplicação **não faz requisições de rede**: não há CDN, telemetria,
  analytics ou cookies.
- O modelo e as fotos são lidos e processados na memória do navegador. Nada é
  enviado, salvo em servidor ou persistido entre sessões.
- O repositório contém apenas assets fictícios. Nunca coloque fotos, planilhas
  ou dados reais aqui; `assets/dados-reais/` está no `.gitignore` por
  segurança.

## Como testar

Requisitos: Node.js 20+ e npm.

```bash
npm ci
npm test
```

Os testes usam [Vitest](https://vitest.dev/) e não precisam de navegador:

- `tests/layout.test.js`: funções puras de cálculo (áreas, âncora, conversão
  de medidas, rotação e ordenação).
- `tests/grade.test.js`: medidas reais da grade do Excel e centralização das
  fotos. Os testes que dependem do modelo sanitizado local são ignorados
  automaticamente quando ele não está presente.
- `tests/nome-arquivo.test.js`: nome padrão, extensão fixa e validação de
  nomes do Windows.
- `tests/ordenacao.test.js`: troca e remoção de fotos.
- `tests/rotacao.test.js`: orientação EXIF e rotação manual.
- `tests/preservacao.test.js`: insere de 1 a 8 fotos em uma cópia do modelo
  fictício e confere que valores, fórmulas, estilos, mesclagens, dimensões e
  abas permanecem iguais.

## Tecnologias

- **HTML, CSS e JavaScript puro**, em um único `index.html` (sem framework e
  sem build).
- [ExcelJS 4.4.0](https://github.com/exceljs/exceljs): leitura da grade da
  planilha para calcular posição e tamanho das fotos.
- [JSZip 3.10.2](https://stuk.github.io/jszip/): edição cirúrgica do pacote
  `.xlsx`, preservando as partes originais.
- [Vitest 5.1.0](https://vitest.dev/): testes automatizados.
- [http-server 14.1.1](https://github.com/http-party/http-server): servidor
  estático de desenvolvimento.

As bibliotecas de `vendor/` são versionadas e carregadas localmente, então a
aplicação funciona offline. Versões, licenças e hashes estão em
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Estrutura

```
index.html                     aplicação (HTML, CSS e JavaScript embutidos)
src/layout.js                  funções puras de cálculo usadas pelos testes
tests/                         testes automatizados (Vitest)
assets/fotos-exemplo/          8 fotos fictícias de exemplo
assets/modelo/                 modelo .xlsx fictício de exemplo
vendor/                        ExcelJS e JSZip (versões fixas)
docs/decisoes.md               registro de decisões técnicas
package.json                   scripts, metadados e dependências de dev
package-lock.json              versões travadas das dependências de dev
LICENSE                        licença MIT do projeto
THIRD_PARTY_NOTICES.md         créditos e licenças das bibliotecas
AGENTS.md                      regras para agentes de IA
CHANGELOG.md                   histórico de versões
README.md                      este arquivo
```

O modelo fictício `assets/modelo/modelo-exemplo-ficticio.xlsx` tem a aba
**"Relatório de ensaio"**, as 8 áreas mescladas e uma aba **"Dados"** vazia.
Ele serve para testes e demonstração; **não substitui o modelo real**.

## Roadmap

- [ ] Adicionar captura de tela da interface (veja
      [Captura de tela](#captura-de-tela)).
- [x] Publicar a demo no GitHub Pages.
- [ ] Validar as medidas com o modelo real, fora do repositório.
- [ ] Reordenar fotos por arrastar e soltar, além das setas.
- [ ] Exportar também em PDF.
- [ ] Aceitar HEIC com conversão local.
- [ ] Ampliar os testes de acessibilidade e de teclado.

## Limites conhecidos

- Funciona apenas com a aba **"Relatório de ensaio"** e com as 8 áreas
  previstas; outro layout exige revisar as medidas.
- Limite de 8 fotos por relatório (Capa + Registros 1 a 7).
- A foto é esticada para preencher a área e pode mudar de proporção.
- Não há PDF, recorte manual, HEIC, login, histórico nem armazenamento local.
- O modelo e as fotos precisam ser carregados novamente a cada sessão.
- Se o modelo mudar de fonte ou de largura de coluna, a grade pode variar; o
  cálculo usa as medidas gravadas no próprio `.xlsx`.

## Captura de tela

**TODO:** adicionar uma captura da interface em `docs/captura.png` e exibi-la
aqui. Use apenas o modelo e as fotos fictícias de `assets/`; não inclua dados
reais.

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).

## Créditos

- **ExcelJS 4.4.0** — MIT — <https://github.com/exceljs/exceljs>
- **JSZip 3.10.2** — MIT — <https://stuk.github.io/jszip/>

Detalhes, versões e SHA-256 em [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
