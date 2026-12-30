# Colheita Feliz Offline

Reconstrução experimental, não oficial, de um jogo de fazenda inspirado na Colheita Feliz da época do Orkut.

## Jogar no navegador

Após ativar o **GitHub Pages**, o jogo ficará disponível em:

https://walarconborges.github.io/colheita-feliz-offline/

Para ativar: **Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save**.

## Como jogar offline

Para jogar sem internet, baixe **o repositório completo** em **Code → Download ZIP**, extraia o ZIP e abra `index.html` no Chrome ou Edge. **Não baixe apenas `index.html`:** ele depende das imagens nas pastas `assets/`.

## Organização dos gráficos

Os gráficos estão em arquivos separados, mantendo os caminhos utilizados pelo jogo:

- `assets/original/` — terrenos, ferramentas e recursos originais (32 arquivos).
- `assets/crops/` — plantações (67 arquivos).
- `assets/animals/` — animais (10 arquivos).
- `assets/decor/` — decorações (15 arquivos).

Para incluir ou substituir gráficos, use os caminhos correspondentes no código. As imagens deixaram de ser incorporadas em Base64 ao HTML.

## Salvamento

O jogo salva o progresso no armazenamento local do navegador. Cada navegador ou dispositivo guarda seu próprio progresso. Para mover de um aparelho para outro, use as opções **Exportar progresso** e **Importar progresso** do jogo, guardando o arquivo JSON em local seguro.

## Projeto

Versão inicial publicada: **0.3**. Os gráficos agora ficam em arquivos separados para facilitar melhorias no cenário isométrico, ícones e animações.

**Nota sobre recursos gráficos:** esta edição experimental utiliza materiais recuperados de arquivos de jogos antigos para avaliação e reconstrução. A presença desses arquivos neste repositório não significa que estejam liberados para redistribuição comercial.

## Animais e produção (versão 0.4)

Abra **Animais** para comprar galinhas, patos, ovelhas e porcos. Os animais começam a produzir após a compra; os tempos respeitam a velocidade selecionada em **Opções**. Quando a produção estiver pronta, use **Coletar** na janela dos animais ou clique diretamente no animal dentro do cercado. Os produtos vão para o estoque do criatório e também aparecem no **Celeiro**, onde podem ser vendidos. Vaca, coelho e galo permanecem decorativos nesta versão.

## Gráficos dos animais (versão 0.5)

Foram integrados dez sprites de animais extraídos dos SWF do QFarm. Os arquivos otimizados em WebP ficam em `assets/animals/qfarm/` e são carregados no cenário e na janela de animais. As imagens PNG anteriores foram preservadas para permitir comparação e reversão.

A correspondência de cada sprite com o SWF original está documentada em `assets/animals/qfarm/README.md`. Nesta etapa usamos imagens estáticas completas; a reprodução das animações originais, preservando as sequências de quadros, continua pendente. Os sistemas de plantio, produção, coleta e salvamento não foram alterados.

## Fundo do cenário (versão 0.6)

O cenário utiliza uma única paisagem de amanhecer em `assets/backgrounds/amanhecer.webp`, redimensionada para a área do jogo (1140 × 720). O fundo é renderizado antes da casa, dos animais e dos canteiros, sem alterar plantio, coleta ou salvamento. A futura alternância entre manhã, tarde e noite por tempo **do jogo** ainda não foi implementada.

## Casa da fazenda (versão 0.7)

A casa da sede foi redesenhada com paredes claras, telhado de cerâmica e varanda, com iluminação de amanhecer coerente com o fundo. O recurso independente (com transparência) está em `assets/decor/casa_sede_fazenda.webp`.

A cena usa **grade lógica de 8 colunas × 6 linhas**, numeradas da esquerda para a direita e de cima para baixo. A casa está contida nas células **4-2, 4-3, 5-2 e 5-3**. A referência antiga da casa foi retirada da renderização, mas seu PNG original permanece no repositório para reversão. Os sistemas de produção, terreno e salvamento não foram alterados.

## Fachada da sede (versão 0.8)

