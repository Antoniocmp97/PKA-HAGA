# Hagarmofis

Calculadora para o **Pokémon Alliance**, numa página só, que abre direto no navegador (computador ou celular). Não precisa instalar nada.

## O que ela faz

- **Custo da hunt** — quanto a sessão gasta (boost em blocos de 2 h, balls, preys e Brute Berry) contra o loot e os itens vendidos.
- **Custo do shiny** — quanto custou cada captura, em balls e boost, e o preço mínimo (piso) de cada raridade.
- **Cotações** — quanto valem KK, Diamond, ball, prey, boost e Brute Berry. Valem para todas as abas e para o Conversor.
- **Mérito** — quantas Sealed faltam para fechar o mérito de 12.000 megas de cada pedra, e quanto isso custa.
- **Hunts** — para cada elenco: se as duplas fecham o dano de cada box no hazard escolhido, qual rotação usar (3-3, 2-2-2, 4 ou 5 rotações), e se o cooldown de alguma skill obriga a esperar.
- **Conversor** (botão de duas setas no topo) — KK, Diamond e reais, pelas cotações.

## Como usar as hunts

1. Na aba **Hunts**, toque em **+ Nova hunt**.
2. Em **Editar elenco**, digite o nome do pokémon (ou busque em **Trazer da base**). Os pokémons do jogo já vêm com as skills em área e o cooldown; marque o **stun** e o **papel** (Tank, Dps ou Ambos).
3. Digite o dano de cada skill **lido no dummy**.
4. Escolha o hazard, a runa e, se for o caso, a medalha. O veredito e a rotação aparecem na hora.

Para passar uma hunt pronta para outra pessoa: **Editar elenco → Aba e base → Exportar aba** e mande o texto (ou o arquivo); quem recebe usa **Importar aba**.

## Onde ficam os dados

Tudo o que você digita fica salvo **só no seu navegador** (e aparece "✓ Salvo" quando grava). Cada pessoa tem os próprios dados; outro navegador ou outro aparelho começa do zero, e limpar os dados do navegador apaga o que foi salvo.

## Arquivos

- `index.html` — o site inteiro (HTML, CSS e JavaScript, sem bibliotecas; só as fontes vêm do Google Fonts).
- `pokedex-fabrica.js` — a base do jogo: 854 pokémons (normal e shiny) com as skills e o cooldown de cada uma. Carrega logo depois da página.
- `pokedex-icones.webp` — os ícones desses pokémons, numa folha só (mesma ordem da base).
- `apple-touch-icon.png` e `favicon.png` — o ícone do site (o da aba do navegador já vai embutido no `index.html`).
- `.nojekyll` — diz ao GitHub Pages para publicar os arquivos como estão.

## Créditos

Os nomes, skills, cooldowns e imagens dos pokémons da base do jogo vêm da **Pokédex Setededez** (pka-setededez.vercel.app). O próprio jogo tem dados incompletos e alguns erros: confira o que for usar — o que você corrige no seu elenco vale por cima da base.
