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
