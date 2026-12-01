# Consulta de cursos e faculdades do e-MEC em lote: como tirar a lista e o que ela não prova

Para saber a situação de hoje de uma faculdade ou de um curso, o lugar é o site do e-MEC (`emec.mec.gov.br`), na Consulta Avançada. Se você precisa de uma planilha com milhares de cursos e instituições para cruzar, filtrar ou analisar, existe um caminho em lote: o [Actor do e-MEC na Apify](https://apify.com/progressive_prune/emec-actor). Ele entrega uma base anual, com data marcada, e não a situação de hoje.

## Caminho grátis: o site do e-MEC

Para um curso ou uma instituição, use o e-MEC:

1. Abra `emec.mec.gov.br` e clique em **Consulta Avançada**.
2. Escolha se a busca é por instituição ou por curso de graduação.
3. Digite o nome, a sigla ou o código e pesquise. Para curso, dá para filtrar por UF e município.
4. Abra o cadastro e confira a situação do curso (autorizado, reconhecido ou renovado), a data do reconhecimento, a nota do curso, as vagas autorizadas, o formato de oferta e o endereço de oferta.

É aí que mora a situação atual. Nenhuma base baixada substitui essa consulta.

## Dá para saber em lote se um curso é reconhecido pelo MEC?

Com este Actor, não. Ele mostra se o curso estava no arquivo de cadastro do MEC de 29/12/2022 e com qual situação (Em atividade, Em extinção ou Extinto). Os atos de reconhecimento não estão nesses dados. Também não prova que um diploma é válido. Use como primeira triagem e confirme cada caso no e-MEC.

## O que tem na base

O Actor lê um arquivo montado a partir de três fontes públicas, embutido nele. Ele não consulta o site do e-MEC quando roda.

| Parte | Data de referência |
|---|---|
| Cursos de graduação | cadastro e-MEC de 29/12/2022 |
| Bloco do Censo (vagas, inscritos, ingressantes, matrículas, concluintes) | Censo da Educação Superior INEP 2024 |
| Instituições (IES) | lista do e-MEC baixada em 17/11/2026 |

Pelo README, são 4.819 instituições (1.628 extintas) e 86.239 registros de curso (55.972 em atividade). Um curso criado, alterado ou fechado depois de 29/12/2022 não aparece aqui como está hoje.

## Como rodar

1. Abra a [página do Actor](https://apify.com/progressive_prune/emec-actor) e clique em **Try for free**. A Apify pede uma conta.
2. Na aba de entrada (Input), cole um dos JSONs abaixo.
3. Clique em **Start** e espere terminar.
4. Abra o resultado (dataset) e baixe no formato que preferir.

## Listar cursos por estado e modalidade

Cursos a distância em atividade na Bahia (exemplo do README):

```json
{"tipo": "curso", "uf": "BA", "modalidade": "Educação a Distância", "situacao": "Em atividade", "maxItems": 1000}
```

Atenção ao valor de `modalidade`: tem de ser exatamente `Educação a Distância` ou `Educação Presencial` (acento e maiúsculas tanto faz). **"EAD" não casa** e não traz nada.

Outros filtros: `nome` (parte do nome do curso ou da instituição, sem ligar para acento; sigla não é buscada), `codigoIes`, `codigoCurso`, `situacao` e `comCenso` (só cursos com dados do Censo 2024).

## Cruzar uma lista de códigos

Cada execução aceita um valor por filtro. Não existe campo para colar uma lista de códigos. Há dois jeitos:

- puxe os cursos dos estados que interessam (`tipo: "curso"` e `uf`) e cruze os códigos na sua planilha;
- ou rode uma vez por código: `{"tipo": "curso", "codigoCurso": 1}`.

Se um código não aparece, o curso pode ter sido criado depois de 29/12/2022, ou pode existir só no arquivo do Censo (esses ficaram de fora da base).

## Dois detalhes da entrada que pegam muita gente

- **`maxItems` padrão é 100.** Vale também quando o campo falta ou vem `null`. Para a base inteira, mande um número maior que ela, como `100000`.
- **As instituições vêm antes dos cursos.** Com `tipo: "ambos"` (o padrão), as IES que casam com o filtro ocupam o `maxItems` primeiro. Entrada vazia devolve as 100 primeiras instituições. Se você quer cursos, mande `"tipo": "curso"`.

Qualquer chave desconhecida invalida a entrada, e a execução termina sem cobrança.

## O que vem em cada curso

Cada item tem instituição, nome do curso, grau (bacharelado, licenciatura, tecnológico...), área OCDE, modalidade, `situacaoCurso` (situação no arquivo de 2022), vagas autorizadas, carga horária e todos os municípios de oferta. Quando há par no Censo 2024, vem o bloco `censo2024` com vagas, inscritos, ingressantes, matrículas, concluintes e se o curso é gratuito. Cada registro traz `fonte`, `licenca`, `urlFonte` e `dataArquivoFonte`, então a data da base anda junto com o dado. O formato completo está no README do Actor.

## Quanto custa

Pela página do Actor hoje: US$ 0,005 por execução + US$ 0,002 por curso + US$ 0,003 por instituição. Mil cursos saem por US$ 2,005. Entrada inválida não é cobrada.

## Se for publicar algo feito com os cursos

Os registros de curso são uma base derivada sob a ODbL 1.0. Se você compartilhar publicamente uma base feita com eles, compartilhe sob a ODbL. Se publicar algo feito a partir deles (um gráfico, um relatório, um app), inclua um aviso como: *Contains information from MEC e-MEC Cursos de Graduação do Brasil, made available under the Open Database License (ODbL).*

Não é produto oficial: é uma ferramenta independente, sem vínculo com o MEC nem com o INEP.

## Fonte e licença

- **Cursos:** MEC, Sistema e-MEC, Cursos de Graduação do Brasil (cadastro de 29/12/2022), baixado de `dadosabertos.mec.gov.br`. O catálogo dados.gov.br lista esse conjunto sob a ODbL 1.0; os registros de curso do Actor são uma base derivada, sob a ODbL 1.0.
- **Bloco `censo2024`:** INEP, microdados do Censo da Educação Superior 2024, baixados de `download.inep.gov.br`; CC BY no catálogo dados.gov.br.
- **Instituições:** lista de IES do e-MEC pela API OData Olinda (`olinda.mec.gov.br`), baixada em 17/11/2026; CC BY no catálogo dados.gov.br.

Dados abertos brasileiros podem ser usados livremente, com crédito à fonte (Decreto 8.777/2016, art. 2º, III). Pode reutilizar e redistribuir, inclusive comercialmente, mantendo o crédito. O valor cobrado paga o serviço de processamento, não uma licença dos dados.

Actor: [apify.com/progressive_prune/emec-actor](https://apify.com/progressive_prune/emec-actor)
