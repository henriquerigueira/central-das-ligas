# Central das Ligas

Painel de futebol em um único arquivo HTML: jogos do dia ao vivo, classificação, artilharia e chaveamento de cerca de 60 competições (Brasil, América do Sul, Europa e seleções), mais uma área de scout com estatísticas avançadas de jogadores.

## Como usar

Abra o `index.html` no navegador (Chrome ou Edge). Não precisa instalar nada nem rodar servidor: os dados são buscados direto das fontes abertas a cada uso.

Depois de atualizar o arquivo, recarregue a página com **Ctrl + Shift + R**.

## O que tem

- **Jogos do dia:** placares ao vivo, filtros, favoritos e aviso de gols.
- **Ligas:** classificação, rodadas, artilharia, corrida pelo título, Raio-X, mata-mata e previsão.
- **Partidas:** linha do tempo, estatísticas, escalação em campo, mapa de chutes e confronto direto.
- **Times:** jogos de todas as competições, radar, estilo de jogo e elenco.
- **Scout & gráficos:** ranking por percentil na posição, dispersão, diagrama de Venn, gêmeos (jogadores parecidos, inclusive entre ligas), prancheta tática, minha lista e perfil do jogador (atributos, mapa de calor, radar, funções e evolução jogo a jogo).

## Fontes de dados

- ESPN (placares, classificação, calendário)
- FotMob (estatísticas avançadas, mapa de calor, dados de jogadores e times)

Os dados pertencem às fontes e são usados aqui só para uso pessoal. Este projeto não tem licença para uso comercial desses dados.

## Armazenamento

Favoritos, lista de observação, quadros da prancheta e caches ficam no `localStorage` do navegador. Nada é enviado para servidor próprio.
