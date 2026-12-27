# Frog Tiles

**Frog Tiles** é um jogo de ritmo em HTML, CSS e JavaScript, no modelo Tiles Hop: visão pseudo-3D de trás, o sapo quica para frente de bloco em bloco no lago e o jogador arrasta para os lados para alinhar o próximo bloco. Canvas em alta resolução com supersampling (até 4x o tamanho da tela, suavização em alta qualidade; cards de personagem também em resolução maior), câmera bem mais longe (sapo menor e mais alto na tela, 17 blocos de caminho visível), vitórias-régias jogáveis bem separadas, com mais água entre uma e outra, e menores ao fundo sem invadir o HUD, gradientes, sombras, reflexo das vitórias na água (sem sombra nem reflexo embaixo do sapo), flores, juncos, brilho e ondulação da água, partículas, textura nas vitórias-régias e no sapo e **folhas caindo com movimento suave** (balanço lateral, rotação e virada, em verdes e dourados) sobre a tela inicial e durante a partida — camada própria que não bloqueia toques, congela junto com a pausa e respeita `prefers-reduced-motion`. HUD, botões e cards em vidro fosco com sombra e brilho.

## Por que eu criei

Eu criei o Frog Tiles pensando em quem ainda conhece pouco a comunidade LGBT, as causas antirracistas e outras questões culturais. A ideia é brincar e, no caminho, conhecer as bandeiras e o que cada uma significa, incluindo diferenças que muita gente confunde, como pansexual, bissexual e polissexual. Também quis um jogo simples e relaxante, com visual leve e músicas sem letra, para descontrair em um momento ansioso. São 218 skins, com bandeiras de causas, de países e representatividade latino-americana.

## Tela de abertura

Layout próprio, diferente do jogo: exatamente a imagem do lago verde e dourado com vitórias-régias amarelas enviada como referência, embutida otimizada em base64 no próprio HTML (sem arquivo externo), cobrindo a tela inicial. Sem as três colunas/cards: ficam só título, chamada curta e botões por cima da imagem — **Jogar**, **Personagem**, **Níveis** e, quando há partida salva, **Continuar partida** com os pontos guardados — mais a linha de recorde/banco. Os blocos jogáveis de vitória-régia continuam normalmente dentro da partida.

## Como jogar

- Abra `index.html` no celular ou no computador.
- **Arraste** para esquerda/direita (ou setas / A e D) para alinhar o sapo com o próximo bloco.
- O sapo quica sozinho no ritmo da música; a batida é sincronizada com o quique.
- Blocos: vitória-régia vibrante, bloco de musgo e vitória-régia rosa trampolim (quique mais alto, +15).
- **Pernilongo** sobre o bloco: encoste para coletar (+30). Sem tiro de língua.
- **Cobra** em bloco vizinho: se cair nela, perde um coração. Cair na água encerra a partida. Bater na borda da vitória-régia não mata — o sapo só perde na cobra ou caindo claramente na água.
- Acerto no centro do bloco é "Perfeito" (+25).
- Botão **❚❚ Pausar** no canto da tela (ou tecla P/Esc): congela o jogo e a música e abre a tela de pausa com pontos, pernilongos comidos, recorde, nível e sapo. **Continuar** retoma de onde parou; também dá para reiniciar ou voltar ao início.
- **Salvamento automático**: placar, pernilongos comidos, pontos, recorde, banco, nível, sapo (skin), skins desbloqueadas, níveis abertos, bloco atual e corações são gravados no banco local do navegador (**IndexedDB**, com espelho em `localStorage` como fallback) a cada bloco, ao pausar, ao trocar de nível/skin e ao sair ou esconder a aba. O HUD mostra pontos, pernilongos, recorde e ritmo, com o selo "Salvo automaticamente ✓". Se fechar no meio da partida, a tela inicial oferece **Continuar partida** restaurando pontos, pernilongos, bloco, corações, nível e skin; ao terminar, o placar final fica salvo e os pernilongos entram no banco uma única vez.

## Níveis

Doze níveis com música, velocidade e cenário próprios. Cumprir a meta de blocos de um nível desbloqueia o próximo (desbloqueio progressivo, salvo no navegador):