A fachada da casa foi redesenhada com telhado de cerâmica e beiral ampliado, duas janelas arqueadas com venezianas e porta de madeira sob arco. O carro e os anexos laterais foram retirados. O novo recurso com transparência está em `assets/decor/casa_sede_beiral_ampliado.webp`, separado do fundo de amanhecer.

A casa permanece centrada nas colunas 4–5 e linhas 2–3 da grade lógica de 8×6, com sua base alinhada ao solo. O sprite anterior continua no histórico para eventual reversão. As regras de plantio, criação, coleta e salvamento não foram alteradas.

## Ajuste de perspectiva da casa (versão 0.9)

A casa foi reduzida a **50% da largura e altura que tinha na versão 0.8**, mantendo a proporção original. Está agora **centralizada horizontalmente** diante do sol, mais próxima do horizonte, dentro da região central da grade 8×6 (colunas 4–5, linhas 2–3). O fundo e as mecânicas do jogo não foram alterados.

## Canteiros em perspectiva (versão 1.0)

O terreno cultivável foi reprojetado em um quadrilátero inclinado, mais estreito ao fundo e mais largo no primeiro plano, conforme a referência visual. Foram preservadas as 30 células (6 × 5), o plantio, a irrigação, as pragas, a colheita e a expansão. As texturas existentes são mapeadas por triângulos para acompanhar o novo ângulo, e as áreas de clique usam exatamente os mesmos polígonos projetados. As plantas permanecem verticais, com escala conforme a profundidade. O fundo, a casa e o cercado não foram modificados.

## Perspectiva de ponto de fuga (versão 1.1)

Correção da geometria anterior: as duas laterais longitudinais dos 30 canteiros agora convergem para um único ponto de fuga alinhado ao centro da casa (x=570, y=260 na área de 1140×720). A borda distante ficou estreita e a próxima, larga; as faixas transversais ficaram quase horizontais, com tamanhos crescentes em direção ao observador. O centro, os contornos de clique, a textura e a escala das plantas usam uma única projeção, sem alterar o número nem os estados dos canteiros, a produção, os animais, a casa ou o fundo. Ajustes adicionais de proporção poderão ser feitos após observar a nova renderização.

## Ajuste do desenho dos canteiros (versão 1.2)

A área de cultivo segue agora aproximadamente o contorno vermelho enviado pelo jogador, com quatro cantos em coordenadas da tela de 1140×720: (57,244), (507,268), (502,642) e (60,690). A nova projeção abandona o afunilamento excessivo para a casa e mantém as 30 células em um quadrilátero de perspectiva suave, com compressão discreta das fileiras distantes. Mantivemos a geometria de cliques sincronizada com o desenho, bem como as texturas, o plantio, a rega, a colheita, a casa, os animais e o fundo de amanhecer.

## Profundidade do campo (versão 1.3)

O cultivo foi reposicionado em uma projeção de solo: 30 canteiros com borda traseira próxima ao horizonte, lateral convergente e fileiras mais baixas ao fundo, progressivamente maiores na frente. Ponto de fuga aproximado (510, 300), extremidades frontais (65, 685) e (590, 676) no canvas de 1140×720. A área não desbloqueada agora usa ladrilhos de grama com transparência para integrar-se ao fundo. A detecção de clique e o desenho permanecem atrelados à mesma geometria; foram preservados os dados de plantio, expansão, colheita, animais e cenário.

## Ajuste dos canteiros e expansão (versão 1.4)

O campo de 30 lotes foi ampliado e reposicionado para ocupar a área aproximada marcada em vermelho: cantos (172,307), (429,319), (458,634) e (109,640), em coordenadas do canvas 1140×720. A perspectiva mantém a frente cerca de 36% mais larga que o fundo e aumenta suavemente a altura das fileiras próximas. As parcelas não compradas continuam mescladas ao gramado, mas agora apresentam contornos pontilhados permanentes; o símbolo + permanece visível nos lotes adjacentes já disponíveis para expansão. O campo permanece clicável conforme seus próprios polígonos, e a lógica de plantio, colheita, propriedade, dinheiro, animais e salvamento não foi alterada.
