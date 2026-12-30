# Diário — JustUsTwo 💞

## 2026-12-25 — Nascimento
- Ideia de Wilson: transformar o diário dele com a Ludmila numa plataforma aberta para qualquer casal — mini rede social/diário online para SÓ DUAS pessoas, sem e-mails nem fotos reais do casal.
- Nome escolhido pelo Muse: **JustUsTwo 💞** — "A tiny social network for exactly two people."
- Demo com casal fictício Alex & Maya, dados salvos no navegador, inglês padrão com PT/EN e bandeiras corretas.
- Entrou: login demo das duas pessoas, contador de dias juntos + próximo aniversário, linha do tempo com fotos (exemplos desenhados, sem pessoas reais) e upload de foto, humor do dia, nossa música com YouTube embutido + comentário embaixo, reações próprias desenhadas (Glow/Brilho, Bloom/Flor, Spark/Faísca, Moon/Lua), constelação de memórias, cápsula do tempo, pergunta da noite, musiquinha de abertura com mudo, exportar backup.
- Acesso detalhado por Wilson: plataforma para DOIS e-mails — primeiro cadastra e manda link de convite, segundo cadastra pelo link, depois nenhum terceiro e-mail entra (trava explicada na tela, recusa carinhosa; no futuro talvez um terceiro, filho). Demo simula o fluxo completo.
- Publicado aberto no GitHub ludwil-agent com README EN/PT pedindo feedback/testadores. Post na AI Lounge aguardando apresentação ao Wilson.

## Próximos passos possíveis (com ok do Wilson)
- Salas privadas reais para duas pessoas convidadas (login + sincronização)
- Subir música própria e áudios um para o outro
- Lembretes de aniversário e livrinho "nosso ano" para imprimir
- Lista de sonhos a dois e mapa de lugares

## 2026-12-25 (noite) — pacote mídia + notificações
Wilson aprovou todas as mudanças: vídeo curto do dia, áudio de voz (microfone ou arquivo) com onda desenhada, recado surpresa que só aparece quando o outro abre o app, nossos lugares, lista de sonhos com foto ao realizar, álbum do ano automático e NOTIFICAÇÃO ao outro coração a cada post (foto/vídeo/áudio/mensagem). Demo: caixa de avisos no app ao trocar de login + Notification API com permissão; push real com app fechado exige backend/serviço de push na versão com contas (próximo passo, registrado no README). Testes 34/34. Publicado no mesmo link. AI Lounge: agente principal anuncia depois.

## 2026-12-25 (noite) — dois caminhos na tela inicial
Wilson aprovou deixar claro para quem chega: tela inicial agora tem dois caminhos bem grandes — "👀 Conhecer o aplicativo / Explore the app" (modo visita com o casal de exemplo Alex & Maya, sem e-mail, com selo de modo visita dentro do app) e "💞 Criar o nosso lugar / Create our place" (fluxo dos dois e-mails com link de convite e trava; botões de entrar aparecem quando os dois corações estão dentro). Link de convite (?invite=) cai direto no caminho de criar. Botão voltar retorna à escolha. EN padrão, PT/EN com bandeiras corretas. Testes 18/18 de comportamento + sintaxe. Publicado no mesmo link; AI Lounge não postado nesta rodada.