| Nível | Cenário | Música | Velocidade | Meta |
|---|---|---|---|---|
| 1 · Lago Calmo | Dia verde e dourado | Valsa do lago (3/4) | 96 bpm | 35 blocos |
| 2 · Vitória Dourada | Manhã dourada | Pagode das flores | 124 bpm | 45 blocos |
| 3 · Musgo Verde | Floresta e musgo | Samba do musgo | 136 bpm | 55 blocos |
| 4 · Entardecer Rosa | Pôr do sol rosa | Forró do entardecer | 148 bpm | 65 blocos |
| 5 · Noite Vaga-lume | Noite com vaga-lumes | Funk leve dos vaga-lumes | 160 bpm | 75 blocos |
| 6 · Lua Cheia | Lua cheia e estrelas | Eletrônica da lua cheia | 176 bpm | 90 blocos |
| 7 · Chuva Mansa | Chuva leve no lago | Valsa da chuva | 182 bpm | 100 blocos |
| 8 · Rio Sereno | Rio calmo entre árvores | Pagode do rio | 188 bpm | 110 blocos |
| 9 · Jardim Secreto | Jardim florido escondido | Samba do jardim | 194 bpm | 120 blocos |
| 10 · Céu Lilás | Céu lilás do fim da tarde | Forró lilás | 200 bpm | 130 blocos |
| 11 · Lago Espelhado | Água espelhando as estrelas | Funk leve espelhado | 206 bpm | 140 blocos |
| 12 · Amanhecer Dourado | Amanhecer dourado no lago | Eletrônica do amanhecer | 212 bpm | 150 blocos |

Dentro de cada nível a velocidade ainda sobe aos poucos e o cenário atravessa dia, entardecer, noite e amanhecer.

## Personagens (skins)

Na tela **Personagem**, **218 skins** prontas de sapo desenhadas em canvas, em grade rolável com **busca por nome/tema** e **filtros/seções** (Todos, Bandeiras, Países, Clássicos, Cores, Acessórios, Temas, Desbloqueadas, Bloqueadas). Tocar numa skin abre a **página de detalhe** dela: foto da skin protagonista e centralizada em tamanho moderado, nome e categoria, explicação sobre ela embaixo (nas de Bandeiras, a descrição da identidade/causa; nas demais, um texto curto da skin), preço e banco visíveis e, embaixo da explicação, o botão **Usar essa** (vira **Desbloquear por X e usar**, **Faltam X pernilongos** ou **✓ Selecionada** conforme o caso). **Arrastar para a esquerda/direita** (ou setas na tela/teclado) troca para a próxima/anterior dentro da lista filtrada/buscada, e no topo o botão **← Início** volta para a tela inicial. A galeria continua rolando só para baixo, sem arrastar para o lado. Não há área de personalizar: cada personagem já vem pronto. O Sapo Clássico já vem desbloqueado; os outros abrem com pernilongos do banco. As 15 skins clássicas:

| Sapo | Custo |
|---|---|
| Mago (chapéu laranja, capa e cajado) | 15 |
| Viajante (mochila rosa e lanterna) | 30 |
| Moletom Sapo (capuz verde) | 45 |
| Cogumelo (chapéu vermelho) | 60 |
| Abelha (listras e antenas) | 80 |
| Abóbora | 100 |
| Diabinho (chifres e rabo) | 125 |
| Fantasma | 150 |
| Múmia | 175 |
| Berinjela | 200 |
| Torrada com Ovo | 230 |
| Pijama Verde | 260 |
| Jardineira (chapéu de palha e bule) | 300 |
| Bruxa (chapéu roxo, capa e vassoura) | 320 |

