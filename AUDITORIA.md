# AUDITORIA · Amostra Podóloga Val · REBUILD DO ZERO (07/12/2026)

## Motivo da rodada
Reprovação total do Minoru à versão anterior: ela reaproveitava layout e design dos
modelos antigos que ele mesmo já tinha apresentado à Val (val-vercel v1 a v3b), e a
abertura das pegadas foi reprovada ("a abertura não ficou boa", "sem pegadinhas").
Ordem: refazer TUDO do zero, aproveitando apenas os dados e os arquivos dela.

## O que foi descartado
- Layout e design inteiros da amostra anterior (verde sálvia, Fraunces, Public Sans,
  medalhão com pegadas): nada foi reaproveitado.
- A abertura das pegadas douradas: removida.
- Os 3 depoimentos herdados da v3 (M. Tanaka, R. Nakamura, C. Yamamoto): FORA desta
  versão, por decisão registrada nesta rodada (faziam parte do material já apresentado).

## Direção de arte nova (sem nenhuma relação com os modelos antigos)
- Editorial de clínica de alto padrão, composição assimétrica, numerais grandes.
- Paleta nova: marfim porcelana quente (#faf5ec), vinho profundo (#57101f, o tom do
  jaleco dela) como cor principal, vinho noite (#2a0811), dourado suave (#b3873f,
  #dcbc7d), tinta quase preta (#241a16).
- Tipografia nova: Cormorant Garamond (display) + Jost (texto). Nada de Fraunces
  ou Public Sans (grep no HTML final: 0 ocorrências).
- Seções: hero escuro em tela cheia com foto de ambiente sob véu de vinho; faixa
  marquee; Sobre com numeral fantasma "16" e fotos com cortina; Retrato em página
  cheia (foto real dela em painel dividido); diferenciais numerados; Tabela de
  valores como lista editorial em seção vinho; Cursos em painéis grandes (Elite
  vinho com o cartaz real dela, Domínio dos Pés claro); Contato com a logo oficial
  dela em cartão; rodapé com o selo.

## Abertura nova (conceito fechado, sem pegadinha)
Estilo contemplativo do blog O Peso do Silêncio, cerca de 3,5s: cena escura em vinho
profundo, luz dourada que respira e cresce, o RETRATO REAL dela emerge dentro de uma
moldura dourada fina que se desenha (SVG), "Podóloga Val" em serifada espaçada e o
slogan dela ("Seus pés merecem") abaixo, com "Vida em Passos Podologia"; a cortina
sobe e revela o hero com split reveal.
Regras da casa provadas em teste: dispensável por toque, clique, rolagem e tecla;
visita repetida pula (sessionStorage, decisão antes da pintura); prefers-reduced-motion
sem abertura; anti-travamento em 3 camadas (animação CSS que apaga a abertura sozinha
aos 5,2s mesmo sem JS, script de segurança independente que a remove aos 2,6s sem
sinal de vida e aos 6s incondicional, módulo isolado em try/catch). Teste sem o módulo
principal: abertura removida e página íntegra.

## Dados (só os dos modelos antigos, fonte a fonte)
- 16 anos, +500 pacientes, 100% descartáveis, atendimento em português, consultório
  fixo em Toyohashi, Foot Care Specialist, marca Vida em Passos Podologia.
- 7 serviços com preços e descrições idênticos aos modelos (¥6.000, ¥10.000 com
  curativo + 1 retorno e órtese a partir de ¥3.000 por sessão, ¥3.000 infantil com
  retorno gratuito em 10 dias, ¥7.500 com recolocação em 3 dias, ¥8.000 com retorno
  ¥4.000, ¥15.000, ¥6.000).
- Cursos: Pedicure de Elite ¥300.000 (conteúdo do cartaz real dela: 10 itens;
  2 meses, 8 dias, semana ou fim de semana, 9h às 15h, entrada de ¥100 mil + 4x,
  vagas limitadas) e Domínio dos Pés (básico, consulte valores, 4 itens).
- Contato: WhatsApp 080-3043-8426 (wa.me/818030438426), Instagram @podologaval_.
- Arquivos dela, byte a byte do repo: retrato de jaleco vinho (assets/val.jpg),
  cartaz do curso (assets/curso-elite.jpg), logo oficial (assets/logo.png).
  Fotos de ambiente e cuidado (cuidado-1 a 3) marcadas como ilustrativas na página.
- Endereço completo e horários: omitidos (sem fonte), como nas rodadas anteriores.

## Efeitos (pacote forte, composição nova)
Split reveal no título do hero, marquee serifado, cortina nas fotos (Sobre, Retrato,
cartaz), tilt 3D com brilho no cartaz do curso, Ken Burns + feixe de luz no hero,
barra de progresso de leitura, CTA de WhatsApp com pulso, contadores animados com
valor final exato (16, 500, 100), cabeçalho que ganha fundo porcelana opaco ao rolar.

## Validação (sobre a cópia local byte a byte idêntica à servida)
- SHA-256 do index.html publicado: ver seção "Publicação" abaixo.
- Grep de travessão no HTML final e no servido: 0.
- Pente fino: overflow horizontal = 0 em 1280, 390 e 360 (medido por
  documentElement.scrollWidth menos innerWidth, após correção de uma linha da tabela
  que estourava 76px no mobile por causa de nowrap herdado).
- Teste do salto: 43 alvos (.rv e .cortina), 0 presos nas três larguras; contadores
  terminando exatos em 16, 500 e 100.
- Contraste de texto sobre imagem medido no hero (mobile, canvas com a foto e os
  véus reais compostos): título claro 17,12 e itálico dourado 10,74 (mínimo 4,5).
- Bug achado nas capturas e corrigido antes de publicar: a regra do rótulo dos
  números do hero (.num span) encolhia também os algarismos dos contadores;
  corrigido com seletor de filho direto e reconferido (38px no mobile, 54px no
  desktop, captura nova olhada).
- Capturas olhadas uma a uma: abertura em início, meio e resolução nas 3 larguras;
  página inteira em 1280, 390 e 360; seções Retrato, Valores e Cursos; hero com os
  números após a correção; visita repetida, dispensa por toque e reduced-motion.
- NÃO VERIFICADO: render direto da URL pública no navegador headless desta VM (o
  túnel bloqueia github.io e o Google Fonts no navegador; nesta VM as capturas usam
  as fontes serifadas e sem serifa do sistema). A prova no ar é a identidade de
  SHA-256 entre os bytes servidos via curl e a cópia local validada.

## Publicação
- Rota segura autorizada pelo Minoru para esta pasta: trabalho em /tmp e publicação
  via API do GitHub (nenhum comando dentro da pasta local sob check).
- index.html e AUDITORIA.md substituídos no repo smsato80/amostra-val-ultra.
- SHA-256 servido (curl na URL pública) = SHA-256 da cópia validada:
  07785176ea9e5b01a518c407ed859f4052ffa2436356f1d929160d7c283e4eef (42.096 bytes).
- Nenhum contato com a Val. Nenhum registro no funil.

## Rodada de elevação de movimento e acabamento (07/12/2026)

Ordem do Minoru: subir o nível da página pro degrau da ultra da Izabella e da
Dani v2, sem mudar a direção de arte nem os fatos. Base: o rebuild acima
(SHA 07785176). Rodada só de movimento e acabamento.

### O que foi aplicado
- Hero cinematográfico: Ken Burns contínuo de verdade (26s, escala de 1.03 a
  1.17 com pan lateral, alternate infinito; não é só na entrada) e grão de
  filme sutil animado (SVG feTurbulence inline, opacity 0.055) sobre a foto do
  hero e sobre o retrato. Véu mantido; contraste re-medido (abaixo).
- Retrato: zoom lento contínuo próprio (24s, escala 1 a 1.09) numa camada
  interna nova (zoomwrap), sem tocar no transform da cortina da foto.
- Rolagem suave com inércia: módulo próprio em JS puro (lerp 0.135 sobre a
  roda do mouse, scrollTo instantâneo por frame). Desliga por completo em
  prefers-reduced-motion e em toque (só roda com ponteiro fino). Rolagem
  externa (teclado, barra de rolagem, âncora, salto programático)
  ressincroniza sem brigar: provado no teste do salto e no clique de âncora.
- Coreografia entre seções: parallax em camadas com velocidades distintas
  (conteúdo do hero deriva e esmaece ao sair da tela; o numeral vazado "16"
  do Sobre a -0.07; as duas fotos do Sobre a -0.03 e +0.05, em profundidades
  opostas uma da outra).
- Molduras douradas que se desenham ao entrar: SVG com pathLength, a mesma
  técnica provada da abertura e SEM vector-effect (o bug conhecido do Chrome
  não se repete), sobre o retrato e sobre o cartaz do curso Elite; disparam
  com a classe .in da cortina. Sem JS, a moldura nasce desenhada (o dash só
  existe sob html.fx).
- Microdetalhes premium: cursor dourado acessório (anel com perseguição
  suave + ponto central; o cursor do sistema nunca é escondido; o anel cresce
  sobre links, botões e no tilt), botões magnéticos nos CTAs (.btn-cta,
  .btn-whats, .btn-vinho, com retorno limpo ao tirar o mouse), curvas de
  hover unificadas em cubic-bezier(.22,.8,.28,1) (botões, sublinhado do menu
  e linhas da tabela) e seleção de texto na cor da marca (já existia na
  base: vinho sobre porcelana).
- Abertura: intocada. Regressão completa refeita (abaixo).

### Itens protegidos
- Diff de texto visível contra a versão anterior: ZERO (171 linhas de texto
  idênticas na extração sem script/style dos dois arquivos).
- As 7 tags de imagem byte a byte idênticas (src e alt): nenhuma foto
  trocada, movida ou removida. Preços, serviços, cursos e o selo intactos.
- Grep de travessão no HTML final: 0.

### Validação (sobre a cópia local byte a byte idêntica à servida)
- Teste do salto em 1280, 390 e 360: 43 alvos, 0 presos, 0 com opacidade
  abaixo de 1; contadores exatos em 16, 500 e 100; overflow horizontal 0;
  cabeçalho rolado com fundo opaco medido rgba(250,245,236,0.97) e
  elementFromPoint na faixa do cabeçalho retornando o próprio header. Mesmo
  resultado na variante SEM o módulo de rolagem suave (página íntegra).
- Hero em dois momentos do zoom: matriz da foto com escala 1.030 (0,7s) e
  1.078 (9,7s), com pan (tx e ty mudando junto): zoom contínuo provado, e as
  duas capturas olhadas.
- Contraste re-medido em canvas (foto e véus reais compostos, média da
  região do texto): 1280 com título 16.63 e itálico 10.07; 390 com título
  16.8 e itálico 10.49. Sem regressão frente aos 17.12 e 10.74 da base e
  muito acima do piso de 7.
- Rolagem suave: roda de 1200px amostrada a cada 100ms gerou 10 valores
  intermediários distintos e pousou exata em 1200. Clique na âncora
  #valores do menu: scrollY igual ao alvo (dif 0).
- Parallax medido: hero em scroll 320 com translate de -32px e opacity
  0.619; Sobre em duas posições com transforms distintos e mudando entre si
  (fantasma -17.6 para -1.3; foto 1 -11.2 para -3.7; foto 2 +21.6 para +7.9).
- Molduras: dashoffset do retrato em 70.38px a 1,1s (desenhando) e 0px a
  3,5s (desenhada); cartaz em 0px ao fim. Capturas olhadas: moldura dourada
  completa e fina nas duas fotos.
- Cursor e magnético medidos: anel visível seguindo o mouse (translate
  301/300.3), classe .sobre ativa sobre o CTA, botão com transform inline
  de 5.1px sob o cursor e transform limpo depois de sair.
- Abertura, regressão completa: fases de início, meio, resolução e saída em
  1280 e 390 (sai sozinha, display none, split do hero ligado, trava
  removida); dispensa por clique; visita repetida sem abertura;
  reduced-motion sem abertura e com 0 presos; sem o módulo principal, a rede
  de segurança e o CSS removem a abertura e o hero fica legível (opacidade
  1, sem trava de rolagem); sem JS, página inteira legível, molduras
  desenhadas (dashoffset 0) e nenhum elemento preso. Zero erros de JS em
  todas as passagens.
- Capturas olhadas uma a uma: hero nos dois momentos do zoom, página
  inteira em 1280, 390 e 360, Retrato no meio e no fim do desenho da
  moldura, e o cartaz do curso Elite.
- NÃO VERIFICADO: render direto da URL pública no navegador headless desta
  VM (o túnel bloqueia github.io e o Google Fonts no navegador; nas
  capturas locais as fontes caem nos substitutos do sistema). A prova no ar
  é a identidade de SHA-256 entre os bytes servidos via curl e a cópia
  validada.

### Publicação
- Rota segura autorizada pelo Minoru para esta pasta: trabalho em /tmp e
  publicação via API do GitHub (nenhum comando dentro da pasta local sob
  check).
- index.html e AUDITORIA.md substituídos no repo smsato80/amostra-val-ultra.
- SHA-256 servido (curl na URL pública) = SHA-256 da cópia validada:
  eb32da5696329e6e18cf3da5f541ef5fd61f2ef35cf7027387d9b0e6f60bbb08 (51.171 bytes).
- Nenhum contato com a Val. Nenhum registro no funil.

## Rodada de elevação (07/12/2026, ordem do Minoru)

Subiu o degrau que faltava, sem tocar em conteúdo, layout, identidade, abertura nem nos arquivos protegidos:

1. **Hero cinematográfico:** o fundo do hero passou a ser o retrato real dela (`assets/val.jpg`, byte a byte o mesmo arquivo protegido), tratado só por CSS (saturação .92, contraste 1.06, sépia .14, brilho 1.03, posição central 16%), com zoom Ken Burns lento e constante (38s, linear, alternate, escala 1.02 a 1.20) e o grão de filme já existente sobre a imagem.
2. **Rolagem suave com inércia:** módulo próprio já presente conferido e mantido (só ponteiro fino, sem reduced-motion, ressincroniza em âncora/teclado/toque sem prender); âncoras ganharam `scroll-margin-top: 84px` pra não parar sob o cabeçalho fixo.
3. **Transições coreografadas:** parallax em camadas ampliado (retrato, cartão da logo e numerais de capítulo somados às fotos do Sobre e ao conteúdo do hero, velocidades distintas), entradas das linhas da tabela de valores encadeadas com atrasos progressivos (0 a .42s).
4. **Cursor e microdetalhes:** cursor dourado existente conferido (só `pointer: fine`, reage em links/botões); botões magnéticos estendidos ao botão de linha do hero; molduras douradas que se desenham (`.quadro`, mesma técnica da abertura) adicionadas às duas fotos do Sobre; numerais de capítulo vazados decorativos (`02` Valores, `03` Cursos, `04` Contato, `aria-hidden`) somados ao `16` que já existia no Sobre.

### Provas desta rodada

- **Texto visível:** diff contra a versão anterior = ZERO, exceto os numerais decorativos `02/03/04` (`aria-hidden`) do item 4.
- **Arquivos protegidos:** SHA-256 inalterados: `val.jpg` 314fbee2..., `curso-elite.jpg` 448ee919..., `logo.png` 16f38f2d... (nenhum asset foi republicado).
- **Zoom contínuo do hero:** transform computado da imagem medido em dois momentos: escala 1.0402 (t≈4s) e 1.0603 (t≈7s), progressão constante.
- **Teste do salto:** 0 elementos presos em opacidade menor que 1 em 1280, 390 e 360.
- **Overflow:** 0 nas três larguras (1280/390/360).
- **Capturas de página inteira** em 1280/390/360 e de rolagem intermediária, todas olhadas uma a uma.
- **Contraste do título do hero:** 11,72:1 medido sobre amostra de pixels do fundo com véu.
- **prefers-reduced-motion:** 0 presos, overflow 0, parallax/inércia/zoom desativados pelo CSS global (duração .01ms, 1 iteração) e pelos módulos JS.
- **Sem JS:** página legível por inteiro (texto completo no DOM; a abertura some pela própria animação CSS aos 5,2s).
- **Grep de travessão:** "—" = 0.
- **Abertura:** intocada (nenhuma linha do bloco `#intro` foi alterada).
