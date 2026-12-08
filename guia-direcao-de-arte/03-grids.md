# Grids, margens e espaçamentos

Unidade-base de **8 px**: todo espaçamento é múltiplo de 8 (PROPOSTA, coerente com as medidas observadas).

## Feed 1080 × 1440 (3:4), formato padrão

![Grid feed](diagramas/grid-feed-1080x1440.svg)

- Margem externa de **80 px**, com 6 colunas e calha de 24 px.
- Zonas, de cima para baixo: marca (cerca de 160 px), mensagem principal, imagem, dado ou chamada e rodapé opcional (link, data ou @proalfarn, cerca de 80 px). **Por ora, sem barra de parceiros** (decisão da equipe, 08/12/2026).
- As formas geométricas **podem sangrar** além da margem. Texto, logos e rostos **nunca**.

## Stories e reels 1080 × 1920 (9:16)

![Grid stories](diagramas/grid-stories-1080x1920.svg)

- Margem lateral de 80 px.
- **Área segura:** 250 px livres no topo e 340 px na base, sem texto ou logo.
- O rodapé opcional (link, data ou @proalfarn) fica logo acima da área segura inferior.

## 16:9, 1920 × 1080 (thumbs, capas de vídeo, slides, telões)

![Grid 16:9](diagramas/grid-16x9-1920x1080.svg)

- Margem de 96 px, 12 colunas e calha de 24 px.
- Padrão observado na Live 1: **placa do logo** no canto superior esquerdo, **formas** numa faixa vertical à esquerda, conteúdo nas colunas 4 a 12 e assinaturas em duas linhas no rodapé. Por ora, o rodapé fica livre ou com link e data.

## Espaçamentos

| Token | Valor | Uso |
| --- | --- | --- |
| `espaco-16` | 16 px | Respiro interno de etiquetas; distância entre faixas de título (0 a 8 px quando empilhadas) |
| `espaco-24` | 24 px | Título e subtítulo; calha |
| `espaco-40` | 40 px | Entre blocos |
| `margem-feed` | 80 px | Feed e stories |
| `margem-16x9` | 96 px | Formatos horizontais |

## Alinhamento

- Um **eixo dominante** por peça, de preferência a margem esquerda.
- O logo alinha pela altura da caixa do símbolo com a primeira linha de conteúdo ou com a margem.
- Rodapé (quando houver) alinhado à margem esquerda, em Outfit 400, sem placa.