**Seção Bandeiras** — seção própria na grade de skins, igual às outras (filtro **Bandeiras**), só com personagens prontos: um sapo para cada bandeira da comunidade LGBTQIAPN+, com as cores das bandeiras desenhadas no corpo (de 50 a 200 pernilongos): Arco-Íris Progresso (com a seta do progresso), Trans, Bi, Pan, Lésbica, Gay, Não Binário, Assexual, Arromântico, Intersexo (amarelo com círculo roxo), Agênero, Gênero Fluido, Queer, Demissexual (com triângulo preto), Polissexual e Omnissexual. Na mesma seção, também prontos (de 210 a 300 pernilongos): Antirracista · Black Lives Matter, Orgulho Negro Pan-Africano, Feminista, Orgulho Deficiente, Autismo e Neurodiversidade, Povos Indígenas · Wiphala, Paz e Meio Ambiente. Cada um traz uma **descrição breve em poucas palavras** no card, explicando a identidade/causa (só nessa seção, não nas outras skins). Na seção **Países**, 42 sapos com bandeiras dos principais países (Brasil primeiro, por 100 pernilongos; Palestina e Ucrânia também ficam aqui, separadas das bandeiras LGBT/causas; depois Portugal, Argentina, Uruguai, Paraguai, Chile, Peru, Colômbia, México, Estados Unidos, Canadá, Reino Unido, Irlanda, França, Espanha, Itália, Alemanha, Holanda, Bélgica, Suíça, Áustria, Suécia, Noruega, Dinamarca, Finlândia, Grécia, Turquia, Japão, Coreia do Sul, China, Índia, Austrália, Nova Zelândia, África do Sul, Nigéria, Egito, Marrocos, Angola, Moçambique e Cabo Verde), sem descrição no card. São **75 sapos de bandeiras e causas**, buscáveis por nome, “orgulho”, “lgbt”, “causa” ou “representatividade”.

Entraram também, de 310 a 810 pernilongos: Abrosexual, Andrógino, Bigênero, Trigênero, Pangênero, Demigênero, Genderqueer, Neutrois, Maverique, Aporagênero, Intergênero, X-Gênero, Gênero Neutro, Abimegender, Aliagênero, Autorromântico, Cupiossexual, Fraysexual, Reciprossexual, Aegossexual, Quoisexual, Graysexual, Demirromântico, Grayromântico, Lithromântico, Frayromântico, Quoiromântico, Abrorromântico, Panromântico, Birromântico, Homorromântico, Heterorromântico, Androrromântico, Gyneromântico, Skoliossexual, Ceterossexual, Pomossexual, Sapiossexual, Demiboy, Demigirl, Genderfae, Genderfaun, Genderflor, Multigênero, Transmasculino, Transfeminino, Two-Spirit, Hijra, Faʻafafine, Muxhe e Travesti Brasil. Two-Spirit, hijra, faʻafafine, muxhe e travesti são identidades culturais específicas, incluídas com respeito e sem tratar como sinônimo genérico de trans ou não binário.

Além delas, **86 skins geradas** por combinação de 12 paletas de cor, padrões (bolinhas, listras, estrelas, corações), 10 acessórios (laço, coroa, óculos de sol, boné, flor, estrela, cachecol, gravata borboleta, fones e máscara) e 30 temas (Pirata, Astronauta, Princesa, DJ do Lago, Unicórnio, Galáxia, Sereia, Ninja e mais), com preços progressivos de **315 a 1.735 pernilongos**. IDs estáveis (`skin-15` a `skin-100`) para o progresso salvo nunca quebrar.

## Banco de dados

- **IndexedDB** (`frog-tiles-db`): perfil (banco de pernilongos, skins desbloqueadas/selecionada, recorde, nível, níveis abertos, nome do jogador e partida em andamento), histórico de **partidas** (pontos, pernilongos, bloco, perfeitos, combo, nível, skin, ritmo, motivo e data) e fila de sincronização.
- **Fallback**: tudo é espelhado em `localStorage` (chaves antigas `sapo_*` preservadas e migradas sem perda); se o IndexedDB estiver indisponível, o jogo continua salvando normalmente.
- **Sem tela de ranking**: pontuações, pernilongos, recorde e banco continuam salvos automaticamente no aparelho.
- **Backend opcional** em [`backend/`](backend/README.md): API de ranking global em Python (SQLite local ou PostgreSQL em produção, com Dockerfile e guia de deploy). Sem backend, nada muda: as pontuações ficam salvas no aparelho e nenhuma conta é necessária.

