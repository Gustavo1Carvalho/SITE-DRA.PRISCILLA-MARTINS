# Site demo: Priscilla Martins Estética

Proposta de site feita pela Kode Tech. É um arquivo `index.html` só (HTML, CSS e JS puros, sem framework e sem build) com a pasta `img/`.

## O que mudou na versão 3
- **Cores lilás e branco**, a partir da cor da logo real da clínica. O nome "Priscilla Martins" da logo agora é lilás (#8B4A9C). Os botões e as seções escuras usam ameixa (#4B2A5C), e o fundo é branco com um toque de lilás.
- **Animações no estilo da página de links de referência**:
  - foto redonda da Pri no topo, com um anel lilás que se desenha;
  - brilho lilás atrás do topo;
  - prévia do agendamento em formato de conversa de WhatsApp, com balão, hora e "digitando…";
  - chamada final com conversa animada, em que a mensagem entra e depois aparece o "digitando…";
  - fotos em leque, estilo polaroid, que se abrem ao rolar.
- **Fotos novas**, todas tiradas de posts e destaques do Instagram da clínica:
  - `img/capilar-resultado-1.jpg` e `img/capilar-resultado-2.jpg`: antes e depois do destaque Capilar. Aparecem no card Capilar, na Terapia capilar e na seção nova "Resultados reais da terapia capilar". As legendas vêm dos textos dos próprios stories, com o aviso de que os resultados variam;
  - `img/pri-limpeza.jpg`: a Pri no post sobre limpeza de pele (DdXeljtt_2F). Aparece junto com uma citação desse post, na seção da limpeza de pele;
  - `img/pri-avatar.jpg`: recorte do rosto para a foto redonda do topo.
- O disco de pele agora também é lilás.
- A capa do vídeo Clareia Duo Íntimo é a capa real do Reel DVgJlxgDuDk (`img/clareia-capa.jpg`), sem a legenda queimada. O play do site fica por cima do play do Instagram.
- No celular ficou só o botão redondo do WhatsApp flutuando (saiu a barra fixa com "Agendar avaliação").
- O card Corporal usa `img/corporal-massagem.jpg`, recortada do post Dgup5oGtavw (massagem com óleos aquecidos), sem o texto do vídeo e levemente nitidizada.

## O que mudou na versão 2
- **Logo nova**, em SVG e com o texto em contornos, então não depende de fonte instalada:
  - `img/logo.svg`: versão horizontal, usada no topo
  - `img/logo-claro.svg`: a mesma versão para fundo verde, usada no rodapé
  - `img/favicon.svg`: só o símbolo
  - O símbolo é um monograma "PM" de traço contínuo: a barriga do P desce e vira o primeiro arco do m, como uma dobra de pele, dentro de um círculo pêssego.
- **Tipografia**: os títulos passaram para Newsreader (serifa fina, mais editorial e feminina). Os textos e a interface usam Bricolage Grotesque. As cores continuam as mesmas: verde vidro, pêssego, sálvia e fundo #F2F4F1.
- **Animações**, só com CSS e JS puros:
  - entrada do topo: o título sobe linha a linha, o disco cresce, os poros aparecem e os chips entram em cascata;
  - revelação suave das seções ao rolar;
  - nas etapas da limpeza, a linha entre os passos se desenha;
  - no disco de pele, uma "onda" circular troca o tom, os poros somem do centro para fora e o texto troca;
  - contadores animados: 5,0, 43 e 12 mil;
  - microinterações em botões, chips, dias, lista de tratamentos e cards de vídeo.
  - Com "reduzir movimento" ligado no sistema, nada se mexe e os números já aparecem prontos.
- **Seções novas**:
  - "Por que a Priscilla Martins", no lugar da faixa verde, com 4 fatos;
  - "Veja os tratamentos de perto", com 3 cards que abrem os Reels no Instagram (carrossel lateral no celular).
- **Foto da Pri** na seção Sobre (`img/priscilla.jpg`, recortada do post do Instagram).
- **Lugares prontos para imagens de IA**: veja `IMAGENS-IA.md`. Enquanto a imagem não existe, aparece um fundo pêssego e verde. Quando existe, entra com o selo "Imagem ilustrativa".
- **Melhorias nas funções que já existiam**:
  - o disco de pele ganhou um link "Ver o tratamento", que abre o item na lista;
  - a lista de tratamentos mostra a área de cada item e anima ao filtrar;
  - no agendamento:
    - aparece uma dica do horário do dia escolhido;
    - hoje, os períodos que já passaram ficam desativados;
    - a prévia da mensagem ganhou um rótulo;
  - o botão fixo do WhatsApp some quando o formulário ou o rodapé está na tela;
  - o menu hambúrguer vale até 1100px, fecha com Esc e o ícone vira um X;
  - status "Aberto/Fechado" curto no celular e em telas médias.
- **Acessibilidade**:
  - link "Pular para o conteúdo";
  - foco visível;
  - `aria-pressed` e `aria-expanded` nos botões;
  - o título de cada tratamento é um `h3` com o botão dentro;
  - alt em todas as fotos;
  - nas barras do Google, o leitor de tela ouve "citado em X avaliações".
- **Textos**:
  - tirei a menção a radiofrequência (não está entre os tratamentos confirmados);
  - tirei o "há anos" (prazo não confirmado);
  - o aviso do lipedema aparece destacado no item.
- Testado em 390px, 1024px e 1280px (Chrome), sem rolagem horizontal e com "reduzir movimento".

## Dados da clínica
- WhatsApp: (98) 98146-3900. Os links do site usam `wa.me/559881463900`, a pedido, igual ao link do perfil no Google (sem o 9 depois do DDD).
  - No WhatsApp, contas antigas do Maranhão costumam estar registradas sem o 9. Se algum link não abrir a conversa, trocar `FONE` no index.html para `5598981463900`.
- Endereço: Edifício Zircônio, sala 307, Av. do Vale, Jardim Renascença II, São Luís – MA, 65075-820
- Horários (o status usa o fuso America/Fortaleza):
  - Segunda: 14h às 20h
  - Terça a sexta: 8h30 às 20h
  - Sábado: 8h30 às 18h
  - Domingo: fechado
- Google: nota 5,0 com 43 avaliações
- Clínica comandada por mulheres, com entrada e estacionamento acessíveis
- Instagram: @priscillamartinsestetica (12 mil seguidores)

## Áreas e tratamentos (pela bio do Instagram)
A bio diz: "Clínica focada em pele com atuação estratégica em corporal e capilar. Melasma, acne, lipedema, flacidez e terapia capilar."
- Pele: Detox Skin, melasma, acne, Clareia Duo Íntimo, microagulhamento com ativos, foliculite
- Corporal: Firm Up Body, flacidez, lipedema
- Capilar: terapia capilar
- Vídeos: Detox Skin (DWWqCrFjgse), Clareia Duo Íntimo (DVgJlxgDuDk) e Firm Up Body (DgxLX3rtKbM)
- Fotos reais, tiradas de frames dos Reels dela:
  - `detox-skin.jpg` e `detox-skin-2.jpg`, do Detox Skin
  - `firm-up-sala.jpg` e `firm-up-aparelho.jpg`, do Firm Up Body

## Pendências antes de mostrar ou publicar
- [ ] Gerar as 3 imagens de `IMAGENS-IA.md` e salvar em `img/`.
- [ ] Confirmar com a clínica a autorização dos clientes para usar as fotos de antes e depois do capilar no site, e pedir os originais em alta. As atuais foram recortadas de prints, com uns 400 px.
- [ ] Pedir à clínica a foto da Pri em alta resolução. A atual foi recortada de um print e tem 478 × 559 px.
- [ ] Pedir autorização para usar as imagens tiradas dos vídeos dela (procedimentos e profissional).
- [ ] Confirmar com ela as descrições dos tratamentos. Os nomes vêm da bio, das legendas e das avaliações; os textos são gerais.
- [ ] Confirmar as etapas da limpeza de pele com ela.
- [ ] Ao publicar: tirar `<meta name="robots" content="noindex, nofollow">`, ajustar o crédito do rodapé e adicionar Open Graph.
- Não inventar preços, depoimentos nem números.