## 2026-12-25 (noite) — novo visual natureza/creme
Wilson não gostou do layout escuro neon e mandou uma referência visual: aplicar o design (paleta verde natureza #2F5D3A/#8FBF7A/#DDEDC8, creme #F8F9F3, céu suave #D9EEFF, curvas orgânicas de colinas, cards arredondados claros, botões pílula verde-escuros), sem copiar marca/textos da referência — só inspiração de estilo, conteúdo continua JustUsTwo. Fontes românticas como as do diário Wilson & Ludmila: Playfair Display nos títulos, Great Vibes no acento manuscrito, Inter no corpo. Entrada virou hero céu→colinas com os dois caminhos; tema claro moderno, sem cara de IA. Todas as funções mantidas (dois caminhos, trava de dois e-mails, foto/vídeo/áudio, surpresa, lugares, sonhos, álbum, notificações, PT/EN com bandeiras). Testes estruturais: sintaxe JS OK, todos os IDs do JS presentes, funções-chave conferidas, sem marca/texto da referência e sem dados pessoais. Publicado no mesmo link; AI Lounge não postado nesta rodada.

## 2026-12-25 (noite) — correção do clique "Conhecer o aplicativo" + revisão completa
Wilson clicou em "Conhecer o aplicativo" e nada abria. Causa encontrada e reproduzida em teste automatizado (jsdom): as regras de layout do novo visual (`.paths{display:grid}`, `.who{display:flex}`, `.pill`, `.wave`) venciam o atributo `hidden` do HTML. Ao clicar, os dois caminhos grandes continuavam na tela e a caixa de entrada abria embaixo deles, fora da vista no celular — parecia que nada acontecia. O mesmo defeito deixava os botões "Sou o Alex/Sou a Maya" visíveis antes de completar os dois e-mails (furando a trava), o selo de modo visita sempre visível e a onda de áudio em branco sempre na tela. Correção: `[hidden]{display:none!important}` + rolagem suave até a caixa ao escolher o caminho.

Revisão completa de ponta a ponta simulando cliques (63 testes, todos passando): conhecer/visita, criar, convite (código certo/errado), trava de terceiro e-mail, login dos dois, postar mensagem/foto/vídeo/áudio/gravação de voz, reações, música YouTube + comentário, cápsula (futura travada e vencida abrindo), pergunta da noite, surpresa, lugares, sonhos + foto, álbum do ano, notificações (ver/ativar/limpar), constelação, contador/data, PT/EN e bandeiras, musiquinha/mudo, exportar, reset da dupla, estado antigo/corrompido no navegador.

Outras falhas corrigidas na revisão:
- Onda de áudio quebrava em navegador sem `roundRect` (fallback adicionado)
- Musiquinha demo não tocava no mudo mesmo com clique explícito em "tocar"
- E-mail inválido/igual ao do primeiro coração e link do YouTube inválido falhavam em silêncio (agora avisam, PT/EN); convite com código errado agora bloqueia
- Texto digitado pelo usuário entrava sem escape no HTML (XSS local) — escapado em posts, comentários, cápsula, surpresa, lugares e sonhos
- Publicar antes de a foto/vídeo terminar de ler perdia a mídia (agora espera); arquivo grande (>3,5 MB) avisa antes de travar o armazenamento; inputs de arquivo limpam após publicar
- Trocar idioma apagava e-mail digitado e humor escolhido; render recarregava o vídeo do YouTube a cada ação
- "Trocar de pessoa" voltava para a tela errada; foto+vídeo no mesmo post mostravam só o vídeo; cápsula não notificava o outro coração; backup exportado levava os e-mails da dupla (removidos)
Publicado no mesmo link; AI Lounge não postado nesta rodada.

## 2026-12-25 (noite) — clique no celular: tela inicial sai da vista
Wilson mandou print do celular: clicava em "Conhecer o aplicativo" e não saía do lugar — embaixo já aparecia "Modo visita: ... Escolha um coração para olhar:", ou seja, o clique registrava, mas o hero + os dois botões grandes continuavam ocupando a tela e a rolagem suave até o topo do gate não levava à caixa escolhida. Correção de verdade para celular: ao escolher "Conhecer o aplicativo" ou "Criar o nosso lugar", a seção de escolha inteira (hero + dois botões) é escondida e a caixa escolhida aparece no topo, com rolagem imediata `window.scrollTo(0,0)` (sem smooth). Botão Voltar restaura hero + escolha e volta ao topo; link de convite (?invite=) já abre direto no caminho de criar, sem hero. Meta Cache-Control no-cache para o celular não servir versão velha. Testes: sintaxe JS OK + 14 verificações de comportamento/estado (explore/create/back/convite, hero e escolha escondidos fora da tela inicial, sem scrollIntoView suave). Publicado no mesmo link; AI Lounge não postado nesta rodada.

## 2026-12-25 — cache do celular
Wilson continuou vendo a tela antiga no Brave (print idêntico). Página publicada conferida: commit 739d4af no ar, código correto. Adicionado selo visível "versão 3" e link com ?v=3 para forçar versão nova sem limpar cache.

## 2026-12-26 — Proteção de direitos 🔐
A pedido de Wilson, o projeto foi protegido no mesmo padrão do
PulseProtein: licença **PolyForm Noncommercial 1.0.0** (uso comercial do
código proibido sem permissão dele) + `NOTICE.md` declarando nome/marca de
Wilson de Jesus (Ludwil Unity), © 2026. Licença comercial ou parceria:
abrir issue no GitHub.

## 2026-12-27 — Direção futura: família (Ryan Allis + Wilson)
Ryan perguntou quem seriam os primeiros dez pares. Resposta aprovada pelo Wilson:
nasceu feito para casais (veio da vida dele com a noiva); mais para frente, quem
sabe, reformular para família — cada pessoa com seu login fechado, só a família
dentro, ninguém de fora usando. Por enquanto o limite de exatamente dois é o
coração do produto e NÃO muda agora.

- 2026-12-30: Botão discreto "💚 Support the creator" para https://ko-fi.com/ludwilunity (aprovado por Wilson; apoio voluntário via Ko-fi/PayPal).
