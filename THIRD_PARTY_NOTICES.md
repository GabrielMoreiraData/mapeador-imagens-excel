# Créditos de terceiros

Este projeto usa duas bibliotecas JavaScript embutidas em `vendor/` para
funcionar offline. Ambas são distribuídas sob a licença MIT; os créditos e as
versões usadas estão abaixo.

## ExcelJS

- **Versão:** 4.4.0
- **Arquivo:** `vendor/exceljs.min.js`
- **Licença:** MIT
- **Projeto:** <https://github.com/exceljs/exceljs>
- **SHA-256:** `7E49DA68588E250DBB8BBA190D2CAA8AB3787CC0284BDA1D8B2F805C4DF742C9`
- **Uso no projeto:** leitura da grade da aba "Relatório de ensaio" para
  calcular a posição e o tamanho das fotos. A gravação do `.xlsx` é feita por
  manipulação direta do ZIP, sem reescrever o pacote com o ExcelJS.

## JSZip

- **Versão:** 3.10.2
- **Arquivo:** `vendor/jszip.min.js`
- **Licença:** MIT (o projeto também oferece GPLv3; aqui é usada a MIT)
- **Projeto:** <https://stuk.github.io/jszip/>
- **Copyright:** (c) 2009-2016 Stuart Knightley
- **SHA-256:** `7F839B2D4688B845C105EBF5D2F9803075F91EA0FE72BDAAC176C3A04DD3D2C1`
- **Uso no projeto:** cópia e edição cirúrgica do pacote `.xlsx`, preservando
  as partes originais e inserindo apenas as fotos e o drawing novo.

## Texto da licença MIT

As bibliotecas acima são usadas sob os termos abaixo, com os direitos autorais
de cada projeto preservados:

```
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
