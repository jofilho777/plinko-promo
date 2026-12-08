# Tipografia

## O que foi identificado (OBSERVADO)

As peças usam uma **sans-serif geométrica** de olho grande, terminais retos e "a" de dois andares, nos pesos Regular, Medium, Bold e ExtraBold. O desenho é compatível com **Montserrat**, com sinais de Gilroy em alguns títulos. A fonte exata só pode ser confirmada nos PSDs originais (ver Pendências no README).

O **logotipo é desenho próprio**: não se recompõe com fonte. "Pró" e "Alfa" vêm em bold geométrico e o "l" é um lápis.

## Famílias

| Papel | Família | Origem |
| --- | --- | --- |
| Títulos, chamadas, números, rótulos | **Montserrat** (Medium 500, Bold 700, ExtraBold 800) | OBSERVADO; adotada até a confirmação da fonte original |
| Texto corrido, legendas, materiais longos | **Nunito Sans** (Regular 400, SemiBold 600) | PROPOSTA: humanista e acolhedora, conversa com a geometria da Montserrat e rende bem em textos longos e impressos |

As duas são gratuitas (Google Fonts) e funcionam em Canva, Photoshop, Google Slides e Docs.

## Hierarquia (medidas para 1080 px de largura)

| Estilo | Família / peso | Tamanho / entrelinha | Uso |
| --- | --- | --- | --- |
| `display-xl` | Montserrat 800 | 96 / 96 | Uma palavra-chave ("Chamada Pública") ou um número grande |
| `titulo-1` | Montserrat 700 | 72 / 80 | Título principal do card |
| `titulo-2` | Montserrat 700 | 52 / 60 | Títulos de carrossel e de slide |
| `chamada-faixa` | Montserrat 500 | 44 / 64 | Texto dentro de faixas de título |
| `rotulo-caixa-alta` | Montserrat 800, espaçamento +4% | 28 / 36 | Etiquetas ("86 MUNICÍPIOS"), datas, "LIVE 1" |
| `subtitulo` | Nunito Sans 600 | 36 / 46 | Linha de apoio sob o título |
| `corpo` | Nunito Sans 400 | 30 / 42 | Parágrafos curtos |
| `legenda` | Nunito Sans 400 | 24 / 32 | Créditos, fontes de dados e notas. Mínimo absoluto no feed: 24 px. |

Para 1920 px de largura (16:9), multiplicar os tamanhos por cerca de 1,1. Em impressos, partir de 10–11 pt para o corpo.

## Estilo de títulos e chamadas (OBSERVADO)

- **Faixas de título:** cada linha numa faixa retangular reta, alternando **laranja-sol** e **marinho**, com as larguras seguindo o texto, alinhadas à esquerda e em escada. É a chamada mais reconhecível da marca.
- **Caixa-alta azul** para títulos oficiais longos (nome do programa), em ExtraBold.
- **Caixa-baixa** (só a primeira letra maiúscula) para mensagens próximas e acolhedoras.
- **Destaque em cor** de uma palavra ou parte do título, como "Mediação:" em verde seguido do nome em grafite.

## Regras

- No máximo **dois pesos por bloco** e **três tamanhos por peça**.
- Títulos com até cerca de 8 palavras por linha de faixa e no máximo 4 faixas.
- Alinhamento preferencial **à esquerda**. Centralizado só em peças de 1 ou 2 linhas (datas comemorativas, capas).
- Não usar texto vazado, contorno, sombra ou efeito 3D em letra.
- Não usar itálico decorativo. Itálico só para títulos de obras.
- Acentuação e cedilha conferidas sempre: é o idioma da alfabetização.
