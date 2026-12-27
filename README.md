# LibrasCut

Editor de vídeo para intérpretes de Libras. Encontra as repetições da gravação, recebe as legendas em blocos e mescla os melhores cortes em um vídeo final.

## Como usar

1. **Anexar vídeo:** escolha a gravação ou teste com o exemplo.
2. **Cortar repetições:** o programa corta pelas pausas ou por um sinal característico e numera as tentativas (1.0, 1.1, 2.0).
3. **Blocos de legenda:** escreva os blocos ou cole o roteiro inteiro.
4. **Escolher cortes:** marque o que fica e insira os blocos em cada corte.
5. **Mesclar:** gere e baixe o vídeo com a legenda embutida.

O vídeo é processado no navegador e não é enviado para nenhum servidor.

## Requisitos

- Chrome ou Edge atualizado, de preferência no computador.
- Internet para carregar a biblioteca de vídeo e a fonte.
- Vídeo em MP4 (H.264), MOV ou WebM. HEVC, comum em iPhone, pode não abrir.

## Publicar no GitHub Pages

Em **Settings > Pages**, escolha **Deploy from a branch**, a branch **main** e a pasta **/ (root)**.

## Tecnologia

Um único arquivo, `index.html`, sem etapa de build. A leitura e a gravação de vídeo usam [Mediabunny](https://mediabunny.dev) (MPL-2.0), carregada pelo jsDelivr.