Banco de pernilongos, skins, nível selecionado, níveis desbloqueados, recorde, partidas e a partida em andamento ficam salvos automaticamente no navegador.

## Música

Cada nível tem um estilo de música próprio, gerado com WebAudio: valsa 3/4, pagode, samba, forró, funk leve e eletrônica. Só a música toca — sem barulho de pulo nem efeitos sonoros. A velocidade sobe de 96 a 212 bpm entre os níveis e ainda acelera durante a partida.

## English summary

**Frog Tiles** is a rhythm game in the Tiles Hop style: a cute frog bounces forward across lily pads and moss blocks on a lake, seen from behind in pseudo-3D, with a high-resolution canvas, gradients, shadows and water sparkle, with no shadow or reflection under the frog. The opening screen uses exactly the reference lake image (green/gold water, yellow lily pads), embedded optimized as base64 in the HTML, with no three-column cards — just the title and Play/Character/Levels buttons over the image; playable lily-pad tiles remain in the game itself. A pause button (or P/Esc) freezes gameplay and music and shows the current score, crane flies eaten and record; progress (score, flies, record, bank, level, skin, current tile and hearts) auto-saves to IndexedDB (mirrored to localStorage) on every tile, on pause and on leaving, and an unfinished run can be continued from the home screen. Drag sideways to line up the next tile, collect crane flies and avoid the snake pad. Twelve levels each have their own WebAudio song, tempo and day/night scenery, unlocked progressively; 218 ready-made frog skins (15 classics including Witch, a Bandeiras section with 75 ready-made flag/cause frogs — LGBTQIAPN+ flags, many gender/orientation and ace/aro-spectrum flags, culturally specific identities included respectfully (Two-Spirit, hijra, faʻafafine, muxhe and Brazilian travesti), plus anti-racist/Black Lives Matter, Pan-African Black Pride, feminist, disability pride, autism/neurodiversity, Indigenous/Wiphala, peace and environment, each flag/cause card with a short few-word description of the identity/cause (only in this section, not on other skins) — plus a Países section with 42 country-flag frogs (Brazil first, including Palestine and Ukraine, kept separate from the LGBT/cause flags) and 86 generated from color palettes, patterns, accessories and themes, with search and section filters; no customize area) unlock with banked crane flies. Tapping a skin opens its **detail page**: the frog as a moderately sized centered protagonist, name and category, a short about text below (the identity/cause description for Bandeiras skins), visible price and bank, and a **Usar essa** (use this one) button under the explanation that switches to unlock/missing/selected states; swipe left/right (or on-screen/keyboard arrows) moves to the next/previous skin in the filtered list, and a top **← Início** button returns home. Scores, matches, bank, skins and levels persist in IndexedDB with a localStorage fallback, no ranking screen (scores and crane flies still auto-save), and an optional Python/SQLite/PostgreSQL backend (see `backend/`).

## Segunda versão (v2) — alterações em andamento

A pasta `v2/` guarda a segunda versão do Frog Tiles, no mesmo repositório, para ajustes sem quebrar a versão principal. A v2 só vira a versão principal depois de testada e aprovada.

Alterações anotadas em 26/12/2026:

- **Só música**: barulho de pulo e efeitos sonoros removidos; ficam as músicas dos níveis.
- **12 níveis**: Chuva Mansa, Rio Sereno, Jardim Secreto, Céu Lilás, Lago Espelhado e Amanhecer Dourado entraram depois de Lua Cheia.
- **Up no layout da tela inicial**: Jogar grande ocupando a largura; Personagem e Níveis lado a lado; Ranking e Entrar lado a lado; título maior; recorde em cápsula.
- **Conta de jogador**: seção Entrar e seção Criar conta separadas. Criar conta pede nome de jogador, Gmail, senha e repetição da senha.
- **Alterar senha**: quem está logado altera a senha com a senha atual e a nova senha repetida.
- **Código no Gmail**: botão “Esqueci a senha · enviar código no Gmail” para recuperar o acesso pelo email cadastrado.
- **Login lembrado**: o celular guarda a sessão; ao fechar e abrir o jogo, a pessoa continua logada.
- **Logado sem Entrar**: com a conta logada, o botão Entrar some da tela inicial e o Ranking fica sozinho no meio. Minha conta, dentro do Ranking, leva para alterar senha e sair.
- **Ranking entre todos os jogadores**: o ranking não fica só no aparelho; um banco de dados online liga os jogadores de aparelhos diferentes na mesma lista.
- **Conta em outro aparelho**: a conta fica no banco online, então dá para criar a conta em um celular e entrar com o mesmo Gmail e senha em outro aparelho.

