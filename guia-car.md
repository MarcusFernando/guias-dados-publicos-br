# Como consultar o CAR de um imóvel rural pelo código

Para consultar um imóvel no Cadastro Ambiental Rural (CAR) você precisa do código do imóvel, no formato `UF-1234567-` seguido de 32 letras e números (por exemplo, `CE-2300101-0CDDDBDDD84842609FB61458AC6F98BA`). Se o código vier com pontos entre os blocos, pode colar assim: o Actor tira os pontos. Com ele em mãos, a consulta pública do SICAR mostra a situação de um imóvel de graça, sem login. Se você precisa checar dezenas ou centenas de códigos, ou puxar todos os imóveis de um município com o perímetro em GeoJSON, existe um caminho por API: o [Actor do CAR na Apify](https://apify.com/progressive_prune/car-actor).

## Que código é esse, e onde ele aparece

O código do CAR tem três partes: a sigla do estado, o código IBGE do município (7 dígitos) e um identificador de 32 caracteres. É o "Número de Registro no CAR", que consta no recibo de inscrição. As páginas de consulta do SICAR mostram o exemplo com pontos a cada quatro caracteres; na busca do mapa, cole sem os pontos. Se você só tem o número de protocolo, o Actor não aceita: ele trabalha com o código do imóvel, com o município ou com um retângulo no mapa.

## Caminho grátis: a consulta pública do SICAR

Para um imóvel só, comece por aqui:

1. Abra a consulta pública do SICAR: `consultapublica.car.gov.br/publico/imoveis/index`.
2. Na busca do mapa, cole o código do CAR ou digite o município.
3. Escolha o imóvel na lista da busca (ou clique no mapa, no município). A janela mostra situação do cadastro, tipo de imóvel, município, área em hectares e data de atualização.
4. Clique em **Demonstrativo**: abre em `car.gov.br` o Demonstrativo da Situação do CAR (situação, condição da análise, áreas declaradas e sobreposições), com verificação reCAPTCHA.

É o lugar certo para olhar um imóvel. O trabalho fica pesado quando a lista cresce, ou quando você precisa do perímetro de muitos imóveis dentro de um mapa.

## Caminho por API: o Actor do CAR

O Actor lê o serviço público de mapas (WFS) do SICAR, em `geoserver.car.gov.br`, no momento em que roda. Não guarda nada entre uma execução e outra. Cada imóvel vira um item JSON.

**Como rodar, em poucos passos:**

1. Abra a [página do Actor](https://apify.com/progressive_prune/car-actor) e clique em **Try for free**. A Apify pede uma conta.
2. Na aba de entrada (Input), cole um JSON como o do exemplo abaixo.
3. Clique em **Start** e espere a execução terminar.
4. Abra o resultado (dataset) e baixe no formato que preferir.

**Entrada de exemplo, um imóvel pelo código** (está no README do Actor):

```json
{"codigoCar": ["CE-2300101-0CDDDBDDD84842609FB61458AC6F98BA"]}
```

Cabem até 500 códigos na mesma lista. Os repetidos são descartados, e a sigla do estado precisa bater com o código do município.

**Trecho da saída** (registro mostrado no README do Actor, encurtado; serve para ver o formato):

```json
{
  "cod_imovel": "CE-2300101-0CDDDBDDD84842609FB61458AC6F98BA",
  "status_imovel": "AT",
  "condicao": "Aguardando análise, após revisão ou atendimento da notificação",
  "area": 5.7065,
  "m_fiscal": 0.1268,
  "tipo_imovel": "IRU",
  "uf": "CE",
  "municipio": "Abaiara",
  "cod_municipio_ibge": 2300101,
  "dat_criacao": "2026-03-05T16:53:42Z",
  "data_atualizacao": "2026-03-07T00:22:16Z",
  "geometria": {"type": "MultiPolygon", "coordinates": ["..."]},
  "consultadoEm": "2026-11-24T21:02:53Z"
}
```

**O que cada campo quer dizer:**

- `cod_imovel`: o código do CAR.
- `status_imovel` e `tipo_imovel`: códigos do SICAR do jeito que o SICAR publica (como `AT` e `IRU`). O Actor não traduz.
- `condicao`: a condição de análise, em texto, como está no SICAR.
- `area`: área como publicada. A camada não informa a unidade; nos exemplos ela bate com hectares, mas isso não está confirmado em documentação.
- `m_fiscal`: módulos fiscais.
- `uf`, `municipio`, `cod_municipio_ibge`: onde o imóvel fica.
- `dat_criacao` e `data_atualizacao`: datas em UTC. Em 12 estados a camada não traz `data_atualizacao`, e aí o campo vem `null`.
- `geometria`: o perímetro em GeoJSON (SIRGAS 2000, longitude/latitude), pronto para QGIS, PostGIS ou geopandas. Só vem se `incluirGeometria` for `true` (o padrão).
- `fonte`, `url` e `consultadoEm`: de onde veio o dado, a requisição exata ao SICAR e a hora da consulta.

## Outros modos de busca

Cada execução aceita um modo só: código, município ou retângulo.

- **Município (código IBGE):** todos os imóveis de uma cidade. Exemplo do README, sem perímetro: `{"municipioIbge": "2300101", "incluirGeometria": false, "maxItems": 5000}`.
- **Retângulo no mapa:** `{"bbox": "-39.06,-7.33,-39.04,-7.31", "uf": "CE"}`. Cada lado pode ter no máximo 1 grau, e o `uf` é obrigatório. Para achar o imóvel de um ponto, use um retângulo bem pequeno em volta dele. Ele pode trazer vizinhos também.

Não há download de estado inteiro nem do país. O padrão é 1.000 imóveis por execução (`maxItems`, de 1 a 50.000).

## Quanto custa

Pela página do Actor hoje: US$ 0,005 por execução válida + US$ 0,003 por imóvel gravado. Um código sai por US$ 0,008; 100 imóveis, US$ 0,305. Entrada inválida não é cobrada. Se o SICAR falhar antes da primeira resposta válida, também não.

## Limites: leia antes de usar o resultado

> - **O CAR é autodeclarado** e pode ainda não ter sido analisado.
> - **O registro não prova propriedade, posse nem regularidade ambiental.**
> - **Não há nome, CPF nem CNPJ.** O Actor não serve para identificar donos e não deve ser usado para isso.
> - O dado é o que a camada do SICAR devolve na hora da consulta. Para a situação de um imóvel, a referência continua sendo o SICAR.
> - Não é produto oficial: é uma ferramenta independente, sem vínculo com o SICAR nem com o governo.

## Fonte e licença

Fonte: SICAR, Sistema Nacional de Cadastro Ambiental Rural, serviço WFS público em `geoserver.car.gov.br` (camadas `sicar:sicar_imoveis_<uf>`), consultado na hora da execução. Não encontramos texto de licença publicado para esse WFS. A informação do CAR é pública pela Lei 12.651/2012, art. 29; pelo Decreto 7.830/2012, art. 3º, V; e pela Instrução Normativa MMA 2/2014, art. 12. Dados abertos brasileiros podem ser usados livremente, com crédito à fonte (Decreto 8.777/2016, art. 2º, III). Cite o SICAR ao reutilizar. Nome, CPF e o vínculo entre dono e imóvel são sigilosos (IN MMA 3/2014). O valor cobrado paga o serviço de consulta, não uma licença dos dados.

Actor: [apify.com/progressive_prune/car-actor](https://apify.com/progressive_prune/car-actor)
