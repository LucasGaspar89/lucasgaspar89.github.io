# Portfólio Lucas Gaspar

Site estático: `index.html` e a pasta `fotos/`. Não precisa de instalação nem de build.

## Colocar no ar com GitHub Pages
1. Crie um repositório e suba `index.html`, `fotos/` e este arquivo.
2. Em Settings, Pages, escolha a branch `main` e a pasta raiz.

## Trocar imagens
Substitua os arquivos em `fotos/` mantendo o nome:
- `vuse-capa.jpg`: capa, proporção 4:5, ideal 1080 x 1350 px
- a primeira peça da parede é larga e usa `fe-1.jpg`
- `vuse-1.jpg`, `vuse-2.jpg`: galeria do pop-up, ideal 1920 px de largura

Para mudar a quantidade de imagens de um case, ajuste o número dele em `QTD`, no fim do `index.html`.

## Vídeo na capa
Salve um loop curto em `fotos/fe.mp4` e troque `CAPA_VIDEO={}` por `CAPA_VIDEO={fe:"fotos/fe.mp4"}`.

## Vídeo próprio no pop-up
Salve em `fotos/` com um `-poster.jpg` e inclua na lista `VIDEO`, como já está em Mizuno.

## Efeitos
Fundo, lista e transições ficam no fim do `index.html`, sem bibliotecas. As cores do fundo por case estão em `TOM`; empresas e seus cases, em `LUGARES`.

## Prêmios
O selo de premiado vem da lista `PREMIO`, no fim do `index.html`.

## Textos
Os textos dos cases ficam na lista `C`, no fim do `index.html`.