- **Banco online no ar**: contas por Gmail e senha, recuperação de senha pelo email e ranking compartilhado foram ligados a um banco online (Lovable Cloud/Supabase), testado com leitura e escrita no ranking. A v2 entra com Gmail e senha em qualquer aparelho e envia a pontuação das partidas para o ranking de todos os jogadores.
- **Música reforçada**: o áudio é destravado em qualquer toque na tela e ao voltar para o jogo, para a música dos níveis não sumir no celular.
- **Mesmo banco da v1 na v2**: a v2 usa o mesmo banco de dados da versão principal no aparelho (mesmo IndexedDB e mesmas chaves de progresso), então recorde, banco de pernilongos, skins desbloqueadas, nível e partidas da v1 aparecem na v2, e o que a pessoa joga na v2 volta para a v1.
- **Grafia corrigida**: é pernilongos, com R, em todo o jogo e na documentação.
- **Login também na v1**: a versão principal cobra login para jogar, com as mesmas seções Entrar e Criar conta, Ranking e código no Gmail. Assim a pessoa já cria a conta e o banco dela na v1 e chega na v2 com tudo pronto, mesma conta e mesmo ranking.
- **Jogar só logado**: nas duas versões, tocar em Jogar sem conta abre a tela de Entrar/Criar conta.
- **Duas versões iguais por enquanto**: a versão principal e a v2 estão com o mesmo jogo, mesma conta, mesmo ranking e mesmo banco, até a v2 voltar a receber ajustes próprios.
- **Supabase próprio**: conta, confirmação por email, código de recuperação e ranking migrados para o projeto Supabase próprio do Frog Tiles (plano gratuito, região São Paulo), porque o banco anterior não liberava cadastro por email para o jogo. As duas versões seguem iguais e ligadas nele.
- **Ranking atualizando**: o envio de pontuação usa o token da conta logada e renova a sessão quando expira, para o ranking online receber as partidas.
- **Ranking ao vivo**: a tela de Ranking se atualiza sozinha a cada 1 segundo enquanto está aberta, enviando partidas novas antes de recarregar a lista.
- **Configurações**: área própria no menu para personalizar a sensibilidade do arrastar (40% a 220%) e o volume da música (0% a 100%), salvos no aparelho, com botão para voltar ao padrão.
- O botão de Configurações leva o símbolo de engrenagem.
- A engrenagem de Configurações fica fixa no canto superior direito da tela.
- Correção: a engrenagem entra antes do script das Configurações para o clique abrir a tela.
- O envio de partidas ao ranking também roda a cada 1 segundo, igual à atualização da tela. O ranking mostra a maior pontuação de cada jogador, então placar menor que o recorde não muda a posição.
- **App instalável no iPhone (PWA) na v2**: a segunda versão virou app instalável sem precisar de Mac nem conta paga. Arquivos novos em `v2/`: `manifest.webmanifest` (nome Frog Tiles, tela cheia standalone, cores do lago), `sw.js` (service worker com cache dos ícones e HTML em network-first, para atualização nova não travar no cache; conta e ranking do Supabase nunca são cacheados) e `icons/` com o sapinho na vitória-régia em 180, 192 e 512 px. A v2 ganhou `apple-touch-icon`, metas de app do iOS e registro do service worker, sem mudar conta, ranking nem Configurações. Para instalar no iPhone: abrir a v2 no Safari, tocar em Compartilhar e depois em "Adicionar à Tela de Início"; o Frog Tiles entra com ícone próprio e abre em tela cheia, como app. Publicar na App Store é o próximo passo futuro e exige Mac e conta Apple Developer paga; por enquanto o caminho é o app instalável pelo Safari.
